# Retrospective Technical Review

This document was prepared for the portfolio after the 2024 academic submission. It does not replace or retrospectively change the original essay.

## Evidence-based interpretation

| Topic | Interpretation and limitation |
|---|---|
| Data dimensions | Figures 2–4 show 24 rows and seven variables (one month plus six numeric sales columns); 144 is the number of sales values, not the number of wide-table rows. |
| Calendar scope | Source labels Jan 2023–Dec 2024, and SAS task output dates are in November 2024. Treat this as an assigned dataset, not verified real-world actuals available on the report date. |
| Seasonal cycle | Figure 7 specifies a 12-month cycle; two years provide only two seasonal cycles. The KC seasonal decomposition (Figure 11) and cycles (Figure 9) are exploratory, not proof of stable seasonality. |
| Raw-series white-noise tests | SAS displays white-noise probabilities on a reversed logarithmic probability scale. Small p-values appear as tall bars. Figures 10 and 19 show probabilities largely above .05 (no strong rejection of white noise at shown lags); Figures 13, 15, 17 and 21 show probabilities well below .05 at displayed lags, indicating evidence against white noise, contrary to the essay's interpretation. Lag zero is not an inferential autocorrelation result. Trend can drive autocorrelation; these results do not prove seasonal structure or causal effects. |
| Forecast method | Figure 22 shows PROC ESM with MODEL=SIMPLE, BACK=0, LEAD=3, ALPHA=.05 and no transformation. The essay says the code was adapted for other locations, but separate settings/code are not supplied. Simple exponential smoothing produces a level-only multi-step forecast, not an independently extrapolated trend. Historical rising/falling patterns should not be confused with the future forecast trajectory. |
| Model errors | Figures 35 and 47 show substantial residual serial correlation/small white-noise probabilities, suggesting unmodeled structure for Houston and Little Rock. Chicago and Oklahoma City error plots show predominantly same-sign errors, consistent with lagging a trend. The error plots are diagnostic, not holdout performance estimates. |
| Forecast uncertainty | The plotted 95% bands are model-based intervals; narrow bands do not independently establish reliable future accuracy. With BACK=0, the representative fit does not reserve a holdout. No independently verified MAE, RMSE, MAPE or forecast comparison is supplied. |
| Reporting ambiguities | The essay repeats the Little Rock paragraph; it also refers to Houston as rising in its insights after describing the decline after its peak. The correct Chicago forecast image is Figure 32, not only Figures 29–31. The historical narrative is preserved; these inconsistencies are flagged here. |

## Recommended future work (not performed)

- Recover the original authorized input and native SAS code; confirm the provenance and whether the dates are simulated.
- Evaluate naive and seasonal-naive baselines and appropriate level/trend models using rolling-origin validation where feasible; two annual cycles limit seasonal estimation and test power.
- Report out-of-sample errors by location and interval coverage; review residual diagnostics and demand uncertainty before making operational decisions.
- Do not infer the cause of sales declines or claim business outcomes from these plots.

## References for review

- [SAS/ETS PROC TIMESERIES — Correlation Analysis](https://support.sas.com/documentation/cdl/en/etsug/60372/HTML/default/etsug_timeseries_sect021.htm)
- [SAS/ETS PROC TIMESERIES — White Noise Statistics](https://support.sas.com/documentation/onlinedoc/ets/142/timeseries.pdf#page=40)
- [SAS PROC ESM documentation](https://documentation.sas.com/api/collections/pgmsascdc/v_048/docsets/etsug/content/esm.pdf?locale=en)

## Publication safeguards

Figures 1, 3 and 4 mask exact course-provided data values; Figure 1 also masks account/workspace identifiers. Figures 5, 22 and 23 mask historical account, server and session-ticket metadata. Original captures are preserved in the private source PDF. No native dataset or source PDF is included; provider/course permission remains to be confirmed for the derived plots and screenshots.
