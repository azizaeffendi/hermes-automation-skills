# Backup and Recovery Reference

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## Quick Reference

```bash
# PostgreSQL — backup
pg_dump -Fc -h localhost -U appuser appdb > backup_$(date +%Y%m%d_%H%M%S).dump

# PostgreSQL — restore
pg_restore -Fc -h localhost -U appuser -d appdb_restored backup.dump

# MySQL — backup
mysqldump -u root -p --single-transaction appdb | gzip > backup_$(date +%Y%m%d).sql.gz

# File backup with rsync (incremental)
rsync -avz --delete /data/uploads/ user@backup-server:/backups/uploads/

# List recent backups
ls -lh /backups/*.dump | tail -10

# Verify a PostgreSQL dump without restoring
pg_restore --list backup.dump | head -20
```

---

## Backup Verification Process

**A backup is only as good as the last successful restore test.**

Untested backups have a failure rate that cannot be estimated until disaster
strikes. Test every backup type on a schedule, in an environment that mirrors
production as closely as possible.

### Verification Schedule

| Backup type          | Test frequency | Method                                     |
|----------------------|----------------|--------------------------------------------|
| Database dump        | Weekly         | Full restore to staging, run smoke queries |
| File/media backup    | Weekly         | Restore sample of files, verify checksums  |
| Configuration backup | Monthly        | Restore to a blank VM, verify service starts |
| Full DR drill        | Quarterly      | Simulate server loss, recover entire stack |

### Automated Verification Script

```bash
#!/usr/bin/env bash
# scripts/verify-backup.sh
set -euo pipefail

BACKUP_FILE="$1"
TEST_DB="backup_verify_$(date +%s)"

echo "Verifying backup: $BACKUP_FILE"

# Create isolated test database
createdb "$TEST_DB"

# Restore
pg_restore -Fc -d "$TEST_DB" "$BACKUP_FILE"

# Run sanity queries
USERS=$(psql -d "$TEST_DB" -tAc "SELECT count(*) FROM users;")
ORDERS=$(psql -d "$TEST_DB" -tAc "SELECT count(*) FROM orders;")

echo "Users: $USERS | Orders: $ORDERS"

if [ "$USERS" -gt 0 ] && [ "$ORDERS" -gt 0 ]; then
  echo "Backup verification PASSED"
else
  echo "Backup verification FAILED: unexpectedly low row counts"
  dropdb "$TEST_DB"
  exit 1
fi

dropdb "$TEST_DB"
```

---

## Database Backup

### PostgreSQL — pg_dump

```bash
# Custom format (compressed, supports parallel restore)
pg_dump \
  --format=custom \
  --verbose \
  --no-owner \
  --no-acl \
  --host="${DB_HOST}" \
  --port="${DB_PORT:-5432}" \
  --username="${DB_USER}" \
  --dbname="${DB_NAME}" \
  --file="backup_${DB_NAME}_$(date +%Y%m%d_%H%M%S).dump"

# Environment variable for password (avoid interactive prompt)
export PGPASSWORD="$DB_PASSWORD"

# Compress further with gzip if using plain SQL format
pg_dump -h "$DB_HOST" -U "$DB_USER" "$DB_NAME" | gzip > backup.sql.gz
```

### PostgreSQL — Full Restore

```bash
# Create target database
createdb -h "$DB_HOST" -U "$DB_ADMIN" "$DB_NAME_RESTORED"

# Restore (custom format)
pg_restore \
  --format=custom \
  --verbose \
  --no-owner \
  --no-acl \
  --host="$DB_HOST" \
  --username="$DB_USER" \
  --dbname="$DB_NAME_RESTORED" \
  backup.dump

# Verify row counts
psql -h "$DB_HOST" -U "$DB_USER" "$DB_NAME_RESTORED" -c \
  "SELECT schemaname, tablename, n_live_tup FROM pg_stat_user_tables ORDER BY n_live_tup DESC LIMIT 10;"
```

