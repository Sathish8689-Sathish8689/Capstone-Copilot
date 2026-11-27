---
name: 08-pr
description: 'Prepare and submit a GitHub Pull Request from a completed implementation using current review and verification evidence. Use for PR descriptions, changelog entries, reviewer checklists, Git preflight, and human-confirmed submission.'
argument-hint: 'Identify the implementation repository and base branch; current Phase 6 and 7 reports are required.'
---
# Phase 8: Pull Request

## Goal
Prepare a truthful, reviewable PR package and, only after explicit human confirmation and satisfied release gates, publish the intended branch to GitHub and create the PR. Human reviewers decide approval and merge.

## Preconditions and release gates
- Current requirements and implementation artifacts are accessible.
- Phase 6 review and Phase 7 verification reports exist and are current.
- No unresolved Critical/High issues remain; any accepted exceptions have explicit owner approval and are documented.
- The exact implementation diff and target repository/base are identifiable.
- The GitHub remote and authentication are confirmed before publication.

If a gate fails, stop external GitHub actions. You may prepare a clearly labeled draft PR description and changelog entry with blockers, but do not claim the branch is ready, push, or create the PR.

## Procedure
1. Read current requirements, architecture/decisions, implementation plan/report, Step 6 review, Step 7 verification, and relevant changelog. Check their status and reconcile chat-only decisions against approved artifacts.
2. Inspect the actual codebase and Git state. Confirm repository root, current branch, base branch, remotes, commit history, staged/unstaged/untracked files, and exact intended diff. Do not assume a report's path or Git status is current. Do not initialize Git or alter existing history.
3. Verify Step 6/7 outcomes and current CI evidence. If incomplete/failed or Critical/High findings remain, list exact gates and stop before publication.
4. Draft a concise title and complete PR body from [the template](./assets/pr-description-template.md), based only on actual diff and executed evidence. Include changed files and reasons; unit, integration, regression, coverage, document-quality, and CI evidence; known limitations; actionable reviewer checklist; changelog; and final status. Use explicit `Not run`, `Unavailable`, or `Pending` values rather than fabricated passes or links.
5. Prepare a changelog entry using [the changelog template](./assets/changelog-entry-template.md). Follow an existing changelog convention and avoid duplicate changelog files. Include actual changes only. Draft PR description/changelog artifacts under `artifacts/08-pr/` for review when appropriate.
6. Present a preflight: exact repository, branch, base, remote, included files, exclusions/unrelated changes, commit message and intended commit contents, PR title/body, changelog target, Step 6/7 status, and CI/reviewer availability. Obtain explicit confirmation before committing if a new commit is required, and before pushing or creating the PR.
7. After confirmation, stage only the intended paths. Inspect the staged diff and status before committing. Create a conventional, meaningful commit only if required. Verify commit contents, then push only the confirmed branch to the confirmed remote. Do not force-push or rewrite history.
8. Create the PR using GitHub CLI or an available GitHub integration only after confirmation and successful preflight. Use the complete reviewed body. Never merge or approve the PR.
9. Verify the PR actually exists and report its URL, title, head/base, changed files, checks/CI status, and reviewers. Mark CI pending if checks have not completed. Assign only named, confirmed reviewers when authorized and supported.
10. Provide a completion summary. If any step is blocked, report completed preparation separately from submission; do not fabricate a PR URL.

## Required PR description sections
1. Summary (2–3 sentences: what, why, problem solved)
2. Changes Made (actual added/modified/deleted files and reasons)
3. Test Evidence (unit, integration, regression, coverage if available, document quality, CI link if real)
4. Known Limitations (failed/Not Found scenarios, out of scope, bugs, technical debt)
5. Reviewer Checklist
6. Changelog (Added / Changed / Fixed)
7. Final Status

The source prompt says “all six required sections” but lists seven. Preserve all seven.

## Safety boundaries
- Never stage unrelated user changes. If file ownership or branch intent is unclear, stop and ask.
- Do not push or create a PR without explicit human confirmation.
- Do not bypass checks, conceal limitations, merge, self-approve, force-push, or delete user branches/files.
- If the target folder is not a Git repository, do not run `git init`; report that PR creation is blocked.
