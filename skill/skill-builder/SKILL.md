---
name: skill-builder
description: Define and validate new OpenCode skills, including naming, frontmatter, discovery paths, and permission configuration.
compatibility: opencode
metadata:
  audience: maintainers
  workflow: opencode
---

# Skill Builder

Guide for creating new OpenCode skills with correct structure, metadata, and discovery behavior.

## What I do

- Explain where skills live (project vs global paths)
- Validate skill naming and frontmatter requirements
- Outline directory structure and required files
- Provide a ready-to-edit SKILL.md template
- Add or update `opencode.json` permission rules for new skills
- Explain permission configuration and troubleshooting

## When to use me

Use this when you want to create or review a skill definition for OpenCode. Ask clarifying questions if the target location (project or global) or naming is unclear.

## Build workflow

- Confirm skill name, triggers, and target location (project or global)
- When working on a global skill, change the working directory to `/Users/jordyvandomselaar/.config/opencode`
- Capture the steps/instructions the skill should enforce
- Create the skill directory and `SKILL.md` from the template
- Update `opencode.json` permission rules to allow the new skill
- Explain how to invoke the skill and expected inputs

## Skill locations

OpenCode loads skills from these locations:

- Project config: `.opencode/skill/<name>/SKILL.md`
- Global config: `~/.config/opencode/skill/<name>/SKILL.md`
- Project Claude-compatible: `.claude/skills/<name>/SKILL.md`
- Global Claude-compatible: `~/.claude/skills/<name>/SKILL.md`

For project-local paths, OpenCode walks up from the current working directory until it reaches the git worktree and loads any matching skills in `.opencode/skill/*/SKILL.md` and `.claude/skills/*/SKILL.md` along the way. Global definitions are always loaded.

## Naming rules

Skill names must:

- Be 1–64 characters
- Be lowercase alphanumeric with single hyphen separators
- Not start or end with `-`
- Not contain consecutive `--`
- Match the containing directory name

Regex: `^[a-z0-9]+(-[a-z0-9]+)*$`

## Required frontmatter

Each `SKILL.md` starts with YAML frontmatter. Only these fields are recognized:

- `name` (required)
- `description` (required, 1–1024 chars)
- `license` (optional)
- `compatibility` (optional)
- `metadata` (optional map of strings)

Unknown fields are ignored. Ensure the `name` matches the directory.

## SKILL.md template

Use this template as a starting point:

```
---
name: <skill-name>
description: <short, specific description>
license: <optional>
compatibility: opencode
metadata:
  audience: <optional>
  workflow: <optional>
---

# <Skill Title>

## What I do

- <behavior bullet 1>
- <behavior bullet 2>

## When to use me

<Describe when this skill should be loaded.>
```

## Permissions

Configure skill access in `opencode.json` using patterns. Ensure the new skill name is explicitly allowed (or covered by a wildcard) so it appears in available skills.

```
{
  "permission": {
    "skill": {
      "*": "allow",
      "internal-*": "deny",
      "experimental-*": "ask",
      "skill-builder": "allow"
    }
  }
}
```

Per-agent overrides can be set in custom agent frontmatter or under `agent.<name>.permission` in `opencode.json`. Disable the skill tool entirely with:

```
---
tools:
  skill: false
---
```

or:

```
{
  "agent": {
    "plan": {
      "tools": {
        "skill": false
      }
    }
  }
}
```

## Troubleshooting

If a skill does not show up:

- Verify `SKILL.md` is uppercase
- Confirm frontmatter has `name` + `description`
- Ensure skill names are unique across locations
- Check `permission.skill` patterns for `deny`
- Confirm the skill name is covered by an `allow` rule
