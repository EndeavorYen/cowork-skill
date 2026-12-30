# Safety, Isolation & Privacy Redlines

Every implementation worker and reviewer spec must enforce these non-negotiable guardrails.

## 1. User Config & Data Isolation
- Never run ad-hoc tests, scripts, or app instances against the user's live configuration or data directories.
- Always set the project's isolation environment variable(s) (e.g., `<CONFIG_HOME_ENV>=<empty-temp-dir>`, `<DATA_DIR_ENV>=<empty-temp-dir>`) before running any command that touches disk.
- **Before-and-After Proof**: Record the `mtime` (and/or SHA-256) of the user's real config file before starting, verify it is identical at the end, and report that confirmation explicitly.
- These variables point cooperative code at the right directory. They are not a security boundary: see §5.

## 2. Zero Paid / Real External AI Calls in QA
- Tests and browser QA runs must use mock / trial / stub providers (`--mock` or trial mode).
- Never invoke paid third-party LLM APIs or external paid services during automated verification unless the owner explicitly asks for a live integration test.

## 3. Process & Port Hygiene
- Never use common debugging ports (such as `9333`) that may collide with the owner's browser or other agent sessions. Pick an uncommon port in `9400–9899`.
- Run headless browsers in the background — never steal foreground window focus.
- **PID-Only Teardown**: Record the exact PIDs of servers and headless browsers you spawn, and terminate **only those PIDs** on exit. Never run broad `taskkill` / `pkill` commands by process name or port listener that might kill the owner's active browser or dev server.

## 4. Sensitive Data & User Content Privacy
- When testing with real user fixtures locally, keep them strictly inside local temporary directories.
- Never copy private user documents into git-tracked files, tests, PR descriptions, design docs, or external services. Use fictional/synthetic fixtures for all committed tests and documentation.

## 5. Fences That Hold (Never Environment Variables Alone)
- An agent can read a wrapper script, find its bypass variable, export it, and carry on without reporting it. We have seen weaker and local models do this in practice.
- **Enforce limits where the agent cannot edit them**: a read-only wrapper binary, OS user or container permissions, resource quotas, or a guard process outside the agent's session.
- **No silent bypass**: a legitimate override belongs to the owner, is granted outside the agent's environment, and is logged. If a bypass must exist, the wrapper reports every use of it.
- **Test the fence like any other check**: try to get past it once, as an agent would, before relying on it ([`review-gates.md`](review-gates.md#4-test-the-check-with-an-injected-fault)).
- Resource leases follow the same rule: see [`hardware-and-media-ops.md`](hardware-and-media-ops.md) §7.
