# 02. Architecture and tech stack

Design sources, in order of authority: `docs/03-architecture.md`, `docs/02-prd.md`, `docs/01-whitepaper.md`, `docs/04-ui-spec.md` (dashboard). For what was verified to work: code and tests, then `LOCAL_CHECKS.md`, `docs/EVIDENCE.md`, `docs/BEHAVIOUR.md`, `docs/LOAD.md`.

## Stack
| Area | Choice | Version (from package files) |
| --- | --- | --- |
| Language | TypeScript, strict, ESM | `typescript ^5.6.0` |
| Runtime | Node | `>=20` in `engines`; CI runs 20; local machine has 24.16.0 |
| Package manager | pnpm workspace | `pnpm@10.28.0` (`packageManager`) |
| Tests | vitest, fast-check, PGlite | vitest 4.1.12, `@electric-sql/pglite ^0.5.11` |
| Lint / format | ESLint 9, typescript-eslint, Prettier 3 | `eslint ^9`, `prettier ^3.3.0` |
| Build | tsup (packages), Vite (dashboard) | tsup 9.0.0, vite 6.4.5 |
| HTTP | Hono + `@hono/node-server` | hono 4.13.16, node-server 2.1.6 (pnpm overrides pin both) |
| Database | PostgreSQL 16 with row-level security; `pg ^8.23.1` | migrations 001 to 010 in `packages/api/src/db/migrations.ts` |
| MCP | `@modelcontextprotocol/sdk` | `^1.32.1` |
| Validation | zod | `^4.6.7` |
| Mail | nodemailer | 10.3.1 |
| Walrus crypto | `@mysten/seal` 1.5.2, `@mysten/sui` 2.38.0 | pinned in `packages/storage` only |
| Tatum transport | `@grpc/grpc-js ^1.14.6`, `@grpc/proto-loader ^0.8.1` | gRPC only; vendored Sui protos |
| Dashboard | React 18.3, react-router-dom 7.18.5, lucide-react, hand-written CSS | `apps/dashboard/package.json` |
| Browser tests | playwright-core `^1.64.1` | used by `scripts/dashboard-shots.ts`, behaviour scripts |

## External services
- Walrus Memory relayer. Mainnet host `relayer.memory.walrus.xyz`; testnet hosts `relayer.dev.memwal.ai` and `relayer-staging.memory.walrus.xyz`.
- Tatum Sui gRPC gateway (`sui-mainnet-grpc.gateway.tatum.io`, `sui-testnet-grpc.gateway.tatum.io`). JSON-RPC does not work for Sui (A8).
- SMTP provider for sign-in email (not chosen yet).
- GitHub and Google OAuth apps (optional, not registered).
- Hosting options (designed only): AWS via Terraform (`infra/aws`), one Oracle Cloud VM (`infra/oracle`, `docs/DEPLOY_ORACLE.md`), Render guide (`docs/DEPLOY_RENDER.md`).

## Packages and layout
```
agent (Claude Code, Cursor, Codex, OpenCode)
   | MCP (stdio or Streamable HTTP at /mcp)
   v
packages/mcp ---REST---> packages/api (Hono, Postgres + RLS, auth, SSE)
                            |        \
                            |         `-> packages/chain/src/tatum.ts  --gRPC--> Tatum Sui gateway
                            v
                      packages/storage  --signed HTTP--> Walrus Memory relayer
                            ^
packages/worker (server entry + jobs: write-drain, drift, expiry, snapshot, canary)
packages/cli (buiry)  ---REST---> packages/api
apps/dashboard (React SPA)  ---REST/SSE---> packages/api (served from DASHBOARD_DIR)
packages/core: pure logic, no I/O, used by all of the above
```

## Confinement rules (enforced by ESLint `no-restricted-imports` and `packages/chain/test/confinement.test.ts`)
- Walrus access only in `packages/storage`.
- Chain and Tatum access only in `packages/chain/src/tatum.ts` and `packages/chain/src/tatum/`. Only the gateway reads `TATUM_API_KEY`.
- Namespaces are derived server-side only: `buiry.v1.<project_id>.<branch_slug>`.
- Memory text is untrusted data whenever it reaches an agent.

## Data flow
1. An agent calls `buiry_connect` and `buiry_check` (briefing with a fixed untrusted-data preamble, token budgeted).
2. Writes go through the API into a durable lease-based queue (Postgres), then the write worker sends them to Walrus with two idempotency layers (BD13). Retries suffix the relayer key with `.a<n>`.
3. Recall merges Walrus results using a Seal session built by Buiry (BD32). A lexical relevance cutoff of 0.2 is applied (A30).
4. Tier A events are durable (Walrus); tier B events are local.
5. The chain gateway re-verifies cited evidence (packages, transactions). A drift scan flags stale memories.
6. Tenant isolation has three layers (BD18): token or session fixes the tenant; scoped lookups answer `not_found` for foreign ids; Postgres RLS under an unprivileged role.

## Entry points
- Server: `packages/worker/src/bin.ts` (`buiry-server`). REST on `/v1`, MCP on `/mcp`.
- Migrate and rotate-key entries in `packages/worker`.
- CLI: `packages/cli/src/bin.ts` (`buiry`). MCP stdio: `packages/mcp/src/bin.ts` (`buiry-mcp`).
- Dev server on mocks: `scripts/dev-server.ts`.
- Demo: `scripts/demo/run.ts`. Conformance: `scripts/conformance.ts` (30 checks).

## Key modules
- `packages/core/src/learning.ts`: confidence, decay, confirmation rules.
- `packages/core/src/networks.ts`: `checkNetworkEnv`, the explicit-network guard.
- `packages/storage/src/mock-relayer.ts`, `seal-session.ts`.
- `packages/chain/src/tatum.ts` (gateway), `tatum/mock-server.ts`.
- `packages/api/src/db/migrations.ts`; `packages/api/test/isolation.test.ts` walks every route and MCP tool.
- `scripts/secret-guard.ts`: refuses staged env files and secret values.
- `scripts/with-env.ts`: loads one named env profile (`testnet` or `mainnet`), no fallback.
