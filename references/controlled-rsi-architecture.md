# Controlled Recursive Self-Improvement (Red/Blue RSI)

**Read this only for a scored iteration loop**: a solver is improved over many rounds against problems that a separate party writes and scores. Ordinary feature and bugfix delivery does not need it; [`SKILL.md`](../SKILL.md) covers that.

Use it when all three hold:

1. "Better" can be measured by a scorer against ground truth the solver never sees.
2. The solver will iterate on the same problem family many times, so gaming the score is a real risk.
3. Fresh, unseen problems can be produced (a generator, or a reserved pool of labeled data).

**The failure it prevents is reward hacking**: the score rises while capability does not (thresholds tuned to the development cases, truth inferred from fine-grained scores, a loosened scorer, fixing A by breaking B). A real improvement shows up on unseen seeds and combinations without breaking what already worked.

Every number here is a **tunable default**. Record overrides in the project binding; the precedence order in `SKILL.md` still applies.

[§7](#7-external-practices) adds practices borrowed from public projects and marked as not field-tested. Where one conflicts with §1–§6, §1–§6 win.

## 1. How It Fits the Base Rules

This guide inherits the base rules. Only the differences are listed.

| Base rule | Inside an RSI loop |
|---|---|
| 5-stage workflow and dual review ([`review-gates.md`](review-gates.md)) | Each side runs it for its own PRs. |
| Anti-Tamper Guard (no modifying your own exam) | Extended: generator, scorer and grading rules belong to the other side. The solver has no write access to them. |
| Small-Batch Canary First (`SKILL.md` §3) | A new loop starts with a 2–6 case canary to prove the contracts. Canary cases are public and disposable: full feedback is fine, and they never enter the development or held-out sets. |
| Anti-Whack-a-Mole after Round 2, Three-Strikes cap | Split the PR first (§4, rule 2); structural fix or verified scratch diff then applies to the disputed part. The three-strikes count follows the issue class across split PRs. The score stop-loss in §3 is a separate counter: it ends the inner loop, it does not escalate by itself. |
| Owner merge gate (Stage 5) | Unchanged by default. Auto-merge is an explicit opt-in (§5). |
| Safety, isolation, resource leases, targeted tests vs. full suite | Apply as written ([`safety-isolation.md`](safety-isolation.md), [`hardware-and-media-ops.md`](hardware-and-media-ops.md) §1), plus the truth isolation below. |

## 2. Roles and Permission Boundaries

Two sides, each with its own coordinator and worker pool.

### Red — problem writer, scorer, truth keeper

- Owns the problem generator, the private answer key, the **held-out set** (a sealed batch the solver sees once), the scorer and grading rules, and the capability boundary table.
- Before releasing any batch, runs two pre-gates:
  - **Solvability**: the mix of clearly solvable, borderline and unsolvable-from-the-inputs cases is sensible and nothing is numerically degenerate. The per-case tiers stay private.
  - **Isolation**: seeds and parameter space of public fixtures, development set and held-out set do not overlap.

### Blue — solver

- Reads only blind inputs and coarsened score summaries. Never reads the key, the held-out set, or generator and scorer internals, and its code never imports them.
- Maintains a **machine-readable capability table**, one entry per failure mode, and reports the gaps in it back to Red:

```yaml
- mode: <failure-mode-id>
  detect: true          # can notice it
  correct: false        # can fix it
  cap: <strongest claim allowed, e.g. "flag only">
  smoke_case: <public-case-id>
```

### Isolation rules

- **No single context holds both truth and solver code.** An agent that has read the key does not implement or review Blue changes. A coordinator or owner who sees both sides passes Blue only the coarsened summary.
- Enforce this with separate repos, directories or permissions where the host allows it, not by instruction alone.
- **Coarsened feedback**: counts, wide intervals, and whole-set aggregate change. Report a sub-bucket only when it holds at least **3–4 cases**, otherwise merge it. Never per-case results.
- **Aggregates can still leak**: a solver that changes one case and reads the aggregate change can back out that case. Round coarsely, log every scoring call, and withhold the change figure when fewer outputs changed than the bucket minimum.

## 3. The Two Loops

A **round** pins one Red commit and one primary objective. A **sub-round** is one Blue fix followed by a rescore.

### Inner loop — improve the algorithm, on a budget

Before the round, lock **one primary objective and its minimum increment** (default: at least 5% relative error reduction, +5 percentage points on a rate, or +0.03 on an AUC-style score; use an absolute threshold when the baseline is zero).

Each sub-round (target 1–3 hours):

1. Red releases the blind batch. Within a round, reuse it so sub-rounds stay comparable.
2. Blue answers from the blind inputs on a pinned `main`.
3. Red scores and returns the coarsened summary.
4. Blue writes a one-page **error budget** from truth-free self-diagnostics (residuals, reason codes, detection limits, timing) and picks only the top-ranked fixable root cause. No per-case tuning.
5. Blue ships one atomic PR through the gates: CI green, zero regression on the public smoke set, independent Probe-First review with 0 `Important`.
6. Blue re-answers on the new `main`. It counts as progress only if the primary objective improves and the **guard metrics** do not regress (existing capabilities, confidence calibration, false-positive rate on clean controls).

Score in tiers, so the full set is not spent on every change:

| Tier | Default size and time | When |
|---|---|---|
| Public smoke set (no secrets, disjoint from the rest) | 8–12 cases, < 30 s | PR gate |
| Focus slice (one solvable bottleneck) | 4–8 cases, < 10 min | each sub-round |
| Development validation slice | 8–16 cases | after the focus slice passes, to confirm it generalizes |
| Full development set | everything | milestones and convergence only |

**Leave the inner loop for the one-shot held-out test when any of these holds**:

- **2 consecutive sub-rounds** miss the minimum increment.
- The round reaches its **sub-round cap (3–5)**.
- The remaining error cannot be identified from the inputs, or needs an architecture or contract change (take it to the outer loop or the owner).

Regressions and calibration-only fixes consume the budget too; fix or roll back. If a problem defect is found mid-round, do **not** redraw the set: mark or exclude the affected cases and fix the generator next round. Swap the set only if more than half is affected, with owner approval.

### Outer loop — upgrade the problems, the invariants and the yardstick

1. **One-shot held-out**: Red releases only the blind inputs of unseen seeds and combinations; Blue runs them **once**. Publish a round report: development vs. held-out gap, results against the solvability tiers (aggregate only), defects found, remaining blind spots. A scored set is spent and never serves as held-out again.
2. **External calibration** (when real-world reference data exists): compare old and new versions on it. Phenomena the generator does not model go to Red as a de-identified specification. This keeps Red and Blue from becoming an echo chamber.
3. **Harder problems**: from the capability table and de-identified failure modes, Red extends the generator toward new real-world phenomena, claimed-but-fragile capabilities, and scoring blind spots. Red's PRs pass the same review gates as Blue's.
4. **Boundary table sync**: both sides update the capability boundary table in their docs, without leaking truth.
5. **Ratchet**: turn recurring error classes into invariants and permanent regression tests.

## 4. Hard Rules Against Spinning and Gaming

| # | Rule (defaults) | Failure it prevents |
|---|---|---|
| 1 | **Impact probe first**: before starting work, spend up to 5 minutes, without truth, checking the change can move the primary objective. If it cannot, it is ordinary maintenance and costs no sub-round; if it later moves the score, charge it. | Budget burned on changes that cannot affect the result. |
| 2 | **Atomic PR, Round-2 stop-loss**: one root cause per PR. If Round 2 review raises a new cross-scope or high-risk `Important`, split: merge and score the undisputed part, send the disputed part back to a short design check (about 10 lines) or a new PR. Only a local regression just introduced (≤ 10 lines) gets one more targeted check. Before merging parallel PRs, run a one-command cross-contract smoke check. | A disputed change holding a scoreable improvement hostage; endless patching; two green PRs that break together. |
| 3 | **Light local, full in CI**: locally run only affected tests and probes (< 2 min); CI runs the full suite once. Answer scripts hard-code a wall-clock cap per case and per attempt (15 min) and a CPU cap (host concurrency slots, 4). | The same full suite burned twice; a runaway attempt starving the host. |
| 4 | **Coarsened feedback only** (§2). | Truth reverse-engineered from scores. |
| 5 | **Pre-seal the held-out set**: when ≤ 1 sub-round remains, Red generates it, runs both pre-gates and locks it. It stays sealed until convergence and owner approval. | Idle wait at convergence; a held-out set built after seeing final results. |
| 6 | **Quiet heartbeat**: patrol every 2 hours as an isolated scheduled run ([`operations-and-hygiene.md`](operations-and-hygiene.md) §5); read the item's dependency notes before calling anything stuck; say nothing when nothing is wrong. | Silent stalls, and false alarms about deliberate waits. |

While Blue is answering, Red may prepare the next round on a separate branch, never touching the pinned commit.

## 5. Human Gates

Never automate these. Raise them as in `SKILL.md` §3, **Explicit Owner Decision Gates**.

- Changing the scorer, grading rules or acceptance rubric.
- Merging a structural design document, or adding or changing a central invariant.
- Unsealing the one-shot held-out set, opening the next round, or swapping a defective set mid-round.
- Continuing past the budget or a stop-loss.
- Serious review disagreement (for example, two consecutive conflicting verdicts).

**Inner-loop merges** follow Stage 5 (owner approves each merge) unless the owner has granted standing auto-merge, recorded in the project binding. Under that grant a PR merges only when CI is green, the smoke set and guard metrics show no regression, the independent review has 0 `Important`, the Pre-Review Supervisor Gate has passed, and the merge is pinned to the reviewed head SHA. The grant never covers the list above.

## 6. Minimal Setup Checklist

Have these before the first round:

| Artifact | Side | Must contain |
|---|---|---|
| Problem generator and seed registry | Red | seeds and parameter ranges per set, so overlap is checkable |
| Private key and held-out store | Red | not readable by Blue |
| Scorer | Red | coarsening and bucket minimum built in, guard metrics, scoring-call log |
| Pre-gate command | Red | solvability and isolation checks |
| Public smoke set | Red writes, Blue runs | wired into CI as the PR gate |
| Capability table | Blue | `mode`, `detect`, `correct`, `cap`, `smoke_case` |
| Capability boundary table | Red, mirrored in both sides' docs | failure mode, status (solved / partial / not identifiable), next action; no truth |
| Held-out lock record | Red | set ID, generator commit, content hash, isolation-check result, lock date, unseal approval, date scored |
| Round ledger (on the tracked item) | Both | pinned Red commit, objective and threshold, baseline, sub-rounds used, exit reason |
| Project binding additions | Both | changed defaults, concurrency limit, auto-merge grant (if any) |

## 7. External Practices

Borrowed from public documentation for teams whose solver is improved by editing its prompts, rules or code. None of the code was run.

### Finding and fixing

- **Diagnose from raw run records.** Save each answering attempt's prompts, tool calls, outputs and cost, holding only what Blue was allowed to see. Build the §3 error budget from the records themselves, not from the solver's own summary, and check what it claimed against what it actually received. *External practice, not field-tested by this team.* Source: [recursive-improve, pipeline skill](https://github.com/kayba-ai/recursive-improve/blob/main/.claude/skills/recursive-improve/SKILL.md).
- **Triage every finding: discard, code fix, or prompt fix.** Discard one-off noise and problems already handled, with the reason. If the instruction exists and is ignored, enforce it in code; if it is missing or wrong, fix the prompt or rule. Edit or merge an existing rule before adding one, and reject wording nobody can act on ("be careful"). *External practice, not field-tested by this team.* Source: [recursive-improve, pipeline skill](https://github.com/kayba-ai/recursive-improve/blob/main/.claude/skills/recursive-improve/SKILL.md).
- **Every finding names a metric before it is fixed**: a ratio read from the run records that the fix should move. With fewer than 5 samples in the denominator it is directional only. These metrics are diagnostics written by Blue; they never replace Red's primary objective or guard metrics. *External practice, not field-tested by this team.* Source: [recursive-improve](https://github.com/kayba-ai/recursive-improve).
- **Predict, then select, then score.** For the chosen root cause, sketch 2–4 candidate fixes and write down for each the expected direction and size of change. Ship only the selected one, so no extra scoring calls are spent. After scoring, record predicted against actual and use the misses in the next diagnosis. The source predicts with a trained model; a written estimate by an agent is our substitution. *External practice, not field-tested by this team.* Source: [RSI-Anything](https://github.com/Gen-Verse/RSI-Anything); [follow-rsi](https://github.com/adongwanai/follow-rsi) also lists work that attaches a falsifiable prediction to every edit.

### Keeping and rejecting

- **Keep or revert.** A change that fails step 6 of §3 (no minimum increment, or a guard metric regressed) is reverted before the next sub-round, not left in place because it did no visible harm. The revert passes the same merge gate. Calibration-only fixes (§3) and changes routed to maintenance by the impact probe are exempt. *External practice, not field-tested by this team.* Source: [recursive-improve, ratchet skill](https://github.com/kayba-ai/recursive-improve/blob/main/.claude/skills/ratchet/SKILL.md).
- **Log rejected changes.** The round ledger records each discarded, rejected or reverted change with its reason, and Blue reads it before proposing the next one. *External practice, not field-tested by this team.* Sources: [self-improving-research-kernel](https://github.com/sunghunkwag/self-improving-research-kernel); [recursive-improve, ratchet skill](https://github.com/kayba-ai/recursive-improve/blob/main/.claude/skills/ratchet/SKILL.md).
- **Measure rerun noise first.** LLM solvers vary between identical runs. Before the first round, run the unchanged version 2–3 times on the same batch; if the swing is as large as the minimum increment, raise the increment or average repeated runs. *External practice, not field-tested by this team.* Source: [follow-rsi, review of 2026 results](https://github.com/adongwanai/follow-rsi/blob/main/articles/why-ai-self-improvement.md).
- **Compare against the old version on an equal budget.** At the held-out test, run old and new in the same unsealing, once each, from the same starting state with the same model, attempt and time limits, and report the cost of both. A gain bought with more compute is not a better rule. Re-check the gain after changing the executing model. *External practice, not field-tested by this team.* Source: [follow-rsi, review of 2026 results](https://github.com/adongwanai/follow-rsi/blob/main/articles/why-ai-self-improvement.md).

### Protecting the loop

- **The immutable boundary covers the whole judge**, not only generator and scorer: CI gates, the public smoke set, anti-cheat checks, the review rubric and reviewer prompts, and the loop's scheduler. A mechanical path check rejects any Blue PR that touches them; changing them is a separate, owner-approved change. *External practice, not field-tested by this team.* Source: [self-improving-research-kernel](https://github.com/sunghunkwag/self-improving-research-kernel).
- **Keep a stop file.** The scheduler checks for it before starting any sub-round or attempt and halts if it exists. Blue cannot remove it. *External practice, not field-tested by this team.* Source: [self-improving-research-kernel](https://github.com/sunghunkwag/self-improving-research-kernel).
