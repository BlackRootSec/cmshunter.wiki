# Performance Tuning

Optimization guide for scaling CMSHunter from hundreds to millions of targets.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      CMSHunter Pipeline                      │
├─────────────────────────────────────────────────────────────┤
│  Input → Target Queue → Worker Pool → HTTP Client → Engine  │
│                            ↓                                 │
│                      DNS Resolver (cached)                   │
│                            ↓                                 │
│                      Output Writers (streaming)              │
└─────────────────────────────────────────────────────────────┘
```

---

## Key Parameters

### Worker Pool (`-threads` / `-T`)

```go
// internal/workerpool.go
type WorkerPool struct {
    workers   int64           // Max concurrent workers
    sem       *semaphore.Weighted
    queue     chan *Task
    results   chan *Result
}
```

| Targets | Recommended Threads | Notes |
|---------|---------------------|-------|
| < 100 | 20-50 | Default fine |
| 100 - 10,000 | 50-200 | Scale with CPU cores |
| 10,000 - 100,000 | 200-500 | Increase file descriptors |
| 100,000 - 1M | 500-1000 | Tune OS limits |
| > 1M | 1000+ | Distributed scanning needed |

**Formula:** `threads = min(1000, max(50, runtime.GOMAXPROCS * 4))`

### Rate Limiting (`-rate` / `-r`, `-burst` / `-b`)

Per-host token bucket prevents overwhelming single servers:

```
Token Bucket State:
┌────────────────────────────────────────┐
│  Burst (20) ◄────────────────────────┐ │
│  ▲                                   │ │
│  │ Refill: rate tokens/sec (10/s)    │ │
│  ▼                                   │ │
│  0 ─────────────────────────────────►│ │
│       Time                           │ │
└────────────────────────────────────────┘
```

| Scenario | Rate | Burst | Threads |
|----------|------|-------|---------|
| Internal network | 50-100 | 100-200 | 200-500 |
| External (polite) | 1-5 | 5-10 | 10-50 |
| External (aggressive) | 10-20 | 20-50 | 100-200 |
| CI/CD pipeline | 5-10 | 10-20 | 20-50 |
| Cloud metadata (avoid) | N/A | N/A | N/A |

### Timeout (`-timeout`)

| Target Type | Timeout | Rationale |
|-------------|---------|-----------|
| Local/LAN | 3-5s | Fast, reliable |
| Internet | 10-15s | Default balance |
| Slow/International | 30-60s | High latency |
| Unreliable | 15-30s + retries | Allow recovery |

---

## System-Level Tuning

### File Descriptors

```bash
# Check current limits
ulimit -n
# Default often 1024 - too low for high concurrency

# Increase for session
ulimit -n 65535

# Permanent (requires reboot)
echo "* soft nofile 65535" | sudo tee -a /etc/security/limits.conf
echo "* hard nofile 65535" | sudo tee -a /etc/security/limits.conf
```

### Network Stack

```bash
# Increase connection tracking
echo "net.netfilter.nf_conntrack_max = 1000000" | sudo tee -a /etc/sysctl.conf

# TCP tuning for high concurrency
echo "net.core.somaxconn = 65535" | sudo tee -a /etc/sysctl.conf
echo "net.ipv4.tcp_max_syn_backlog = 65535" | sudo tee -a /etc/sysctl.conf
echo "net.ipv4.tcp_fin_timeout = 15" | sudo tee -a /etc/sysctl.conf
echo "net.ipv4.tcp_tw_reuse = 1" | sudo tee -a /etc/sysctl.conf

# Apply
sudo sysctl -p
```

### Go Runtime

```bash
# Environment variables
export GOMAXPROCS=0          # Use all cores (default)
export GOGC=100              # GC aggressiveness (default)
export GODEBUG=asyncpreemptoff=1  # For very high concurrency (optional)

# For extreme scale (1000+ threads)
export GOMAXPROCS=32
export GOGC=50               # More frequent GC
```

---

## DNS Optimization

### Built-in DNS Resolver

```go
// internal/dns/dns.go - Key settings
type Resolver struct {
    cache      *lru.Cache    // 10,000 entries
    cacheTTL   time.Duration // 5 minutes
    singleflight.Group       // Deduplicate concurrent lookups
    resolvers  []string      // Custom DNS servers
}
```

### Tuning DNS

```yaml
# Config file
dns:
  cache_size: 100000    # Increase for large scans
  cache_ttl: 600        # 10 minutes for stable targets
  resolvers:
    - "1.1.1.1"        # Cloudflare
    - "8.8.8.8"        # Google
    - "9.9.9.9"        # Quad9
  timeout: 3          # Faster timeout
```

### Pre-Resolution (Batch)

```bash
# Pre-resolve all hosts to warm cache
cmshunter -file targets.txt -json /dev/null -debug 2>&1 | grep "RESOLVED" | wc -l

# Or use massdns for massive lists
massdns -r resolvers.txt -t A -o S targets.txt | cmshunter -stdin ...
```

---

## HTTP Transport Tuning

### Default Configuration

```go
// internal/http/http.go
transport := &http.Transport{
    MaxIdleConns:        1000,
    MaxIdleConnsPerHost: 100,
    MaxConnsPerHost:     100,
    IdleConnTimeout:     90 * time.Second,
    TLSHandshakeTimeout: 10 * time.Second,
    ExpectContinueTimeout: 1 * time.Second,
    DisableCompression:  true,  // Critical for fingerprinting
    DisableKeepAlives:   false,
}
```

### High-Concurrency Tuning

```yaml
http:
  max_idle_conns: 5000
  max_idle_conns_per_host: 500
  max_conns_per_host: 500
  idle_conn_timeout: 120
  tls_handshake_timeout: 15
  disable_compression: true
  disable_keep_alives: false
  http2: true
