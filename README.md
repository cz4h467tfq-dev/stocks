# Market Desk

A stock research console that runs as a Claude artifact on claude.ai. Claude researches the market on the web, scores every stock on **risk** and **potential**, gives a call (Buy / Accumulate / Watch / Hold / Trim / Avoid) and keeps a track record of how those calls perform.

> For research and learning, not financial advice. Prices come from Claude's web research (usually the last close), not a live market feed.

## What it does

- **Claude's picks:** risk-vs-potential map, top calls, leaderboards, daily moves, 12-month scenarios, a sortable table of every pick with price-history sparklines, sector calls, allocation plans by risk profile, and an earnings calendar.
- **Track record:** every call is logged with its date and price, then scored against the S&P 500.
- **What changed:** a log of upgrades, downgrades and notable moves from each refresh.
- **My portfolio:** holdings saved privately to your claude.ai account, with P&L, weights, a risk score, sector mix, alerts and a "Get Claude's review" button.
- **Analyze a stock / Whole market / Ask anything:** fresh Claude analyses that use the latest research.
- **Request coverage:** add or drop stocks; Claude handles requests on the next refresh.
- **Refresh all data:** starts a Claude research desk that re-researches everything and republishes the page: 5 analyst agents work in parallel (four sectors plus macro and risk), a devil's-advocate agent challenges every call, and Claude, as portfolio manager, makes the final decisions.
- **Research team:** a card for every agent showing what it covered, its key findings and sources, and the calls it proposed next to the final calls.
- **Desk review:** the risk manager's top risks and 3-month odds, plus each devil's-advocate challenge and whether it was accepted.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app. The research data is also embedded inside it (the `<script id="seed">` block). |
| `data.json` | The same research data as a separate file. Refreshes update both. |
| `REFRESH_PROMPT.md` | The instructions Claude follows when refreshing the data. |

## Setup (in your own Claude)

You need a claude.ai account. The Refresh button also needs **Claude Code** (claude.ai/code) with the claude-artifacts tools available.

**1. Publish the app.** In Claude Code, with this repo cloned, say:

> Publish index.html and data.json from this repo as a new artifact titled "Market Desk", then declare these capabilities on it: `{"sample": {}, "db": {}, "user": {}, "mcp": {"servers": [{"server": "Claude Code Remote", "tools": ["fire_trigger", "list_triggers"]}]}}`

Claude gives you the artifact link. The app works right away: picks, charts, portfolio and the Claude analysis tabs.

**2. Allow the prompts.** The first time you click Analyze, save holdings, or press Refresh, claude.ai asks you to allow the page to use Claude, save data, or use the Claude Code connector. Choose Allow.

**3. Set up the Refresh button (optional).** In the same Claude Code session, say:

> Create a scheduled task named "Market Desk refresh" with no schedule that fires into this session, using the instructions in REFRESH_PROMPT.md with ARTIFACT_SLUG replaced by my artifact's slug. Then replace `YOUR_TRIGGER_ID` in index.html with the new task's id and republish index.html to the artifact.

The refresh runs in that Claude Code session, so keep that session (don't archive or delete it). To refresh automatically after each market close, also ask Claude to give the task a weekday schedule, for example `CRON_TZ=America/New_York 13 17 * * 1-5`.

**4. Refresh before trusting the numbers.** The data in this repo is a snapshot from **December 6, 2026** (Friday Dec 4 closes). Press **Refresh all data**, or ask Claude to follow REFRESH_PROMPT.md, to bring it up to date.

## Easiest option: just share the link

If you only want someone to *use* the app, not run their own copy, the owner can share the artifact from its **Share** menu on claude.ai. Shared viewers see the picks and can use the Claude tabs with their own account. Their portfolio stays private to them. Only the owner's Refresh job updates the data.
