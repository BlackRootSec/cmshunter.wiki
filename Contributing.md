# Contributing

Guidelines for contributing to CMSHunter — code, fingerprints, documentation, and more.

---

## Ways to Contribute

| Contribution Type | Difficulty | Impact |
|-------------------|------------|--------|
| Add CMS fingerprint | Easy | High |
| Fix bug | Medium | High |
| Improve performance | Hard | High |
| Write documentation | Easy | Medium |
| Add test cases | Medium | Medium |
| Report issues | Easy | Medium |

---

## Development Setup

### Prerequisites

- Go 1.21+
- Git
- Make (optional)

### Clone & Build

```bash
git clone https://github.com/BlackRootSec/cmshunter.git
cd cmshunter

# Build
go build -o cmshunter ./cmd/cmshunter

# Test
go test ./... -race -cover

# Run locally
./cmshunter -target https://example.com -debug
```

### Development Tools

```bash
# Install dev tools
go install golang.org/x/tools/cmd/goimports@latest
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
go install mvdan.cc/gofumpt@latest

# Format code
gofumpt -w .
goimports -w .

# Lint
golangci-lint run

# Generate mocks (if needed)
go install github.com/golang/mock/mockgen@latest
```

---

## Adding CMS Fingerprints

### 1. Research the CMS

Identify reliable detection signals:

```bash
# Check headers
curl -I https://cms-example.com

# Check meta tags
curl -s https://cms-example.com | grep -i meta

# Check paths
curl -s -o /dev/null -w "%{http_code}" https://cms-example.com/admin

# Check cookies
curl -I https://cms-example.com | grep -i set-cookie

# Check scripts
curl -s https://cms-example.com | grep -o 'src="[^"]*"' | head -20
```

### 2. Create Fingerprint Entry

Add to `internal/cms/fingerprints.yaml`:

```yaml
- name: "NewCMS"
  version: "3.2.1"           # Current stable version
  category: "E-Commerce"     # See categories below
  website: "https://newcms.example.com"
  matches:
    # Primary identifier (highest weight)
    - type: "meta"
      name: "generator"
      pattern: "NewCMS"
      version_pattern: "NewCMS ([0-9.]+)"
      weight: 40
    
    # Secondary identifiers
    - type: "header"
      name: "x-powered-by"
      pattern: "NewCMS"
      version_pattern: "NewCMS/([0-9.]+)"
      weight: 25
    
    - type: "path"
      path: "/newcms/admin"
      status: 200
      weight: 20
    
    - type: "cookie"
      name: "newcms_session"
      weight: 15
    
    - type: "script"
      pattern: "newcms\.js"
      weight: 10
    
    - type: "body"
      pattern: "NewCMS v([0-9.]+)"
      weight: 10
    
    - type: "tls"
      pattern: "newcms"
      weight: 5
```

### 3. Weight Guidelines

| Signal Type | Typical Weight | Max Weight |
|-------------|----------------|------------|
| Meta generator | 35-40 | 40 |
| Header (X-Powered-By) | 20-30 | 35 |
| Path (admin/login) | 20-30 | 30 |
| Body pattern | 10-20 | 25 |
| Cookie | 10-15 | 20 |
| Script | 10-15 | 15 |
| TLS | 5-10 | 15 |

**Rules:**
- Total weight for one CMS should be 80-120 (capped at 100)
- Version extraction adds +10 bonus
- No single signal should exceed 40
- At least 2 signal types required

### 4. Categories

Use one of these standard categories:

```
Blog/CMS
E-Commerce
Enterprise
Headless
Static Site
Forum
Wiki/Knowledge
LMS
CRM/Portal
Other
```

### 5. Test Your Fingerprint

```bash
# Test against live site
./cmshunter -target https://demo.newcms.com -debug

# Test with custom fingerprints file
./cmshunter -target https://demo.newcms.com --custom-fingerprints ./test-fingerprint.yaml -debug

# Run existing tests
go test ./internal/cms/... -v -run TestFingerprint
```

### 6. Submit PR

```bash
git checkout -b fingerprint/newcms
git add internal/cms/fingerprints.yaml
git commit -m "feat(fingerprints): add NewCMS detection

- Added meta generator, header, path, cookie, script, body, TLS signals
- Version extraction from generator meta tag
- Tested against demo.newcms.com (v3.2.1)"
git push origin fingerprint/newcms
# Open PR on GitHub
```

---

## Code Contributions

### Project Structure

