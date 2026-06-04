# Dependency Management Reference

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## Quick Reference

```bash
# Node.js / npm
npm audit                          # list known vulnerabilities
npm audit --json | jq '.vulnerabilities | keys'
npm audit fix                      # auto-fix patch/minor vulnerabilities
npm audit fix --force              # also fix major (may break things — test first)
npm outdated                       # show all outdated packages
npx npm-check-updates -u           # upgrade all versions in package.json (confirm first)
npm ls <package>                   # check which packages depend on a package

# Python
pip-audit                          # audit installed packages
pip-audit -r requirements.txt
pip list --outdated
pip install --upgrade pip safety
safety check -r requirements.txt

# Rust
cargo audit
cargo outdated

# Go
govulncheck ./...
go list -m -u all
```

---

## Vulnerability Audit Process

Follow this five-step process for every vulnerability identified by an audit
tool or Dependabot alert.

### Step 1: Identify

Run the audit and collect all findings:

```bash
npm audit --json > audit-report.json
jq '.vulnerabilities | to_entries[] | {name: .key, severity: .value.severity, via: .value.via}' \
  audit-report.json
```

For each vulnerability record:
- Package name and version range affected
- CVE ID (if available)
- Severity (critical / high / moderate / low)
- Whether it is a direct dependency or transitive (indirect)

### Step 2: Assess

For each finding, determine:

1. **Is the vulnerable code path reachable?** A CRITICAL vuln in a package
   used only during build (devDependency) does not affect production.
2. **What is the attack surface?** A memory corruption in a CLI tool you
   run locally is different from one in a library used in request handling.
3. **Is there a known exploit in the wild?** Check CISA KEV catalog and
   NVD CVSS exploitability score.

### Step 3: Prioritize

| Priority | Criteria                                                  | Target resolution |
|----------|-----------------------------------------------------------|-------------------|
| P1       | Critical/High, reachable in production, exploit exists    | Within 24 hours   |
| P2       | Critical/High, reachable but no known exploit             | Within 7 days     |
| P3       | Moderate, reachable in production                         | Within 30 days    |
| P4       | Low severity or unreachable code path                     | Next sprint        |

### Step 4: Fix

```bash
# Upgrade a specific package
npm install express@4.19.2

# Upgrade a transitive dependency by overriding it (package.json)
# "overrides": { "vulnerable-package": ">=2.0.1" }

# Update requirements.txt to a safe version
pip install "Django>=4.2.13" && pip freeze > requirements.txt
```

### Step 5: Verify

```bash
# Confirm the vulnerability is resolved
npm audit | grep "found 0 vulnerabilities"

# Run the full test suite to catch regressions
npm test

# Rebuild and scan the Docker image
docker build -t myapp:patched .
trivy image --severity HIGH,CRITICAL myapp:patched
```

---

## Safe Upgrade Strategy

Upgrade incrementally: patch, then minor, then major. Each level carries
increasing risk of breaking changes.

### Patch Upgrades (1.2.3 → 1.2.4)

Low risk. Patch versions should only contain bug fixes and security patches.
Still run your test suite.

```bash
# Upgrade only patch versions
npx npm-check-updates --target patch -u
npm install && npm test
```

### Minor Upgrades (1.2.x → 1.3.0)

Medium risk. New features are added but the API should be backward-compatible
per semver. Read the CHANGELOG for deprecations.

```bash
# Upgrade patch + minor
npx npm-check-updates --target minor -u
npm install && npm test
```

### Major Upgrades (1.x → 2.0.0)

High risk. Breaking changes are expected. Do one major upgrade at a time,
never bulk-upgrade multiple major versions.

1. Read the migration guide (usually in the GitHub releases page or MIGRATION.md)
2. Upgrade in a dedicated branch: `chore/upgrade-express-5`
3. Fix all compilation errors and deprecation warnings
4. Run the full test suite including integration tests
5. Do a manual smoke test of the critical user paths

### Read the Changelog Before Upgrading

Where to find changelogs:

```bash
# npm: view from CLI
npm view express changelog

# GitHub releases page (most common)
gh release list -R expressjs/express

# File in repo root
curl -s https://raw.githubusercontent.com/expressjs/express/master/History.md | head -50
```

---

## Breaking Change Detection

Before upgrading a major version, check for breaking changes systematically.

```bash
# Use npm-diff to compare exported APIs between versions
npx npm-diff express@4 express@5

# Check TypeScript types if available
# Install both versions in separate directories and diff the .d.ts files

# Run depcheck to find unused dependencies (safe to remove)
npx depcheck

# Check if any exports were removed
node -e "const v4 = require('./node_modules_v4/express'); console.log(Object.keys(v4))"
node -e "const v5 = require('./node_modules_v5/express'); console.log(Object.keys(v5))"
```

