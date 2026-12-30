# Task: <Short PR Title>

<!-- Coordinator: this spec is the worker's entire starting context. Delete every line and section marked [if ...] that does not apply, and remove this comment. The worker must be able to act on the spec alone. -->

## Background & Design Basis
- Goal and why it matters: `<the problem, who hits it, what "done" looks like>`.
- **Observed facts** (what was actually seen, with where to check it): `<symptom, repro steps, logs, failing case, measurements>`.
- [if it saves the worker real search effort — otherwise delete] **Coordinator hypotheses — unverified**: `<suspected cause or suggested fix, and what it is based on>`. These are leads, not requirements, and may be wrong. Check them against the observed facts and your own investigation before acting on them; if the evidence points elsewhere, follow the evidence and say so.
- Branch from latest `origin/main` (`git fetch origin` first).
- Design / context references: `<docs/design/... or prior PRs>`.
- [if the work is split into layers] Dependency layer: `<layer>`; upstream locked at `<PR or SHA>`. If you find the upstream contract must change, stop and report instead of working around it.
- [if UI changes] Core UX principle: **"System-Guesses-Next"** — surface the clearest next action automatically; avoid jargon and menu-hunting.

## Scope & Deliverables
1. **<Workstream 1>**: `<concrete behavior, files, data contract>`
2. **<Workstream 2>**: `<concrete behavior, files, data contract>`

## Explicit Non-Goals (Do Not Touch)
- `<out-of-scope item 1>`
- `<out-of-scope item 2>`

## Architect Redlines (Must Enforce)
- **First-Principles Scope**: Solve the root cause with a general mechanism; do not invent unrequested screens, tabs, or side-rules, and do not special-case the test samples.
- **Self-Evidence**: Code, UI, and the PR description must be understandable and checkable by a reader who has not seen this spec — intent visible in names and structure, what was run and not run stated plainly.
- [if frontend + backend repos] **Cross-Repo Boundary**: Never duplicate backend business/calculation formulas in the frontend; consume declared API contracts (or `dry_run` endpoints).
- **Boundary / Edge Case 1**: `<e.g., do not misclassify mid-body blocks; add negative tests>`
- **Concurrency / Data Safety**: `<e.g., atomic writes, project lock, optimistic version check / baseHash, flush before navigation>`
- **Backward Compatibility**: `<e.g., existing files/schemas load without destructive migration; backup before overwrite>`

## Mandatory Tests & Verification
1. **Evidence Over Claims**: Run the repo's `verify` command/skill (plus `<typecheck>`, `<test>`, `<build>`) — all must exit 0 and report concrete execution evidence.
2. **High-Signal Test Coverage**:
   - Unit & integration tests covering happy paths + all redline negative cases + round-trip consistency.
   - **Property-Based / Invariant tests** (if touching pure math, parsers, quotas, or state machines): `<applicable / N/A>`.
   - **Differential tests** (if migrating, refactoring, or running old-vs-new cutovers): `<applicable / N/A>`.
3. **Anti-Tamper Rule**: Do **not** weaken/delete existing assertions, skip tests, or loosen CI/lint thresholds to pass. If a verification gate itself needs adjustment, stop and report so it can be handled in a separate `ci:`/`test:` PR.
4. [if UI changes] Run isolated headless browser verification at desktop (`1366x768` / `1440x900`) and mobile (`390x844`, no horizontal overflow), and **attach before/after screenshots directly to the PR/report**.
5. [if the output is judged by eye, ear, or feel] **Blind Gate**: compare against `<current best>` on 2–4 key samples `<slices>` in both `A|B` and `B|A` order with neutral labels, before any full run. Any critical slice below `<threshold>` fails, whatever the average.
6. [if heavy compute] **Light-to-Heavy**: math printout -> cheap full preview -> blind check on key samples -> tiny-slice dry run -> full run. Do not start a stage until the previous one passes; run heavy commands only through `<runner with lease and timeout>`.
7. [if adding or changing an automated check] **Injected Fault**: show the check failing on one injected fault, then passing once it is removed.
8. [if claiming a performance gain] Report it next to an empty-switch control, with A and B run concurrently or interleaved on the same host.

## Isolation, Scratchpad & Context Hygiene (Mandatory)
- Set `<ISOLATION_ENV>=<empty-temp-dir>` for all tests, scripts, and app launches.
- Store all temporary artifacts (PR descriptions, reports, screenshots) inside your own isolated scratchpad directory — **never use shared `/tmp/<generic-name>` files**.
- Verify `<real-config-path>` `mtime` / SHA-256 is unchanged before reporting.
- Do not call real paid external AI/APIs (use mock/trial mode).
- Do not commit real private user fixtures.
- **Natural-Boundary Handoff (400K+ tokens)**: Do not stop mid-PR just because context grows past 200K — finish and open the PR cleanly. Only pause to write a concise handoff summary (<=3K tokens: goal, decisions, remaining work, PR/branch, paths) at a natural boundary (e.g., before a major review-revision round) when context exceeds **400K–500K tokens** or if you hit repeated regression thrashing.

## Ownership & PR/MR Description Contract
You own the PR/MR you open until it is clean and ready for review (green tests, no merge conflicts, clear description).
- **Mandatory 3-Section PR/MR Description** (for fast Pre-Review / Supervisor Gate verification without reading every line):
  1. **Goal Summary**: What problem this PR solves and which issue/acceptance criteria it satisfies.
  2. **Non-Goals**: What is explicitly out of scope and untouched.
  3. **Verification Checklist**: Executed commands, test results (including negative/invariant/differential tests where applicable), and attached UI screenshots (if UI changed).
- [if the spec listed hypotheses] **Hypothesis Verdict**: For each one, report `confirmed` / `refuted` / `not checked` with the evidence. If you disagree with anything the spec told you to do, say it in the report (or stop and ask) — never comply silently with an instruction you believe is wrong.
- **Pre-Review Self-Check (No-Diff Check)**: Before requesting review, confirm CI is green, UI screenshots are attached (if applicable), and all 3 description sections above are present.
- **Supervisor Gate Rejection Loop**: If rejected by a Pre-Review Supervisor Gate, fix the cited evidence gaps and resubmit; if rejected twice without convergence, escalate to the Coordinator/Owner.
- When merging via API, always pin the approved `head SHA`. Report the PR URL, head SHA, attached visual evidence (if UI), and concise verification summary when done.
- **1-Line Look-Back (always)**: End the report with one sentence: what took the most time or was done twice, why, and what changes so it does not repeat.
