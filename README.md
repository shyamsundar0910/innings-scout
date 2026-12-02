# Innings Scout V5.4 — Availability-aware auction modelling

## Run locally
Open `index.html` in Chrome or Safari. All calculations run in the browser; no API key, login, or external API.

## Changes
- Applied the 288-record confirmation file; Marco Jansen is the one new changed status, marked IPL retired.
- Retained the original Nov 18 PBKS roster as history; Jansen is now marked unavailable and excluded from PBKS phase role incumbent lists.
- Added a PBKS left-arm pace replacement need with **no invented ranked targets**.
- Kept Nov 18 purse and slots unchanged until authoritative administrative update.
- Updated bid entry to prefill **reported base price** only when known. It is **not an estimated winning bid**.
- Preserved all 10 squads, 156 reported registrants, targets, and auction simulator; no Playing XI or separate player comparison.

## Evidence
Official IPL Nov 18 retentions: https://www.iplt20.com/news/article/tata-ipl-2027-player-retentions-announced
Jansen IPL retirement Nov 30: https://www.wisden.com/series/ipl-2027/cricket-news/marco-jansen-announces-shock-ipl-retirement-after-retention

## Important limitations
This is a deterministic statistical decision-support app, not yet an agentic LLM backend. Auction-registration data comes from the uploaded user workbook and is not independently confirmed as the finalized list. Several player-role mappings need review. Salary cap and squad slots are **pre-retirement Nov 18 figures**. Ranking statistics and match identities must be reviewed before public claims. No forecast of auction selling prices is generated.

## Next developer tasks
1. Add automated entity resolution and manual review queue for player identities.
2. Calculate batting-position and bowling-style classifications from innings data.
3. Build a FastAPI tool server with `get_team`, `find_candidates`, `get_phase_stats`, `simulate_bids`, and `explain_source`.
4. Add server-side LLM tool-calling behind authentication, limits, and source/price safeguards.
5. Host a preview; never expose API keys in client HTML.
