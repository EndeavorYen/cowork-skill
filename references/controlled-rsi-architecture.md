# Controlled Recursive Self-Improvement (Red/Blue RSI)

**Read this only for a scored iteration loop**: a solver is improved over many rounds against problems that a separate party writes and scores. Ordinary feature and bugfix delivery does not need it; [`SKILL.md`](../SKILL.md) covers that.

Use it when all three hold:

1. "Better" can be measured by a scorer against ground truth the solver never sees.
2. The solver will iterate on the same problem family many times, so gaming the score is a real risk.
3. Fresh, unseen problems can be produced (a generator, or a reserved pool of labeled data).

**The failure it prevents is reward hacking**: the score rises while capability does not (thresholds tuned to the development cases, truth inferred from fine-grained scores, a loosened scorer, fixing A by breaking B). A real improvement shows up on unseen seeds and combinations without breaking what already worked.

Every number here is a **tunable default**. Record overrides in the project binding; the precedence order in `SKILL.md` still applies.

[§7](#7-external-practices) adds two practices borrowed from public projects and marked as not field-tested: a wider immutable boundary and a log of rejected changes. Where one conflicts with §1–§6, §1–§6 win. [§8](#8-single-team-and-subjective-loops) covers loops that lack a separate problem writer or a ground-truth scorer.

## 1. How It Fits the Base Rules

This guide inherits the base rules. Only the differences are listed.

| Base rule | Inside an RSI loop |
|---|---|
| 5-stage workflow and dual review ([`review-gates.md`](review-gates.md)) | Each side runs it for its own PRs. |
| Gate A severity rubric and re-review scope | Narrower inside the loop: see [Review discipline](#review-discipline-inside-the-loop). |
| Anti-Tamper Guard (no modifying your own exam) | Extended: generator, scorer and grading rules belong to the other side. The solver has no write access to them. |
| Small-Batch Canary First (`SKILL.md` §3) | A new loop starts with a 2–6 case canary to prove the contracts. Canary cases are public and disposable: full feedback is fine, and they never enter the development or held-out sets. |
| Both-Up Loop, critic before implementation ([`review-gates.md`](review-gates.md#both-up-loop-upgrade-the-critic-first)) | Same order, split between the sides: Red upgrades the scorer, Blue never does (§8). |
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

### Meta-Review — checking the loop itself

Every PR can be green while the loop drifts: the primary objective does not move, red lights go unfiled, performance and hygiene debt piles up. Two layers check for that.

**Layer 1, built into each side.** Red and Blue each review their own technical work and objective movement.

- **On events**: a sub-round closes, a held-out test is scored, a quality red light has no tracked item, a performance cliff appears, or one PR goes past two review rounds. Post a short first-principles self-review to the owner without waiting to be asked.
- **Daily light patrol**: has the primary objective materially moved; is any quality red light untracked; does a performance cliff or timeout break determinism; has a finished worker left an idle workspace; is committed work more than 3 days overdue? All normal: say nothing. Otherwise report it with a proposed action.

This patrol looks for drift; the heartbeat (§4, rule 6) looks for stalls.

**Layer 2, independent process audit**, so that no player referees their own game. After each round closes, an existing coordinator that takes no part in the loop audits the process from the round report, review-round counts, stop-loss triggers and toolchain bottlenecks, and proposes improvements that carry across projects. Do not create an agent just for this. Direction, the scorer and architecture redlines remain the owner's decision (§5).

## 4. Hard Rules Against Spinning and Gaming

| # | Rule (defaults) | Failure it prevents |
|---|---|---|
| 1 | **Impact probe first**: before starting work, spend up to 5 minutes, without truth, checking the change can move the primary objective. If it cannot, it is ordinary maintenance and costs no sub-round; if it later moves the score, charge it. | Budget burned on changes that cannot affect the result. |
| 2 | **Atomic PR, Round-2 stop-loss**: one root cause per PR. If Round 2 review raises a new cross-scope or high-risk `Important`, split: merge and score the undisputed part, send the disputed part back to a short design check (about 10 lines) or a new PR. Only a local regression just introduced (≤ 10 lines) gets one more targeted check. Before merging parallel PRs, run a one-command cross-contract smoke check. | A disputed change holding a scoreable improvement hostage; endless patching; two green PRs that break together. |
| 3 | **Light local, full in CI**: locally run only affected tests and probes (< 2 min); CI runs the full suite once. Answer scripts hard-code a wall-clock cap per case and per attempt (15 min) and a CPU cap (host concurrency slots, 4; total concurrency follows rule 9). | The same full suite burned twice; a runaway attempt starving the host. |
| 4 | **Coarsened feedback only** (§2). | Truth reverse-engineered from scores. |
| 5 | **Pre-seal the held-out set**: when ≤ 1 sub-round remains, Red generates it, runs both pre-gates and locks it. It stays sealed until convergence and owner approval. | Idle wait at convergence; a held-out set built after seeing final results. |
| 6 | **Quiet heartbeat**: patrol every 2 hours as an isolated scheduled run ([`operations-and-hygiene.md`](operations-and-hygiene.md) §5); read the item's dependency notes before calling anything stuck; say nothing when nothing is wrong. | Silent stalls, and false alarms about deliberate waits. |
| 7 | **Forge-enforced merge lock**: set the forge to refuse any merge whose CI has not passed. | A blocking gate that holds only while everyone remembers it. |
| 8 | **Scale-check homemade proxies, fail-closed**: before a synthetic dataset or proxy benchmark is used to set a threshold or accept a change, its generator carries built-in assertions that compare the key physical quantities (orders of magnitude, plausible ranges, units) against the target real data or the blind set. A mismatch aborts the run; "CI is green" is not "the scale is right". Never exploit an artificial regularity of how the problems or data are generated (a rule that works only because one feature always co-occurs with one label in the generator); the proxy must also contain the symmetric counter-cases. | Heavy work finished on the wrong scale (one unit filled in wrong made the proxy off by 100x, and two heavy PRs ran to completion on it); thresholds that only fit the generator's quirks. |
| 9 | **Total concurrency is a hard formula**: `concurrent tasks × internal workers per task ≤ host cap`. The cap is configurable (example: 4; record it in the project binding). A per-host concurrency-slot limiter counts tasks only and cannot see how many workers each task starts, so multi-batch generation or scoring runs serially inside one script. A single-thread light probe (native math-library thread counts set to 1) may run directly at lowered priority without waiting for a slot. | A few slots times several workers each saturating the whole host. |
| 10 | **Every PR carries its own measurable progress**: before slicing, confirm that this PR merged alone moves the target metric. If it cannot, name its prerequisite dependency and bundle it with the PR that makes the deciding change. This applies on top of rule 2: one root cause per PR must not produce PRs with no measurable effect. | Several PRs merged in a row while the primary objective did not move. |

While Blue is answering, Red may prepare the next round on a separate branch, never touching the pinned commit.

### Review discipline inside the loop

These apply to the independent Probe-First review of each side's PRs.

1. **`Important` is strict.** Only three things block: a behavior error or regression this PR introduces; a broken contract, truth leak or guard-metric regression; a changed invariant without a test. Comment and style points, pre-existing problems and theoretical extremes outside the current contract are `Minor`: log them as follow-ups and never block on them.
2. **The second review round is targeted.** Check only the fixes from the first round and the lines added or changed since; do not go looking for new topics. A new cross-scope dispute that surfaces anyway is split out (hard rule 2).
3. **Probes are cheap.** They stay within the local time budget of hard rule 3 and the per-host concurrency slots; the full suite is left to CI.
4. **Always check for a performance cliff**: runtime on long inputs must not grow super-linearly.
5. **Probes live outside the review workspace.** Scripts, outputs and temporary files go to a separate scratch directory, so the workspace stays clean and can be deleted.
6. **The author runs the same probes first.** Before opening a PR, the author runs three self-checks, which moves the review gate earlier: (a) a negative-case probe near the decision boundary; (b) the input scaled up 10x, checking that runtime grows roughly linearly (item 4 from the author's side); (c) a mutation check: revert each newly added invariant and confirm a test fails. The probes stay within the local budget of hard rule 3, and the PR records that all three were run.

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
| Scale assertions | Whoever builds a homemade proxy | built into the generator; compare key quantities with the target or blind real data and abort on mismatch (hard rule 8) |
| Public smoke set | Red writes, Blue runs | wired into CI as the PR gate |
| Capability table | Blue | `mode`, `detect`, `correct`, `cap`, `smoke_case` |
| Capability boundary table | Red, mirrored in both sides' docs | failure mode, status (solved / partial / not identifiable), next action; no truth |
| Held-out lock record | Red | set ID, generator commit, content hash, isolation-check result, lock date, unseal approval, date scored |
| Round ledger (on the tracked item) | Both | pinned Red commit, objective and threshold, baseline, sub-rounds used, exit reason |
| Project binding additions | Both | changed defaults, host concurrency cap (tasks × workers, hard rule 9), auto-merge grant (if any), Meta-Review auditor |

## 7. External Practices

Two additions from public documentation: what the solver must not be able to edit, and what the round ledger keeps about changes that did not get in. None of the source code was run.

- **The immutable boundary covers the whole judge**, not only generator and scorer: CI gates, the public smoke set, anti-cheat checks, the review rubric and reviewer prompts, and the loop's scheduler. A mechanical path check rejects any Blue PR that touches them; changing them is a separate, owner-approved change. *External practice, not field-tested by this team.* Source: [self-improving-research-kernel](https://github.com/sunghunkwag/self-improving-research-kernel).
- **Log rejected changes.** The round ledger records each rejected or rolled-back change with its reason, and Blue reads it before proposing the next one. *External practice, not field-tested by this team.* Sources: [self-improving-research-kernel](https://github.com/sunghunkwag/self-improving-research-kernel); [recursive-improve, ratchet skill](https://github.com/kayba-ai/recursive-improve/blob/main/.claude/skills/ratchet/SKILL.md).

## 8. Single-Team and Subjective Loops

Some loops do not meet the conditions at the top of this page: quality is judged by people or blind judges, or one team both builds and checks. The full red/blue setup does not fit, but the score can still be gamed. Use the [Both-Up Loop](review-gates.md#both-up-loop-upgrade-the-critic-first) and the [Blind A/B Protocol](review-gates.md#blind-ab-protocol-for-perceptual-deliverables), with these additions:

- **Separate by time when you cannot separate by party.** Upgrade the probe and rubric, prove they catch the saved failure, and freeze them; only then touch the implementation. Never edit both in one commit.
- **Judges stay fresh.** A judge that has seen an earlier round, the code, or the intended answer is replaced, not reused.
- **Neighbors are the guard metrics.** Each pass scores the neighboring states, views, and inputs along with the target slice.
- **Plateau is the stop-loss.** Two consecutive rounds within judge noise (e.g., `±0.5` on a 10-point scale) end the current method. Switch the method or take the options to the owner; do not start another round of micro-tweaks.

**In a two-party loop**, the same rule crosses the boundary. When the owner or a blind judge finds a defect the scorer missed, Red upgrades the scorer first and shows that it catches the old failure. This is a scorer change, so it needs the owner's approval (§5). It takes effect at the next round, because a round pins one Red commit, and the baseline is rescored before any progress is claimed. Blue receives only the coarsened summary, as always.
