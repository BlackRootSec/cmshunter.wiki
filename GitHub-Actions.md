# GitHub Actions

CI/CD integration for automated CMS inventory, security gates, and continuous monitoring.

---

## Quick Start

### Basic Workflow

```yaml
# .github/workflows/cmshunter.yml
name: CMS Inventory

on:
  push:
    branches: [main]
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM
  workflow_dispatch:      # Manual trigger

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Install CMSHunter
        uses: BlackRootSec/cmshunter-action@v1
        # OR download binary:
        # run: |
        #   curl -sL https://github.com/BlackRootSec/cmshunter/releases/latest/download/cmshunter_linux_amd64.tar.gz | tar xz
        #   sudo mv cmshunter /usr/local/bin/
      
      - name: Run scan
        run: |
          cmshunter -file targets.txt \
            -json results.jsonl \
            -csv results.csv \
            -only-confirmed \
            -q
      
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: cms-results
          path: |
            results.jsonl
            results.csv
          retention-days: 30
```

---

## Official GitHub Action

### BlackRootSec/cmshunter-action

```yaml
- name: CMSHunter Scan
  uses: BlackRootSec/cmshunter-action@v1
  with:
    targets: targets.txt           # Required: target file
    threads: 50                    # Optional: concurrency
    rate: 10                       # Optional: rate limit per host
    min-confidence: 50             # Optional: minimum confidence
    only-confirmed: false          # Optional: only confirmed
    output-json: results.jsonl     # Optional: JSON output
    output-csv: results.csv        # Optional: CSV output
    output-md: results.md          # Optional: Markdown output
    fail-on-unknown: false         # Optional: fail if unknown CMS
    config: config.yaml            # Optional: config file
```

### Complete Example

```yaml
name: CMS Security Gate

on:
  pull_request:
    branches: [main]

jobs:
  cms-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Scan staging URLs
        uses: BlackRootSec/cmshunter-action@v1
        with:
          targets: staging-urls.txt
          threads: 20
          rate: 5
          only-confirmed: true
          min-confidence: 80
          fail-on-unknown: true
          output-json: cms-results.jsonl
      
      - name: Check for unexpected CMS
        if: failure()
        run: |
          echo "::error::Unexpected CMS detected in staging!"
          cat cms-results.jsonl | jq -r '"\(.target) -> \(.cms) \(.version) [\(.confidence)%"'
      
      - name: Comment on PR
        if: always()
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const results = fs.readFileSync('cms-results.jsonl', 'utf8')
              .trim().split('\n').map(JSON.parse);
            
            const table = results.map(r => 
              `| ${r.target} | ${r.cms || 'Unknown'} | ${r.version || '-'} | ${r.confidence}% | ${r.category} |`
            ).join('\n');
            
            const body = `## CMSHunter Results\n\n| Target | CMS | Version | Confidence | Category |\n|--------|-----|---------|------------|----------|\n${table}\n\n*Scan triggered by PR #${{ github.event.number }}*`;
            
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: body
            });
```

---

## Advanced Workflows

### 1. Multi-Environment Scan

```yaml
name: Multi-Env CMS Inventory

on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Environment to scan'
        required: true
        type: choice
        options: [development, staging, production]

jobs:
  scan:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        env: [development, staging, production]
    steps:
      - uses: actions/checkout@v4
      
      - name: Select targets
        id: targets
        run: |
          case "${{ matrix.env }}" in
            development) echo "file=dev-targets.txt" >> $GITHUB_OUTPUT ;;
            staging) echo "file=staging-targets.txt" >> $GITHUB_OUTPUT ;;
            production) echo "file=prod-targets.txt" >> $GITHUB_OUTPUT ;;
          esac
      
      - name: Scan ${{ matrix.env }}
        uses: BlackRootSec/cmshunter-action@v1
        with:
          targets: ${{ steps.targets.outputs.file }}
          output-json: results-${{ matrix.env }}.jsonl
      
      - name: Upload ${{ matrix.env }} results
        uses: actions/upload-artifact@v4
        with:
          name: cms-${{ matrix.env }}
          path: results-${{ matrix.env }}.jsonl
