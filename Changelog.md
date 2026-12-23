# Changelog

All notable changes to CMSHunter. Follows [Keep a Changelog](https://keepachangelog.com/) and [Semantic Versioning](https://semver.org/).

---

## [Unreleased] — main branch

### Added
- Initial release preparation
- Comprehensive documentation wiki

---

## [2.0.0] — 2026-01-15

### Added
- **Complete rewrite in Go** — From Python prototype to high-performance Go implementation
- **Worker pool architecture** — Bounded semaphore with per-host token bucket rate limiting
- **Lazy DNS resolution** — LRU cache (10k entries) with singleflight deduplication
- **Tuned HTTP transport** — MaxIdleConns=1000, MaxConnsPerHost=100, disabled compression
- **Weighted confidence engine** — 7 match types with configurable weights and version extraction
- **Streaming output** — JSON Lines, CSV, Markdown with real-time results
- **Security model** — TLS verification, IP blocklists, redirect scope limiting, no brute force
- **60+ built-in CMS fingerprints** — WordPress, Drupal, Joomla, Magento, Shopify, Wix, Squarespace, Ghost, Hugo, and more
- **Custom fingerprint support** — YAML-based fingerprint definitions
- **Multiple target formats** — Single URL, file input, stdin pipeline
- **Concurrency control** — `-threads` flag with smart defaults
- **Shell completions** — Bash, Zsh, Fish, PowerShell
- **Docker support** — Multi-arch images (amd64, arm64)
- **GitHub Action** — Official `blackrootsec/cmshunter-action@v1`

### Changed
- **CLI overhaul** — Simplified flags, removed legacy options
- **Output formats** — Standardized schemas across JSON/CSV/Markdown
- **Performance** — 10-50x faster than v1.x Python version
- **Memory usage** — <50MB baseline, <200MB at 1000 threads

### Removed
- Python implementation
- Brute-force path enumeration
- Aggressive crawling
- Post-exploitation features

### Security
- Enforced TLS certificate verification (no `-k` equivalent)
- Blocked loopback, link-local, multicast, cloud metadata IPs
- Limited redirect chains (max 10, same-domain only)
- Input validation on all user-supplied data
- Safe output escaping for all formats

---

## [1.5.0] — 2025-11-20

### Added
- Magento 2 fingerprint improvements
- Shopify Plus detection via headers
- Wix detection via meta tags
- Squarespace detection via script patterns
- Ghost CMS version extraction
- Hugo static site detection

### Fixed
- False positive on generic "generator" meta tags
- DNS cache memory leak under high load
- HTTP/2 connection reuse issue

### Changed
- Updated WordPress fingerprint for 6.4+
- Improved Drupal version extraction

---

## [1.4.0] — 2025-09-10

### Added
- CSV output format
- Markdown output format
- `-timeout` per-request flag
- `-rate-limit` global flag
- Custom fingerprint file loading
- Debug mode with request/response logging

### Fixed
- Handle chunked transfer encoding
- Fix cookie parsing for SameSite
- Resolve IPv6 literal addresses

### Changed
- Default concurrency: 50 → 100
- Default timeout: 10s → 15s

---

## [1.3.0] — 2025-07-05

### Added
- TLS certificate fingerprinting (Subject CN, SAN)
- Redirect chain analysis
- Response header fingerprinting
- JSON Lines streaming output

### Fixed
- Race condition in DNS cache
- Memory growth in long-running scans
- Handle 301/302/307/308 uniformly

### Changed
- Fingerprint weight normalization
- Confidence threshold: 60 → 70

---

## [1.2.0] — 2025-05-15

### Added
- Joomla version detection
- Drupal version detection
- WordPress plugin enumeration (safe paths only)
- Rate limiting per host

### Fixed
- False negative on Cloudflare-protected sites
- Handle gzip/deflate responses
- Fix User-Agent rotation

---

## [1.1.0] — 2025-03-01

### Added
- Multi-target file input (`-file`)
- Basic concurrency control
- WordPress, Drupal, Joomla fingerprints
- Simple text output

### Fixed
- Handle connection timeouts
- Fix redirect loops
- Basic error handling

---

## [1.0.0] — 2025-01-10

### Added
- Initial Python prototype
- Basic HTTP fingerprinting
- WordPress detection
- Single target scanning
- Text output

---

## Fingerprint Updates by Version

| Version | CMS Added/Updated |
|---------|-------------------|
| 2.0.0   | All 60+ (complete rebuild) |
| 1.5.0   | Magento 2, Shopify Plus, Wix, Squarespace, Ghost, Hugo |
| 1.4.0   | — |
| 1.3.0   | TLS cert fingerprints for major platforms |
| 1.2.0   | Joomla, Drupal version detection |
| 1.1.0   | WordPress, Drupal, Joomla |
| 1.0.0   | WordPress |

---

## Upgrade Guides

### v1.x → v2.0.0

**Breaking Changes:**

| Old Flag | New Flag | Notes |
|----------|----------|-------|
| `-t` / `--target` | `-target` | Required |
| `-f` / `--file` | `-file` | |
| `-c` / `--concurrency` | `-threads` | Renamed |
| `-o` / `--output` | `-output` | Format: json, csv, md |
| `--no-verify-ssl` | **Removed** | TLS always verified |
| `--brute` | **Removed** | Not supported |
| `--crawl` | **Removed** | Not supported |

**Config File Migration:**
```yaml
# v1.x
concurrency: 50
timeout: 10
verify_ssl: false

# v2.0.0
threads: 100
timeout: 15
# verify_ssl removed (always true)
```

**Output Format Changes:**
```bash
# v1.x
cmshunter -t example.com -o json

# v2.0.0
cmshunter -target example.com -output json
# JSON Lines (one object per line)
```

**Docker:**
```bash
# v1.x
docker run cmshunter:v1 python cmshunter.py -t example.com

# v2.0.0
docker run ghcr.io/blackrootsec/cmshunter:v2.0.0 -target example.com
```

---

## Release Notes Format

Each release includes:

1. **Added** — New features
2. **Changed** — Changes in existing functionality
3. **Deprecated** — Soon-to-be removed features
4. **Removed** — Removed features
5. **Fixed** — Bug fixes
6. **Security** — Vulnerability fixes

---

## Contributing to Changelog

When making changes:

1. Add entry under `[Unreleased]` section
2. Use appropriate category (Added/Changed/Fixed/Security)
3. Reference issue/PR number: `Fix DNS cache leak (#234)`
4. Keep entries concise but descriptive

```markdown
## [Unreleased]

### Added
- New feature description (#PR)

### Fixed
- Bug fix description (#Issue)
```

---

## Links

- [GitHub Releases](https://github.com/BlackRootSec/cmshunter/releases)
- [GitHub Commits](https://github.com/BlackRootSec/cmshunter/commits/main)
- [Security Advisories](https://github.com/BlackRootSec/cmshunter/security/advisories)

---

## Related Pages

- [Installation](Installation) — Install latest version
- [Configuration](Configuration) — Version-specific config
- [Contributing](Contributing) — Release process