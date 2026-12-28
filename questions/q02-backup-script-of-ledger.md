---
question: 2
title: "Backup-Script-Of-Ledger"
framework: "R-T-F (Role-Task-Format)"
provider: "OpenAI"
model: "GPT 6.0 Luna"
effort: "high"
status: "final"
---

## Scenario

The team realized that Ledger's PostgreSQL, running on EC2 for years, never
had a backup routine. A daily cron job needs to be created to close that
gap (see the general context in
[`context/hill-valley-tech.md`](../context/hill-valley-tech.md)).

## Prompt

```
Role: You are a Staff SRE with experience in PostgreSQL, AWS and Linux. Follow security best practices.
Task: Write a daily backup script for Ledger's PostgreSQL database on EC2. Use pg_dump and gzip, then upload with aws s3 cp to the S3 bucket hvt-ledger-backups (s3://hvt-ledger-backups/). Use this bucket explicitly in the script for upload, listing, and retention; do not require S3_BUCKET in the cron environment. Keep backups in S3 for 30 days and delete only expired Ledger backup objects after a successful upload. Write timestamped logs to /var/log/ledger-backup.log and return distinct, actionable exit codes for each failure stage. Remove the local backup only after a successful S3 upload; preserve it if the upload fails.
Environment information:
Host: ledger-db.internal.hvt.io
Port: 5432
Database: ledger_prod
Backup user: backup_user
Password: PGPASSWORD environment variable, populated by AWS Secrets Manager via the instance's IAM role
AWS Region: us-east-1
Instance OS: Ubuntu 22.04 LTS
Working directory with 80 GB free: /var/backups/ledger
Current average compressed dump size: ~12 GB
Format: bash script that will be run as a cron job
```

## Model

**Model used:** GPT 6.0 Luna (OpenAI), high effort (reported as `gpt-6-luna high` in the execution), December 28, 2026.

**Why this model:** second provider for the challenge (diversification required by the assignment); chosen for its infrastructure scripting and reasoning capabilities. The earlier medium-effort response and manually revised version remain in the Git history.

## Output

Fresh response to the prompt above, as returned by the model. The code and explanatory text are preserved without content edits.

