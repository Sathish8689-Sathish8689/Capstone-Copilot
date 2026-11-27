---
name: Requirements
description: Start Phase 1 by turning a Jira issue, Confluence page, or Word user story into approved requirements.
argument-hint: "Provide the source or identify its location."
agent: Requirements
---
Run the Phase 1 Requirements workflow using the supplied user story.

First verify that the user provided a Jira issue, Confluence page, or Word document. If not, ask explicitly for one and stop. Read Jira issues and Confluence pages through the connected Atlassian MCP server; read Word documents with workspace file tools. If the Atlassian MCP session has no site context, obtain the accessible resources once and reuse the returned `cloudId`. Read the source before asking focused clarification questions. Wait for the user's answers before drafting. Then create `artifacts/01-requirements/requirements.md`, show it for approval, and commit only that file after the user approves its final contents. Follow the [Requirements agent](../agents/requirements.agent.md) and [Phase 1 skill](../skills/01-requirements/SKILL.md).
