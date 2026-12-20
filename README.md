# JustForAuto — brand & supplier data

Two open datasets behind <https://justforauto.com>, a sourced directory and market-intelligence platform for the automotive aftermarket and supply chain.

**Current release: v2026.12 (dataset version 2.0)** — Zenodo version DOI [10.5281/zenodo.25416656](https://doi.org/10.5281/zenodo.25416656) · concept DOI [10.5281/zenodo.24381983](https://doi.org/10.5281/zenodo.24381983).

## Datasets

| File | Rows | As of | What it is |
|---|---|---|---|
| `data/justforauto-category-country-2026-12.csv` | 1,047 | 2026-12-19 | **Current** — company record counts by product category × country (33 categories, 136 countries) |
| `data/jfa-category-country-2026-11.csv` | 319 | 2026-11-20 | Previous extract (v1.0, 29 categories, 115 countries); kept for history |
| `data/jfa-brand-owners.csv` | 201 | 2026-11-20 | Brand → parent company mapping (automotive parts, lubricants, tyres, batteries); unchanged in v2.0 |

All files are CC BY 4.0. No personal data, no contact details.

### Changes in v2.0 (December 2026)

- Snapshot dated 2026-12-19, recomputed with the same counting rule as v1.0.
- Coverage expanded to the full current product-category taxonomy (33 categories, 136 countries; 1,047 rows, 98,801 counted records) instead of 29 categories / 115 countries.
- The brand-owner file is unchanged.
- The November 2026 CSV is archived in Zenodo v1.0 and kept here unchanged; it was not revised.

## Why these exist

Most automotive supplier directories publish a count without saying what is counted. We publish the count **with the rule**: a record is counted when it is a published company record with a country code, a record-depth score of at least 40, and either an English description or a depth score of at least 70. (The record-depth score includes the website field as one component, but a website is not a separate requirement for counting.)

The rule, the sources and the known limitations are documented at [justforauto.com/methodology](https://justforauto.com/methodology/).

## Fields

`jfa-brand-owners.csv`

| Column | Meaning |
|---|---|
| `brand` | Trademark as registered |
| `brand_site` | Brand website |
| `owner` | Legal entity that owns the mark |
| `owner_country` | Headquarters country |
| `owner_city` | Headquarters city |
| `owner_site` | Owner website |

`data/justforauto-category-country-2026-12.csv` (and the 2026-11 file; same columns)

| Column | Meaning |
|---|---|
| `category` | Product category name (33 categories in the 2026-12 extract; 29 in 2026-11) |
| `country` | ISO-3166 alpha-3 code |
| `company_records` | Counted company records in that pair |
| `as_of` | Extraction date |

## Caveats

- The brand-owner mapping is **compiled from public knowledge, not a trademark registry**. Ownership changes with divestments. Verify before commercial use.
- Counts move as records are added or re-scored. The `as_of` column is the date the extract was taken.
- Chinese-language records carry a pinyin transliteration, not an official English name.

## Licence

CC BY 4.0 — reuse with attribution to JustForAuto and a link to <https://justforauto.com/methodology/>.
