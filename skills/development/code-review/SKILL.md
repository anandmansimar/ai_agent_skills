---
name: code-review
description: Run a multi-agent adversarial code review on a GitLab MR—building and validating shared context, independently deriving expected changes vs. auditing MR changes against standards and smells, arbitrating differences, and posting user-approved inline comments with severity tags.
---

# Multi-Agent Code Review

## Phase 1: Context Building & Dual-Layer Validation
1. **Gather Inputs & Spec Sources (Main Agent)**:
   - Fetch the target MR (`glab mr view <id> --comments`, `glab mr diff <id>`, and commit list).
   - Locate the originating spec/requirements in order:
     1. Jira ticket keys (`[A-Z][A-Z0-9]+-[0-9]+`) or issue links in commits/MR description.
     2. Any spec path passed by the user.
     3. Matching spec/ADR files under `docs/` or `specs/`.
   - Discover repo coding standards (`CODING_STANDARDS.md`, `CONTRIBUTING.md`, linter configs, and domain docs).
   - Build a structured **Context Brief** covering:
     - **Goal & Ubiquitous Language**: Domain entities, states, and intent of the change.
     - **Affected Boundaries**: Files, contracts, schemas, and downstream callers.
     - **Standards & Invariants**: Repo coding standards, error handling, concurrency, security, and performance rules.
2. **Iterative Context Consensus Loop**:
   - Spawn **Sub-Agent A (Context Challenger)** with the raw MR metadata, spec, and codebase access—without bias toward accepting the Context Brief blindly.
   - Sub-Agent A checks for missing callers, overlooked edge cases, unstated side-effects, or misunderstood domain rules.
   - If Sub-Agent A flags gaps or disagreements, the Main Agent updates the Context Brief and re-runs Sub-Agent A.
   - Repeat until the Main Agent and Sub-Agent A explicitly reach **Consensus** (cap at 3 iterations; if still split, surface the disputed point to the user).
3. **Independent Final Context Sign-Off**:
   - Once consensus is reached, spawn **Sub-Agent B (Context Gatekeeper)** to audit the agreed Context Brief against the repository one final time.
   - If Sub-Agent B finds a critical flaw, return to Step 2; otherwise, lock the **Final Context Brief**.

## Phase 2: Parallel Analysis & Synthesis
4. **Spawn Two Parallel Sub-Agents** using the locked **Final Context Brief**:
   - **Sub-Agent C (Expected Changes Architect)**: Without looking at the MR implementation details, determine what code changes, validations, edge cases, and tests *should* exist to satisfy the Final Context Brief.
   - **Sub-Agent D (MR Diff Auditor)**: Inspect `glab mr diff <id>` line-by-line against the Final Context Brief, repo standards, and the **Code Smell Baseline** below. Skip anything automated linters/formatters already enforce. Catalogue every change made, standard violation, code smell (labelled as a judgement call), bug, or regression.
5. **Reconcile & Compare Results**:
   - Once both Sub-Agent C and Sub-Agent D finish, spawn **Sub-Agent E (Comparator)** to compare Sub-Agent C's expected changes against Sub-Agent D's audited MR changes.
   - Sub-Agent E classifies items into:
     - **Aligned**: Changes where the MR matches expected design and passes quality checks.
     - **Differences**: Missing requirements/edge cases, unrequested scope creep, standard/smell violations, or design mismatches between Sub-Agent C and the MR.

## Phase 3: Difference Arbitration & User Interaction
6. **Surface & Arbitrate Differences** *(if any exist)*:
   - Present the list of **Differences** clearly to the user.
   - Spawn **Sub-Agent F (Arbiter)** to evaluate each difference independently against the codebase and Final Context Brief, determining which side is right:
     - **Sub-Agent C's approach** (the MR missed something, added scope creep, or has a flaw),
     - **The MR's implementation** (the MR handled it better or accounts for a real constraint Sub-Agent C missed), or
     - **Hybrid / Trade-off** (requires human judgment).
   - Present Sub-Agent F's verdict and reasoning for each difference to the user.
7. **Interactive Triage & Inline Comment Drafting**:
   - Ask the user how they want to flag each validated issue using a **Severity Tag**:
     - `[blocking]` — Must fix before merge (bugs, broken invariants, missing spec requirements).
     - `[suggestion]` — Recommended improvement (design, maintainability, non-trivial code smells).
     - `[question]` — Clarification needed on intent or edge case.
     - `[nit]` — Minor polish (optional).
     - *(or `skip` to ignore)*
   - Draft each selected inline comment using **ASD-STE100 Simplified Technical English** and the codebase's **ubiquitous language** (crisp active voice, one clear observation or action per sentence, exact file path and line number).
   - Format: `<severity-tag> <ASD-STE100 comment text>` (e.g., `[blocking] AuthGateway does not clear the retry counter after a successful refresh. Reset the counter before returning the new AccessToken.`).
8. **Confirm & Post Each Inline Comment to the MR**:
   - For **each individual comment**, display the target file, line number, diff snippet, and exact comment text, and ask:
     `"Post this inline comment to MR !<id> at <file>:<line>? [Y/N/Edit]"`
   - Only after explicit user confirmation (`Y` / `yes`), post an inline line-level discussion via GitLab MCP or `glab api` (`POST /projects/:id/merge_requests/:mr_iid/discussions` with `position[base_sha]`, `position[start_sha]`, `position[head_sha]`, `position[position_type]=text`, `position[new_path]`, and `position[new_line]`). Never post unconfirmed comments.

## Code Smell Baseline (For Sub-Agent D — Judgement Calls Only)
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
