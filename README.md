# Agentic SDLC Pipeline

An eight-phase software delivery pipeline built with GitHub Copilot in VS Code. It takes an approved user story from requirements through design, implementation, review, verification, and pull request preparation.

The **Agentic SDLC Orchestrator** coordinates the phase agents. It asks for human approval at each phase and is instructed to continue to the next phase after approval, without requiring you to select each agent manually. The pipeline does not merge or approve its own pull requests.

## How It Works

```mermaid
flowchart TD
    Source[Jira issue, Confluence page, or Word document] --> P1[1. Requirements]
    P1 --> A1{Human approval}
    A1 --> P2[2. Architecture]
    P2 --> A2{Human approval}
    A2 --> P3[3. Design Review]
    P3 --> A3{Human approval}
    A3 --> P4[4. Implementation Planning]
    P4 --> A4{Plan and scope approval}
    A4 --> P5[5. Implementation]
    P5 --> A5{Human approval}
    A5 --> P6[6. Code Review]
    P6 --> A6{Human approval}
    A6 --> P7[7. Verification]
    P7 --> A7{Human approval}
    A7 --> P8[8. Pull Request]
    P8 --> Publish{Confirm commit, push, and PR}
    Publish --> Review[Human PR review]
```

At each approval point, the orchestrator presents the result and waits. It also pauses for missing inputs, unresolved decisions, failed checks, or other blockers. Approval of one phase is not approval for later code changes or publication.

The orchestrator records progress, decisions, approvals, and blockers in `artifacts/orchestration/run-state.md`. When resuming, it is instructed to reread the current artifacts and continue from the first incomplete or unapproved phase. If requirements or design change, affected later phases may need to be reviewed again.

## Pipeline Architecture

```mermaid
flowchart LR
    User[User] <--> Chat[VS Code Copilot Chat]
    Chat <--> Orchestrator[Orchestrator agent]
    Orchestrator --> Agents[Eight phase agents]
    Agents --> Skills[Skills and templates]
    Agents --> Guidance[Instructions]
    Agents <--> Artifacts[Phase artifacts and run state]
    Agents <--> Project[Implementation project and tests]
    Agents <--> Atlassian[Atlassian MCP: Jira and Confluence]
    Agents <--> GitHub[Git and GitHub]
```

| Part | Responsibility |
| --- | --- |
| Orchestrator | Coordinates phase agents, approval requests, blockers, and run state. |
| Agents | Carry out the work for an individual phase. |
| Prompts | Provide reusable entry points for the orchestrator or a specific phase. |
| Instructions | Guide behavior, artifact quality, safety, and plain-language communication. |
| Skills and templates | Provide phase procedures and reusable document structures. |
| Artifacts | Store requirements, decisions, review findings, verification evidence, and PR drafts. |
| MCP, Git, and project tools | Provide access to external stories, the implementation, tests, and GitHub when configured. |

These are Copilot instructions and templates, not a separately installed pipeline service. Actual tool availability, permissions, and behavior depend on your VS Code and Copilot configuration. Human review remains necessary; the instructions do not guarantee that generated code or artifacts are correct.

## Phases And Deliverables

| Phase | Agent | Main output | Key approval or gate |
| --- | --- | --- | --- |
| 1. Requirements | Requirements | `artifacts/01-requirements/requirements.md` | Provide a story source, answer questions, and approve the final requirements before the scoped commit. |
| 2. Architecture | Architecture | `artifacts/02-architecture/architecture.md` | Approve the proposed design and address decisions that block progress. |
| 3. Design Review | Design Review | `artifacts/03-design-review/design-review.md` | Review findings and approve decisions or corrections. |
| 4. Implementation Planning | Implementation Planning | `artifacts/04-implementation-planning/impl-plan.md` | Approve the plan and the specific work to implement. |
| 5. Implementation | Implementation | `artifacts/05-implementation/implementation-report.md` and approved code changes | Only approved, unblocked work is implemented; review the result. |
| 6. Review | Code Review | `artifacts/06-review/code-review.md` | Initial code review is read-only; approve specific fixes before code is changed. |
| 7. Verify | Verification | `artifacts/07-verify/verification-report.md` | Run applicable checks and assess the identified output document; approve fixes after findings are reported. |
| 8. Pull Request | Pull Request | PR description, changelog entry, and preflight under `artifacts/08-pr/` | Review and verification gates must be satisfied; confirm any commit, push, and PR creation. |

The paths above are the standard locations in the phase workflows. Some runs may use distinct names; check the current run state and artifacts rather than assuming an existing document is approved or up to date.

## Folder Structure

```text
.
|-- .github/
|   |-- agents/                 # Orchestrator and phase agents
|   |-- prompts/                # Reusable Copilot prompts
|   |-- instructions/           # Workflow and communication guidance
|   |-- skills/                 # Phase procedures and templates
|   |   |-- 01-requirements/
|   |   |-- 02-architecture/
|   |   |-- 03-design-review/
|   |   |-- 04-implementation-planning/
|   |   |-- 05-implementation/
|   |   |-- 06-review/
|   |   |-- 07-verify/
|   |   |-- 08-pr/
|   |   `-- sdlc-orchestrator/
|   `-- hooks/                  # Reserved for hooks if configured
|-- artifacts/
|   |-- 01-requirements/
|   |-- 02-architecture/
|   |-- 03-design-review/
|   |-- 04-implementation-planning/
|   |-- 05-implementation/
|   |-- 06-review/
|   |-- 07-verify/
|   |-- 08-pr/
|   `-- orchestration/          # Run state when a run is initialized
`-- docs/                       # Phase documentation and templates
```

