# Claude Engineering Kit

A reusable Claude Code toolkit for software engineers: investigation, debugging, code review, security, performance, architecture, testing, SRE, and PR workflows.

## Quick start

1. Clone this repository.
2. Copy or link the reusable `.claude` content into your project, or adapt the files to your team's repository.
3. Keep project-specific architecture and commands in the project's `CLAUDE.md`.
4. Start Claude Code and use the workflows in `.claude/skills/`.

## Philosophy

**Understand → Challenge → Design → Implement → Verify → Review**

The kit is intentionally conservative:
- Investigate before modifying.
- Search existing code before creating new abstractions.
- Prefer the smallest safe change.
- Preserve backward compatibility.
- Never weaken tests just to make them pass.
- Review the final diff as if it were going to production.

## Included

- `CLAUDE.md` — engineering principles and operating rules
- `.claude/skills/` — reusable engineering skills
- `.claude/commands/` — optional slash-command style workflows
- `templates/` — investigation, design, incident, and PR templates
- `docs/` — usage and extension guidance

## Important

Review and adapt these instructions to your organization's security, privacy, compliance, and repository policies. Do not commit secrets, credentials, customer data, or proprietary information.
