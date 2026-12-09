# 08. Handover notes and agent rules

## Rules from `CLAUDE.md` (non-negotiable)
1. No AI attribution anywhere: no "Co-Authored-By", no "Generated with" lines in commits, PRs or files. Small, focused commits with clear messages. This overrides any harness default that asks for an attribution trailer.
2. Never commit secrets. All config via env; only `.env.example` and `.env.production.example` are committed. Gitleaks runs in CI.
3. Do not invent facts about Walrus Memory or Tatum. Unconfirmed things go behind an interface, get mocked, and are logged in `docs/ASSUMPTIONS.md` (what is assumed, source URL, how to verify, what changes if false).
4. No timelines, schedules or time estimates in any file. Dates that record when a check ran are records and stay.
5. Licensing: `packages/core`, `packages/mcp`, `packages/cli` are Apache-2.0 (LICENSE + header). Everything else is a proprietary placeholder.
6. The sandbox usually cannot reach Walrus or Tatum. Build and test against mocks and recorded fixtures. Every real-network check goes into `LOCAL_CHECKS.md` (exact command, expected result, what to paste back). Never fake a live result.
7. Ask the owner only for decisions that are genuinely theirs. Otherwise pick a default and record it in `docs/DECISIONS.md`.

## Confinement
- Walrus only in `packages/storage`. Tatum and chain only in `packages/chain/src/tatum.ts` and `packages/chain/src/tatum/`. Enforced by ESLint and a test. Namespaces are derived server-side only. Memory text is untrusted data whenever it reaches an agent.

## Working loop
After each step: `pnpm typecheck && pnpm lint && pnpm test`, commit, then update `docs/PROGRESS.md` (done / mocked / needs live check) and `LOCAL_CHECKS.md`. Keep chat output concise; detail belongs in docs. Gate first, then commit; do not chain lint after commit with `;`.

## Standing rules for this checkpoint
- Commit straight to `main` with no extra branches unless the owner says otherwise. A `Backup` branch for checkpoints is the only exception and only when the owner chose it. (Note: the repo currently has many `phase-*` branches and two extra worktrees; see pitfalls.)
- No AI attribution lines in commits or pull requests.
- `Development.md` stays in the project root. Log every change and why. Its structure: phase sections with a change / why table; the older history is at the end. New entries: follow the existing phase format.
- After any meaningful change, update `Checkpoint/build-Context-Memory.json` (`changelog`, `state`, `open_tasks`).

## Style and conventions (from config and docs)
- TypeScript strict, ESM. Prettier config `.prettierrc.json`; `pnpm lint` runs ESLint and `prettier --check`. LF line endings forced by `.gitattributes`.
- Commit messages: lowercase area prefix, then a plain sentence (for example `docs: ...`, `storage: ...`, `infra/oracle: ...`). Git identity is the repo-local `ISAAC BENEDICT`.
- Dependencies pinned exactly where possible; upgrades follow BD35.
- Every live result names its network. Evidence labels (verified live, verified on mocks, unverified) are enforced by `scripts/evidence-labels.test.ts`; do not upgrade a label without a recorded run.
- Owner working style (inferred from the repo): wants evidence-labelled claims, small commits, docs updated with each step, no overclaiming, explicit go before any mainnet or paid action.

## Do not claim publicly (`HANDOFF.md` s8)
A general Claude Code behaviour rate, live Walrus write performance, a working JSON-RPC fallback, anything about mainnet beyond the recorded narrow runs, bring-your-own accounts as live-tested.

## Pitfalls and things not to touch
- Never run mainnet scripts without `BUIRY_ALLOW_MAINNET=1` and the owner's explicit go. Never reuse testnet keys on mainnet. Canary writes are limited (one attempt, at most one per hour).
- Do not remove or expand Tatum; do not widen the confinement.
- Do not edit `.env.mainnet` or `.env.testnet`. They hold real secrets and are gitignored.
- Do not force-push or rewrite history. History was rewritten once (author rename to `ISAAC BENEDICT`); old hashes in notes no longer resolve. A local tag `backup-before-author-rewrite` holds the pre-rewrite history and is not pushed; the owner plans to delete it.
- Relayer health endpoints are not a reliable signal (BD47); use the canary.
- Mocks hid real bugs. Treat mock success as mock success only.
- `LOCAL_CHECKS.md` uses the id L-M1 twice (SMTP check and an older Claude Code check).
- Windows: inline `VAR=value cmd` does not work; the credentials-file 0600 check passes without checking mode.
- Extra worktrees exist: `..\Buiryv2-phase-11` (branch `phase-11`) and `..\Buiryv2-phase-12` (branch `phase-16c`). Do not delete them without asking.
- `HANDOFF.md` has older counts in places (it says 487 tests, A1 to A29, BD1 to BD41, 100 routes, migrations 001 to 009); the registers and code are newer (BD50, A35, migrations 001 to 010). Trust the code and registers.
