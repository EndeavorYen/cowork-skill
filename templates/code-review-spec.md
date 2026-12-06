# Task: Probe-First Code, Security & Regression Review — PR #<N>

## Target (Frozen Head)
- Repo: `<owner/repo>`
- PR: `#<N>` (branch `<branch-name>`)
- Frozen Head SHA: `<full-40-char-sha>`
- Run `git fetch origin && git checkout <full-40-char-sha>`. **Read-only review: do not modify repo files, commit, or push.**

## Review Checklist (Code Reading + Isolated Scratch Probes)
1. **Data Integrity & Round-Trips**: Test multi-step and round-trip flows (`save -> load -> edit -> save`, repeated 4+ times) with scratch probe scripts.
2. **Boundary & Negative Cases**: Verify `<PR-specific redlines>`, malformed/adversarial inputs, prototype keys (`__proto__`/`constructor`), ReDoS on long whitespace/input, and empty/null states.
3. **Concurrency, Atomicity & Security**: Verify locks, atomic file writes, optimistic concurrency checks (`baseHash`/version), double-click / re-entrancy guards, host/header auth, and no unintended write exposure in agent/MCP tools.
4. **Backward Compatibility & Regressions**: Verify existing features and tests pass with zero regression.
5. **Test Suite**: Run `<typecheck>` and `<test>` in an isolated temp environment.

## Isolation & Safety (Mandatory)
- Always set `<ISOLATION_ENV>=<empty-temp-dir>`.
- Do not call real paid AI/APIs (use mock/trial mode).
- Verify `<real-config-path>` `mtime` is unchanged before finishing.

## Report Format
- **Important (Blocking)**: Data loss, corruption, wrong validation/rewrite, security/concurrency bug, ReDoS, broken migration, regression. Include file path, line numbers, concrete reproduction, and suggested fix.
- **Minor (Non-Blocking)**: Style, rare edge cases, copy tweaks.
- **Final Verdict**: Explicit `PASS (0 Important)` or `FAIL (<k> Important)` for frozen head `<short-sha>`.
