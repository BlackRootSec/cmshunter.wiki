# Architecture

CMSHunter is built on three core pillars: a **bounded worker pool** for concurrency control, a **lazy DNS resolver** for memory efficiency, and a **tuned HTTP client** for high-throughput fingerprinting.

---

## High-Level Component Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                      CMSHunter Framework                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐ │
│  │  Worker Pool │────▶│ DNS Resolver │────▶│ HTTP Client  │ │
│  │              │     │              │     │              │ │
│  │ • Semaphore  │     │ • LRU Cache  │     │ • Transport  │ │
│  │ • Rate Limit │     │ • TTL        │     │ • Pool       │ │
│  │ • Progress   │     │ • Validation │     │ • Fingerprint│ │
│  └──────────────┘     └──────────────┘     └──────────────┘ │
│        │                     │                     │         │
│        ▼                     ▼                     ▼         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Result Aggregator & Writer               │   │
│  │  • Streaming JSON/CSV/Markdown  • Real-time progress  │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 1. Worker Pool (`internal/domain/domain.go`)

The worker pool is the orchestration layer. It implements a **token-bucket rate limiter per host** and a **global semaphore** for total concurrency.

### Key Structures

```go
type WorkerPool struct {
    // Global concurrency control
    sem       *semaphore.Weighted    // Bounded by -threads flag
    limiter   *rate.Limiter          // Global requests/second
    
    // Per-host state
    hostLimit map[string]*tokenBucket // Token bucket per FQDN
    hostMu    sync.RWMutex
    
    // Progress & results
    progress  *ProgressTracker
    writer    *ResultWriter
    results   chan *ScanResult
}
```

### Concurrency Model

| Parameter | Flag | Default | Description |
|-----------|------|---------|-------------|
| **Global Workers** | `-threads` | 50 | Max concurrent HTTP requests |
| **Per-Host Rate** | `-rate` | 10 req/s | Token bucket refill rate |
| **Host Burst** | `-burst` | 20 | Token bucket capacity |
| **Queue Size** | Internal | workers × 2 | Buffered job channel |

### Job Lifecycle

```
Submit Target
      │
      ▼
┌─────────────┐
│ Validate &  │──▶ Reject (loopback, multicast, cloud metadata)
│ Normalize   │
└─────────────┘
      │
      ▼
┌─────────────┐
│ Acquire     │──▶ Block until available
│ Semaphore   │
└─────────────┘
      │
      ▼
┌─────────────┐     ┌─────────────┐
│ Resolve DNS │────▶│ Check Rate  │──▶ Wait for token
│ (Lazy)      │     │ Limit       │
└─────────────┘     └─────────────┘
      │
      ▼
┌─────────────┐
│ HTTP Finger-│
│ print       │
└─────────────┘
      │
      ▼
┌─────────────┐
│ Aggregate & │──▶ Stream to output
│ Write       │
└─────────────┘
```

### Backpressure Handling

- **Slow consumers:** Result channel is buffered; workers block on write if downstream is slow.
- **Fast producers:** Semaphore blocks `Submit` when at capacity.
- **Host saturation:** Per-host token bucket queues requests locally; no global queue buildup.

---

## 2. DNS Resolver (`internal/dns/dns.go`)

Traditional scanners resolve all targets upfront, causing memory spikes (100k domains × ~500 bytes = 50 MB+ just for DNS cache). CMSHunter uses **lazy, on-demand resolution** with an LRU cache.

### Features

| Feature | Implementation |
|---------|----------------|
| **Lazy Resolution** | Resolve only when worker picks up a job |
| **LRU Cache** | `golang.org/x/exp/lru` — max 10,000 entries |
| **TTL Respect** | Honors DNS TTL; configurable minimum (default: 60s) |
| **Address Validation** | Rejects loopback (127.0.0.0/8, ::1), link-local (169.254.0.0/16, fe80::/10), multicast (224.0.0.0/4, ff00::/8), unspecified (0.0.0.0, ::), cloud metadata (169.254.169.254) |
| **Concurrent Lookups** | `singleflight.Group` deduplicates simultaneous lookups for same host |
| **Resolver Rotation** | Round-robin across system resolvers + public (1.1.1.1, 8.8.8.8) |

### Cache Invalidation

```go
type DnsCacheEntry struct {
    IPs        []net.IP
    ExpiresAt  time.Time
    Hostname   string
}

// On lookup:
if entry, ok := cache.Get(host); ok && time.Now().Before(entry.ExpiresAt) {
    return entry.IPs, nil
}
// ... resolve, store with TTL ...
```

---

## 3. HTTP Client (`internal/http/http.go`)

The HTTP client is configured for **maximum throughput** with **strict safety bounds**.

### Transport Configuration

```go
transport := &http.Transport{
    // Connection pooling
    MaxIdleConns:        1000,
    MaxIdleConnsPerHost: 100,
    MaxConnsPerHost:     100,
    
    // Timeouts
    DialContext: (&net.Dialer{
        Timeout:   5 * time.Second,
        KeepAlive: 30 * time.Second,
    }).DialContext,
    TLSHandshakeTimeout:   5 * time.Second,
    ResponseHeaderTimeout: 10 * time.Second,
    ExpectContinueTimeout: 1 * time.Second,
    
    // Behavior
    DisableCompression:    true,  // Avoid decompression overhead/bombs
    DisableKeepAlives:     false,
    ForceAttemptHTTP2:     true,
    
    // Security
    Proxy: http.ProxyFromEnvironment,
    DialContext: dialWithValidation, // Blocks private/loopback IPs
}
```

