# Installation

Multiple installation methods are available depending on your workflow.

---

## 1. Pre-built Binaries (Recommended)

### GitHub Releases

Download the latest release for your platform:

| Platform | Architecture | File |
|----------|--------------|------|
| Linux | amd64 | `cmshunter_Linux_x86_64.tar.gz` |
| Linux | arm64 | `cmshunter_Linux_arm64.tar.gz` |
| macOS | amd64 (Intel) | `cmshunter_Darwin_x86_64.tar.gz` |
| macOS | arm64 (Apple Silicon) | `cmshunter_Darwin_arm64.tar.gz` |
| Windows | amd64 | `cmshunter_Windows_x86_64.zip` |
| Windows | arm64 | `cmshunter_Windows_arm64.zip` |
| FreeBSD | amd64 | `cmshunter_FreeBSD_x86_64.tar.gz` |

```bash
# Linux example
wget https://github.com/BlackRootSec/cmshunter/releases/latest/download/cmshunter_Linux_x86_64.tar.gz
tar -xzf cmshunter_Linux_x86_64.tar.gz
sudo mv cmshunter /usr/local/bin/
cmshunter --version
```

### Verify Checksums

```bash
# Download checksums
wget https://github.com/BlackRootSec/cmshunter/releases/latest/download/checksums.txt

# Verify
sha256sum -c checksums.txt 2>&1 | grep OK
```

---

## 2. Go Module (For Developers)

### As a Library

```bash
go get github.com/BlackRootSec/cmshunter@v2.0.0
```

```go
import "github.com/BlackRootSec/cmshunter/internal/cms"

// Use as a library
detector := cms.NewDetector()
results, err := detector.Scan(ctx, "https://example.com")
```

### As a CLI Tool (Go Install)

```bash
go install github.com/BlackRootSec/cmshunter/cmd/cmshunter@latest
# Binary installed to $(go env GOPATH)/bin/cmshunter
```

> **Note:** Requires Go 1.21+. The module path is `github.com/BlackRootSec/cmshunter/v2` for v2.x releases.

---

## 3. Build from Source

### Prerequisites

- Go 1.21+
- Git
- Make (optional, for Makefile targets)

```bash
git clone https://github.com/BlackRootSec/cmshunter.git
cd cmshunter
make build
# Or manually:
go build -ldflags="-s -w -X main.version=$(git describe --tags)" ./cmd/cmshunter
```

### Build Tags

| Tag | Purpose |
|-----|---------|
| `netgo` | Pure Go DNS resolver (no cgo) |
| `timetzdata` | Embed timezone data (larger binary) |
| `debug` | Enable debug logging |

```bash
go build -tags netgo,timetzdata ./cmd/cmshunter
```

### Cross-Compilation

```bash
# Linux amd64
GOOS=linux GOARCH=amd64 go build ./cmd/cmshunter

# Windows amd64
GOOS=windows GOARCH=amd64 go build ./cmd/cmshunter

# macOS arm64
GOOS=darwin GOARCH=arm64 go build ./cmd/cmshunter

# All platforms (using Makefile)
make release
```

---

## 4. Package Managers

### Homebrew (macOS/Linux)

```bash
brew tap BlackRootSec/tap
brew install cmshunter
```

### Scoop (Windows)

```bash
scoop bucket add cmshunter https://github.com/BlackRootSec/scoop-bucket
scoop install cmshunter
```

### AUR (Arch Linux)

```bash
yay -S cmshunter-bin
# Or build from source:
yay -S cmshunter
```

---

## 5. Docker

```bash
# Pull latest
docker pull ghcr.io/blackrootsec/cmshunter:latest

# Run scan
docker run --rm ghcr.io/blackrootsec/cmshunter:latest \
  -target example.com -json output.json

# Mount output directory
docker run --rm -v $(pwd)/output:/output \
  ghcr.io/blackrootsec/cmshunter:latest \
  -file targets.txt -json /output/results.jsonl
```

### Dockerfile (Multi-stage)

```dockerfile
# Build stage
FROM golang:1.23-alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o /cmshunter ./cmd/cmshunter

# Runtime stage
FROM alpine:3.20
RUN apk add --no-cache ca-certificates
COPY --from=builder /cmshunter /usr/local/bin/
ENTRYPOINT ["cmshunter"]
```

---

## 6. Verify Installation

```bash
# Version
cmshunter --version
# Output: CMSHunter v2.0.0 (commit: abc1234, built: 2024-12-15)

# Help
cmshunter --help

# Self-test (safe local check)
cmshunter -target http://localhost:9999  # Should timeout gracefully
```

---

## 7. Shell Completion

```bash
# Bash
cmshunter completion bash > /etc/bash_completion.d/cmshunter

# Zsh
cmshunter completion zsh > "${fpath[1]}/_cmshunter"

# Fish
cmshunter completion fish > ~/.config/fish/completions/cmshunter.fish

# PowerShell
cmshunter completion powershell > $PROFILE
```

---

## Troubleshooting Installation

| Issue | Solution |
|-------|----------|
| `command not found` | Ensure `$GOPATH/bin` or `$HOME/go/bin` is in `$PATH` |
| `permission denied` | `chmod +x cmshunter` or use `sudo mv` to `/usr/local/bin` |
| `version mismatch` | Run `go clean -modcache && go install ...@latest` |
| `CGO errors` | Use `CGO_ENABLED=0` or build with `-tags netgo` |
| `DNS resolution fails` | Check `/etc/resolv.conf`; try `-resolver 1.1.1.1` |

---

## Next Steps

- [Quick Start](Quick-Start) — Run your first scan
- [Configuration](Configuration) — Tune concurrency, timeouts, and output
- [CLI Reference](CLI-Reference) — Complete flag documentation