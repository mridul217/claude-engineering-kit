# Extending the Kit

## Add a new skill

Create:

`.claude/skills/<skill-name>/SKILL.md`

Include:
- when to use it
- constraints
- workflow
- output expectations
- safety boundaries

Keep skills focused. One skill should represent one repeatable engineering capability.

## Add a command

Create a concise Markdown file under:

`.claude/commands/`

The command should explain the workflow and expected output rather than becoming a giant prompt.

## MCP integrations

MCP can connect Claude Code to external tools and data sources. Keep integrations separate from generic engineering methodology.

Examples:
- GitHub
- issue trackers
- AWS/CloudWatch
- databases
- internal documentation

Follow your organization's security and permission policies. Use least privilege.

## Quality bar

A new workflow should:
- solve a repeatable problem
- be deterministic enough to review
- avoid destructive defaults
- clearly state when it should not modify files
- produce evidence-based output
