# 09. Files and folders map

Single monorepo (pnpm workspace: `packages/*`, `apps/*`). One Checkpoint at the root; sub-projects are sections below.

Generated or local folders that exist and are not listed in detail: `node_modules/` (root and per package), `apps/dashboard/dist/` (dashboard build), `coverage/`, `.buiry-local/` (local state, ignored), `.git/`. Planned ignored output: `.artifact/` (from `infra/oracle/build-artifact.sh`), `dist-server`.

```
.
├── CLAUDE.md                 Non-negotiable rules for every session (plus the Checkpoint section)
├── README.md                 Quick start, layout table, licensing
├── HANDOFF.md                Previous cold-resume file (some counts are stale, see 08)
├── Development.md            Change log: every change and why (phase sections, history at the end)
├── LOCAL_CHECKS.md           Every real-network check: command, expected result, results so far
├── RUN_ORDER.md              Order to run the live checks
├── release.json              Published package names and version (nothing published)
├── LICENSE, NOTICE           Per-package licence notice (no legal review yet)
├── package.json              Root scripts, dev dependencies, pnpm overrides
├── pnpm-workspace.yaml       Workspace globs
├── pnpm-lock.yaml            Lockfile
├── tsconfig.base.json, tsconfig.json, eslint.config.js, vitest.config.ts, .prettierrc.json   Tooling config
├── .env.example              Names-only env template (committed)
├── .env.production.example   Names-only production template (committed)
├── .env.testnet, .env.mainnet   Local secrets, gitignored. Never read or copy
├── .gitleaks.toml            Secret-scanning config
├── .githooks/                pre-commit and commit-msg secret guards
├── .github/workflows/ci.yml  CI: install, typecheck, lint, test, dashboard build
├── Dockerfile, Dockerfile.backup, .dockerignore   Container images (never built)
├── packages/
│   ├── core/       Pure logic, no I/O (Apache-2.0): header codec, namespaces, idempotency, redaction, learning loop, briefing, BUIRY.md, network guard
│   ├── storage/    Only Walrus access: http-adapter, signer, seal-session, mock-relayer, queue, pg-queue, write-worker, recall, expiry, budget
│   ├── chain/      Only Tatum access: src/tatum.ts gateway, src/tatum/ transports and mock server, verifiers.ts
│   ├── mcp/        MCP server (Apache-2.0): server.ts, stdio.ts, http.ts, rest-backend.ts, schemas.ts
│   ├── api/        Hono REST API: src/auth, src/db (migrations 001 to 010), src/http, src/service, server.ts; test/isolation.test.ts
│   ├── worker/     Server entry (main.ts, bin.ts) and jobs: scheduler, drift, expiry, probe, snapshot, canary, migrate, rotate-key
│   └── cli/        `buiry` command line (Apache-2.0): commands.ts, api.ts, config.ts, tools.ts
├── apps/dashboard/ React SPA (Vite): src/pages (Overview, MemoryExplorer, Briefing, Agents, Branches, Packs, Storage, Verification, Settings, Showcase, SignIn, ...), src/components, src/styles
├── scripts/
│   ├── conformance.ts        30 MCP conformance checks
│   ├── demo/                 Two-agent demo (mock and --live)
│   ├── dev-server.ts         Mock-backed dev server with seeded sample project
│   ├── with-env.ts           Loads one env profile (testnet or mainnet)
│   ├── secret-guard.ts       Env-file and secret-value guard used by the hooks
│   ├── live/                 Canary, isolation, handoff proof, recall calibration, health gate, proof criteria
│   ├── real-pg/              Checks against a real Postgres (keys, token expiry)
│   ├── backup/               backup.sh, restore.sh and tests
│   ├── behaviour/, load/, release/   Agent behaviour runs, load runs, pack and smoke of tarballs
│   ├── byo-live.ts, chain-smoke.ts, db-smoke.ts, tatum-latency.ts, renewal-live.ts, smoke-deploy.ts, write-demo-memories.ts
│   ├── dashboard-shots.ts, dashboard-a11y.ts   Screenshot and accessibility passes
│   └── recall-quality-offline.ts   Offline lexical-relevance check on saved distances
├── infra/
│   ├── aws/        Terraform (validated offline, never applied)
│   └── oracle/     systemd unit, Caddy template, backup timer, 1 GB Postgres template, swap, artefact build (designed only)
└── docs/
    ├── 01-whitepaper.md, 02-prd.md, 03-architecture.md, 04-ui-spec.md   Design intent (architecture wins)
    ├── DECISIONS.md (BD1 to BD50), ASSUMPTIONS.md (A1 to A35), PROGRESS.md (phase log)
    ├── EVIDENCE.md, BEHAVIOUR.md, LOAD.md, LIVE_PROOF.md, LIVE_ENV.md   Recorded results and live-run guides
    ├── SECURITY_REVIEW.md, KEY_CUSTODY.md, OPERATIONS.md   Security, keys, backup and restore
    ├── DEPLOYMENT.md (AWS), DEPLOY_ORACLE.md, DEPLOY_RENDER.md   Hosting guides
    ├── TESTER_KIT.md, TESTER_ONBOARDING.md, ARCHITECT_BRIEFING.md, BLOG_OUTLINE.md, LICENCE_PROPOSAL.md
    ├── design/     Design report (00 to 05)
    └── diagrams/architecture.mmd
```

Git state: other worktrees `..\Buiryv2-phase-11` and `..\Buiryv2-phase-12` sit beside this folder. Local branches `phase-11` to `phase-16c` exist.
