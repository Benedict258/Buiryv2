# 07. Environment, secrets and accounts

No values appear here. Names come from `.env.example`, `.env.production.example` and `HANDOFF.md` section 6. Local values live in gitignored files: `.env`, `.env.testnet`, `.env.mainnet` (`.gitignore` covers `.env.*`; the pre-commit hook and `scripts/secret-guard.ts` block them). On this machine `.env.testnet` and `.env.mainnet` exist; `.env` does not. Production values go in the host's secret store (AWS Secrets Manager per `docs/DEPLOYMENT.md`; `/etc/buiry/buiry.env`, root-owned mode 600, for Oracle per `docs/DEPLOY_ORACLE.md`).

"Secret" = never log, never commit.

## Network and mode
| Name | Purpose | Stored in | Required |
| --- | --- | --- | --- |
| `WALRUS_NETWORK` | `testnet` or `mainnet`; must match relayer host and `TATUM_NETWORK` | env file | yes (whenever a relayer or Tatum is configured) |
| `WALRUS_RELAYER_NETWORK` | Network of an unrecognised relayer host | env file | only for unknown hosts |
| `BUIRY_ALLOW_MAINNET` | Must be `1` to permit mainnet anywhere | env file | only for mainnet |
| `BUIRY_ENV_PROFILE` | Profile selector referenced for the mainnet flip (`HANDOFF.md` s10) | env | Unknown: ask the owner whether the code still reads it |
| `BUIRY_PREVIEW` | Preview mode: testers bring their own Walrus accounts | env | optional |
| `BUIRY_ENTITLEMENTS` | `off` disables plan limits (self-hosting) | env | optional |

## Walrus
| Name | Purpose | Stored in | Required |
| --- | --- | --- | --- |
| `WALRUS_RELAYER_URL` | Relayer base URL | env file | yes for live storage |
| `WALRUS_ACCOUNT_ID` | Walrus Memory account id | env file | yes for live storage |
| `WALRUS_DELEGATE_KEY` (secret) | Delegate private key (64 hex or `suiprivkey1...`) | env file only | yes for live storage |
| `BYO_A_*`, `BYO_B_*` (secrets inside) | Two own-account sets for isolation, own-account and handoff live checks (`docs/LIVE_ENV.md`) | `.env.testnet` or `.env.mainnet` | only for those checks |
| `BUIRY_MANAGED_WORKSPACE_ID` | The one workspace the shared managed account serves | env | recommended in production |
| `BUIRY_MANAGED_MULTI_TENANT` | `1` lets every workspace share the managed account | env | optional, unsafe by default |
| `BUIRY_BYO_ADAPTER_CACHE`, `BUIRY_BYO_ALLOW_PRIVATE` | Own-account adapter cache size; dev-only private relayer addresses | env | optional |
| `BUIRY_RENEWAL` | `on` enables renewal by rewrite | env | optional (default off) |

## Tatum
| Name | Purpose | Stored in | Required |
| --- | --- | --- | --- |
| `TATUM_API_KEY` (secret) | Tatum gateway key; only the gateway reads it | env file; Tatum dashboard | yes for chain verification |
| `TATUM_NETWORK` | Network for the gateway; no default | env file | yes |
| `TATUM_GRPC_ENDPOINT` | `host:port`; mainnet default exists, other networks none | env file | testnet: yes |
| `TATUM_JSONRPC_URL` | Leave unset (Tatum has no Sui JSON-RPC, A8) | env | no |
| `TATUM_FREE_RPS` | Gateway token bucket rate, default 3 | env | optional |

## Server
| Name | Purpose | Stored in | Required |
| --- | --- | --- | --- |
| `DATABASE_URL` (secret) | Postgres connection | env / secret store | yes |
| `BUIRY_SECRET_KEY` (secret) | 32+ byte key: hashes tokens, signs sessions and webhooks, seals stored keys | env / secret store; custody in `docs/KEY_CUSTODY.md` | yes |
| `BUIRY_SECRET_KEY_PREVIOUS` (secret) | Only during rotation | env | during rotation |
| `RESTORE_DATABASE_URL` (secret) | Restore drill target | env | drills only |
| `BUIRY_BASE_URL`, `BUIRY_ALLOWED_ORIGINS` | Public URL; origins allowed for cookie writes | env | yes in production |
| `BUIRY_TRUSTED_PROXY_HOPS` | Proxies that append to X-Forwarded-For | env | yes behind a proxy (1 behind an ALB) |
| `BUIRY_MAILER` | `console` (dev only), `memory` (tests), or SMTP | env | production needs SMTP |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_REQUIRE_TLS`, `SMTP_USER`, `SMTP_PASSWORD` (secret), `SMTP_FROM`, `SMTP_TIMEOUT_MS` | Sign-in email | env | production |
| `BUIRY_SSE_MAX_PER_USER`, `BUIRY_SSE_MAX_PER_PROJECT`, `BUIRY_AGENT_TOKEN_MAX_DAYS`, `BUIRY_PACK_MAX_ITEMS`, `BUIRY_REQUEST_LOG` | Limits and logging | env | optional |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` (secret), `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` (secret) | OAuth sign-in | env | optional, apps not registered |
| `DASHBOARD_DIR` | Serve built dashboard, for example `apps/dashboard/dist` | env | optional |
| `PORT`, `NODE_ENV` | Standard | env | optional |

## Client and scripts
| Name | Purpose | Stored in | Required |
| --- | --- | --- | --- |
| `BUIRY_API_URL`, `BUIRY_TOKEN` (secret), `BUIRY_MCP_COMMAND` | CLI and MCP client config; the CLI keeps credentials in a 0600 file | user's machine | when using the CLI |
| `BUIRY_API` | Dashboard dev proxy target | env | dev only |
| `DEMO_PACKAGE_ID`, `DEMO_TX_DIGEST`, `DEMO_NETWORK`, `VALID_UNTIL`, `SMOKE_TX`, `SMOKE_OBJECT`, `SMOKE_PACKAGE`, `BUIRY_CONTRACT_RELAYER_URL`, `CHROMIUM_PATH`, `DASHBOARD_URL`, `TEST_DATABASE_URL` | Demo, smoke, screenshot and test inputs | env | scripts only |

`WALRUS_DELEGATE_PUBLIC_KEY` appears in no code or doc; it may exist only in a local `.env` (`HANDOFF.md`, unverified).

## External accounts and dashboards (names only)
- GitHub: account `Benedict258`, repo `Benedict258/Buiryv2` (`gh` is signed in on this machine).
- Walrus Memory dashboard (owner wallet manages delegates; used for delegate rotation).
- Tatum dashboard (API key, credit usage, never read yet, A9).
- npm (names `@buiry/core`, `@buiry/mcp-server`, `@buiry/cli`; nothing published).
- AWS or Oracle Cloud (not created). SMTP provider (not chosen). GitHub and Google OAuth consoles (not registered).
- Who has access: Unknown: ask the owner.

## Secrets-related risks to know about
- Per `HANDOFF.md` s5, the Tatum API key and Walrus delegate keys were once pasted into chat and are listed for rotation. Whether that has been done: Unknown: ask the owner.
- `docs/LIVE_PROOF.md` and `LOCAL_CHECKS.md` record public identifiers (account ids, a throwaway address, blob ids). I did not copy any of them.
