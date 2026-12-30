# Architect + Claude Code Co-Work Skill (`cowork-skill`)

A reusable, battle-tested **reference collaboration architecture** for pairing a **low-quota Architect / Project Leader agent** (e.g., Gemini Neon / Antigravity) with a **high-quota Claude Code execution & dual-review team** (Opus / Sonnet, routed by difficulty and effort).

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
Stage 1: Design First (Opus high -> Architect Audit -> Owner Merge)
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

## Verification Architecture (Evidence-First & Tamper-Proof)

When AI agents write the majority of the code, reading every line of diff by hand does not scale—**verification becomes the core engine of software delivery**. The human's role shifts from manually inspecting every line to **defining "done" upfront and auditing executed proof**.

This skill enforces a **4-layer verification architecture** so agents prove their work by running it and can never game their own tests:

```text
  PR / Code Change
        |
        v
+-----------------------------------------------------------------------+
| Layer 1: Evidence-First Execution & High-Signal Tests                 |
|  - Run repo-local `verify` contract (boot app, run tests, capture     |
|    concrete output / desktop+mobile screenshots)                      |
|  - Invest in the 3 test types AI cannot easily fake:                  |
|      [1] E2E Workflows   [2] Property Invariants   [3] Differential   |
+-----------------------------------------------------------------------+
        |
        v
+-----------------------------------------------------------------------+
| Layer 2: Anti-Tamper Guard ("Do Not Modify Your Own Exam")            |
|  - Feature / bugfix PRs are FORBIDDEN from deleting assertions,       |
|    adding `.skip` / `allow_failure`, or loosening CI/lint gates       |
|  - Legitimate gate updates must be isolated in a separate `ci:` PR    |
|    with positive + negative tests proving strictness stays intact     |
+-----------------------------------------------------------------------+
        |
        v
+-----------------------------------------------------------------------+
| Layer 3: Diff-Triggered Checklists & Observe-Mode Rollout             |
|  - Route only the 3–10 reliability checks matching touched paths      |
|    (e.g., migrations, auth, CI config, UI layout)                     |
|  - Roll out new gates in Observe Mode first (log, don't block) until  |
|    false positives are calibrated; ratchet escaped bugs into rules    |
+-----------------------------------------------------------------------+
        |
        v
+-----------------------------------------------------------------------+
| Layer 4: Bounded Self-Healing & Three-Strikes Escalation              |
|  - AI retries fix -> verify automatically across rounds               |
|  - Round 2 regression -> pause ad-hoc patching (structural fix)       |
|  - 3 consecutive failures -> STOP & escalate to Coordinator / Owner   |
+-----------------------------------------------------------------------+
```

### Choosing the Right High-Signal Test

Instead of writing redundant shallow unit tests, pick the test type that matches the risk of the change:

| Test Type | What It Catches | When to Require It | Plain-English Example |
|---|---|---|---|
| **End-to-End (E2E)** | Broken wiring hidden behind mocked unit tests | Any user-facing flow or cross-service feature | Boot the real app, submit a form, verify the resulting state & screenshot |
| **Property-Based (Invariants)** | Edge cases AI didn't think of in hand-written examples | Pure math, parsers, quotas, schedulers, state machines | Throw 1,000 random inputs at a quota allocator; assert total allocated never exceeds capacity |
| **Differential (Old vs. New)** | Silent behavior drift during refactors or migrations | Rewrites, API migrations, old-vs-new UI cutovers | Send identical inputs to legacy and new versions; diff outputs and classify every delta |

### Why Each Guardrail Matters

- **Exam Integrity (Anti-Tamper)**: An agent optimizing for "make CI green" can accidentally weaken assertions or skip failing checks. Separating product PRs from `ci:`/`test:` rule PRs (and making Code Review flag any unapproved weakening as `Important`) closes this loophole.
- **Focused Signal (Diff-Triggered Checklists)**: Dumping 40 generic checklist items into every review dilutes reviewer attention. Scoping checks to the diff's touched paths keeps signal high and cost low.
- **Safe Gate Evolution (Observe Mode -> Enforced)**: Turning on a strict new check overnight creates false-positive noise and workflow friction. Running it in observe-only mode first lets you tune accuracy before making it blocking.
- **Escaping Infinite Loops (Three Strikes)**: Automated retry loops handle routine fixes without bothering humans, while capping retries at 3 consecutive failures prevents burning tokens on a flawed approach.

*Detailed rules and prompt templates live in [`references/review-gates.md`](references/review-gates.md), [`templates/spec-template.md`](templates/spec-template.md), and [`templates/code-review-spec.md`](templates/code-review-spec.md).*

