# Data

| Folder | Contents |
|---|---|
| `raw/` | Original files exactly as downloaded (IMF via DBnomics, World Bank, FAO, PBS monthly reviews). Never edited. |
| `metadata/` | `download_log.csv` (URL, UTC time, bytes, SHA-256) · `validation_report.json` · `data_dictionary.md` |
| `processed/` | `pakistan_food_inflation_monthly.csv` (all series, 2008M07–2025M12) · `estimation_sample.csv/.xlsx` (2015M01–2025M12) · `regression_data.csv` (the 132 rows used in the regression) |
| `research/` | Results files read by the website |

Full documentation: [`docs/DATA.md`](../docs/DATA.md).
