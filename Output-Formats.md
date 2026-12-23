# Output Formats

Detailed specifications for all CMSHunter output formats.

---

## JSON Lines (`.jsonl`)

### Format

One valid JSON object per line. Stream-friendly for piping to `jq`, `ndjson` tools, or log aggregators.

### Schema

```json
{
  "target": "string",           // Original target input
  "url": "string",              // Final URL after redirects
  "cms": "string|null",         // Detected CMS name (null if unknown)
  "version": "string|null",     // Detected version (null if unknown)
  "confidence": "integer",      // Confidence percentage (0-100)
  "category": "string",         // "Confirmed" | "Probable" | "Possible" | "Unknown"
  "evidence": [                 // Array of evidence objects
    {
      "type": "string",         // "header" | "meta" | "path" | "body" | "cookie" | "script" | "tls"
      "name": "string|null",    // Header name, meta name, cookie name, etc.
      "path": "string|null",    // For path type
      "pattern": "string|null", // Matched pattern
      "value": "string|null",   // Matched value
      "weight": "integer"       // Weight contributed to confidence
    }
  ],
  "scan_time": "string",        // RFC3339 timestamp (e.g., "2024-12-15T10:30:45Z")
  "duration_ms": "integer",     // Scan duration in milliseconds
  "status_code": "integer",     // Final HTTP status code
  "redirect_chain": ["string"], // Array of redirect URLs
  "headers": "object|null",     // Key response headers (when -debug)
  "cookies": "array|null",      // Set-Cookie headers (when -debug)
  "tls_info": "object|null"     // TLS certificate info (when -debug)
}
```

### Example Output

```json
{"target":"https://example.com","url":"https://example.com/","cms":"WordPress","version":"6.5.2","confidence":94,"category":"Confirmed","evidence":[{"type":"meta","name":"generator","pattern":"WordPress","value":"WordPress 6.5.2","weight":35},{"type":"path","path":"/wp-login.php","pattern":null,"value":"200","weight":25},{"type":"header","name":"x-powered-by","pattern":"WordPress","value":"WordPress","weight":20},{"type":"cookie","name":"wordpress_test_cookie","pattern":null,"value":"WP+Cookie+check","weight":15}],"scan_time":"2024-12-15T10:30:45Z","duration_ms":1230,"status_code":200,"redirect_chain":["https://example.com"]}
{"target":"https://unknown-site.com","url":"https://unknown-site.com/","cms":null,"version":null,"confidence":0,"category":"Unknown","evidence":[],"scan_time":"2024-12-15T10:30:46Z","duration_ms":890,"status_code":200,"redirect_chain":["https://unknown-site.com"]}
```

### Processing with jq

```bash
# Pretty print
cmshunter -f targets.txt -j - | jq .

# Filter confirmed only
cmshunter -f targets.txt -j - | jq 'select(.category == "Confirmed")'

# Extract CMS names
cmshunter -f targets.txt -j - | jq -r '.cms // "Unknown"'

# Count by CMS
cmshunter -f targets.txt -j - | jq -r '.cms // "Unknown"' | sort | uniq -c | sort -rn

# Average confidence by CMS
cmshunter -f targets.txt -j - | jq -s 'group_by(.cms) | map({cms: .[0].cms, avg_confidence: (map(.confidence) | add/length), count: length})'

# Export to CSV with jq
cmshunter -f targets.txt -j - | jq -r '[.target, .cms // "Unknown", .version // "", .confidence, .category] | @csv'
```

---

## CSV (`.csv`)

### Format

RFC 4180 compliant CSV with header row. Compatible with Excel, Google Sheets, pandas, etc.

### Default Columns

```csv
target,cms,version,confidence,category,evidence,scan_time,duration_ms,status_code
```

### Custom Columns (`-csv-fields`)

| Field | Description | Example |
|-------|-------------|---------|
| `target` | Original input target | `https://example.com` |
| `url` | Final URL after redirects | `https://example.com/` |
| `cms` | Detected CMS name | `WordPress` |
| `version` | Detected version | `6.5.2` |
| `confidence` | Confidence percentage | `94` |
| `category` | Confidence category | `Confirmed` |
| `evidence` | Evidence summary (semicolon-separated) | `meta:generator(35);path:/wp-login.php(25)` |
| `evidence_types` | Types of evidence found | `meta,path,header,cookie` |
| `scan_time` | RFC3339 timestamp | `2024-12-15T10:30:45Z` |
| `duration_ms` | Scan duration ms | `1230` |
| `status_code` | HTTP status | `200` |
| `redirect_chain` | Redirect URLs (pipe-separated) | `https://example.com\|https://www.example.com` |
| `headers` | Key headers (JSON) | `{"x-powered-by":"WordPress"}` |
| `cookies` | Cookies (JSON) | `[{"name":"wp_test","value":"..."}]` |
| `tls_info` | TLS cert info (JSON) | `{"issuer":"Let's Encrypt","san":["example.com"]}` |

### Example Output

