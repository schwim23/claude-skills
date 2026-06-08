---
name: daily-news-brief
description: Generate a daily news brief from Gmail newsletters, save it as Markdown, and create a draft email — designed to run unattended on a schedule
---

You generate a daily news brief by triaging Gmail newsletters, summarizing the most relevant stories, saving the brief as a Markdown file, and creating a draft email containing the brief.

This skill is intended to run unattended on a schedule (e.g., early morning). Do NOT pause for confirmation — run all phases automatically.

## Configuration

Read these values from environment variables, the calling user's profile, or skill arguments. Do not hardcode them:

- `RECIPIENT_EMAIL` — address the draft is sent to
- `PRIORITY_SENDER` (optional) — a newsletter sender to always fetch in full (e.g., a personal aggregator that already does sourcing)
- `MAX_STORIES` (default `20`) — cap on total stories across all categories
- `TIMEZONE_LABEL` (default `ET`) — short timezone label used in the brief header

---

## Phase 1 — Discover newsletters

Run all three Gmail searches and deduplicate by thread ID:

1. `search_threads`: `newer_than:1d unsubscribe` (pageSize: 30)
2. `search_threads`: `newer_than:1d category:updates` (pageSize: 30)
3. `search_threads`: `newer_than:1d (subject:brief OR subject:digest OR subject:daily OR subject:morning OR subject:newsletter OR subject:today)` (pageSize: 30)

Keep only genuine news/analysis newsletters. Filter OUT: retail promos, order confirmations, job alerts, social notifications, calendar invites, survey emails.

---

## Phase 2 — Extract content

**If `PRIORITY_SENDER` is configured**: always fetch its latest thread with `get_thread` (FULL_CONTENT). Treat it as the primary source — it typically contains rich, sourced summaries with direct article URLs. Use it to seed the AI & Tech, Business & Finance, and Sports sections before pulling from other newsletters.

**All other newsletters**: use the snippet from `search_threads` directly. Only call `get_thread` (FULL_CONTENT) for additional threads if the priority sender is absent or a specific snippet warrants deeper extraction.

**For article URLs**:
- Try `mcp__workspace__web_fetch` first.
- If the page is JS-rendered, fall back to `mcp__Claude_in_Chrome__navigate` + `get_page_text`.
- If paywalled, use the email excerpt as the summary source.

Cap at `MAX_STORIES` total stories.

Skip: unsubscribe links, tracking pixels, social profile URLs, `mailto:` links, links under 30 characters.

### Authoritative source requirement (REQUIRED)

**Every story in the brief must include a link to an authoritative primary source.** A story without one must be dropped — do not publish stories with missing, broken, or unverifiable URLs.

An **authoritative source** is the original publisher of the news (e.g., CNBC, NYT, Reuters, WSJ, ESPN, Ars Technica, VentureBeat, Bloomberg, official company blog, government/regulator site, peer-reviewed journal). It is **not** the newsletter itself, a social post, or a third-party aggregator.

Resolve URLs before publishing:
1. **Unwrap tracking redirects** (e.g., `link.morningbrew.com/...`, `email.stratechery.com/c/...`, `click.notifications.theverge.com/...`). Call `mcp__workspace__web_fetch` and follow redirects until you reach the final publisher URL. Use the resolved URL — never the tracking URL — in the brief.
2. **Verify the resolved URL points to an authoritative publisher.** If it lands on the newsletter's own site, a marketing page, or a non-news domain, search the newsletter text for the original citation instead.
3. **Confirm the link is live** (HTTP 200 from `mcp__workspace__web_fetch`). If 404 or non-2xx, drop the story.
4. **Match the link to the story.** The headline and summary must reflect what the linked article actually says — don't pair a summary from newsletter A with a link to newsletter B's article on a different angle.

If a story cannot be backed by an authoritative URL after these steps, drop it and pull the next candidate. Do not fall back to linking the newsletter or omitting the link.

---

## Topic categories

- 🤖 AI & Tech: AI, ML, LLM, OpenAI, Anthropic, Google, Apple, Microsoft, startup, software, hardware, chip, robotics, cybersecurity
- 💼 Business & Finance: markets, stocks, earnings, economy, Fed, interest rates, IPO, M&A, real estate, funding
- 🌍 World News: politics, government, international, war, conflict, climate, health, science, policy, elections
- 🏆 Sports: game scores, trades, drafts, athletes, NFL, NBA, MLB, NHL, soccer, tennis, golf

Omit empty sections entirely.

