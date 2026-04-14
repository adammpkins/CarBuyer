# CarGurus

## Search URL template

Use their search interface; URL pattern:

```
https://www.cargurus.com/Cars/inventorylisting/viewDetailsFilterViewInventoryListing.action?sourceContext=untrackedWithinSite_false_0&entitySelectingHelper.selectedEntity={entity}&zip={zip}&distance={radius}&maxPrice={max}&minPrice={min}
```

The `selectedEntity` is CarGurus' internal make/model code — discover it by doing one manual search and capturing the URL, then record it per make/model in this file.

### Known entity codes

| Make | Model | Entity code |
|---|---|---|
| _(fill in as discovered)_ | | |

## Auth status

Browsing works without login. The "Deal Rating" (Great / Good / Fair / High / Overpriced) is visible without login — capture it for every listing as a scoring signal.

## Scraping via Chrome MCP

1. Listing cards: `div.cg-dealFinder-result-wrap`.
2. Extract: price, deal rating, mileage, year/make/model/trim, location, dealer/private.
3. Listing ID: URL pattern `.../inventorylisting/viewDetailsFilterViewInventoryListing.action#listing=<id>`.
4. File path: `data/listings/cargurus-<id>.md`.

## Quirks

- CarGurus' IMV (Instant Market Value) is one of the best free fair-value signals. Always capture it and compare to ask price; record delta in the listing file.
- Lots of "sponsored" listings that may match imperfectly — filter them out based on the `data-sponsored` attribute.

## Contact channel

Email-seller form. Replies route to buyacar89.
