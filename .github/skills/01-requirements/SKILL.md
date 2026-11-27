---
name: 01-requirements
description: 'Run Phase 1 Requirements intake. Use when collecting a user story from Jira, Confluence, or a Word document, clarifying it with the user, writing requirements.md, and committing the approved artifact.'
argument-hint: 'Provide a Jira issue, Confluence page, or Word document containing the user story.'
---
# Phase 1: Requirements

## Goal
Create a source-grounded, user-approved `artifacts/01-requirements/requirements.md` and commit only that file.

## Procedure
1. **Gate on a source.** The user must supply or identify a Jira issue, Confluence page, or Word document. If none is provided, ask explicitly for one and stop. Do not infer the story from the project overview or start drafting requirements.
2. **Read and verify access.** For a Jira issue, use the connected Atlassian MCP server's `getJiraIssue` operation with the supplied key, ID, or URL; use Atlassian MCP search when the user gives only descriptive identifying details. For a Confluence page, use Atlassian MCP `getConfluenceContent` with its URL or content ID and request the full body; search Confluence through MCP when only a title or description is known. If the MCP session has no site context, call `getAccessibleAtlassianResources` once and reuse the returned `cloudId`. Read Word documents using workspace file tools. If a source cannot be opened or read, explain the blocker and request accessible content or an export. Do not claim access based only on a URL, key, filename, or summary.
3. **Extract without inventing.** Capture the user problem, goal, actors, expected behavior, acceptance criteria, business rules, constraints, and dependencies when present. Separate source statements from assumptions and open decisions.
4. **Clarify with the user.** Follow [plain-language communication guidance](../../instructions/user-communication.instructions.md). Ask about material ambiguity and missing decisions in everyday language, one decision at a time by default. Explain why it matters and give simple choices or examples where useful. Wait for the answer before follow-ups. Record explicitly unknown or deferred items as open questions rather than filling them in.
5. **Draft the artifact.** Once the user has answered or explicitly deferred the material questions, create `artifacts/01-requirements/requirements.md` from [the template](./assets/requirements-template.md). Add stable IDs and traceability from acceptance criteria to requirements. Preserve any pre-existing file or user changes; resolve conflicts with the user before replacing content.
6. **Review and approval.** Show the document or a clear summary plus the complete artifact for user review. Set status to `Pending approval`. Make requested revisions and request approval again. Only explicit approval of the final contents allows the workflow to continue.
7. **Commit narrowly.** After approval, inspect Git status, stage only `artifacts/01-requirements/requirements.md`, and use a path-limited commit such as `git commit --only -m "docs: add approved requirements" -- artifacts/01-requirements/requirements.md`. Verify the resulting commit contains only that path. Do not amend or otherwise alter unrelated staged or unstaged work. If a safe focused commit is not possible, leave the file intact and explain why.
8. **Report completion.** Give the artifact path, commit identifier if committed, and any open questions or blockers.

## Completion criteria
- A permitted source was actually read.
- Clarifications are answered or transparently recorded as unresolved/deferred.
- The document separates confirmed requirements from assumptions and open questions.
- The user approved the final document.
- Only the requirements artifact was committed, or the reason a commit could not be made is reported.
