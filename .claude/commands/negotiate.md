---
description: Check inboxes, advance active seller threads, draft outreach for top watchlist entries
---

# /negotiate

Move every active conversation forward one step and start new ones for top candidates.

## Preconditions

1. Read `criteria/requirements.md`, `criteria/negotiation-policy.md`, `criteria/identity.md`. Halt on any TBD.
2. Read `data/watchlist.md`.
3. Read every file in `outreach/threads/` whose header `status` is not `closed`.

## Procedure

### Step 1 — Pull new replies from Gmail

- Use `mcp__claude_ai_Gmail__search_threads` with query `in:inbox newer_than:7d` (adjust window to cover since last run).
- For each reply that matches an existing thread in `outreach/threads/`, append the message to the thread file, update `last_message_at`, and compute a `next_action`.
- Label Gmail threads consistently: `carbuyer/active`, `carbuyer/cold`, `carbuyer/closed`.

### Step 2 — Advance each active thread

For each active thread, decide the next move based on state and the negotiation policy:

- **Awaiting first reply > followup window**: send once (from `outreach/templates/followup.md`).
- **Seller replied with basic info, no price discussion yet**: send `inspection-request.md` if vehicle looks like a top candidate, else a clarifying question.
- **Seller quoted a price**: compute the offer using `opening_offer_pct` or `max_offer_pct` per the policy, fill `counteroffer.md`. Anchor the offer on a concrete reason (comp, KBB, mileage, condition).
- **Seller rejected the offer below walk-away**: send `walk-away.md`, set thread `status: closed`.
- **Seller asked an operational question (meetup, test drive, payment)**: halt that thread — this is tier `ask`. Record what the user needs to decide in `logs/runs/<...>.md` next-steps.

For every outbound message:
1. Determine the autonomy tier from `criteria/negotiation-policy.md`.
2. If `auto`: create a Gmail draft with `mcp__claude_ai_Gmail__create_draft`, and optionally send per policy. Append the sent message to the thread file.
3. If `review`: append the message to `outreach/drafts-pending-review.md` with the thread link, reason, and full body. Do NOT send.
4. If `ask`: halt the thread, log in run output, do NOT draft autonomously.

### Step 3 — Start new threads from watchlist

For the top N watchlist entries (N from policy, default 3) that don't yet have a thread:
- Create `outreach/threads/<source>-<id>.md` with a header block.
- Fill `initial-inquiry.md`.
- Apply the autonomy tier for "Send initial inquiry email" — draft or send accordingly.

## Safety

- Never share real identity.
- Never agree to in-person or payment.
- Never exceed `absolute ceiling` or `max offer %`.
- If in doubt, escalate tier.

## Output

- Updated `outreach/threads/*.md` files.
- Appended `outreach/drafts-pending-review.md`.
- Gmail drafts / sent messages as authorized.
- Run log at `logs/runs/<YYYY-MM-DD-HHMM>-negotiate.md` with: replies processed, threads advanced, drafts queued, sends executed, items escalated to user.
