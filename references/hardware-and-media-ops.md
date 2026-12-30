# Scarce Hardware, Long-Running Jobs & Multimedia Operations

This guide extends the core **Architect + Claude Code** workflow for projects that go beyond pure text/web apps — such as local GPU inference, multimedia pipelines (`<media-pipeline>`), heavy background builds, or long-running test suites.

## 1. Scarce Hardware & Resource Lease Discipline

When multiple workers share a single local GPU or limited CPU/RAM alongside the owner's own interactive work:

- **Per-Job Lease Wrapper**: Wrap every GPU or heavy-CPU command in a lease tool (e.g., `<resource-lease> run --who <worker-id> --kind gpu|cpu-heavy -- <cmd>`).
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
  - A rejection here costs minutes; the same rejection after the full run costs the whole run.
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
