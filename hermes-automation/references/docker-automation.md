# Docker Workflow Automation Reference

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## Quick Reference

```bash
# Build
docker build -t myapp:latest .
docker build -t myapp:1.2.0 --target runtime .

# Run
docker run --rm -it -p 3000:3000 --env-file .env myapp:latest
docker run -d --name myapp -p 3000:3000 --restart unless-stopped myapp:latest

# Inspect
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker logs -f myapp
docker exec -it myapp sh

# Cleanup
docker system prune -f                     # remove stopped containers + dangling images
docker image prune -a --filter "until=48h" # remove images older than 48h
docker volume prune -f

# Compose
docker compose up -d --build
docker compose down -v           # also removes volumes
docker compose logs -f api
docker compose exec api sh
```

---

## Multi-Stage Build Pattern

Multi-stage builds produce small, clean runtime images by separating the
build environment (with compilers, dev tools) from the final image (runtime
only).

### Node.js Example

```dockerfile
# ── Stage 1: dependency install ───────────────────────────────────────────────
FROM node:20-alpine AS deps
WORKDIR /app

# Copy manifests first to leverage layer cache
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

# ── Stage 2: build ────────────────────────────────────────────────────────────
FROM node:20-alpine AS builder
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci                          # full deps including devDependencies

COPY . .
RUN npm run build                   # emits to /app/dist

# ── Stage 3: runtime ──────────────────────────────────────────────────────────
FROM node:20-alpine AS runtime
WORKDIR /app

ENV NODE_ENV=production

# Copy only what the app needs to run
COPY --from=deps    /app/node_modules ./node_modules
COPY --from=builder /app/dist        ./dist
COPY package.json ./

# Security: run as non-root (see Non-Root User section)
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1

CMD ["node", "dist/server.js"]
```

Build targets:

```bash
docker build --target deps    -t myapp:deps    .   # only deps layer
docker build --target builder -t myapp:builder .   # full build
docker build --target runtime -t myapp:latest  .   # production image
```

---

## .dockerignore

A well-configured `.dockerignore` prevents secrets, test files, and local
tooling from entering the build context, which speeds up builds and reduces
image surface area.

```
# Version control
.git
.gitignore

# Dependencies (will be installed inside container)
node_modules
vendor
__pycache__
*.pyc
.venv
venv

# Build artifacts (will be regenerated inside container)
dist
build
out
*.egg-info

# Tests and coverage
coverage
.nyc_output
.pytest_cache
*.test.js
*.spec.js
tests/
__tests__/

# Local environment and secrets
.env
.env.*
!.env.example
*.pem
*.key
*.crt
secrets/

# Editor and OS
.DS_Store
Thumbs.db
.idea
.vscode
*.swp
*.swo

# Logs
logs
*.log
npm-debug.log*

# Docker files (no need to copy into themselves)
Dockerfile*
docker-compose*
.dockerignore

# Documentation
docs/
*.md
!README.md

# CI
.github
.circleci
.travis.yml
```

---

## Layer Caching Optimization

Docker caches each layer. When a layer changes, all subsequent layers are
invalidated. The key rule: **copy files that change rarely before files that
change often**.

### Before (no caching)

```dockerfile
# Bad: source copy before dependency install
# Any code change invalidates the npm install layer
COPY . .
RUN npm ci
```

### After (cache-friendly)

```dockerfile
# Good: dependency manifests first
COPY package.json package-lock.json ./
RUN npm ci
# npm ci layer is cached as long as package*.json don't change
COPY . .
```

### Advanced: BuildKit Cache Mounts

```dockerfile
# Uses a persistent cache mount that survives across builds
RUN --mount=type=cache,target=/root/.npm \
    npm ci --prefer-offline

# Python with pip cache
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt
```

Enable BuildKit:

```bash
DOCKER_BUILDKIT=1 docker build .
# or set in daemon.json: { "features": { "buildkit": true } }
```

---

## Image Size Optimization

### Use Alpine Base Images

| Image             | Compressed size |
|-------------------|-----------------|
| `node:20`         | ~370 MB         |
| `node:20-slim`    | ~80 MB          |
| `node:20-alpine`  | ~45 MB          |

### Remove Package Manager Cache

```dockerfile
# apk (Alpine)
RUN apk add --no-cache curl wget

# apt (Debian/Ubuntu) — always clean in the same RUN command
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl wget \
 && rm -rf /var/lib/apt/lists/*

# pip
RUN pip install --no-cache-dir -r requirements.txt
```

### Combine RUN Commands

Each `RUN` creates a new layer. Combine related commands to reduce layer count:

```dockerfile
# Bad: 3 layers
RUN apt-get update
RUN apt-get install -y curl
RUN rm -rf /var/lib/apt/lists/*

# Good: 1 layer
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*
```

### Distroless for Maximum Reduction

```dockerfile
FROM node:20-alpine AS builder
# ... build steps ...

FROM gcr.io/distroless/nodejs20-debian12 AS runtime
COPY --from=builder /app/dist /app/dist
COPY --from=builder /app/node_modules /app/node_modules
CMD ["/app/dist/server.js"]
```

---

## Health Checks

### HEALTHCHECK Instruction

```dockerfile
HEALTHCHECK \
  --interval=30s \   # how often to run the check
  --timeout=5s \     # how long before the check is considered hung
  --start-period=15s \ # grace period for container startup
  --retries=3 \      # consecutive failures before marking unhealthy
  CMD curl -f http://localhost:3000/health || exit 1
```

