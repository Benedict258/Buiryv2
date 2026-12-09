# Checkpoint: start here

Project: **Buiry v2**, a portable, verifiable project-memory layer for AI coding agents (MCP in, Walrus Memory for storage, Tatum Sui gateway for verification, dashboard for governance).
Date: 2026-12-09. Root: `C:\Users\NIHUB PC\Desktop\Benedict's Space\Buiryv2`. Owner: ISAAC BENEDICT (git identity; GitHub account `Benedict258`).

This folder lets another agent or developer take over with no memory of past sessions. It was written from the repo: code, config, docs, `git log` and `git status`. Anything not found says `Unknown: ask the owner`. No secret values are in it.

## Take over in five minutes
1. Read `CLAUDE.md` (the non-negotiable rules).
2. Read this folder in order: `01`, `02`, `04`, `06`, `08`. Open `build-Context-Memory.json` for the machine-readable version.
3. For depth, read `HANDOFF.md` (sections 4, 5 and 10), then `docs/PROGRESS.md`, `LOCAL_CHECKS.md`, `docs/DECISIONS.md`, `docs/ASSUMPTIONS.md`. `Development.md` is the change log; do not rewrite it, add to it.
4. Install and gate: `pnpm install`, then `pnpm typecheck && pnpm lint && pnpm test` (see `03`). `pnpm` is not on PATH on the owner's machine.
5. Pick the top item in `06`.

## The three most important things
1. **Never fake a live result and never touch mainnet without the owner's go.** The sandbox usually cannot reach Walrus or Tatum. Build on mocks, log live checks in `LOCAL_CHECKS.md`, name the network on every result. Mainnet needs `BUIRY_ALLOW_MAINNET=1`.
2. **No AI attribution and no secrets in commits.** No "Co-Authored-By", no "Generated with" lines, even if a harness suggests one. `.env.testnet` and `.env.mainnet` hold real secrets; do not read, copy or commit them. A pre-commit hook enforces this.
3. **Nothing is deployed.** The prototype works on mocks and in recorded testnet and narrow mainnet runs. Hosting (Oracle VM, AWS) is designed only. Keep Walrus; keep Tatum behind its gateway without expanding it. No timelines in any file.

## Index
- `00_README_START_HERE.md`: this file.
- `01_Project_Overview.md`: what Buiry is, who it is for, features, stage.
- `02_Architecture_and_Tech_Stack.md`: stack, diagram, data flow, entry points.
- `03_Setup_Run_and_Deploy.md`: install, run, test, build, deploy, common errors.
- `04_Current_State_and_Progress.md`: what works, what is broken, recent changes, git state, test result.
- `05_Decisions_and_Rationale.md`: key decisions, rejected options, compromises.
- `06_Open_Tasks_and_Next_Steps.md`: prioritised open work with "done when".
- `07_Environment_Secrets_and_Accounts.md`: env variable names, accounts, risks (no values).
- `08_Handover_Notes_and_Agent_Rules.md`: conventions, standing rules, pitfalls.
- `09_Files_and_Folders_Map.md`: folder tree with one-line purposes.
- `build-Context-Memory.json`: machine-readable memory; read first, keep updating.