Key questions:
- Were any exported functions/classes renamed or removed?
- Did any function signatures change (new required parameters)?
- Were any configuration options deprecated or removed?
- Did the minimum Node.js/Python/runtime version change?

---

## License Compliance

Before adding a new dependency, verify its license is compatible with your
project's license and your organization's policy.

### License Categories

| License        | Commercial use | Modify | Distribute | Copyleft | Notes                                  |
|----------------|---------------|--------|------------|----------|----------------------------------------|
| MIT            | Yes           | Yes    | Yes        | No       | Most permissive; fine for all projects |
| Apache 2.0     | Yes           | Yes    | Yes        | No       | Requires NOTICE file; fine for most    |
| BSD 2/3-Clause | Yes           | Yes    | Yes        | No       | Equivalent to MIT for most purposes    |
| ISC            | Yes           | Yes    | Yes        | No       | Used by npm itself; permissive         |
| GPL v2/v3      | Yes           | Yes    | Must share | Yes      | **Copyleft**: any distributed work that incorporates GPL code must also be GPL |
| AGPL v3        | Yes           | Yes    | Must share | Yes      | **Network copyleft**: SaaS use triggers share-alike requirement |
| LGPL           | Yes           | Yes    | Must share | Weak     | Can link dynamically without GPL requirement |
| Proprietary    | Check terms   | No     | No         | N/A      | Must review license terms individually |

**Rule of thumb:** MIT, Apache 2.0, BSD, ISC — approved. GPL/AGPL — legal review required. Proprietary — legal review required.

### Automated License Check

```bash
# Node.js
npx license-checker --production --onlyAllow "MIT;ISC;Apache-2.0;BSD-2-Clause;BSD-3-Clause;0BSD"

# Python
pip-licenses --format=markdown
pip-licenses --fail-on="GPL;AGPL"
```

---

## Dependabot Configuration

```yaml
# .github/dependabot.yml
version: 2

updates:
  # npm (Node.js)
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
      day: monday
      time: "09:00"
      timezone: "Asia/Jakarta"
    open-pull-requests-limit: 10
    target-branch: develop
    groups:
      # Group all minor and patch updates into a single PR
      minor-and-patch:
        applies-to: version-updates
        update-types:
          - minor
          - patch
    ignore:
      # Never auto-upgrade major versions
      - dependency-name: "*"
        update-types: ["version-update:semver-major"]
    labels:
      - dependencies
      - automated
    commit-message:
      prefix: chore
      prefix-development: chore
      include: scope

  # Python
  - package-ecosystem: pip
    directory: /
    schedule:
      interval: weekly
      day: monday
    target-branch: develop
    labels:
      - dependencies
      - automated

  # GitHub Actions
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    labels:
      - dependencies
      - ci
    commit-message:
      prefix: chore(ci)
```

---

## Pitfalls

1. **`npm audit fix --force` in production CI.** The `--force` flag can
   upgrade major versions that break the build or runtime behavior. Use it
   only locally and always run the full test suite before committing.

2. **Ignoring transitive vulnerabilities.** A vulnerability in a package
   you did not install directly is still your problem. Use `npm ls <package>`
   to find the dependency chain and add an `overrides` entry if the
   maintainer has not released a fix.

3. **Pinning to an exact version for production images, then never updating.**
   `"express": "4.18.1"` will never get security updates unless you actively
   upgrade. Use a mix: pin in `package-lock.json` (for reproducibility) but
   keep a regular audit cadence.

4. **Bulk-upgrading major versions across multiple packages at once.**
   When three packages break simultaneously, it is impossible to isolate
   which one caused a test failure. Upgrade one major version per PR.

5. **Not checking licenses of new dependencies.** Adding an AGPL dependency
   to a proprietary SaaS product can obligate you to open-source your entire
   codebase. Check license before `npm install`.

6. **Dependabot PRs going stale.** If Dependabot opens 20 PRs and nobody
   reviews them, they accumulate merge conflicts and become useless. Assign
   a rotation for reviewing Dependabot PRs weekly.

---

## Verification

```bash
# Confirm no HIGH/CRITICAL vulnerabilities remain
npm audit --audit-level=high

# Confirm license compliance
npx license-checker --production \
  --onlyAllow "MIT;ISC;Apache-2.0;BSD-2-Clause;BSD-3-Clause;0BSD;CC0-1.0"

# Confirm Dependabot is configured
cat .github/dependabot.yml

# Confirm all tests still pass after upgrade
npm ci && npm test

# List current package versions for snapshot
npm list --depth=0 --json | jq '.dependencies | to_entries[] | "\(.key)@\(.value.version)"' -r
```