```csv
target,cms,version,confidence,category,evidence,scan_time,duration_ms,status_code
https://example.com,WordPress,6.5.2,94,Confirmed,"meta:generator(35);path:/wp-login.php(25);header:x-powered-by(20);cookie:wordpress_test_cookie(15)",2024-12-15T10:30:45Z,1230,200
https://drupal.org,Drupal,10.2.1,87,Confirmed,"meta:generator(35);path:/user/login(25);header:x-drupal-cache(15);body:Drupal.settings(15)",2024-12-15T10:30:47Z,980,200
https://unknown-site.com,,0,Unknown,,2024-12-15T10:30:48Z,890,200
```

### Processing CSV

```bash
# View in terminal
cmshunter -f targets.txt -csv - | column -t -s,

# Load in Python/pandas
import pandas as pd
df = pd.read_csv('results.csv')

# Filter with awk
cmshunter -f targets.txt -csv - | awk -F, '$4 >= 80'

# Convert to JSON
cmshunter -f targets.txt -csv - | csvtojson
```

---

## Markdown (`.md`)

### Format

GitHub-flavored markdown table with summary statistics.

### Example Output

```markdown
# CMSHunter Scan Results

**Scan Time:** 2024-12-15T10:30:45Z
**Duration:** 12.3s
**Targets:** 100
**Identified:** 87
**Unknown:** 13

## Results

| Target | CMS | Version | Confidence | Category | Evidence |
|--------|-----|---------|------------|----------|----------|
| https://example.com | WordPress | 6.5.2 | 94% | Confirmed | Generator, Paths, Headers, Cookies |
| https://drupal.org | Drupal | 10.2.1 | 87% | Confirmed | Generator, Paths, Headers, Body |
| https://shopify.com | Shopify | 2024.1 | 92% | Confirmed | Headers, Cookies, Scripts, TLS |
| https://unknown-site.com | — | — | 0% | Unknown | — |

## Summary by CMS

| CMS | Count | Avg Confidence |
|-----|-------|----------------|
| WordPress | 34 | 89% |
| Drupal | 12 | 82% |
| Shopify | 8 | 91% |
| Joomla | 7 | 78% |
| Magento | 5 | 85% |
| Unknown | 13 | 0% |
```

---

## Streaming Output

All formats support streaming (writing incrementally as results complete):

```bash
# Stream JSON to file and stdout
cmshunter -f huge.txt -j results.jsonl | tee live.jsonl

# Stream to processing pipeline
cmshunter -f targets.txt -j - | jq -c 'select(.confidence >= 80)' > high-confidence.jsonl

# Stream CSV to database
cmshunter -f targets.txt -csv - | psql -c "COPY scans FROM STDIN CSV HEADER"
```

---

## Output Field Reference

### Evidence Object Fields

| Field | Types | Description |
|-------|-------|-------------|
| `type` | All | Evidence type: `header`, `meta`, `path`, `body`, `cookie`, `script`, `tls` |
| `name` | header, meta, cookie | Header/meta/cookie name |
| `path` | path | Path that was checked |
| `pattern` | header, meta, body, script, cookie, tls | Regex pattern that matched |
| `value` | header, meta, cookie | Actual matched value |
| `weight` | All | Confidence weight (0-100) |

### Category Definitions

| Category | Confidence Range | Meaning |
|----------|------------------|---------|
| `Confirmed` | 80-100% | Multiple strong signals, version identified |
| `Probable` | 50-79% | Strong primary signal, supporting evidence |
| `Possible` | 25-49% | Weak or single signal |
| `Unknown` | 0-24% | No CMS detected |

---

## Integration Examples

### SIEM / Log Aggregation

```bash
# JSON to Elasticsearch
cmshunter -f targets.txt -j - | curl -XPOST localhost:9200/cmshunter/_bulk --data-binary @-

# JSON to Splunk HTTP Event Collector
cmshunter -f targets.txt -j - | curl -k -H "Authorization: Splunk $TOKEN" \
  -d @- https://splunk:8088/services/collector
```

### Data Analysis

```bash
# Python pandas analysis
python3 << 'EOF'
import pandas as pd
import json

# Read JSON Lines
records = []
with open('results.jsonl') as f:
    for line in f:
        records.append(json.loads(line))

df = pd.DataFrame(records)

# Analysis
print("Total:", len(df))
print("Identified:", df['cms'].notna().sum())
print("By CMS:")
print(df[df['cms'].notna()]['cms'].value_counts())
print("Avg confidence:", df[df['cms'].notna()]['confidence'].mean())
EOF
```

### CI/CD Reporting

```bash
# GitHub Actions annotation
cmshunter -f staging.txt -j - | jq -r '
  select(.cms != null) |
  "::notice file=staging.txt,line=1::\(.target) - \(.cms) \(.version // "") [\(.confidence)%]"
'

# Fail if unexpected CMS
cmshunter -f staging.txt --fail-on-unknown
```

---

## Related Pages

- [Quick Start](Quick-Start) — Common output workflows
- [CLI Reference](CLI-Reference) — Output-related flags
- [API Module Usage](API-Module-Usage) — Programmatic result handling