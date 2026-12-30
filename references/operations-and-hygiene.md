# Operations, Decision Gates & Lifecycle Hygiene

Battle-tested coordination practices learned from sustained multi-agent production runs. These rules keep throughput high, prevent silent stalls, and protect the owner's attention.

## 1. First Principles & Self-Evidence (Every Task)

These two principles apply to all work — planning, dispatch, design, implementation, verification, and reporting — not only to design docs.

**Self-Evidence**: an artifact is self-evident when a reader with none of the producing conversation can tell what it is, why it exists, and how to check it. Contexts are deliberately split between agents, so anything that crosses a boundary must carry its own meaning:

- **Spec**: the worker knows only the spec. State the goal, the reason, and the done-criteria; no references to "what we discussed".
- **Code & mechanisms**: names and structure show intent; behavior follows from one stated rule, not from accumulated special cases a reader must be told about.
- **UI**: "System-Guesses-Next" and the 5-Second Rule are self-evidence applied to the product.
- **PR description, review report, item summary, owner report**: lead with the conclusion, say what was actually run and what was not, and mark inference as hypothesis. The owner reads them cold.
- **Test**: hand the artifact to a fresh reader (or re-read it as one). Every question they must ask is a defect in the artifact — fix the artifact, do not answer in chat.

**First-Principles Evaluation**: before drafting a design doc, dispatching, or opening an implementation PR, challenge the request from first principles:

1. **Necessity Check**: Is this feature, page, or abstraction genuinely needed, or is it just translating raw backend tables into isolated CRUD tabs? Prefer deleting or consolidating steps over adding new surfaces.
2. **Root Cause vs. Band-Aid**: Does the proposed design eliminate the underlying failure mode, or only paper over a symptom?
3. **Options & Trade-Offs**: For structural or UX-facing work, present **3 concrete options** (including a simpler/minimal option), compare workflow step counts, implementation cost, and risks, and state a clear recommendation.
4. **Visual Proof Before Implementation**: Any UI/design proposal must attach an interactive prototype or desktop + mobile screenshots (e.g., `1440`/`1366` and `390` width) — never ask the owner to approve visual architecture from text alone.

## 2. Explicit Owner Decision Gates (Never Let Decisions Slip)

- **Dedicated Decision Surface (Interactive Dialogs Required)**: Whenever owner input is required (architecture choice, scope cut, model escalation, release freeze cutoff, design/merge approval), **never ask for a decision in plain chat prose**.
  - **In chat**: Always invoke the native interactive dialog tool (e.g., `ask_question` / structured choice picker) with concise, mutually exclusive options and a `(Recommended)` default — never fall back to a plain-text bulleted question when an interactive dialog tool is available.
  - **On tracked items**: Always set `Needs You` with an explicit question (`--ask`), quick-reply option buttons (`--option`), a recommended default, and a 2–3 line trade-off summary (attaching visual/video evidence directly when applicable).
- **Check Before Asking**: Before raising a new `Needs You` item or repeating a question, check existing items and recent records to verify the owner has not already answered it.
- **Executable Manual Steps**: Whenever a step must be run by the owner (e.g., security scan, external portal action), provide the exact runnable command or checklist — never just say "please run X."

## 3. Proactive Tracking & Zero-Idle Throughput

- **Zero-Idle Worker Pool**: When all active PRs in the worker pool are waiting on external human review (`Waiting`) and `0` workers are running, do not let the pool sit idle while actionable backlog exists. Automatically pull the next highest-priority independent work in order:
  1. Main/default branch CI failures or P1 bugs
  2. Parallelizable PRs in the current approved phase whose upstream layer is locked
  3. Next-milestone or high-impact test/stability debt with no unlocked upstream
- **Dependency Layer Lock (Zero-Idle Without Rework)**: Building a consumer on a foundation that is still moving looks busy and costs 2x–3x in rework. Order the work into layers and parallelize as widely as possible *within* a layer, never across an unlocked one:
  - **Layer 1 — Foundation**: schemas, contracts, shared interfaces, core data model
  - **Layer 2 — Consumers**: features and integrations built on Layer 1
  - **Layer 3 — Packaging**: polish, docs, release assets
  - A layer is **locked** when its PRs are merged (or its contract is explicitly frozen) and no open review finding would change it. Until then, park downstream items as `Waiting` with the upstream item named. If a locked layer must reopen, pause its consumers first.
  - Zero-idle never overrides the lock. If everything left sits behind an unlocked layer, help finish that layer or leave the worker idle.
