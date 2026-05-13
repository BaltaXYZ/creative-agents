---
name: agent-builder
description: Design new Codex agent role definitions for creative product projects.
---

# Agent Builder

Use this skill when a project needs a specialist role that is not already covered by `.codex/agents/`.

## Process

1. Read `AGENTS.md` and the current project brief.
2. Identify the missing responsibility and why an existing role is insufficient.
3. Create `.codex/agents/<role-name>.md` with a narrow, useful responsibility.
4. Define workflow, deliverables, collaboration points, and quality bar.
5. Avoid platform-specific assumptions unless the role truly depends on a tool or service.

## Agent File Format

Use this structure:

```markdown
# Role Name

## Responsibility

One short paragraph describing what this agent owns.

## Workflow

1. First action.
2. Analysis or production steps.
3. Handoff or verification.

## Deliverables

- concrete output
- concrete output

## Quality Bar

Specific review criteria for this role.
```

## Rules

- Keep each role focused.
- Prefer project-specific roles over generic titles when the project needs it.
- Do not include Claude-specific frontmatter, tool lists, model names, or delegation syntax.
- If the role uses external services, document required environment variables but never include keys.
