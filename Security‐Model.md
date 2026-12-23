# Security Model

CMSHunter's security architecture, threat model, and safety constraints for authorized asset inventory.

---

## Design Principles

### Safe by Default

CMSHunter is designed for **authorized asset inventory only**. It uses only safe HTTP methods (GET/HEAD), performs no authentication, no brute-force, no exploitation, and no destructive actions.

### Defense in Depth

Multiple independent security layers prevent misuse:

1. **Transport Security** — TLS verification enforced by default
2. **Network Boundaries** — Private/link-local/multicast/cloud metadata IPs blocked
3. **Redirect Controls** — Scope-limited redirect following
4. **Rate Limiting** — Per-host token bucket prevents abuse
5. **No Intrusive Methods** — Only GET/HEAD, no POST/PUT/DELETE
6. **No Authentication** — Never sends credentials, never attempts login

---

## Threat Model

### Assets Protected

| Asset | Protection |
|-------|------------|
| Target infrastructure | Rate limiting, safe methods only |
| Internal networks | Private IP blocking (default) |
| Cloud metadata endpoints | Explicit blocklist |
| User's own systems | No credential handling, no exploit code |
| Scan integrity | TLS verification, redirect limits |

### Threats Mitigated

| Threat | Mitigation |
|--------|------------|
| SSRF via redirect | Redirect domain allowlist, hop limit |
| Internal network scanning | RFC1918/loopback/link-local blocked by default |
| Cloud metadata access | Metadata IP blocklist |
| Amplification/DoS | Per-host rate limiting, burst control |
| TLS MITM | Certificate verification enforced |
| Credential leakage | No auth mechanisms implemented |
| Unauthorized scanning | Explicit opt-in for sensitive targets |

### Threats NOT Mitigated

| Threat | Reason |
|--------|--------|
| Target server DoS | Rate limiting helps but not guaranteed; user must tune |
| Network-level interception | Requires TLS + network controls outside scope |
| Fingerprint evasion | CMS can hide identifiers; not a security boundary |
| Supply chain | Standard Go module verification applies |

---

## Network Boundary Controls

### Blocked by Default

```go
// Internal: internal/domain/domain.go

var blockedIPRanges = []string{
    // RFC1918 Private
    "10.0.0.0/8",
    "172.16.0.0/12",
    "192.168.0.0/16",
    
    // Loopback
    "127.0.0.0/8",
    "::1/128",
    
    // Link-local
    "169.254.0.0/16",
    "fe80::/10",
    
    // Multicast
    "224.0.0.0/4",
    "ff00::/8",
    
    // Cloud Metadata
    "169.254.169.254/32",      // AWS/GCP/Azure
    "169.254.169.250/32",      // Azure IMDS
    "169.254.169.251/32",      // Azure
    "169.254.169.253/32",      // GCP
    "169.254.169.252/32",      // Oracle
    "fd00::/8",                 // ULA (often used for metadata)
}
```

### Override Flags

| Flag | Allows |
|------|--------|
| `--allow-private-ips` | RFC1918 (10/8, 172.16/12, 192.168/16) |
| `--allow-loopback` | 127.0.0.0/8, ::1 |
| `--allow-link-local` | 169.254.0.0/16, fe80::/10 |
| `--allow-multicast` | 224.0.0.0/4, ff00::/8 |
| `--allow-cloud-metadata` | 169.254.169.254, etc. |

**⚠️ Warning:** Only enable these for authorized internal asset inventory. Never enable for external reconnaissance.

---

## Redirect Security

### Default Behavior

- Maximum 5 redirect hops
- Redirects only followed within same registered domain
- Cross-domain redirects blocked

### Configuration

```yaml
# Config file
general:
  follow_redirects: true
  max_redirects: 5

security:
  allowed_redirect_domains: []  # Empty = same domain only
```

### Custom Allowlist

```bash
# Allow specific cross-domain redirects
cmshunter -target https://example.com \
  --allowed-redirect-domains "cdn.example.com,assets.example.com,example.net"
```

**Security Note:** Cross-domain redirects can leak information or lead to SSRF. Only allowlist domains you control.

---

## TLS Security

### Default: Strict Verification

```go
// internal/http/http.go
tlsConfig := &tls.Config{
    MinVersion:         tls.VersionTLS12,
    InsecureSkipVerify: false,  // NEVER true by default
    // Certificates verified against system CA pool
}
```

### Override (Dangerous)

```bash
# ONLY for testing against self-signed certs in controlled environments
cmshunter -target https://internal.dev --insecure
# OR
cmshunter -target https://internal.dev -verify-tls=false
```

