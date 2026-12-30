# Scarce Hardware, Long-Running Jobs & Multimedia Operations

This guide extends the core **Architect + Claude Code** workflow for projects that go beyond pure text/web apps — such as local GPU inference, multimedia pipelines (`<media-pipeline>`), heavy background builds, or long-running test suites.

## 1. Scarce Hardware & Resource Lease Discipline

When multiple workers share a single local GPU or limited CPU/RAM alongside the owner's own interactive work:

- **Per-Job Lease Wrapper**: Wrap every GPU or heavy-CPU command in a lease tool (e.g., `<resource-lease> run --who <worker-id> --kind gpu|cpu-heavy -- <cmd>`).
  - A lease that lives only in the prompt gets forgotten: build it into the runner itself (§7).
- **Short Atomic Leases Over Monolithic Locks**: Cap each individual GPU lease (e.g., `<= 20 min`) and acquire **one lease per sample/run** rather than holding one lock for a 2-hour batch. This lets the owner jump in between runs without waiting.
- **Owner Priority & Quiet-Machine Rule**:
  - Require explicit owner approval before running exclusive/quiet-machine benchmarks.
  - Honor an owner "pause GPU" signal immediately across all workers until the owner signals resume.
- **Targeted PR Tests vs. Scheduled Full Suites**:
  - If your repository has a slow full test suite (e.g., 30–60 min) already covered by scheduled `main` CI, **do not** block every PR review round on the full suite. Run all affected test modules plus isolated probes during PR review, and reserve full-suite runs for shared-schema changes or scheduled CI.
  - **Count Subtest Failures**: When auditing test logs programmatically, count both top-level failures and parameterized subtest failures (e.g., `FAILED` **and** `SUBFAILED(...)`) so partial regressions never slip through.

## 2. Shadow-Metric First & Reason-Aware Retries

For pipelines with expensive compute steps (e.g., video/audio generation or multi-stage rendering):

- **Never Gate on Uncalibrated Heuristics**: Introducing a new automated quality check (seam score, motion drift, artifact detector) directly as a blocking reject/retry rule frequently causes false positives that burn 30–50% of compute on wasted retries.
- **Promote in Two Phases**:
  1. Ship the metric as **shadow-only telemetry** (recorded in structured logs, never affecting pass/fail).
  2. Replay and calibrate against real labeled outputs before promoting it to a blocking threshold.
- **Reason-Aware Retries with Early Stop**:
  - Retry loops must adapt strategy to the specific failure reason rather than blindly repeating the same parameters.
  - Stop early after consecutive identical failure reasons (e.g., 2 identical failures -> stop and report clearly) instead of wasting another full compute cycle on a guaranteed repeat failure.
  - Make retry reasons and elapsed time visible to the user so actual runtime does not silently diverge from estimates.

## 3. Multimedia & Non-Text Artifact Verification

Unit tests and code diffs cannot reliably detect visual seams, aspect-ratio stretching, cropped limbs, audio-video drift, or clipping.

- **Combine Objective Probes with Rendered Checks**:
  - Run deterministic CPU probes first (bounding-box alignment, aspect-ratio invariants, edge/seam brightness delta, audio correlation and peak dBFS, frame-count alignment).
  - For real-output changes, generate a self-contained **side-by-side HTML comparison page** (same input, same seed, same start offset) and verify playback + audio + zero console errors in headless Chromium before showing it to the owner.
- **Pre-Screen Before Owner Review**:
  - Never dump unscreened or half-baked A/B candidates on the owner. The coordinator and workers must inspect outputs against the owner's quality bar, eliminate broken or mediocre variants themselves, and present only fair, clearly improved comparisons.
