# CI/CD Pipeline Reference

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## Quick Reference

```bash
# Trigger a workflow manually via CLI
gh workflow run deploy.yml --ref main

# View latest workflow runs
gh run list --limit 10

# Watch a specific run
gh run watch <run-id>

# Re-run failed jobs only
gh run rerun <run-id> --failed

# Download artifacts
gh run download <run-id> --name build-artifacts

# Check workflow syntax
actionlint .github/workflows/deploy.yml
```

---

## Complete Test + Build + Deploy Workflow

```yaml
# .github/workflows/ci-cd.yml
name: CI / CD

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
  workflow_dispatch:
    inputs:
      environment:
        description: "Target environment"
        required: true
        default: staging
        type: choice
        options: [staging, production]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}

env:
  NODE_VERSION: "20"
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # ── 1. Lint ────────────────────────────────────────────────────────────────
  lint:
    name: Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: npm

      - run: npm ci
      - run: npm run lint
      - run: npm run type-check

  # ── 2. Test matrix ────────────────────────────────────────────────────────
  test:
    name: Test (Node ${{ matrix.node }} / ${{ matrix.os }})
    needs: lint
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        node: ["18", "20", "22"]
        os: [ubuntu-latest, windows-latest]
        exclude:
          - os: windows-latest
            node: "18"     # skip old Node on Windows

    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_PASSWORD: testpassword
          POSTGRES_DB: testdb
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
          cache: npm

      - run: npm ci

      - name: Run unit tests
        run: npm run test:unit -- --coverage

      - name: Run integration tests
        env:
          DATABASE_URL: postgres://postgres:testpassword@localhost:5432/testdb
        run: npm run test:integration

      - name: Upload coverage
        if: matrix.node == '20' && matrix.os == 'ubuntu-latest'
        uses: codecov/codecov-action@v4
        with:
          token: ${{ secrets.CODECOV_TOKEN }}

  # ── 3. Build and push image ───────────────────────────────────────────────
  build:
    name: Build image
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    outputs:
      image-digest: ${{ steps.build.outputs.digest }}
      image-tag: ${{ steps.meta.outputs.tags }}

    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=sha-
            type=ref,event=branch
            type=semver,pattern={{version}}
            type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}

      - name: Build and push
        id: build
        uses: docker/build-push-action@v5
        with:
          context: .
          target: runtime
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Scan image with Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:sha-${{ github.sha }}
          format: sarif
          output: trivy.sarif
          severity: HIGH,CRITICAL

      - uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: trivy.sarif

  # ── 4. Deploy to staging ──────────────────────────────────────────────────
  deploy-staging:
    name: Deploy → Staging
    needs: build
    if: github.ref == 'refs/heads/develop' || github.event_name == 'workflow_dispatch'
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.example.com

    steps:
      - uses: actions/checkout@v4

      - name: Deploy to staging
        env:
          DEPLOY_KEY: ${{ secrets.STAGING_DEPLOY_KEY }}
          IMAGE_TAG: ${{ needs.build.outputs.image-tag }}
        run: |
          echo "$DEPLOY_KEY" | ssh-add -
          ssh -o StrictHostKeyChecking=no deploy@staging.example.com \
            "docker pull $IMAGE_TAG && docker compose up -d"

      - name: Run smoke tests
        run: |
          sleep 15
          curl -f https://staging.example.com/health

  # ── 5. Deploy to production (requires manual approval) ────────────────────
  deploy-production:
    name: Deploy → Production
    needs: [build, deploy-staging]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://example.com

    steps:
      - uses: actions/checkout@v4

      - name: Deploy to production
        env:
          DEPLOY_KEY: ${{ secrets.PROD_DEPLOY_KEY }}
          IMAGE_TAG: ${{ needs.build.outputs.image-tag }}
        run: |
          echo "$DEPLOY_KEY" | ssh-add -
          ssh -o StrictHostKeyChecking=no deploy@prod.example.com \
            "docker pull $IMAGE_TAG && docker compose up -d --no-deps api"

      - name: Verify deployment
        run: |
          sleep 20
          curl -f https://example.com/health

      - name: Notify Slack on success
        if: success()
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {"text": "Production deploy succeeded: ${{ github.sha }}"}
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}

      - name: Notify Slack on failure
        if: failure()
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {"text": "PRODUCTION DEPLOY FAILED: ${{ github.sha }} — immediate attention required"}
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

---

## Branch Protection Configuration

Configure via GitHub Settings → Branches → Add protection rule, or via API:

```bash
gh api repos/{owner}/{repo}/branches/main/protection \
  --method PUT \
  --field required_status_checks='{"strict":true,"contexts":["lint","test (20, ubuntu-latest)","build"]}' \
  --field enforce_admins=true \
  --field required_pull_request_reviews='{"required_approving_review_count":1,"dismiss_stale_reviews":true}' \
  --field restrictions=null
