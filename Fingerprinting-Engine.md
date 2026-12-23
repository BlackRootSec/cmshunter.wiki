# Fingerprinting Engine

Deep dive into CMSHunter's weighted confidence-based fingerprinting system.

---

## Overview

CMSHunter uses a **multi-signal weighted confidence engine** that combines evidence from 7 independent sources to identify CMS platforms with version detection.

### Signal Sources

| Signal | Weight Range | Description |
|--------|--------------|-------------|
| **Meta Tags** | 25-40 | `<meta name="generator">`, `<meta property="og:site_name">` |
| **HTTP Headers** | 15-35 | `X-Powered-By`, `Server`, `X-Generator`, `X-Drupal-Cache` |
| **Paths** | 20-30 | Known admin/login/API endpoints (`/wp-admin`, `/user/login`) |
| **Body Patterns** | 10-25 | HTML comments, JS variables, unique strings |
| **Cookies** | 10-20 | Session cookie names (`wordpress_test_cookie`, `SESS*`) |
| **Scripts** | 10-15 | Script `src` attributes (`/wp-includes/js/`, `/sites/all/modules/`) |
| **TLS Certificates** | 5-15 | SAN/CN fields, issuer patterns |

---

## Confidence Calculation

### Formula

```
Confidence = min(100, Σ(weight_i * match_quality_i) + version_bonus)

Where:
- weight_i = base weight for signal type (see table above)
- match_quality_i = 0.0 to 1.0 (exact match = 1.0, fuzzy = 0.5-0.9)
- version_bonus = 10 if version extracted, 0 otherwise
```

### Category Thresholds

| Category | Confidence | Meaning |
|----------|------------|---------|
| **Confirmed** | 80-100% | Multiple strong signals + version |
| **Probable** | 50-79% | Strong primary signal + supporting |
| **Possible** | 25-49% | Single weak signal |
| **Unknown** | 0-24% | No detectable CMS |

### Example Calculation

```
WordPress detection:
├── Meta Generator: "WordPress 6.5.2"     → weight 35 × 1.0 = 35.0
├── Path /wp-login.php: 200 OK           → weight 25 × 1.0 = 25.0
├── Header X-Powered-By: "WordPress"     → weight 20 × 1.0 = 20.0
├── Cookie wordpress_test_cookie         → weight 15 × 1.0 = 15.0
├── Script /wp-includes/js/wp-emoji.js   → weight 10 × 1.0 = 10.0
└── Version bonus (6.5.2 extracted)      → +10.0
Total = 115 → capped at 100 → Confirmed
```

---

## Fingerprint Definition

### YAML Structure

```yaml
fingerprints:
  - name: "WordPress"           # CMS name
    version: "6.5.2"            # Current version (updated per release)
    category: "Blog/CMS"        # Category for grouping
    website: "https://wordpress.org"
    matches:
      - type: "meta"            # Match type
        name: "generator"       # Meta tag name/property
        pattern: "WordPress"    # Regex pattern
        version_pattern: "WordPress ([0-9.]+)"  # Version extraction
        weight: 35              # Confidence weight
      - type: "path"
        path: "/wp-login.php"
        status: 200
        weight: 25
      - type: "header"
        name: "x-powered-by"
        pattern: "WordPress"
        weight: 20
      - type: "cookie"
        name: "wordpress_test_cookie"
        weight: 15
      - type: "script"
        pattern: "wp-includes"
        weight: 10
      - type: "body"
        pattern: "wp-content"
        weight: 10
      - type: "tls"
        pattern: "wordpress"
        weight: 5
```

### Match Types

| Type | Fields | Description |
|------|--------|-------------|
| `meta` | `name`, `property`, `pattern`, `version_pattern`, `weight` | HTML `<meta>` tags |
| `header` | `name`, `pattern`, `version_pattern`, `weight` | HTTP response headers |
| `path` | `path`, `status`, `weight` | Accessible URL paths |
| `body` | `pattern`, `weight` | Response body regex |
| `cookie` | `name`, `pattern`, `weight` | `Set-Cookie` header names |
| `script` | `pattern`, `weight` | `<script src="...">` attributes |
| `tls` | `pattern`, `weight` | TLS certificate fields (SAN, CN, O, Issuer) |

### Field Details

#### Meta Matches

