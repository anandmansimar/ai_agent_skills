---
name: jira-batch-update
description: Fetch all Jira issues assigned to the current user, let the user select tickets via a tickable checklist, and run the jira_comment skill across selected tickets using parallel sub-agents (up to 3). Use when asked to review or bulk-update assigned Jira tickets.
---

# Batch Jira Ticket Update

1. **Fetch Assigned Issues**:
   - Query Jira for open issues assigned to the current user (`assignee = currentUser() AND statusCategory != Done ORDER BY updated DESC`) using the Jira MCP tool or CLI (`jira issue list -a $(jira me) --status ~Done`).
   - If no active issues are assigned, inform the user and stop.

2. **Present Tickable Selection List**:
   - Display the fetched issues as an interactive multi-select / tickable checklist showing `<TICKET-KEY>`, current `<Status>`, and `<Summary>`:
     ```markdown
     Select the tickets you want to update:
     - [ ] **PROJ-101** `[In Progress]` — Add token refresh retry in AuthGateway
     - [ ] **PROJ-104** `[In Review]` — Fix invoice timeout in BillingWorker
     - [ ] **PROJ-109** `[To Do]` — Update webhook signature validation
     ```
   - Wait for the user to confirm which tickets are selected. If none are selected, stop gracefully.

3. **Gather Context for Selected Tickets**:
   - Before spawning workers, check local git branches (`git branch -a`), recent commits (`git log --all -n 20 --oneline`), and open GitLab MRs (`glab mr list --assignee=@me`) to map matching commits and MR URLs to each selected `<TICKET-KEY>`.

4. **Spawn Sub-Agents (`min(3, N)` concurrency)**:
   - Let `N` be the number of selected tickets.
   - Spawn `min(3, N)` sub-agents to process the selected tickets concurrently (queuing remaining tickets if `N > 3` so at most 3 sub-agents run at once).
   - Pass each sub-agent:
     - Its assigned `<TICKET-KEY>`
     - The matched git commits, MR descriptions, and MR URLs
     - Instructions to execute the **`jira_comment` skill** end-to-end (drafting in ASD-STE100 Simplified Technical English with ubiquitous language, confirming details, posting the comment, and offering the status transition).

5. **Consolidate Final Summary**:
   - Once all sub-agents finish, present a concise status table showing each `<TICKET-KEY>`, whether the comment was posted, and any ticket status change applied.

## Execution Rules
- **No Unconfirmed Writes**: Each sub-agent must still follow `jira_comment`'s confirmation step before posting a comment or changing a ticket's status.
- **Missing Git/MR Context**: If a selected ticket has no matching local commits or open MRs, the sub-agent must ask the user for the incremental update details before drafting the comment.