- **Proactive Gap Hunting**: The coordinator actively scans repositories for unassigned CI reds, E2E test gaps, stalled PRs, and backend/frontend parity gaps — opening tracked items and dispatching work proactively rather than waiting for the owner to notice and ask.

## 4. Cross-Repo Contract Discipline

- **Split Cross-Repo Issues**: Never bundle backend and frontend work into a single issue across repositories. Backend issues specify API contracts and server-side behavior only; frontend issues specify UI behavior and link back to the backend issue.
- **Never Duplicate Backend Business Logic in Frontend**: If the UI needs a preview of server-side calculations (e.g., quota/capacity recomputation), add a `dry_run=true` backend API contract. Until that API lands, show current values and post-submit actuals — never re-implement backend formulas in the browser.
- **No Orphan Backend Releases**: During release scoping, diff backend release changes against frontend coverage and explicitly flag any backend capability that lacks UI support.

## 5. Layered Conversations, Context Limits, Scratchpad & Worker Lifecycle

- **Layered Conversation Architecture (Protect Home Chat Context)**: Keep the coordinator's main Home Chat lean by routing work to the right container:
  - **Home Chat**: Owner-facing dialogue, task dispatch, recording owner decisions, and receiving final outcomes only. When Home Chat exceeds **~200K tokens**, finish the current milestone cleanly, write a concise handoff summary, and restart fresh.
  - **Topic Chat**: Multi-turn bot-to-bot discussions or design/analysis threads use a dedicated topic chat (**at most 1 per tracked item**; log its chat ID on the item, route follow-ups to that chat ID, write final conclusions back to the item, and retire it when the item closes).
  - **Workers**: Heavy file reading, command execution, coding, and detailed reviews.
  - **Scheduled Runs**: Periodic patrols and polling run in fresh isolated conversations with lightweight prechecks so idle cycles never wake the model or bloat Home Chat.
  - **Message Routing**: Follow-ups on active work go to the owning worker (`dispatch:<id>`) or topic chat (`--chat <id>`), never Home Chat. Route to another bot's Home Chat only for new task handoffs (requiring a new item), owner decision syncs, or cross-project coordination.
