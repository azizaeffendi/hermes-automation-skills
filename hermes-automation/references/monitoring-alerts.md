# Monitoring and Alerting Reference

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## Quick Reference

```bash
# Check health endpoint
curl -sf http://localhost:3000/health | jq .
curl -sf https://api.example.com/health || echo "UNHEALTHY"

# Response time measurement
curl -o /dev/null -s -w "Connect: %{time_connect}s  TTFB: %{time_starttransfer}s  Total: %{time_total}s\n" \
  https://api.example.com/health

# One-liner uptime check from cron (logs failures only)
curl -sf https://api.example.com/health > /dev/null || \
  curl -s -X POST https://hooks.slack.com/... -d '{"text":"API health check FAILED"}'

# Check if a port is open
nc -zv api.example.com 443

# Show top 10 slowest recent requests from nginx log
awk '{print $NF, $7}' /var/log/nginx/access.log | sort -n | tail -10
```

---

## Health Check Endpoint Pattern

Every service must expose a `GET /health` endpoint that returns the service
status and dependency health. Monitoring systems poll this endpoint.

### Response Format

```json
{
  "status": "ok",
  "version": "1.4.2",
  "uptime": 86400,
  "timestamp": "2026-06-05T08:00:00.000Z",
  "checks": {
    "database": {
      "status": "ok",
      "latency_ms": 3
    },
    "redis": {
      "status": "ok",
      "latency_ms": 1
    },
    "external_payment_api": {
      "status": "degraded",
      "latency_ms": 4200,
      "message": "High latency but responding"
    }
  }
}
```

HTTP status codes:

| `status` value | HTTP code | Meaning                                            |
|----------------|-----------|----------------------------------------------------|
| `ok`           | 200       | All checks pass                                    |
| `degraded`     | 200       | Serving traffic but one dependency is slow/partial |
| `unhealthy`    | 503       | Critical dependency down, not serving traffic      |

### Node.js/Express Implementation

```javascript
const HEALTH_TIMEOUT_MS = 3000;

async function checkDatabase(db) {
  const start = Date.now();
  try {
    await Promise.race([
      db.raw('SELECT 1'),
      new Promise((_, reject) =>
        setTimeout(() => reject(new Error('timeout')), HEALTH_TIMEOUT_MS)
      )
    ]);
    return { status: 'ok', latency_ms: Date.now() - start };
  } catch (err) {
    return { status: 'error', latency_ms: Date.now() - start, message: err.message };
  }
}

async function checkRedis(redis) {
  const start = Date.now();
  try {
    await redis.ping();
    return { status: 'ok', latency_ms: Date.now() - start };
  } catch (err) {
    return { status: 'error', latency_ms: Date.now() - start, message: err.message };
  }
}

app.get('/health', async (req, res) => {
  const [dbCheck, redisCheck] = await Promise.allSettled([
    checkDatabase(db),
    checkRedis(redis)
  ]);

  const checks = {
    database: dbCheck.status === 'fulfilled' ? dbCheck.value : { status: 'error' },
    redis:    redisCheck.status === 'fulfilled' ? redisCheck.value : { status: 'error' }
  };

  const allOk = Object.values(checks).every(c => c.status === 'ok');
  const anyError = Object.values(checks).some(c => c.status === 'error');

  const overallStatus = allOk ? 'ok' : anyError ? 'unhealthy' : 'degraded';

  res.status(overallStatus === 'unhealthy' ? 503 : 200).json({
    status: overallStatus,
    version: process.env.npm_package_version,
    uptime: Math.floor(process.uptime()),
    timestamp: new Date().toISOString(),
    checks
  });
});
```

---

## Alert Thresholds

Define these thresholds in your monitoring tool (Prometheus alerting rules,
Datadog monitors, UptimeRobot advanced alerts, etc.).

### Latency (p95 response time)

| Level    | Threshold  | Action                                   |
|----------|------------|------------------------------------------|
| Warning  | > 500 ms   | Notify on-call via Slack                 |
| Critical | > 2,000 ms | Page on-call (PagerDuty/OpsGenie)        |
| SLA      | > 5,000 ms | Incident auto-created; status page updated |

