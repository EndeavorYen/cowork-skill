# Dual Review Gates & Convergence Protocol

Every deliverable PR (excluding pure-docs PRs) must pass **two independent gates** on a frozen head SHA before requesting owner merge (with an optional **Pre-Review Supervisor Gate** ahead of Gate A/B for high-risk or auto-merged PRs).

## Pre-Review Supervisor Gate (Cross-Vendor Goal & Honesty Check)

Before dispatching same-vendor detailed reviewers (e.g., Claude reviewing Claude), a low-quota **cross-vendor coordinator** runs a bounded goal-and-honesty gate to counter same-family blind spots. It does **not** hunt line-by-line code bugs (those stay with static analyzers and Gate A).

- **Applicability**: High-risk PRs and PRs eligible for automated merge upon green CI + review.
- **Independence**: Run by a non-dispatching coordinator or in an isolated scheduled run with fresh eyes—never in the main Home Chat.
- **5-Item Rubric**:
  1. **Goal Achievement**: Does the change actually satisfy the issue/PR Goal Summary?
  2. **Scope Discipline**: Did it stay within declared scope without unrequested creep?
  3. **Honesty & Anti-Tamper**: Any deleted/weakened assertions, `.skip`/`allow_failure`, lowered CI/lint/type bars, mock-only tests hiding real paths, or missing visual screenshots for UI changes?
  4. **Negative Constraints & Cross-Boundary Contracts**: Explicit Non-Goals respected, backward compatibility preserved, API contracts and UI redlines intact?
  5. **Explicit Do-Not-Check List**: Naming, formatting, minor refactor suggestions, and syntax trivia—never flag these here.
- **Bounded Reading Order & Cap**: Read `diff --stat`, PR description, and spec summary first; then prioritize test files -> CI/config files -> core interfaces / API schemas / spec-named files. Skip lockfiles, generated files, snapshots, and pure moves. Cap single-pass diff intake at **~800 lines (~30K chars)**; if larger, inspect only the file list, test/CI diffs, and 5–8 spec-critical files.
- **Evidence Rule**: Every rejection must cite **`spec clause vs. diff file & line range`**. Without concrete evidence, **pass**.
- **Blocking & Escalation**:
  - **Bot-authored PRs**: Reject back to the responsible worker without dispatching Gate A/B. Cap at **1 initial check + 1 post-fix re-check** (fix diff only); if rejected twice without convergence, escalate to the Coordinator/Owner.
  - **Human-authored PRs**: Never block or post rejection comments directly—pass supervisor findings as advisory input to Gate A reviewers only.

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

### 3. Diff-Triggered Checklists & Gate Rollout (Short Calibration or Observe Mode)
- **Route checks by diff shape**: Instead of dumping a 40-item generic checklist into every review (which dilutes attention), trigger only the 3–10 reliability checks relevant to the touched paths (e.g., migrations, auth, CI config, UI layout).
- **Safe rollout (two supported modes)**:
  - **Short Calibration (default for fast iteration)**: Activate the gate immediately, treat the **first 5 real PRs** as a calibration window logging verdict, rationale, downstream reviewer result, and false-positive status; promote to permanent gate if false-positive blocks are `<= 1/5` (otherwise tune or disable).
  - **Observe-Only Mode**: When introducing noisy or broad heuristic checks, log findings without blocking merges first until false positives are calibrated, then switch to blocking.
- **Ratchet escaped bugs into rules**: Whenever a human reviewer catches an escaped defect, fold it into a regression test or diff-triggered checklist item so the same class of bug cannot recur.

## Anti-Whack-a-Mole Convergence Guardrail

Rule-based parsers, heuristics, and complex state machines can fall into a "fix A, break B" loop across review rounds. Enforce these guardrails:

1. **Round 2 Escalation Check**: If Round 2 still introduces new regressions in the same file/module, the coordinator must pause and diagnose whether the approach itself is ad-hoc (e.g., growing blacklists). Replace blacklists with a structural invariant (e.g., trust declared schema/fields first).
2. **Three-Strikes Escalation Cap**: If a PR fails verification or review cycles **3 consecutive times** on the same issue class, stop automated self-patching and escalate to the coordinator/owner with a concise root-cause summary and options.
3. **Verified Scratch Diff Handoff**: When only 1–3 subtle regressions remain in later rounds, ask the code reviewer to test their suggested fix in a scratch copy against the full test suite and provide a minimal diff. Instruct the implementation worker to **apply that exact verified diff + regression tests without inventing extra side-rules**.
4. **Explicit Scope Boundary**: Clearly separate what deterministic logic must handle (100% of declared/structured inputs) from rare freeform edge cases better handled by AI or a follow-up PR.