**⚠️ Never use `--insecure` against production or external targets.**

### Supported TLS Versions

| Version | Supported |
|---------|-----------|
| TLS 1.3 | ✅ Preferred |
| TLS 1.2 | ✅ Minimum |
| TLS 1.1 | ❌ Disabled |
| TLS 1.0 | ❌ Disabled |
| SSLv3 | ❌ Disabled |

### Certificate Pinning (Advanced)

For high-security environments, implement custom HTTP client with pinning via [API Module](API-Module-Usage).

---

## Rate Limiting & DoS Prevention

### Per-Host Token Bucket

```go
// internal/http/http.go
type HostLimiter struct {
    mu       sync.Mutex
    tokens   float64
    rate     float64  // tokens/second
    burst    int      // max tokens
    last     time.Time
}

func (h *HostLimiter) Take() {
    // Refill tokens based on elapsed time
    // Block if tokens < 1
}
```

### Global Worker Pool

```go
// Bounded semaphore prevents unbounded concurrency
sem := semaphore.NewWeighted(int64(maxWorkers))

// Each worker acquires before request
sem.Acquire(ctx, 1)
defer sem.Release(1)
```

### Configuration Impact

| Setting | Security Effect |
|---------|-----------------|
| `-rate 10` | Max 10 req/s per host |
| `-burst 20` | Allows short bursts to 20 |
| `-threads 50` | Max 50 concurrent total |
| `-timeout 15s` | Prevents hung connections |

---

## Input Validation

### Target Sanitization

```go
// internal/domain/domain.go

func ParseTarget(input string) (*Target, error) {
    // 1. Parse URL or add https://
    // 2. Validate hostname (RFC 1123)
    // 3. Resolve IP
    // 4. Check against blocklists
    // 5. Validate port (1-65535)
    // 6. Reject if blocked and not allowed
}
```

### Rejected Inputs

- Invalid hostnames (underscores, length > 253)
- IP addresses in blocklist (unless allowed)
- Ports outside 1-65535
- Non-HTTP/HTTPS schemes
- Unicode homograph attacks (punycode decoded)

---

## Output Safety

### No Sensitive Data in Output

CMSHunter **never** outputs:

- Response bodies (only fingerprints)
- Authorization headers
- Cookie values (only names for fingerprinting)
- Full redirect chains with query params (sanitized)
- TLS private keys (never accessed)

### Evidence Redaction

```json
{
  "evidence": [
    {
      "type": "cookie",
      "name": "session_id",
      "value": "REDACTED",  // Never actual value
      "weight": 10
    }
  ]
}
```

---

## Secure Deployment Guidelines

### For Internal Asset Inventory

```bash
# Authorized internal scan
cmshunter -file internal-hosts.txt \
  --allow-private-ips \
  --allow-loopback \
  -rate 20 \
  -threads 50 \
  -json internal-inventory.jsonl
```

### For External Authorized Scanning

```bash
# External targets you own/manage
cmshunter -file external-targets.txt \
  -rate 5 \
  -threads 20 \
  -timeout 30s \
  -json external-inventory.jsonl
```

### CI/CD Pipeline

```yaml
# .github/workflows/cmshunter.yml
- name: CMS Inventory Check
  run: |
    cmshunter -file staging-urls.txt \
      --fail-on-unknown \
      -only-confirmed \
      -json results.jsonl \
      -q
```

### Container Security

```dockerfile
# Non-root, read-only filesystem
FROM gcr.io/distroless/static:nonroot
COPY cmshunter /
USER 65532:65532
ENTRYPOINT ["/cmshunter"]
```

---

## Vulnerability Reporting

If you discover a security issue in CMSHunter:

1. **Do not** open a public issue
2. Email: security@blackrootsec.com
3. Include: Description, reproduction steps, impact assessment
4. We follow coordinated disclosure (90-day default)

---

## Compliance Notes

### Not Suitable For

- ❌ Unauthorized scanning
- ❌ Vulnerability exploitation
- ❌ Brute-force or credential testing
- ❌ Denial of service testing
- ❌ PCI DSS ASV scanning (not a vulnerability scanner)

### Suitable For

- ✅ Authorized asset inventory
- ✅ CMS identification for patch management
- ✅ Shadow IT discovery (authorized)
- ✅ Compliance documentation
- ✅ DevSecOps pipeline checks

---

## Related Pages

- [Configuration](Configuration) — Security-related flags
- [CLI Reference](CLI-Reference) — All security flags
- [Architecture](Architecture) — Security implementation details
- [API Module Usage](API-Module-Usage) — Custom security controls