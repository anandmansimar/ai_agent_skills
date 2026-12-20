---
name: pull-request
description: Stage relevant changes, create a clean commit, push the branch, and open a GitLab MR with a structured description. Use when asked to commit to existing MR or create an MR.
---

# Create GitLab MR

1. Inspect `git status`, current branch, default branch, and `git diff`.
2. If on the default branch (or any branch not starting with `anandman/`), create a new branch following the **Branch Style** below. If already on a valid `anandman/...` branch, stay on it.
3. Stage only relevant changes; never stage secrets, credentials, or large generated artifacts.
4. Create one commit strictly following the **Commit Style** below. Do not use `--no-verify`.
5. Push with `git push -u origin HEAD`.
   - If the push is rejected due to non-fast-forward history (e.g., after an amend or rebase), stop and ask the user: `"Do you want to force push? [Y/N]"`
   - Only if the user explicitly confirms (`Y` / `yes`), run `git push --force-with-lease -u origin HEAD`. Never force-push to the default branch (`main`/`master`).
6. Check if an MR already exists for the branch via `glab mr list --source-branch <branch>`. If one exists, update or report its URL instead of duplicating.
7. Otherwise, create the MR with `glab mr create` following the **MR Description Style** below.

## Branch Style
- **Format**: `anandman/<category>/<slug>`
- **Allowed categories**:
  - `feature` — new functionality
  - `bugfix` — defect or regression fixes
  - `misc` — refactors, chores, docs, tests, CI
- **Slug rules**: Lowercase kebab-case (`a-z`, `0-9`, `-`), 2–5 words summarizing the change (e.g., `anandman/feature/PROJ-123-add-token-refresh` or `anandman/feature/add-token-refresh`).

## Commit Style
- **Format**: `[<JIRA-TICKET>] - <change description>` (e.g., `[PROJ-123] - add token refresh retry`)
- **Ticket Resolution**:
  - Extract `<JIRA-TICKET>` (`[A-Z][A-Z0-9]+-[0-9]+`) from the branch name or conversation context.
  - If no Jira ticket code is found, ask the user for it before committing.
- **Rules**:
  - Use imperative, lowercase mood in the description (`add`, `fix`, `update`, not `added`, `fixes`).
  - Keep the header under 72 characters; no trailing period.
  - Add a body only if the "why" is non-obvious, separated by a blank line and wrapped at 72 chars.
  - Include `BREAKING CHANGE: <description>` in the footer if public APIs or contracts break.

## MR Description Style
- **Writing Rules (ASD-STE100 Simplified Technical English)**:
  - Keep sentences crisp and direct, with no rigid word count cap.
  - State one fact or action per sentence.
  - Use active voice and simple present tense (`"The service validates the token"`, not `"The token is validated by the service"`).
  - Avoid filler words, idioms, passive constructions, and noun clusters.
  - Use the codebase's **ubiquitous language** (exact domain entity, service, and state names used in the repo's models, schemas, and docs).
- **Sections (include only if applicable; omit any empty section completely)**:
  - `### Changes` — What changed in the system and why.
  - `### Challenges` — Technical constraints or edge cases encountered during implementation.
  - `### Key Decisions` — Trade-offs made and the reason for the selected approach.
  - `### Side-Effects` — Downstream impacts on other modules, APIs, migrations, or config.
