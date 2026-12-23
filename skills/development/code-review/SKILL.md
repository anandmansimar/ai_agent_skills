---
name: code-review
description: Run a multi-pipeline adversarial code review on a GitLab MR—using an Orchestrator to run two independent specialist pipelines in parallel (latest Opus and Gemini Neon latest) covering execution, LLD, edge cases, security, memory, time complexity, and readability/codebase friendliness, reconciling findings until singularity, passing through an independent verification layer for scope and sanity checks, segregating related side-effects into must-fix vs. good-to-have, and posting user-approved inline comments or general notes.
---

# Multi-Pipeline Code Review (Dual-Engine Orchestration)

## Core Operating Rules (Enforced Across All Agents)
1. **Strict Scope Discipline**: Before reviewing any line of code, every pipeline must lock the **Defined Scope** (the exact intent, spec/ticket, and contracts touched by the MR). All primary findings and proposed changes must validate strictly against the defined scope. **Do not** raise, fix, or flag pre-existing unrelated issues, refactors, or out-of-scope improvements.
2. **Related Side-Effects Tracking & Segregation**: A **Related Side-Effect** is strictly code *directly impacted by a behavior, schema, or contract change in this MR* (e.g., a downstream caller broken by a new return value, unhandled error state, or invalidated assumption)—**never** a "while we're in this file, let's clean up X" suggestion. If at **any stage** an agent discovers a genuine related side-effect, include it under a dedicated **Related Side-Effects** section, explicitly segregated into:
   - **Must-Fix Side-Effects**: Required fixes where the MR's change breaks, degrades, or leaves a directly impacted component/segment unsafe or inconsistent.
   - **Good-to-Have Side-Effects**: Non-blocking, helpful fixes or hardening in a directly impacted component/segment that are safe to address alongside or shortly after the MR.
3. **Open Question Channel**: Any agent at any stage may pause and surface a question to the user regarding:
   - How the user feels about a design choice or trade-off,
   - Whether something adjacent could/should be improved, or
   - Missing context/requirements needed to finish validation.
   The Orchestrator deduplicates overlapping questions from parallel pipelines, routes them to the user, and feeds the answers back into all active/subsequent pipelines.
4. **No Unconfirmed Posting**: Never post comments or notes to GitLab without first presenting the full consolidated list and receiving explicit user confirmation (`Y`).

---

## Architecture Overview
- **Orchestrator (Main Agent — Current Agent)**: Coordinates MR ingestion, applies the sizing/relevance gate, dispatches independent pipelines in parallel, deduplicates and routes agent questions to the user, reconciles disagreements, spawns additional targeted agents or full pipelines as needed until **singularity** is reached, and enforces loop caps.
- **Pipeline A (Primary Lead — `latest Opus`)**: Builds shared context from scratch and spawns the active specialist sub-agents.
- **Pipeline B (Independent Lead — `Gemini Neon latest`)**: Runs concurrently and independently *without* seeing Pipeline A's output, building its own context and spawning the same active specialist sub-agents.
- **Verification Layer (`Gemini Neon latest` Verifier)**: Independent gatekeeper after Phase 2 that audits the singularity result directly against the raw diff, spec, and Defined Scope—actively checking against correlated model bias—before allowing progression to review presentation.

---

## Phase 1: Orchestrator Setup & Dual Independent Pipelines
1. **Fetch MR, Raw Inputs & Sizing Gate (Orchestrator)**:
   - Fetch `glab mr view <id> --comments`, `glab mr diff <id>`, and the commit list.
   - Locate originating specs/requirements in order:
     1. Jira ticket keys (`[A-Z][A-Z0-9]+-[0-9]+`) or issue links in commits/MR description.
     2. Any spec path passed by the user.
     3. Matching spec/ADR files under `docs/` or `specs/`.
   - Discover repo coding standards (`CODING_STANDARDS.md`, `CONTRIBUTING.md`, linter configs, domain docs).
   - **Sizing & Specialist Relevance Gate**: Determine which of the 7 specialists apply to this MR:
     - **Default (all code changes, infra, trading/hot paths, concurrency, or security-sensitive MRs)**: Enable all 7 specialists.
     - **Narrow/non-logic MRs (docs, config, pure formatting, trivial renames)**: Skip inapplicable specialists (e.g., Memory Leaks, Time Complexity) and state which were skipped and why.

