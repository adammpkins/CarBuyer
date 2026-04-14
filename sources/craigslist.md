# Craigslist

Craigslist is per-region. Record the regional subdomains relevant to the user's ZIP here.

## Regional subdomains to check

Populate based on the ZIP in `criteria/requirements.md`. Example:

| Region | Subdomain |
|---|---|
| _(fill in for user's area)_ | `https://<region>.craigslist.org` |

## Search URL template

```
https://<region>.craigslist.org/search/cta?auto_make_model={make}+{model}&min_price={min}&max_price={max}&min_auto_year={year_min}&max_auto_year={year_max}&max_auto_miles={mileage}&postal={zip}&search_distance={radius}
```

## Auth status

No login needed for browsing or contacting sellers.

## Scraping via Chrome MCP

1. Results page: `li.cl-static-search-result` or similar (Craigslist markup is refreshed occasionally — verify once per month).
2. Each result has a listing URL of the form `.../cto/d/<slug>/<id>.html`. Use `<id>` as the listing id.
3. File path: `data/listings/craigslist-<id>.md`.
4. Open each detail page to extract: price, odometer, VIN (often in attrs), title status, transmission, condition, description body, posting date, city.

## Quirks

- **Title status** is critical — "clean" vs "salvage" vs "rebuilt". Auto-reject anything other than "clean" (per default deal-breaker in criteria).
- Posts are frequently deleted or flagged — if a prior listing 404s on re-scrape, mark `status: sold` in the listing file.
- Scammers frequently cross-post the same car in multiple cities at suspiciously low prices. Fingerprint by description hash + photos; flag suspected duplicates and do NOT email them.

## Contact channel

Craigslist "reply" button reveals an anonymized email relay. Send from `buyacar89@gmail.com`. Replies route back through the relay to buyacar89.
