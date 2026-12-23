# API Module Usage

Programmatic integration of CMSHunter as a Go library for custom scanners, pipelines, and tools.

---

## Installation

```bash
go get github.com/BlackRootSec/cmshunter/v2@latest
```

---

## Quick Start

```go
package main

import (
    "context"
    "fmt"
    "log"
    
    "github.com/BlackRootSec/cmshunter/v2/internal/cms"
    "github.com/BlackRootSec/cmshunter/v2/internal/http"
    "github.com/BlackRootSec/cmshunter/v2/internal/model"
)

func main() {
    // Create HTTP client with custom settings
    client := http.NewClient(http.Options{
        Timeout:        15 * time.Second,
        MaxIdleConns:   1000,
        MaxConnsPerHost: 100,
        DisableCompression: true,
        VerifyTLS:      true,
    })
    
    // Load fingerprints
    fpEngine := cms.NewEngine()
    if err := fpEngine.LoadBuiltin(); err != nil {
        log.Fatal(err)
    }
    
    // Scan single target
    ctx := context.Background()
    result, err := fpEngine.Scan(ctx, client, "https://example.com")
    if err != nil {
        log.Fatal(err)
    }
    
    fmt.Printf("CMS: %s %s (%.0f%%)\n", result.CMS, result.Version, result.Confidence)
    for _, ev := range result.Evidence {
        fmt.Printf("  - %s: %s (weight: %d)\n", ev.Type, ev.Name, ev.Weight)
    }
}
```

---

## Core Types

### Scan Options

```go
type ScanOptions struct {
    Target          string           // Target URL or hostname
    FollowRedirects bool             // Follow HTTP redirects
    MaxRedirects    int              // Max redirect hops
    AllowedRedirectDomains []string  // Custom redirect allowlist
    VerifyTLS       bool             // Verify TLS certificates
    CustomHeaders   map[string]string // Additional request headers
    RateLimiter     *RateLimiter     // Per-host rate limiter (optional)
}
```

### Result

```go
type ScanResult struct {
    Target        string            // Original target
    FinalURL      string            // URL after redirects
    CMS           string            // Detected CMS name
    Version       string            // Detected version
    Confidence    int               // 0-100
    Category      ConfidenceCategory // Confirmed/Probable/Possible/Unknown
    Evidence      []Evidence        // Supporting evidence
    StatusCode    int               // HTTP status
    RedirectChain []string          // Redirect URLs
    Duration      time.Duration     // Scan duration
    Timestamp     time.Time         // Scan time
    Headers       http.Header       // Response headers (if requested)
    TLSInfo       *TLSInfo          // TLS cert info (if requested)
    Error         error             // Non-fatal errors
}
```

### Evidence

```go
type Evidence struct {
    Type     EvidenceType  // Header, Meta, Path, Body, Cookie, Script, TLS
    Name     string        // Header name, meta name, cookie name, path
    Pattern  string        // Matched pattern
    Value    string        // Matched value (redacted for cookies)
    Weight   int           // Confidence contribution
    Version  string        // Extracted version (if applicable)
}
```

### Confidence Category

```go
type ConfidenceCategory string

const (
    CategoryConfirmed ConfidenceCategory = "Confirmed" // ≥80%
    CategoryProbable  ConfidenceCategory = "Probable"  // 50-79%
    CategoryPossible  ConfidenceCategory = "Possible"  // 25-49%
    CategoryUnknown   ConfidenceCategory = "Unknown"   // 0-24%
)
```

---

## HTTP Client

### Creating a Client

```go
import "github.com/BlackRootSec/cmshunter/v2/internal/http"

client := http.NewClient(http.Options{
    // Connection pooling
    MaxIdleConns:        1000,
    MaxIdleConnsPerHost: 100,
    MaxConnsPerHost:     100,
    IdleConnTimeout:     90 * time.Second,
    
    // Timeouts
    Timeout:               15 * time.Second,
    TLSHandshakeTimeout:   10 * time.Second,
    ExpectContinueTimeout: 1 * time.Second,
    
    // Behavior
    DisableCompression:  true,  // Faster fingerprinting
    DisableKeepAlives:   false,
    FollowRedirects:     true,
    MaxRedirects:        5,
    VerifyTLS:           true,
    
    // HTTP/2
    ForceHTTP2: false,  // true = HTTP/2 only
})
```

### Custom Transport

```go
// For advanced use: custom dialer, proxy, certificate pinning
transport := &http.Transport{
    Proxy: http.ProxyFromEnvironment,
    DialContext: (&net.Dialer{
        Timeout:   10 * time.Second,
        KeepAlive: 30 * time.Second,
    }).DialContext,
    // Custom TLS config for pinning
    TLSClientConfig: &tls.Config{
        MinVersion: tls.VersionTLS12,
        VerifyPeerCertificate: func(rawCerts [][]byte, verifiedChains [][]*x509.Certificate) error {
            // Custom pinning logic
            return nil
        },
    },
}

client := &http.Client{
    Transport: transport,
    Timeout:   15 * time.Second,
}
```

---

## Fingerprint Engine

### Loading Fingerprints