```bash
#!/usr/bin/env bash
# Daily Ledger PostgreSQL backup for cron.
set -uo pipefail
umask 077

readonly LOG_FILE="/var/log/ledger-backup.log"
readonly WORK_DIR="/var/backups/ledger"
readonly BUCKET="hvt-ledger-backups"
readonly S3_PREFIX="ledger_prod_"
readonly DB_HOST="ledger-db.internal.hvt.io"
readonly DB_PORT="5432"
readonly DB_NAME="ledger_prod"
readonly DB_USER="backup_user"
readonly AWS_REGION="us-east-1"

log() {
  printf '%s %s\n' "$(date -u '+%Y-%m-%dT%H:%M:%SZ')" "$*" >>"$LOG_FILE"
}

# 1: logging or configuration failure
if ! touch "$LOG_FILE" 2>/dev/null; then
  exit 1
fi
if [[ -z "${PGPASSWORD:-}" ]]; then
  log "ERROR: PGPASSWORD is not set; check the Secrets Manager environment setup."
  exit 1
fi
if ! command -v pg_dump >/dev/null || ! command -v gzip >/dev/null ||
   ! command -v aws >/dev/null || ! command -v python3 >/dev/null; then
  log "ERROR: required command missing (pg_dump, gzip, aws, or python3)."
  exit 1
fi

# 2: local directory or temporary-file setup failure
if ! mkdir -p "$WORK_DIR"; then
  log "ERROR: cannot create working directory $WORK_DIR."
  exit 2
fi
timestamp="$(date -u '+%Y%m%dT%H%M%SZ')"
local_file="$WORK_DIR/${S3_PREFIX}${timestamp}.sql.gz"
tmp_file="${local_file}.tmp"
trap 'rm -f "$tmp_file"' EXIT

log "Starting backup of database $DB_NAME."
export PGPASSWORD

# 3: pg_dump failure; 4: gzip failure
set +e
pg_dump --host="$DB_HOST" --port="$DB_PORT" --username="$DB_USER" \
  --dbname="$DB_NAME" --no-password --format=plain |
  gzip -c >"$tmp_file"
pipeline_status=("${PIPESTATUS[@]}")
set -e
if (( pipeline_status[0] != 0 )); then
  log "ERROR: pg_dump failed (status ${pipeline_status[0]})."
  exit 3
fi
if (( pipeline_status[1] != 0 )); then
  log "ERROR: gzip failed (status ${pipeline_status[1]})."
  exit 4
fi
if ! mv "$tmp_file" "$local_file"; then
  log "ERROR: could not finalize local backup file."
  exit 4
fi

# 5: upload failure. Keep the local backup for recovery/retry.
s3_uri="s3://${BUCKET}/${S3_PREFIX}${timestamp}.sql.gz"
if ! aws s3 cp "$local_file" "$s3_uri" --region "$AWS_REGION" --only-show-errors; then
  log "ERROR: S3 upload failed; local backup retained at $local_file."
  exit 5
fi
log "Uploaded backup to $s3_uri."

# 6: retention listing failure. Retention runs only after upload succeeds.
cutoff_epoch="$(date -u -d '30 days ago' '+%s')" || {
  log "ERROR: could not calculate retention cutoff."
  exit 6
}
objects_json="$(aws s3api list-objects-v2 --bucket "$BUCKET" \
  --prefix "$S3_PREFIX" --region "$AWS_REGION" --output json)" || {
  log "ERROR: failed to list backup objects in s3://${BUCKET}/${S3_PREFIX}."
  exit 6
}

# Select only timestamped Ledger backup names older than 30 days.
expired_keys="$(python3 -c '
import datetime, json, re, sys
cutoff = int(sys.argv[1])
data = json.load(sys.stdin)
pattern = re.compile(r"^ledger_prod_\d{8}T\d{6}Z\.sql\.gz$")
for item in data.get("Contents", []):
    key = item.get("Key", "")
    if pattern.fullmatch(key):
        modified = datetime.datetime.fromisoformat(
            item["LastModified"].replace("Z", "+00:00")
        ).timestamp()
        if modified < cutoff:
            print(key)
' "$cutoff_epoch" <<<"$objects_json")" || {
  log "ERROR: could not parse the S3 backup listing."
  exit 6
}

# 7: deletion failure. Delete keys individually and stop on the first error.
while IFS= read -r key; do
  [[ -n "$key" ]] || continue
  if ! aws s3api delete-object --bucket "$BUCKET" --key "$key" \
      --region "$AWS_REGION" >/dev/null; then
    log "ERROR: failed to delete expired backup s3://${BUCKET}/${key}."
    exit 7
  fi
  log "Deleted expired backup s3://${BUCKET}/${key}."
done <<<"$expired_keys"

# 8: local cleanup failure
if ! rm -f "$local_file"; then
  log "ERROR: upload succeeded, but could not remove local file $local_file."
  exit 8
fi
log "Backup completed successfully."
exit 0
```

Exit codes: 0 success, 1 logging/configuration, 2 working directory setup, 3 pg_dump, 4 gzip or local file finalization, 5 upload, 6 retention listing/parsing, 7 expired-object deletion, 8 local cleanup.

This uses S3 object LastModified to determine expiry and only considers keys matching the Ledger backup filename pattern. Ensure the instance role can upload, list, and delete objects in this bucket, and arrange for cron to receive PGPASSWORD from your Secrets Manager setup.

## Rationale

**Role:** The Staff SRE framing encourages secure, non-interactive operation, including `umask 077`, environment-provided credentials and explicit error handling.

**Task:** The fixed bucket `hvt-ledger-backups` is used for the upload, listing and retention without requiring a bucket variable in cron. The script uses the S3 object's modification timestamp and the Ledger filename pattern for 30-day retention, only after a successful upload. The revised prompt adds a local-file cleanup rule because the approximately 12 GB daily dumps could exhaust the 80 GB working space within a week. The model now removes the local file at the end of a successful run and preserves it on upload failure. It separates dump, compression, upload, listing, deletion and cleanup failures.

**Format:** The response provides a Bash script followed by exit-code documentation and cron prerequisites.

**Review and validation:** The new output comes from the December 28 rerun, not a manual edit of the previous answer. Bash syntax checked with `bash -n` successfully; no live database dump, S3 upload, deletion, or cron job was executed. The response still needs production validation: free-space and concurrent-job checks, gzip integrity and restore testing, and handling of retained local files after repeated upload or retention errors. These observations are review notes, not modifications to the model's output.
