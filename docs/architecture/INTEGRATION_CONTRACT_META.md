# Integration contract — Meta Instagram comments and DM (InstaAuto-DM)

Status: **proposed; Meta app, Instagram business account, permissions and app-review approval not yet confirmed**. Owner: Client owner + Studio lead. Close IG-01 to IG-05 before build.

| Item | Contract |
|---|---|
| Provider / direction | Meta Instagram platform; inbound comment webhooks to the app and outbound policy-permitted DMs from one approved business account. No Google Sheets, scraping or bulk messaging. |
| Sandbox vs live | Meta test users/app-review-approved test account and synthetic comments first; live only after permissions, app review and client approval. |
| Credentials / scopes | Server-side token/secret reference with the minimum approved comment/DM permissions; rotate at handover. |
| Webhook/callback | Verify webhook signature over the required raw payload, validate account ID and persist before acknowledging. Delivery/status callbacks use provider message ID. |
| Idempotency | Unique provider event/comment ID for inbound; unique comment + DM template version for outbound. Replay cannot create a second lead or DM. |
| Failure / timeout | Denied permission, expired token/window, missing consent, rate limit or timeout leaves a visible blocked/retry state and no false sent status. |
| Retry | Bounded backoff for transient failures; permanent policy/permission failures stop for operator review. Manual retry reuses the same keys. |
| Consent / window | Send only after the approved messaging-window check and explicit contact consent; honor opt-out. Blocked/out-of-window comments are visibly not sent. |
| Data limits | Store only approved comment/lead/consent/DM fields; logs and CSV exclude tokens and unnecessary contact data. CSV export remains in-app; no Sheets call occurs. |
