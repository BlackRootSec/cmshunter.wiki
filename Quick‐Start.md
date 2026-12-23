# Quick Start

Get your first CMS scan running in under 30 seconds.

---

## Single Target Scan

```bash
# Basic scan (terminal output)
cmshunter -target https://example.com

# With JSON output
cmshunter -target https://example.com -json results.jsonl

# Verbose (shows progress, headers matched)
cmshunter -target https://example.com -v
```

### Expected Output

```
CMSHunter v2.0.0 — Advanced CMS Detection Framework
═══════════════════════════════════════════════════════

[1/1] Scanning https://example.com
  ████████████████████████████████████████ 100%

┌──────────────────┬───────────┬────────────┬────────────────────┐
│ Target           │ CMS       │ Confidence │ Evidence           │
├──────────────────┼───────────┼────────────┼────────────────────┤
│ example.com      │ WordPress │ 94%        │ Generator, Paths,  │
│                  │ 6.5.2     │            │ Headers, Cookies   │
└──────────────────┴───────────┴────────────┴────────────────────┘

Scan completed in 1.23s — 1 target, 1 identified
Results saved to results.jsonl
```

---

## Multiple Targets (File Input)

### Create Target File

```bash
# One target per line (URL or hostname)
cat > targets.txt << 'EOF'
https://example.com
https://wordpress.org
https://drupal.org
joomla.org
http://localhost:8080
EOF
```

### Run Batch Scan

```bash
# Concurrent scan with 50 threads (default)
cmshunter -file targets.txt -json results.jsonl -csv results.csv

# Custom concurrency
cmshunter -file targets.txt -threads 100 -rate 20 -json results.jsonl

# Resume interrupted scan (skips already-scanned in output)
cmshunter -file targets.txt -json results.jsonl -resume
```

---

## Output Formats

```bash
# JSON Lines (one JSON object per line)
cmshunter -file targets.txt -json results.jsonl

# CSV (spreadsheet compatible)
cmshunter -file targets.txt -csv results.csv

# Markdown table (human readable)
cmshunter -file targets.txt -md results.md

# All formats at once
cmshunter -file targets.txt -json results.jsonl -csv results.csv -md results.md
```

### JSON Output Example

```json
{
  "target": "https://example.com",
  "cms": "WordPress",
  "version": "6.5.2",
  "confidence": 94,
  "category": "Confirmed",
  "evidence": [
    {"type": "meta", "name": "generator", "value": "WordPress 6.5.2", "weight": 35},
    {"type": "path", "path": "/wp-login.php", "status": 200, "weight": 25},
    {"type": "header", "name": "x-powered-by", "value": "WordPress", "weight": 20},
    {"type": "cookie", "name": "wordpress_test_cookie", "value": "WP+Cookie+check", "weight": 15}
  ],
  "scan_time": "2024-12-15T10:30:45Z",
  "duration_ms": 1230,
  "status_code": 200,
  "redirect_chain": ["https://example.com"]
}
```

---

## Common Workflows

### 1. Asset Inventory (Internal Network)

```bash
# Scan internal CIDR (requires DNS resolution)
cmshunter -file internal-hosts.txt \
  -threads 20 \
  -rate 5 \
  -timeout 30 \
  -json inventory.jsonl \
  -v
```

### 2. Continuous Monitoring (Cron)

```bash
# Daily scan with timestamped output
cmshunter -file production-hosts.txt \
  -json "monitoring/$(date +%F).jsonl" \
  -rate 10 \
  -threads 30
```

### 3. CI/CD Pipeline Check

```bash
# Fail build if unexpected CMS detected
cmshunter -file staging-urls.txt \
  -json results.jsonl \
  -only-confirmed \
  -fail-on-unknown
```

### 4. Large-Scale Reconnaissance

```bash
# 10,000 targets with aggressive tuning
cmshunter -file huge-list.txt \
  -threads 200 \
  -rate 50 \
  -burst 100 \
  -timeout 10 \
  -json results.jsonl \
  -progress-interval 5s
```

---

## Filtering & Output Control

```bash
# Only show confirmed detections (≥80% confidence)
cmshunter -file targets.txt -only-confirmed

# Include probable (50-79%)
cmshunter -file targets.txt -min-confidence 50

# Exclude specific CMS
cmshunter -file targets.txt -exclude-cms "WordPress,Drupal"

# Only output targets with CMS detected
cmshunter -file targets.txt -has-cms

# Custom fields in CSV
cmshunter -file targets.txt -csv results.csv \
  -csv-fields "target,cms,version,confidence,status_code"
```

---

## Real-Time Monitoring

```bash
# Live progress updates every 2 seconds
cmshunter -file targets.txt -progress-interval 2s

# Quiet mode (only final summary)
cmshunter -file targets.txt -quiet

# Debug mode (full HTTP request/response logs)
cmshunter -target https://example.com -debug
```

---

## Next Steps

- [Configuration](Configuration) — All tuning parameters
- [CLI Reference](CLI-Reference) — Complete flag list
- [Output Formats](Output-Formats) — Detailed format specifications
- [Performance Tuning](Performance-Tuning) — Scaling for large scans