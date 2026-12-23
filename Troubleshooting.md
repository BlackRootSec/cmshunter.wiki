# Troubleshooting

Common issues, error messages, and solutions for CMSHunter.

---

## Quick Diagnosis

```bash
# Enable debug mode for detailed output
cmshunter -target https://example.com -debug

# Check version and build info
cmshunter -version

# Validate config file
cmshunter -config config.yaml -version
```

---

## Common Errors

### 1. "target blocked by security policy"

**Cause:** Target IP falls in blocked range (private, loopback, link-local, multicast, cloud metadata).

**Solution:**
```bash
# For authorized internal scanning
cmshunter -target http://192.168.1.100 --allow-private-ips

# For localhost
cmshunter -target http://localhost:8080 --allow-loopback

# Check what's blocked
cmshunter -target https://example.com -debug 2>&1 | grep -i block
```

### 2. "TLS certificate verification failed"

**Cause:** Expired, self-signed, or untrusted certificate.

**Solutions:**
```bash
# TEMPORARY: Skip verification (testing only!)
cmshunter -target https://internal.dev --insecure

# PROPER: Add CA to system trust
sudo cp internal-ca.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates

# PROPER: Use custom CA bundle
export SSL_CERT_FILE=/path/to/custom-ca-bundle.crt
cmshunter -target https://internal.dev
```

### 3. "connection refused" / "dial tcp: connect: connection refused"

**Cause:** Target port closed, firewall, or service down.

**Debug:**
```bash
# Test connectivity
nc -zv example.com 443
telnet example.com 80

# Check if target requires specific port
cmshunter -target https://example.com:8443

# Increase timeout for slow targets
cmshunter -target https://slow.example.com -timeout 60s
```

### 4. "too many redirects" / "redirect loop"

**Cause:** Redirect chain exceeds limit or loops.

**Solutions:**
```bash
# Increase redirect limit
cmshunter -target https://example.com -max-redirects 10

# Disable redirect following
cmshunter -target https://example.com -follow-redirects=false

# Debug redirect chain
cmshunter -target https://example.com -debug 2>&1 | grep -i redirect
```

### 5. "context deadline exceeded" / "timeout"

**Cause:** Request exceeded `-timeout` value.

**Solutions:**
```bash
# Increase timeout
cmshunter -target https://slow.example.com -timeout 60s

# Add retries
cmshunter -target https://flaky.example.com -timeout 30s -retries 3

# Check network latency
ping example.com
traceroute example.com
```

### 6. "rate limited" / "429 Too Many Requests"

**Cause:** Target server returned 429 or connection rate too high.

**Solutions:**
```bash
# Reduce rate per host
cmshunter -file targets.txt -rate 2 -burst 5

# Reduce global concurrency
cmshunter -file targets.txt -threads 10 -rate 5

# Add delay between requests (via burst=1)
cmshunter -file targets.txt -rate 1 -burst 1
```

### 7. "no CMS detected" / "Unknown" for known CMS

**Cause:** CMS hides identifiers, custom configuration, or fingerprint outdated.

**Debug:**
```bash
# See what signals were checked
cmshunter -target https://example.com -debug 2>&1 | grep -i "match\|signal\|weight"

# Check raw response
curl -v https://example.com | head -100

# Lower confidence threshold
cmshunter -target https://example.com -min-confidence 25

# Check if CMS version updated fingerprint
cmshunter -list-cms | grep -i wordpress
```

### 8. "invalid target format"

**Cause:** Malformed URL or hostname.

**Valid formats:**
```
https://example.com
http://example.com
example.com              # defaults to https
sub.example.com/path
192.168.1.1
192.168.1.1:8080
[2001:db8::1]
[2001:db8::1]:8443
```

**Invalid:**
```
example.com:443          # Missing scheme with port
http:///path             # Missing host
https://.example.com     # Leading dot
```

### 9. "permission denied" / "operation not permitted"

**Cause:** Insufficient privileges (binding to low ports, raw sockets).

**Solution:**
```bash
# Run as non-root (recommended)
# CMSHunter doesn't need root

# If using raw sockets (not default)
sudo setcap 'cap_net_raw=+ep' ./cmshunter
```

### 10. "too many open files"

**Cause:** File descriptor limit exceeded at high concurrency.

**Solution:**
```bash
# Temporary (current shell)
ulimit -n 65535

# Permanent
echo "* soft nofile 65535" | sudo tee -a /etc/security/limits.conf
echo "* hard nofile 65535" | sudo tee -a /etc/security/limits.conf
# Then logout/login

# Or reduce concurrency
cmshunter -file targets.txt -threads 100
```

---

## Performance Issues

### Slow Scans

