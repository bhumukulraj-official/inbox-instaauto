# Deployment, integrations and operations — InstaAuto DM

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, Meta app, database or production URL exists yet. Runtime: one Next.js full-stack application with one Meta/Instagram integration, a bounded DM worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS and raw-body webhook support, one PostgreSQL database and private lead-export storage.
- One approved Meta app and Instagram business account with required permissions/app review (IG-01), webhook subscription (IG-02), one keyword rule and one approved DM template/version (IG-03).
- Client owner supplies messaging-window/consent/contact fields (IG-04), rate limits/deduplication/retry/blocked behavior (IG-05), CSV fields/consent evidence/retention/access (IG-06), representative comment/DM fixtures and acceptance signatory.
- The client pays Meta/hosting and any provider fees directly. No Google Sheets, multi-account or bulk-DM account is required.

## Provider-specific readiness

Close IG-01 to IG-06 before activation. Verify `../architecture/INTEGRATION_CONTRACT_META.md` with Meta test users/app-review-approved access: comment webhook signature, keyword match, policy/window/consent gate, DM send/status and duplicate event handling. A denied permission, expired window or missing consent must be visibly blocked/not sent, never a false sent status.

## Environment separation

Use separate synthetic development, staging and production Meta apps/accounts, databases and export prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and operator session.
- `META_APP_ID`, `META_APP_SECRET`, `META_ACCESS_TOKEN`, `META_WEBHOOK_VERIFY_TOKEN`, `META_WEBHOOK_SECRET`, `INSTAGRAM_BUSINESS_ACCOUNT_ID`, `META_API_VERSION` — approved account/webhook access.
- `COMMENT_KEYWORD`, `KEYWORD_MATCH_MODE`, `DM_TEMPLATE_VERSION` — approved matching and message.
- `MESSAGING_WINDOW_RULE`, `CONSENT_REQUIRED=true`, `DM_RATE_LIMIT`, `DM_MAX_ATTEMPTS` — policy/consent/rate/retry controls.
- `CSV_FIELDS`, `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `LEAD_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — private export, retention and sanitized logging.

Never commit commenter/lead contact data, Meta tokens, webhook secrets or session secrets. Use synthetic comments/leads until production consent/retention is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private export storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed DM worker with `npm run worker`. Configure the Meta test webhook with raw-body signature verification. Run F1–F4 smoke and failure cases: denied permission/personal account, invalid/duplicate comment, expired window/missing consent, rate limit and failed export.
4. Verify one approved comment-to-DM path, provider message ID/status, consented lead storage and CSV export. Replay the same comment/event and confirm no duplicate DM/lead. Confirm blocked/out-of-window comments are visibly not sent and no Sheets call occurs.
5. Deploy production only after app review and client approval. Record version, migration, keyword/template versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client owner/technical contact owns database/export backups, Meta app recovery and lead/consent retention. Proposed baseline until IG-06/IG-08 close: daily encrypted PostgreSQL and private-export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Comment/lead/consent/export retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe Meta auth/webhook failures, policy/window blocks, DM failures/old jobs, rate limits, export failures, database health and backup age. Alert through one client-approved channel without commenter/lead payloads or secrets. Track Meta/hosting usage against the approved cap and pause sends on repeated permanent failure or budget exhaustion.

## Minimal incident runbook

- **Meta outage/expired token/permission:** pause DM sends, preserve queued work, re-authorize/rotate and replay idempotently; verify no duplicate DMs/leads.
- **Policy/window/consent incident:** stop affected sends, preserve policy evidence, obtain owner correction and review impacted comments/leads before resuming.
- **Commenter/lead data exposure:** revoke affected sessions/exports/tokens, stop public sharing, preserve sanitized evidence and notify the client owner under the approved response process.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
