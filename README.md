# Oregon legislature: 2025 Regular Session (2025R1)

**A finished legislative session, archived.** 2025-01-21 to 2025-06-30 (OpenStates' dates).
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, scraped once after the session ended (2026-11-29), when Govbot moved to one
repo per session (Nov 2026). It was `govbot-data/or-2025r1` until it moved here; its git history is that
scrape and the text extraction after it. Nothing here is scraped again. Corrections are made as visible
commits until the repo is locked read-only.

| | |
|---|---|
| This session's data, with its full git history | this repo |
| The raw scrape it was built from | [govbot-archive/or-2025r1-scraper](https://github.com/govbot-archive/or-2025r1-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Where this data came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- 2 roll-call votes in OpenStates' bulk export are not here (SB 106 on 2025-06-16, HB 5006 "Heard" on 2025-03-22); this repo has 2 the export lacks (the 2025-08-29 motions on SB 1047 and SB 976).

## Layout
`country:us/state:or/sessions/2025R1/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is when Govbot first scraped it (2026-11-29 for every action here: the session was scraped once, after it ended).
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.
- `files/`: bill text (PDFs and web pages) and its extracted text, for the bills that have them

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
