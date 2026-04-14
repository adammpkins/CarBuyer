---
description: One full tick of the car-buying workflow — search, evaluate, negotiate, update market
---

# /carbuyer-tick

Run one complete iteration of the CarBuyer workflow. Designed to be invoked in a loop: `/loop 2h /carbuyer-tick`.

## Preconditions

Read `CLAUDE.md` startup checklist. Halt early if any criteria field is `<!-- TBD -->`, and tell the user exactly which ones.

## Procedure

Run these four commands in sequence. If one fails, record the failure in the run log, continue to the next where it makes sense, and surface all failures at the end.

1. **`/search-listings`** — sweep sources, capture new and updated listings.
2. **`/update-market`** — refresh price baselines using the listings that were just captured.
3. **`/evaluate-watchlist`** — rescore, rebuild watchlist, emit deal alerts.
4. **`/negotiate`** — pull Gmail replies, advance threads, draft / send outreach per the autonomy tiers, start new threads for top watchlist candidates.

## Output

- Write one consolidated run log at `logs/runs/<YYYY-MM-DD-HHMM>-tick.md` summarizing each sub-step's counts and pointing at the individual sub-step logs if they were written separately.
- At the end, print a terse status to the user:
  - New listings found
  - Watchlist size and top-3 scores
  - Deal alerts (if any)
  - Drafts queued for review (if any)
  - Anything requiring user decision (tier = ask)
