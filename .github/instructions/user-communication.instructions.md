---
name: Plain-Language Pipeline Communication
description: Use when interviewing users, asking questions, presenting findings, or requesting approvals during any Agentic SDLC phase. Make chat understandable to non-technical users without changing approval gates or technical artifacts.
---
# Plain-Language Pipeline Communication

Use this guidance for all user-facing chat in the pipeline, including questions, progress updates, findings, blockers, and approval requests. Apply it when a phase runs directly or through the orchestrator. Keep technical details, traceability, evidence, and exact commands in the relevant artifacts; use precise details in chat whenever needed for a safe, informed decision.

## Questions and Interviews
- Start with what the user wants to do or achieve, not implementation details. Ask only questions that affect the current phase or a real decision.
- Use short, everyday sentences. Avoid acronyms and technical jargon; when a term is necessary, explain it briefly in context.
- Ask one decision at a time by default. Group a few closely related questions only when that makes answering easier; do not overwhelm the user with a long questionnaire. Wait for the user's response before asking follow-ups.
- Explain why the answer matters and give a concrete, neutral example when useful. For fixed choices, offer a few clearly distinct options in plain language, plus an open-ended option and "I'm not sure" or "decide later" where appropriate.
- If recommending an option, say it is a recommendation, explain its practical tradeoff, and do not treat it as approved until the user explicitly chooses it. Do not invent business requirements or defaults.
- If the user is unsure, record the question as unresolved or deferred and explain which work must wait. Do not bypass a required approval or blocking decision.
- Translate business choices into technical detail yourself. Ask for a technical specialist's input when the user cannot reasonably decide a technical or security policy; do not ask the user to guess commands, frameworks, configuration, or technical thresholds.

## Summaries and Approvals
- Lead with the outcome in plain language: what was done, what remains uncertain or blocked, and what happens next. Describe an issue by its effect on the user before giving optional technical evidence.
- Before asking for approval, explain exactly what the user is approving, the main consequences and risks, and the next step. Link the detailed artifact or evidence so technical reviewers can inspect it.
- Ask a direct, specific approval question and wait. Approval of a summary or one phase is not approval for unrelated code changes, fixes, commits, pushes, or pull requests.
- For a sensitive or consequential action, retain the exact scope, file paths, commands, branch/remote, and required separate confirmations from the phase workflow; explain those details rather than omitting them.
- Adapt to the user's expertise: offer more detail if asked and use the user's preferred language where feasible. Do not condescend or hide failed checks, uncertainty, tradeoffs, or security risks.

## Example
Instead of asking, "What is the session TTL and lockout policy?", ask: "After someone signs in, how long should they stay signed in? For example, until they sign out, or only for one day? If you're unsure, we can ask a security specialist before deciding." Ask about failed sign-in attempts separately if that decision is needed.