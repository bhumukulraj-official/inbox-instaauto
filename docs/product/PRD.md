# Product requirements — InstaAuto DM

Status: proposed for client confirmation. Budget envelope: ₹26,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need

Brands manually DM every commenter. The pilot must prove one approved Instagram account, one keyword-to-consented-DM path and a usable lead export. Google Sheets is not part of this price.

## Users and intended result

- **Operator:** connects the approved account, configures keyword/template/consent, reviews comments/leads, retries eligible failures and exports CSV.
- **Commenter/lead:** interacts through their own Instagram comment/DM and may give or withhold contact consent; cannot see configuration or other leads.
- **Worker/service:** verifies events, matches keywords, checks policy/window/consent and sends the approved DM; cannot change configuration or override policy.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Connect one approved Instagram business account with the required Meta permissions and verified webhook.
2. **F2:** Match a configured comment keyword with duplicate-event protection.
3. **F3:** Send one policy-permitted DM only when consent, approved template, messaging window and rate limits allow it; record provider status and blocked/retry state.
4. **F4:** Store the consented lead in the app and export approved lead/contact/consent/source/DM fields to CSV with an audit record.

## Main user journey

The operator connects the approved account and configures one keyword, DM template and consent wording. A verified comment matches the keyword; the worker checks consent, policy, messaging window and rate limits before sending one DM and recording provider status. The consented lead is stored and exported to CSV. Duplicate comment events do not create duplicate DMs/leads, and blocked/out-of-window comments are visibly not sent. Google Sheets is not used.

Domain lifecycle proposal: `received → matched → policy_checked → sent_or_blocked → lead_saved`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized provider and lead evidence in the handover checklist.
- Prove denied Meta permission, invalid/duplicate comment, missing consent, expired messaging window, rate limit, failed DM and unauthorized export before go-live.
- Prove one comment + template version produces one logical DM and one consented lead, and that CSV matches the stored lead/consent evidence.
- No unsupported claims of conversion uplift, policy approval, delivery guarantees or bulk reach. Agree numeric targets using client-approved representative comments before acceptance.

## Dependencies and launch constraints

- The client supplies Meta app/permissions/app review, keyword/DM template, consent wording, messaging-window rule, rate limits and CSV fields (`PILOT_SPEC.md` §3).
- Meta messaging windows and permission limits are hard gates. No scraping login credentials or unsolicited bulk messaging.
- Google Sheets export, multi-account and bulk behavior are later-phase items.

## Non-functional baseline

Use HTTPS, server-side secrets, secure operator sessions, verified webhooks, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable operator screens. Baseline workload is one business, one account and one keyword rule, not a multi-account CRM. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. IG-01 through IG-06 and IG-08 are unresolved build/acceptance blockers; IG-09 is a commercial gate. IG-07 records the resolved decision to replace Google Sheets with CSV at ₹26,500.
