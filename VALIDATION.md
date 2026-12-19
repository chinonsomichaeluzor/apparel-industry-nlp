# Validation notes

The recovered original course datasets were used in a private working directory on December 19, 2026. No source CSVs, row-level extracts, trained models or notebook output caches are included in this repository.

## Recalculated results

| Check | Result |
|---|---|
| Financial sample | 133 firms; 1,607 unique firm-years, zero duplicate firm-years |
| Financial coverage | 9 firms represented across all 32 years |
| Filing sample | 18 usable 2020 firms (20 initial matches, two manually excluded); 19 usable 2025 firms |
| Matched cohort | 14 firms |
| Original peer financial benchmark | Lululemon 2025 ROA 18.67%; median of Oxford, Carter's and Levi Strauss 3.58% |
| Lululemon ROA history | 23.87% in 2024; 18.67% in 2025 |

The six selected terms in the original word-count comparison were recalculated. Changes below are percentage points, calculated before rounding.

| Term | Full sample | Matched firms (word count) | Matched firms (shared TF-IDF) |
|---|---:|---:|---:|
| Product | +25.1 | +28.6 | +14.3 |
| Global | +15.5 | +14.3 | +14.3 |
| Brand | +13.2 | +7.1 | -7.1 |
| Stores | -23.7 | -28.6 | -14.3 |
| Sales | -17.5 | -28.6 | 0.0 |
| Wholesale | -12.0 | -7.1 | 0.0 |

All six word-count directions agree in the matched cohort. Only three agree under the shared-vocabulary TF-IDF approach, demonstrating method sensitivity. This is descriptive rather than causal.

## Execution scope

All 51 code cells executed sequentially using Python 3.12.16 and the analysis dependency versions in requirements.txt, in 201 seconds in the validation environment. This was a Python cell-by-cell execution (not a Jupyter UI session); all code cells passed. The fast-test mode trained on all filings in both years using one epoch and four workers, rather than the original five epochs and one worker.

The short 2025 run recovered the same three text-based peers, in this order: Carter's (0.9522), Oxford Industries (0.9521), Levi Strauss (0.9450). This differs from the original ranking order (Oxford, Carter's, Levi) and original scores. The financial benchmark therefore selected the same peer set in this run. Parallel Word2Vec training and environment differences can change rankings; the result is not an exact reproduction of the five-epoch embeddings.

For full training, leave APPAREL_FAST_TEST unset. The original model hyperparameters are retained by default, but a complete five-epoch rerun was not performed during this validation. The original scores in the PDF are labeled as historical.

The repository is technically ready for portfolio use, subject to permission to share the derived results under the applicable course and financial-data terms. Raw source files and output caches remain private.