```

### 2. Differential Scan (Change Detection)

```yaml
name: CMS Change Detection

on:
  schedule:
    - cron: '0 */6 * * *'  # Every 6 hours

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Download previous baseline
        uses: actions/download-artifact@v4
        with:
          name: cms-baseline
          path: baseline/
        continue-on-error: true
      
      - name: Run current scan
        uses: BlackRootSec/cmshunter-action@v1
        with:
          targets: production-targets.txt
          output-json: current.jsonl
      
      - name: Compare with baseline
        run: |
          python3 << 'EOF'
          import json
          
          def load_results(path):
              with open(path) as f:
                  return {json.loads(l)['target']: json.loads(l) for l in f}
          
          current = load_results('current.jsonl')
          baseline = load_results('baseline/baseline.jsonl') if os.path.exists('baseline/baseline.jsonl') else {}
          
          changes = []
          for target, result in current.items():
              if target not in baseline:
                  changes.append(f"NEW: {target} -> {result['cms']} ({result['confidence']}%)")
              elif baseline[target]['cms'] != result['cms']:
                  changes.append(f"CHANGED: {target} {baseline[target]['cms']} -> {result['cms']}")
              elif baseline[target]['version'] != result['version']:
                  changes.append(f"VERSION: {target} {baseline[target]['version']} -> {result['version']}")
          
          for target in baseline:
              if target not in current:
                  changes.append(f"REMOVED: {target} (was {baseline[target]['cms']})")
          
          if changes:
              print("::warning::CMS Changes Detected:")
              for c in changes:
                  print(f"  {c}")
              with open('changes.txt', 'w') as f:
                  f.write('\n'.join(changes))
          else:
              print("No changes detected")
          EOF
      
      - name: Notify on changes
        if: always()
        run: |
          if [ -f changes.txt ]; then
            gh issue create \
              --title "CMS Inventory Changes Detected" \
              --body-file changes.txt \
              --label security,monitoring
          fi
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Update baseline
        uses: actions/upload-artifact@v4
        with:
          name: cms-baseline
          path: current.jsonl
          retention-days: 90
```

### 3. Compliance Reporting

```yaml
name: CMS Compliance Report

on:
  schedule:
    - cron: '0 6 * * 1'  # Weekly Monday 6 AM
  workflow_dispatch:

jobs:
  compliance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Scan all environments
        uses: BlackRootSec/cmshunter-action@v1
        with:
          targets: all-targets.txt
          output-json: all-results.jsonl
          output-csv: all-results.csv
          threads: 50
          rate: 10
      
      - name: Generate compliance report
        run: |
          python3 << 'EOF'
          import json, csv
          from datetime import datetime
          
          results = []
          with open('all-results.jsonl') as f:
              for line in f:
                  results.append(json.loads(line))
          
          total = len(results)
          identified = sum(1 for r in results if r['cms'])
          unknown = total - identified
          
          # By CMS
          by_cms = {}
          for r in results:
              if r['cms']:
                  cms = f"{r['cms']} {r['version'] or ''}".strip()
                  by_cms[cms] = by_cms.get(cms, 0) + 1
          
          # High confidence
          high_conf = sum(1 for r in results if r['confidence'] >= 80)
          
          # Generate markdown
          md = f"""# CMS Compliance Report
          
**Generated:** {datetime.utcnow().isoformat()}Z
**Total Targets:** {total}
**Identified:** {identified} ({identified/total*100:.1f}%)
**Unknown:** {unknown} ({unknown/total*100:.1f}%)
**High Confidence (≥80%):** {high_conf}
          
## CMS Distribution
"""
          for cms, count in sorted(by_cms.items(), key=lambda x: -x[1]):
              md += f"- {cms}: {count}\n"
          
          md += f"""
          
## Unknown Targets (Require Review)
"""
          for r in results:
              if not r['cms']:
                  md += f"- {r['target']} (status: {r['status_code']})\n"
          
          with open('compliance-report.md', 'w') as f:
              f.write(md)
          
          print(md)
          EOF
      
      - name: Upload compliance report
        uses: actions/upload-artifact@v4
        with:
          name: cms-compliance-report
          path: compliance-report.md
          retention-days: 365
      
      - name: Create GitHub Release (monthly)
        if: github.event_name == 'schedule' && github.event.schedule == '0 6 1 * *'
        uses: softprops/action-gh-release@v1
        with:
          tag_name: cms-report-${{ github.run_id }}
          name: "Monthly CMS Compliance Report"
          files: compliance-report.md
          generate_release_notes: false