```

Recommended settings for `main`:

| Setting                             | Value          |
|-------------------------------------|----------------|
| Require status checks               | lint, test, build |
| Require branches to be up to date   | Yes            |
| Require PR reviews                  | 1 approver     |
| Dismiss stale reviews on push       | Yes            |
| Require review from code owners     | Yes (if CODEOWNERS exists) |
| Restrict force pushes               | Yes            |
| Restrict deletions                  | Yes            |
| Require conversation resolution     | Yes            |

---

## Environment Promotion: dev → staging → production

```
main branch push
       │
       ▼
   ┌────────┐
   │  Test  │  (automated, fails fast)
   └───┬────┘
       │ pass
       ▼
   ┌────────┐
   │ Build  │  (create and push Docker image)
   └───┬────┘
       │ success
       ▼
   ┌──────────┐
   │ Staging  │  (automatic deploy on develop branch)
   └────┬─────┘
        │ smoke tests pass
        ▼
   ┌──────────────────────────────┐
   │  Production Approval Gate    │  ← GitHub Environment requires
   │  (at least 1 reviewer must   │    a named reviewer to approve
   │   click "Approve" in UI)     │
   └──────────────┬───────────────┘
                  │ approved
                  ▼
            ┌──────────┐
            │Production│
            └──────────┘
```

Set up approval gates:

1. Go to Settings → Environments → New environment → "production"
2. Check "Required reviewers" and add team members or teams
3. Optionally set "Deployment branches" to `main` only

---

## Secrets Management in Pipelines

### GitHub Secrets Hierarchy

```
Organization secrets   → available to all repos in org
Repository secrets     → available to all workflows in the repo
Environment secrets    → only available when deploying to that environment
```

### Setting Secrets via CLI

```bash
# Repository secret
gh secret set DATABASE_URL --body "postgres://..."

# Environment secret
gh secret set DATABASE_URL --env production --body "postgres://prod-host..."

# From a file
gh secret set TLS_CERT < ./certs/production.crt

# List secrets (values are never shown)
gh secret list
gh secret list --env production
```

### Referencing Secrets in Workflows

```yaml
env:
  DATABASE_URL: ${{ secrets.DATABASE_URL }}

steps:
  - name: Deploy
    env:
      API_KEY: ${{ secrets.PROD_API_KEY }}
    run: ./deploy.sh
```

### What NOT to Do

```yaml
# WRONG: secret value will appear in logs
run: echo "Database is ${{ secrets.DATABASE_URL }}"

# WRONG: secret in a public output
outputs:
  db-url: ${{ secrets.DATABASE_URL }}
```

---

## Rollback Strategy

### Fast Rollback via Re-Deploy

```bash
# Find the last successful production workflow run
gh run list --workflow=ci-cd.yml --branch=main --status=success --limit=5

# Re-run the previous run (which used the previous image SHA)
gh run rerun <previous-run-id>
```

### Docker Image Rollback

```bash
# On the production server
docker ps                          # note current image
docker compose down api
# Update compose file to previous image tag, then:
docker pull ghcr.io/owner/myapp:sha-<previous-sha>
docker compose up -d api
curl -f https://example.com/health
```

### Automated Rollback in Workflow

```yaml
- name: Deploy
  id: deploy
  run: ./scripts/deploy.sh ${{ env.IMAGE_TAG }}

- name: Rollback on failure
  if: failure() && steps.deploy.outcome == 'failure'
  run: |
    echo "Deploy failed — rolling back to previous image"
    ssh deploy@prod.example.com "docker compose up -d --no-deps api" \
      -e IMAGE_TAG=${{ env.PREVIOUS_IMAGE_TAG }}
```

Store `PREVIOUS_IMAGE_TAG` as an output of the "read current deployed version"
step before each deployment.

---

## Pitfalls

1. **Checking out code with the wrong ref in deploy jobs.** If the `deploy`
   job checks out `main` but the build job ran on a specific SHA, they may
   differ. Always pin checkouts to `${{ github.sha }}` in deploy jobs.

2. **Hardcoding environment variables in workflow YAML.** Secrets checked
   into `.github/workflows/` are visible to anyone with read access. Use
   `secrets.*` or `vars.*` for all sensitive and environment-specific values.

3. **No concurrency group.** Without `concurrency:`, two pushes in quick
   succession can result in an older deploy finishing after a newer one,
   leaving production on an older version.

4. **Skipping the staging gate.** Merging directly to `main` without first
   validating on `develop`/staging removes the safety buffer. Enforce the
   promotion path with branch protection rules.

5. **Large test matrices on every push.** Running 6-matrix jobs on every
   commit to a draft PR wastes minutes and budget. Use `fail-fast: true`
   for PRs and only run the full matrix on `main`.

6. **Not pinning Action versions.** `uses: actions/checkout@main` can break
   silently when the action is updated. Pin to a SHA: `uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683`.

7. **Missing notification on production failure.** If no one is alerted when
   the deploy job fails, issues go undetected. Always add a Slack/PagerDuty
   notification on `if: failure()` for production jobs.

---

## Verification

```bash
# Validate workflow YAML syntax
actionlint .github/workflows/ci-cd.yml

# Dry-run a workflow locally with act
act push -W .github/workflows/ci-cd.yml --secret-file .env.test

# Check environment protection rules are set
gh api repos/{owner}/{repo}/environments/production | jq '.protection_rules'

# Confirm secrets are set
gh secret list --env production

# View recent runs and their status
gh run list --workflow=ci-cd.yml --limit=10

# Verify branch protection is active
gh api repos/{owner}/{repo}/branches/main/protection | jq '.required_status_checks'
```
