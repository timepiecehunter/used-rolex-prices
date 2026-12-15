---
license: cc-by-4.0
language:
- en
pretty_name: Used Rolex Asking Prices by Country
tags:
- rolex
- watches
- luxury
- prices
- pre-owned
- tabular
size_categories:
- 1K<n<10K
configs:
- config_name: country_summary
  data_files:
  - split: train
    path: "*/country_summary.csv"
- config_name: reference_country_prices
  data_files:
  - split: train
    path: "*/reference_country_prices.csv"
- config_name: stock_age_by_model
  data_files:
  - split: train
    path: "*/stock_age_by_model.csv"
- config_name: sell_through_new_listings
  data_files:
  - split: train
    path: "*/sell_through_new_listings.csv"
---

# Used Rolex Asking Prices by Country

Median asking prices for pre-owned Rolex watches by reference and country. They are compared like for like:
each country's price for a reference is set against that reference's worldwide median. The figures come from
the listings of watch dealers that Timepiece Hunter (timepiecehunter.com) tracks: about 20,000 public listings
from more than 100 sources. Each edition is a snapshot taken on one day. Two further files show how long the
watches for sale had been listed and how many newly listed watches dealers marked sold within two weeks. The
files contain aggregates only: no individual listings, dealer names or links.

## Files

One folder per edition (`YYYY-MM`), each with:

| File | One row per |
|---|---|
| `country_summary.csv` | country |
| `reference_country_prices.csv` | reference in a country (a "cell") used in the comparison |
| `stock_age_by_model.csv` | model family (plus one row for all models): how long the watches for sale had been listed |
| `sell_through_new_listings.csv` | source set and model family (plus all models): new listings marked sold within 7 and 14 days |

### `country_summary.csv`

| Column | Description |
|---|---|
| `country_code` | ISO 3166-1 alpha-2 code of the seller's country |
| `country` | Country name |
| `ranked` | `true` when at least 10 references were compared in the country; otherwise the gap columns are empty |
| `gap_percent` | Median, over the compared references, of (country median / worldwide median − 1), in percent. Negative means cheaper |
| `range_low_percent`, `range_high_percent` | 95% range of the gap, bootstrapped over references |
| `references` | References compared in the country |
| `listings_compared` | Listings behind those references in the country |
| `sources_compared` | Sources (dealers or marketplaces) behind those listings |
| `listings_analysed` | All priced listings with a known reference in the country, compared or not |
| `sources_analysed` | Sources behind those listings |
| `largest_source_share` | Share of the compared listings held by the country's largest source (0–1) |
| `concentrated` | `true` when the largest source holds at least 70% of the compared listings |
| `marketplace_sellers` | `true` when some listings come from a marketplace whose individual sellers are not identified. The marketplace counts as one source |
| `snapshot_date` | Day the data was taken (UTC) |

### `reference_country_prices.csv`

| Column | Description |
|---|---|
| `reference` | Rolex reference number, e.g. `126610LN` |
| `model` | Model family most listings of the reference are filed under |
| `country_code`, `country` | Seller's country |
| `listings` | Listings of the reference in the country |
| `sources` | Sources behind them |
| `median_asking_usd` | Median asking price in the country, US dollars |
| `worldwide_median_usd` | Median asking price of every listing of the reference, all countries |
| `gap_percent` | `median_asking_usd / worldwide_median_usd − 1`, in percent |
| `snapshot_date` | Day the data was taken (UTC) |

## Methodology

- **Listings.** Pre-owned Rolex watches listed for sale on the snapshot day. A listing counts when it is live and
  was checked within the previous 10 days, has an asking price, a reference number and a model, and passed
  quality checks. Duplicates are counted once. A marketplace copy of a dealer's listing is not counted again.
  Prices far below a reference's median (parts, deposits, misread prices) are left out.
- **Currency.** Prices are converted to US dollars at the latest exchange rates available on the snapshot day, and re-converted
  whenever they drift more than 1% from those rates.
- **Country.** The country of the dealer. For the one marketplace in the data, a pan-European marketplace whose
  listings show the seller's country, it is that country. Its listings whose seller country cannot be read stay in
  the worldwide medians but not in any country.
- **Median.** For an even number of prices, the mean of the two middle values.
- **Cells.** A cell is one reference in one country with at least 5 listings. A reference is compared when at
  least 3 countries have a cell for it.
- **Gap.** Each cell's median is divided by the worldwide median of its reference (every listing of that
  reference, all countries). Ratios below 0.6 or above 1.6 are dropped: they usually mean a different watch under
  the same number, such as a gem-set or rare dial, not a price difference. A country's gap is the median of its
  ratios. Its 95% range comes from 2,000 bootstrap resamples over references, with a fixed seed.
- **Ranking.** A country is ranked only when at least 10 references are compared there. Countries below that
  bar are listed with their counts and no gap.
- **Robustness checks** (published in the study, not in these files): the 20 most-listed references only; at
  least 10 listings per cell and 4 countries per reference; the worldwide figure taken as the median of the
  country medians; each country's largest source removed; marketplaces removed.

The rules were fixed before the figures were computed and are the same in every edition.

## Caveats

- These are **asking prices, not sale prices**. Dealers may sell below them.
- Amounts depend on the **exchange rates available on the snapshot day**. A currency move shifts a country's figures by
  the same amount.
- **Tax treatment differs.** Japanese prices mostly include the 10% consumption tax (most listings say so).
  US prices exclude sales tax, which is added at checkout. Elsewhere, whether VAT or GST is included is not
  recorded. Import duty and tax in the buyer's own country are not included anywhere.
- **Short tracking window.** Most sources have been tracked since 2026-10-16, so there is no seasonal history yet.
- **Box and papers are not controlled.** Dealers in Hong Kong, Taiwan and Japan do not state whether a watch
  comes with its box and papers, so complete and incomplete sets are mixed.