## Repository Layout

| Path | Purpose |
|---|---|
| [`SKILL.md`](SKILL.md) | Core operating manual loaded by the Architect / Project Leader agent |
| [`references/model-routing.md`](references/model-routing.md) | Difficulty-based model routing, effort tiers (`medium` / `high` / `xhigh`), owner-gated escalation, and the frontier-builds-tools / cheap-models-run-production split |
| [`references/review-gates.md`](references/review-gates.md) | Dual review rubric, Probe-First review, 5-Second UX rule, high-signal verification hierarchy, anti-tamper guard, observe-mode rollout, injected-fault tests for checks, blind A/B protocol, Both-Up critic-first loop, 5-check pre-flight & three-strikes escalation |
| [`references/safety-isolation.md`](references/safety-isolation.md) | Config isolation, process/port safety, mock-only QA, data privacy, fences that do not rely on environment variables |
| [`references/hardware-and-media-ops.md`](references/hardware-and-media-ops.md) | Scarce hardware/GPU leases, shadow-metric retries, multimedia verification, Windows/disk hygiene, light-to-heavy funnel, noise-floor timing, code-enforced leases, watchdogs & zero-token patrols |
| [`references/operations-and-hygiene.md`](references/operations-and-hygiene.md) | First-principles evaluation, explicit owner decision gates, zero-idle tracking with a dependency layer lock, cross-repo contracts, source & license audit, unified configs, compounding knowledge loop, natural-boundary handoff (400K+) & review/merge hygiene |
| [`references/controlled-rsi-architecture.md`](references/controlled-rsi-architecture.md) | Opt-in red/blue recursive self-improvement loop: role isolation, inner/outer loops, anti-reward-hacking rules (incl. proxy-data scale checks, total-concurrency formula, per-PR measurable progress, author pre-PR self-checks), human gates & a single-team variant |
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
9. **Context Routing, Item as Blackboard & Trimmed Specs**: Treat context, not headcount, as the unit of division — route new work to the worker whose context is most relevant (resume / fork / new), let agents read the item, PR, and report files directly instead of relaying through the coordinator, and strip every spec section the task does not need. Motivated by [Why We Need Multi-Agents?](https://youngy620.github.io/blog/why-multi-agents); a working hypothesis until review-round counts confirm it.
10. **First Principles & Self-Evidence on Every Task**: Reason from the real goal in planning, dispatch, implementation, verification, and reporting; and make every artifact that crosses a context boundary understandable and checkable by a reader with none of the conversation behind it.
11. **Blind A/B for Perceptual Work**: Metrics can pass 100% while people reject the result. UI polish, copy, and media are compared by fresh judges in both `A|B` and `B|A` order under neutral labels, one broken slice vetoes a good average, and 2–4 key samples are judged before any heavy run. See [`references/review-gates.md`](references/review-gates.md#blind-ab-protocol-for-perceptual-deliverables).
12. **Both-Up, Critic First & 5-Check Pre-Flight**: When a person catches what the checks missed, upgrade the check first, prove it catches the old failure, then fix the implementation and its neighbors. The coordinator inspects the real output on 5 checks before the owner sees it. See [`references/review-gates.md`](references/review-gates.md#both-up-loop-upgrade-the-critic-first).
13. **Trust Nothing Untested, Including the Tests**: Every new check must first fail on an injected fault, and every external tool or model is read at the source, license included, before it is downloaded or recommended.
14. **Dependency Layer Lock**: Zero-idle applies within a layer (foundation -> consumers -> packaging). Downstream work waits until upstream locks, which avoids 2x–3x cross-layer rework. See [`references/operations-and-hygiene.md`](references/operations-and-hygiene.md) §3.
15. **Effort Tiers & Frontier-Built Tools**: `medium` for mechanical chores, `high` for real engineering, `xhigh` only for stuck root causes with owner approval. Frontier models write parameterized scripts and checks; cheap or local models run them at volume behind fences they cannot edit. See [`references/model-routing.md`](references/model-routing.md).
16. **Light-to-Heavy Funnel & Code-Enforced Limits**: Climb from a math printout to a full heavy run one cheap stage at a time, measure gains against an empty switch, and put leases, timeouts, and health patrols in scripts that cost no tokens when all is well. See [`references/hardware-and-media-ops.md`](references/hardware-and-media-ops.md) §6–§7.
17. **Compounding Knowledge Loop**: A 1-line look-back closes every task, a waste pattern seen twice is mended at its root, and proven techniques land as skills within 24 hours under a strict 10-line cap for always-loaded text. See [`references/operations-and-hygiene.md`](references/operations-and-hygiene.md) §9.

## License

MIT