Existing artifacts may belong to earlier runs. Review their source, status, and approval evidence before reusing them. Git does not track empty directories.

## Prerequisites

- **VS Code and GitHub Copilot:** A current VS Code installation with Copilot Chat enabled, a signed-in account, and access to custom agents, prompt files, skills, and agent tools in your environment.
- **Story source:** A Jira issue, Confluence page, or accessible Word document. Phase 1 asks for one if none is supplied.
- **Atlassian MCP:** For Jira or Confluence, configure and authenticate a connected Atlassian MCP server named `atlassian-mcp`, as referenced by the Requirements agent. Your account must be able to read the supplied issue or page. A Word source does not require Atlassian MCP; it must be accessible and readable by the available document tools.
- **Implementation project:** An accessible application folder, its dependencies, and the commands needed to build and test it. The pipeline itself does not prescribe an application language or install that project's dependencies.
- **Git:** A configured Git repository and identity are needed for the Phase 1 requirements commit and for a PR. The implementation repository must contain the intended changes and have an identifiable base branch and remote.
- **GitHub:** For PR submission, access to the intended GitHub repository and an authenticated GitHub integration or GitHub CLI are required. Repository permissions must allow the requested push and PR actions.
- **Review and verification inputs:** The implementation path and final output document must be identifiable; Phase 7 checks both code and document quality.

Keep credentials in an appropriate secret store or authenticated tool configuration, not in pipeline artifacts or source control. Available integrations and organizational policies may require additional setup or permissions.

## Setup

1. Open this pipeline folder in VS Code and sign in to GitHub Copilot.
2. Confirm Copilot Chat can see the workspace's custom agents and prompts. Select **Agentic SDLC Orchestrator** in the agent picker, or use the `sdlc-orchestrator` prompt from Chat. If it is not listed, check that workspace customization and agent tools are enabled for your VS Code/Copilot version.
3. If using Jira or Confluence, configure and authenticate the `atlassian-mcp` server in VS Code's MCP settings. Confirm the server is running and your account can access the story. Do not paste credentials into chat or this repository.
4. Open or identify the implementation project and make sure its build and test tools are available. For verification, identify the final output document to assess.
5. Before requesting a PR, confirm the implementation is in the intended Git repository, with the correct GitHub remote, base branch, permissions, and authentication. The workflow will stop if these are unavailable; it does not initialize a repository automatically.

## Start Or Resume A Run

1. In Copilot Chat, select **Agentic SDLC Orchestrator**, or run the `sdlc-orchestrator` prompt.
2. To start, provide a Jira issue key or URL, a Confluence page URL, or the path to a Word document. For example: `Start the pipeline using Jira issue PROJECT-123.`
3. Answer the questions in chat. The agents are instructed to use plain language, explain why a decision matters, and ask one decision at a time by default.
4. Review each phase's output and explicitly approve it before the pipeline continues. For implementation or fixes, approve the specific scope; for publishing, confirm the relevant commit, push, and PR actions separately.
5. To resume, select the orchestrator again and ask it to resume the existing run. It should inspect the run state and current artifacts before continuing. Tell it which project or run you mean if more than one exists.

You can also select an individual phase agent or prompt for a focused task, subject to that phase's inputs and approval rules. Starting the orchestrator does not automatically approve any phase, code change, commit, push, or PR.

## Safety And Release Gates

- The approved requirements are the product source of truth. Unanswered questions and unapproved recommendations stay visible as open decisions.
- Implementation is limited to human-approved, unblocked tasks. Existing unrelated changes must be preserved.
- Code review starts without modifying application code. Verification assesses the final output document before editing it. Fixes require explicit approval.
- Test and audit results must be based on actual execution; missing tools, failed checks, and untested areas are reported rather than assumed to pass.
- PR preparation requires current review and verification evidence, a known Git diff, and a connected repository. Failed or missing checks and unresolved critical/high findings block publication under the phase workflow.
- The user confirms the intended commit contents, push, and PR creation. The pipeline does not merge or self-approve the PR.

## Troubleshooting

| Situation | What to check |
| --- | --- |
| The orchestrator or phase agent is not listed | Open this folder as the VS Code workspace and check Copilot custom-agent and agent-tool availability. |
| Jira or Confluence content cannot be read | Check `atlassian-mcp` status, authentication, page/issue access, and the supplied link or key. An accessible export may be needed. |
| A phase is waiting | Review its questions, blockers, and requested approval in chat and the run state. Approve only the intended scope. |
| Tests or document verification cannot run | Confirm the application path, project dependencies, test commands, and intended final output document. Missing evidence is not a pass. |
| A PR cannot be created | Confirm the implementation folder is a Git repository, the intended remote/base and GitHub permissions are available, and review/verification blockers are resolved. |

## Key Configuration

- [Orchestrator agent](.github/agents/sdlc-orchestrator.agent.md)
- [Orchestrator prompt](.github/prompts/sdlc-orchestrator.prompt.md)
- [Orchestration skill](.github/skills/sdlc-orchestrator/SKILL.md)
- [Plain-language communication guidance](.github/instructions/user-communication.instructions.md)
- [PR workflow](.github/skills/08-pr/SKILL.md)