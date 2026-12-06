# Provenance: Oregon 2025 Regular Session

This repo is the archive of one finished legislative session: **Oregon 2025 Regular Session**
(OpenStates session id `2025R1`, 2025-01-21 to 2025-06-30). It holds only that session's folder:

    country:us/state:or/sessions/2025R1/

| | |
|---|---|
| Bills | 3,466 |
| Bills with roll-call votes | 1,250 |
| Roll-call votes | 3,560 |
| Bills with extracted text | 3,466 |
| Checked against | OpenStates' bulk export (generated 2025-11-04): 3,466 bills, every one here; 3,560 roll-call votes on each side, all but 2 matching (see Known gaps). The export lists each member of the 210 joint-committee votes twice; this repo has each once |
| Scraped | run [46284624459](https://github.com/govbot-archive/or-2025r1-scraper/actions/runs/46284624459), 2026-11-29, on a GitHub-hosted runner: OpenStates' `or` scraper, `bills votes` |
| Raw scrape | [`govbot-archive/or-2025r1-scraper`](https://github.com/govbot-archive/or-2025r1-scraper) @ [`b6c746dc`](https://github.com/govbot-archive/or-2025r1-scraper/tree/b6c746dc344ee66395fafecbcd496ba2a2ff91f6) |
| Formatted | run [46284879730](https://github.com/govbot-archive/or-2025r1/actions/runs/46284879730), Govbot's formatter (`actions/format`) at [`c254de99`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a) |
| Moved here | 2026-12-06: this repo from `govbot-data/or-2025r1`, the scraper repo from `govbot-openstates-scrapers/or-2025r1-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a one-off pair ([chihacknight/govbot#337](https://github.com/chihacknight/govbot/pull/337)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/or-2025r1-scraper` and `govbot-data/or-2025r1`.
- One manual scrape ran after the session had ended, and the formatter wrote its bills into the repo.
  `first_seen` says when Govbot saw an item, not when it happened (every action and vote carries its own date):
  2026-11-29 throughout.
- The extract-text workflow then downloaded each bill's text and extracted it into `files/`.
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
