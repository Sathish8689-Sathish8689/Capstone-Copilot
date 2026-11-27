---
name: Pull Request
description: Prepare and, after explicit confirmation, submit a verified implementation as a GitHub Pull Request with changelog and reviewer checklist.
argument-hint: "Provide the implementation path and intended base branch; Phase 6/7 reports should be complete."
agent: Pull Request
---
Run Phase 8. Read current requirements, plan, implementation report, code-review report, verification report, the actual implementation, and Git/CI evidence. If Step 6/7 is missing, failed, stale, or has unresolved Critical/High findings, do not push or create a PR; report blockers. Prepare the complete PR body with all seven sections (the source says six but enumerates seven), an accurate changelog entry, and reviewer checklist. Verify exact branch, base, remote, staged files, commits, and GitHub access. Get explicit human confirmation before push and PR creation. Never stage unrelated changes, merge, self-approve, or invent evidence/links. Follow the [Pull Request agent](../agents/pull-request.agent.md) and [Phase 8 skill](../skills/08-pr/SKILL.md).