```yaml
- type: "meta"
  name: "generator"           # <meta name="generator">
  # OR
  property: "og:site_name"    # <meta property="og:site_name">
  pattern: "WordPress"        # Case-insensitive regex
  version_pattern: "WordPress ([0-9.]+)"  # Capture group for version
  weight: 35
```

#### Header Matches

```yaml
- type: "header"
  name: "x-powered-by"        # Header name (case-insensitive)
  pattern: "WordPress"        # Regex on header value
  version_pattern: "WordPress/([0-9.]+)"
  weight: 20
```

#### Path Matches

```yaml
- type: "path"
  path: "/wp-admin/"          # Path to check (GET request)
  status: 200                 # Expected status (200, 301, 302, 403, etc.)
  weight: 25
```

#### Body Matches

```yaml
- type: "body"
  pattern: "wp-content"       # Regex on response body
  weight: 10
```

#### Cookie Matches

```yaml
- type: "cookie"
  name: "wordpress_logged_in" # Cookie name prefix
  pattern: "wordpress_"       # Optional: regex on cookie value
  weight: 15
```

#### Script Matches

```yaml
- type: "script"
  pattern: "wp-includes"      # Regex on script src
  weight: 10
```

#### TLS Matches

```yaml
- type: "tls"
  pattern: "wordpress"        # Regex on SAN, CN, O, Issuer
  weight: 5
```

---

## Version Extraction

### Patterns with Capture Groups

```yaml
# Meta generator
version_pattern: "WordPress ([0-9.]+)"

# Header
version_pattern: "WordPress/([0-9.]+)"

# Body (JS variable)
version_pattern: "wpVersion\s*=\s*['\"]([0-9.]+)['\"]"

# Script src
version_pattern: "wp-includes/js/wp-emoji-release.min.js\?ver=([0-9.]+)"
```

### Version Normalization

```go
// Internal normalization
func normalizeVersion(v string) string {
    // Strip prefixes
    v = strings.TrimPrefix(v, "v")
    v = strings.TrimPrefix(v, "Version ")
    
    // Ensure semantic versioning
    parts := strings.Split(v, ".")
    for len(parts) < 3 {
        parts = append(parts, "0")
    }
    return strings.Join(parts[:3], ".")
}
```

---

## Fingerprint Priority & Conflicts

### Specificity Order

Fingerprints evaluated in order; first match wins for version:

1. **Exact version matches** (meta generator, header with version)
2. **Path-based version** (e.g., `/wp-includes/js/wp-emoji-release.min.js?ver=6.5.2`)
3. **Generic CMS match** (no version)

### Conflict Resolution

```go
// If multiple CMS match:
// 1. Highest confidence wins
// 2. If tie: most specific version wins
// 3. If tie: first in fingerprint list (priority order)
```

### Example: WordPress vs WooCommerce

```yaml
# WordPress (base)
- name: "WordPress"
  matches:
    - type: "meta", name: "generator", pattern: "WordPress", weight: 35
    - type: "path", path: "/wp-login.php", weight: 25

# WooCommerce (extends WordPress)
- name: "WooCommerce"
  matches:
    - type: "meta", name: "generator", pattern: "WooCommerce", weight: 30
    - type: "body", pattern: "woocommerce", weight: 20
    - type: "path", path: "/wc-api/", weight: 25
```

**Result:** Both detected if signals present; WooCommerce adds e-commerce context.

---

## Built-in Fingerprints (60+ CMS)

### By Category

| Category | CMS Platforms |
|----------|---------------|
| **Blog/CMS** | WordPress, Drupal, Joomla, Ghost, OctoberCMS, Grav, Bolt, Pagekit, PyroCMS, Lavalite |
| **E-Commerce** | Magento, Shopify, WooCommerce, PrestaShop, OpenCart, BigCommerce, osCommerce, Zen Cart, CubeCart |
| **Enterprise** | Adobe Experience Manager (AEM), Sitecore, Kentico, Episerver/Optimizely, Crownpeak, SDL Tridion |
| **Headless** | Contentful, Strapi, Sanity, Netlify CMS, Forestry, Directus, Cockpit, ApostropheCMS |
| **Static Site** | Hugo, Jekyll, Gatsby, Next.js, Nuxt, Astro, Eleventy, Hexo, Middleman |
| **Forum** | phpBB, Discourse, Flarum, XenForo, vBulletin, MyBB, Simple Machines Forum |
| **Wiki/Knowledge** | MediaWiki, DokuWiki, BookStack, Wiki.js, Confluence, Notion |
| **LMS** | Moodle, Canvas, Chamilo, Open edX, ILIAS |
| **CRM/Portal** | Salesforce, HubSpot, Drupal Commerce, CiviCRM, SuiteCRM |
| **Other** | Typo3, Concrete5, ModX, Textpattern, Serendipity, Plone, Zope, Alfresco, Liferay |

