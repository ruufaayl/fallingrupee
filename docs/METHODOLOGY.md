# Methodology

*The Price of a Falling Rupee — academic research project, Macroeconomics (final semester)*

This document describes how the main results were obtained. Every number quoted here is produced by
[`scripts/14_simple_regression.py`](../scripts/14_simple_regression.py) and stored in
[`research/outputs/simple_regression.json`](../research/outputs/simple_regression.json).

---

## 1. Research design

| Item | Choice |
|---|---|
| Unit of observation | One month |
| Sample | January 2015 – December 2025 |
| Observations | 132 |
| Estimator | Ordinary least squares (OLS) |
| Significance level | 5% (reject H₀ when p < 0.05) |

## 2. Variables

All variables are simple monthly percentage changes:

$$x_t = 100 \times \frac{X_t - X_{t-1}}{X_{t-1}}$$

| Symbol | Variable | Built from | Timing |
|---|---|---|---|
| Y | Food Inflation | National food price index (PBS) | month *t* |
| X₁ | Rupee Depreciation | Rupees per US dollar (World Bank GEM) | month *t − 1* |
| X₂ | World Food Inflation | FAO Food Price Index | month *t − 1* |
| X₃ | Fuel & Transport Inflation | Transport price index (PBS) | month *t − 1* |
| X₄ | Last Month's Food Inflation | National food price index (PBS) | month *t − 1* |

**Why monthly % changes?** The price levels are non-stationary (Section 4.3). Regressing one trending series on another can produce a
high R² even when no relationship exists (a *spurious regression*). Monthly % changes are stationary.

**Why one-month lags?** Retail food prices adjust to cost changes with a delay. Lagging the regressors also rules out feedback from this
month's food prices to this month's regressors.

**Why include X₄?** Food inflation is persistent; including its own past value (an autoregressive term) captures that momentum and removes
residual autocorrelation.

## 3. Model

$$
Y_t = \beta_0 + \beta_1 X_{1,t-1} + \beta_2 X_{2,t-1} + \beta_3 X_{3,t-1} + \beta_4 Y_{t-1} + \varepsilon_t
$$

Each βⱼ is the change in food inflation (percentage points) associated with a one-point change in that regressor, holding the others
constant.

## 4. Tests

### 4.1 Descriptive statistics
Mean, median, standard deviation, minimum, maximum, skewness, kurtosis and growth rates of each series.

### 4.2 Correlation
Pearson correlation matrices for the price levels and for the regression variables.
Levels: food prices vs rupees per dollar r = 0.98 (a shared upward trend). Regression variables: food inflation vs last month's
depreciation r = 0.23.

### 4.3 Stationarity — Augmented Dickey-Fuller (ADF)
- **H₀:** the series has a unit root (non-stationary). **H₁:** the series is stationary.
- Specification: intercept, lag length by the Schwarz criterion (maximum 12).
- **Result:** all four price series are non-stationary in (log) levels (p ≥ 0.69); all four monthly % changes are stationary (p < 0.001).

### 4.4 Multicollinearity — Variance Inflation Factor (VIF)
VIFⱼ = 1 / (1 − R²ⱼ), where R²ⱼ comes from regressing Xⱼ on the other regressors. A VIF above 10 indicates a problem.
**Result:** VIFs range from 1.06 to 1.47 — no multicollinearity.

### 4.5 Regression — t-tests, F-test and R²

| Term | Coefficient | Std. error | t | p |
|---|---:|---:|---:|---:|
| Constant | 0.501 | 0.203 | 2.47 | 0.015 |
| Rupee Depreciation (t−1) | 0.266 | 0.097 | 2.75 | 0.007 |
| World Food Inflation (t−1) | 0.124 | 0.079 | 1.56 | 0.122 |
| Fuel & Transport Inflation (t−1) | −0.054 | 0.068 | −0.79 | 0.428 |
| Food Inflation (t−1) | 0.183 | 0.088 | 2.08 | 0.040 |

N = 132 · R² = 0.101 · adjusted R² = 0.072 · F(4, 127) = 3.56, p = 0.009.

A low R² is typical for monthly inflation, which is also driven by weather, harvests and administered prices. The F-test confirms the
regressors are jointly significant.

### 4.6 Autocorrelation — Durbin-Watson and Breusch-Godfrey LM
- **H₀:** no serial correlation in the residuals.
- Durbin-Watson = 2.04 (2 indicates none). Because the model contains a lagged dependent variable, the **Breusch-Godfrey LM test**
  (12 lags) is the decisive test: p = 0.207 → no autocorrelation.

