# 03. Setup, run and deploy

Status marks: `verified` = I ran it in this session or saw it work; `unverified` = taken from docs, config or scripts.

## Required tools
- Node 20 or newer (`engines`). Local machine: v24.16.0 (verified with `node -v`).
- pnpm 10.28.0 (`packageManager`). On this machine `pnpm` is not on PATH (verified: "command not found"). Use `npm i -g pnpm@10.28.0`, or `corepack pnpm <cmd>` (per `HANDOFF.md` section 6).
- Git. GitHub CLI `gh` (signed in on this machine as the owner's account).
- For live Postgres checks: Docker or Postgres 16 client tools (a v18 client failed to restore a v16 dump; use 16).
- For deploy work: Docker, Terraform and an AWS account (AWS path), or an Oracle Cloud account (VM path).

## Install, check, test
1. `pnpm install` (unverified)
2. `pnpm typecheck && pnpm lint && pnpm test` (the project gate; each part unverified as a pnpm script). Direct run of the test runner, `node node_modules/vitest/vitest.mjs run`: see `04_Current_State_and_Progress.md` for the result.
3. `pnpm test:cov` (unverified), `pnpm conformance` (unverified, 30 checks), `pnpm demo` (unverified, two-agent scenario on mocks).
4. Install git hooks once: `pnpm hooks:install` (unverified). It sets `core.hooksPath` to `.githooks`. `pre-commit` refuses staged env files and secret values; `commit-msg` refuses secret values in the message.

## Run locally
- Dashboard on mocks: `pnpm --filter @buiry/dashboard build`, then `pnpm dev:api` (unverified). Serves on `http://localhost:8787`, seeds a sample project and prints a session token to paste on the sign-in page.
- Real service: copy `.env.example` to `.env`, fill in values (never commit), then `pnpm tsx packages/worker/src/bin.ts` (unverified). REST on `/v1`, MCP on `/mcp`. Set `DASHBOARD_DIR=apps/dashboard/dist` to serve the dashboard.
- CLI from source: `pnpm tsx packages/cli/src/bin.ts login --api http://localhost:8787 --email you@example.com`, then `init --name my-project`, then `connect claude-code` (unverified).
- Dashboard dev server: `pnpm dev:dashboard` (needs `pnpm` on PATH).

## Build
`pnpm build` (unverified): builds `packages/*` then the dashboard. `Dockerfile` and `Dockerfile.backup` have never been built (L-AWS1).

## Live checks (real network)
Live runs use a named profile and never fall back to `.env`:
`pnpm tsx scripts/with-env.ts testnet -- <command>` or `... mainnet -- <command>` (unverified here; verified by earlier sessions per `LOCAL_CHECKS.md`). Mainnet needs `BUIRY_ALLOW_MAINNET=1` and the owner's go. Every procedure and expected output is in `LOCAL_CHECKS.md`; `docs/LIVE_PROOF.md` and `docs/LIVE_ENV.md` cover the canary, isolation and handoff scripts.

## Deploy
Nothing is deployed. CI exists (`.github/workflows/ci.yml`: install with frozen lockfile, typecheck, lint, test, dashboard build, plus gitleaks per `CLAUDE.md`). No deploy is triggered by a push.

Prepared, never applied:
- AWS: `infra/aws/*.tf`, guide `docs/DEPLOYMENT.md`. Steps are in `HANDOFF.md` section 5, items 5 to 7 (L-AWS1 to L-AWS3).
- Oracle Cloud single VM, private preview: `docs/DEPLOY_ORACLE.md` (systemd unit, Caddy, nightly backup timer, 1 core / 1 GB profile, off-VM artefact build via `infra/oracle/build-artifact.sh`). All 26 go-live checklist items are `NOT RUN`.
- Render: `docs/DEPLOY_RENDER.md`.
- Backup and restore scripts: `scripts/backup/backup.sh`, `restore.sh`. Restore drill procedure: `docs/OPERATIONS.md`.

## Common errors and fixes (from code and docs)
| Error | Cause | Fix |
| --- | --- | --- |
| Server refuses to start, mentions networks | `WALRUS_NETWORK`, `TATUM_NETWORK` and the relayer host disagree, or one is unset (BD33, `checkNetworkEnv`) | Set all to the same network. Mainnet also needs `BUIRY_ALLOW_MAINNET=1`. |
| Tatum gateway gets HTTP 400 | `TATUM_GRPC_ENDPOINT` given as a URL with scheme or path | Use `host:port`, for example `sui-testnet-grpc.gateway.tatum.io:443`. |
| Sign-in email not sent in production | Console mailer is development only | Configure SMTP (`SMTP_*`, `BUIRY_MAILER`). |
| Commit refused by hook | A staged env file or a secret value | Unstage it; names only are shown. |
| Restore fails with a version error | Client tools newer than the dump (v18 vs v16) | Use Postgres 16 tools or a `postgres:16` container. |
| Inline `VAR=value cmd` fails | Windows cmd or PowerShell | Use `scripts/with-env.ts` or set env vars first. |
| `pnpm: command not found` | pnpm not installed on PATH | See "Required tools". |
