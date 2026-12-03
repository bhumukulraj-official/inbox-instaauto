# Cost — InstaAuto DM

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹26,500
- Total in paise for payment APIs: 2650000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,300 | 530000 |
| Implement the approved pilot workflow | ₹14,575 | 1457500 |
| Acceptance tests and defect corrections | ₹3,975 | 397500 |
| Deployment instructions and handover | ₹2,650 | 265000 |
| **Total** | **₹26,500** | **2650000** |

## Payment schedule
- Advance, on accepted quote: ₹13,250 (1325000 paise)
- Final, on the agreed review gate: ₹13,250 (1325000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Google Sheets adapter, multi-account behavior, bulk DMs, full sales CRM, unsupported account types and conversion guarantees. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| IG-01 Meta app/Instagram business account/permissions/app review | Client owner + provider | Open — blocker | M1; blocks connection/DM |
| IG-02 webhook subscription/signature/comment fields | Client owner + Studio lead | Open — blocker | M1; blocks comments |
| IG-03 keyword match/case rule and DM template | Client owner | Open — blocker | M1; blocks match/DM |
| IG-04 messaging window/consent/contact fields | Client owner | Open — blocker | M1; blocks DM/leads |
| IG-05 rate limits/deduplication/retry/blocked behavior | Client owner + Studio lead | Open — blocker | M1; blocks DM |
| IG-06 CSV fields/consent evidence/retention/access | Client owner | Open — blocker | M2; blocks export |
| IG-08 acceptance signatory and comment/DM fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| IG-07 CSV replaces Google Sheets at ₹26,500; Sheets/multi-account/bulk are later | Studio lead + Client owner | Resolved for this pilot | Written in PRD/SCOPE and architecture |
| IG-09 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
