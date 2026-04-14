---
description: Refresh market-price baselines in data/market-prices.md from current listings
---

# /update-market

Refresh the market-price baseline table from current listing data plus external fair-value references.

## Preconditions

- `data/listings/` contains at least one active listing (if empty, halt — nothing to do).

## Procedure

1. `Glob` `data/listings/*.md` and parse frontmatter from every file (any status).
2. For each listing, emit an observation row: `date=today, year, make, model, trim, mileage_bucket, price, source, listing_file`.
3. Append new observations to the observations table in `data/market-prices.md`. Dedupe by `(source, listing_id, date)`.
4. Recompute the derived baselines table:
   - Group by `(year, make, model, trim, mileage_bucket)`.
   - Compute `N`, `median`, `p25`, `p75` of observed prices.
   - Only include groups with `N ≥ 3`.
   - Overwrite the "Derived baselines" section.
5. For the top 3 shortlisted year/make/model/trim combos (sourced from `data/watchlist.md`), WebFetch one KBB and one Edmunds page and record the private-party value in a comment row under the derived baselines, for cross-checking.

## Output

- Updated `data/market-prices.md`.
- Run log at `logs/runs/<YYYY-MM-DD-HHMM>-market.md` with counts and any baselines that moved significantly.
