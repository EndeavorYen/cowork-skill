# Task: <Short PR Title>

## Background & Design Basis
- Branch from latest `origin/main` (`git fetch origin` first).
- Design / context references: `<docs/design/... or prior PRs>`.
- Core UX principle: **"System-Guesses-Next"** — surface the clearest next action automatically; avoid jargon and menu-hunting.

## Scope & Deliverables
1. **<Workstream 1>**: `<concrete behavior, files, data contract>`
2. **<Workstream 2>**: `<concrete behavior, files, data contract>`

## Explicit Non-Goals (Do Not Touch)
- `<out-of-scope item 1>`
- `<out-of-scope item 2>`

## Architect Redlines (Must Enforce)
- **First-Principles Scope**: Solve the root cause cleanly; do not invent unrequested screens, tabs, or side-rules.
- **Cross-Repo Boundary**: Never duplicate backend business/calculation formulas in the frontend; consume declared API contracts (or `dry_run` endpoints).
- **Boundary / Edge Case 1**: `<e.g., do not misclassify mid-body blocks; add negative tests>`
- **Concurrency / Data Safety**: `<e.g., atomic writes, project lock, optimistic version check / baseHash, flush before navigation>`
- **Backward Compatibility**: `<e.g., existing files/schemas load without destructive migration; backup before overwrite>`

## Mandatory Tests & Verification
1. Unit & integration tests covering happy paths + all redline negative cases + round-trip consistency.
2. Run `<typecheck>`, `<test>`, `<build>` — all must exit 0.
3. If UI changed: run isolated headless browser verification at desktop (`1366x768` / `1440x900`) and mobile (`390x844`, no horizontal overflow), and **attach before/after screenshots directly to the PR/report**.

## Isolation, Scratchpad & Context Hygiene (Mandatory)
- Set `<ISOLATION_ENV>=<empty-temp-dir>` for all tests, scripts, and app launches.
- Store all temporary artifacts (PR descriptions, reports, screenshots) inside your own isolated scratchpad directory — **never use shared `/tmp/<generic-name>` files**.
- Verify `<real-config-path>` `mtime` / SHA-256 is unchanged before reporting.
- Do not call real paid external AI/APIs (use mock/trial mode).
- Do not commit real private user fixtures.
- **Natural-Boundary Handoff (400K+ tokens)**: Do not stop mid-PR just because context grows past 200K — finish and open the PR cleanly. Only pause to write a concise handoff summary (<=3K tokens: goal, decisions, remaining work, PR/branch, paths) at a natural boundary (e.g., before a major review-revision round) when context exceeds **400K–500K tokens** or if you hit repeated regression thrashing.

## Ownership
You own the PR you open until it is clean and ready for review (green tests, no merge conflicts, clear PR description). When merging via API, always pin the approved `head SHA`. Report the PR URL, head SHA, attached visual evidence (if UI), and concise verification summary when done.
