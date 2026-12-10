# Dual Review Gates & Convergence Protocol

Every deliverable PR (excluding pure-docs PRs) must pass **two independent gates** on a frozen head SHA before requesting owner merge.

## Gate A — Probe-First Code, Security & Regression Review (Sonnet high)

- **Read-only**: Checked out at exact frozen `headRefOid`; never modifies repo files or commits.
- **Probe-First**: Unit tests often miss compounding multi-step bugs. Reviewers must write and run isolated scratch probes for:
  - Round-trip serialization (`export -> import -> export`)
  - Multi-step / multi-turn state accumulation (e.g., repeating an action 4+ times)
  - Concurrency / stale-write / double-click / failure-mid-save paths
  - Input abuse (ReDoS long whitespace, malformed payloads, prototype keys like `__proto__`/`constructor`, binary-as-text)
- **Severity Rubric**:
  - `Important` (blocking): Data loss, silent corruption, wrong validation/rewrite, security/concurrency hole, ReDoS, broken migration, regression of existing flows.
  - `Minor` (non-blocking): Code style, rare edge cases, copy tweaks, acceptable trade-offs.
- **Pass Condition**: **0 `Important`**.

## Gate B — 100x Dumb + Lazy + Impatient UX Reviewer (Sonnet high)

Evaluates the real rendered app (desktop + mobile, e.g., `1366x768` and `390x844`) with zero prior knowledge and zero tolerance for friction.

- **Core Principle — "System-Guesses-Next"**: The system must proactively present the single most likely next action for the user's current context, rather than dumping buttons/tabs and making the user guess what to click or what terms mean.
- **The 5-Second Rule**: If a screen does not make the next step unmistakable within **5 seconds**, or requires hunting through menus (`...`) / reading >1 line of explanation / guessing jargon, mark it **Sev-3** immediately.
- **No Being Smart**: The reviewer is forbidden from reading source code/docs to understand the UI, forbidden from making excuses for hard-to-find controls, and must capture screenshots of every friction point.
- **Scope Discipline**:
  - Block on: Any **Sev-3** in PR scope, or any clear **Sev-2** in PR scope.
  - Do NOT block on: Pre-existing global jargon/debt outside this PR's scope — record those honestly in a separate "Out-of-Scope" section so the coordinator can schedule a dedicated cleanup PR.
- **Pass Condition**: Explicit first-line verdict **`CONVINCED`** (0 Sev-3, 0 in-scope Sev-2).

## Fast-Track Re-Verification Rule

If Gate B (UX Reviewer) has already issued **`CONVINCED`**, and a subsequent fix round touches **only backend/pure-logic code** with zero UI layout/interaction changes:
- Re-run **Gate A (Code Reviewer) only**.
- Do not waste time or quota re-running headless browser QA when UI did not change.

## High-Signal Verification Hierarchy & Anti-Tamper Guardrails

An agent claiming "I tested it" is not evidence; verification means actually running the code and producing verifiable artifacts (command output, screenshots, diff reports).

### 1. The Three High-Signal Test Types (Prioritize Over Trivial Unit Tests)
- **End-to-End (E2E) Tests**: Exercise real user-facing workflows end-to-end so broken wiring cannot hide behind mocked unit tests.
- **Property-Based / Invariant Tests**: For pure calculations, parsers, schedulers, quotas, and state machines, use randomized property testing (e.g., `fast-check`, `Hypothesis`, `proptest`) to verify invariants that must never break across edge inputs.
- **Differential Tests**: For migrations, refactors, or old-vs-new system cutovers, run identical inputs through both the legacy and new implementations and diff the outputs; every discrepancy must be classified as either an intentional fix or a regression.

### 2. Anti-Tamper Guard (No Modifying Your Own Exam)
- **Separate code changes from verification rule changes**: Feature and bugfix PRs are **forbidden** from weakening or deleting existing test assertions, adding `.skip` / `allow_failure: true`, loosening lint/CI thresholds, or altering acceptance rubrics just to make red checks pass.
- **Legitimate rule updates require a dedicated PR**: When a verification rule or CI gate genuinely needs adjustment (e.g., excluding legacy history commits on release merges), isolate that change in a dedicated `ci:` or `test:` PR with both positive and negative tests proving strict enforcement remains intact for normal PRs.
- **Repo-local `verify` contract**: Projects should expose a clear repo-local `verify` command or skill defining how to boot, test, and capture evidence so every fresh worker runs the same bar without guessing.

### 3. Diff-Triggered Checklists & Observe-Mode Rollout
- **Route checks by diff shape**: Instead of dumping a 40-item generic checklist into every review (which dilutes attention), trigger only the 3–10 reliability checks relevant to the touched paths (e.g., migrations, auth, CI config, UI layout).
- **Observe mode before blocking**: Roll out any new automated gate in **observe-only mode** first (log findings without blocking merges) to calibrate false positives before enforcing it as a blocker.
- **Ratchet escaped bugs into rules**: Whenever a human reviewer catches an escaped defect, fold it into a regression test or diff-triggered checklist item so the same class of bug cannot recur.

## Anti-Whack-a-Mole Convergence Guardrail

Rule-based parsers, heuristics, and complex state machines can fall into a "fix A, break B" loop across review rounds. Enforce these guardrails:

1. **Round 2 Escalation Check**: If Round 2 still introduces new regressions in the same file/module, the coordinator must pause and diagnose whether the approach itself is ad-hoc (e.g., growing blacklists). Replace blacklists with a structural invariant (e.g., trust declared schema/fields first).
2. **Three-Strikes Escalation Cap**: If a PR fails verification or review cycles **3 consecutive times** on the same issue class, stop automated self-patching and escalate to the coordinator/owner with a concise root-cause summary and options.
3. **Verified Scratch Diff Handoff**: When only 1–3 subtle regressions remain in later rounds, ask the code reviewer to test their suggested fix in a scratch copy against the full test suite and provide a minimal diff. Instruct the implementation worker to **apply that exact verified diff + regression tests without inventing extra side-rules**.
4. **Explicit Scope Boundary**: Clearly separate what deterministic logic must handle (100% of declared/structured inputs) from rare freeform edge cases better handled by AI or a follow-up PR.
