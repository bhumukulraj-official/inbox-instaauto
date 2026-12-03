# Handover — InstaAuto DM

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹26,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for Meta connection, comment match, policy-checked DM and lead CSV |
| Live/staging application and worker | Not deployed | HTTPS URL, operator access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Meta app/Instagram account | Not configured | Client-owned app/permissions/app review, webhook evidence and rotated tokens |
| Private lead export | Not configured | CSV sample, consent fields, access policy and retention |
| Operational transfer | Not performed | Commands, worker/queue, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named owner signatory and approval date |

## Product-specific artifacts to verify

- Approved Instagram business account connection with minimum permissions and verified comment webhook.
- Keyword match with stable comment/event IDs and duplicate-event handling.
- Policy/window/consent gate and one DM template with provider message ID/status; blocked/out-of-window comments are visibly not sent.
- Consented lead record and CSV export with approved fields, formula escaping and export audit.
- Permission evidence: commenter/worker/anonymous cannot access configuration, other leads or exports; no Google Sheets call occurs.

## Open integration/compliance gates

- IG-01: Meta app, Instagram business account, permissions and app-review status — Client owner + provider — **Open — blocker**.
- IG-02: webhook subscription, signature verification and comment event fields — Client owner + Studio lead — **Open — blocker**.
- IG-03: keyword match/case rule and one approved DM template/version — Client owner — **Open — blocker**.
- IG-04: messaging-window rule, consent wording and contact fields — Client owner — **Open — blocker**.
- IG-05: rate limits, deduplication key and retry/blocked behavior — Client owner + Studio lead — **Open — blocker**.
- IG-06: CSV fields, consent evidence, retention and export access — Client owner — **Open — blocker**.
- IG-07: CSV replaces Google Sheets — Studio lead + Client owner — **Resolved for this pilot**.
- IG-08: named acceptance signatory and representative comment/DM fixtures — Client owner — **Open — blocker**.
- IG-09: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, Meta/webhook/keyword/template configuration, synthetic fixtures, CSV samples and known limitations. Invite the client to its own hosting and Meta app/account rather than emailing passwords. Rotate temporary Meta/session secrets and remove developer access only after the client verifies comment, DM, lead/export and restore. Confirm comment/lead/consent/export retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, Meta test/live mode, comment/message/lead IDs, provider status, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed InstaAuto DM pilot for one Instagram business account**. Do not call it built, Meta-approved or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed commenter/lead data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm Meta/app review, webhook/keyword/template, window/consent/rate limits, CSV/retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
