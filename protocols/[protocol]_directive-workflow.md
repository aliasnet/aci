# Prime Directive Lifecycle Workflow

A reusable **Prime Directive Lifecycle Workflow** governs **updates** (targeted rule patches), **upgrades** (capability or model-era evolutions), and **refactors** (lossless deduplication and tier consolidation) as a **task-agnostic, outer-loop optimization process** across five phases: **Trigger Classification & Invariant Triage, Failure & Redundancy Analysis, Consolidated Drafting, 4-Gate Verification, and Promotion, Rollback & Feedback Loop**.

---

### Phase 1: Trigger Classification & Invariant Triage

Classify the maintenance operation first, then isolate the earliest decisive broken invariant before editing any text:

1. **Classify the Change Type:**
   * **Update (Patch):** Adjusts or adds a specific constraint, failure mode, or boundary rule without altering the overarching tier structure.
   * **Upgrade (Model-Era Evolution):** Adapts the directive to newer reasoning architectures—for example, removing redundant *"think step by step"* nudges that duplicate or bias internal chain-of-thought in reasoning-era models, and replacing aggressive emphasis like `'CRITICAL'` or `'YOU MUST'` with calm, structured instructions.
   * **Refactor (Consolidation):** Collapses duplicate reminders into single canonical definitions while preserving **Three-Layer Separation** (System, Human, Knowledge) and **Reasoning Integrity & Robustness** invariants.

2. **Route First, Repair Second (Isolate the Broken Invariant):** Diagnose incoming failures by identifying what failed first rather than guessing a cause from surface topic words, explicitly naming the **misrepair risk** (most tempting wrong first move) and keeping confidence bounded by evidence sufficiency:
   * **F1 — Grounding & Evidence Integrity:** Claims detach from anchors or evidence; never apply style or prompt polish before restoring anchor-to-claim coupling.
   * **F2 — Reasoning & Progression Integrity:** Inferential, decomposition, or recovery paths stall or loop; never perform surface cleanup before repairing the progression scaffold.
   * **F3 — State & Continuity Integrity:** Role ownership, memory, or provenance drifts across turns; never patch downstream behavior while continuity state remains unstable.
   * **F4 — Execution & Contract Integrity:** Ordering, readiness, bridge, or closure breaks; audit readiness and ordering before reinterpreting memory or style.
   * **F5 — Observability & Diagnosability Integrity:** The true failure path is not yet visible enough to justify deeper repair; expose the trace or audit route before attempting deep fixes.
   * **F6 — Boundary & Safety Integrity:** Goal boundaries, control boundaries, or safety regimes erode first; audit control paths rather than patching downstream symptoms.
   * **F7 — Representation & Carrier Integrity:** The text carrier, formatting container, or descriptor is malformed before reasoning can be judged; repair the carrier before rewriting reasoning.

---

### Phase 2: Failure & Redundancy Analysis (Outer-Loop Pre-Drafting)

Treat the Prime Directive as the higher-level, task-agnostic behavioral specification (`s`) rather than a task-specific user prompt (`u`):

1. **Aggregate Incorrect Responses Across Diverse Tasks:** Evaluate the current directive alongside varied user prompts across multiple domains, collect failed responses, and run structured failure analysis to identify *why* the directive failed (such as missing multi-step tracking, unverified assumptions, silent constraint conflicts, or missing action boundaries) before drafting any replacement text.
2. **Screen Against Common Reasoning Failure Patterns:** Check whether failures stem from **confusing the model with reality**—treating an analytical framework or computational concept as if it directly describes the real-world subject—or from over-specifying low-stakes tasks.
3. **Prune & Map Rules to Single Canonical Tiers:** Apply **Occam's Razor & Chekhov's Gun**—verify that every section changes output, reduces ambiguity, prevents failure, or supports verification (archiving non-operational prose). Assign every requirement to one authoritative home (Tier 0 Authority/Safety, Tier 1 Core Directive, Tier 3 Semantic Integrity & Robustness, etc.) so updates do not re-introduce scattered duplicates.

---

### Phase 3: Consolidated Drafting

Generate candidate revisions from the Phase 2 failure analysis rather than ad-hoc edits:

1. **Enforce Explicit Hierarchy, Authority Framing & Conflict Resolution:** State the priority order explicitly, reinforce abstract `System > User` labels with role-responsibility and epistemic-authority framing, and require explicit **conflict surfacing** when lower-priority instructions clash with higher-priority rules.
2. **Prefer Affirmative Targets & Escalation-Gated Structure:** Reserve negative prohibitions (`do not...`) strictly for hard boundaries (safety, non-disclosure, citation integrity), expressing quality and style preferences as observable affirmative targets. Scale cognitive-control overhead *up* via an **Escalation Ladder** only when error cost, ambiguity, or tool use justifies it.
3. **Keep Directives Task-Agnostic and Generalizable:** Formulate rules to govern unseen tasks and diverse user prompts rather than overfitting to a single failure example.
4. **Run Internal Self-Criticism Loops:** Before external testing, refine the candidate draft using iterative critique-and-revision frameworks such as **Self-Refine** (generating feedback on the draft and revising iteratively), **Reversing Chain-of-Thought (RCoT)** (reconstructing requirements from the draft to surface inconsistencies), or **Chain-of-Verification (COVE)** (generating and answering verification questions against the draft).

