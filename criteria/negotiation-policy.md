# Negotiation Policy

> **Agent:** read this before drafting or sending anything. If any field is `<!-- TBD -->`, halt and ask the user.

## Price limits

- **Absolute ceiling ($)**: <!-- TBD — never exceed this, even for a perfect car -->
- **Max offer as % of asking**: <!-- TBD — e.g., 95 -->
- **Opening offer as % of asking**: <!-- TBD — e.g., 85 -->
- **Walk-away threshold**: <!-- TBD — stop negotiating if seller won't move below this % of ask -->

## Scoring overrides

Override the default rubric weights in `CLAUDE.md` if needed.

- **Alert score threshold**: <!-- TBD — e.g., 85 — listings at or above this trigger a deal alert -->
- **Watchlist score threshold**: <!-- TBD — e.g., 70 — listings at or above enter watchlist -->
- **Rejected-listing expiration (days)**: <!-- TBD — e.g., 14 — after this, re-evaluate rejected listings in case price dropped -->

## Autonomy tiers

For each action, mark `auto`, `review`, or `ask`.

| Action | Tier |
|---|---|
| Search listings, write data files | auto |
| Create account on a listing site as buyacar89 | <!-- TBD --> |
| Score and rank candidates | auto |
| Draft initial inquiry email | auto |
| **Send** initial inquiry email | <!-- TBD — review / auto? --> |
| Draft counteroffer at or below max % | auto |
| **Send** counteroffer at or below max % | <!-- TBD --> |
| Counteroffer above max % | ask |
| Schedule in-person meetup / test drive | ask |
| Share real name / address / payment | ask |
| Commit to purchase | ask |

## Tone

- **Voice**: <!-- TBD — formal / casual / warm-and-friendly / businesslike -->
- **Signature**: Use the name from `criteria/identity.md`.
- **Response latency**: <!-- TBD — respond to seller within X hours -->

## Strategy notes

- **Opening anchor**: state a specific reason for the offer (comparable listings, fair-value estimate, a cosmetic flaw, mileage) rather than a naked lowball.
- **Never reveal ceiling**: stop at `max offer %` regardless of seller pressure.
- **One thread per listing**: do not contact the same seller on multiple platforms simultaneously.
- **Honesty policy**: the persona is a simplification but should not state outright falsehoods about vehicle needs, financing readiness, or inspection plans.
- <!-- TBD — add anything else specific to your approach -->
