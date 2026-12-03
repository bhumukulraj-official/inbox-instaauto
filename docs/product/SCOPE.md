# Scope and commercial plan — InstaAuto DM

**Proposed bounded pilot, pending client acceptance.** Price: **₹26,500**. Scope changes need a written change request. The original request remains in `internal-files/request.md`; this file records the recommended pilot boundary after the delivery review.

## Included pilot

1. **F1:** One approved Instagram business account with required Meta permissions and verified webhook.
2. **F2:** One configured comment-keyword match with duplicate-event protection.
3. **F3:** One policy-permitted DM per eligible comment, gated by explicit consent, approved template, messaging window and rate limits, with provider status and blocked/retry evidence.
4. **F4:** Consented lead storage in the app and CSV export of approved lead/contact/consent/source/DM fields with an export audit record.

One business, one approved account, one keyword rule, one DM template and one production environment. CSV replaces the original Google Sheets export.

## Explicitly excluded / later phase

Google Sheets adapter, multi-account behavior, bulk DMs, full sales CRM, unsupported account types and conversion guarantees. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation

| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹5,300 |
| Implement the approved pilot workflow | ₹14,575 |
| Acceptance tests and defect corrections | ₹3,975 |
| Deployment instructions and handover | ₹2,650 |
| **Total** | **₹26,500** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, AI usage, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are excluded provisionally and paid directly by the client. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates

| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | Meta app/account/permissions, webhook, keyword/template, consent/window and CSV fields confirmed | Owner approves the bounded scope and baseline fixtures |
| M2 — reviewable pilot | F1–F4 demonstrated on staging with denied permission, duplicate comment, missing consent, expired window, rate limit, failed DM and unauthorized export evidence | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, backup/restore evidence and sanitized provider/lead/CSV records | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹13,250 on accepted quote/agreement; 50% ₹13,250 on the agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies

No delivery date is promised until M1 confirms Meta access/app review and samples. Estimate duration after M1. Google Sheets, extra accounts, bulk campaigns or previously excluded promises require a written change request with revised price/date. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions

- Meta messaging windows and permission limits are hard gates. No scraping login credentials or unsolicited bulk messaging.
- No DM is marked sent without provider evidence; worker cannot override consent or policy.
- Duplicate comment events and retries must not create duplicate DMs or leads.
- CSV is the only export. Google Sheets requires a later written change request.
