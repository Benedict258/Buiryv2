# 04. Current state and progress

Checkpoint date: 2026-12-09. Branch `main`, last commit `dd4e836` (2026-11-26) "artefact: refuse a dev tool only when no production package requires it (typescript is a production peer); behaviour tests". 210 commits. Remote `origin` is `https://github.com/Benedict258/Buiryv2.git`. At the start of this checkpoint `git status` was clean. The only uncommitted changes now are this `Checkpoint/` folder and the appended `Checkpoint` section in `CLAUDE.md`.

## Test run made for this checkpoint
I ran `node node_modules/vitest/vitest.mjs run` (the `pnpm` command is not installed here). It did not finish: I cut it off at 580 seconds, with no summary printed. Before the cut-off it reported one failure:
- `scripts/backup/backup.test.ts`, test "refuses to restore a dump of another major version, or with a pg_restore of another major (Phase 5.2)": failed after 74 s. The whole file took 185 s. Cause: Unknown: ask the owner (not investigated; likely the stub Postgres tools on Windows, unverified).
So the current pass count on this machine is unknown. Last recorded gate (`HANDOFF.md`, 2026-11-18, commit `b480535`): 487 tests in 53 files passing, conformance 30/30. The suite has grown since (many phases). I did not run typecheck, lint, conformance or the demo.

## What works (per the docs and recorded runs)
- All packages build and test on mocks (MockRelayer, mock Tatum, PGlite). Migrations 001 to 010 and the isolation suite passed on real PostgreSQL 16.15 (L-PG1; the 010 pass is not separately recorded, Unknown).
- Testnet, verified live earlier: signed Walrus calls, REAL contract suite 4 of 4, Tatum Sui gRPC, two-agent demo with a fresh package (L-D1), renewal by rewrite (L-R1), agent behaviour runs (Claude Code 10 of 10 single runs, OpenCode 2 of 2), dashboard walkthrough 21 of 21 (L-UI1), light load (L-LOAD2).
- Mainnet, verified live in a narrow scope (2026-11-25 and 2026-11-26): canary C6 passed BD49, C5 stored and recalled but did not save its blob id, calibration CAL2 (10 recalls), isolation run `1fb288` passed I1 to I4.
- Backup and restore round trip passed on a throwaway Postgres 16 container (L-BAK1, 2026-11-21); secret-key re-sealing verified on Postgres 16.15 (L-KEY1).
- Packed tarballs install cleanly (L-P1). Nothing is published.

## Partly built or only designed
- Oracle Cloud single VM deploy (1 core, 1 GB profile, Ubuntu 26.04 notes): files and guide exist, designed only, all 26 checklist items NOT RUN.
- AWS Terraform: validated offline, never applied. Docker images never built.
- Dashboard runs on the mock-backed dev server and was walked through against testnet; placeholders remain (BD26).
- Email sign-in verified only with the console mailer and a fake SMTP server. No real SMTP.

## Broken or failing
- Live-run failures recorded: testnet isolation runs (3 failed on 2026-11-23), testnet write canaries (3 failed), mainnet isolation runs beyond the one pass, one mainnet canary missing its blob id. Relayer availability events are suspected, cause UNVERIFIED.
- The `backup.test.ts` failure above (this machine).
- Everything under "Not verified" in `HANDOFF.md` s4: SMTP, OAuth, Cursor and Codex behaviour, Tatum credit usage, concurrent agents on Postgres, EVM verifier, browser wallet.

## Recent changes (newest first, from `git log`)
- 2026-11-26: artefact check refuses a dev tool only if no production package needs it (`typescript` is a production peer); `docs/DEPLOY_ORACLE.md` gains pg_hba lines, exact env-file and restore-drill commands, Ubuntu 26.04 entry (Postgres 16 from PGDG, Node from nodejs.org, Caddy held until its key fingerprint is confirmed), and the 1 core / 1 GB profile with a off-VM artefact build; `infra/oracle` unit, Caddy template, backup timer and tests added.
- 2026-11-26: mainnet evidence recorded (canaries C5 and C6, CAL2, isolation `1fb288`); offline recall-quality check; isolation pre-write health gate (2 healthy polls in a row, at most 10, 60 s apart); live-script error printing limited to class, kind, status and cause.
- 2026-11-25: canary saves blob id and per-result field names and raw distances; calibration script (read-only, at most 12 recalls); isolation, own-account and handoff scripts run on testnet or mainnet behind the canary's guards.
- 2026-11-24: explicit network checks everywhere; no mainnet fallbacks; env files ignored and guarded by the pre-commit hook; secret guard compares each env file on its own.
- Earlier phases: see `docs/PROGRESS.md` (Phase 0 to 16b) and `Development.md`.

## Uncommitted changes (git status now)
- `CLAUDE.md`: appended the `Checkpoint` section (3 lines). Nothing else changed.
- `Checkpoint/` (new): these handover files.
- `Development.md` was left unchanged, as it already exists.