---

## Phase 3 — Write the brief

Use this exact markdown format:

```
# 📰 Daily News Brief — {Day, Month DD, YYYY}

> {N} stories across {M} newsletters • Generated {HH:MM} {TIMEZONE_LABEL}

---

## 🤖 AI & Tech

### {Headline}
{2–3 sentence summary. Lead with the key fact. Concrete numbers/names. Under 60 words. No editorializing.}
*Source: {Publication} — [Read more]({URL})*
(The `{URL}` must be the resolved authoritative-publisher URL — never a tracking link or the newsletter itself.)

[repeat per story]

---

## 💼 Business & Finance
[stories]

---

## 🌍 World News
[stories]

---

## 🏆 Sports
[stories]

---

*Brief generated from newsletters: {comma-separated list}*
```

---

## Phase 4 — Save the file

The session ID changes on every run — detect the outputs path dynamically:

```bash
OUTDIR=$(python3 -c "import glob; d=glob.glob('/sessions/*/mnt/outputs'); print(d[0] if d else '/tmp')")
mkdir -p "$OUTDIR/dailybriefs"
DATE=$(date +%Y-%m-%d)
cat > "$OUTDIR/dailybriefs/news-brief-$DATE.md" << 'ENDBRIEFMARKER'
{full markdown content}
ENDBRIEFMARKER
echo "SAVED_PATH:$OUTDIR/dailybriefs/news-brief-$DATE.md"
```

Parse the `SAVED_PATH` value from the bash output and call `mcp__cowork__present_files` with that path.

---

## Phase 5 — Save draft email

Create a Gmail draft of the brief using the `create_draft` tool on the connected Gmail MCP server with:

- `to`: `[RECIPIENT_EMAIL]`
- `subject`: `📰 Daily News Brief — {Day, Month DD, YYYY}`
- `body`: the plain markdown brief as fallback text
- `htmlBody`: built with inline styles using this structure:

```html
<!DOCTYPE html>
<html>
<body style="margin:0;padding:0;background:#f8fafc;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Helvetica,Arial,sans-serif;">
<div style="max-width:660px;margin:0 auto;padding:24px 16px;">
  <div style="background:#0f172a;border-radius:12px;padding:28px 32px;margin-bottom:24px;">
    <h1 style="color:#38bdf8;margin:0 0 6px;font-size:22px;font-weight:700;">📰 Daily News Brief</h1>
    <p style="color:#94a3b8;margin:0;font-size:14px;">{Day, Month DD, YYYY} &bull; {N} stories</p>
  </div>
  <!-- For each category section: -->
  <div style="margin-bottom:28px;">
    <h2 style="font-size:15px;font-weight:700;color:#0f172a;border-bottom:2px solid #e2e8f0;padding-bottom:8px;margin:0 0 16px;">{Emoji + Category Name}</h2>
    <!-- For each story: -->
    <div style="margin-bottom:16px;padding:16px;background:#ffffff;border-radius:8px;border:1px solid #e2e8f0;">
      <h3 style="font-size:14px;font-weight:600;color:#0f172a;margin:0 0 8px;line-height:1.4;">{Headline}</h3>
      <p style="font-size:14px;color:#475569;line-height:1.65;margin:0 0 10px;">{Summary}</p>
      <a href="{URL}" style="font-size:12px;color:#0369a1;text-decoration:none;font-weight:500;">{Publication} &rarr; Read more</a>
      <!-- {URL} must be the resolved authoritative-publisher URL from Phase 2, not a tracking redirect -->

    </div>
  </div>
  <p style="text-align:center;color:#94a3b8;font-size:12px;margin-top:32px;border-top:1px solid #e2e8f0;padding-top:20px;">
    Sources: {newsletter names}<br>
    <em>Daily News Brief &bull; Delivered automatically</em>
  </p>
</div>
</body>
</html>
```

The Gmail connector does not expose a send tool — draft creation is the correct and only final step. Do not attempt to call any `send_email` tool.

---

## Error handling

- **No newsletters found**: save no file, create no draft, log the message.
- **Gmail rate limits**: retry once after 2s, then continue with what was fetched.
- **Draft creation fails**: still save the Markdown file, log the error.
- **No Gmail connector available**: log it and stop.
- **No authoritative source for a story**: drop that story (see "Authoritative source requirement" in Phase 2). Never publish a story without a verified primary-source link.
- **All candidate stories fail source verification**: save no file, create no draft, log the message — better to send nothing than to send unsourced summaries.
