# Architecture — InstaAuto DM

Status: proposed minimal design for the ₹26,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules and one Meta/Instagram integration.** Modules: operator identity/account connection → verified comment webhook → keyword match → consent/policy/window/rate gate → queued DM/status → consented lead storage → CSV export → audit/error handling. Every mutation passes server-side validation and business-scope authorization.

Data flow: verified comment event → deduplicated comment → keyword match → policy/window/consent check → idempotent outbound job → provider status → consented lead → CSV export. Provider work is queued with bounded retries; export is synchronous for the approved lead volume. A provider or policy block leaves visible state and never false success.

## Conceptual data model and access

- `InstagramAccount(id,businessId,providerAccountId,tokenRef,permissions,status,connectedAt)` — Operator read/write; Worker read. Unique approved account per business.
- `Comment(id,businessId,accountId,providerCommentId,providerEventId,text,matchedRuleId,status,receivedAt)` — Operator read; Worker create/update. Unique provider event/comment ID.
- `OutboundMessage(id,commentId,templateVersion,idempotencyKey,providerMessageId,status,attempts,nextAttemptAt,sanitizedError)` — Operator read/retry; Worker create/update. Unique idempotency key.
- `Consent(id,businessId,leadId,textVersion,grantedAt,evidence)` — Operator read; Worker create from approved interaction. Required before contact storage/export.
- `Lead(id,businessId,commentId,contact,consentId,source,dmStatus,createdAt)` — Operator read/export; Worker create; Commenter no app access.
- `ExportBatch(id,businessId,filters,status,rowCount,checksum,createdBy,createdAt)` — Operator read/create; Worker render/update.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact tokens and raw provider payloads.

All entities carry stable IDs, business scope and created/updated timestamps. Foreign keys prevent cross-account/comment/lead relationships. Consent is required before contact fields are stored/exported. Exact indexes/retention are implemented after IG-01 to IG-06 close.

## State flow and invariants

`received → matched → policy_checked → sent_or_blocked → lead_saved`

- Verified comment event creates `received`; duplicate provider event/comment IDs do not create another record.
- Keyword match: `received → matched`; no match ends as `unmatched` without a DM.
- Policy/window/consent check: `matched → policy_checked`; failure moves to `sent_or_blocked` with a blocked reason and no provider call.
- Provider acceptance: `policy_checked → sent_or_blocked` with sent status; transient failure is retryable; permanent failure is blocked/reviewed.
- Consented lead persistence: `sent_or_blocked → lead_saved` only when approved consent exists; export does not change DM state.

Reject actions that do not apply to the current state and use version/transaction guards on competing mutations. Replaying a provider event or DM job must not duplicate an external effect. No preview or export sends a DM.

## Security and privacy model

- Single-business scope. Every account, comment, message, consent, lead and export query checks business ownership; no public lead dashboard.
- Use maintained operator auth with secure sessions. Worker may match/check/send but cannot change configuration or override consent/policy. Commenters have no app access.
- Verify Meta webhook signatures over the required raw payload, reject stale/replayed events when supported, and persist before acknowledging. Rate-limit public entry points.
- Store tokens server-side as encrypted secret references and rotate at handover. Validate account IDs, comment text, keyword/template and export filters; escape CSV formula prefixes.
- Require explicit consent before contact storage/export and honor retention. Use test accounts/synthetic commenters until production approval; logs/exports redact tokens and unapproved contact fields.

## Product-specific safety / design decisions

- Meta messaging windows and permissions are hard gates; no scraping or unsolicited bulk messaging.
- No DM is marked sent without provider evidence; worker cannot override consent/policy.
- Duplicate comment events and retries are idempotent.
- CSV replaces Google Sheets in the pilot; Sheets is a later-phase decision.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