| Symptom | Check | Fix |
|---------|-------|-----|
| Low throughput | CPU usage | Increase `-threads` if CPU < 70% |
| Low throughput | Network | Check bandwidth, increase `-rate` |
| High memory | DNS cache | Reduce `dns.cache_size` |
| High memory | Results buffered | Use streaming output `-json -` |
| Many timeouts | Target latency | Increase `-timeout` |
| DNS slow | Resolver | Add faster resolvers (1.1.1.1) |

### Memory Leaks

```bash
# Monitor memory
cmshunter -f large.txt -T 500 -debug 2>&1 | grep -E "GC|memory|alloc"

# Profile
cmshunter -f targets.txt -T 100 -memprofile mem.prof
go tool pprof -http=:8080 mem.prof
```

---

## Output Issues

### Empty Output Files

```bash
# Check if scan ran
cmshunter -f targets.txt -json out.jsonl -debug 2>&1 | tail -20

# Verify targets file
cat targets.txt | wc -l
head -5 targets.txt

# Check for silent failures
cmshunter -f targets.txt -json out.jsonl -q 2>&1
echo "Exit code: $?"
```

### Malformed JSON/CSV

```bash
# Validate JSON Lines
jq empty results.jsonl && echo "Valid JSONL"

# Validate CSV
csvlint results.csv

# Common fix: escape issues in CSV
cmshunter -f targets.txt -csv out.csv -csv-fields "target,cms,version"
```

### Missing Fields in Output

```bash
# Check available fields
cmshunter -target https://example.com -json - | jq 'keys'

# Ensure debug fields enabled
cmshunter -target https://example.com -debug -json - | jq '.headers, .cookies, .tls_info'
```

---

## Platform-Specific Issues

### Linux

```bash
# DNS resolution issues
cat /etc/resolv.conf
# Add: nameserver 1.1.1.1

# SELinux/AppArmor blocking
# Check audit log
sudo ausearch -m avc -ts recent | grep cmshunter
```

### macOS

```bash
# Firewall blocking outgoing
# System Settings → Network → Firewall

# DNS cache
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

### Windows

```powershell
# Run in PowerShell (not cmd)
.\cmshunter.exe -target https://example.com

# Path issues
.\cmshunter.exe -file .\targets.txt -json .\results.jsonl

# Execution policy
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Docker

```dockerfile
# Use distroless for minimal attack surface
FROM gcr.io/distroless/static:nonroot
COPY cmshunter /
USER 65532:65532
ENTRYPOINT ["/cmshunter"]

# Need CA certificates for TLS
FROM gcr.io/distroless/base:nonroot
COPY --from=alpine:latest /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY cmshunter /
```

---

## Debugging Checklist

### Before Reporting Issues

1. **Reproduce with debug mode:**
   ```bash
   cmshunter -target <url> -debug 2>&1 | tee debug.log
   ```

2. **Check version:**
   ```bash
   cmshunter -version
   ```

3. **Test minimal case:**
   ```bash
   cmshunter -target https://httpbin.org/get -json /tmp/test.jsonl
   ```

4. **Verify network:**
   ```bash
   curl -v https://<target> 2>&1 | head -30
   ```

5. **Collect info:**
   - OS: `uname -a` / `ver`
   - Go version: `go version`
   - CMSHunter version: `cmshunter -version`
   - Full command run
   - Debug output (sanitized)
   - Expected vs actual behavior

---

## Known Limitations

| Limitation | Workaround |
|------------|------------|
| No JavaScript rendering | Use headless browser separately |
| No authenticated scanning | Scan post-login URLs manually |
| No form submission | Not in scope (safe methods only) |
| Single-threaded DNS for new hosts | Pre-warm cache |
| No WebSocket/API scanning | HTTP GET/HEAD only |
| Version detection depends on exposure | Some CMS hide version |

---

## Getting Help

### Resources

- **GitHub Issues:** https://github.com/BlackRootSec/cmshunter/issues
- **Discussions:** https://github.com/BlackRootSec/cmshunter/discussions
- **Documentation:** This wiki

### Bug Report Template

```markdown
**Version:** `cmshunter -version` output
**OS:** `uname -a` or Windows version
**Command:** Full command that failed
**Expected:** What should happen
**Actual:** What happened (error, wrong output, etc.)
**Debug Log:** Output of `cmshunter ... -debug` (sanitize targets)
**Target Type:** Internal/External, HTTP/HTTPS, CMS if known
```

### Feature Request Template

```markdown
**Use Case:** What problem does this solve?
**Proposed Solution:** How should it work?
**Alternatives:** What else did you consider?
**Security Impact:** Does this affect the security model?
```

---

## Related Pages

- [CLI Reference](CLI-Reference) — All flags for debugging
- [Security Model](Security-Model) — Understanding blocked targets
- [Configuration](Configuration) — Tuning timeouts, retries
- [Performance Tuning](Performance-Tuning) — Memory/CPU issues