```

---

## Security Gate Patterns

### 1. Block Unapproved CMS

```yaml
# .github/workflows/cms-policy.yml
name: CMS Policy Enforcement

on: [pull_request]

jobs:
  policy-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Scan for unapproved CMS
        id: scan
        uses: BlackRootSec/cmshunter-action@v1
        with:
          targets: pr-targets.txt
          only-confirmed: true
          min-confidence: 80
          output-json: results.jsonl
      
      - name: Check policy
        run: |
          UNAPPROVED="WordPress,Joomla,Drupal"  # Add your unapproved list
          
          python3 << 'EOF'
          import json, os
          
          unapproved = set(os.environ['UNAPPROVED'].split(','))
          violations = []
          
          with open('results.jsonl') as f:
              for line in f:
                  r = json.loads(line)
                  if r['cms'] in unapproved:
                      violations.append(f"{r['target']} -> {r['cms']} {r['version'] or ''}")
          
          if violations:
              print("::error::Unapproved CMS detected:")
              for v in violations:
                  print(f"  {v}")
              exit(1)
          else:
              print("All CMS approved")
          EOF
        env:
          UNAPPROVED: ${{ secrets.UNAPPROVED_CMS }}
```

### 2. Version Compliance

```yaml
- name: Check CMS versions
  run: |
    python3 << 'EOF'
    import json, os
    
    # Minimum required versions
    MIN_VERSIONS = {
        'WordPress': '6.4.0',
        'Drupal': '10.1.0',
        'Joomla': '5.0.0',
        'Magento': '2.4.6',
    }
    
    from packaging import version
    
    outdated = []
    with open('results.jsonl') as f:
        for line in f:
            r = json.loads(line)
            if r['cms'] in MIN_VERSIONS and r['version']:
                if version.parse(r['version']) < version.parse(MIN_VERSIONS[r['cms']]):
                    outdated.append(f"{r['target']}: {r['cms']} {r['version']} < {MIN_VERSIONS[r['cms']]}")
    
    if outdated:
        print("::warning::Outdated CMS versions:")
        for o in outdated:
            print(f"  {o}")
    EOF
```

---

## Matrix Testing

### Test Across Go Versions

```yaml
name: CMSHunter Build & Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        go-version: ['1.21', '1.22', '1.23']
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: ${{ matrix.go-version }}
      - run: go test ./... -race -coverprofile=coverage.out
      - uses: codecov/codecov-action@v4
```

### Test Across Platforms

```yaml
  cross-platform:
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - run: go build -o cmshunter${{ matrix.os == 'windows-latest' && '.exe' || '' }} ./cmd/cmshunter
      - run: ./cmshunter${{ matrix.os == 'windows-latest' && '.exe' || '' }} -version
```

---

## Release Automation

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      
      - name: Run tests
        run: go test ./... -race
      
      - name: Build binaries
        run: |
          for os in linux windows darwin; do
            for arch in amd64 arm64; do
              GOOS=$os GOARCH=$arch go build -o dist/cmshunter_${os}_${arch}${os == "windows" && ".exe" || ""} ./cmd/cmshunter
            done
          done
      
      - name: Create checksums
        run: |
          cd dist
          sha256sum * > checksums.txt
      
      - name: Release
        uses: softprops/action-gh-release@v1
        with:
          files: dist/*
          generate_release_notes: true
```

---

