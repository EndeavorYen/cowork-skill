# Model Routing & Quota Leverage Policy

Match Claude Code model and effort to task difficulty so you get reliability where it matters without burning Opus quota on routine work.

## Tier Matrix

| Tier | CLI Flags | When to Use |
|---|---|---|
| **Standard** | `--agent claude --model claude-sonnet-5-5 --effort high` | Standard feature implementation, UI polish, adding tests, Probe-First code/security review, 100x UX review, follow-up PRs on an already-settled data model. |
| **Hard** | `--agent claude --model claude-opus-5-5 --effort medium` | System/architecture design documents, parsers & compilers, state/data migrations, core validation engines, complex multi-file UX/state refactors with high regression risk. Also used to retry if Sonnet fails repeatedly. |
| **Escalation** | `--agent claude --model claude-fable-5-2 --effort medium` | Only when Opus medium fails repeatedly on a deeply stuck problem. **Hard Gate: Must ask the owner and receive explicit approval before dispatching.** |

## Coordinator Quota Conservation Rules

1. **Front-load quality in the spec**: Spending 200 coordinator tokens writing clear redlines and negative test cases saves 50,000+ worker tokens and 3 review rounds.
2. **Reuse worker sessions across normal PR completion; hand off at natural boundaries (400K+ tokens)**: Send fix lists back to the original implementation worker (via follow-up/reopen) and re-checks back to the original reviewers. Do not hard-interrupt a worker mid-PR at a low token cap; only require a <=3K-token handoff summary and spawn a fresh worker at a natural boundary (e.g., a new revision round) once context exceeds **400K–500K tokens** or when Round 2+ regression thrashing appears.
3. **Never swallow giant diffs as coordinator**: Let the Sonnet high code reviewer read every line and run probes; you read the structured report and only spot-check high-risk lines when making an architectural call.
4. **Compact after milestones**: After merging a multi-PR batch, recommend `/compact` or a fresh chat so coordinator context does not grow unbounded.
5. **Quota / account-switch cutoff**: After rotating accounts or resetting quotas, always evaluate stalled workers against an explicit `--cutoff <ISO8601 with timezone>` timestamp; restart pre-cutoff workers on the new pool instead of reporting a false pool-wide quota exhaustion.
