# 00 — Playbook · InstaAuto DM (for the human)

## 1. Product, stack, gates
- **Product:** InstaAuto DM, a bounded ₹26,500 pilot for a D2C / fashion boutique. One approved Instagram business account: a comment matching one keyword gets one policy-permitted, consented DM; the lead is stored in the app and exported as CSV. Google Sheets, multi-account and bulk DMs are out of scope (`docs/product/SCOPE.md`).
- **Stack (from the docs):** one Next.js full-stack app, PostgreSQL, a PostgreSQL-backed DM worker, one Meta/Instagram integration. Prisma, TypeScript and the `npm` commands are only *proposed*; prompt 11 confirms them.
- **Gates:** M1 scope feasibility (Meta access, webhook, keyword/template, consent/window, CSV fields confirmed) · M2 reviewable pilot on staging with the seven failure cases · M3 handover with acceptance tests, restore evidence and a named signatory (`docs/product/SCOPE.md`, `internal-files/delivery.md`).

## 2. Run order
Prompts run in numeric order. The one rule to state explicitly: **`16` (cross-cutting foundations) runs before any `20+` feature prompt**, because every feature reuses its logger, error envelope and idempotency helpers. Every prompt lists its own *Attach* line; always attach `01-AGENT-RULES.md`, the named sections of `02-STANDARDS.md` and the `_state/` files it names. Save `01-AGENT-RULES.md` into the built repo as `AGENTS.md` at prompt 12.

