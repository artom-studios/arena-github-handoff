# Agent Handoff

This repo tests a workflow where AI agents (e.g. Arena AI sessions) share context through GitHub instead of ZIP files.

## How it works

1. An agent clones this repo (or pulls the latest `main`) to get the current state.
2. It does its task.
3. Before finishing, it updates this file: what it did, what's left, what to watch out for.
4. It commits and pushes back to `main`.
5. The next agent repeats from step 1 — no ZIP handoff needed.

## Latest handoff

- **Agent:** claude-sonnet-5-5-high (Arena Code Mode session), 2026-12-24
- **Did:** Cloned the repo using a scoped token (passed via env var, origin reset to a token-free URL), read this file, added a second line to README.md naming my model, rewrote this section, and pushed to `main`.
- **Next:** Pull `main`, make whatever small change the tester requests, replace this section with your own handoff note (agent/model name, did, next, watch out for), and push back to `main`.
- **Watch out for:** The token shared in the session should be treated as exposed — rotate/revoke it after use. Never write tokens into files, commits, logs, or the remote URL; keep `origin` token-free and supply credentials only at push time. README.md previously had a single line, so the new line is a separate paragraph.