```go
import "github.com/BlackRootSec/cmshunter/v2/internal/cms"

engine := cms.NewEngine()

// Load built-in fingerprints (60+ CMS)
if err := engine.LoadBuiltin(); err != nil {
    return err
}

// Load custom fingerprints from YAML file
if err := engine.LoadFromFile("./custom-fingerprints.yaml"); err != nil {
    return err
}

// Load from bytes (e.g., embedded)
if err := engine.LoadFromBytes(yamlData); err != nil {
    return err
}

// Add single fingerprint programmatically
engine.AddFingerprint(cms.Fingerprint{
    Name:    "CustomCMS",
    Version: "1.0",
    Matches: []cms.MatchRule{
        {Type: cms.MatchHeader, Name: "x-powered-by", Pattern: "CustomCMS", Weight: 30},
        {Type: cms.MatchMeta, Name: "generator", Pattern: "CustomCMS", Weight: 35},
    },
})
```

### Scanning

```go
// Single target
result, err := engine.Scan(ctx, client, "https://example.com")

// With options
result, err := engine.ScanWithOptions(ctx, client, ScanOptions{
    Target:          "https://example.com",
    FollowRedirects: true,
    MaxRedirects:    3,
    VerifyTLS:       true,
    CustomHeaders: map[string]string{
        "Accept-Language": "en-US,en;q=0.9",
    },
})

// Batch scan with concurrency control
results := engine.ScanBatch(ctx, client, targets, cms.BatchOptions{
    Concurrency: 50,
    RateLimit:   10,  // per host
    Progress: func(completed, total int, current string) {
        fmt.Printf("[%d/%d] %s\n", completed, total, current)
    },
})
```

---

## Advanced Patterns

### Custom Rate Limiter

```go
import "github.com/BlackRootSec/cmshunter/v2/internal/http"

type CustomLimiter struct {
    mu      sync.Mutex
    buckets map[string]*tokenBucket
    rate    float64
    burst   int
}

func (c *CustomLimiter) Take(host string) {
    c.mu.Lock()
    b, ok := c.buckets[host]
    if !ok {
        b = newTokenBucket(c.rate, c.burst)
        c.buckets[host] = b
    }
    c.mu.Unlock()
    b.Take()
}

// Use with ScanOptions
result, err := engine.ScanWithOptions(ctx, client, ScanOptions{
    Target:      "https://example.com",
    RateLimiter: customLimiter,
})
```

### Result Callback / Streaming

```go
// Process results as they arrive
results := make(chan *model.ScanResult, 100)
errors := make(chan error, 100)

go func() {
    defer close(results)
    defer close(errors)
    
    err := engine.ScanBatchStream(ctx, client, targets, cms.StreamOptions{
        Concurrency: 50,
        RateLimit:   10,
        Results:     results,
        Errors:      errors,
    })
    if err != nil {
        errors <- err
    }
}()

// Consume results
for result := range results {
    // Process each result immediately
    fmt.Printf("%s -> %s (%.0f%%)\n", result.Target, result.CMS, result.Confidence)
    
    // Write to database, send to queue, etc.
    db.Save(result)
}

// Check for errors
for err := range errors {
    log.Printf("Error: %v", err)
}
```

### Custom Output Formatter

```go
type JSONFormatter struct{}

func (f *JSONFormatter) Format(result *model.ScanResult) ([]byte, error) {
    return json.Marshal(struct {
        Target     string `json:"target"`
        CMS        string `json:"cms,omitempty"`
        Version    string `json:"version,omitempty"`
        Confidence int    `json:"confidence"`
        Category   string `json:"category"`
        Evidence   []struct {
            Type   string `json:"type"`
            Name   string `json:"name,omitempty"`
            Weight int    `json:"weight"`
        } `json:"evidence"`
    }{
        Target:     result.Target,
        CMS:        result.CMS,
        Version:    result.Version,
        Confidence: result.Confidence,
        Category:   string(result.Category),
        Evidence: func() []struct {
            Type   string `json:"type"`
            Name   string `json:"name,omitempty"`
            Weight int    `json:"weight"`
        } {
            out := make([]struct {
                Type   string `json:"type"`
                Name   string `json:"name,omitempty"`
                Weight int    `json:"weight"`
            }, len(result.Evidence))
            for i, e := range result.Evidence {
                out[i] = struct {
                    Type   string `json:"type"`
                    Name   string `json:"name,omitempty"`
                    Weight int    `json:"weight"`
                }{Type: string(e.Type), Name: e.Name, Weight: e.Weight}
            }
            return out
        }(),
    })
}
```

---

## Integration Examples

### Kubernetes Operator

```go
// Reconcile loop scanning ingress hosts
func (r *Reconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    ingress := &networkingv1.Ingress{}
    if err := r.Get(ctx, req.NamespacedName, ingress); err != nil {
        return ctrl.Result{}, client.IgnoreNotFound(err)
    }
    
    var targets []string
    for _, rule := range ingress.Spec.Rules {
        targets = append(targets, "https://"+rule.Host)
    }
    
    results := engine.ScanBatch(ctx, httpClient, targets, cms.BatchOptions{
        Concurrency: 20,
        RateLimit:   5,
    })
    
    // Update status
    ingress.Status.CMSInventory = resultsToConditions(results)
    return ctrl.Result{}, r.Status().Update(ctx, ingress)
}
```

