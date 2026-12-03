# Architecture Decision Records — InstaAuto DM

These records cover the ₹26,500 bounded pilot for one approved Instagram business account and CSV lead export.

## ADR-001 — Next.js full-stack application with one Meta integration

- **Status:** Accepted
- **Context:** The original concept added Google Sheets to Instagram automation. Meta app review/messaging policy plus a second outside API is too much for this price. The core job is comment-to-consented-lead with a usable export.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and one Meta/Instagram integration. Store leads in the app and export CSV. Do not add the Google Sheets adapter, multi-account support or bulk messaging.
- **Consequences:** The pilot has one provider approval and one export path. The client must close Meta permissions/app review before build. Sheets, additional accounts or bulk campaigns require a new ADR and scope/price review.

## ADR-002 — PostgreSQL for comments, consent, messages and leads

- **Status:** Accepted
- **Context:** Meta events can repeat, and a DM can be accepted before a timeout. Consent and policy checks must be auditable before a lead is exported.
- **Decision:** Use PostgreSQL for `InstagramAccount`, `Comment`, `OutboundMessage`, `Lead`, `Consent`, `ProviderEvent`, `ExportBatch` and `AuditEntry`. Enforce unique provider event/comment IDs and a unique DM idempotency key (comment + template version). Store only approved contact/consent fields and keep tokens as secret references.
- **Consequences:** Duplicate events and sends can be prevented and evidence reproduced. The client must approve retention and contact fields. Exact indexes/retention are set after IG-01 to IG-06 close.

## ADR-003 — Operator, commenter and worker authorization

- **Status:** Accepted
- **Context:** The operator controls account/keyword/template; commenters only interact through their own Instagram activity. Provider callbacks are machine traffic, not operator sessions.
- **Decision:** Use maintained operator authentication with secure sessions and business-scoped authorization. Verify Meta webhook signatures over the required raw payload and map events to the one approved account. Worker may match/check/send but cannot change configuration or override consent/policy. Commenters have no app dashboard or access to other leads.
- **Consequences:** No public lead portal or multi-user role hierarchy is built. The client must own token rotation, app review and offboarding. Multi-account or team workflows need a new ADR and price.

## ADR-004 — Verified webhook, policy gate and queued idempotent DM

- **Status:** Accepted
- **Context:** Meta can retry events and messaging windows/permissions can block a send. The pilot must not send unsolicited/duplicate DMs or claim success without provider evidence.
- **Decision:** Persist verified comment events before acknowledging and deduplicate by provider event/comment ID. Run keyword match and policy/window/consent checks before creating a PostgreSQL-backed outbound job. Use bounded exponential backoff and an idempotency key of comment + template version. Store provider status and blocked reasons. Generate CSV synchronously from consented leads with formula escaping and an export audit record.
- **Consequences:** Provider outages and policy blocks leave visible state rather than false success. The operator reviews permanent failures. Higher volume, bulk outreach or additional channels require new scope, provider approval and capacity review.
