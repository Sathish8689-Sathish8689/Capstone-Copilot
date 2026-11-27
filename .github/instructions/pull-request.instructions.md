---
name: Pull Request Workflow Guidance
description: Use for Phase 8 PR preparation, changelog and reviewer checklist generation, Git preflight, confirmation before publishing, and post-creation verification.
applyTo: "artifacts/08-pr/*.md"
---
# Pull Request Workflow Guidance

- Base PR content only on the current implementation diff, approved requirements, current Phase 6/7 reports, executed checks, commits, and real CI/GitHub data.
- Block push/PR submission when review or verification is missing/failed, Critical/High findings remain open, or required approvals/decision updates are absent. A draft can be prepared with accurate blockers.
- Include all seven requested PR sections: Summary, Changes Made, Test Evidence, Known Limitations, Reviewer Checklist, Changelog, and Final Status. The source's “six sections” count is inconsistent with its seven-item list.
- Never invent file changes, commits, test results, coverage values, CI links, reviewers, remote authentication, or PR URLs. Mark unavailable evidence explicitly.
- Inspect branch, base, remotes, status, diff, and history. Stage only intended files and preserve unrelated user changes.
- Obtain explicit human confirmation before pushing and creating a PR. Never force-push, rewrite history, merge, or approve your own PR.
- Verify the created PR URL, title/body, changed files, CI status, and reviewer assignment; report checks as pending until they complete.
