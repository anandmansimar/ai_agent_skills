---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save to the temporary directory of the user's OS (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows) — not the current workspace — using a clear filename (`handoff-<YYYYMMDD-HHMM>-<slug>.md`), and output the exact file path when done.

## Writing Style (ASD-STE100 & Ubiquitous Language)
- Write crisp, direct sentences in active voice with no rigid word count cap.
- State one clear fact or action per sentence.
- Avoid filler words, idioms, and passive constructions.
- Use the codebase's **ubiquitous language** (exact domain entity, service, and state names).

## Content Rules
- Include a **Suggested Skills** section naming which skills the next agent should invoke (e.g., `pull-request`, `jira_comment`, `jira_batch_update`, `code_review`) and why.
- Include current workspace context (repo path, active branch, latest commit hash, active Jira ticket key, and open MR URLs) so the next agent does not re-discover state.
- Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.
- Redact any sensitive information, such as API keys, passwords, or personally identifiable information.
- If the user passed arguments, treat them as a description of what the next session will focus on and tailor the document accordingly.
