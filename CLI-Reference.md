# CLI Reference

Complete command-line interface documentation for CMSHunter v2.0.

---

## Synopsis

```bash
cmshunter [flags] -target <url>
cmshunter [flags] -file <targets.txt>
cmshunter [flags] -stdin
```

---

## Global Flags

### Target Selection

| Flag | Shorthand | Description |
|------|-----------|-------------|
| `-target` | `-t` | Single target URL or hostname (e.g., `https://example.com`, `example.com`) |
| `-file` | `-f` | Path to file containing targets (one per line, URL or hostname) |
| `-stdin` | `-i` | Read targets from standard input (one per line) |

**Mutually exclusive:** Only one of `-target`, `-file`, or `-stdin` can be used.

### Concurrency Control

| Flag | Shorthand | Default | Description |
|------|-----------|---------|-------------|
| `-threads` | `-T` | `50` | Maximum concurrent worker goroutines |
| `-rate` | `-r` | `10` | Maximum requests per second **per host** (token bucket) |
| `-burst` | `-b` | `20` | Token bucket burst capacity (allows short bursts above rate) |
| `-timeout` | — | `15s` | HTTP request timeout (duration: `5s`, `30s`, `1m`) |
| `-retries` | — | `2` | Maximum retry attempts for failed requests |

### HTTP Configuration

| Flag | Shorthand | Default | Description |
|------|-----------|---------|-------------|
| `-user-agent` | `-u` | `CMSHunter/2.0` | Custom User-Agent string |
| `-follow-redirects` | — | `true` | Follow HTTP 3xx redirects |
| `-max-redirects` | — | `5` | Maximum redirect hops to follow |
| `-verify-tls` | — | `true` | Verify TLS certificates (disable with `-insecure`) |
| `-insecure` | `-k` | `false` | Skip TLS certificate verification (dangerous) |
| `-http2` | — | `true` | Enable HTTP/2 (disable for compatibility) |

### Fingerprinting Control

| Flag | Shorthand | Default | Description |
|------|-----------|---------|-------------|
| `-min-confidence` | `-c` | `50` | Minimum confidence percentage to include in output (0-100) |
| `-only-confirmed` | — | `false` | Only output results with confidence ≥ 80% |
| `-exclude-cms` | `-e` | — | Comma-separated list of CMS names to exclude from detection |
| `-include-cms` | — | — | Comma-separated list of CMS names to **only** detect (empty = all) |
| `-custom-fingerprints` | — | — | Path to custom fingerprint definition file (YAML) |

### Output Formats

| Flag | Shorthand | Default | Description |
|------|-----------|---------|-------------|
| `-json` | `-j` | — | Write JSON Lines output to file |
| `-csv` | — | — | Write CSV output to file |
| `-md` / `-markdown` | `-m` | — | Write Markdown table output to file |
| `-csv-fields` | — | `target,cms,version,confidence,category,evidence,scan_time,duration_ms,status_code` | Comma-separated list of CSV columns |
| `-progress-interval` | `-p` | `0s` | Progress update interval (e.g., `5s`, `30s`, `0s` = disabled) |
| `-quiet` | `-q` | `false` | Suppress progress and summary, only errors |
| `-debug` | `-d` | `false` | Enable debug logging (request/response details) |
| `-no-color` | — | `false` | Disable ANSI color codes in output |
| `-resume` | — | `false` | Resume from existing output file (skip already-scanned targets) |

### Security Controls

| Flag | Shorthand | Default | Description |
|------|-----------|---------|-------------|
| `-allow-private-ips` | — | `false` | Allow scanning RFC1918 private addresses (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) |
| `-allow-loopback` | — | `false` | Allow scanning loopback addresses (127.0.0.0/8, ::1) |
| `-allow-link-local` | — | `false` | Allow scanning link-local addresses (169.254.0.0/16, fe80::/10) |
| `-allow-multicast` | — | `false` | Allow scanning multicast addresses (224.0.0.0/4, ff00::/8) |
| `-allow-cloud-metadata` | — | `false` | Allow scanning cloud metadata endpoints (169.254.169.254, etc.) |
| `-allowed-redirect-domains` | — | — | Comma-separated domains allowed for redirects (empty = same domain only) |
| `-fail-on-unknown` | — | `false` | Exit with code 1 if any target has no CMS detected |

### Utility