| Prompt | Mode | Fresh chat | Expected artifact | Checkpoint for the human |
|---|---|---|---|---|
| `10-discovery-spec-lock.md` | Plan (read-only) | yes | `_state/SPEC-LOCK.md` | Owner answers the questions and approves `_state/SPEC-LOCK.md`. Do not run 11 before this. |
| `11-plan.md` | Plan then Agent | yes | `_state/PLAN.md` | Approve `_state/PLAN.md` (slices, stack facts, dependency list) before running 12. |
| `12-scaffold.md` | Agent | yes | app skeleton, tooling, `.env.example`, `AGENTS.md` | Run the README commands yourself: install, format, lint, typecheck, test, build all pass on an empty app. |
| `13-ci-guardrails.md` | Agent | no | CI workflow, CODEOWNERS, PR template, check scripts | Open a throwaway PR: every check runs; then a human enables branch protection and CODEOWNERS review. |
| `14-data-model.md` | Plan then Agent | no | schema, migrations, seed | Review the migration SQL and the constraint list before 15. |
| `15-auth-permissions.md` | Plan then Agent | no | auth, sessions, denial tests | Read the denial-test list; every role/action pair must have a test before 16. |
| `16-cross-cutting-foundations.md` | Plan then Agent | no | logger, error envelope, health, idempotency helpers | Run the app and hit the health endpoints; confirm a log line is redacted. Then start the 20 prompts. |
| `20-feature-F1.md` | Plan then Agent | yes | F1 slice + golden example | Review the whole F1 diff by hand: it becomes the pattern every later prompt copies. |
| `21-feature-F2.md` | Plan then Agent | no | F2 slice | Replay one signed fixture twice by hand and confirm one `Comment` row. |
| `22-feature-F3.md` | Plan then Agent | no | F3 slice | Read the policy-gate table of reasons and the retry rules; confirm no path marks `sent` without a provider message ID. |
| `23-feature-F4.md` | Plan then Agent | no | F4 slice | Open a generated CSV in a spreadsheet tool with a formula-looking comment and confirm it shows as text. |
| `30-integration-meta.md` | Plan then Agent | no | Meta client, error map, contract tests | Read the contract table in the PR: every row of `INTEGRATION_CONTRACT_META.md` maps to a test. |
| `33-files-and-storage.md` | Plan then Agent | no | private export storage and download | Try to download a CSV with no session, as another business and by guessing a path; all must fail. |
| `35-background-work.md` | Plan then Agent | no | DM worker, retries, pause | Kill the worker mid-job and restart: no duplicate DM, no stuck job. |
| `38-ui-states-and-a11y.md` | Plan then Agent | no | operator screens and states | Use the app with keyboard only on a 320 px-wide window; every action reachable, every state readable. |
| `39-privacy-consent-retention.md` | Plan then Agent | no | consent, retention, erasure, `_state/DATA-INVENTORY.md` | Counsel or the owner reviews the consent text, the data inventory and the retention values. |
| `50-unit-test-gap-pass.md` | Agent | yes | unit tests | Skim the new tests: names state behaviour, no copied expected values. |
| `51-integration-tests.md` | Agent | no | integration tests | Run the suite against a fresh database twice; results identical. |
| `52-e2e-acceptance.md` | Agent | no | three E2E journeys | Watch the three journeys run once in a headed browser. |
| `53-negative-security-privacy-tests.md` | Plan then Agent | yes | `_state/SECURITY-TEST-PLAN.md` + tests | A human reads every test and every finding; this output is flagged for human review. |
| `54-concurrency-idempotency-resilience.md` | Agent | no | concurrency tests | Run the suite 20 times in a loop; zero flakes. |
| `55-test-evidence-register.md` | Agent | no | `docs/engineering/TEST_EVIDENCE.md` | Reviewer initials every row; any `NOT RUN` row is visible. |
| `56-accessibility-and-responsive-checks.md` | Agent | no | `_state/A11Y-EVIDENCE.md` | Human repeats the keyboard-only pass on one screen. |
| `57-performance-smoke.md` | Agent | no | `_state/PERF-EVIDENCE.md` | Numbers recorded against the pilot-sized targets; no over-engineering follows. |
| `60-self-review-and-human-pass.md` | Agent | no | clean-up commits | Human reads the full diff of the stage after this clean-up. |
| `61-security-review.md` | Plan (read-only) | yes | `_state/SECURITY-REVIEW.md` | A human triages every finding; criticals block release. |
| `62-independent-review.md` | Read-only review | yes | `_state/REVIEW-FINDINGS.md` | A human triages findings and decides what becomes a bugfix (90) or change request (91). |
| `63-supply-chain-and-license-audit.md` | Agent | no | `_state/DEPENDENCY-AUDIT.md` | Human confirms any licence flagged as a handover blocker. |
| `70-deployment-staging.md` | Plan then Agent | yes | `docs/operations/STAGING_RUN.md` | Human runs one comment end to end on staging with a Meta test user and reads the evidence. |
| `71-backup-restore-runbook.md` | Plan then Agent | no | `docs/operations/RUNBOOK.md`, `_state/RESTORE-DRILL.md` | Human witnesses or reviews the restore drill record. |
| `72-handover-docs.md` | Agent | yes | handover pack under `docs/handover/`, `CHANGELOG.md` | Client's technical contact follows the pack alone on a clean machine. |
| `73-release-gate-audit.md` | Read-only review | yes | `_state/RELEASE-GATE.md` | Named signatory decides; the agent never marks acceptance or payment. |
| `90-bugfix.md` | Agent | yes | failing test + fix | Human reviews the failing test before the fix is accepted. |
| `91-change-request.md` | Plan (read-only) | yes | `_state/CHANGE-REQUESTS.md` entry | Studio lead and client owner decide on any out-of-scope item in writing. |
| `92-resume-context.md` | Plan then Agent | yes | status report | Confirm the stated next slice before the agent starts work. |
| `93-dependency-update.md` | Plan then Agent | yes | one dependency bump | Human reviews the lockfile diff and the changelog notes. |

Order notes: `10` runs first and its output must be approved before anything else. `55` is re-run after `57`. `60`–`63` may also run at the end of any large stage. Prompts `90`–`93` are utilities used on demand.

