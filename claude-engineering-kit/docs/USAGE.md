# Usage Guide

## Project setup

Keep the root `CLAUDE.md` in a repository where its rules should apply.

The `.claude/skills` directory contains reusable engineering workflows. The `.claude/commands` directory contains concise command-style prompts that you can adapt to the Claude Code version and configuration used by your team.

## Global vs project instructions

Use global Claude Code configuration for personal engineering preferences that should follow you across repositories.

Use project `CLAUDE.md` for:
- architecture
- build/test commands
- coding conventions
- service boundaries
- repository-specific constraints
- team workflows

Avoid putting secrets or sensitive internal information into reusable public repositories.

## Suggested daily workflow

### Morning

- Ask Claude to summarize the current branch and recent changes.
- Ask it to identify unfinished work or failing tests.
- Investigate before implementing.

### During development

- `/investigate`
- `/architecture`
- `/test`
- implement
- `/review`

### Before PR

- inspect git diff
- run tests
- `/review`
- `/security` for security-sensitive changes
- `/pr`

### Production issue

- `/incident`
- `/debug`
- document findings in `templates/incident.md`

## The senior-engineer loop

**Understand → Challenge → Design → Implement → Verify → Review**

The most important habit is to prevent immediate code generation when investigation is needed.