### gRPC Service

```protobuf
// cmshunter.proto
service CMSHunter {
    rpc Scan(ScanRequest) returns (ScanResponse);
    rpc ScanBatch(ScanBatchRequest) returns (stream ScanResponse);
}

message ScanRequest {
    string target = 1;
    ScanOptions options = 2;
}

message ScanResponse {
    string target = 1;
    string cms = 2;
    string version = 3;
    int32 confidence = 4;
    string category = 5;
    repeated Evidence evidence = 6;
    int32 status_code = 7;
    int64 duration_ms = 8;
}
```

```go
func (s *Server) ScanBatch(req *pb.ScanBatchRequest, stream pb.CMSHunter_ScanBatchServer) error {
    results := engine.ScanBatchStream(ctx, client, req.Targets, cms.StreamOptions{
        Concurrency: int(req.Concurrency),
        RateLimit:   int(req.RateLimit),
        Results:     resultsChan,
        Errors:      errorsChan,
    })
    
    for result := range resultsChan {
        stream.Send(&pb.ScanResponse{
            Target:     result.Target,
            Cms:        result.CMS,
            Version:    result.Version,
            Confidence: int32(result.Confidence),
            Category:   string(result.Category),
            StatusCode: int32(result.StatusCode),
            DurationMs: result.Duration.Milliseconds(),
        })
    }
    return nil
}
```

### Embedded in CLI Tool

```go
// Custom CLI with CMSHunter embedded
func runScan(cmd *cobra.Command, args []string) error {
    targets, _ := cmd.Flags().GetStringSlice("targets")
    concurrency, _ := cmd.Flags().GetInt("concurrency")
    rate, _ := cmd.Flags().GetFloat64("rate")
    output, _ := cmd.Flags().GetString("output")
    
    client := http.NewClient(http.DefaultOptions())
    engine := cms.NewEngine()
    engine.LoadBuiltin()
    
    // Add custom fingerprints from flag
    if customFile, _ := cmd.Flags().GetString("fingerprints"); customFile != "" {
        engine.LoadFromFile(customFile)
    }
    
    results := engine.ScanBatch(ctx, client, targets, cms.BatchOptions{
        Concurrency: concurrency,
        RateLimit:   rate,
        Progress: func(done, total int, current string) {
            fmt.Fprintf(os.Stderr, "\r[%d/%d] %s", done, total, current)
        },
    })
    
    // Write output
    return writeOutput(output, results)
}
```

---

## Error Handling

```go
var (
    ErrTargetBlocked      = errors.New("target blocked by security policy")
    ErrTLSVerification    = errors.New("TLS certificate verification failed")
    ErrRateLimited        = errors.New("rate limited by target")
    ErrTimeout            = errors.New("request timeout")
    ErrTooManyRedirects   = errors.New("too many redirects")
    ErrInvalidTarget      = errors.New("invalid target format")
)

func handleScanError(err error) {
    switch {
    case errors.Is(err, cms.ErrTargetBlocked):
        // Security policy violation - log and skip
        log.Printf("Blocked: %v", err)
    case errors.Is(err, cms.ErrTLSVerification):
        // Certificate issue - maybe retry with -insecure?
        log.Printf("TLS error: %v", err)
    case errors.Is(err, context.DeadlineExceeded):
        // Timeout
        log.Printf("Timeout: %v", err)
    default:
        // Other errors
        log.Printf("Scan error: %v", err)
    }
}
```

---

## Testing

```go
func TestCustomScanner(t *testing.T) {
    // Test server
    ts := httptest.NewTLSServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("X-Powered-By", "TestCMS/1.0")
        w.Write([]byte(`<meta name="generator" content="TestCMS 1.0">`))
    }))
    defer ts.Close()
    
    client := http.NewClient(http.Options{
        VerifyTLS: false, // httptest uses self-signed
    })
    
    engine := cms.NewEngine()
    engine.AddFingerprint(cms.Fingerprint{
        Name: "TestCMS",
        Matches: []cms.MatchRule{
            {Type: cms.MatchHeader, Name: "x-powered-by", Pattern: "TestCMS", Weight: 50},
        },
    })
    
    result, err := engine.Scan(context.Background(), client, ts.URL)
    require.NoError(t, err)
    assert.Equal(t, "TestCMS", result.CMS)
    assert.Equal(t, "1.0", result.Version)
    assert.GreaterOrEqual(t, result.Confidence, 50)
}
```

---

## Version Compatibility

| CMSHunter Version | Go Version | API Stability |
|-------------------|------------|---------------|
| v2.x | 1.21+ | Stable (semver) |
| v1.x | 1.19+ | Deprecated |

---

## Related Pages

- [Architecture](Architecture) — Internal package structure
- [Fingerprinting Engine](Fingerprinting-Engine) — Fingerprint format details
- [Configuration](Configuration) — Options reference
- [Contributing](Contributing) — Adding new CMS fingerprints