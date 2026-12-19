# Decoding corporate strategy in the apparel industry

*Chinonso Michael-Uzor | BAIT 508 — Business Analytics Programming | UBC Sauder MBAN | Fall 2026*

How can corporate filings reveal differences in disclosed business priorities and inform competitor benchmarking? This collaborative course project combined financial analysis and natural language processing (NLP) to examine changes in apparel firms' annual-report language between 2020 and 2025 and evaluate Lululemon's operating position.

**[Read the two-page case study](apparel_industry_case_study.pdf)** · **[Explore the analysis notebook](analysis.ipynb)** · **[Validation details](VALIDATION.md)**

## Key findings

- **133 firms and 1,607 firm-year observations** in the 1994–2025 financial sample. The usable filing sample included 18 firms in 2020 and 19 in 2025; 14 appear in both.
- The proportion of firms with "product" among their ten most frequent cleaned terms rose from **22.2% to 47.4%**, while "stores" fell from **50.0% to 26.3%**. All six examined word-count shifts retain their direction in the matched sample.
- A shared-vocabulary TF-IDF sensitivity check agrees on three shifts (product, global and stores); brand reverses, while sales and wholesale remain unchanged. The result is therefore sensitive to how keywords are defined.
- The original Word2Vec model identified Oxford Industries, Carter's and Levi Strauss as the three closest text-based peers to Lululemon. A shorter full-corpus rerun recovered the same peer set (different order and scores). The financial benchmark was recalculated: Lululemon's 2025 ROA was **18.7%**, compared with a peer median of **3.6%**. Its own ROA declined from 23.9% in 2024 despite revenue growth.

![Full- and matched-sample keyword prevalence shifts](assets/keyword-shifts.png)

## Business implication

The results motivate investigation of product, international and store strategy, rather than a causal claim about market demand. A useful decision framework for Lululemon would assess additional stores, inventory and technology initiatives using incremental cash flows, margins, asset utilization and post-investment measurement. Historical company-level ROA is a diagnostic, not a project-specific investment hurdle.

## Methods

- Filter Compustat-keyed financial records to SIC major group 23 and check firm-year coverage.
- Clean 10-K Item 1 text and join it to same-year financial records.
- Extract frequent words and TF-IDF keywords; train Word2Vec embeddings.
- Compare disclosure language, including paired-company and shared-vocabulary sensitivity checks.
- Rank text-based peers by cosine similarity of keyword embeddings and compare ROA, margin and asset turnover.

## My contribution

Originally completed as a collaborative graduate course project. My contributions included sector selection/filtering, the 2025 NLP pipeline and year comparison, and the collaborative Lululemon analysis and recommendation. Other team members contributed the 2020 analysis and preliminary financial analysis. The original team disclosed Claude and ChatGPT assistance with learning, debugging, integration, report preparation and firm-analysis code. ChatGPT also assisted with this portfolio adaptation and validation.

## Reproduce the analysis

The four instructor-supplied input files are **not included**. Obtain authorized copies and follow the [data access notes](data/README.md). The notebook's original analysis and matched-firm sensitivity check use those files. Saved source-row outputs have been removed.

From the repository root, using Python 3.12:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
PYTHONHASHSEED=0 python -m jupyter lab analysis.ipynb
```

Select the virtual environment's kernel, then run the notebook from top to bottom. NLTK may download its English stopword list on first use. Full Word2Vec training is computationally intensive. For a shorter pipeline test, launch Jupyter with `APPAREL_FAST_TEST=1 PYTHONHASHSEED=0` before the same command; this trains one epoch with four workers instead of five epochs with one worker. It is not an exact replication of the original ranking.

All 51 code cells passed in the shorter training configuration on the recovered datasets. Financial and keyword findings were recalculated; the original five-epoch Word2Vec model was not fully retrained. The [validation notes](VALIDATION.md) explain what was and was not replicated.

## Limitations

Small and changing filing samples; two known mislabeled filings excluded after manual inspection; generic reporting language and retained numeric tokens; independently fitted embeddings; unharmonized financial currency units; year-end-assets ROA denominator. Similarity is not evidence of direct competition, and sample sales share is not total market share. This is exploratory business analysis, not a financial forecast.