```
cmshunter/
├── cmd/cmshunter/          # CLI entry point
├── internal/
│   ├── cms/                # Fingerprint engine
│   │   ├── engine.go       # Core matching logic
│   │   ├── fingerprints.yaml # Built-in fingerprints
│   │   └── types.go        # Type definitions
│   ├── http/               # HTTP client & transport
│   │   ├── client.go       # Client wrapper
│   │   ├── transport.go    # Transport config
│   │   └── ratelimit.go    # Token bucket
│   ├── dns/                # DNS resolver
│   │   ├── resolver.go     # Cached resolver
│   │   └── cache.go        # LRU cache
│   ├── domain/             # Domain parsing & validation
│   │   ├── domain.go       # Target parsing
│   │   └── security.go     # IP blocklists
│   ├── model/              # Data models
│   │   ├── result.go       # ScanResult, Evidence
│   │   └── config.go       # Configuration types
│   └── output/             # Output formatters
│       ├── json.go
│       ├── csv.go
│       └── markdown.go
├── wiki/                   # This documentation
└── .github/workflows/      # CI/CD
```

### Coding Standards

```go
// 1. Use gofumpt formatting
// 2. Follow Go best practices
// 3. Add tests for new functionality
// 4. Document exported types/functions
// 5. Handle errors explicitly
// 6. Use structured logging (slog)

// Example function signature
func NewEngine(opts EngineOptions) (*Engine, error) {
    // Validate options
    if opts.Concurrency <= 0 {
        opts.Concurrency = defaultConcurrency
    }
    
    // Initialize
    e := &Engine{
        fingerprints: make([]Fingerprint, 0),
        matcher:      newMatcher(),
    }
    
    // Load built-ins
    if err := e.LoadBuiltin(); err != nil {
        return nil, fmt.Errorf("load builtin: %w", err)
    }
    
    return e, nil
}
```

### Testing

```bash
# Run all tests
go test ./... -race -coverprofile=coverage.out

# Run specific package
go test ./internal/cms/... -v

# Run with benchmarks
go test ./internal/http/... -bench=. -benchmem

# Generate coverage report
go tool cover -html=coverage.out -o coverage.html
```

### Test Patterns

```go
// Table-driven tests
func TestEngine_Scan(t *testing.T) {
    tests := []struct{
        name     string
        target   string
        setup    func(*httptest.Server)
        wantCMS  string
        wantConf int
    }{
        {
            name: "WordPress detected",
            target: "https://example.com",
            setup: func(s *httptest.Server) {
                s.Config.Handler = http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
                    w.Header().Set("X-Powered-By", "WordPress")
                    w.Write([]byte(`<meta name="generator" content="WordPress 6.5.2">`))
                })
            },
            wantCMS:  "WordPress",
            wantConf: 90,
        },
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // Test implementation
        })
    }
}
```

---

## Documentation Contributions

### Wiki Pages

All wiki content is in `/wiki/` directory as Markdown files.

### Style Guide

- Use clear headings (##, ###)
- Include code examples in fenced blocks
- Use tables for reference data
- Link related pages
- Keep lines < 100 chars

### Adding New Pages

1. Create `wiki/New-Page.md`
2. Add to `wiki/Home.md` navigation
3. Follow existing formatting

---

## Release Process

### Versioning

Semantic Versioning (MAJOR.MINOR.PATCH):

- **MAJOR**: Breaking API changes, security model changes
- **MINOR**: New features, new CMS fingerprints, new flags
- **PATCH**: Bug fixes, fingerprint updates, doc updates

### Release Checklist

```bash
# 1. Update version
# VERSION file or ldflags

# 2. Update CHANGELOG.md
# (See Changelog page)

# 3. Run full test suite
go test ./... -race

# 4. Build release binaries
for os in linux windows darwin; do
  for arch in amd64 arm64; do
    GOOS=$os GOARCH=$arch go build -o dist/cmshunter_${os}_${arch} ./cmd/cmshunter
  done
done

# 5. Create checksums
cd dist && sha256sum * > checksums.txt

# 6. Tag and push
git tag -a v2.1.0 -m "Release v2.1.0"
git push origin v2.1.0

# 7. GitHub Actions creates release automatically
```

---

## Code of Conduct

### Our Standards

- Be respectful and inclusive
- Focus on constructive feedback
- No harassment, discrimination, or abuse
- Respect security model (no exploit requests)

### Reporting

Email conduct@blackrootsec.com for violations.

---

## Security Contributions

### Vulnerability Disclosure

**Do not** open public issues for security vulnerabilities.

1. Email: security@blackrootsec.com
2. Include: Description, reproduction, impact
3. We respond within 48 hours
4. Coordinated disclosure (90 days default)

### Security-Related PRs

- Mark PR as "Security" in title
- Describe threat model impact
- Include test case if possible
- We prioritize security fixes

---

## Recognition

Contributors recognized in:

- `CONTRIBUTORS.md` file
- Release notes
- GitHub contributors graph

---

## Getting Help

- **Discord:** [Link in repo description]
- **GitHub Discussions:** For questions
- **Issues:** For bugs and feature requests
- **Email:** dev@blackrootsec.com

---

## Related Pages

- [Architecture](Architecture) — Codebase overview
- [Fingerprinting Engine](Fingerprinting-Engine) — Fingerprint details
- [API Module Usage](API-Module-Usage) — Internal packages
- [Changelog](Changelog) — Release history