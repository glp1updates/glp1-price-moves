# GLP-1 telehealth price moves

Every change I recorded in the listed price of a GLP-1 plan at US telehealth providers, from the first recorded move on October 13, 2026 to December 8, 2026: 108 changes at 17 providers, each with the old price, the new price, the day I recorded it and the provider's own page.

Maintained by Calin Rasniceru, founder and editor of [glp1updates.com](https://glp1updates.com). The live, dated record is at https://glp1updates.com/price-moves

## At a glance

| | |
|---|---|
| Recorded | 2026-10-13 to 2026-12-08 |
| Rows | 108, one per plan price change |
| Providers | 17 |
| Direction | 80 cuts, 26 rises, and 2 rows where a sale ended |
| Sales | 44 of the 80 cuts are limited-time sales the provider's page marks as one |
| Cuts | Median 24.7%, smallest 1.8%, largest 57.6% |
| Rises | Median 26.4%, smallest 5.3%, largest 87.0% (sale endings not counted) |
| Last 30 days | 90 changes at 12 providers in the 30 days to 2026-12-08: 63 cuts (42 of them sales), 25 rises and 2 sales that ended |
| Format | CSV, UTF-8, one header row |
| Licence | [CC BY 4.0](LICENSE) |
| DOI | [10.5281/zenodo.24056778](https://doi.org/10.5281/zenodo.24056778), always the latest version |
| Status | A snapshot. The live record keeps updating on the site. |

## A look at the file

Five of the 108 rows, trimmed to eight of the twelve columns:

| date_recorded | provider | plan | old_price_usd_per_month | new_price_usd_per_month | change_pct | sale | price_unit |
|---|---|---|---|---|---|---|---|
| 2026-10-13 | Yucca Health | GLP-1 (Semaglutide): 6-month plan | 125 | 75 | -40.0 | | month |
| 2026-11-26 | Gala | Compounded semaglutide, annual plan | 69 | 129 | +87.0 | | month |
| 2026-11-28 | MEDGm | Compounded tirzepatide, month to month | 399 | 169 | -57.6 | started | month |
| 2026-12-02 | bmiMD | Compounded Tirzepatide Microdose: month to month | 129 | 169 | +31.0 | | month |
| 2026-12-08 | SnagRx | Compounded semaglutide: flat monthly | 59 | 69 | +16.9 | ended | month |

## Load it

```python
import pandas as pd

url = "https://raw.githubusercontent.com/glp1updates/glp1-price-moves/main/glp1-price-moves-2026-12-08.csv"
moves = pd.read_csv(url, parse_dates=["date_recorded"], keep_default_na=False)
```

## What counts as a move

A change in the price of one plan between two readings, each confirmed against the provider's own page. The date is the day I recorded the new price, not necessarily the day the provider changed it.

## Files

- `glp1-price-moves-2026-12-08.csv`: 108 rows, one per move. This version.
- `glp1-price-moves-2026-11-16.csv`: the second version (50 rows), kept so earlier citations still resolve. Use the newer file.
- `glp1-price-moves-2026-11-03.csv`: the first version, kept so earlier citations still resolve. Use the newer file.
- `CITATION.cff`: the citation, used by GitHub's "Cite this repository" button.
- `LICENSE`: the CC BY 4.0 text.

## Columns

The first ten are the same as in the first version. `sale` and `price_unit` are new, at the end.

| Column | Meaning |
|---|---|
| `date_recorded` | The day the new price was recorded (YYYY-MM-DD). |
| `provider` | The provider's name. |
| `verified_partner` | `true` if glp1updates.com has an affiliate link with this provider (see Disclosure). |
| `plan` | The plan, as the provider names it. |
| `old_price_usd_per_month` | The price at the earlier reading, in US dollars: per month, or per the period `price_unit` names. |
| `new_price_usd_per_month` | The price at the later reading, in US dollars: per month, or per the period `price_unit` names. |
| `change_pct` | The change, to one decimal place. Negative is a cut. |
| `direction` | `cut` or `rise`. |
| `source_url` | The provider's own page the new price was read from. |
| `tracker_url` | The live record on glp1updates.com. |
| `sale` | `started` if the new price is a limited-time sale the provider's page marks as one; `ended` if the regular price came back after a sale; empty otherwise. |
| `price_unit` | What both prices are per: `month`, or `4 weeks` for a plan the provider prices per 4-week fill (13 charges a year, not 12). 96 rows are per month, 12 per 4 weeks. |

The two price columns keep their first-version names so older code still reads the file. Check `price_unit` before comparing a 4-week price with a monthly one.

## Read before using

- These are listed cash prices, not insured prices, and they are readings, not live prices. A price recorded on a given day may have moved since.
- Many of the lowest rates need a multi-month commitment or a prepaid term. The plan name usually says so, and the source page has the terms.
- A sale ends. 44 of the cuts are marked as sales, and 2 rows record a sale ending. When a sale ends and the regular price comes back, the record adds a row with `sale = ended`, so it can be told apart from a provider raising its price.
- One row is one plan. A provider that changes several plans at once produces several rows.
- A price can move and move back. Strut Health's compounded tirzepatide injection rose on 2026-10-26 and returned to its old price on 2026-11-02. Both moves are rows.
- Compounded medicines are mixed by a pharmacy and are not FDA-approved. The FDA does not review them for safety, effectiveness or quality before they are sold.
- A price change says nothing about a provider's quality or safety.

## Related

- [Price moves](https://glp1updates.com/price-moves): the live record, by provider and medication.
- [Live CSV](https://glp1updates.com/price-moves/csv): the same columns, rebuilt daily.
- [GLP-1 price index](https://glp1updates.com/price-index/csv): a CSV of every price on file, rebuilt daily, also CC BY 4.0.
- [Methodology](https://glp1updates.com/methodology): how a price is read, dated and made comparable.

## Licence

CC BY 4.0. Use it freely, including commercially, and credit "glp1updates.com price moves" with a link to https://glp1updates.com/price-moves.

## Disclosure

glp1updates.com earns a commission from some providers when a reader signs up through its links. Those providers are marked `verified_partner = true`. A partnership never changes how a provider is listed.

## How to cite

glp1updates.com, "GLP-1 telehealth price moves, to 2026-12-08", https://glp1updates.com/price-moves. DOI: https://doi.org/10.5281/zenodo.24056778

## Corrections

- **2026-12-08, `verified_partner` on the bmiMD rows.** The live record now lists bmiMD without an affiliate link, so its 16 rows from the 2026-11-16 version read `false`, as its new rows do. No price, date or source changed.
- **2026-11-16, eight rows from the first version.** Same dates and prices, corrected details:
  - The four Pallas Health brand-name rows (Mounjaro®, Ozempic®, Wegovy®, Zepbound®) are priced per 4 weeks, not per month. `price_unit` now says so.
  - The two Embody rows of 2026-11-03 were labelled "flat monthly". They are Embody's 12-month supply plans, and the cut is a limited-time sale (`sale = started`). The source is now the plan's own page.
  - The two Strut Health rows carry the plan's current name, "Compounded tirzepatide injection". The plan is the same.
- **2026-11-09, `verified_partner` on the Embody rows.** In the first release three of the four Embody rows had `verified_partner = false` and one had `true`. Embody is a partner at the provider level, so all four are `true`. No price, date or source changed.
