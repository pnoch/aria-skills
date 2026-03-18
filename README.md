# Aria Skills Hub

A collection of reusable skills for [Aria](https://github.com/pnoch/Aria).

## What are Skills?

Skills are reusable prompt templates that enhance Aria's capabilities. Each skill is a markdown file with YAML frontmatter that defines:

- `name` - Skill name
- `description` - What the skill does
- `trigger` - When to auto-activate
- `command` - Slash command to invoke

## Available Skills

| Skill                                        | Command      | Description                 |
| -------------------------------------------- | ------------ | --------------------------- |
| [summarize](./skills/summarize/SKILL.md)     | `/summarize` | Summarize text concisely    |
| [code-review](./skills/code-review/SKILL.md) | `/review`    | Review code for issues      |
| [translate](./skills/translate/SKILL.md)     | `/translate` | Translate between languages |
| [explain](./skills/explain/SKILL.md)         | `/explain`   | Explain concepts simply     |

## Installing Skills

### Via Aria Hub

```bash
# List available skills
curl http://localhost:5001/api/trpc/skills.hubList

# Install a skill
curl -X POST http://localhost:5001/api/trpc/skills.hubInstall \
  -H "Content-Type: application/json" \
  -d '{"name": "summarize"}'
```

### Manually

1. Copy the skill folder to `~/.config/aria/skills/` (global) or `./skills/` (project)
2. Restart Aria or call `skills.resync`

## Creating a Skill

Create a file `skills/my-skill/SKILL.md`:

```markdown
---
name: my-skill
description: Description of what the skill does
trigger: when user says X or asks for Y
command: /my-command
---

## When to use

- Condition 1
- Condition 2

## System

You are an expert at...

## User

{{user_message}}
```

## Skill Format

| Field         | Required | Description                           |
| ------------- | -------- | ------------------------------------- |
| `name`        | ✅       | Skill identifier (lowercase, hyphens) |
| `description` | ✅       | Brief description                     |
| `trigger`     | ❌       | Auto-activation condition             |
| `command`     | ❌       | Slash command (defaults to `/{name}`) |

### Content Sections

- `## When to use` - Conditions for auto-activation
- `## System` - System prompt for the LLM
- `## User` - User message template (use `{{user_message}}`)

## Contributing

1. Fork this repository
2. Create a new skill folder in `skills/`
3. Add your `SKILL.md`
4. Submit a pull request

## License

MIT
