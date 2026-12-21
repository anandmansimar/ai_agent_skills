---
name: plan-code
description: End-to-end multi-agent planning and implementation workflow—builds and validates shared context (with chronological precedence and verbatim quotes for ticket comments and open MRs), frames a strictly scoped problem statement with an early exit and in-flight scope gate, validates cross-repo impact and change plans in a loop, applies LLD patterns from anandmansimar/LLD (or marks N/A when no pattern applies), executes changes per repo via sub-agents, audits implementation sync against saved artifacts, pauses for user approval, and creates MRs using the pull-request skill.
---

# Plan & Implement Code Changes

## Shared Workspace Artifacts (Compute Once, Reuse Everywhere)
Store each stage's locked output under `.plan-code/<JIRA-TICKET-OR-SLUG>/` (git-ignored / outside target repos) so downstream sub-agents read directly from disk instead of recomputing context or duplicating long prompts:
- `01-context-brief.md` — Locked Context Brief (ubiquitous language, models, callers, boundaries, and **Work State Breakdown** with verbatim quotes)
- `02-problem-statement.md` — Framed Problem Statement (ASD-STE100) with explicit **In Scope / Already Done / Out of Scope** fencing
- `03-change-plan.md` — Validated Final Code Change Plan (strictly scoped to the active delta)
- `04-lld-aligned-plan.md` — Finalized LLD-Aligned Implementation Plan (or `LLD Alignment: N/A`) & cross-repo contracts
- `05-repo-changes/<repo-name>.md` — Per-repo diff summary, modified files, and test output
- `06-sync-audit.md` — Sub-Agent E's sync verification report (pass/drift items)

---

## Phase 1: Context Consensus Loop & Problem Framing
1. **Build Initial Context (Sub-Agent A — Context Builder)**:
  - Inspect the task prompt, linked Jira ticket (`[A-Z][A-Z0-9]+-[0-9]+`) **including the full comment thread in chronological order**, any **open/existing MRs** (diff, description, review comments), related specs/docs, existing domain models, callers, and architectural boundaries across all candidate repositories.
  - Apply **chronological precedence**: the latest ticket comment, MR review comment, or user prompt **overrides** earlier ticket descriptions and specs.
  - Produce a structured **Context Brief** using the codebase's **ubiquitous language** (exact domain entities, services, states, and contracts), including an explicit **Work State Breakdown**:
    - **Already Implemented**: Work covered by an existing branch or open MR (cite MR/commit).
    - **Deferred / Blocked / Out of Scope**: Work explicitly postponed, e.g., to a future milestone or date (include **author, timestamp, and exact verbatim quote** from the overriding comment or prompt—do not paraphrase).
    - **Remaining Active Scope (This Run)**: The strict delta to build now (if narrowed by a comment or prompt, include its **exact verbatim quote**).
  - Write the draft to `01-context-brief.md`.
2. **Validate Context in a Consensus Loop (Sub-Agent B — Context Challenger)**:
  - Spawn **Sub-Agent B** with raw access to the task, ticket (including comments), open MRs, repositories, and `01-context-brief.md` to audit Sub-Agent A's Context Brief for missing callers, hidden side-effects, or misunderstood domain rules.
  - Explicitly challenge **over-scoping**: flag any component, repo, or change included in `Remaining Active Scope` that is already satisfied by an open MR, explicitly deferred in a newer ticket comment, or not strictly required to complete the active delta.
  - Verify that every scope-setting or deferral claim includes an **exact verbatim quote** matching the source comment.
  - If Sub-Agent B flags gaps, over-scoping, paraphrased quotes, or disagreements, Sub-Agent A updates `01-context-brief.md` and re-submits to Sub-Agent B.
  - Repeat until Sub-Agent A and Sub-Agent B reach explicit **Consensus** (cap at 3 iterations; escalate unresolved disputes to the user).
3. **Frame the Problem Statement (Main Agent)**:
  - Read `01-context-brief.md` and write a crisp **Problem Statement** to `02-problem-statement.md` in **ASD-STE100 Simplified Technical English** (active voice, one clear fact or goal per sentence, ubiquitous language) defining:
    - **Objective**: What problem is solved and why.
    - **Scope & Boundaries**: Separate into three explicit lists:
      - **In Scope (Build Now)** (include the exact verbatim quote for any scope-setting comment)
      - **Already Done (Do Not Re-implement)** (cite MR/commit)
      - **Out of Scope / Deferred** (include **author, timestamp, and exact verbatim quote** of the overriding comment)
    - **Success Criteria**: Observable behaviors and invariants required when done.
  - **Early Exit (Zero Code Changes):** If **In Scope (Build Now)** is empty (all work is either **Already Done** or **Deferred / Out of Scope**), **stop immediately**. Write the summary and verbatim citations to `02-problem-statement.md`, report the status to the user (optionally offering to draft a Jira comment via `jira_comment`), and skip Phases 2, 3, and 4 completely.
  - **Scope Gate (when in-flight):** If the ticket has existing comments, an open MR, or any deferred/ambiguous items, pause and show the 3-bullet `02-problem-statement.md` scope summary to the user for a quick `Y/N` confirmation **before** entering Phase 2.

