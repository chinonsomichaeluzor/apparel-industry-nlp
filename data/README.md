# Data sources and access

The BAIT 508 course supplied four input files. This project does not redistribute them or the course lecture notebooks. Obtain any necessary authorization before copying them into your local working directory.

| File (place authorized copies under `data/private/`) | Contents |
|---|---|
| `public_firms.csv` | Compustat-keyed firm financial records, 1994–2025 |
| `major_groups.csv` | SIC industry lookup |
| `2020_10K_item1_full.csv` | 2020 annual-report Item 1 text |
| `2025_10K_item1_full.csv` | 2025 annual-report Item 1 text |

The original financial source uses the Compustat company identifier (`gvkey`). The precise course dataset license or redistribution terms were not provided; do not upload raw rows, filtered subsets, or full cached notebook outputs without permission. Git ignores `data/private/` and generated output under `build/`.

For a future public-data reconstruction, the [SEC EDGAR filing archive](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data) provides publicly accessible filings, and the [SEC SIC directory](https://www.sec.gov/corpfin/division-of-corporation-finance-standard-industrial-classification-sic-code-list) provides industry definitions. These alternatives are not guaranteed to replicate the instructor's dataset, entity mapping, historical price series, or coverage. Public figures may require independent validation.

See the [WRDS data download and analysis policy](https://wrds-www.wharton.upenn.edu/pages/about/data-download-and-analysis-policy/). Use the applicable vendor agreement and instructor guidance to determine which derived results can be shared.