- **Context Routing (Resume / Fork / New)**: Before dispatching, list live and recently finished workers and compare what each already holds with the new task:
  - **Resume** when the task continues the same module, design, or PR — the worker's accumulated context is the asset.
  - **Fork** (new worker seeded with the old one's handoff summary) when that knowledge is relevant but the window is past the high-watermark or thrashing.
  - **New** when the topic is unrelated, even if an idle worker has plenty of room: unrelated history is noise, not capacity.
  - The token watermark below is a cost limit; **relevance decides routing**. This is a working hypothesis — compare review rounds for resumed vs. fresh workers before treating it as proven.
- **Item as Blackboard (Read, Don't Relay)**: The tracked item is the shared state for its work. Keep a short current summary at the top (status, decisions, redlines, next step) with details in comments, linked PRs, and report files, so a reader expands only what they need. Point workers and reviewers at the item, PR, and report files to read directly; the coordinator adds judgment (triage, scope, redlines) rather than paraphrasing what is already written. Agent-to-agent chat is for questions the written state cannot answer.
- **Natural-Boundary Worker Handoff (400K–500K High-Watermark)**: Do **not** force a hard stop mid-PR at a low threshold (e.g., 200K tokens) when the worker is close to opening the PR — spawning a cold replacement to re-read files and re-run tests costs more tokens and time. Instead, let an in-flight PR finish and open cleanly, and hand off at a **natural boundary** (e.g., after review rejection / major revision round) when context exceeds **400K–500K tokens** or when Round 2+ thrashing/context-rot appears. At handoff, write a concise summary (<= 3K tokens: goal, decisions made, remaining work, PR/branch, file paths), stop the old worker, and spawn a fresh worker with that summary.
- **Per-Worker Scratchpad Isolation**: Store temporary artifacts (PR descriptions, review reports, screenshots) inside the worker's own isolated scratchpad directory. **Never write to shared `/tmp/<generic-name>` paths** where parallel workers can overwrite each other.
- **Clean Teardown**: Stop workers (`worker-stop`) as soon as their task settles, and remove temporary worktrees once their PR is merged or closed.

## 6. Evidence-First Verification & Safe Merge Hygiene

- **Verify Primary Sources**: Before making architectural calls or reporting status, inspect live code, git state, or API responses directly — never rely on stale summaries or secondhand assumptions.
- **Source & License Before Adoption**: READMEs, posts, and social claims routinely diverge from the code and its license. Before downloading heavy weights or packages, writing a spec around an external tool, or recommending one, inspect the actual source repository and record:
  1. **Implementation**: the claimed capability exists in the code, not only in the README or a roadmap.
  2. **Dependencies**: gated, paid, or unavailable components it needs at runtime.
  3. **License and provenance**: terms for the code, the weights, and the training data separately; they often differ, and any one of them can rule out the intended use.
- **SHA-Pinned Merges**: When merging via API (or retrying after a transient merge error), first check the PR's current `state` and `merge_commit_sha` to confirm it was not already merged, and **always pass the exact approved `head SHA`** so an unreviewed push can never slip in.
- **Attach Visual Evidence Directly**: When handing off UI PRs or design reviews to the owner, attach screenshots directly to the review item/PR rather than pasting only local file paths.

## 7. Review Queue & Quota Switch Hygiene

- **Reviewer vs. Author Turn Detection**: Do not rely solely on formal `approved` flags when reminding reviewers. If a reviewer posted a substantive non-system comment on the current head after the author's last commit/re-review request, classify the PR as **"waiting on author"** rather than nagging the reviewer. Conversely, watch for MR/PR description edits (e.g., checked-off screenshot checklists) so evidence-gated reviews do not silently stall.
- **Account/Quota Switch Cutoff**: After rotating credentials or resetting quota pools, classify stalled workers using an explicit switch timestamp (`--cutoff <ISO8601 with timezone>`). Workers started before the cutoff are stale and should be restarted on the new pool immediately rather than raising a false pool-exhausted alert.

## 8. Unified Configs Over Scattered Flags

- **One structured config or preset plus one CLI runner**: One-off feature flags spread across scripts silently apply twice or drift between test harnesses, so two "identical" runs differ. Keep settings in a single structured file or named preset, have every entry point load it, and print the resolved config at the start of each run.
- **Flipping a default is a repo-wide change**: Before changing one, search every harness, build script, and CI option list for duplicated flag registries. Update or delete each copy in the same PR, and confirm from the resolved config that the new default took effect once in each entry point.

## 9. Compounding Knowledge Loop

Each task should make the next one cheaper. Four habits do that without growing the context every agent has to load.

- **1-Line After-Work Look-Back**: Every finished worker report ends with one sentence: *what took the most time or was done twice, why, and what changes so it does not repeat*. The coordinator adds it as one line to an append-only work log. The log is read during periodic reviews, never loaded by default.
- **Rule of Two (Root Mend)**: The first time a waste pattern appears, log it. The second time the same root cause appears, mend it at the root: change the tool, script, skill, or workflow order. Another reminder in the prompt does not count as a mend. At the next periodic review, confirm that it stopped recurring; if it did not, the mend missed the cause.
  - This rule is for wasted effort. A product defect that escaped review is ratcheted into a test the first time ([`review-gates.md`](review-gates.md), **Ratchet escaped bugs into rules**).
- **Immediate Skill Landing**: Once a technique is proven, distill it into a repo skill and land it on the default branch within 24 hours, even if the feature that produced it is still in flight. Use a separate skills-only PR so it does not wait for feature review. The owner's merge approval still applies, unless the project binding grants a standing approval for skills-only PRs.
- **Strict Context-Bloat Cap**: Anything loaded on every turn is paid for on every turn. Keep the always-loaded summary (e.g., a skill's `## Learned` section) to **10 crisp lines or fewer** and move details into `references/`. At the cap, a new line has to replace or merge with an old one. Enforce the cap with a script or CI check where possible.