## Phase 2: Cross-Repo Impact & Change Plan Consensus Loop
4. **Identify Affected Repositories & Change Plan (Main Agent / Sub-Agent C — Planner)**:
  - Restrict all planning strictly to **In Scope (Build Now)** items from `02-problem-statement.md`. Do not touch files, components, or repos tied solely to **Already Done** or **Deferred** items.
  - Determine every repository that needs changes, the cross-repo dependency order, and the exact impact on APIs, schemas, configs, and downstream consumers.
  - Draft an initial **Code Change Plan** detailing file-level modifications, edge cases, and test coverage per repository in `03-change-plan.md`.
5. **Evaluate & Validate the Change Plan in a Loop (Sub-Agent D — Plan Reviewer)**:
  - Spawn **Sub-Agent D** passing **only** the paths to `01-context-brief.md`, `02-problem-statement.md`, `03-change-plan.md`, and repository access (without anchoring on implementation shortcuts).
  - Sub-Agent D audits `03-change-plan.md` for missing cross-repo impacts, broken invariants, race conditions, incomplete edge cases, **and any leakage from Already Done or Deferred items**.
  - If Sub-Agent D identifies flaws, gaps, or scope creep, revise `03-change-plan.md` and re-run Sub-Agent D.
  - Repeat until both agree on the **Final Code Change Plan** (cap at 3 iterations; escalate unresolved trade-offs to the user).

## Phase 3: LLD Pattern Alignment
6. **Fetch & Apply LLD Patterns (`anandmansimar/LLD`)**:
  - Inspect the Low-Level Design patterns in `https://github.com/anandmansimar/LLD` (via local clone if present, `gh repo view` / `gh api`, or fetching the relevant files under `base/` and `easy/`).
  - Map applicable structural, behavioral, or creational LLD patterns from that repository onto `03-change-plan.md` so new classes, interfaces, and abstractions follow your established design conventions.
  - **If no pattern applies** (e.g., config updates, minor bug fixes, or non-structural edits), record **`LLD Alignment: N/A`** in `04-lld-aligned-plan.md` with a one-sentence reason instead of forcing an abstraction.
  - Save the finalized plan and cross-repo contract definitions to `04-lld-aligned-plan.md`.
  - Present `04-lld-aligned-plan.md` to the user for quick go-ahead before writing code.

## Phase 4: Per-Repository Parallel Execution, Sync Audit & Approved MR Creation
7. **Spawn One Sub-Agent Per Target Repository (Implement & Verify Only)**:
  - Let `R` be the number of affected repositories.
  - Spawn `R` parallel sub-agents (one dedicated sub-agent per repository), passing each sub-agent file references to:
    - `01-context-brief.md` & `02-problem-statement.md`
    - Its repository-specific slice of `04-lld-aligned-plan.md`
    - Cross-repo contract definitions so interfaces match across repos
  - Each repository sub-agent must:
    1. Implement the planned code changes cleanly using the repo's ubiquitous language.
    2. Add or update unit/integration tests and run the repo's test/lint suite to verify everything passes.
    3. **Stop before staging, committing, pushing, or creating an MR**, write a concise summary of modified files, test results, and proposed branch/commit/MR details to `05-repo-changes/<repo-name>.md`, and return that path.
8. **Post-Implementation Sync Verification (Sub-Agent E — Sync Auditor)**:
  - Spawn **one** lightweight sub-agent (**Sub-Agent E**) passing only the saved artifact paths—do **not** re-run full repo discovery:
    - `01-context-brief.md` (already-computed context)
    - `02-problem-statement.md` (scope, boundaries, and success criteria)
    - `04-lld-aligned-plan.md` (proposed solution, `LLD Alignment: N/A` if marked, & cross-repo contracts)
    - All `05-repo-changes/*.md` files plus read-only access to the actual `git diff` in each target repo
  - Sub-Agent E verifies whether the implemented code changes are in sync with the context and plan:
    - Every required **In Scope (Build Now)** change and success criterion is implemented with no silent omissions.
    - No unintended scope creep, changes to **Already Done / Deferred** items, broken invariants, or deviations from `04-lld-aligned-plan.md` / LLD patterns (treat `LLD Alignment: N/A` as passing).
    - Cross-repo APIs, schemas, and contracts match across all `R` repositories.
    - Ubiquitous language is preserved in new/modified symbols, tests, and docs.
  - Write the verdict (`IN SYNC` or `DRIFT DETECTED` with exact file/line references) to `06-sync-audit.md`.
  - If `DRIFT DETECTED`, route only the affected repo(s) back to Step 7 to fix the drift (cap at 2 fix iterations; escalate unresolved mismatches to the user) before proceeding.
9. **User Approval Gate Before `pull-request`**:
  - Present the consolidated changes, test results, and the `06-sync-audit.md` verdict across all repositories to the user.
  - Ask: `"Code changes, tests, and sync verification are complete across <R> repo(s). Do you approve running the pull-request skill to commit, push, and create MRs? [Y/N] (Or specify which repos to proceed with)"`
  - Only after explicit user confirmation (`Y` / `yes`, or for the specific repos approved), have the corresponding sub-agent(s) invoke the **`pull-request` skill** (`anandman/<category>/<slug>` branch, `[<JIRA-TICKET>] - <change description>` commit, force-push confirmation guard, and ASD-STE100 MR description).
10. **Final Consolidated Report**:
  - Summarize the changes applied per repository, reference the saved workspace artifacts (optional cleanup prompt), and list all created/updated GitLab MR URLs (ready for `jira_comment` if desired).
