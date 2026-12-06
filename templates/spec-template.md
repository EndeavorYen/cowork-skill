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
- **Boundary / Edge Case 1**: `<e.g., do not misclassify mid-body blocks; add negative tests>`
- **Concurrency / Data Safety**: `<e.g., atomic writes, project lock, optimistic version check / baseHash, flush before navigation>`
- **Backward Compatibility**: `<e.g., existing files/schemas load without destructive migration; backup before overwrite>`

## Mandatory Tests & Verification
1. Unit & integration tests covering happy paths + all redline negative cases + round-trip consistency.
2. Run `<typecheck>`, `<test>`, `<build>` — all must exit 0.
3. If UI changed: run isolated headless browser verification at desktop (`1366x768`) and mobile (`390x844`, no horizontal overflow).

## Isolation & Safety (Mandatory)
- Set `<ISOLATION_ENV>=<empty-temp-dir>` for all tests, scripts, and app launches.
- Verify `<real-config-path>` `mtime` / SHA-256 is unchanged before reporting.
- Do not call real paid external AI/APIs (use mock/trial mode).
- Do not commit real private user fixtures.

## Ownership
You own the PR you open until it is clean and ready for review (green tests, no merge conflicts, clear PR description). Report the PR URL, head SHA, and concise verification summary when done.
