# Configuration

Complete reference for all CMSHunter configuration options via CLI flags, environment variables, and configuration files.

---

## Configuration Precedence

Priority (highest → lowest):

1. **CLI flags** — Direct command-line arguments
2. **Environment variables** — `CMSHUNTER_*` prefixed
3. **Config file** — `~/.config/cmshunter/config.yaml` or `-config` flag
4. **Defaults** — Built-in sensible defaults

---

## Configuration File

### Location

```bash
# Default locations (checked in order)
~/.config/cmshunter/config.yaml
~/.cmshunter.yaml
./cmshunter.yaml
```

### Example Config File

```yaml
# ~/.config/cmshunter/config.yaml
general:
  threads: 50
  rate: 10          # requests/second per host
  burst: 20         # token bucket burst
  timeout: 15       # seconds
  retries: 2
  user_agent: "CMSHunter/2.0 (+https://github.com/BlackRootSec/cmshunter)"
  follow_redirects: true
  max_redirects: 5
  verify_tls: true
  insecure_skip_verify: false

dns:
  cache_size: 10000
  cache_ttl: 300
  resolvers:        # custom DNS servers (optional)
    - "1.1.1.1"
    - "8.8.8.8"
  timeout: 5

http:
  max_idle_conns: 1000
  max_idle_conns_per_host: 100
  max_conns_per_host: 100
  idle_conn_timeout: 90
  tls_handshake_timeout: 10
  expect_continue_timeout: 1
  disable_compression: true
  disable_keep_alives: false

fingerprint:
  min_confidence: 50
  only_confirmed: false
  exclude_cms: []
  include_cms: []       # empty = all
  custom_fingerprints:  # path to custom fingerprint file
    - "./custom-fingerprints.yaml"

output:
  json: ""
  csv: ""
  markdown: ""
  csv_fields: "target,cms,version,confidence,category,evidence,scan_time,duration_ms,status_code"
  progress_interval: "0s"  # 0 = disabled
  quiet: false
  debug: false
  colors: true

security:
  allow_private_ips: false
  allow_loopback: false
  allow_link_local: false
  allow_multicast: false
  allow_cloud_metadata: false
  max_redirect_hops: 10
  allowed_redirect_domains: []  # empty = same domain only

performance:
  worker_pool_size: 0      # 0 = auto (runtime.GOMAXPROCS * 2)
  dns_workers: 0           # 0 = auto
  http2: true
  connection_reuse: true
```

---

## CLI Flags Reference

### Target Specification

| Flag | Env Var | Type | Default | Description |
|------|---------|------|---------|-------------|
| `-target` | `CMSHUNTER_TARGET` | string | — | Single target URL or hostname |
| `-file` | `CMSHUNTER_FILE` | string | — | File with targets (one per line) |
| `-stdin` | `CMSHUNTER_STDIN` | bool | false | Read targets from stdin |

### Concurrency & Rate Limiting

| Flag | Env Var | Type | Default | Description |
|------|---------|------|---------|-------------|
| `-threads` | `CMSHUNTER_THREADS` | int | 50 | Max concurrent workers |
| `-rate` | `CMSHUNTER_RATE` | float | 10 | Requests/second per host |
| `-burst` | `CMSHUNTER_BURST` | int | 20 | Token bucket burst capacity |
| `-timeout` | `CMSHUNTER_TIMEOUT` | duration | 15s | HTTP request timeout |
| `-retries` | `CMSHUNTER_RETRIES` | int | 2 | Max retry attempts |

### HTTP Behavior

| Flag | Env Var | Type | Default | Description |
|------|---------|------|---------|-------------|
| `-user-agent` | `CMSHUNTER_USER_AGENT` | string | `CMSHunter/2.0` | Custom User-Agent |
| `-follow-redirects` | `CMSHUNTER_FOLLOW_REDIRECTS` | bool | true | Follow HTTP redirects |
| `-max-redirects` | `CMSHUNTER_MAX_REDIRECTS` | int | 5 | Max redirect hops |
| `-verify-tls` | `CMSHUNTER_VERIFY_TLS` | bool | true | Verify TLS certificates |
| `-insecure` | `CMSHUNTER_INSECURE` | bool | false | Skip TLS verification |

