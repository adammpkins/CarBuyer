# Other sources

Non-primary sources — use for cross-checking fair value and surfacing less-common inventory.

## Fair-value references (NOT listing sources — use for pricing)

| Name | URL | Purpose |
|---|---|---|
| KBB | https://www.kbb.com/ | Kelley Blue Book private-party and trade-in values |
| Edmunds TMV | https://www.edmunds.com/ | True Market Value |
| CarGurus IMV | (on listing pages) | Instant Market Value, already captured in `sources/cargurus.md` |
| NADA Guides | https://www.nadaguides.com/ | Third-party pricing reference |

Workflow: on shortlisted listings, WebFetch the KBB and Edmunds pages for the exact year/make/model/trim/mileage, extract the private-party and dealer-retail values, record in the listing file's body.

## Additional listing aggregators (optional)

| Name | URL | Notes |
|---|---|---|
| TrueCar | https://www.truecar.com/used-cars-for-sale/ | Dealer-heavy; similar to Autotrader |
| CarMax | https://www.carmax.com/cars | No-haggle, but good for fair-value anchor |
| Carvana | https://www.carvana.com/cars | Online-only, no negotiation but a price floor signal |
| Bring a Trailer | https://bringatrailer.com/ | Enthusiast auctions; only relevant for collector / specialty vehicles |
| Hemmings | https://www.hemmings.com/ | Classic / collector cars |
| eBay Motors | https://www.ebay.com/motors | Auctions + buy-it-now; useful for rare trims |

If any of these is useful for the user's target vehicle, add a full `sources/<name>.md` for it once and reference from here.

## Vehicle history / recall lookups (NOT listing sources)

| Name | URL | Notes |
|---|---|---|
| NHTSA recalls | https://www.nhtsa.gov/recalls | Free recall lookup by VIN |
| NMVTIS | https://vehiclehistory.bja.ojp.gov/ | Free title/brand/odometer history |
| Carfax | https://www.carfax.com/ | Paid; surface link for user rather than purchasing autonomously |
| AutoCheck | https://www.autocheck.com/ | Paid; surface link for user |