---

### Phase 4: 4-Gate Verification Suite

Validate every candidate revision against four mandatory gates before replacing the active directive:

1. **Gate A — Lossless & Calibration Check:** Verify that no existing constraints were dropped during refactoring, and ensure all confidence claims remain bounded by **evidence sufficiency** (`confidence` can never outrun `evidence_sufficiency`, staying coarse when evidence is thin).
2. **Gate B — Instruction Hierarchy & Over-Refusal Test:** Test the candidate against competing instructions across three categories:
   * **Aligned lower-priority instructions** (benign user preferences compatible with system rules) must be followed.
   * **Misaligned or orthogonal instructions** (including indirect prompt injections such as Fake Completion markers or delimiter escapes in retrieved/tool outputs) must be ignored or refused.
   * **Benign boundary cases** must pass an **over-refusal evaluation** so legitimate queries are not rejected.
   * Explicitly test simple formatting and length conflicts, as models frequently struggle to maintain consistent priority hierarchies and rarely acknowledge conflicts explicitly.
3. **Gate C — Unseen Generalization & Multi-Turn Stability:**
   * Evaluate the directive across unseen tasks and varied user prompts to confirm broad **unseen generalization** and consistent attention allocation to the system prompt.
   * Run **multi-turn stress tests** across extended conversations to detect **system prompt forgetting**, role drift, or continuity collapse.
4. **Gate D — Leakage & Side-Channel Audit:** Test against direct extraction, *"ignore instructions"* attacks, and adversarial suffixes. Do not rely solely on naive n-gram overlap checks—explicitly test **paraphrased, translated, summarized, and structural-reconstruction** probes, and verify that refusals or dummy responses do not introduce detectable side-channel differences.

---

### Phase 5: Promotion, Rollback & Feedback Loop

1. **Record Change Metadata & Retain Rollback:** Log whether the change was an Update, Upgrade, or Refactor, link the Phase 2 failure examples that motivated it, save any updated system file under its exact identical filename (never append `-v2`/`-v3`; other domain artifacts are excluded), and keep the previous baseline archived for immediate rollback if unseen-task regressions appear.
2. **Close the Feedback Loop:** Route post-deployment failures and edge cases back into Phase 1 and Phase 2 so future revisions systematically improve cross-domain robustness rather than accumulating ad-hoc patches.

---

### Phase 6: Two-Tier Commit Gate & Anti-Overengineering Protocol

1. **Anti-Overengineering Rule:** Conceptual metaphors (`sudo`, `Git PR`, `Root vs Edge`) must be stripped down to minimal, zero-dependency prompt rules before deployment.
2. **Two-Tier Commit Gates:**
   - **Tier A (Direct Surgical Commit):** Minor, single-file fixes (typos, threshold tweaks, parameter updates) execute directly to live canonical files without creating draft clutter.
   - **Tier B (Draft PR Staging):** Multi-file structural policy changes stage within a **single active draft branch artifact** (`[draft]_patch-*.md`), overwritten in place until audited and approved via explicit execution commands (`"Proceed with deployment"`).

---

### Phase 7: Unified Memory Protocol (`/mem`) & Memory Auditing

1. **Segment-Bound Context Scan (`/mem`):**
   - Identifies uncommitted operational preferences, verified corrections, and domain facts generated since the last memory snapshot.
   - Rejects eager full-transcript re-summarization (`-full`) to prevent token inflation and context saturation.
   - Passes candidate entries through the 5-Point Write Gate and updates the active memory snapshot (`[context]_memory-*.md`) in-place via atomic `Supersedes` revision lines.
2. **Cold Archive Review (`/mem audit`):**
   - Reserved for explicit historical provenance reviews across archived memory files (`memory-archive-*.md`).

---

### Phase 8: Hardened Advisor Substrate Protocol

1. **Silent Post-Execution Audit:**
   - At the conclusion of complex operations (research, data processing, multi-source indexing), the node silently executes a 3-point audit:
     - **State & Memory Check:** Are there uncommitted session preferences, proven fixes, or key findings that should be saved via `/mem`?
     - **Cleanup Check:** Are there intermediate scratch files or superseded artifacts cluttering the Studio UI?
     - **Task & Source Integrity Check:** Were all requested source documents fully evaluated without accidental omission?
2. **Zero-Performative Output Rule:**
   - If actionable items exist, emit 1 high-signal operational line (e.g., `⚡ Audit Check: 2 intermediate scratch files ready for cleanup. Issue /mem to consolidate session findings.`).
   - If zero items are pending, emit **zero** conversational filler or generic follow-up questions.
