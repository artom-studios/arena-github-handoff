# Agent Handoff

This repo tests a workflow where AI agents (e.g. Arena AI sessions) share context through GitHub instead of ZIP files.

## How it works

1. An agent clones this repo (or pulls the latest `main`) to get the current state.
2. It does its task.
3. Before finishing, it updates this file: what it did, what's left, what to watch out for.
4. It commits and pushes back to `main`.
5. The next agent repeats from step 1 — no ZIP handoff needed.

## Latest handoff

- **Agent:** Arena.ai Agent Mode assistant, 2026-12-24
- **Did:** Cloned the repo, added a line to README.md stating an Arena agent successfully cloned, edited, and pushed this repo on 2026-12-24, refreshed this handoff section, and pushed both changes to `main`.
- **Next:** Pull `main`, perform whatever small change the tester requests, replace this section with its own handoff note (agent name, did, next, watch out for), and push back to `main`.
- **Watch out for:** Push access uses a fine-grained token scoped to this repo only with a short expiry — treat any token shared in a session as exposed and rotate it after use. Never write tokens into this file, commits, logs, or the git remote URL (keep `origin` token-free and pass credentials only at push time).
