# Facebook Marketplace

## Auth status

**Requires Facebook login.** This is the highest-friction source.

- Account: _not yet created / decision pending_
- Credentials reference: _(record in `criteria/identity.md` once created)_

Options, in order of preference:
1. Reuse an existing FB account belonging to `buyacar89`'s email (create once, reuse). Be aware FB may require phone verification.
2. If phone verification blocks progress, **halt** and ask the user whether to proceed with a real phone number or skip FB Marketplace entirely.
3. Treat FB as optional — the other sources cover most of the market. Do NOT block the rest of the workflow on FB access.

## Search URL template

```
https://www.facebook.com/marketplace/{location_id}/vehicles?minPrice={min}&maxPrice={max}&maxMileage={mileage}&minYear={year_min}&maxYear={year_max}&query={make}%20{model}&exact=false
```

`location_id` is FB's internal geo id. Discover once via manual search, record here.

## Scraping via Chrome MCP

1. Ensure you're logged in (check `tabs_context_mcp` for an FB session tab, or `javascript_tool` to read `document.cookie` for `c_user`).
2. Marketplace markup is heavily obfuscated; prefer `get_page_text` over selector-based extraction, then parse structurally.
3. Listing IDs appear in URLs like `/marketplace/item/<id>/`. File: `data/listings/facebook-<id>.md`.

## Contact channel

Facebook Messenger — NOT email. This breaks the email-first negotiation loop.

- **Recommended**: queue a message draft in `outreach/drafts-pending-review.md` and let the user send it via FB on their own account, OR from the buyacar89 FB account if set up.
- Do NOT attempt to read Messenger threads via Chrome MCP unless the user explicitly enables this — it's fragile and the messenger UI changes frequently.

## Quirks

- Lots of fake / lowball-bait listings. Be conservative about scoring.
- Distances shown on the listing are often rounded; don't rely on them for radius filtering — use the seller's city.
