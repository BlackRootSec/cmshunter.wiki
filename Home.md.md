# CMSHunter Wiki

Welcome to the official documentation for **CMSHunter** — an advanced, high-performance CMS detection framework written in Go. Designed for authorized asset inventory, CMSHunter combines weighted confidence-based fingerprinting with a highly optimized concurrency engine.

---

## Quick Links

| Section | Description |
|---------|-------------|
| [Architecture](Architecture) | Deep dive into the worker pool, DNS resolver, and HTTP client |
| [Installation](Installation) | Binary releases, Go module usage, and building from source |
| [Quick Start](Quick-Start) | Your first scan in under 30 seconds |
| [Configuration](Configuration) | Concurrency, timeouts, rate limits, and fingerprint sources |
| [CLI Reference](CLI-Reference) | Every flag, option, and environment variable |
| [Output Formats](Output-Formats) | JSON, CSV, Markdown, and streaming output |
| [Security Model](Security-Model) | Threat model, safe defaults, and authorized usage policy |
| [API / Module Usage](API-Module-Usage) | Importing CMSHunter as a Go library |
| [Fingerprinting Engine](Fingerprinting-Engine) | How weighted detection works, adding custom fingerprints |
| [Performance Tuning](Performance-Tuning) | Scaling to thousands of targets, resource limits |
| [GitHub Actions](GitHub-Actions) | CI/CD integration, scheduled scans, artifact publishing |
| [Troubleshooting](Troubleshooting) | Common issues, debugging, and log analysis |
| [Contributing](Contributing) | Development setup, testing, and PR guidelines |
| [Changelog](Changelog) | Version history and migration guides |

---

## What is CMSHunter?

CMSHunter is a **CMS-only scanner** — it does not perform directory brute-forcing, login attempts, vulnerability exploitation, or any intrusive testing. It uses safe HTTP `GET`/`HEAD` requests with bounded response bodies, strict timeouts, and TLS verification to identify Content Management Systems via weighted fingerprint matching.

### Design Principles

1. **Authorized Use Only** — Built for asset inventory on infrastructure you own or have explicit permission to test.
2. **Safe by Default** — No brute force, no authentication bypass, no exploit payloads.
3. **High Performance** — Worker pool with per-host rate limiting, connection pooling, and lazy DNS.
4. **Instant Results** — Streaming output written in real-time; no waiting for full completion.
5. **Extensible** — JSON fingerprint definitions, Go module API, and plugin-ready architecture.

---

## Supported CMS Platforms (v2.0+)

| Category | Platforms |
|----------|-----------|
| **PHP** | WordPress, Drupal, Joomla, Magento, PrestaShop, OpenCart, Moodle, phpBB, MyBB, SMF, WHMCS, Craft CMS, October CMS, Grav, Bolt, Concrete5, Typo3, Elgg, XOOPS, ImpressCMS |
| **Python** | Django CMS, Wagtail, Mezzanine, Plone, Saleor, Oscar |
| **Ruby** | Refinery CMS, Spree, LocomotiveCMS, BrowserCMS |
| **Node.js** | Ghost, KeystoneJS, Apostrophe, Strapi, Payload, Directus, Netlify CMS, TinaCMS |
| **Go** | Hugo (static), Caddy (edge) |
| **Java** | Hippo CMS, Alfresco, Liferay, OpenCMS, Magnolia, Bloomreach |
| **.NET** | Umbraco, Orchard Core, DotNetNuke (DNN), EPiServer, Sitefinity |
| **Static/Headless** | Netlify CMS, Forestry, CloudCannon, Sanity, Contentful, Prismic, DatoCMS |
| **E-Commerce** | Shopify, BigCommerce, WooCommerce, Magento, Shopware, Sylius, Saleor |
| **Enterprise** | Adobe Experience Manager (AEM), Sitecore, Acquia, Episerver/Optimizely, Crownpeak |

> **Total:** 60+ CMS platforms with 200+ fingerprint signatures (headers, meta tags, paths, cookies, scripts, generator tags, version strings, API endpoints).

---

## System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **Go Version** | 1.21+ | 1.23+ |
| **OS** | Linux, macOS, Windows, FreeBSD | Linux (amd64/arm64) |
| **Memory** | 64 MB | 256 MB+ for large scans |
| **File Descriptors** | 1024 | 65536 (ulimit -n) |

---

## License

CMSHunter is released under the **MIT License**. See [LICENSE](../LICENSE) for details.

---

## Community & Support

- **Issues:** [GitHub Issues](https://github.com/BlackRootSec/cmshunter/issues)
- **Discussions:** [GitHub Discussions](https://github.com/BlackRootSec/cmshunter/discussions)
- **Security:** See [SECURITY.md](../SECURITY.md) for responsible disclosure

---

*Last updated: December 2024 — CMSHunter v2.0*