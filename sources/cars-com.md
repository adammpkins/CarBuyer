# Cars.com

## Search URL template

```
https://www.cars.com/shopping/results/?stock_type=used&makes[]={make}&models[]={make}-{model}&list_price_max={max}&list_price_min={min}&year_max={year_max}&year_min={year_min}&maximum_distance={radius}&zip={zip}&mileage_max={mileage}
```

## Auth status

Browsing + basic contact forms work without login. Saving searches requires an account.

- Account: _not yet created_
- Credentials reference: _(record in `criteria/identity.md` once created)_

## Scraping via Chrome MCP

1. Open search URL, let the page settle.
2. Listing cards live inside `<div class="vehicle-card">`. Each has a unique `data-listing-id`.
3. Extract: year/make/model/trim, price, mileage, location, dealer/private, listing URL.
4. File path: `data/listings/cars-com-<data-listing-id>.md`.

## Quirks

- Price badges ("Great deal", "Good deal") are calculated off Cars.com IMV — capture them as a signal but verify with independent fair-value data.
- Infinite scroll pagination; use `javascript_tool` to `window.scrollTo(0, document.body.scrollHeight)` until no new cards render.
- Dealer "chat" widget can intercept clicks — avoid anywhere near the bottom-right corner.

## Contact channel

"Email seller" form works without an account. For private-party, replies come to buyacar89 directly.