2. **Run Pipelines A & B in Parallel (Isolated Contexts)**:
   Dispatch both leads concurrently from the Orchestrator using the raw MR metadata, diff, and spec sources—**cross-contamination is forbidden** (neither pipeline sees the other's Context Brief, specialist outputs, or report during execution):
   - **Pipeline A (`latest Opus` Lead)**:
     - Builds and locks its own **Pipeline Context Brief** containing:
       - **Defined Scope**: Explicit in-scope goals, contracts, and out-of-scope boundaries.
       - **Ubiquitous Language & Domain Rules**: Entities, state transitions, and invariants.
       - **Affected Boundaries**: Modified files, schemas, and downstream callers.
     - Spawns the enabled **Specialist Sub-Agents** (strictly within the Defined Scope, flagging any directly impacted **Related Side-Effects** as **Must-Fix** or **Good-to-Have**):
       1. **Code Execution & Verification**: Actually executes the code, build, and relevant test suite (or writes/runs targeted verification harnesses) in an isolated worktree or temp directory to prove behavior and catch runtime failures without clobbering Pipeline B.
       2. **Low-Level Design (LLD)**: Evaluates architecture, abstractions, modularity, contract design, state management, and adherence to repo patterns.
       3. **Edge Cases**: Probes boundary conditions, error paths, partial failures, concurrency/race states, and invalid inputs.
       4. **Security**: Audits for vulnerabilities, injection, auth/permission flaws, secrets leakage, unsafe parsing, and untrusted input handling.
       5. **Memory Leaks & Optimization**: Checks allocations, ownership/lifetimes, resource cleanup, buffer growth, unnecessary copies, and cache efficiency.
       6. **Time Complexity & Performance Optimization**: Analyzes algorithmic complexity, hot paths, redundant work, lock contention, and I/O overhead.
       7. **Human Readability & Codebase Friendliness**: Reviews naming, clarity, cognitive load, adherence to local conventions, and the **Code Smell Baseline** (judgement calls only; skip what linters enforce).
     - Compiles **Pipeline A's Consolidated Report** (in-scope findings, segregated related side-effects, evidence, severity, and any open questions for the user).
   - **Pipeline B (`Gemini Neon latest` Lead — Independent Pass)**:
     - Builds its own **Pipeline Context Brief** (Defined Scope, Ubiquitous Language & Domain Rules, Affected Boundaries).
     - Spawns the same enabled **Specialist Sub-Agents** strictly within the Defined Scope (using its own isolated worktree or temp directory for **Code Execution & Verification**, and flagging any directly impacted **Related Side-Effects** as **Must-Fix** or **Good-to-Have**).
     - Compiles **Pipeline B's Consolidated Report** (in-scope findings, segregated related side-effects, evidence, severity, and any open questions for the user).

---

## Phase 2: Reconciliation & Singularity Loop
3. **Reconcile Results (Orchestrator)**:
   - Compare Pipeline A and Pipeline B across:
     - **Scope & Context Alignment**: Do both pipelines agree on the Defined Scope and invariants?
     - **Agreed Findings**: Issues caught by both pipelines (high confidence).
     - **Disputed / Single-Pipeline Findings**: Issues found by only one pipeline, conflicting recommendations, or contradictory execution results.
     - **Related Side-Effects**: Merge and deduplicate any directly impacted side-effects discovered across all agents, ensuring each is classified as **Must-Fix** or **Good-to-Have** (and dropping any "while we're here" cleanups).
     - **Agent Questions**: Deduplicate and consolidate any questions raised by either pipeline and ask the user before proceeding if answers affect the verdict.

4. **Drive to Singularity**:
   - The Orchestrator may spawn **as many additional targeted sub-agents or full re-review pipelines as necessary** to verify disputed claims, re-run execution checks, resolve conflicting trade-offs, and eliminate false positives.
   - Repeat reconciliation until all substantive disagreements are resolved (or explicitly escalated to the user as a human trade-off) and **singularity** is achieved.
   - Filter out anything outside the **Defined Scope** (keeping only genuine directly impacted **Related Side-Effects** segregated into **Must-Fix** vs. **Good-to-Have**).

---

## Phase 3: Independent Scope & Sanity Verification (`Gemini Neon latest`)
5. **Run the Verification Layer** *(Loop Cap: max 2 rejections back to Phase 2)*:
   - Spawn an independent **`Gemini Neon latest` Verifier Agent** with the raw MR metadata/diff, the originating spec, the locked **Defined Scope**, and the reconciled **Singularity Report** from Phase 2 (including the segregated **Related Side-Effects**).
   - **Bias Guard**: The Verifier must evaluate every finding strictly against the raw diff and originating spec—do **not** favor Pipeline B's framing. For any disputed single-pipeline item originating from Pipeline A, verify it directly against code/evidence; for any item originating from Pipeline B, apply extra skepticism for false positives.
   - The Verifier checks three things:
     1. **Scope Fidelity**: Confirm what the exact scope of changes was and verify every primary finding matches that scope and the MR's stated intention.
     2. **Coherence & Sanity**: Confirm that the reconciled result after singularity makes technical sense, contains no contradictions, and accurately separates **Must-Fix** vs. **Good-to-Have** directly impacted related side-effects.
     3. **No Scope Creep**: Confirm no unrelated pre-existing issues or "while we're here" refactors leaked into the review comments.
   - **Verdict**:
     - **PASS**: Advance to Phase 4.
     - **REJECT (Out of Scope / Doesn't Make Sense)**: Return the specific flagged items and reasoning **back to Phase 2** for re-reconciliation.
     - **Max-Bounce Exit (After 2 Rejections)**: Do **not** loop further. Advance to Phase 4 and present any still-disputed borderline items to the user as `[question]` items requiring human judgment.

---

## Phase 4: Review Presentation & User-Approved Posting
6. **Draft All Comments**:
   - Assign a **Severity Tag** to each validated finding:
     - `[blocking]` — Must fix before merge (bugs, failing execution, security flaws, broken invariants, missing in-scope requirements, **Must-Fix** related side-effects).
     - `[suggestion]` — Recommended improvement (LLD, memory/time optimization, non-trivial code smells, **Good-to-Have** related side-effects).
     - `[question]` — Clarification needed on intent, trade-off, edge case, or unresolved Phase 3 max-bounce item.
     - `[nit]` — Minor polish (optional).
   - Write each comment using **ASD-STE100 Simplified Technical English** and the codebase's **ubiquitous language** (crisp active voice, one clear observation or action per sentence, exact file path and line number).
   - Format: `<severity-tag> <ASD-STE100 comment text>`
   - **Placement Type**:
     - **Inside MR diff**: Mark as `inline` discussion (`<file>:<line>`).
     - **Outside MR diff** (e.g., a directly impacted related side-effect in an unmodified caller/file): Mark as `general-note` referencing `<file>:<line>`.

7. **Present All Comments & Confirm Posting**:
   - Present the **entire list of proposed review comments** together in one clear summary before posting anything—grouped cleanly into:
     1. **In-Scope Review Findings**
     2. **Related Side-Effects — Must-Fix**
     3. **Related Side-Effects — Good-to-Have**
   - For each item, show:
     - Target `<file>:<line>` and placement (`inline` or `general-note`)
     - Diff snippet (or relevant code snippet for `general-note` items)
     - Severity tag and exact comment text
     - Originating specialist area(s) (e.g., Execution, Security, Memory, LLD)
   - Ask the user directly:
     `"Post these review comments to MR !<id>? [Y/N]"` (also allowing the user to request edits or drop specific items before answering `Y`).
   - Only after explicit `Y` / `yes` confirmation:
     - For `inline` items: post via GitLab MCP or `glab api` (`POST /projects/:id/merge_requests/:mr_iid/discussions` with `position[base_sha]`, `position[start_sha]`, `position[head_sha]`, `position[position_type]=text`, `position[new_path]`, and `position[new_line]`).
     - For `general-note` items (lines outside the MR diff): post as a general MR note via `glab api` (`POST /projects/:id/merge_requests/:mr_iid/notes` with `body` referencing `<file>:<line>`).

---

## Code Smell Baseline (For Specialist #7 — Judgement Calls Only)
Repo standards always override these heuristics; suppress any smell endorsed by repo conventions:
- **Mysterious Name**: Name does not reveal intent → rename for clarity.
- **Duplicated Code**: Same logic shape repeated across hunks/files → extract shared helper.
- **Feature Envy**: Method accesses another object's data more than its own → move closer to the data.
- **Data Clumps**: Same fields/params travel together repeatedly → group into a domain type.
- **Primitive Obsession**: Raw primitive/string used instead of a domain concept → introduce a small type.
- **Repeated Switches**: Same type-dispatch cascade repeated → replace with polymorphism or lookup map.
- **Shotgun Surgery**: One logical change forces scattered edits across many unrelated files → consolidate.
- **Divergent Change**: One module edited for unrelated reasons → split responsibilities.
- **Speculative Generality**: Unused abstractions/hooks added for unrequested future needs → remove and inline.
- **Message Chains**: Deep `a.b().c().d()` traversal → encapsulate behind one method on the direct collaborator.
- **Middle Man**: Wrapper class/function that only delegates → call target directly.
- **Refused Bequest**: Subclass ignores most inherited behavior → replace inheritance with composition.
