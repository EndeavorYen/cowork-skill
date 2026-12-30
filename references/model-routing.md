# Model Routing & Quota Leverage Policy

Match Claude Code model and effort to task difficulty so you get reliability where it matters without burning Opus quota on routine work.

## Tier Matrix

| Tier | CLI Flags | When to Use |
|---|---|---|
| **Mechanical** | `--agent claude --model sonnet --effort medium` | Purely mechanical chores: small conflict resolution, docs- or skills-only merges, formatting, renames. If it needs a judgment call, it is not mechanical. |
| **Standard** | `--agent claude --model sonnet --effort high` | Standard feature implementation, UI polish, adding tests, Probe-First code/security review, 100x UX review, follow-up PRs on an already-settled data model. |
| **Hard** | `--agent claude --model opus --effort high` | System/architecture design documents, difficult debugging, parsers & compilers, state/data migrations, core validation engines, complex multi-file UX/state refactors with high regression risk. Also used to retry if Sonnet fails repeatedly. |
| **Escalation** | `--agent claude --model opus --effort xhigh`, or `--agent claude --model fable --effort high` | Only when Opus high fails repeatedly on a deeply stuck root cause. **Hard Gate: Must ask the owner and receive explicit approval before dispatching.** |

`opus`, `sonnet`, and `fable` are Claude Code aliases for the latest model of each family, so this table does not go stale. When a run must be reproducible, pin the full model ID in the project binding.

## Effort Tiering

Effort multiplies the cost of every turn, so set it by the kind of work, not by how important the task feels:

- **`medium`**: mechanical chores only.
- **`high`**: the default for architecture, implementation, debugging, and review.
- **`xhigh`**: a root cause that stayed stuck after repeated `high` attempts, and only as an approved escalation. Return to `high` once the cause is known; writing the fix rarely needs it.
- **`max`**: almost never. A problem that survives `xhigh` usually needs better evidence or a different method, not more thinking.

Before escalating, check what the failed attempts lacked. A missing reproduction, log, or spec detail is cheaper to supply than a stronger model.

## Frontier Builds Tools, Cheap Models Run Production

Small and local models do poorly at open-ended creation and at judging their own visual output. Given a parameterized script and a deterministic check, they come close to frontier quality at a fraction of the cost. Split repeated production work accordingly:

- **Frontier models** do the R&D once: find the method, then write the CLI script, its parameter ranges, the checks, and the skill that explains them.
- **Cheap or local models** run that script at volume: choose parameters within the allowed ranges, run the checks, and report. They do not edit the script or the checks, and they do not judge perceptual quality.
- **Return to the frontier tier** when a check fails twice for the same reason or the input falls outside the parameter ranges. Improve the tool there, not the prompt.
- **Prove the handoff first**: run 2–4 cases through the cheap model and compare them with frontier output before moving volume over.
- **Fence it in code**: weaker models work around limits they can read and edit. See [`safety-isolation.md`](safety-isolation.md) §5.

## Coordinator Quota Conservation Rules

1. **Front-load quality in the spec**: Spending 200 coordinator tokens writing clear redlines and negative test cases saves 50,000+ worker tokens and 3 review rounds.
2. **Reuse worker sessions across normal PR completion; hand off at natural boundaries (400K+ tokens)**: Send fix lists back to the original implementation worker (via follow-up/reopen) and re-checks back to the original reviewers. Do not hard-interrupt a worker mid-PR at a low token cap; only require a <=3K-token handoff summary and spawn a fresh worker at a natural boundary (e.g., a new revision round) once context exceeds **400K–500K tokens** or when Round 2+ regression thrashing appears.
3. **Never swallow giant diffs as coordinator**: Let the Sonnet high code reviewer read every line and run probes; you read the structured report and only spot-check high-risk lines when making an architectural call.
4. **Compact after milestones**: After merging a multi-PR batch, recommend `/compact` or a fresh chat so coordinator context does not grow unbounded.
5. **Quota / account-switch cutoff**: After rotating accounts or resetting quotas, always evaluate stalled workers against an explicit `--cutoff <ISO8601 with timezone>` timestamp; restart pre-cutoff workers on the new pool instead of reporting a false pool-wide quota exhaustion.
