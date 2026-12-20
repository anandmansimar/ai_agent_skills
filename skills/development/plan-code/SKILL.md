---
name: plan-code
description: End-to-end multi-agent planning and implementation workflow—builds and validates shared context, frames a clear problem statement, validates cross-repo impact and change plans in a loop, applies LLD patterns from anandmansimar/LLD, executes changes per repo via sub-agents, pauses for user approval, and creates MRs using the pull-request skill.
---

# Plan & Implement Code Changes

## Phase 1: Context Consensus Loop & Problem Framing
1. **Build Initial Context (Sub-Agent A — Context Builder)**:
   - Inspect the task prompt, linked Jira ticket (`[A-Z][A-Z0-9]+-[0-9]+`), related specs/docs, existing domain models, callers, and architectural boundaries across all candidate repositories.
   - Produce a structured **Context Brief** using the codebase's **ubiquitous language** (exact domain entities, services, states, and contracts).
2. **Validate Context in a Consensus Loop (Sub-Agent B — Context Challenger)**:
   - Spawn **Sub-Agent B** with raw access to the task, ticket, and repositories to audit Sub-Agent A's Context Brief for missing callers, hidden side-effects, or misunderstood domain rules.
   - If Sub-Agent B flags gaps or disagreements, Sub-Agent A updates the Context Brief and re-submits to Sub-Agent B.
   - Repeat until Sub-Agent A and Sub-Agent B reach explicit **Consensus** (cap at 3 iterations; escalate unresolved disputes to the user).
3. **Frame the Problem Statement (Main Agent)**:
   - Using the locked Context Brief, write a crisp **Problem Statement** in **ASD-STE100 Simplified Technical English** (active voice, one clear fact or goal per sentence, ubiquitous language) defining:
     - **Objective**: What problem is solved and why.
     - **Scope & Boundaries**: What is in scope and what must remain unchanged.
     - **Success Criteria**: Observable behaviors and invariants required when done.

## Phase 2: Cross-Repo Impact & Change Plan Consensus Loop
4. **Identify Affected Repositories & Change Plan (Main Agent / Sub-Agent C — Planner)**:
   - Determine every repository that needs changes, the cross-repo dependency order, and the exact impact on APIs, schemas, configs, and downstream consumers.
   - Draft an initial **Code Change Plan** detailing file-level modifications, edge cases, and test coverage per repository.
5. **Evaluate & Validate the Change Plan in a Loop (Sub-Agent D — Plan Reviewer)**:
   - Spawn **Sub-Agent D** sharing **only** the locked Context Brief, the framed Problem Statement, and repository access (without anchoring on implementation shortcuts).
   - Sub-Agent D audits the proposed Code Change Plan for missing cross-repo impacts, broken invariants, race conditions, or incomplete edge cases.
   - If Sub-Agent D identifies flaws or gaps, revise the Code Change Plan and re-run Sub-Agent D.
   - Repeat until both agree on the **Final Code Change Plan** (cap at 3 iterations; escalate unresolved trade-offs to the user).

## Phase 3: LLD Pattern Alignment
6. **Fetch & Apply LLD Patterns (`anandmansimar/LLD`)**:
   - Inspect the Low-Level Design patterns in `https://github.com` (via local clone if present, `gh repo view` / `gh api`, or fetching the relevant files under `base/` and `easy/`).
   - Map applicable structural, behavioral, or creational LLD patterns from that repository onto the **Final Code Change Plan** so new classes, interfaces, and abstractions follow your established design conventions.
   - Present the finalized **LLD-Aligned Implementation Plan** to the user for quick go-ahead before writing code.

## Phase 4: Per-Repository Parallel Execution & Approved MR Creation
7. **Spawn One Sub-Agent Per Target Repository (Implement & Verify Only)**:
   - Let `R` be the number of affected repositories.
   - Spawn `R` parallel sub-agents (one dedicated sub-agent per repository), passing each sub-agent:
     - The locked Context Brief & Problem Statement
     - Its repository-specific slice of the **LLD-Aligned Implementation Plan**
     - Cross-repo contract definitions so interfaces match across repos
   - Each repository sub-agent must:
     1. Implement the planned code changes cleanly using the repo's ubiquitous language.
     2. Add or update unit/integration tests and run the repo's test/lint suite to verify everything passes.
     3. **Stop before staging, committing, pushing, or creating an MR**, and return a concise summary of modified files, test results, and the proposed branch/commit/MR details.
8. **User Approval Gate Before `pull-request`**:
   - Present the consolidated changes and test results across all repositories to the user.
   - Ask: `"Code changes and tests are complete across <R> repo(s). Do you approve running the pull-request skill to commit, push, and create MRs? [Y/N] (Or specify which repos to proceed with)"`
   - Only after explicit user confirmation (`Y` / `yes`, or for the specific repos approved), have the corresponding sub-agent(s) invoke the **`pull-request` skill** (`anandman/<category>/<slug>` branch, `[<JIRA-TICKET>] - <change description>` commit, force-push confirmation guard, and ASD-STE100 MR description).
9. **Final Consolidated Report**:
   - Summarize the changes applied per repository and list all created/updated GitLab MR URLs (ready for `jira_comment` if desired).