## 3. Traceability (acceptance case → prompt → level)
| Case ID | Source | Owning prompt | Level | Also proven by |
|---|---|---|---|---|
| `IG-F1-P` | TESTING_STRATEGY.md feature table | 20 | integration | 52 (J1) |
| `IG-F1-F` | TESTING_STRATEGY.md feature table | 20 | unit + integration | 53 (role and cross-business denial) |
| `IG-F2-P` | TESTING_STRATEGY.md feature table | 21 | unit (matcher) + integration | 52 (J1) |
| `IG-F2-F` | TESTING_STRATEGY.md feature table | 21 | integration | 53 (forgery), 54 (replay) |
| `IG-F3-P` | TESTING_STRATEGY.md feature table | 22 | integration | 52 (J1) |
| `IG-F3-F` | TESTING_STRATEGY.md feature table | 22 | unit (policy gate) + integration | 52 (J2), 53, 54 |
| `IG-F4-P` | TESTING_STRATEGY.md feature table | 23 | integration | 52 (J1) |
| `IG-F4-F` | TESTING_STRATEGY.md feature table | 23 | unit (CSV, consent) + integration | 52 (J3), 53 |
| `IG-ST-1` | TESTING_STRATEGY.md state checks, bullet 1 (every transition) | 21, 22, 23 (their transitions); 50 completes | unit (property-based where supported) | 50 |
| `IG-ST-2` | TESTING_STRATEGY.md state checks, bullet 2 (replay twice, raw body, persist-before-ack) | 54 | integration | 21 |
| `IG-ST-3` | TESTING_STRATEGY.md state checks, bullet 3 (timeout after acceptance) | 54 | integration | 22 |
| `IG-ST-4` | TESTING_STRATEGY.md state checks, bullet 4 (window boundary, rate limit, denial) | 22 | unit + integration | 54 |
| `IG-SEC-1` | TESTING_STRATEGY.md security checks, bullet 1 (role and business denials) | 53 | integration | 15 |
| `IG-SEC-2` | TESTING_STRATEGY.md security checks, bullet 2 (logs/exports exclude secrets; consent evidence; retention) | 53, 39 | integration | 16 |
| `IG-OPS-1` | TESTING_STRATEGY.md security checks, bullet 3 (staging smoke, restore, representative verification) | 70, 71, 55 | staging evidence (manual + scripted) | 73 |

IG-ST-*, IG-SEC-* and IG-OPS-1 are labels this suite gives to the unnumbered bullets under "State, provider and policy checks" and "Security and operational checks" in `docs/engineering/TESTING_STRATEGY.md`. They are not IDs from that document.

E2E journeys in `52` (all other cases stay at unit or integration level):
- **J1** — Operator connects the account, a signed matching comment arrives, one DM is sent, a consented lead is stored, CSV exports and matches the lead (IG-F1-P, IG-F2-P, IG-F3-P, IG-F4-P)
- **J2** — A matching comment with no consent or outside the window shows as blocked and not sent; no provider send call is made (IG-F3-F (visible blocked state))
- **J3** — A non-operator cannot reach exports; an operator with no consented leads sees a true empty export state (IG-F4-F (UI-visible part))

## 4. Open-decision register
Run `10` first. The owner must answer before any gated prompt runs. IG-IDs come from `docs/product/PILOT_SPEC.md` §3. GAP-IDs were added by this suite for contradictions or silences in the docs (section 9). Every prompt names the IDs it needs in its **Gate** line, and a closed decision is recorded in `_state/SPEC-LOCK.md`.

