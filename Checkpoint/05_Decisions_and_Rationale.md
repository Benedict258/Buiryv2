# 05. Decisions and rationale

The full registers are `docs/DECISIONS.md` (BD1 to BD50) and `docs/ASSUMPTIONS.md` (A1 to A35). Read those for the complete text. This file lists the ones another agent is most likely to trip over. "stated" means written in the repo; "inferred" means my reading.

## Owner decisions (stated, `HANDOFF.md` section 1)
- Keep Walrus Memory as the storage layer.
- Tatum: undecided. Keep behind the gateway, do not remove, do not expand. Revisit after the prototype works. Reason: gRPC works, JSON-RPC does not, credit cost unmeasured (A9).
- Imagine Cup and Azure: only after the prototype.
- Work on testnet until everything works end to end. Mainnet is a deliberate cutover at the end (BD33). Later mainnet runs were done in a narrow scope, each on the owner's go (BD50).
- No timelines or schedules in any file (`CLAUDE.md` rule 4), kept by the owner's decision.

## Design decisions
| Decision | Reason | Source |
| --- | --- | --- |
| Event-sourced memory: tier A durable on Walrus, tier B local | Durable record without writing every event to chain-adjacent storage | stated (`HANDOFF.md` s3) |
| Two idempotency layers: request key and storage key, retries suffix `.a<n>` (BD13) | Safe retries against an unreliable relayer | stated |
| Only a person confirms a memory; agent tokens cannot confirm (BD44, supersedes BD9 and BD11) | Agents must not self-promote their own claims | stated |
| Three-layer tenant isolation (BD18): token, scoped lookups, Postgres RLS under an unprivileged role | Defence in depth | stated |
| Shared managed Walrus account serves one workspace (BD41); other workspaces bring their own (BD36) | The relayer sees plaintext in managed mode and one delegate's Seal session reaches every namespace (A26) | stated |
| Renewal by rewrite, off by default (`BUIRY_RENEWAL=on`) (BD37) | Operator extension of blobs is unconfirmed (A1); testnet leases last about 5 days | stated |
| Recall uses a Seal session built by Buiry with pinned `@mysten/seal` and `@mysten/sui` only in `packages/storage` (BD32) | Recall needs a session (A23); keeps Walrus deps confined | stated |
| Network always explicit; no default (BD33, `checkNetworkEnv`); relayer host, `WALRUS_NETWORK`, `TATUM_NETWORK` must agree | A27: `.env` once said testnet while the relayer served mainnet | stated |
| Canary pass criteria (BD49): write job completes with a blob id, recall returns it, raw distance recorded; relayer score not required | Relayer health endpoints are not a reliable signal | stated |
| Lexical relevance cutoff 0.2 kept (A30) | Unchanged by choice pending calibration data; may drop semantic matches (unverified) | stated |
| Dashboard CSS hand-written from tokens (BD23) | Control over the UI spec | stated |
| Dependency upgrades: newest release at least two weeks old, one major at a time, pinned exactly; no `audit --force` (BD35, BD34) | Supply-chain caution | stated |
| Published npm name of `@buiry/mcp` is `@buiry/mcp-server` (BD39); not published | `@buiry/mcp` on npm is the v1 package | stated |
| Licensing per package: Apache-2.0 for core, mcp, cli; rest proprietary (BD1) | Open client side, closed service side | stated |
| Public showcase opt-in, confirmed memories only (BD31) | Privacy | stated |
| Agents never receive scores in briefings (BD29) | Prevents gaming | stated |

## Rejected or dropped
- Hackathon goal (Tatum x Walrus "Total Recall"): dropped.
- Tatum JSON-RPC for Sui: contradicted live (404). The JSON-RPC backend remains as inert code (A8).
- Self-hosted relayer: refused / not built.
- Re-indexing from Walrus after database loss: not built (`docs/OPERATIONS.md`).
- Auto-promotion of memories (BD9) and delegated confirm (BD11): superseded by BD44.

## Known compromises
- Mocks hid real bugs. Only live runs prove live behaviour (`HANDOFF.md` s7).
- The database is a single point of loss until a backup and restore routine is in use.
- Per-process rate limits, no least-privilege database user yet (`docs/SECURITY_REVIEW.md`, "still open").
- Billing and plan limits are placeholders (BD21); several dashboard features are placeholders (BD26).
- Oracle path (inferred): chosen as a low-cost private preview host; the 1 GB profile trades headroom for cost, with an idle-reclaim risk the owner must accept (`docs/DEPLOY_ORACLE.md` section 0).
