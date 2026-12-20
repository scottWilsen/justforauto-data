# Methodology

Source of record: <https://justforauto.com/methodology/>

## What is counted

A company record counts when it is **published**, carries a **country code**, has a **record-depth score ≥ 40**, and has either an **English description** or a **depth ≥ 70**.

The record-depth score includes the website field as one component (30 points), but a website is not a separate requirement for counting.

## Versions

| Version | Snapshot | Coverage | Zenodo DOI |
|---|---|---|---|
| 2.0 | 2026-12-19 | 33 categories × 136 countries, 1,047 rows, 98,801 counted records | [10.5281/zenodo.25416656](https://doi.org/10.5281/zenodo.25416656) |
| 1.0 | 2026-11-20 | 29 categories × 115 countries, 319 rows | [10.5281/zenodo.24381984](https://doi.org/10.5281/zenodo.24381984) |

Concept DOI (all versions): [10.5281/zenodo.24381983](https://doi.org/10.5281/zenodo.24381983).

## Record depth (0–100)

| Field present | Points |
|---|---|
| Website | 30 |
| Description | 25 |
| City | 15 |
| Phone | 10 |
| Email | 10 |
| Profile link | 5 |
| Social link | 5 |

Depth measures **how complete a record is**, not how good a company is.

## Sources

Exhibitor directories (Automechanika Shanghai/Frankfurt/Dubai, EICMA, CIMAMotor), the Messe Frankfurt market directory, OpenStreetMap business listings, Wikidata companies, and curated brand-owner mapping.

Each record carries its source label; an exhibitor record states the edition it came from.

## Known limitations

- Chinese-language company names carry a **pinyin transliteration**, not an official English name. The registered Chinese name is kept on the record.
- The brand-owner mapping is **compiled from public knowledge**, not a trademark registry. Ownership changes with divestments.
- Descriptions exist in one language only. Chinese-only descriptions are not machine-translated on English pages.
- Some brand sites block automated checks; a 403 is recorded as `blocked`, never as dead.
- Counts move as records are added or re-scored. Every CSV ships with an `as_of` column.

## Licence

CC BY 4.0. Reuse with attribution to JustForAuto and a link to <https://justforauto.com/methodology/>.
