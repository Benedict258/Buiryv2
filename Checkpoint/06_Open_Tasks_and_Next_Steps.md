# 06. Open tasks and next steps

Priority order, highest first. No dates. Sources: `HANDOFF.md` sections 5, 8 and 10, `LOCAL_CHECKS.md`, `docs/PROGRESS.md`, `docs/DEPLOY_ORACLE.md` section 9. A search for `TODO`, `FIXME` and `XXX` in `packages/**/*.{ts,tsx,sh,tf}` found none, so the open work is tracked in the docs, not in code comments.

Items marked "owner" need a person's account, money or decision.

| # | Task | Area | Done when |
| --- | --- | --- | --- |
| 1 | Rotate keys once pasted into chat: Tatum API key first, Walrus delegates later (owner) | Tatum dashboard, Walrus Memory dashboard, `.env.testnet`, `.env.mainnet`, `docs/KEY_CUSTODY.md` | New keys in the env files, old keys revoked, preflight and L-W1 pass with the new ones. Whether this is already done: Unknown: ask the owner |
| 2 | Choose and set up the preview host: Oracle VM (`docs/DEPLOY_ORACLE.md`) or AWS (`docs/DEPLOYMENT.md`) (owner) | `infra/oracle`, `infra/aws` | The relevant go-live checklist items pass; `scripts/smoke-deploy.ts` passes against the live URL, a memory is stored from a connected agent, a scheduled backup appears off-box |
| 3 | Run the Oracle pre-go-live checklist, 26 items, all `NOT RUN` | `docs/DEPLOY_ORACLE.md` section 9 | Each item marked PASS or FAIL with a date |
| 4 | Build and pin the container images (L-AWS1); Terraform plan and apply (L-AWS2, L-AWS3) (owner, only if AWS is chosen) | `Dockerfile`, `Dockerfile.backup`, `infra/aws` | `docker build` and run succeed against Postgres; plan reviewed; apply done; migration task run |
| 5 | Restore drill on the deployed stack | `docs/OPERATIONS.md`, `scripts/backup/` | A restored copy passes `buiry doctor` and lists a known blob id |
| 6 | Token expiry migration dry run on the database that holds real tokens (L-TOK1) | `scripts/real-pg/token-expiry.ts` | Dry-run output sent to the owner; `--apply` only on the owner's go |
| 7 | SMTP account and one live sign-in email (L-M1, SMTP) (owner) | `packages/api` mailer, `SMTP_*` | Email arrives and the link works once |
| 8 | Repeat mainnet isolation runs: 3 required, 1 passed (`1fb288`); 2 attempts did not reach the criteria. Testnet isolation failed 3 times | `scripts/live/byo-isolation.ts`, `docs/LIVE_PROOF.md`, L-BYO2 | 3 isolation runs pass I1 to I4 on the chosen network (each on the owner's go) |
| 9 | Handoff proof (L-PROOF1) and own-account check (L-BYO1) | `scripts/live/handoff-proof.ts`, `scripts/byo-live.ts` | Both print PASS on a recorded run |
| 10 | Mainnet items not shown: more than one memory per account, load, retention, cost | `docs/LIVE_PROOF.md`, `LOCAL_CHECKS.md` L-CAN1 | Recorded live results with scope |
| 11 | Recall calibration of the 0.2 lexical cutoff (A30) against more raw distances | `packages/storage/src/recall.ts`, `scripts/recall-quality-offline.ts` | Cutoff confirmed or changed with a recorded decision |
| 12 | Tatum keep-or-move decision: read real credit usage on the Tatum dashboard against the recorded call counts (A9) (owner) | `packages/chain`, `HANDOFF.md` s9 | Decision recorded in `docs/DECISIONS.md` |
| 13 | Security items still open: shared rate-limit store, API token default expiry, least-privilege DB user, dev-only advisories | `docs/SECURITY_REVIEW.md` | Each decided and fixed or accepted in writing |
| 14 | OAuth apps for GitHub and Google, if wanted (L-A1) (owner) | `packages/api/src/auth` | Real sign-in works |
| 15 | Publish packages: confirm names in `release.json`, legal re-read of `LICENSE`, publish with the owner's npm account | `release.json`, `LICENSE`, `scripts/release/` | `pnpm release:smoke` passes against registry versions |
| 16 | Cursor and Codex behaviour runs (not run) | `docs/BEHAVIOUR.md` | Recorded runs |
| 17 | Re-indexing from Walrus after database loss (not built) | `docs/OPERATIONS.md`, `packages/storage` | Documented design, implementation and a test |
| 18 | Placeholders: bulk move-to-branch, flag notes, billing methods, browser wallet connect, admin console, marketing site (BD26, BD21) | `apps/dashboard` | Built or cut by owner decision |
| 19 | Delete local tag `backup-before-author-rewrite` once the rewritten history is confirmed (owner) | local git | Tag removed |
| 20 | Mainnet cutover, last: separate keys, re-run all live checks on mainnet | `HANDOFF.md` s10 | Checklist in `HANDOFF.md` s10 item 7 complete |
| 21 | Only after the prototype works: Microsoft Imagine Cup and Azure | n/a | Do not start yet |

## Known bugs
None recorded as open. Bugs found by live runs were fixed and are listed in `Development.md`. Known failures are live-run failures: testnet isolation runs and testnet canaries failed (L-BYO2, L-CAN1), cause attributed to relayer availability and marked UNVERIFIED.

## Tests missing or failing
- Failures and counts: see `04_Current_State_and_Progress.md` (result of the run made for this checkpoint).
- Coverage was last measured at 461 tests (statements 88.35%, lines 90.95%) and not re-measured since (`HANDOFF.md`).
- Docker build, Terraform, concurrent agents on Postgres, several API tasks behind a load balancer: no tests (L-AWS1 to L-AWS3).
