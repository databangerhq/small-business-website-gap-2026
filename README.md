# Small Business Website Gap 2026 (5 countries)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25673055.svg)](https://doi.org/10.5281/zenodo.25673055)

How many small businesses still have no website? This repository holds the aggregate data behind the
[DataBanger Small Business Website Gap Report 2026](https://databanger.com/research/us-small-business-digital-presence-index-2026):
the share of businesses without a website, by country, industry and US state.

**Headline:** of 4,996,298 publicly listed businesses in the United States, United Kingdom, Canada, Australia and India,
1,253,664 (25.1%) have no website.

| Country | Businesses | No website |
|---|---:|---:|
| India | 188,686 | 49.7% |
| Canada | 618,252 | 27.3% |
| United States | 2,607,102 | 24.2% |
| United Kingdom | 980,973 | 23.6% |
| Australia | 601,285 | 21.4% |

## Files

- `data/small-business-website-gap-2026.csv`: 146 rows of aggregates. No individual business records.
- `notebooks/small-business-website-gap-2026-starter.ipynb`: a short pandas and matplotlib walkthrough.

## Columns

| Column | Meaning |
|---|---|
| `section` | `country` (all businesses in a country), `industry_by_country`, `us_industry` or `us_state` |
| `country` | Country name |
| `segment` | Industry, US state, or `All businesses` |
| `businesses` | Number of businesses counted |
| `no_website_pct` | Share with no website on their public listing (%) |
| `no_website_count` | Number with no website |
| `email_pct` | Share that publish an email address (%) |
| `phone_pct` | Share that publish a phone number (%) |

## Method

- Snapshot of publicly listed business profiles taken in December 2026, de-duplicated by listing.
- A business counts as having a website if its public listing links its own site or a social media page.
- Full method and charts: [the report page](https://databanger.com/research/us-small-business-digital-presence-index-2026).

Also on Kaggle: [dataset](https://www.kaggle.com/datasets/murshedahamed/small-business-website-gap-2026-5-countries)
and [starter notebook](https://www.kaggle.com/code/murshedahamed/small-business-website-gap-2026-starter-analysis).
Archived on Zenodo with a DOI: [10.5281/zenodo.25673055](https://doi.org/10.5281/zenodo.25673055).

## Licence and citation

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit:

> DataBanger, *Small Business Website Gap Report 2026*, https://doi.org/10.5281/zenodo.25673055

See `CITATION.cff` for a machine-readable citation.