## Self-Hosted Runners (Large Scale)

```yaml
# For scanning 100k+ targets
name: Large Scale Scan

on:
  workflow_dispatch:
    inputs:
      target-file:
        description: 'Target file in repo'
        required: true

jobs:
  scan:
    runs-on: [self-hosted, cmshunter, high-cpu]  # Custom labels
    timeout-minutes: 480  # 8 hours max
    steps:
      - uses: actions/checkout@v4
      
      - name: Install CMSHunter
        run: |
          curl -sL https://github.com/BlackRootSec/cmshunter/releases/latest/download/cmshunter_linux_amd64.tar.gz | tar xz
          sudo mv cmshunter /usr/local/bin/
      
      - name: Run massive scan
        run: |
          cmshunter -file ${{ github.event.inputs.target-file }} \
            -T 1000 \
            -r 100 \
            -b 200 \
            -timeout 10s \
            -json results.jsonl \
            -q \
            -progress-interval 60s
      
      - name: Upload results
        uses: actions/upload-artifact@v4
        with:
          name: massive-scan-results
          path: results.jsonl
          retention-days: 7
```

---

## Secrets & Configuration

### Repository Secrets

| Secret | Description | Required |
|--------|-------------|----------|
| `UNAPPROVED_CMS` | Comma-separated unapproved CMS list | For policy gate |
| `SLACK_WEBHOOK` | Slack webhook for notifications | For alerts |
| `TEAMS_WEBHOOK` | Teams webhook for notifications | For alerts |
| `JIRA_TOKEN` | Jira API token for ticket creation | For compliance |

### Organization Variables

```yaml
# .github/variables.yml (conceptual)
vars:
  CMSHUNTER_DEFAULT_THREADS: "50"
  CMSHUNTER_DEFAULT_RATE: "10"
  CMSHUNTER_MIN_CONFIDENCE: "50"
```

---

## Monitoring & Alerts

### Slack Notification

```yaml
- name: Notify Slack
  if: always()
  uses: slackapi/slack-github-action@v1.24.0
  with:
    payload: |
      {
        "text": "CMSHunter Scan Complete",
        "blocks": [
          {"type": "section", "text": {"type": "mrkdwn", "text": "*CMSHunter Scan Results*"}},
          {"type": "section", "fields": [
            {"type": "mrkdwn", "text": "*Targets:* ${{ steps.scan.outputs.total }}"},
            {"type": "mrkdwn", "text": "*Identified:* ${{ steps.scan.outputs.identified }}"},
            {"type": "mrkdwn", "text": "*Unknown:* ${{ steps.scan.outputs.unknown }}"},
            {"type": "mrkdwn", "text": "*Duration:* ${{ steps.scan.outputs.duration }}s"}
          ]}
        ]
      }
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

### Prometheus Metrics Push

```yaml
- name: Push metrics
  if: always()
  run: |
    cat <<EOF | curl --data-binary @- http://pushgateway:9091/metrics/job/cmshunter/instance/${{ github.run_id }}
    cmshunter_targets_total ${{ steps.scan.outputs.total }}
    cmshunter_identified_total ${{ steps.scan.outputs.identified }}
    cmshunter_unknown_total ${{ steps.scan.outputs.unknown }}
    cmshunter_duration_seconds ${{ steps.scan.outputs.duration }}
    EOF
```

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Use `only-confirmed` in gates | Reduces false positives |
| Set `fail-on-unknown` for staging | Catches unexpected deployments |
| Cache results between runs | Speeds up differential scans |
| Use self-hosted runners for scale | Avoids GitHub runner limits |
| Store baselines as artifacts | Enables change detection |
| Version pin action (`@v1`) | Prevents breaking changes |
| Use matrix for multi-env | Parallelizes independent scans |

---

## Related Pages

- [CLI Reference](CLI-Reference) — Flags used in workflows
- [Configuration](Configuration) — Config file for CI
- [Security Model](Security-Model) — Security constraints in CI
- [Performance Tuning](Performance-Tuning) — CI performance optimization