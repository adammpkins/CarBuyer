# CarBuyer

An autonomous car-buying workflow driven by Claude Code. The agent searches listing sites, tracks market prices, scores candidates, and drafts / sends negotiation emails on your behalf using a dedicated identity (`buyacar89@gmail.com`).

All state is plain markdown, so you can read and edit everything the agent knows.

## Quick start

1. **Fill in your criteria** — edit these three files, replacing every `<!-- TBD -->`:
   - `criteria/requirements.md` — what car you want
   - `criteria/negotiation-policy.md` — how the agent should negotiate and how much autonomy it has
   - `criteria/identity.md` — the persona the agent uses for signups and outreach
2. **Open this directory in Claude Code.**
3. **Run a smoke test**: `/carbuyer-tick`. If any criteria field is still TBD, the agent halts and tells you which.
4. **Kick off the loop**: `/loop 2h /carbuyer-tick` to run search → evaluate → negotiate → market-update every two hours while the session is open.

## What the agent does

- **`/search-listings`** — sweeps Autotrader, Cars.com, CarGurus, Craigslist, Facebook Marketplace, local dealers (and anything else configured in `sources/`) and writes one markdown file per listing under `data/listings/`.
- **`/evaluate-watchlist`** — scores candidates against your criteria and rewrites `data/watchlist.md`.
- **`/negotiate`** — checks `buyacar89@gmail.com`, advances active seller threads in `outreach/threads/`, and queues drafts in `outreach/drafts-pending-review.md`.
- **`/update-market`** — refreshes price baselines in `data/market-prices.md`.
- **`/carbuyer-tick`** — runs all four in order.

## Autonomy

The agent operates in three tiers, configured in `criteria/negotiation-policy.md`:

- **Auto**: search, score, log, draft.
- **Review**: first outreach, counteroffers beyond a threshold → queued for your approval.
- **Never without ask**: in-person meetups, payment, signing, real-identity disclosure.

## Where state lives

```
criteria/    — what you want (user-owned)
sources/     — per-site scraping notes (agent-owned, improves over time)
data/        — listings, watchlist, market prices, rejected log
outreach/    — email templates, conversation threads, drafts awaiting review
.claude/commands/ — slash commands
logs/runs/   — one file per run, for the next run to read
```

Start with `CLAUDE.md` if you want to see the agent's operating manual.