### 4.7 Heteroskedasticity — Breusch-Pagan-Godfrey and White
- **H₀:** constant error variance (homoskedasticity).
- Breusch-Pagan-Godfrey p = 0.830; White p = 0.555 → no heteroskedasticity.

### 4.8 Normality — Jarque-Bera
- **H₀:** residuals are normally distributed.
- JB = 4.93, p = 0.085 → normality not rejected.

### 4.9 Specification — Ramsey RESET
- **H₀:** the linear specification is correct (no omitted non-linear terms).
- F = 0.30, p = 0.587 → specification accepted.

### 4.10 Asymmetry — Wald F-test
Last month's rupee change is split into a depreciation part, max(X₁, 0), and an appreciation part, min(X₁, 0), and the regression is
re-estimated.

| Part | Coefficient | p |
|---|---:|---:|
| Rupee falls (depreciation) | 0.330 | 0.004 |
| Rupee rises (appreciation) | −0.004 | 0.988 |

- **H₀:** both parts have the same coefficient. F(1, 126) = 1.35, p = 0.247 → the difference is not statistically significant.

### 4.11 Robustness
- Newey-West (HAC) standard errors: rupee depreciation remains significant (p = 0.002).
- Adding a dummy for the outlying month of May 2024: rupee depreciation remains significant (p = 0.012).

## 5. Hypotheses and decisions

| | H₀ | Test | Decision |
|---|---|---|---|
| H1 | β₁ = 0 (rupee depreciation) | t-test | **Reject** (p = 0.007) |
| H2 | β₂ = 0 (world food inflation) | t-test | Fail to reject (p = 0.122) |
| H3 | β₃ = 0 (fuel & transport inflation) | t-test | Fail to reject (p = 0.428) |
| H4 | β₄ = 0 (last month's food inflation) | t-test | **Reject** (p = 0.040) |
| H5 | β₁ = β₂ = β₃ = β₄ = 0 | F-test | **Reject** (p = 0.009) |
| H6 | Depreciation effect = appreciation effect | Wald F-test | Fail to reject (p = 0.247) |

## 6. Software and replication

- Estimation: Python 3 with `statsmodels` ([`scripts/14_simple_regression.py`](../scripts/14_simple_regression.py)).
- Excel: *Regression Data* sheet of [`deliverables/Falling_Rupee_Dataset.xlsx`](../deliverables/Falling_Rupee_Dataset.xlsx) →
  *Data ▸ Data Analysis ▸ Regression* reproduces the coefficients.
- EViews: [`eviews/simple_regression.prg`](../eviews/simple_regression.prg) runs the regression and every test above.

## 7. References

- Breusch, T. S. (1978). Testing for autocorrelation in dynamic linear models. *Australian Economic Papers*, 17(31), 334–355.
- Breusch, T. S., & Pagan, A. R. (1979). A simple test for heteroscedasticity and random coefficient variation. *Econometrica*, 47(5), 1287–1294.
- Dickey, D. A., & Fuller, W. A. (1979). Distribution of the estimators for autoregressive time series with a unit root. *Journal of the American Statistical Association*, 74(366), 427–431.
- Durbin, J., & Watson, G. S. (1950). Testing for serial correlation in least squares regression: I. *Biometrika*, 37(3/4), 409–428.
- Godfrey, L. G. (1978). Testing against general autoregressive and moving average error models when the regressors include lagged dependent variables. *Econometrica*, 46(6), 1293–1301.
- Granger, C. W. J., & Newbold, P. (1974). Spurious regressions in econometrics. *Journal of Econometrics*, 2(2), 111–120.
- Jarque, C. M., & Bera, A. K. (1980). Efficient tests for normality, homoscedasticity and serial independence of regression residuals. *Economics Letters*, 6(3), 255–259.
- Newey, W. K., & West, K. D. (1987). A simple, positive semi-definite, heteroskedasticity and autocorrelation consistent covariance matrix. *Econometrica*, 55(3), 703–708.
- Ramsey, J. B. (1969). Tests for specification errors in classical linear least-squares regression analysis. *Journal of the Royal Statistical Society B*, 31(2), 350–371.
- White, H. (1980). A heteroskedasticity-consistent covariance matrix estimator and a direct test for heteroskedasticity. *Econometrica*, 48(4), 817–838.
