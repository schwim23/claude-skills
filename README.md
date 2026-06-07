# claude-skills

A collection of [Claude skills](https://support.anthropic.com/en/articles/11078947-skills) for use on claude.ai.

Each skill lives under `skills/<skill-name>/` and contains a `SKILL.md` defining its behavior. Optional `examples/` directories hold reference output.

## Skills

| Skill | Description |
|---|---|
| [`daily-news-brief`](skills/daily-news-brief) | Generates a daily news brief from Gmail newsletters, saves it as Markdown, and creates a draft email. Designed to run unattended on a schedule. |

## Installing a skill on claude.ai

These skills target the claude.ai skills runtime (they use MCP tools like the Gmail connector, `mcp__workspace__web_fetch`, and `mcp__cowork__present_files`). They are **not** Claude Code plugins and will not work via `/plugin install`.

To use one:

1. Open claude.ai → Settings → Skills.
2. Create a new skill and paste the contents of the relevant `SKILL.md`.
3. If the skill is scheduled, attach it to a Scheduled Task with the desired cadence.
4. Connect any MCP servers the skill expects (e.g., Gmail).

## Layout

```
skills/
  <skill-name>/
    SKILL.md          # the skill definition (required)
    examples/         # optional reference output / screenshots
```

## Adding a new skill

1. Create `skills/<new-skill>/SKILL.md` with frontmatter (`name`, `description`) followed by the skill body.
2. Add a row to the Skills table above.
3. Commit and push.
