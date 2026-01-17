---
name: slash-command-builder
description: Build OpenCode slash commands by defining command templates, frontmatter, and configuration options.
compatibility: opencode
metadata:
  audience: maintainers
  workflow: commands
---

# Slash Command Builder

Create custom OpenCode slash commands with correct frontmatter, template syntax, and configuration options.

## What I do

- Capture the command name, description, and intended workflow
- Decide between markdown command files and `opencode.json` configuration
- Author the command template with placeholders and file references
- Validate frontmatter options (agent, model, subtask)
- Document how to invoke the command and pass arguments

## When to use me

Use this when you want to define a new slash command or refine an existing one. Ask clarifying questions if the command name, target location (project or global), or expected arguments are unclear.

## Command locations

Commands can be defined in markdown or config:

- Project markdown: `.opencode/command/<name>.md`
- Global markdown: `~/.config/opencode/command/<name>.md`
- Config option: `opencode.json` under `command.<name>`

Markdown file names become the slash command name. Config entries also define the slash command name.

## Frontmatter options (markdown)

Markdown command files start with YAML frontmatter:

- `description` (required)
- `agent` (optional)
- `model` (optional)
- `subtask` (optional boolean)

The markdown body becomes the prompt template.

## Template syntax

Use placeholders and helpers inside the command template:

- `$ARGUMENTS` for all arguments
- `$1`, `$2`, ... for positional arguments
- `!` commands for shell output (runs in repo root)
- `@path/to/file` to include file contents

## Build workflow

- Confirm command name, location, and description
- Capture the prompt template and required inputs
- Choose markdown vs `opencode.json` configuration
- Add frontmatter/config fields (agent, model, subtask)
- Provide usage examples with arguments

## Markdown template

```
---
description: <short description>
agent: <optional agent>
model: <optional model>
subtask: <optional true|false>
---

<command prompt template>
```

## Config template

```
{
  "command": {
    "<name>": {
      "template": "<command prompt template>",
      "description": "<short description>",
      "agent": "<optional agent>",
      "model": "<optional model>",
      "subtask": false
    }
  }
}
```

## Notes

- Custom commands can override built-in commands with the same name
- Commands run in the project root directory
- The command name must match the markdown filename or config key