### Request Defaults

| Setting | Value | Rationale |
|---------|-------|-----------|
| **Method** | GET (HEAD for probes) | Safe, idempotent |
| **Max Body** | 512 KB | Prevents memory exhaustion |
| **Timeout** | 15s total / 10s header | Bounded latency |
| **Redirects** | Max 10, same-host only | Prevents SSRF / scope creep |
| **TLS Verify** | Enforced | No `-k` / `--insecure` by default |
| **User-Agent** | `CMSHunter/v{version}` | Identifiable, transparent |
| **Headers** | `Accept: text/html,*/*` | Standard browser-like |

### Response Handling

```go
// Streaming read with hard limit
reader := io.LimitReader(resp.Body, MaxBodySize)
body, _ := io.ReadAll(reader)
resp.Body.Close()

// Fingerprint matching runs on:
// - Response headers (Server, X-Powered-By, Set-Cookie, etc.)
// - Body content (meta generator, script paths, version strings)
// - HTTP status & redirect chain
// - TLS certificate fields (SAN, O, CN)
```

---

## 4. Fingerprint Engine (`internal/cms/cms.go`)

Weighted, multi-vector detection with confidence scoring.

### Fingerprint Structure

```json
{
  "cms": "wordpress",
  "version": "6.0+",
  "weight": 100,
  "matchers": [
    {"type": "header", "name": "x-powered-by", "regex": "wordpress"},
    {"type": "meta", "name": "generator", "regex": "wordpress ([\\d.]+)"},
    {"type": "path", "path": "/wp-login.php", "status": 200},
    {"type": "cookie", "name": "wordpress_logged_in", "regex": ".*"},
    {"type": "script", "src": "/wp-includes/js/", "regex": "wp-embed"},
    {"type": "body", "regex": "wp-content/themes/"}
  ]
}
```

### Matcher Types & Weights

| Type | Weight | Example |
|------|--------|---------|
| **Header** | 10–30 | `Server`, `X-Powered-By`, `X-Generator` |
| **Meta Generator** | 25–40 | `<meta name="generator" content="WordPress 6.5">` |
| **Path Existence** | 15–35 | `/wp-admin/`, `/administrator/`, `/ghost/` |
| **Cookie** | 20–30 | `wordpress_logged_in_`, `drupal_sess` |
| **Script/Resource** | 10–25 | `/wp-includes/js/wp-embed.min.js` |
| **Body Pattern** | 5–20 | `wp-content`, `sites/all/modules` |
| **TLS Cert** | 30–50 | CN=*.wordpress.com, O=Automattic |

### Confidence Calculation

```
confidence = min(100, Σ(matcher_weight × match_quality) / max_possible × 100)

match_quality:
  - Exact match: 1.0
  - Regex match: 0.8
  - Partial match: 0.5
```

**Thresholds:**
- **Confirmed:** ≥ 80%
- **Probable:** 50–79%
- **Possible:** 25–49%
- **Trace:** < 25% (not reported by default)

---

## 5. Result Aggregation & Output

### Streaming Writer

Results are written **immediately** upon completion — no batching.

```go
type ResultWriter struct {
    formats  map[string]Encoder // json, csv, md, txt
    files    map[string]*os.File
    mu       sync.Mutex
}

func (w *ResultWriter) Write(result *ScanResult) {
    w.mu.Lock()
    defer w.mu.Unlock()
    for _, enc := range w.formats {
        enc.Encode(result) // Flushes after each write
    }
}
```

### Output Formats

| Format | File Extension | Use Case |
|--------|----------------|----------|
| **JSON Lines** | `.jsonl` | Programmatic parsing, jq |
| **CSV** | `.csv` | Spreadsheet import |
| **Markdown** | `.md` | Human-readable reports |
| **Terminal** | stdout | Real-time monitoring |

---

## 6. Memory & Resource Profile

### Typical Usage (1000 targets, 50 threads)

| Resource | Peak | Steady State |
|----------|------|--------------|
| **Memory** | 45 MB | 25 MB |
| **Goroutines** | 120 | 60 |
| **File Descriptors** | 200 | 150 |
| **DNS Cache** | 10 MB | 5 MB |

### Scaling Characteristics

- **Linear memory** with `-threads` (not target count)
- **DNS cache** caps at 10k entries (~10 MB)
- **Connection pool** reuses sockets; no leak on errors
- **GC pressure** minimal — object pooling for request/response buffers

---

## 7. Extensibility Points

| Extension Point | Location | Description |
|-----------------|----------|-------------|
| **Custom Fingerprints** | `fingerprints/*.json` | Drop-in JSON files auto-loaded |
| **Custom Matchers** | `internal/cms/matchers.go` | Implement `Matcher` interface |
| **Output Encoders** | `internal/output/` | Implement `Encoder` interface |
| **Pre/Post Hooks** | `internal/hooks/` | Execute logic before/after scan |
| **Rate Limit Policies** | `internal/ratelimit/` | Custom `Limiter` implementations |

---

## Related Pages

- [Performance Tuning](Performance-Tuning) — Scaling knobs and benchmarks
- [Fingerprinting Engine](Fingerprinting-Engine) — Deep dive on detection logic
- [CLI Reference](CLI-Reference) — All flags affecting architecture
- [Security Model](Security-Model) — How architecture enforces safety