# daily-news-brief

Generates a daily news brief from Gmail newsletters, saves it as a Markdown file, and creates a draft email of the brief.

Designed to run unattended on a schedule (e.g., early morning).

## What it does

1. Searches Gmail for newsletter threads from the last 24 hours.
2. Filters out promos, order confirmations, social notifications, etc.
3. Extracts top stories and groups them into four categories: AI & Tech, Business & Finance, World News, Sports.
4. Writes a Markdown brief and saves it under `dailybriefs/`.
5. Creates a Gmail draft (HTML + plaintext) addressed to the configured recipient.

## Configuration

The skill reads these values at runtime — set them via environment, user profile, or skill arguments:

| Variable | Purpose | Default |
|---|---|---|
| `RECIPIENT_EMAIL` | Address the draft is sent to | required |
| `PRIORITY_SENDER` | Newsletter sender to always fetch in full | optional |
| `MAX_STORIES` | Total story cap | `20` |
| `TIMEZONE_LABEL` | Short timezone label in brief header | `ET` |

## Requirements

- Gmail MCP connector with `search_threads`, `get_thread`, and `create_draft` tools.
- `mcp__workspace__web_fetch` for article URL extraction.
- `mcp__cowork__present_files` to surface the saved brief in the UI.
- (Optional) `mcp__Claude_in_Chrome__navigate` + `get_page_text` for JS-rendered pages.

## Example output

Preview of a generated brief:

![Sample brief preview](examples/sample-brief-thumbnail.png)

- View the full HTML rendered: [htmlpreview.github.io link](https://htmlpreview.github.io/?https://github.com/schwim23/claude-skills/blob/main/skills/daily-news-brief/examples/sample-brief.html)
- Source HTML: [`examples/sample-brief.html`](examples/sample-brief.html)
- Raw thumbnail: [`examples/sample-brief-thumbnail.png`](examples/sample-brief-thumbnail.png)

> GitHub does not render HTML files directly in the repo view — clicking the source link will show code, not the rendered page. Use the htmlpreview link above (or clone and open locally) to see the styled brief.
