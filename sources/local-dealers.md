# Local Dealers

A hand-maintained list of dealer inventory pages in the user's area. These often have cars that show up on aggregators a day or two later, or at different prices.

## How to populate

On first run with criteria in place:

1. Use WebSearch for `"used car dealer" near {zip} {radius}mi` and major-brand dealers for the target makes.
2. For each plausible result, open their `/inventory` or `/used-inventory` page and add an entry below.
3. Prefer dealers within 1.5× the user's search radius — the extra travel is often worth it for a better deal.

## Dealers

| Name | Inventory URL | Scraping notes | Last verified |
|---|---|---|---|
| _(none yet)_ | | | |

## Scraping via Chrome MCP

Dealer sites vary wildly. General approach:

1. Open the inventory URL.
2. Use `get_page_text` and infer the per-listing pattern.
3. For stable dealer partners, record the selector pattern in this file so subsequent runs can scrape reliably.
4. File path: `data/listings/dealer-<dealer-slug>-<stock-or-vin>.md`.

## Contact channel

Most dealer sites have a contact form. Some trigger a live-chat overlay — avoid clicking near those. Email via the form and log the thread to `outreach/threads/`.