- **Dial variants within a reference.** One reference number can cover dials and stones that sell at very
  different prices. The 0.6–1.6 range removes the extremes, not the mix.
- **Concentration.** Some countries rest on few sources. See `concentrated`, `marketplace_sellers` and
  `sources_compared` before quoting a country.

## Stock age and sell-through

Two files answer how long used Rolex sit before they sell. They come from the same sources, read on the same
day as the price files.

### `stock_age_by_model.csv`

How long the watches for sale on the snapshot day had been listed, by the date the dealer itself gives the listing.

| Column | Description |
|---|---|
| `model` | Rolex model family, or `All models`. A model has a row when it has at least 100 listings |
| `listings` | Listings measured |
| `sources` | Dealers behind them |
| `median_days_on_sale` | Median days from the dealer's listing date to the snapshot |
| `p25_days`, `p75_days` | 25th and 75th percentiles of the same (linear interpolation) |
| `over_365_days`, `over_365_days_percent` | Listings on sale for more than a year, and their share in percent |
| `under_30_days`, `under_30_days_percent` | Listings on sale for less than 30 days, and their share in percent |
| `snapshot_date` | Day the data was taken (UTC) |

### `sell_through_new_listings.csv`

Of the watches newly listed while we were watching, how many the dealer marked sold within 7 and 14 days.

| Column | Description |
|---|---|
| `source_set` | `wider` or `stricter` (see below). The stricter set is part of the wider one |
| `model` | Rolex model family, or `All models`. A model has a row when it has at least 50 new listings in the wider set; the stricter row for the same model follows, whatever its size |
| `listings` | New listings followed for at least 14 days |
| `sources` | Dealers behind them |
| `sold_within_7_days`, `sold_within_7_days_percent` | Listings marked sold within 7 days of being listed, and their share in percent |
| `sold_within_14_days`, `sold_within_14_days_percent` | The same within 14 days |
| `first_seen_from`, `first_seen_by` | The listings were first seen in this window (UTC); `first_seen_by` is 14 days before the snapshot |
| `snapshot_date` | Day the data was taken (UTC) |

### Method

- **Stock age.** Public listings of dealers (not marketplaces) on the snapshot day that carry the dealer's own
  listing date, when that date is no later than a day after we first saw the listing. A date shared by 20 or more
  listings at one dealer is a bulk import (a shop moving platform, say), not a listing date, so those listings are
  left out. Days on sale run from the dealer's date to the moment the data was read.
- **New listings.** A listing is new when it first appeared after its dealer's first complete catalogue sweep,
  so we saw it go on sale. A listing whose dealer date is more than 7 days before we first saw it was re-published,
  not newly listed, and is left out. Only listings first seen at least 14 days before the snapshot count, so every
  one has been followed for the full 14 days. Its start is the dealer's listing date when it has one (within a day
  of first sighting), otherwise the moment we first saw it.
- **Sold.** The dealer marked the listing sold: its feed or its page says sold or out of stock. A listing that
  simply disappeared is not counted as sold. A listing whose sold or removed time is earlier than its first
  sighting carries a placeholder date and is left out.
- **Wider source set.** Dealers and certified pre-owned sellers (marketplaces are excluded) that have marked at
  least 10 listings sold, leaving out sources where more than 30% of the listings flagged sold or removed since
  tracking began later came back on sale (counted once a source has at least 10 flagged listings).
- **Stricter source set.** Wider-set sources whose own new listings include at least 3 marked sold, and no fewer
  marked sold than removed. It keeps the dealers that reliably mark their sales, which also tilts it towards
  dealers that sell more, so read the two sets as a range rather than one figure.
- **Model rows** are directional: they rest on few listings and few dealers, and the dealer mix differs by model.
- **Published in the study, not in these files:** the share of each model's existing stock marked sold in the
  week before the snapshot, and the share of flagged listings that came back on sale (the reason for the
  30% rule).

### Caveats

- **Short tracking.** Most sources have been tracked since 2026-10-16, so many listings are still on sale.
  A median based only on completed sales would favour faster sellers.
- **About half of sources never mark a sale.** Their sales show only as listings disappearing, which also happens
  when a listing is edited, moved or misread, so they cannot be measured and are left out.
- **"Sold" means the dealer marked it sold**, not a confirmed sale. It can include reservations or watches pulled
  for another reason.
- **Dealer dates can be re-publish dates.** A listing edited or re-posted may carry a newer date than its first
  day on sale, so stock ages can be understated. Old listings that are no longer really for sale can overstate them.
- **Start and end dates are accurate to about a day.** Catalogues are read every 6 to 24 hours.
- **The sources differ by model and country.** A few large dealers carry much of the sell-through data.

## How to cite

> Timepiece Hunter (timepiecehunter.com), "Where used Rolex is cheapest: asking prices by country", edition
> 2026-12. https://timepiecehunter.com/research/where-used-rolex-is-cheapest

## Licence

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You may share and adapt the data for any purpose, including commercially, if you credit
"Timepiece Hunter (timepiecehunter.com)" and link to the licence. See `LICENSE`.

## Updates

A new snapshot each month, in its own `YYYY-MM` folder. Earlier editions are not changed.
The December snapshot uses the exchange rates available on 12 December 2026.

| Edition | Snapshot | Listings analysed | References compared | Cells | Stock-age listings | New listings followed (wider / stricter) |
|---|---|---|---|---|---|---|
| 2026-12 | 2026-12-13 | 20,787 | 159 | 894 | 7,163 | 3,698 / 2,806 |
| 2026-11 | 2026-11-10 | 18,794 | 150 | 818 | 7,049 | 651 / 502 |
