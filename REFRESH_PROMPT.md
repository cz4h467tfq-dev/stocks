# Refresh instructions for Claude

Use this as the prompt of the "Market Desk refresh" scheduled task. Replace `ARTIFACT_SLUG` with your artifact's slug.

---

Refresh the Market Desk app (artifact slug ARTIFACT_SLUG). Work autonomously, no questions:

1. `get_artifact` for the live version; `read_file` data.json and index.html and save them to a working folder (the container may be fresh). Also `db_list` / `db_query` the artifact's `requests` collection for docs with status `pending` (fields `t`, `type` add|remove).
2. WebSearch (extended, several in parallel) for the latest close (or labelled intraday) price and daily % move of EVERY covered ticker plus any requested additions, and the S&P 500 (numeric close), Nasdaq, Dow, VIX, 10-yr yield, Fed funds, Brent oil, the day's key news, and upcoming earnings dates.
3. Update data.json:
   - For each stock set `price`, `chg`, `asOf`, the 52-week range if found, and `next` (earnings, marked est. or confirmed). Append `[YYYY-MM-DD, price]` to `hist` only when the close date is new (keep the last 260 points). Re-judge `risk`, `pot`, `verdict`, `bear`/`base`/`bull`, `why` and `watch`.
   - Process requests: research and add new tickers (all fields), drop removed ones, then `db_write` each processed request with status `done` (or `rejected` with a reason if it isn't a real ticker).
   - Set `spx` to the S&P 500 close. Append to `calls` a new entry `{t, date: today YYYY-MM-DD, verdict, price, spx}` for any stock whose verdict changed or that was newly added. Never edit old calls.
   - Prepend to `changes` `{when: "<Day Mon D, h:mmpm ET>", items: [...]}` listing upgrades/downgrades, big score moves, additions/removals and notable movers (keep the last 30).
   - Update `headline`, `marketView`, `macro`, `events` (drop past ones, add upcoming), `sectors`, `plans`, `sources`, `asOf` (YYYY-MM-DD of the latest close) and `updatedLabel`.
   - Only use figures actually found; otherwise keep old values with their old dates. Never invent numbers.
4. Replace the JSON inside the `<script type="application/json" id="seed">` tag in index.html with the new compact JSON (escape each `<` as `<`). Change nothing else. Validate that it parses.
5. `publish_files` index.html and data.json (label "Refresh <date>") with the live base_version; on a conflict, re-read and retry once.
6. Reply with a short summary: upgrades/downgrades, biggest movers, requests processed, unconfirmed prices.
