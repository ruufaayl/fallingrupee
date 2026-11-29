<div align="center">

# The Price of a Falling Rupee

### Exchange-Rate Depreciation, World Food Prices and Food Inflation in Pakistan, 2015–2025

*An academic research project in applied macroeconomics and econometrics*

[![Academic project](https://img.shields.io/badge/type-academic%20research%20project-8a7036)](#about-this-project)
[![Course](https://img.shields.io/badge/course-Macroeconomics%20·%20Final%20Semester-1f2328)](#about-this-project)
[![Data](https://img.shields.io/badge/data-PBS%20·%20World%20Bank%20·%20FAO%20·%20IMF-00a888)](#data)
[![Method](https://img.shields.io/badge/method-OLS%20regression-d28e05)](#methodology)
[![Live site](https://img.shields.io/badge/live-research%20website-e5484d)](https://the-price-of-a-falling-rupee.vercel.app)
[![License](https://img.shields.io/badge/license-MIT%20(code)%20·%20CC%20BY%204.0%20(content)-555)](#license)

**[Live research website](https://the-price-of-a-falling-rupee.vercel.app)** ·
**[Dataset (Excel)](deliverables/Falling_Rupee_Dataset.xlsx)** ·
**[Report (PDF)](report/The_Price_of_a_Falling_Rupee_Report.pdf)** ·
**[Slides (PDF)](presentation/The_Price_of_a_Falling_Rupee_Deck.pdf)** ·
**[Methodology](docs/METHODOLOGY.md)** ·
**[Data documentation](docs/DATA.md)**

<br>

<img src="docs/images/hero.jpg" alt="Opening screen of the research website: Pakistan's food prices rose 194%, rupees per US dollar 178% and world food prices 23% between 2015 and 2025" width="100%">

</div>

---

## About this project

> [!NOTE]
> **This is an academic research project.** It was prepared as the final-semester research project for an undergraduate
> **Macroeconomics** course. It applies standard econometric methods to official public data in order to study a real policy question.
> The findings are statistical associations estimated for teaching and learning purposes; they are **not** investment, financial or policy advice.

Between January 2015 and December 2025, food prices in Pakistan rose by **194%**, the number of rupees needed to buy one US dollar rose by
**178%**, and world food prices (FAO Food Price Index) rose by only **23%**. Food is about a third of the Pakistani household budget. This
project asks whether the weakening rupee is driving the country's food inflation, and whether a stronger rupee brings it back down.

## Abstract

Using 132 monthly observations (January 2015 – December 2025) from the Pakistan Bureau of Statistics, the World Bank, the FAO and the IMF, we
regress monthly food inflation on the previous month's rupee depreciation, world food inflation, fuel-and-transport inflation and food
inflation. After confirming that the transformed series are stationary and that the regressors are not collinear, ordinary least squares
shows that a 1% depreciation of the rupee is followed by food prices about **0.27% higher the next month** (p = 0.007), and that food
inflation carries over from month to month (p = 0.040). World food and fuel inflation have no statistically significant monthly effect. The
model is jointly significant (F = 3.56, p = 0.009) and passes every diagnostic test: no autocorrelation, no heteroskedasticity, normal
residuals and correct functional form. Splitting the exchange rate into depreciation and appreciation months, a falling rupee raises food
inflation (p = 0.004) while a rising rupee shows no effect (p = 0.99), although the difference between the two is not statistically
significant (p = 0.25).

## Research question

> **Does a weaker rupee, along with world food prices and fuel costs, raise food inflation in Pakistan — and does a stronger rupee bring it down?**

## Model

$$
\text{Food Inflation}_t = \beta_0 + \beta_1\,\text{Rupee Depreciation}_{t-1} + \beta_2\,\text{World Food Inflation}_{t-1} + \beta_3\,\text{Fuel \& Transport Inflation}_{t-1} + \beta_4\,\text{Food Inflation}_{t-1} + \varepsilon_t
$$

| Role | Variable | Definition | Source |
|---|---|---|---|
| Dependent (Y) | **Food Inflation** | Monthly % change in the national food price index | Pakistan Bureau of Statistics |
| Independent (X₁) | **Rupee Depreciation** | Monthly % change in rupees per US dollar (previous month) | World Bank, Global Economic Monitor |
| Independent (X₂) | **World Food Inflation** | Monthly % change in the FAO Food Price Index (previous month) | FAO |
| Independent (X₃) | **Fuel & Transport Inflation** | Monthly % change in the transport price index (previous month) | Pakistan Bureau of Statistics |
| Autoregressive (X₄) | **Last Month's Food Inflation** | Food inflation in the previous month | Pakistan Bureau of Statistics |

The explanatory variables are lagged one month because prices take time to respond; this also prevents same-month feedback from food
prices to the regressors.

## Results

**Estimated equation (OLS, N = 132, R² = 0.101, F = 3.56, p = 0.009)**

```
Food Inflation = 0.50 + 0.27 Rupee Depreciation + 0.12 World Food Inflation − 0.05 Fuel & Transport Inflation + 0.18 Last Month's Food Inflation
```

| | Hypothesis (H₀) | Test | Result | Decision |
|---|---|---|---|---|
| **H1** | Rupee depreciation has no effect (β₁ = 0) | t-test | β₁ = 0.266, t = 2.75, p = 0.007 | **Reject H₀** |
| **H2** | World food inflation has no effect (β₂ = 0) | t-test | β₂ = 0.124, t = 1.56, p = 0.122 | Fail to reject H₀ |
| **H3** | Fuel & transport inflation has no effect (β₃ = 0) | t-test | β₃ = −0.054, t = −0.79, p = 0.428 | Fail to reject H₀ |
| **H4** | Last month's food inflation has no effect (β₄ = 0) | t-test | β₄ = 0.183, t = 2.08, p = 0.040 | **Reject H₀** |
| **H5** | All slopes are zero | F-test | F(4, 127) = 3.56, p = 0.009 | **Reject H₀** |
| **H6** | Depreciation and appreciation have the same effect | Wald F-test | 0.33 (p = 0.004) vs −0.00 (p = 0.988); F = 1.35, p = 0.247 | Fail to reject H₀ |

**Key findings**

1. **A weaker rupee raises food inflation.** A 1% depreciation is followed by food prices about 0.27% higher the next month (≈ 0.33% in total once the carry-over is included).
2. **Food inflation has momentum.** About 18% of last month's food inflation repeats this month.
3. **World food prices and fuel costs show no significant month-to-month effect.**
4. **A rising rupee did not bring food prices down**, although the difference from a falling rupee is not statistically proven.

<img src="docs/images/results.jpg" alt="Results section of the research website: estimated equation, regression output table and hypothesis decisions" width="100%">

## Methodology

All tests are standard and can be reproduced in Excel or EViews. Full detail: **[docs/METHODOLOGY.md](docs/METHODOLOGY.md)**.

| Stage | Test | H₀ | Result | Verdict |
|---|---|---|---|---|
| Data | Descriptive statistics | — | Food +194%, PKR/USD +178%, FAO +23% | — |
| Data | Correlation matrix | — | Levels r = 0.98; monthly changes r = 0.23 | — |
| Data | Stationarity — Augmented Dickey-Fuller | Unit root | Levels p > 0.05; monthly % changes p < 0.001 | Use % changes ✓ |
| Regression | Multicollinearity — VIF | — | Highest VIF = 1.47 | None ✓ |
| Regression | OLS t-tests | β = 0 | Rupee and AR term significant | ✓ |
| Regression | Overall significance — F-test, R² | All β = 0 | F = 3.56, p = 0.009; R² = 0.101 | Significant ✓ |
| Diagnostics | Autocorrelation — Durbin-Watson, Breusch-Godfrey (12) | No autocorrelation | DW = 2.04; BG p = 0.207 | None ✓ |
| Diagnostics | Heteroskedasticity — Breusch-Pagan, White | Constant variance | p = 0.830; p = 0.555 | None ✓ |
| Diagnostics | Normality — Jarque-Bera | Normal residuals | JB = 4.93, p = 0.085 | Normal ✓ |
| Diagnostics | Specification — Ramsey RESET | Correct form | F = 0.30, p = 0.587 | Correct ✓ |
| Extension | Asymmetry — Wald F-test | Equal effects | F = 1.35, p = 0.247 | Not proven |

<details>
<summary><b>Screenshot: the eleven tests on the research website</b></summary>
<br>
<img src="docs/images/tests.jpg" alt="Tests section of the research website showing each test with its null hypothesis, result and decision" width="100%">
</details>

## Data

Monthly, January 2015 – December 2025, 132 observations, no missing values. Every raw file is stored unmodified in
[`data/raw/`](data/raw) with its download URL, timestamp and SHA-256 checksum in
[`data/metadata/download_log.csv`](data/metadata/download_log.csv). Full documentation: **[docs/DATA.md](docs/DATA.md)**.

| Series | Source | Identifier |
|---|---|---|
| National food price index (2015-16 = 100) | Pakistan Bureau of Statistics; IMF CPI dataset | IMF `M.PK.PCPIF_IX`; PBS *Monthly Review on Price Indices*, Table 1 |
| Rupees per US dollar (monthly average) | World Bank, Global Economic Monitor | `DPANUSSPB` |
| FAO Food Price Index (2014–16 = 100) | Food and Agriculture Organization | FAO FFPI, nominal |
| Transport price index (2015-16 = 100) | Pakistan Bureau of Statistics; IMF CPI dataset | IMF `M.PK.PCPIT_IX`; PBS Table 1 |

The combined workbook **[`deliverables/Falling_Rupee_Dataset.xlsx`](deliverables/Falling_Rupee_Dataset.xlsx)** contains every series with
its source, the exact regression data, and summary statistics.

## Deliverables

| Deliverable | File |
|---|---|
| Interactive research website | [the-price-of-a-falling-rupee.vercel.app](https://the-price-of-a-falling-rupee.vercel.app) · source in [`app/`](app), [`components/`](components) |
| Combined dataset | [`deliverables/Falling_Rupee_Dataset.xlsx`](deliverables/Falling_Rupee_Dataset.xlsx) |
| Project report | [`report/The_Price_of_a_Falling_Rupee_Report.pdf`](report/The_Price_of_a_Falling_Rupee_Report.pdf) ([DOCX](report/The_Price_of_a_Falling_Rupee_Report.docx)) |
| Presentation (21 slides, 3 presenters) | [`presentation/The_Price_of_a_Falling_Rupee_Deck.pdf`](presentation/The_Price_of_a_Falling_Rupee_Deck.pdf) ([PPTX](presentation/The_Price_of_a_Falling_Rupee_Deck.pptx)) |
| Team plan, script and viva guide | [`docs/TEAM_PLAN.md`](docs/TEAM_PLAN.md) · [`docs/PRESENTATION_SCRIPT.md`](docs/PRESENTATION_SCRIPT.md) · [`docs/VIVA_GUIDE.md`](docs/VIVA_GUIDE.md) |
| EViews program | [`eviews/simple_regression.prg`](eviews/simple_regression.prg) |

## Repository structure

```
.
├── app/, components/, lib/     Research website (Next.js · TypeScript · ECharts)
├── data/
│   ├── raw/                    Original source files, never modified
│   ├── processed/              Cleaned monthly panel and regression data
│   ├── metadata/               Download log (URL, time, SHA-256), validation report, data dictionary
│   └── research/               Results files read by the website
├── deliverables/               Combined Excel dataset · team script & viva guide
├── docs/                       Methodology, data documentation, team material, README images
├── eviews/                     EViews program for the main regression (extended/ = supplementary ARDL/NARDL analysis)
├── presentation/               Slide deck (PPTX, PDF)
├── report/                     Project report (DOCX, PDF)
├── research/                   Estimation outputs (JSON), figures and source register
└── scripts/                    Reproducible pipeline: download → clean → estimate → documents
```

## Reproducing the results

**Requirements:** Python 3.11+ and Node.js 22+.

```bash
pip install -r requirements.txt
```

```bash
python scripts/01_fetch_data.py         # download every raw file (skips files already present)
python scripts/02_build_dataset.py      # build and validate the monthly dataset
python scripts/03_estimate.py           # descriptive statistics, correlations and supplementary models
python scripts/14_simple_regression.py  # main regression and all tests
python scripts/05_build_registry.py && python scripts/13_build_simple_results.py
```

```bash
python scripts/12_build_dataset_excel.py && python scripts/10_build_deck.py && python scripts/11_build_docs.py && python scripts/09_build_report.py
```

**In Excel:** open the *Regression Data* sheet of the dataset and run *Data ▸ Data Analysis ▸ Regression* with Y = column B and
X = columns C:F. **In EViews:** run [`eviews/simple_regression.prg`](eviews/simple_regression.prg). Both reproduce the coefficients above.

**Website:**

```bash
npm install
```

```bash
npm run dev
```

## Supplementary analysis

The repository also contains an extended analysis carried out during the project: an ARDL bounds-testing model and a nonlinear ARDL
(Shin, Yu & Greenwood-Nimmo, 2014) for long-run and asymmetric exchange-rate pass-through. It is kept for reference in
[`scripts/03_estimate.py`](scripts/03_estimate.py), [`research/outputs/`](research/outputs) and [`eviews/extended/`](eviews/extended), and
is not part of the main presentation.

## Limitations

- Observational time-series data: the results show tested associations with a time order, not proof of causation.
- The model explains about 10% of month-to-month variation; weather, harvests and government policy also move food prices.
- The rupee appreciated in only 49 of the 132 months, which limits the precision of the asymmetry test.
- The Pakistan Bureau of Statistics changed the CPI base year in July 2019; earlier months use the IMF's linked series.

## Citation

If you refer to this work, please cite it as below (GitHub's **"Cite this repository"** button uses [`CITATION.cff`](CITATION.cff)):

```bibtex
@misc{falling_rupee_2026,
  title        = {The Price of a Falling Rupee: Exchange-Rate Depreciation, World Food Prices and Food Inflation in Pakistan, 2015--2025},
  note         = {Academic research project, Macroeconomics (final semester)},
  year         = {2026},
  howpublished = {\url{https://github.com/ruufaayl/fallingrupee}}
}
```

## License

- **Code** (website, scripts, EViews programs): [MIT License](LICENSE).
- **Written content** (report, slides, documentation): [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Data** remain the property of their publishers — Pakistan Bureau of Statistics, World Bank, FAO and IMF — and are redistributed here
  for academic, non-commercial use with attribution. See [docs/DATA.md](docs/DATA.md).

## Acknowledgements

Data: Pakistan Bureau of Statistics · World Bank · Food and Agriculture Organization · International Monetary Fund (via DBnomics).
Software: Python (pandas, statsmodels, SciPy), Next.js, Apache ECharts. An EViews program is provided for replication.

<div align="center">
<sub>Academic research project · Macroeconomics · Final semester · 2026</sub>
</div>