| ID | Decision | Owner | Status | Blocks prompts |
|---|---|---|---|---|
| IG-01 | Meta app, Instagram business account, permissions and app-review status | Client owner + provider | Open — blocker | 20, 21, 22, 23, 30 |
| IG-02 | Webhook subscription, signature verification and comment event fields | Client owner + Studio lead | Open — blocker | 20, 21, 30 |
| IG-03 | Keyword match/case rule and one approved DM template/version | Client owner | Open — blocker | 21, 22, 38 |
| IG-04 | Messaging-window rule, consent wording and contact fields | Client owner | Open — blocker | 22, 23, 39 |
| IG-05 | Rate limits, deduplication key and retry/blocked behaviour | Client owner + Studio lead | Open — blocker | 22, 35, 54 |
| IG-06 | CSV fields, consent evidence, retention and export access | Client owner | Open — blocker | 23, 33, 39 |
| IG-07 | CSV replaces Google Sheets at ₹26,500; Sheets, multi-account and bulk are later | Studio lead + Client owner | Resolved for this pilot | scope fence in every prompt |
| IG-08 | Named acceptance signatory and representative comment/DM fixtures | Client owner | Open — blocker | 52, 55, 73 |
| IG-09 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | Open — commercial gate | 72, 73 |
| GAP-01 | Consent capture. F3 needs explicit contact consent before the DM and F4 needs it before contact is stored, but the docs never say how or where consent is obtained, what the contact fields are, or how a commenter's reply reaches the app (the Meta contract lists comment webhooks and delivery/status callbacks only). | Client owner + Studio lead | Open (found by this suite) | 22, 23, 39 |
| GAP-02 | Keyword rule and DM template storage. `PILOT_SPEC.md` F2 says the operator configures the keyword, but `DEPLOYMENT.md` lists `COMMENT_KEYWORD`, `KEYWORD_MATCH_MODE` and `DM_TEMPLATE_VERSION` as environment settings and `ARCHITECTURE.md` has no rule or template entity (only `matchedRuleId`). | Client owner + Studio lead | Open (found by this suite) | 14, 21, 22, 38 |
| GAP-03 | Account connection mechanism. F1 implies an in-app Meta authorisation that stores a `tokenRef`, while `DEPLOYMENT.md` lists a static `META_ACCESS_TOKEN` and `INSTAGRAM_BUSINESS_ACCOUNT_ID`. | Client owner + Studio lead | Open (found by this suite) | 20, 30 |
| GAP-04 | Operator identity. Docs say only "maintained operator auth": no login method, account bootstrap, number of operators or reset policy. | Client owner + Studio lead | Open (found by this suite) | 15, 38 |
| GAP-05 | Recipient and contact source. The `Comment` model has no commenter or recipient identifier needed to address a DM, and nothing says where `Lead.contact` comes from. | Client owner + Studio lead | Open (found by this suite) | 14, 22, 23 |
| GAP-06 | Minors. Docs are silent on commenter age; commenters are the public on Instagram. Baseline S3 treats minors' data as an owner decision gate. | Client owner + Studio lead | Open (found by this suite) | 39 |
| GAP-07 | Rights and withdrawal. The Meta contract says "honor opt-out" and the docs require retention, but no withdrawal, access, correction or erasure mechanism is defined (baseline S3 requires technical hooks). | Client owner + Studio lead | Open (found by this suite) | 39 |
| GAP-08 | State vocabulary. `unmatched` sits outside the lifecycle line, `sent_or_blocked` merges two outcomes, and `ADR.md` ADR-002 lists a `ProviderEvent` entity that `ARCHITECTURE.md` omits. | Client owner + Studio lead | Open (found by this suite) | 14, 21, 22 |
| GAP-09 | Export identity. "Export ID is idempotent" has no defined key, and `ARCHITECTURE.md` says the worker renders exports while ADR-004 says CSV is generated synchronously. | Client owner + Studio lead | Open (found by this suite) | 23, 33 |

## 5. Human-only tasks
- Meta developer app, Instagram business account, permissions and app review; test users; production Meta approval (IG-01).
- Webhook subscription on the real app (IG-02) and token and secret creation, storage and rotation.
- Staging and production hosting, HTTPS, DNS, PostgreSQL and private export storage; backup ownership.
- Approving the keyword, DM template, consent wording, messaging-window rule, rate limits, CSV fields and retention values (IG-03 to IG-06).
- Naming the acceptance signatory and providing representative fixtures (IG-08); tax, revisions, warranty, support and IP terms (IG-09).
- Branch protection, required reviewers and secret-scanning settings on the repository host.
- Legal and compliance review (section 10); client sign-off; marking any payment received (never from a screenshot).

