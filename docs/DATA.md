# Data

*The Price of a Falling Rupee — academic research project, Macroeconomics (final semester)*

## Coverage

| | |
|---|---|
| Frequency | Monthly |
| Estimation sample | January 2015 – December 2025 (132 months) |
| Missing values | None |
| Combined file | [`deliverables/Falling_Rupee_Dataset.xlsx`](../deliverables/Falling_Rupee_Dataset.xlsx) |

## Series

| Series | Unit | Source | Identifier | Used for |
|---|---|---|---|---|
| National food price index — *Food & non-alcoholic beverages* | Index, 2015-16 = 100 | Pakistan Bureau of Statistics (PBS), via the IMF CPI dataset | IMF `M.PK.PCPIF_IX` (Jan 2015 – Jul 2025); PBS *Monthly Review on Price Indices*, Table 1 (Aug – Dec 2025) | Food Inflation (Y, X₄) |
| Rupees per US dollar, period average | PKR per USD | World Bank, Global Economic Monitor | `DPANUSSPB` | Rupee Depreciation (X₁) |
| FAO Food Price Index, nominal | Index, 2014–2016 = 100 | Food and Agriculture Organization (FAO) | *Food Price Index* | World Food Inflation (X₂) |
| National transport price index | Index, 2015-16 = 100 | Pakistan Bureau of Statistics, via the IMF CPI dataset | IMF `M.PK.PCPIT_IX`; PBS Table 1 | Fuel & Transport Inflation (X₃) |

Links:
[PBS price statistics](https://www.pbs.gov.pk/price-statistics/) ·
[IMF CPI via DBnomics](https://db.nomics.world/IMF/CPI) ·
[World Bank GEM](https://databank.worldbank.org/source/global-economic-monitor-(gem)) ·
[FAO Food Price Index](https://www.fao.org/worldfoodsituation/foodpricesindex/en/)

## How the data were assembled

1. **Download** — [`scripts/01_fetch_data.py`](../scripts/01_fetch_data.py) downloads every source file into [`data/raw/`](../data/raw)
   and records its URL, UTC timestamp, size and SHA-256 checksum in [`data/metadata/download_log.csv`](../data/metadata/download_log.csv).
   Raw files are never modified.
2. **Combine** — [`scripts/02_build_dataset.py`](../scripts/02_build_dataset.py) aligns all series by calendar month. Food and transport
   prices for August–December 2025 are taken from the PBS monthly reviews (the IMF copy ends in July 2025); each month is read from the
   *following* month's review so that PBS revisions are used.
3. **Validate** — the build stops if any check fails. Results are in [`data/metadata/validation_report.json`](../data/metadata/validation_report.json):
   - PBS and IMF food, headline, transport and housing indices agree to within 0.005 index points on every overlapping month;
   - the World Bank exchange rate matches the IMF IFS period-average rate (correlation 0.99997);
   - every series covers the full sample with no missing values.
4. **Transform** — [`scripts/14_simple_regression.py`](../scripts/14_simple_regression.py) computes monthly % changes and one-month lags and
   writes the exact regression rows to [`data/processed/regression_data.csv`](../data/processed/regression_data.csv).

## Comparability note

PBS introduced a new national CPI (base 2015-16) in July 2019. From July 2019 the food and transport indices are that official series;
earlier months are the IMF's series linked to the previous CPI. Using monthly % changes limits the effect of the base change on the regression.

## Excel workbook

| Sheet | Contents |
|---|---|
| Read Me | Project description, variables and how the data were combined |
| Combined Data | Month, Food Prices, Dollar Rate, World Food Prices, Fuel & Transport Costs — with the source under each column |
| Sources | Institution, series code, link, unit and notes for every variable |
| Regression Data | The 132 rows used in the regression (Y and X₁–X₄ as monthly % changes) |
| Summary Statistics | Mean, median, standard deviation, minimum, maximum and growth of each series |

## Terms of use

The data belong to their publishers — the Pakistan Bureau of Statistics, the World Bank, the Food and Agriculture Organization and the
International Monetary Fund — and are included here for academic, non-commercial use with attribution. Please cite the original sources
when reusing them.
