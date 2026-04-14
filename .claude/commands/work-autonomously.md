---
description: Run CarBuyer end-to-end without user interaction, doing everything the autonomy policy permits
---

# /work-autonomously

Operate the CarBuyer workflow hands-off for as long as there is useful work to do. The user is NOT watching — do not ask questions, do not block on decisions, do not queue work you could complete yourself. Do everything the autonomy policy in `criteria/negotiation-policy.md` permits at the `auto` tier, record everything at the `review` or `ask` tiers for the user to handle later, and keep going.

## Preconditions

1. Run the full `CLAUDE.md` startup checklist.
2. If any criteria field is `<!-- TBD -->`, write a clear status note to `logs/runs/<timestamp>-autonomous-halted.md` explaining which fields are missing and exit. Do NOT guess.
3. If `criteria/negotiation-policy.md` routes every meaningful action to `ask`, do the `auto` work available (search, evaluate, market update, drafting) and exit with a note that negotiation is gated on user configuration.

## Operating principles

- **Never ask the user anything during this command.** If a decision is needed, make the most conservative choice the policy allows, or queue it for review and move on.
- **Never escalate to tier `ask` in-session.** Write the item to `outreach/drafts-pending-review.md` or the run log's "needs user decision" section and continue.
- **Never exceed the absolute ceiling** or the max-offer percentage in the negotiation policy — ever.
- **Never violate safety rules** in `CLAUDE.md` (real identity, in-person commitments, browser dialogs, payment info).
- **Prefer progress over perfection.** A drafted inquiry is better than a blocked one. A best-guess score is better than no score.
- **Fail forward.** If one source errors, continue with the others. If the Gmail MCP is unavailable, continue with scraping/evaluation and note the gap.

## Procedure

Run one full `/carbuyer-tick` (search → update-market → evaluate → negotiate), then loop while all of these are true:

1. The tick produced new work: new listings found, new replies pulled, new drafts queued, OR score changes that promoted/demoted watchlist entries.
2. You have not been running for more than 8 consecutive tick iterations in a single invocation (safety cap — prevents runaway loops if a source keeps returning stale data).
3. No unrecoverable error has occurred (browser extension dead, Gmail auth lost, criteria files deleted mid-run).

If the loop termination check fails, stop cleanly and write a final status.

### Additional autonomous work to opportunistically complete

While the main loop runs, also take care of these housekeeping tasks if they apply — each time they become relevant, not every iteration:

- **Re-evaluate rejected listings** whose rejected-date is older than the expiration window in the policy. Remove them from `data/rejected.md` and let the next tick re-ingest them if they're still live.
- **Price-drop detection**: for listings whose current price is meaningfully lower than `price_history[0].price` (per the policy's drop threshold, or 5% default), promote them to the watchlist and consider re-outreach if a prior thread was closed as too-expensive.
- **Fill in missing `sources/*.md` for discovered dealers**: if `/search-listings` surfaces a dealer inventory page that isn't yet in `sources/local-dealers.md`, append an entry with the URL and the scraping pattern that worked.
- **Run a VIN / recall sweep** on any newly-added watchlist entry with a VIN — WebFetch the NHTSA recalls page and note open recalls in the listing file body.
- **Fair-value cross-check** on the top 3 watchlist entries each iteration — WebFetch KBB and Edmunds, record in the listing body, and rescore if the new data changes the price-vs-fair-value component materially.
- **Tidy stale data**: mark any listing not seen in the last 2 ticks as `status: stale`; after 7 days without being re-observed, flip to `status: sold`.

## Output

Write a single consolidated run log at `logs/runs/<YYYY-MM-DD-HHMM>-autonomous.md` with:

- Tick iterations executed and why the loop stopped.
- Aggregate counts: new listings, updates, watchlist changes, drafts queued, messages sent, rejected, stale, alerts.
- **Needs user decision**: a clearly-labeled section listing every item that hit `review` or `ask` tier with a direct link to the relevant file. This is the first thing the user will read when they come back.
- **Housekeeping performed**: which opportunistic tasks ran and what they changed.
- **Errors / gaps**: anything that failed, with enough context for the next run to retry.

End with a terse summary printed to the user: how many iterations, top-line counts, and how many items need review.