### Point-in-Time Recovery (PITR)

PITR requires WAL archiving to be enabled. Use this to recover to any
minute within the WAL retention window (typically 7–30 days).

```bash
# postgresql.conf settings required
# wal_level = replica
# archive_mode = on
# archive_command = 'aws s3 cp %p s3://my-wal-archive/%f'

# Recovery target in recovery.conf (or postgresql.conf for PG12+)
# restore_command = 'aws s3 cp s3://my-wal-archive/%f %p'
# recovery_target_time = '2026-06-04 15:30:00 UTC'
# recovery_target_action = promote
```

For managed databases (RDS, Cloud SQL, Neon), PITR is enabled per a
retention period setting — consult provider documentation. No manual
WAL archiving is needed.

---

## File Backup

### rsync for Incremental Backups

```bash
# Full incremental sync (adds new files, updates changed, removes deleted)
rsync \
  --archive \
  --verbose \
  --delete \
  --compress \
  --exclude="*.tmp" \
  --exclude="*.log" \
  --exclude=".DS_Store" \
  --exclude="node_modules/" \
  --exclude="__pycache__/" \
  /data/uploads/ \
  backup-server:/backups/uploads/

# With --backup: move overwritten/deleted files to a dated directory
rsync \
  --archive \
  --delete \
  --backup \
  --backup-dir="/backups/snapshots/$(date +%Y%m%d)" \
  /data/uploads/ \
  backup-server:/backups/uploads/
```

### Exclude Patterns Reference

```bash
# .rsync-exclude (pass with --exclude-from=.rsync-exclude)
*.tmp
*.log
*.cache
.DS_Store
Thumbs.db
node_modules/
__pycache__/
.venv/
dist/
build/
*.pyc
.git/
```

### Checksum Verification

```bash
# Generate checksums after backup
find /backups/uploads -type f -exec md5sum {} + > checksums.md5

# Verify later
md5sum -c checksums.md5
```

---

## Retention Policy

Apply the **3-2-1 rule** as a minimum:
- **3** copies of data
- **2** different storage media/technologies
- **1** copy stored off-site (geographically separate)

### Retention Schedule

| Backup type        | Retention | Storage                          |
|--------------------|-----------|----------------------------------|
| Hourly snapshots   | 24 hours  | Local NVMe (fast restore)        |
| Daily full backup  | 7 days    | Local + S3 / object storage      |
| Weekly full backup | 4 weeks   | S3 with lifecycle → Glacier      |
| Monthly archive    | 12 months | S3 Glacier / cold storage        |
| Annual archive     | 7 years   | Cold storage (compliance requirement) |

### Automated Retention (S3 Lifecycle Rule)

```json
{
  "Rules": [
    {
      "ID": "backup-retention",
      "Status": "Enabled",
      "Filter": { "Prefix": "backups/" },
      "Transitions": [
        { "Days": 30,  "StorageClass": "STANDARD_IA" },
        { "Days": 90,  "StorageClass": "GLACIER" },
        { "Days": 365, "StorageClass": "DEEP_ARCHIVE" }
      ],
      "Expiration": { "Days": 2555 }
    }
  ]
}
```

---

## Disaster Recovery Runbook Template

```markdown
# DR Runbook: <Service Name>

**RTO target:** <time, e.g., 4 hours>
**RPO target:** <time, e.g., 1 hour>
**Last DR drill:** <date>

---

## Prerequisites
- Access to backup storage (S3 bucket name: `my-backups`)
- SSH access to target recovery server
- Database admin credentials in 1Password vault: `Production DB Admin`
- DNS management access (Cloudflare)

## Step 1: Provision Recovery Environment
1. Launch new server (DigitalOcean/Hetzner/AWS) using the base image/snapshot.
2. SSH in and confirm OS version: `uname -a`
3. Install dependencies: `./scripts/provision.sh`

## Step 2: Restore Database
1. Download latest backup: `aws s3 cp s3://my-backups/db/latest.dump ./`
2. Verify checksum: `md5sum -c latest.dump.md5`
3. Restore: `pg_restore -Fc -d appdb latest.dump`
4. Run smoke queries (see Backup Verification section)

