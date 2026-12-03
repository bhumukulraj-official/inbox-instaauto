# Pilot specification — InstaAuto DM

Status: **Proposed for client confirmation**. Price: **₹26,500**. Buyer: D2C / Fashion Boutique. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Brands manually DM every commenter. The buyer is the owner/operator of one D2C or fashion-brand Instagram business account. The buyer pays the studio **₹26,500**; tax treatment is unconfirmed. The client pays Meta/hosting and any provider fees directly.

### Current workflow and cost baseline

Today staff read comments, send individual DMs and copy interested phone numbers into a sheet or CRM. Cost sits in repetitive moderation/DM time, delayed replies and leads lost between apps. Before M1, confirm comment volume, minutes per conversation, current lead handling and any Meta/tool fees; no lead-volume or conversion uplift is claimed.

### Jobs to be done

1. Connect one approved Instagram business account with the required Meta permissions.
2. Match a configured comment keyword on that account.
3. Send one policy-permitted DM within the approved messaging window and with explicit consent.
4. Store the lead in the app and export it to CSV.

### Client-showable outcome

The client can trace one approved Instagram comment to a keyword match, a policy-checked consented DM with provider status, and a lead stored in the app with a CSV export. Duplicate comment events do not create duplicate DMs/leads, and blocked/out-of-window comments are visibly not sent. Google Sheets is not part of the pilot.

### Constraints and assumptions

- One business, one approved Instagram business account, one keyword rule, one DM template and one production environment. No full CRM, bulk DMs, unsupported account types, multi-account behavior or conversion guarantee.
- Meta app review, permissions and messaging windows are hard gates. No scraping login credentials or unsolicited bulk messaging.
- Google Sheets export moves to a later priced phase; the pilot exports CSV from the app.
- The client supplies Meta app/permissions/app review, keyword/DM template, consent wording, messaging-window rule, rate limits and CSV fields.
- Success means F1–F4 pass, policy/permission failures are visible, duplicate events are idempotent and the client signs off sanitized evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Operator:** connects the approved account, configures keyword/template/consent, reviews comments/leads, retries eligible failures and exports CSV.
- **Commenter/lead:** interacts only through their own Instagram comment/DM and may give or withhold contact consent. Cannot see configuration, other leads or export.
- **Worker/service:** verifies Meta events, matches keywords, checks policy/window/consent and sends the approved DM; cannot change configuration or mark sent without provider evidence.
- **Anonymous/public:** no access to leads, configuration or exports.

### F1 — Connect one approved Instagram business account

- **Actor:** Operator.
- **Input:** Meta/Instagram business account authorization, approved permissions and webhook subscription.
- **Output:** active `InstagramAccount` connection with account ID, token reference and permission/status evidence.
- **Validation:** account type and permissions must match the approved list; webhook signature is verified; unsupported/personal accounts are rejected.
- **Empty state:** no connection shows setup instructions and no comment processing.
- **Error state:** denied permission, expired token or failed webhook subscription leaves the account inactive with sanitized retry guidance.
- **Permission failure:** only operator can connect/disconnect; worker cannot change account; cross-business account access is denied.

### F2 — Match a configured comment keyword

- **Actor:** worker processes a verified comment event; operator configures the keyword.
- **Input:** comment ID, account ID, text/timestamp and the active keyword/match rule.
- **Output:** `Comment` in `matched` or `unmatched` state with the rule ID when matched.
- **Validation:** event signature, account mapping, keyword length/case rule and unique provider comment/event ID.
- **Empty state:** no comments shows an empty queue and the active keyword.
- **Error state:** invalid/duplicate event is rejected/deduplicated with sanitized evidence; malformed comment does not trigger a DM.
- **Permission failure:** unsigned/cross-account events are denied; commenter cannot change the keyword.

### F3 — Send one policy-permitted DM

- **Actor:** worker after policy/window/consent checks; operator reviews/retries eligible failures.
- **Input:** matched comment, approved DM template/version, consent state and messaging-window evidence.
- **Output:** `OutboundMessage` with provider ID, status, attempts and sanitized error; blocked outcome when policy fails.
- **Validation:** explicit contact consent, approved template, permitted account/recipient, messaging window and rate limit; idempotency key is comment + template version.
- **Empty state:** no eligible matched comments means no send action.
- **Error state:** denied permission, expired window, missing consent, rate limit or provider timeout leaves `sent_or_blocked` with a visible blocked/retry state; no false sent status.
- **Permission failure:** worker cannot override policy/consent; commenter cannot trigger a DM for another user; cross-account send is denied.

### F4 — Store lead and export CSV

- **Actor:** worker stores the consented lead; operator exports.
- **Input:** matched comment, DM/provider result and explicit contact consent fields.
- **Output:** `Lead` in `lead_saved` state and CSV with approved lead/contact/consent/source/DM status fields plus an export audit record.
- **Validation:** consent is required before contact fields are stored/exported; export fields are bounded and formula-escaped; export ID is idempotent.
- **Empty state:** no consented leads produces a true empty export state.
- **Error state:** export failure is visible and retryable and does not alter leads or DM state.
- **Permission failure:** commenter/worker/anonymous and cross-business export are denied.

### State and action rules

`received → matched → policy_checked → sent_or_blocked → lead_saved`

- Verified comment event creates `received`; duplicate provider event/comment IDs do not create another record.
- Keyword match: `received → matched`; no match ends as `unmatched` without a DM.
- Policy/window/consent check: `matched → policy_checked`; failure moves to `sent_or_blocked` with a blocked reason and no provider call.
- Provider acceptance: `policy_checked → sent_or_blocked` with sent status; transient failure is retryable; permanent failure is blocked/reviewed.
- Consented lead persistence: `sent_or_blocked → lead_saved` only when the approved consent exists; export does not change DM state.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| IG-01 | Meta app, Instagram business account, permissions and app-review status | Client owner + provider | **Open — blocker** | Blocks F1–F4 and M1 |
| IG-02 | Webhook subscription, signature verification and comment event fields | Client owner + Studio lead | **Open — blocker** | Blocks F1/F2 |
| IG-03 | Keyword match/case rule and one approved DM template/version | Client owner | **Open — blocker** | Blocks F2/F3 |
| IG-04 | Messaging-window rule, consent wording and contact fields | Client owner | **Open — blocker** | Blocks F3/F4 |
| IG-05 | Rate limits, deduplication key and retry/blocked behavior | Client owner + Studio lead | **Open — blocker** | Blocks F3 |
| IG-06 | CSV fields, consent evidence, retention and export access | Client owner | **Open — blocker** | Blocks F4 |
| IG-07 | CSV replaces Google Sheets at ₹26,500; Sheets/multi-account/bulk are later | Studio lead + Client owner | **Resolved for this pilot** | Written in PRD/SCOPE and architecture |
| IG-08 | Named acceptance signatory and representative comment/DM fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| IG-09 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved Meta, template, consent, rate-limit, CSV and acceptance-owner items must be closed before a development prompt is treated as build-ready.
