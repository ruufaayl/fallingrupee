# Scripts

Reproducible pipeline for the project. Run from the repository root.

| Step | Script | What it does |
|---|---|---|
| 1 | `01_fetch_data.py` | Downloads every raw file to `data/raw/` and logs URL, time and SHA-256 |
| 2 | `02_build_dataset.py` | Builds the monthly dataset and runs the cross-source validation checks |
| 3 | `03_estimate.py` | Descriptive statistics, correlations, unit-root tests and the supplementary ARDL/NARDL models |
| 4 | `14_simple_regression.py` | **Main model**: OLS regression and every test (VIF, Durbin-Watson, Breusch-Godfrey, Breusch-Pagan, White, Jarque-Bera, RESET, Wald) |
| 5 | `04_figures.py` | Figures used in the report and slides |
| 6 | `05_build_registry.py` | Results files read by the website |
| 7 | `13_build_simple_results.py` | Plain-language results (equation, hypotheses, tests) |
| 8 | `12_build_dataset_excel.py` | Combined Excel dataset |
| 9 | `10_build_deck.py` | Slide deck with speaker notes |
| 10 | `11_build_docs.py` | Team plan, presentation script and viva guide |
| 11 | `09_build_report.py` | Project report |
| — | `06_write_eviews.py`, `07_compare_eviews.py`, `ardl_engine.py` | Supplementary ARDL/NARDL analysis and its EViews programs |
| — | `validate-registry.mjs` | Checks the website's results files before every build |
