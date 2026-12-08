# Architect + Claude Code Co-Work Skill (`cowork-skill`)

A reusable, battle-tested **reference collaboration architecture** for pairing a **low-quota Architect / Project Leader agent** (e.g., Gemini Neon / Antigravity) with a **high-quota Claude Code execution & dual-review team** (Opus medium / Sonnet high).

Designed as an adaptable reference rather than a rigid mandate: teams and specialized bots (dedicated reviewers, QA-only, infra/ops, or alternative worker pools) can adopt the relevant guardrails and declare role-specific overrides in [`templates/project-binding.md`](templates/project-binding.md) (`Explicit owner instructions > bot/team overrides > this reference`).

Designed to maximize leverage across asymmetric subscription tiers (e.g., $20 coordinator vs. $200 worker pool) while maintaining strict architectural integrity, zero-regression code quality, and ultra-intuitive UX.

## Why This Architecture Works

In real software delivery, token consumption is heavily skewed:
- **~90% of tokens** go into heavy lifting: reading large codebases, writing code and tests, running builds, fixing bugs, and driving headless browsers for QA.
- **~10% of tokens** go into high-leverage decisions: clarifying requirements, diagnosing architectural root causes, setting boundary guardrails, writing airtight specs, and making final triage calls.

By keeping the low-quota model strictly in the **Architect + Project Leader** seat and delegating implementation + dual review to **Claude Code**, you get architectural discipline without burning coordinator quota on mechanical labor.

## Quick Start (Reuse in Any Project)

1. **Install the skill** into your coordinator agent's skills directory (e.g., `~/.orca/bots/<bot>/skills/architect-claude-cowork/` or your agent's skill path) by copying `SKILL.md`, `references/`, and `templates/`.
2. **Bind your project** using [`templates/project-binding.md`](templates/project-binding.md) — fill in your `<repo>`, `<project-path>`, `<isolation-env-var>`, `<test-cmd>`, and `<start-cmd>`, and add it to your bot's `MEMORY.md` or project instructions.
3. **Start delegating**: Follow the 5-stage workflow in [`SKILL.md`](SKILL.md).

## Workflow Overview

```text
Stage 1: Design First (Opus medium -> Architect Audit -> Owner Merge)
   |
Stage 2: Guardrailed Dispatch (Item + Spec with redlines & negative tests)
   |
Stage 3: Parallel Dual Review (Frozen Head SHA, both Sonnet high)
   |---> [A] Probe-First Code / Security / Regression Review
   |---> [B] 100x Dumb-Lazy-Impatient UX Reviewer (5-Second Rule)
   |
Stage 4: Architect Triage & Convergence Loop
   |---> Consolidate & dedupe -> Return to original worker (same session)
   |---> Re-verify on new head (skip UX re-run if UI untouched & already CONVINCED)
   |---> Anti-Whack-a-Mole Guardrail after Round 2
   |
Stage 5: Owner Merge Gate -> Close Item -> Next PR / /compact
```

## Repository Layout

| Path | Purpose |
|---|---|
| [`SKILL.md`](SKILL.md) | Core operating manual loaded by the Architect / Project Leader agent |
| [`references/model-routing.md`](references/model-routing.md) | Difficulty-based Claude Code model routing (Opus / Sonnet / Fable gate) |
| [`references/review-gates.md`](references/review-gates.md) | Dual review rubric, Probe-First review, 5-Second UX rule, convergence guardrails |
| [`references/safety-isolation.md`](references/safety-isolation.md) | Config isolation, process/port safety, mock-only QA, data privacy |
| [`references/hardware-and-media-ops.md`](references/hardware-and-media-ops.md) | Scarce hardware/GPU leases, shadow-metric retries, multimedia verification, Windows/disk hygiene |
| [`references/operations-and-hygiene.md`](references/operations-and-hygiene.md) | First-principles evaluation, explicit owner decision gates, zero-idle tracking, cross-repo contracts, natural-boundary handoff (400K+) & review/merge hygiene |
| [`templates/project-binding.md`](templates/project-binding.md) | Drop-in project configuration template for reusing this skill in any repo |
| [`templates/spec-template.md`](templates/spec-template.md) | Implementation dispatch spec template with redlines & negative tests |
| [`templates/code-review-spec.md`](templates/code-review-spec.md) | Probe-First code, security & regression review spec template |
| [`templates/ux-reviewer-spec.md`](templates/ux-reviewer-spec.md) | 100x dumb/lazy/impatient UX reviewer spec template |

## Key Optimizations (Learned from Production Runs)

1. **Anti-Whack-a-Mole Convergence Guardrail**: If a module cycles past 2 review rounds with regressions from ad-hoc patches, stop patching—switch to a structural fix or require the reviewer to validate a minimal scratch diff against the full test suite, and forbid the worker from adding unrequested side-rules.
2. **100x Dumb + Lazy + Impatient UX Reviewer & "System-Guesses-Next"**: Upgraded from polite QA checklists to a strict **5-Second Rule**—if the user has to guess "what is this?" or "what do I click next?" for more than 5 seconds, it is an automatic Sev-3 rejection.
3. **Probe-First Code Review**: Reviewers do not just eyeball diffs; they run isolated multi-turn / round-trip / state-matrix probes to catch compounding bugs unit tests miss.
4. **Backend-Only Fast-Track Re-Verification**: Once the UX reviewer gives `CONVINCED`, subsequent backend-only / pure-logic fixes only re-run the code reviewer.
5. **Strict Config & Process Isolation**: Every test and QA run must use an isolated temporary config directory (verified via `mtime`/SHA-256 before & after), non-standard ports (`9400–9899`), and PID-tracked process teardown.
6. **Scarce Hardware, Shadow-Metric & Multimedia Ops**: For local GPU and multimedia pipelines, enforce short per-job resource leases, calibrate new quality checks as shadow telemetry before making them blocking retries, pre-screen visual/audio comparisons before owner review, and clean staged lossless intermediates in `finally` blocks. See [`references/hardware-and-media-ops.md`](references/hardware-and-media-ops.md).
7. **First-Principles Evaluation & Explicit Owner Decision Gates**: Challenge feature/architecture necessity with 3 concrete options + visual prototypes before coding, and raise every owner decision as a `Needs You` item or structured prompt (never buried in chat prose).
8. **Zero-Idle Throughput, Cross-Repo Discipline & Lifecycle Hygiene**: Proactively hunt unassigned CI reds and parity gaps, keep workers productive when PRs wait on external review, split cross-repo issues without duplicating backend logic in UI, hand off workers at natural boundaries (400K–500K high-watermark or Round 2+ thrashing instead of mid-PR 200K hard stops) with per-worker scratchpads, pin approved `head SHA` on merges, and detect reviewer-vs-author turns accurately. See [`references/operations-and-hygiene.md`](references/operations-and-hygiene.md).

## License

MIT