---

## Custom Fingerprints

### Creating Custom Definitions

```yaml
# custom-fingerprints.yaml
fingerprints:
  - name: "InternalPortal"
    version: "2.1.0"
    category: "Internal"
    website: "https://internal.example.com"
    matches:
      - type: "header"
        name: "x-internal-app"
        pattern: "InternalPortal"
        version_pattern: "InternalPortal/([0-9.]+)"
        weight: 40
      - type: "meta"
        name: "application-name"
        pattern: "InternalPortal"
        weight: 30
      - type: "path"
        path: "/internal/health"
        status: 200
        weight: 20
      - type: "body"
        pattern: "InternalPortal v([0-9.]+)"
        weight: 15
```

### Loading Custom Fingerprints

```bash
# CLI
cmshunter -file targets.txt --custom-fingerprints ./custom-fingerprints.yaml

# API
engine.LoadFromFile("./custom-fingerprints.yaml")
```

### Override Built-ins

```yaml
# To modify WordPress detection
fingerprints:
  - name: "WordPress"
    # This ADDS to built-in, doesn't replace
    matches:
      - type: "header"
        name: "x-wp-custom"
        pattern: "custom"
        weight: 10
```

---

## Performance Characteristics

### Matching Algorithm

```go
// Optimized matching order (fastest first):
// 1. Headers (already parsed)
// 2. Meta tags (single HTML parse)
// 3. Cookies (from headers)
// 4. Paths (requires extra requests - cached)
// 5. Scripts (from HTML parse)
// 6. Body patterns (full body scan)
// 7. TLS (separate connection)
```

### Caching

- **HTML Parse**: Single parse per response, reused for meta/scripts/body
- **Path Checks**: Results cached per host (TTL: 5min)
- **TLS Info**: Cached per host (TTL: 1hr)

### Complexity

| Operation | Complexity |
|-----------|------------|
| Header match | O(1) per header |
| Meta match | O(n) meta tags |
| Path check | O(1) HTTP request |
| Body regex | O(body_size) |
| Script match | O(n) script tags |
| TLS match | O(1) cert fields |

---

## Extending the Engine

### Custom Match Types

```go
// Register custom matcher
engine.RegisterMatcher("custom", func(resp *http.Response, rule MatchRule) (bool, string, int) {
    // Custom logic
    return matched, version, weight
})
```

### Post-Processors

```go
// Add confidence adjustment
engine.AddPostProcessor(func(result *ScanResult) {
    // Boost if specific header present
    if result.Headers.Get("X-Custom-Header") != "" {
        result.Confidence = min(100, result.Confidence + 10)
    }
})
```

---

## Debugging Fingerprints

```bash
# Debug mode shows all matched rules
cmshunter -target https://example.com -debug

# Output includes:
# [DEBUG] wordpress: meta generator matched (weight 35, version 6.5.2)
# [DEBUG] wordpress: path /wp-login.php matched (weight 25)
# [DEBUG] drupal: meta generator matched (weight 35)
# [DEBUG] Final: WordPress 6.5.2 (confidence 94)
```

### Testing Custom Fingerprints

```bash
# Test against local server
cmshunter -target http://localhost:8080 --custom-fingerprints ./test.yaml -debug
```

---

## Fingerprint Maintenance

### Update Process

1. New CMS version released
2. Check changelog for identifier changes
3. Update `version` field
4. Verify patterns still match
5. Add new patterns if identifiers changed
6. Test against live sites
7. Submit PR

### Version Tracking

```yaml
# Each fingerprint tracks:
version: "6.5.2"           # Current stable
# Optional:
min_version: "6.0"         # Minimum detectable
max_version: "6.5"         # Maximum tested
deprecated_patterns: []    # Patterns removed in this version
```

---

## Related Pages

- [API Module Usage](API-Module-Usage) — Programmatic fingerprint loading
- [Configuration](Configuration) — Fingerprint-related flags
- [Contributing](Contributing) — Adding new CMS fingerprints
- [Architecture](Architecture) — Engine internals