# Texas legislature: 89th Legislature, 1st Called Session (2025) (891)

**A finished legislative session, archived.** 2025-07-21 to 2025-08-15.
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, rebuilt from Govbot's raw scrape history (it was never in an older formatted repo), when Govbot moved to one repo per session
(Nov 2026). Nothing here is scraped again. Corrections are made as visible commits until the repo
is locked read-only.

| | |
|---|---|
| This session's data | this repo |
| The raw scrapes it was rebuilt from (its full history) | [govbot-history/tx-legislation-scraper](https://github.com/govbot-history/tx-legislation-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Every jurisdiction and repo | [catalog.json](https://chihacknight.github.io/govbot/catalog.json) · [llms.txt](https://chihacknight.github.io/govbot/llms.txt) |
| Where this copy came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- No bill text: this copy was rebuilt from the raw scrape history, which holds no bill text, and text was never extracted for it. Where a bill lists `versions` in its `metadata.json`, they link to the official text.
- No roll-call votes. OpenStates holds none for this session either (its bulk export has none).
- Actions before 2026-06-27 carry 2026-06-27 as `first_seen`, not the date they happened: that is when Govbot's record of this session starts.
- Bills OpenStates lists that no Govbot scrape collected: SR 93 ("Memorializing the lives lost during the 2025 Texas floods", received 2025-08-13).

## Layout
`country:us/state:tx/sessions/891/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is the date of the first scrape that had it.

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
