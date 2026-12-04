# Progress ledger · InstaAuto DM

Build agents update this file at the end of every prompt. Statuses: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Cases: `NOT RUN`, `PASS`, `FAIL`. A case is `PASS` only with a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts

| Prompt | Stage | Status | Commit / PR | Notes |
|---|---|---|---|---|
| `10-discovery-spec-lock.md` | Start | NOT STARTED | | |
| `11-plan.md` | Start | NOT STARTED | | |
| `12-scaffold.md` | Start | NOT STARTED | | |
| `13-ci-guardrails.md` | Start | NOT STARTED | | |
| `14-data-model.md` | Start | NOT STARTED | | |
| `15-auth-permissions.md` | Start | NOT STARTED | | |
| `16-cross-cutting-foundations.md` | Start | NOT STARTED | | |
| `20-feature-F1.md` | Build | NOT STARTED | | |
| `21-feature-F2.md` | Build | NOT STARTED | | |
| `22-feature-F3.md` | Build | NOT STARTED | | |
| `23-feature-F4.md` | Build | NOT STARTED | | |
| `30-integration-meta.md` | Build | NOT STARTED | | |
| `33-files-and-storage.md` | Build | NOT STARTED | | |
| `35-background-work.md` | Build | NOT STARTED | | |
| `38-ui-states-and-a11y.md` | Build | NOT STARTED | | |
| `39-privacy-consent-retention.md` | Build | NOT STARTED | | |
| `50-unit-test-gap-pass.md` | Test | NOT STARTED | | |
| `51-integration-tests.md` | Test | NOT STARTED | | |
| `52-e2e-acceptance.md` | Test | NOT STARTED | | |
| `53-negative-security-privacy-tests.md` | Test | NOT STARTED | | |
| `54-concurrency-idempotency-resilience.md` | Test | NOT STARTED | | |
| `55-test-evidence-register.md` | Test | NOT STARTED | | |
| `56-accessibility-and-responsive-checks.md` | Test | NOT STARTED | | |
| `57-performance-smoke.md` | Test | NOT STARTED | | |
| `60-self-review-and-human-pass.md` | Review | NOT STARTED | | |
| `61-security-review.md` | Review | NOT STARTED | | |
| `62-independent-review.md` | Review | NOT STARTED | | |
| `63-supply-chain-and-license-audit.md` | Review | NOT STARTED | | |
| `70-deployment-staging.md` | Ship | NOT STARTED | | |
| `71-backup-restore-runbook.md` | Ship | NOT STARTED | | |
| `72-handover-docs.md` | Ship | NOT STARTED | | |
| `73-release-gate-audit.md` | Ship | NOT STARTED | | |
| `90-bugfix.md` | Utility | NOT STARTED | | |
| `91-change-request.md` | Utility | NOT STARTED | | |
| `92-resume-context.md` | Utility | NOT STARTED | | |
| `93-dependency-update.md` | Utility | NOT STARTED | | |

## Acceptance cases

IG-ST-*, IG-SEC-* and IG-OPS-1 are labels this suite gives to the unnumbered bullets under "State, provider and policy checks" and "Security and operational checks" in `docs/engineering/TESTING_STRATEGY.md`. They are not IDs from that document.

| Case ID | Owning prompt | Level | Also proven by | Status | Evidence |
|---|---|---|---|---|---|
| `IG-F1-P` | 20 | integration | 52 (J1) | NOT RUN | |
| `IG-F1-F` | 20 | unit + integration | 53 (role and cross-business denial) | NOT RUN | |
| `IG-F2-P` | 21 | unit (matcher) + integration | 52 (J1) | NOT RUN | |
| `IG-F2-F` | 21 | integration | 53 (forgery), 54 (replay) | NOT RUN | |
| `IG-F3-P` | 22 | integration | 52 (J1) | NOT RUN | |
| `IG-F3-F` | 22 | unit (policy gate) + integration | 52 (J2), 53, 54 | NOT RUN | |
| `IG-F4-P` | 23 | integration | 52 (J1) | NOT RUN | |
| `IG-F4-F` | 23 | unit (CSV, consent) + integration | 52 (J3), 53 | NOT RUN | |
| `IG-ST-1` | 21, 22, 23 (their transitions); 50 completes | unit (property-based where supported) | 50 | NOT RUN | |
| `IG-ST-2` | 54 | integration | 21 | NOT RUN | |
| `IG-ST-3` | 54 | integration | 22 | NOT RUN | |
| `IG-ST-4` | 22 | unit + integration | 54 | NOT RUN | |
| `IG-SEC-1` | 53 | integration | 15 | NOT RUN | |
| `IG-SEC-2` | 53, 39 | integration | 16 | NOT RUN | |
| `IG-OPS-1` | 70, 71, 55 | staging evidence (manual + scripted) | 73 | NOT RUN | |

## Open decisions

Authoritative state lives in `_state/SPEC-LOCK.md`. Mirror closed IDs here.

| ID | State | Approved by | Date |
|---|---|---|---|
| IG-01 | Open — blocker | | |
| IG-02 | Open — blocker | | |
| IG-03 | Open — blocker | | |
| IG-04 | Open — blocker | | |
| IG-05 | Open — blocker | | |
| IG-06 | Open — blocker | | |
| IG-07 | Resolved for this pilot | | |
| IG-08 | Open — blocker | | |
| IG-09 | Open — commercial gate | | |
| GAP-01 | Open | | |
| GAP-02 | Open | | |
| GAP-03 | Open | | |
| GAP-04 | Open | | |
| GAP-05 | Open | | |
| GAP-06 | Open | | |
| GAP-07 | Open | | |
| GAP-08 | Open | | |
| GAP-09 | Open | | |

## Decisions and deviations

(none yet; add one line per approved assumption or ADR)