```

### Connection Reuse Strategy

```go
// For long-running scans: keep connections warm
// For burst scans: disable keep-alives to free resources faster
DisableKeepAlives: false  // Default: reuse
```

---

## Memory Profiles

### Memory Usage by Scale

| Targets | Threads | Est. Memory | Notes |
|---------|---------|-------------|-------|
| 1,000 | 50 | ~50 MB | Baseline |
| 10,000 | 100 | ~100 MB | DNS cache grows |
| 100,000 | 200 | ~200 MB | Result buffering |
| 1,000,000 | 500 | ~500 MB | Streaming output critical |

### Reducing Memory

```bash
# Stream output (don't buffer in memory)
cmshunter -f huge.txt -j results.jsonl  # ✅ Streams
cmshunter -f huge.txt -j - | process    # ✅ Streams to pipe

# Reduce DNS cache
# Config: dns.cache_size: 5000

# Limit result buffering in batch mode
# BatchOptions.BufferSize: 1000 (default)
```

### GC Tuning

```bash
# For sustained high throughput
export GOGC=50          # More frequent, smaller GC cycles
export GOMEMLIMIT=4GiB  # Hard limit (Go 1.19+)

# Monitor
cmshunter -f targets.txt -debug 2>&1 | grep "GC"
```

---

## Benchmarking

### Built-in Benchmark

```bash
# Quick benchmark
cmshunter -target https://example.com -debug 2>&1 | tail -20

# Output includes:
# DNS: 12ms
# TLS: 45ms
# Request: 180ms
# Parse: 8ms
# Fingerprint: 3ms
# Total: 248ms
```

### Load Testing

```bash
# Generate test targets
for i in {1..1000}; do echo "https://httpbin.org/delay/1"; done > test-1k.txt

# Benchmark
time cmshunter -f test-1k.txt -T 100 -r 50 -b 100 -j /dev/null -q

# Expected: ~20-30 seconds for 1000 targets at 50 req/s
```

### Profiling

```bash
# CPU profile
cmshunter -f targets.txt -T 100 -cpuprofile cpu.prof

# Memory profile
cmshunter -f targets.txt -T 100 -memprofile mem.prof

# Analyze
go tool pprof cpu.prof
go tool pprof -http=:8080 mem.prof
```

---

## Scaling Patterns

### 1. Vertical Scaling (Single Machine)

```bash
# Max single machine (8-32 cores, 32-128GB RAM)
cmshunter -f targets.txt \
  -T 1000 \
  -r 100 \
  -b 200 \
  -timeout 10s \
  -json results.jsonl \
  -q
```

**Limits:** ~5000 req/s, file descriptors, CPU

### 2. Horizontal Scaling (Multiple Machines)

```bash
# Split targets
split -n l/10 targets.txt chunk_

# Distribute to workers
for chunk in chunk_*; do
  scp $chunk worker-$N:/data/
  ssh worker-$N "cmshunter -f $chunk -T 200 -r 20 -json /results/$chunk.jsonl" &
done

# Aggregate
cat *.jsonl > all-results.jsonl
```

### 3. Kubernetes Job

```yaml
# k8s-cmshunter-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: cmshunter-scan
spec:
  parallelism: 10
  completions: 10
  template:
    spec:
      containers:
      - name: cmshunter
        image: blackrootsec/cmshunter:latest
        args:
          - "-stdin"
          - "-T=100"
          - "-r=10"
          - "-json=/data/results-$(hostname).jsonl"
        volumeMounts:
        - name: targets
          mountPath: /data
      volumes:
      - name: targets
        configMap:
          name: cmshunter-targets
      restartPolicy: OnFailure
```

### 4. Streaming Pipeline

```bash
# Producer → CMSHunter → Consumer
cat targets.txt | \
  pv -l | \
  cmshunter -stdin -T 200 -r 50 -j - | \
  jq -c 'select(.confidence >= 80)' | \
  kafka-console-producer --topic cms-results --bootstrap-server kafka:9092
```

---

## Performance Checklist

### Pre-Scan

- [ ] Increase `ulimit -n` to 65535+
- [ ] Tune sysctl (conntrack, tcp buffers)
- [ ] Set `GOMAXPROCS` appropriately
- [ ] Use fast DNS resolvers (1.1.1.1, 8.8.8.8)
- [ ] Pre-warm DNS cache if possible

### During Scan

- [ ] Monitor CPU (should be 70-90% utilized)
- [ ] Monitor memory (should be stable, not growing)
- [ ] Monitor network (check for saturation)
- [ ] Monitor target response codes (429 = rate limited)

### Post-Scan

- [ ] Check results for timeout/error rates
- [ ] Verify confidence distribution
- [ ] Profile if performance insufficient

---

## Troubleshooting Performance

| Symptom | Cause | Fix |
|---------|-------|-----|
| Low throughput | Rate limited by target | Reduce `-rate`, increase `-timeout` |
| High memory | Large result buffer | Stream output, reduce DNS cache |
| Slow DNS | Resolver overload | Add more resolvers, increase cache |
| CPU at 100% | Too many threads | Reduce `-threads`, increase `-rate` |
| Many timeouts | Network/target slow | Increase `-timeout`, `-retries` |
| Connection errors | FD exhaustion | Increase `ulimit -n` |
| TLS handshake slow | Slow targets | Increase `tls_handshake_timeout` |

---

## Related Pages

- [Configuration](Configuration) — Performance-related settings
- [CLI Reference](CLI-Reference) — All tuning flags
- [Architecture](Architecture) — Internal pipeline details
- [GitHub Actions](GitHub-Actions) — CI/CD performance