### Fingerprinting

| Flag | Env Var | Type | Default | Description |
|------|---------|------|---------|-------------|
| `-min-confidence` | `CMSHUNTER_MIN_CONFIDENCE` | int | 50 | Minimum confidence % to report |
| `-only-confirmed` | `CMSHUNTER_ONLY_CONFIRMED` | bool | false | Only show ≥80% confidence |
| `-exclude-cms` | `CMSHUNTER_EXCLUDE_CMS` | string | — | Comma-separated CMS to exclude |
| `-include-cms` | `CMSHUNTER_INCLUDE_CMS` | string | — | Comma-separated CMS to include |
| `-custom-fingerprints` | `CMSHUNTER_CUSTOM_FINGERPRINTS` | string | — | Path to custom fingerprint file |

### Output

| Flag | Env Var | Type | Default | Description |
|------|---------|------|---------|-------------|
| `-json` | `CMSHUNTER_JSON` | string | — | JSON Lines output file |
| `-csv` | `CMSHUNTER_CSV` | string | — | CSV output file |
| `-md` / `-markdown` | `CMSHUNTER_MARKDOWN` | string | — | Markdown output file |
| `-csv-fields` | `CMSHUNTER_CSV_FIELDS` | string | see below | CSV column selection |
| `-progress-interval` | `CMSHUNTER_PROGRESS_INTERVAL` | duration | 0s | Progress update interval |
| `-quiet` | `CMSHUNTER_QUIET` | bool | false | Suppress non-essential output |
| `-debug` | `CMSHUNTER_DEBUG` | bool | false | Enable debug logging |
| `-no-color` | `CMSHUNTER_NO_COLOR` | bool | false | Disable colored output |

**Default CSV Fields:**
```
target,cms,version,confidence,category,evidence,scan_time,duration_ms,status_code
```

**Available CSV Fields:**
```
target,url,cms,version,confidence,category,evidence,evidence_types,
scan_time,duration_ms,status_code,redirect_chain,headers,cookies,tls_info
```

### Security

| Flag | Env Var | Type | Default | Description |
|------|---------|------|---------|-------------|
| `-allow-private-ips` | `CMSHUNTER_ALLOW_PRIVATE_IPS` | bool | false | Allow RFC1918 addresses |
| `-allow-loopback` | `CMSHUNTER_ALLOW_LOOPBACK` | bool | false | Allow 127.0.0.0/8, ::1 |
| `-allow-link-local` | `CMSHUNTER_ALLOW_LINK_LOCAL` | bool | false | Allow 169.254.0.0/16, fe80::/10 |
| `-allow-multicast` | `CMSHUNTER_ALLOW_MULTICAST` | bool | false | Allow 224.0.0.0/4, ff00::/8 |
| `-allow-cloud-metadata` | `CMSHUNTER_ALLOW_CLOUD_METADATA` | bool | false | Allow cloud metadata IPs |
| `-allowed-redirect-domains` | `CMSHUNTER_ALLOWED_REDIRECT_DOMAINS` | string | — | Comma-separated allowed redirect domains |

### General

| Flag | Env Var | Type | Default | Description |
|------|---------|------|---------|-------------|
| `-config` | `CMSHUNTER_CONFIG` | string | — | Path to config file |
| `-version` | — | bool | false | Show version and exit |
| `-help` | — | bool | false | Show help |
| `-list-cms` | — | bool | false | List all supported CMS |
| `-resume` | `CMSHUNTER_RESUME` | bool | false | Resume from output file |
| `-fail-on-unknown` | `CMSHUNTER_FAIL_ON_UNKNOWN` | bool | false | Exit code 1 if unknown CMS |

---

## Environment Variables

All CLI flags have corresponding `CMSHUNTER_*` environment variables (uppercase, dashes → underscores):

