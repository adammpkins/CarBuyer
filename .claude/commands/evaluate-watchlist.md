---
description: Score every active listing and rewrite data/watchlist.md
---

# /evaluate-watchlist

Score candidates against criteria and rebuild the watchlist.

## Preconditions

1. Read `criteria/requirements.md` (halt on TBD).
2. Read `criteria/negotiation-policy.md` — specifically the `alert score threshold` and `watchlist score threshold`.
3. Read `data/market-prices.md` for fair-value baselines (run `/update-market` first if stale).

## Procedure

1. `Glob` `data/listings/*.md` — for each file with `status: active`:
   - Parse the frontmatter.
   - Check hard deal-breakers from `criteria/requirements.md`. If matched, set status to `rejected` in the file, append to `data/rejected.md`, skip.
   - Apply the scoring rubric from `CLAUDE.md` (or the override weights in `negotiation-policy.md`):
     - Price vs. fair value (use `market-prices.md` median + KBB/Edmunds if recorded in the listing body; otherwise WebFetch for the top candidates).
     - Mileage vs. year.
     - Feature-match count / must-have count.
     - Condition signals from the description and photos.
     - Distance from user ZIP.
     - Seller responsiveness (from any existing thread in `outreach/threads/`).
     - Photo/description quality.
   - Write `score: <0-100>` into the listing file's frontmatter.
2. Rebuild `data/watchlist.md`:
   - All listings with `score ≥ watchlist_threshold`, sorted descending by score.
   - Include rank, score, year, make, model, trim, mileage, price, location, source, listing file path.
3. Deal alerts:
   - For any listing `score ≥ alert_threshold` that wasn't already on the prior watchlist (or whose score climbed above the threshold since last run), append an entry to `logs/alerts.md` with timestamp, score, and a one-line reason.
   - If `criteria/negotiation-policy.md` authorizes it at the auto tier, send a self-notification via Gmail MCP to `buyacar89@gmail.com` with subject `[CarBuyer Alert] <year> <make> <model> — $<price>` linking to the listing.

## Output

- Updated frontmatter on listing files.
- Rewritten `data/watchlist.md`.
- Appended `data/rejected.md` entries.
- New `logs/alerts.md` entries (if any).
- A run log at `logs/runs/<YYYY-MM-DD-HHMM>-evaluate.md` with counts, score distribution, top 5 movers.