| Flag | Shorthand | Default | Description |
|------|-----------|---------|-------------|
| `-config` | — | — | Path to YAML configuration file |
| `-version` | `-V` | `false` | Print version and exit |
| `-help` | `-h` | `false` | Show help message |
| `-list-cms` | `-l` | `false` | List all supported CMS fingerprints and exit |

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success (all targets scanned) |
| `1` | Error (invalid args, config, or `-fail-on-unknown` triggered) |
| `2` | Interrupted (SIGINT/SIGTERM) |
| `3` | Partial failure (some targets failed, see stderr) |

---

## Usage Examples

### Basic Scanning

```bash
# Single target
cmshunter -target https://example.com

# Single target with JSON output
cmshunter -t https://example.com -j result.jsonl

# Multiple targets from file
cmshunter -f targets.txt -j results.jsonl -csv results.csv

# From stdin
cat urls.txt | cmshunter -i -j results.jsonl
```

### Concurrency Tuning

```bash
# Fast scan (internal network)
cmshunter -f targets.txt -T 200 -r 50 -b 100 --timeout 5s

# Slow/polite scan (external)
cmshunter -f targets.txt -T 5 -r 0.5 -b 1 --timeout 30s

# Maximum throughput (unlimited rate per host)
cmshunter -f targets.txt -T 500 -r 0 -b 1000
```

### Fingerprint Filtering

```bash
# Only high-confidence results
cmshunter -f targets.txt -c 80

# Only confirmed detections
cmshunter -f targets.txt --only-confirmed

# Exclude WordPress and Drupal
cmshunter -f targets.txt -e "WordPress,Drupal"

# Only scan for specific CMS
cmshunter -f targets.txt --include-cms "WordPress,Joomla"

# Use custom fingerprints
cmshunter -f targets.txt --custom-fingerprints ./my-fingerprints.yaml
```

### Output Control

```bash
# All formats
cmshunter -f targets.txt -j out.jsonl -csv out.csv -m out.md

# Custom CSV columns
cmshunter -f targets.txt -csv out.csv \
  --csv-fields "target,cms,version,confidence,status_code,redirect_chain"

# Live progress every 5 seconds
cmshunter -f targets.txt -p 5s

# Quiet mode (CI/CD)
cmshunter -f targets.txt -q -j results.jsonl

# Debug mode
cmshunter -t https://example.com -d
```

### Security Overrides

```bash
# Scan internal network (RFC1918)
cmshunter -f internal.txt --allow-private-ips

# Scan localhost services
cmshunter -t http://localhost:8080 --allow-loopback

# Custom redirect domain allowlist
cmshunter -f targets.txt --allowed-redirect-domains "example.com,cdn.example.com"

# Fail build on unknown CMS
cmshunter -f staging.txt --fail-on-unknown
```

### Configuration File

```bash
# Use config file
cmshunter -config ./config.yaml -f targets.txt

# Override config with flags
cmshunter -config ./config.yaml -T 100 -f targets.txt
```

### Resume Interrupted Scan

```bash
# First run (interrupted)
cmshunter -f huge-list.txt -j results.jsonl

# Resume (skips targets already in results.jsonl)
cmshunter -f huge-list.txt -j results.jsonl --resume
```

### Utility Commands

```bash
# Show version
cmshunter -V
# CMSHunter v2.0.0 (commit: abc1234, built: 2024-12-15)

# List all supported CMS
cmshunter -l
# WordPress, Drupal, Joomla, Magento, Shopify, ...

# Show help
cmshunter -h
```

---

## Target Format

Targets in `-file` or `-stdin` accept:

```
https://example.com
http://example.com
example.com              # defaults to https://
sub.example.com/path     # path preserved
192.168.1.100            # IP address
192.168.1.100:8080       # IP with port
[2001:db8::1]            # IPv6 (brackets required)
[2001:db8::1]:8443       # IPv6 with port
```

Lines starting with `#` are comments and ignored. Empty lines ignored.

---

## Output Format Details

### JSON Lines (`.jsonl`)

One JSON object per line. See [Output Formats](Output-Formats) for schema.

### CSV (`.csv`)

RFC 4180 compliant. Headers written on first line. See `-csv-fields` for columns.

### Markdown (`.md`)

GitHub-flavored markdown table. Human-readable summary.

---

## Signal Handling

| Signal | Behavior |
|--------|----------|
| `SIGINT` (Ctrl+C) | Graceful shutdown: finishes current requests, writes partial output, exits code 2 |
| `SIGTERM` | Same as SIGINT |
| `SIGHUP` | Reload config file (if `-config` used) |

---

## Related Pages

- [Quick Start](Quick-Start) — Common workflows
- [Configuration](Configuration) — Config file and environment variables
- [Output Formats](Output-Formats) — Detailed format specifications
- [Security Model](Security-Model) — Security constraints explained