### Error Rate (5xx / total requests)

| Level    | Threshold | Action                                    |
|----------|-----------|-------------------------------------------|
| Warning  | > 1%      | Notify on-call via Slack                  |
| Critical | > 5%      | Page on-call immediately                  |
| Incident | > 10%     | Declare incident; notify status page       |

### CPU Utilization

| Level    | Threshold | Action                                    |
|----------|-----------|-------------------------------------------|
| Warning  | > 70%     | Investigate, consider scaling             |
| Critical | > 90%     | Auto-scale or manual intervention         |

### Memory Utilization

| Level    | Threshold | Action                                    |
|----------|-----------|-------------------------------------------|
| Warning  | > 80%     | Check for memory leaks; notify on-call    |
| Critical | > 95%     | Restart pod/container; investigate leak   |

### Disk Usage

| Level    | Threshold | Action                                    |
|----------|-----------|-------------------------------------------|
| Warning  | > 75%     | Clean logs, purge old data                |
| Critical | > 90%     | Immediate cleanup or volume expansion     |

---

## Runbook Template

Copy and fill in one runbook per service. Store in `docs/runbooks/`.

```markdown
# Runbook: <Service Name>

**Owner:** <team or individual>  
**Last reviewed:** <date>  
**SLA:** <e.g., 99.9% uptime, p95 < 500ms>

---

## Service Down

**Symptoms:** Health check returning 503; all uptime monitors red.

**Immediate steps:**
1. Check pod/container status: `kubectl get pods -n production` or `docker ps`
2. Check recent logs: `kubectl logs -n production deploy/api --tail=100`
   or `docker logs --tail=100 api`
3. Check if the database is reachable from the service host.
4. If the container is crash-looping, check for OOMKilled events:
   `kubectl describe pod <pod-name> -n production`

**Resolution:**
- OOMKilled: increase memory limit in deployment manifest, redeploy
- Database unreachable: check DB health (see Database Issues section)
- Image pull error: verify GHCR credentials and image tag
- Config error: compare environment variables with the last known-good deploy

**Rollback:**
```bash
gh run rerun <last-successful-run-id>
```

---

## High Latency (p95 > 2s)

**Symptoms:** Latency alert firing; users reporting slow responses.

**Immediate steps:**
1. Check APM dashboard for slow traces.
2. Look for N+1 queries in the query logs.
3. Check database slow query log: `SELECT * FROM pg_stat_statements ORDER BY total_time DESC LIMIT 10;`
4. Check if a background job is starving the CPU.
5. Check external dependency latency (payment provider, auth service).

**Resolution:**
- Slow queries: add index, or optimize query
- High CPU: scale horizontally or identify runaway process
- External dependency: enable circuit breaker, return cached response

---

## Database Issues

**Symptoms:** Health check shows `database: error`; connection errors in logs.

**Immediate steps:**
1. Check DB server health: `pg_isready -h <host> -U <user>`
2. Check active connections: `SELECT count(*) FROM pg_stat_activity;`
3. Check for long-running transactions: `SELECT pid, now() - query_start, query FROM pg_stat_activity WHERE state = 'active' ORDER BY 2 DESC;`
4. Check disk space on DB server.

**Resolution:**
- Connection pool exhausted: tune `max_connections` and pool size
- Long-running query blocking: `SELECT pg_terminate_backend(<pid>);`
- Replication lag: check replica for lag; route reads to primary temporarily
```

---

## Incident Response Steps

### 1. Detect

Monitoring alerts fire. The first responder (on-call) receives a notification
within 1 minute of the threshold being crossed. Detection sources:
- Uptime monitor (external HTTP check)
- APM alert (latency or error rate)
- Log-based alert (ERROR count spike)
- User report (always treat as P1 until proven otherwise)

### 2. Alert

Notify the team immediately. Do not investigate alone in silence.

