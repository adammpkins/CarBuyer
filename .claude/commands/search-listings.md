---
description: Sweep all configured sources for matching listings and write them to data/listings/
---

# /search-listings

Run one full search pass across every configured source.

## Preconditions

1. Read `criteria/requirements.md`. If any required field is `<!-- TBD -->`, halt and tell the user which fields are missing. Do not proceed.
2. Read `criteria/negotiation-policy.md` (for the watchlist/alert thresholds you'll need later).
3. Read `criteria/identity.md` for the situational framing (needed if any site prompts for signup during browsing).

## Procedure

For each source in this order — `sources/autotrader.md`, `sources/cars-com.md`, `sources/cargurus.md`, `sources/craigslist.md`, `sources/local-dealers.md`, `sources/facebook-marketplace.md`:

1. Read the source file for URL templates, auth status, and scraping notes.
2. Build the search URL from the criteria.
3. Use `mcp__claude-in-chrome__tabs_context_mcp` then `tabs_create_mcp` to open the search URL in a new tab.
4. Extract listing cards using the per-source technique (`get_page_text`, `javascript_tool`, or `find`).
5. For each listing:
   - Compute the listing file path: `data/listings/<source>-<id>.md`.
   - If the file exists, update the `last_seen` date, the current `price`, and append to `price_history` if the price changed.
   - If `data/rejected.md` contains the id (and it hasn't expired), skip.
   - Otherwise, open the listing detail page, extract the full data, and write a new listing file using the frontmatter schema in `CLAUDE.md`.
6. When you hit the dedupe point (every new card on a page is already known), stop paginating that source.

Do NOT score or evaluate listings here — that's `/evaluate-watchlist`'s job. Just capture data.

## Output

- New / updated files in `data/listings/`
- A run log at `logs/runs/<YYYY-MM-DD-HHMM>-search.md` with:
  - Sources checked (and any that errored)
  - Count of new listings, updated listings, skipped-as-duplicate
  - Any auth / captcha / selector issues worth recording in `sources/*.md`

## Stop conditions

- A source requires captcha or account creation that triggers an autonomy-tier `ask`. Halt that source, continue with the others, note in the run log.
- Browser extension is unresponsive after 2–3 attempts on the same action. Halt and report.
