# Autotrader

## Search URL template

```
https://www.autotrader.com/cars-for-sale/all-cars/{make}/{model}/{zip}?searchRadius={radius}&maxPrice={max}&minPrice={min}&endYear={year_max}&startYear={year_min}&maxMileage={mileage}
```

Substitute from `criteria/requirements.md`. Leave off parameters that aren't set.

## Auth status

Browsing listings works without login. Saving searches / contacting sellers requires a free account.

- Account: _not yet created_
- Credentials reference: _(record in `criteria/identity.md` once created)_

## Scraping via Chrome MCP

1. `tabs_create_mcp` to open the search URL.
2. `get_page_text` or `javascript_tool` to extract listing cards. Listing cards have a stable `data-cmp="inventoryListing"` attribute.
3. For each card: capture title, price, mileage, location, VIN (if present), listing URL. VIN often requires opening the detail page.
4. Listing IDs are in the URL: `.../vehicle/<listing-id>/`. Use that as `<id>` in `data/listings/autotrader-<id>.md`.

## Quirks

- Pagination via `?firstRecord=25`, `?firstRecord=50`, etc.
- Some dealer listings have a "dealer contact" button that triggers a modal — do NOT click; scrape the dealer name and phone from the listing detail page instead.
- Free-text descriptions are in a collapsible section; expand via `javascript_tool` by setting the container's `aria-expanded="true"` before reading.

## Contact channel

Email via the listing's "email seller" form (creates a thread routed to buyacar89). Prefer this over "call" since we're email-first. Queue the outbound message in `outreach/drafts-pending-review.md` per the negotiation policy's autonomy tier.
