# EViews

| File | Purpose |
|---|---|
| `simple_regression.prg` | **Main model.** Imports the monthly data, builds the % change variables, and runs descriptive statistics, correlation, ADF unit-root tests, the OLS regression, VIF, Breusch-Godfrey, Breusch-Pagan, White, Jarque-Bera, Ramsey RESET and the asymmetry Wald test. |
| `extended/` | Supplementary analysis: ARDL bounds testing and nonlinear ARDL (see `extended/EVIEWS_EXECUTION_GUIDE.md`). |

Open `simple_regression.prg` in EViews 10 or later and click **Run**. Output tables are saved as frozen objects in the workfile
(`tb_regression`, `tb_vif`, `tb_bg`, `tb_bp`, `tb_white`, `tb_jb`, `tb_reset`, `tb_asym_wald`).
