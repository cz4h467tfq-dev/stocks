# Refresh instructions for Claude

Use this as the prompt of the "Market Desk refresh" scheduled task. Replace `ARTIFACT_SLUG` with your artifact's slug.

---

Refresh the Market Desk app (artifact slug ARTIFACT_SLUG). Work autonomously, no questions:

1. `get_artifact` for the live version; `read_file` data.json and index.html and save them to a working folder (the container may be fresh). Also `db_list` / `db_query` the artifact's `requests` collection for docs with status `pending` (fields `t`, `type` add|remove).
2. **Research desk (agents, run in parallel in the background).** Launch 5 research agents with the Agent tool, each briefed with its stocks' current data from data.json and told to use WebSearch (extended), never invent numbers, use null when not found, and reply with ONLY JSON (`{"stocks":[{t, price, chg, asOf, lo52, hi52, next, risk, pot, verdict, bear, base, bull, why, watch, news[], src}], "sources":[]}`):
   - **AI chips & software:** NVDA, AVGO, AMD, MSFT, AAPL
   - **Internet & high-growth:** GOOGL, AMZN, META, TSLA, PLTR
   - **Healthcare & staples:** LLY, VRTX, ABBV, UNH, COST (+ any requested additions in these sectors)
   - **Industrials, energy & utilities:** ETN, PH, GEV, GE, XOM, CVX, NEE (+ other requested additions)
   - **Macro & risk manager:** index/VIX/10-yr/Fed/Brent closes, weekend or overnight news, upcoming events with confirmation status, top 5 portfolio risks, 3-month S&P bull/base/bear odds, sector stances, headline and market view.
   Then launch a **devil's-advocate agent** with all proposed calls and the macro backdrop. It attacks them (hidden AI/OpenAI exposure, rate sensitivity, policy risk, momentum near highs, event risk) and returns `{"challenges":[{t, argument, proposed:{verdict, risk, pot}, strength}], "portfolioWarnings":[], "blindSpots":[]}`.
   **You are the portfolio manager**: weigh each challenge, accept or reject it with a one-line reason, and make the final calls. Store the review in data.json as `desk: {process, odds:{bull,base,bear,note}, risks:[{name,level,note}], challenges:[{t, argument, accepted, decision}]}` (the app's "Desk review" panel). Also store each agent for the "Research team" tab: `desk.ranAt` ("Sun Dec 6, 2026"), `desk.agents: [{name, role, covers[], actions (tool uses), secs (duration), summary, findings[] (3-5 short items), proposals:[{t, verdict, risk, pot}] (what the agent proposed, before your changes), sources[] (up to 6 urls)}]` (the macro agent has empty proposals) and `desk.devil: {name, actions, secs, challenges (count), warnings[], blind[], sources[]}`. Where sources disagree on a price, prefer the regular-session close and say so.
3. Update data.json:
   - For each stock set `price`, `chg`, `asOf`, the 52-week range if found, and `next` (earnings, marked est. or confirmed). Append `[YYYY-MM-DD, price]` to `hist` only when the close date is new (keep the last 260 points). Re-judge `risk`, `pot`, `verdict`, `bear`/`base`/`bull`, `why` and `watch`.
   - Process requests: research and add new tickers (all fields), drop removed ones, then `db_write` each processed request with status `done` (or `rejected` with a reason if it isn't a real ticker).
   - Set `spx` to the S&P 500 close. Append to `calls` a new entry `{t, date: today YYYY-MM-DD, verdict, price, spx}` for any stock whose verdict changed or that was newly added. Never edit old calls.
   - Prepend to `changes` `{when: "<Day Mon D, h:mmpm ET>", items: [...]}` listing upgrades/downgrades, big score moves, additions/removals and notable movers (keep the last 30).
   - Update `headline`, `marketView`, `macro`, `events` (drop past ones, add upcoming), `sectors`, `plans`, `sources`, `asOf` (YYYY-MM-DD of the latest close) and `updatedLabel`.
   - Only use figures actually found; otherwise keep old values with their old dates. Never invent numbers.
4. Replace the JSON inside the `<script type="application/json" id="seed">` tag in index.html with the new compact JSON (escape each `<` as `\u003c`). Change nothing else. Validate that it parses.
5. `publish_files` index.html and data.json (label "Refresh <date>") with the live base_version; on a conflict, re-read and retry once.
6. Reply with a short summary: upgrades/downgrades, biggest movers, requests processed, unconfirmed prices.