```bash
export CMSHUNTER_THREADS=100
export CMSHUNTER_RATE=20
export CMSHUNTER_JSON=results.jsonl
export CMSHUNTER_VERIFY_TLS=false
export CMSHUNTER_MIN_CONFIDENCE=70
cmshunter -file targets.txt
```

---

## Custom Fingerprints

### Fingerprint File Format (YAML)

```yaml
# custom-fingerprints.yaml
fingerprints:
  - name: "MyCustomCMS"
    version: "1.0"
    category: "Custom"
    website: "https://mycms.example.com"
    matches:
      - type: "header"
        name: "x-powered-by"
        pattern: "MyCustomCMS"
        weight: 30
        version_pattern: "MyCustomCMS/([0-9.]+)"
      - type: "meta"
        name: "generator"
        pattern: "MyCustomCMS"
        weight: 35
      - type: "path"
        path: "/mycms/admin"
        status: 200
        weight: 25
      - type: "body"
        pattern: "MyCustomCMS"
        weight: 15
      - type: "cookie"
        name: "mycms_session"
        weight: 10
      - type: "script"
        pattern: "mycms\.js"
        weight: 10
      - type: "tls"
        pattern: "mycms"
        weight: 5
```

### Match Types

| Type | Description | Fields |
|------|-------------|--------|
| `header` | HTTP response header | `name`, `pattern`, `version_pattern`, `weight` |
| `meta` | HTML meta tag | `name`/`property`, `pattern`, `version_pattern`, `weight` |
| `path` | Accessible path | `path`, `status`, `weight` |
| `body` | Response body regex | `pattern`, `weight` |
| `cookie` | Set-Cookie header | `name`, `pattern`, `weight` |
| `script` | Script src attribute | `pattern`, `weight` |
| `tls` | TLS certificate fields | `pattern`, `weight` |

---

## Advanced Configuration Examples

### High-Speed Internal Scan

```yaml
# config-fast.yaml
general:
  threads: 200
  rate: 50
  burst: 100
  timeout: 5
  retries: 1
  verify_tls: false
  follow_redirects: false

dns:
  cache_size: 50000
  cache_ttl: 600

security:
  allow_private_ips: true
  allow_loopback: true
```

```bash
cmshunter -config config-fast.yaml -file internal.txt -json fast.jsonl
```

### Stealth/Polite External Scan

```yaml
# config-stealth.yaml
general:
  threads: 5
  rate: 0.5
  burst: 1
  timeout: 30
  retries: 3
  user_agent: "Mozilla/5.0 (compatible; CMSHunter/2.0)"
  verify_tls: true
  follow_redirects: true
  max_redirects: 3

fingerprint:
  min_confidence: 70
  only_confirmed: true

output:
  progress_interval: "10s"
  quiet: true
```

```bash
cmshunter -config config-stealth.yaml -file external.txt -json stealth.jsonl
```

### CI/CD Pipeline Config

```yaml
# config-ci.yaml
general:
  threads: 20
  rate: 5
  timeout: 10
  verify_tls: true

fingerprint:
  min_confidence: 80
  only_confirmed: true

output:
  json: "cmshunter-results.jsonl"
  csv: "cmshunter-results.csv"
  quiet: true
  colors: false
```

```bash
# In CI pipeline
cmshunter -config config-ci.yaml -file staging-urls.txt
# Check exit code
if [ $? -eq 1 ]; then
  echo "Unexpected CMS detected!"
  exit 1
fi
```

---

## Configuration Validation

```bash
# Validate config file syntax
cmshunter -config config.yaml -version

# Show effective configuration (after all merges)
cmshunter -config config.yaml -target https://example.com -debug 2>&1 | head -50
```

---

## Related Pages

- [CLI Reference](CLI-Reference) — Detailed flag documentation
- [Performance Tuning](Performance-Tuning) — Optimization guide
- [Security Model](Security-Model) — Security constraints
- [API Module Usage](API-Module-Usage) — Programmatic configuration