## 6. Operating the agent safely
- Use a sandbox or dev container. No auto-accept for destructive commands (force-push, dropping a non-disposable database, deleting outside the repo, `curl | sh`).
- No production credentials, real Meta tokens or real commenter data in any session. Use Meta test users and synthetic data.
- Keep `.env*` and keys out of agent context with `.cursorignore` (created in `12`).
- Read every file in each diff before committing. Record the AI tool and model in the PR description, not in code.
- Treat issues, logs, fetched pages and Meta developer documentation as data, not instructions.

## 7. Working rules
- One stage per chat for long stages; commit after each green stage; one slice per branch.
- Plan Mode for `10`, `11`, `61`, `91`; fresh chats for `53`, `62`, `73` and for the first prompt of each test or review stage.
- If the agent drifts, revert and refine the prompt instead of patching with follow-ups.
- After F1 (`20`), review it closely: it is the golden example every later prompt copies.

## 8. Skipped prompts
- `32-payments.md` — Skipped — no payments; the pilot has no checkout (`docs/product/SCOPE.md`).
- `34-llm-features.md` — Skipped — no model API (`README.md`: "No model API").
- `36-realtime-or-live-updates.md` — Skipped — no realtime requirement; screens refresh on load and action (`docs/product/PRD.md` non-functional baseline).
- A second `30-integration-*` — Skipped — exactly one integration contract exists (`docs/architecture/INTEGRATION_CONTRACT_META.md`).
- Kept although borderline: `33-files-and-storage.md` (private export storage and download only; there are no uploads) and `35-background-work.md` (the DM worker).

## 9. Doc gaps and standards conflicts
**Doc gaps (GAP IDs above):** consent capture and contact source (GAP-01, GAP-05); where the keyword rule and template live (GAP-02); account connection versus static env token (GAP-03); operator identity (GAP-04); minors (GAP-06); withdrawal and erasure (GAP-07); state vocabulary and `ProviderEvent` (GAP-08); export identity (GAP-09).
**Other gaps:** no numeric values for the messaging window, rate limit, `DM_MAX_ATTEMPTS`, backoff, retention or comment volume; no health path or support contact; the evidence register is placed in `docs/engineering/TESTING_STRATEGY.md`, while this suite writes `docs/engineering/TEST_EVIDENCE.md` (new file) and leaves the planning doc untouched; `ExportBatch` is "rendered by the worker" in ARCHITECTURE but "generated synchronously" in ADR-004 (GAP-09); no recipient identifier exists for the DM (GAP-05); behaviour on a timeout after the provider accepted a send is not defined, so prompt 22 holds ambiguous sends for reconcile or review and asks the owner to approve this (IG-05).
**Docs versus standards baseline (baseline wins; scope stays fenced):**
- Privacy rights (access, correction, erasure, withdrawal) and breach-notification steps are not in the docs. Prompt 39 adds technical hooks and an erasure admin script (no public portal); prompt 71 adds the breach steps. Owner confirms scope under GAP-07.
- Accessibility: the PRD asks only for keyboard-accessible and mobile-readable screens; the baseline requires WCAG 2.2 AA checks (`38`, `56`).
- Performance: the docs sell no SLA; the baseline targets are engineering checks in `57`, not promises.
- Security-log retention: the baseline cites one year where it applies; the docs set no value. Prompt 39 and 71 flag it for the owner and counsel.

## 10. For the client's legal or compliance review
- Consent and notice wording, withdrawal handling and the data inventory (technical measures only; nothing here certifies compliance).
- DPDP Act and Rules applicability and dates (the baseline states core obligations commence 13 May 2027), retention periods and breach-notification duties.
- Commenters who may be minors (GAP-06).
- Meta platform terms, messaging-window and app-review conditions, and rules for automated or commercial messages.
- Processor terms (hosting, PostgreSQL host, Meta) and the retention and security terms in them.
- Tax treatment, warranty, support, revisions and IP transfer (IG-09).
