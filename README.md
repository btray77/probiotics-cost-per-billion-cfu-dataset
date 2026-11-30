# Probiotic Cost per Billion Live Cells Dataset

12 probiotic labels for people and dogs, read from the seller or brand page on 18 November 2026 by **probiotics.best**, then priced per day and per billion live cells. Cost per day is price divided by pack count, times the daily dose. Cost per billion is cost per day divided by the billions promised in that daily dose.

The count basis matters. Align promises 10 million cells (0.01 billion) through best-by, which is why it costs about $95 per billion even though a “1 billion at manufacture” figure also appears on some packaging. Seed states AFU, not CFU, so it is not a like-for-like comparison with CFU labels. Florastor states yeast in milligrams, and FortiFlora states a count per gram, so those two have no per-billion figure here. Culturelle Women's Healthy Balance was read from a Canadian label, so it has no U.S. price.

Prices change; check the seller page. This is not medical advice, and cost per billion says nothing about whether a strain works for a given use.

## Files

### `label-counts.csv` / `label-counts.json` (12 rows)

| Column | Definition |
|---|---|
| `label` | Product name as read on the label or seller page |
| `for` | human or dog |
| `strains` | Named strain or strains, as printed |
| `billions_per_dose` | Live-cell count promised per dose, in billions (CFU unless count_basis is afu). Blank when the label does not state a per-dose count we can use |
| `billions_at_manufacture` | Count at manufacture, in billions, if the label gives one and it differs from the through-best-by count |
| `count_basis` | printed = count as printed; bestby = count promised through best-by; afu = active fluorescent units, not CFU; none = no comparable per-dose count |
| `price_usd` | List or shelf price in USD on the capture date; blank if no U.S. price was read |
| `pack_count` | Number of capsules, packets or chews in the pack that was priced |
| `doses_per_day` | Doses per day used in the cost math |
| `price_note` | How the price was listed |
| `cost_per_day_usd` | price_usd ÷ pack_count × doses_per_day |
| `cost_per_billion_usd` | cost_per_day_usd ÷ billions_per_dose; blank when there is no comparable per-dose count |
| `seller` | Seller or brand page the label and price were read from |
| `read_on` | Date the label and price were read |

## Sources

- Each row's seller or brand page (`seller`), read 18 November 2026. The arithmetic is by probiotics.best. A copy of this table is also published at [probiotics.best/labels/](https://probiotics.best/labels/).

## Source and live tool

Source and live tool: [https://probiotics.best/cost-per-billion/](https://probiotics.best/cost-per-billion/)

## Last updated

2026-11-30 (data as published on the site page; capture dates noted above).

## License

Compilation licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) by probiotics.best. Please credit "probiotics.best" and link to https://probiotics.best/cost-per-billion/.