- **Blind Check on Key Samples Before the Heavy Run**:
  - Metrics and probes can all pass while people reject the look or sound outright. Before committing to a full sequence or batch, render 2–4 key samples (the hardest slices, not the easiest) and put them through the order-balanced [Blind A/B Protocol](review-gates.md#blind-ab-protocol-for-perceptual-deliverables).
  - A rejection here costs minutes; the same rejection after the full run costs the whole run. This is stage 3 of the funnel in §6.
- **Verify External Benchmarks Before Recommending**:
  - Start at the source: read the repository, its gated dependencies, and the license and training-data terms **before** downloading weights ([`operations-and-hygiene.md`](operations-and-hygiene.md) §6).
  - When evaluating a new model, engine, or community workflow from external posts or papers, verify the exact engine version, OS, GPU VRAM, license, and step count against the local environment before recommending adoption or rejection. Never extrapolate datacenter-GPU or outdated-engine numbers directly to local consumer hardware.

## 4. Local Service, Disk & Cross-Platform Hygiene

- **Loopback-Only Test Servers**: Always bind isolated QA/mock servers to `127.0.0.1` on dedicated ports (`9400–9899`), never `0.0.0.0`.
- **Stage & Intermediate Cleanup in `finally`**: Lossless intermediate media files staged into shared worker directories can silently accumulate gigabytes per session. Track every staged path created by the current job and remove **only those paths** in `finally` blocks across normal completion, failure, and cancellation.
- **Windows File-Lock Safety**: On Windows, replacing a file (`tmp.replace(dest)`) while another reader holds it open (e.g., media probing or background analysis) raises `PermissionError`. For content-addressed paths (e.g., `<hash>.<ext>`), safely reuse the existing valid `dest` and unlink `tmp` instead of overwriting.
- **Pre-Restart Drain Check**: Before restarting any shared local service, verify no active worker jobs or hardware leases are in flight and run a lightweight smoke check immediately after restart.

## 5. Worker Lifecycle & Shell-Safe Dispatch

- **Release Finished Sessions**: Explicitly stop/release completed worker sessions once their PR is merged or no follow-up is expected, preventing idle terminal sprawl.
- **File-Based Multiline Payloads**: Always pass multiline specs, review checklists, and comments via file flags (`--spec-file`, `--body-file`, `--comment-file`) rather than inline double-quoted shell strings, preventing shell interpolation from corrupting backticks, `$()`, or quotes.

## 6. Light-to-Heavy Funnel & Trustworthy Timing

Heavy compute is the last step of verification, not the first. Climb the stages in order; each one must pass before the next starts:

| Stage | What runs | What it catches |
|---|---|---|
| 1 | Deterministic CPU/math printout | Wrong units, shapes, counts, ranges, parameters |
| 2 | Fast, low-cost preview of the **full** sequence | Broken continuity, ordering, transitions |
| 3 | Blind check on 2–4 key samples at final quality | Output that passes every metric and still looks or sounds wrong |
| 4 | Tiny-slice dry run of the batch script | Bad paths, naming, resume, and cleanup |
| 5 | Full heavy run | What only scale reveals |

- After a failure, go back to the cheapest stage that can reproduce it and fix it there, instead of repeating the heavy run.
- Skip a stage only when it does not apply (e.g., stage 3 for output nobody perceives), and say so in the report.
- Stage 4 is the **Small-Batch Canary** (`SKILL.md` §3) applied to the batch script.

**Performance claims need a noise floor**:

- **Empty-Switch Control**: next to the real feature switch, benchmark a no-op switch that takes the same toggle path and changes nothing. The off-versus-empty difference is the noise floor. A gain that does not clearly exceed it is not a gain, and is not worth hours of explanation.
- **Concurrent or Interleaved A/B**: run both sides on the same host, at the same time or alternating (`A B A B ...`). Never run all of A and then all of B on a shared or busy machine: background load shifts in between and looks like a result. Interleave when running both at once would exceed the host's concurrency cap.
- **Report** repeats, spread, and the empty-switch result alongside the gain. Exclusive quiet-machine runs still need owner approval (§1).

## 7. Enforce Limits in Code: Leases, Watchdogs & Patrols

A rule in a prompt holds until one worker forgets it. Put resource rules where they run without being remembered.

- **Lease Guards Inside the Runners**: Repo runner and check scripts acquire the lease and concurrency slot themselves. A raw heavy command that arrives without one queues automatically or is refused with the correct command printed. Keep the override out of the agent's reach ([`safety-isolation.md`](safety-isolation.md) §5).
- **Hung-Command Watchdogs**: Wrap every external or headless tool call in two limits:
  - A **preflight and startup check** that fails within seconds: required flags are present (a forgotten headless flag opens a window and waits forever), and the first output or progress arrives on time.
  - A **strict wall-clock timeout** that stops the process tree it started, by PID, releases the lease, and reports the last output. Without it, one hung command can hold a GPU idle for 10+ minutes.
- **Zero-Token Health Patrols**: Check for orphan processes, leaked leases, disk growth, and overload with a small local script on a schedule, not with an agent.
  - Healthy: print nothing and wake no one. Update a local last-run timestamp, so that a dead patrol can be told apart from a quiet one.
  - Unhealthy: wake an agent with the PID, owner, age, and resource held. The patrol reports; it never kills a process it did not start.
