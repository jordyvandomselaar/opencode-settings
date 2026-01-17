---
name: agent-builder
description: Define OpenCode agents with correct configuration, permissions, and tool access.
compatibility: opencode
metadata:
  audience: maintainers
  workflow: agents
---

# Agent Builder

Create and configure OpenCode agents with the right mode, tools, permissions, and prompts.

## What I do

- Capture the agent name, purpose, and mode (primary/subagent)
- Decide between markdown agent files and `opencode.json` configuration
- Define prompts, model, temperature, and max steps
- Configure tool access and permission rules
- Provide usage guidance for invoking or switching agents

## When to use me

Use this when you want to create or update an OpenCode agent. Ask clarifying questions if the agent mode, tool access, or location (project/global) is unclear.

## Agent locations

Agents can be defined in markdown or config:

- Project markdown: `.opencode/agent/<name>.md`
- Global markdown: `~/.config/opencode/agent/<name>.md`
- Config option: `opencode.json` under `agent.<name>`

Markdown file names become the agent name. Config entries also define the agent name.

## Markdown frontmatter options

Markdown agent files start with YAML frontmatter. Common fields:

- `description` (required)
- `mode` (optional: `primary`, `subagent`, `all`)
- `model` (optional)
- `temperature` (optional)
- `prompt` (optional, for system prompt)
- `maxSteps` (optional)
- `disable` (optional boolean)
- `hidden` (optional, subagent only)
- `tools` (optional map of tool booleans)
- `permission` (optional map of tool permissions)

The markdown body is the system prompt.

## Config template (JSON)

```
{
  "agent": {
    "<name>": {
      "description": "<summary>",
      "mode": "subagent",
      "model": "<optional model>",
      "temperature": 0.2,
      "prompt": "{file:./prompts/<name>.txt}",
      "maxSteps": 10,
      "disable": false,
      "hidden": false,
      "tools": {
        "write": false,
        "edit": false,
        "bash": false
      },
      "permission": {
        "edit": "deny",
        "bash": {
          "*": "ask",
          "git status *": "allow"
        }
      }
    }
  }
}
```

## Markdown template

```
---
description: <short description>
mode: subagent
model: <optional model>
temperature: 0.2
maxSteps: 10
hidden: false
tools:
  write: false
  edit: false
  bash: false
permission:
  edit: deny
  bash:
    "*": ask
    "git status *": allow
---

<System prompt goes here>
```

## Build workflow

- Confirm agent name, mode, and location (project/global)
- Capture the agent’s role, tone, and guardrails
- Choose markdown vs `opencode.json` configuration
- Define tools and permission rules
- Provide usage instructions (@ mentions, Tab switching)

## Notes

- Primary agents can be cycled with Tab or your switch keybind
- Subagents can be invoked with `@name` or via the Task tool
- Hidden subagents are omitted from autocomplete but still invokable
- Additional model-specific options are passed through as-is
- Use `opencode agent create` for an interactive setup