## Step 3: Restore Application Files
1. Sync from S3: `aws s3 sync s3://my-backups/uploads/ /data/uploads/`
2. Verify file count matches expected: `find /data/uploads -type f | wc -l`

## Step 4: Configure and Start Application
1. Copy `.env` from secrets manager: `aws secretsmanager get-secret-value ...`
2. Start application: `docker compose up -d`
3. Run health check: `curl http://localhost:3000/health`

## Step 5: Switch DNS
1. Log into Cloudflare
2. Update A record for `api.example.com` to new server IP
3. Set TTL to 60 seconds during transition
4. Verify propagation: `dig api.example.com +short`

## Step 6: Verify and Monitor
1. Run smoke tests: `npm run test:smoke`
2. Watch error rate for 15 minutes
3. Notify team when service is restored
```

---

## RTO and RPO Definitions

**RTO (Recovery Time Objective):** The maximum acceptable time from a
disaster event until the service is fully operational again.

**RPO (Recovery Point Objective):** The maximum acceptable amount of data
loss measured in time. If RPO = 1 hour, then losing up to 1 hour of
transactions is acceptable.

### How to Set Targets

| Tier | Service type                              | Suggested RTO | Suggested RPO |
|------|-------------------------------------------|---------------|---------------|
| 1    | Revenue-generating, customer-facing API   | 1 hour        | 15 minutes    |
| 2    | Internal tooling, admin panels            | 4 hours       | 1 hour        |
| 3    | Batch processing, analytics               | 24 hours      | 6 hours       |
| 4    | Dev/staging environments                  | 48 hours      | 24 hours      |

**Process for setting targets:**
1. Identify the business cost per hour of downtime.
2. Identify the cost per hour of data loss.
3. Calculate the cost of the backup/HA infrastructure needed to meet
   increasingly aggressive RTO/RPO.
4. Choose the tier where the infrastructure cost is justified by the
   downtime/data-loss cost.

---

## Pitfalls

1. **Never testing restores.** The most common backup pitfall. A backup
   that was never restored may be corrupt, incomplete, or use a format
   that is no longer supported. Restore tests must be on a fixed schedule.

2. **Storing backups on the same server as the data.** A disk failure,
   ransomware attack, or accidental `rm -rf` destroys both. Backups must
   reside on a separate system, ideally a separate geographic region.

3. **Backing up a mounted replica instead of the primary.** If replication
   lag exists, you may backup data that is behind the primary. Use
   `pg_dump` directly on the primary for authoritative backups.

4. **No integrity check on backup completion.** A backup script that exits 0
   even when `pg_dump` produced a partial file is dangerous. Always verify
   file size and checksum after backup, and alert if they are below a threshold.

5. **Retaining too many backups until disk fills.** Without a retention
   policy, backup storage fills up and starts overwriting existing backups
   or failing silently. Apply lifecycle rules.

6. **Not documenting the restore procedure.** Discovering the restore
   process during an incident adds hours to your RTO. Document it in advance,
   and verify the documentation is accurate during DR drills.

---

## Verification

```bash
# Confirm backup ran successfully (check exit code in logs)
tail -50 /var/log/backup.log | grep -E "(PASSED|FAILED|error)"

# Confirm backup file exists and is not empty
ls -lh /backups/*.dump | tail -5

# Confirm backup is readable
pg_restore --list /backups/latest.dump | wc -l  # should be > 0

# Confirm off-site copy exists
aws s3 ls s3://my-backups/db/ | sort | tail -5

# Run a restore verification
bash ./scripts/verify-backup.sh /backups/latest.dump
```
