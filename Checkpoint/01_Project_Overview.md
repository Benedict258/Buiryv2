# 01. Project overview

## What it is
Buiry v2 is a portable, verifiable project-memory layer for AI coding agents. Memory belongs to the project, not the tool. Switch from one agent to another and the project's knowledge, including past failures and stale facts, comes with it.

Source: `README.md`, `HANDOFF.md` section 1, `CLAUDE.md`.

## How it works
- Agents connect over MCP, read a briefing for the task, write typed memories with evidence, report whether a memory helped, and hand off to the next session or tool.
- Memory is stored on Walrus Memory (relayer), scored by a deterministic learning loop, checked against the chain through Tatum's Sui gateway, and governed from a dashboard.
- Only a person can confirm a memory (BD44). Agent reports raise confidence but never change status.
- A package upgrade turns a cited deployment memory stale and raises a drift flag shown to the next agent in `buiry_check`.

## Who it is for
Developers and teams who use more than one AI coding agent (Claude Code, Cursor, Codex, OpenCode) on the same project. Also project owners who want to govern what agents remember. Testers are being onboarded through a private preview (`docs/TESTER_KIT.md`, `docs/TESTER_ONBOARDING.md`).

## Main features
- MCP server: 13 tools, 3 resources, 2 prompts; stdio and Streamable HTTP (`packages/mcp`).
- Memory codec, namespaces, redaction, prompt-injection scanner, learning loop, briefing builder, `BUIRY.md` (`packages/core`).
- Walrus adapter, mock relayer, durable write queue, recall merge, expiry reconcile (`packages/storage`).
- Tatum Sui gRPC gateway and verifiers (`packages/chain`).
- Postgres-backed REST API (about 100 routes), auth (sessions, agent tokens, API tokens, wallet, OAuth, email link), SSE live feed, webhooks, packs, branches and merge, renewal by rewrite, public showcase (`packages/api`).
- Scheduled jobs: write drain, relayer probe, expiry scan, webhooks, drift scan, snapshot, isolation canary (`packages/worker`).
- `buiry` CLI: login, init, connect, status, doctor, briefing, remember, recall, verify, export, import, branch, sync, evidence (`packages/cli`).
- React dashboard built from `docs/04-ui-spec.md` (`apps/dashboard`).
- Storage and verification report: `buiry evidence`, `GET /v1/projects/:id/evidence-report`.

## Current stage
In development, past prototype. A working prototype exists and is tested on mocks, real Postgres 16 and parts of testnet and mainnet. It is not deployed anywhere. Hosting files (AWS Terraform, Oracle Cloud VM) are designed but never applied. See `04_Current_State_and_Progress.md`.

## Goals and related items
- Current goal (owner): finish a working, production-grade prototype for themselves (`HANDOFF.md` section 1).
- Origin: built first for the Tatum x Walrus "Total Recall" hackathon. That goal was dropped.
- Later aims, deliberately deferred until the prototype works: Microsoft Imagine Cup and possibly moving parts to Azure. Do not start them yet.
- Third parties: Walrus Memory (storage, kept), Tatum (Sui gateway, undecided but kept behind one gateway).
- Deadlines: none recorded (project rule: no timelines in files).
- Licensing: `packages/core`, `packages/mcp`, `packages/cli` are Apache-2.0; everything else is proprietary (`UNLICENSED`). The root `LICENSE` notice has not had a legal review.
