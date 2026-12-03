# Testing and acceptance — InstaAuto DM

Status: **cases defined; execution not yet recorded**. Use an approved Instagram test account, synthetic commenters and Meta-approved test mode. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| IG-F1-P / IG-F1-F | Connect approved account | **Pass:** the approved business account authorizes with the required permissions and webhook subscription; account ID/status is stored. | **Fail:** personal/unsupported account, denied permission, expired token or failed subscription leaves the account inactive with sanitized retry guidance; worker cannot connect; cross-business access is denied. |
| IG-F2-P / IG-F2-F | Match comment keyword | **Pass:** a verified comment matching the configured rule is recorded once with the rule ID; a non-match ends as unmatched. | **Fail:** invalid signature, cross-account event, malformed comment or duplicate event is rejected/deduplicated and sends no DM; commenter cannot change the keyword. |
| IG-F3-P / IG-F3-F | Send policy-permitted DM | **Pass:** a matched comment with consent, approved template and open messaging window sends one DM and stores provider ID/status. | **Fail:** missing consent, expired window, denied permission, rate limit or timeout produces a visible blocked/retry state and no false sent status; retry does not duplicate; worker cannot override policy. |
| IG-F4-P / IG-F4-F | Store lead/export CSV | **Pass:** a consented lead is stored and exported with approved contact/consent/source/DM fields and an export audit record. | **Fail:** no consent means no contact storage/export; empty export is a true empty state; export failure is retryable and leaves leads unchanged; commenter/worker/cross-business export is denied; formula cells are escaped. |

## State, provider and policy checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including unmatched, blocked/no-consent, retry and lead-saved paths.
- Replay each comment/provider event twice and confirm one comment/DM/lead effect; verify raw-body signature handling and persist-before-acknowledge.
- Simulate provider timeout after acceptance and retry with the same idempotency key; confirm no duplicate DM.
- Verify messaging-window boundary, rate limit and template/permission denial produce blocked/retry evidence and no provider success claim.

## Security and operational checks

- Commenter cannot access configuration, other leads or exports; worker cannot override consent/policy; operator cannot access another business's account/leads.
- Logs/exports exclude tokens, raw provider payloads and unapproved contact fields; consent evidence and retention are verified.
- Staging smoke, backup restore and one representative comment/DM/lead/export verification are recorded before M3. Sandbox/test versus live evidence is labelled.

## Release gate / evidence register

No unresolved critical/high security, unsolicited-send, duplicate-send or data-loss defect is accepted. The business owner approves F1–F4, Meta mode, template/consent policy and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Policy evidence | Comment/rule ID, consent/window/policy result and blocked reason where applicable |
| Provider/lead evidence | Sanitized provider status, retry/idempotency result, lead ID and CSV/export audit |
| Handover | Accepted limitations, token/retention owner and client signatory |