```
@channel INCIDENT: <service> is <symptom> since <time>.
Impact: <who is affected and how>.
On-call: <name> is investigating.
Status page update: <link>
```

Post to `#incidents` channel and update the status page to "Investigating"
within 5 minutes of detection.

### 3. Investigate

Follow the appropriate runbook section. Work in a shared Slack thread so
the team can see what you are trying and contribute. Use structured logging
and APM traces — do not guess.

### 4. Resolve

Apply the fix, verify via health endpoint and monitoring dashboard. Do not
close the incident until metrics return to normal for at least 5 consecutive
minutes.

Update status page to "Resolved" with a one-line summary of the root cause.

### 5. Postmortem

For any incident lasting > 30 minutes or impacting > 5% of users:

1. Write a postmortem within 48 hours (use the template in `docs/postmortem-template.md`)
2. Root cause must be identified — "unknown" is not acceptable
3. Action items must have owners and due dates
4. Share with the team; no blame, focus on systemic fixes

---

## Uptime Monitoring Setup

### UptimeRobot (free tier: 50 monitors, 5-minute interval)

1. Sign up at uptimerobot.com
2. Add monitor: HTTP(s) → `https://api.example.com/health`
3. Alert contacts: email + Slack webhook
4. Keyword monitor: check body contains `"status":"ok"`
5. Set friendly name matching the service name for easy incident correlation

### Better Uptime (paid, 1-minute checks, on-call scheduling)

```bash
# Create monitor via API
curl -X POST https://betteruptime.com/api/v2/monitors \
  -H "Authorization: Bearer $BETTER_UPTIME_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://api.example.com/health",
    "monitor_type": "status",
    "check_frequency": 60,
    "expected_status_codes": [200],
    "request_timeout": 10,
    "confirmation_period": 120,
    "name": "API Health"
  }'
```

### Self-hosted: Upptime (GitHub Actions powered)

Create `.github/workflows/upptime.yml` using the `upptime/upptime` action
and define monitors in `.upptime/config.yml`. Stores history as GitHub issues
and renders a status page on GitHub Pages.

---

## Pitfalls

1. **Health endpoint always returns 200.** If the handler catches all errors
   silently and always returns 200, monitoring is blind. The endpoint must
   reflect actual dependency health with appropriate 503 responses.

2. **Monitoring only the load balancer, not the instances.** A healthy LB
   with two sick pods still passes a single health check. Monitor each
   instance or use Kubernetes liveness/readiness probes.

3. **Alert fatigue.** Setting thresholds too aggressively causes false
   positives, and on-call engineers start ignoring alerts. Tune thresholds
   to have < 5% false positive rate over 2 weeks before trusting them.

4. **No runbook linked in the alert.** An alert with no runbook forces the
   on-call engineer to investigate from scratch at 3 AM. Every alert must
   include a runbook URL.

5. **Postmortems without action items.** A blameless postmortem that ends
   with "we'll be more careful" does not prevent recurrence. Every
   postmortem must have concrete, assigned, time-bounded action items.

6. **Not testing alert routing.** Configuring PagerDuty and then never
   verifying that pages actually reach the right person means you only
   discover the misconfiguration during a real incident.

---

## Verification

```bash
# Health check responds correctly
curl -sf https://api.example.com/health | jq .status

# Simulate unhealthy state and confirm 503
# (stop the database, then check)
docker stop db
curl -o /dev/null -s -w "%{http_code}" http://localhost:3000/health
# expected: 503

# Confirm health endpoint latency is acceptable
curl -o /dev/null -s -w "%{time_total}\n" http://localhost:3000/health
# expected: < 0.5 seconds

# Verify alert webhook works (Slack)
curl -X POST $SLACK_WEBHOOK_URL \
  -H "Content-Type: application/json" \
  -d '{"text": "Test alert from monitoring verification"}'

# List active UptimeRobot monitors
curl -s "https://api.uptimerobot.com/v2/getMonitors" \
  -d "api_key=$UPTIMEROBOT_API_KEY&format=json" | jq '.monitors[] | {name, status}'
# status: 2 = up, 9 = down
```