Use `wget` on Alpine (no curl by default):

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1
```

### Health Endpoint Implementation (Node.js/Express)

```javascript
// GET /health
app.get('/health', async (req, res) => {
  const checks = {
    uptime: process.uptime(),
    timestamp: new Date().toISOString(),
    status: 'ok',
    services: {}
  };

  try {
    await db.raw('SELECT 1');
    checks.services.database = 'ok';
  } catch (err) {
    checks.services.database = 'error';
    checks.status = 'degraded';
  }

  const statusCode = checks.status === 'ok' ? 200 : 503;
  res.status(statusCode).json(checks);
});
```

Response format:

```json
{
  "uptime": 1234.56,
  "timestamp": "2026-06-05T08:00:00.000Z",
  "status": "ok",
  "services": {
    "database": "ok"
  }
}
```

---

## Non-Root User Security

By default, containers run as root (UID 0). This is dangerous: a container
escape gives the attacker root on the host.

### Alpine (adduser/addgroup)

```dockerfile
RUN addgroup -S appgroup \
 && adduser -S appuser -G appgroup

# Ensure the working directory is owned by the user
RUN chown -R appuser:appgroup /app

USER appuser
```

### Debian/Ubuntu (useradd)

```dockerfile
RUN groupadd --system appgroup \
 && useradd --system --gid appgroup --shell /bin/false appuser

RUN chown -R appuser:appgroup /app
USER appuser
```

### Verify at build time

```bash
docker run --rm myapp:latest whoami          # should print "appuser"
docker run --rm myapp:latest id              # uid and gid should not be 0
```

---

## docker-compose for Development

```yaml
# docker-compose.yml
version: "3.9"

services:
  api:
    build:
      context: .
      target: builder         # use the build stage for hot reload
    env_file: .env
    ports:
      - "3000:3000"
    volumes:
      - .:/app                # mount source for live reload
      - /app/node_modules     # anonymous volume prevents overwriting container's node_modules
    command: npm run dev
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    env_file: .env
    environment:
      POSTGRES_DB: ${DB_NAME:-appdb}
      POSTGRES_USER: ${DB_USER:-app}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-secret}
    volumes:
      - pg_data:/var/lib/postgresql/data
      - ./db/init:/docker-entrypoint-initdb.d  # run SQL on first start
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-app}"]
      interval: 10s
      timeout: 5s
      retries: 5
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 3
    ports:
      - "6379:6379"

volumes:
  pg_data:
  redis_data:
```

---

## Container Security Scanning

### Docker Scout (built into Docker Desktop / Hub)

```bash
# Scan local image
docker scout cves myapp:latest

# Quickview summary
docker scout quickview myapp:latest

# Compare with a previous version
docker scout compare myapp:latest --to myapp:1.1.0

# Recommendations
docker scout recommendations myapp:latest
```

### Trivy (open-source, CI-friendly)

```bash
# Install
brew install trivy              # macOS
apt-get install trivy           # Debian

# Scan image
trivy image myapp:latest

# Scan with severity filter
trivy image --severity HIGH,CRITICAL myapp:latest

# Output as JSON for CI processing
trivy image --format json --output trivy-report.json myapp:latest

# Scan filesystem (useful in CI before building)
trivy fs --security-checks vuln,config .
```

### GitHub Actions Integration

```yaml
- name: Run Trivy vulnerability scanner
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: myapp:${{ github.sha }}
    format: sarif
    output: trivy-results.sarif
    severity: HIGH,CRITICAL

- name: Upload Trivy scan results to GitHub Security
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: trivy-results.sarif
```

---

## Pitfalls

1. **Running as root.** The default UID in most base images is 0. Always
   add and switch to a non-root user in your Dockerfile before the CMD line.

2. **Storing secrets in ENV instructions.** `ENV SECRET_KEY=abc123` bakes
   the secret into the image and every layer history. Pass secrets at runtime
   with `--env-file` or Docker secrets, never at build time.

3. **Copying `.env` into the image.** If `.dockerignore` does not exclude
   `.env`, your credentials ship with the image. Always list `.env` (and
   `.env.*`) in `.dockerignore`.

4. **No `.dockerignore` at all.** Without it, `COPY . .` sends your entire
   repository (including `node_modules`, `.git`, test fixtures, and local
   secrets) to the build context. This slows builds and pollutes images.

5. **Using `latest` tag in production.** `latest` is mutable — pulling
   `myapp:latest` today and tomorrow may give different images. Pin to a
   specific digest or version tag in production compose files and deployment
   manifests.

6. **Multi-stage build with wrong --from reference.** If you rename a stage,
   all `COPY --from=<old-name>` instructions silently copy nothing. Use the
   stage name everywhere consistently.

7. **Not pinning base image versions.** `FROM node:20-alpine` can change
   when Alpine releases a patch. For reproducible builds, pin to a digest:
   `FROM node:20-alpine@sha256:abc123...`

---

## Verification

```bash
# Confirm image built and check size
docker images myapp

# Check which user the container runs as
docker run --rm myapp:latest id

# Inspect environment variables (confirm no secrets baked in)
docker inspect myapp:latest | jq '.[0].Config.Env'

# Run health check manually
docker run -d --name test-myapp -p 3000:3000 myapp:latest
sleep 5
curl -f http://localhost:3000/health
docker inspect --format='{{.State.Health.Status}}' test-myapp
docker rm -f test-myapp

# Verify .dockerignore is working (check build context size in output)
docker build --no-cache . 2>&1 | grep "Sending build context"

# Scan for HIGH/CRITICAL vulnerabilities
trivy image --severity HIGH,CRITICAL --exit-code 1 myapp:latest
```
