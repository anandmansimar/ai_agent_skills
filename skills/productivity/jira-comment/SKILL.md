---
name: jira-comment
description: Post an ASD-STE100 structured update comment to a Jira ticket from recent commits and GitLab MRs, then optionally transition the ticket status. Use after creating/updating an MR or when asked to update Jira.
---

# Add Jira Ticket Comment & Transition Status

1. **Resolve the Jira Ticket Key**:
   - Extract the Jira ticket key (`[A-Z][A-Z0-9]+-[0-9]+`) from the latest commit header (`git log -1 --pretty=%s`), current branch name, or conversation history.
   - If not found, ask the user for the Jira ticket key before proceeding.
2. **Gather Incremental Change Context**:
   - Inspect the latest commit(s) (`git log -n 5 --oneline`), MR description(s), and MR URL(s) via `glab mr view` or `glab mr list` (including any additional MR links mentioned in the conversation).
3. **Draft the Comment** strictly following the **Jira Comment Style** below.
4. **Review & Confirm Before Posting**:
   - Display the target `<TICKET-KEY>` and the drafted comment to the user.
   - Ask: `"Would you like to add more details before I post this comment to <TICKET-KEY>? (Reply with extra details, or 'No' / 'Post' to publish as-is)"`
   - If the user provides extra details, rewrite them using the **Jira Comment Style**, merge them into the draft, and confirm once more before posting.
5. **Post the Comment**:
   - Publish the comment using the configured Jira MCP tool or CLI (`jira issue comment add <TICKET-KEY> "<comment>"`).
6. **Prompt for Ticket Status Transition**:
   - Fetch the ticket's current status and all available transitions (via Jira MCP tool or `jira issue view` / `jira issue move`).
   - Show the user:
     - **Current status**: `<Current Stage>`
     - **Available transitions**: Numbered list of valid next states (plus an option to keep the current status).
   - Ask: `"Do you want to change the ticket state? Enter a number to transition, or 'No' to keep it in <Current Stage>."`
   - If the user selects a state, transition the ticket and confirm the updated status.

## Jira Comment Style

- **Writing Rules (ASD-STE100 Simplified Technical English)**:
  - Keep sentences concise and direct, with no rigid word count cap.
  - Express one clear action or fact per sentence.
  - Use active voice and simple present or past tense (`"Updated AuthGateway to retry expired tokens"`, not `"AuthGateway was updated so that expired tokens would be retried"`).
  - Avoid filler words, idioms, passive voice, and unnecessary jargon.
  - Use the codebase's **ubiquitous language** (exact domain entity, service, and state names).
- **Formatting Rules (Jira Markup)**:
  - Format section headers as **bold and underlined** (`*+Updates+*`, `*+Blockers+*`, `*+Next Steps+*`).
  - **Updates section**:
    - **Single component** (even if across multiple MRs in that repo/component): Write a short, cohesive paragraph summarizing the incremental changes, with the MR link(s) included inline (`[MR !<id>|<url>]`).
    - **Multiple components** (2 or more distinct components/services): Use bullet points where each bullet covers one component's incremental update and attaches its corresponding MR link(s).
  - **Blockers & Next Steps sections**:
    - Include `*+Blockers+*` and `*+Next Steps+*` **only if applicable**; omit any empty section completely.

### Template Examples

**Single component (paragraph format):**
```text
*+Updates+*
Updated `AuthGateway` to retry expired `AccessToken` requests once before returning `401`, and moved retry tracking into request context to avoid extra `SessionCache` writes ([MR !42|https://example.com...], [MR !43|https://example.com...]).

*+Next Steps+*
* Complete peer review and verify token refresh metrics in staging.
```

**Multiple components (per-component bullet format):**
```text
*+Updates+*
* `AuthGateway`: Added a single retry on expired `AccessToken` responses and moved retry count tracking to request context ([MR !42|https://example.com...]).
* `BillingWorker`: Handled `401` retry delays so scheduled invoice jobs do not time out prematurely ([MR !19|https://example.com...]).

*+Blockers+*
* Waiting on QA environment secrets for `BillingWorker` integration tests.
```
