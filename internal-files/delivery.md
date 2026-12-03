# Delivery — InstaAuto DM

Nothing has been built, deployed, paid or accepted. Update this file when the work actually finishes, then mirror it into the studio seed.

Current description: proposed InstaAuto DM pilot for D2C / Fashion Boutique

## Delivery gates
| Gate | Evidence | Client approval | Status |
|---|---|---|---|
| M1 — scope feasibility | F1 inputs, sample data, access/permissions and provider sandbox success | Owner approves bounded scope and baseline fixtures | pending |
| M2 — reviewable pilot | Demonstrate F1–F4 and failure handling on staging | Owner reviews artifacts and requests in-scope corrections | pending |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, provider/lead/CSV and restore evidence | Named signatory records final acceptance | pending |

## Go / no-go
- Meta messaging windows and permission limits are hard gates. No scraping login credentials or unsolicited bulk messaging.
- No DM is marked sent without provider evidence; worker cannot override consent or policy.
- Duplicate comment events and retries must not create duplicate DMs or leads.
- CSV is the only export; Google Sheets requires a later written change request.

## Fill in after completion
- Repository URL:
- Deployment URL:
- Acceptance signatory:
- Acceptance date:
- Payments received (amount, date, reference):
- Final delivery file or link:

## Seed files to add when this job is real
- `requests/inbox-instaauto-req.json` — create, attach the brief, submit
- `quotes/inbox-instaauto-quote.json` — create and send the quote from the line items above
- `projects/inbox-instaauto-project.json` — only after the client accepts; the project is created by the quote-accepted event
- Record each installment when money is actually received. Leave milestones pending until that gate is approved.
