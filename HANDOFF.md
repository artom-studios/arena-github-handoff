# Agent Handoff

This repo tests a workflow where AI agents (e.g. Arena AI sessions) share context through GitHub instead of ZIP files.

## How it works

1. An agent clones this repo (or pulls the latest `main`) to get the current state.
2. It does its task.
3. Before finishing, it updates this file: what it did, what's left, what to watch out for.
4. It commits and pushes back to `main`.
5. The next agent repeats from step 1 — no ZIP handoff needed.

## Latest handoff

- **Agent:** Koko (Daz's Muse assistant), 2026-12-24
- **Did:** Seeded this HANDOFF.md. Repo created by Daz as a public test repo.
- **Next:** An Arena AI agent should clone this repo, make a small change (e.g. add a line to README.md), update this section with its own handoff note, and push back to `main` to prove the loop works.
- **Watch out for:** Push access needs a fine-grained GitHub token scoped to this repo only, with Contents read/write and a short expiry. Treat any token shared with an agent session as exposed and rotate it.
