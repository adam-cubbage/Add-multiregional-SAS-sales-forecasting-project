# Intro to Business Intelligence CT

**Module 6: Critical Thinking — Option #1**

Adam S. Cubbage  
Colorado State University-Global  
24FD-MIS540-1: Intro to Business Intelligence  
Prof. Mark Bateh  
November 14, 2024

> Historical student-authored report converted to Markdown with formatting normalized. Original conclusions, including the repeated Little Rock paragraph, are retained rather than silently revised. See [retrospective technical review](TECHNICAL-NOTES.md) for corrections and limitations. Six screenshots have public-distribution masks; original PDF and underlying course-supplied sales values remain private. Figure references below point to the numbered evidence appendix.

## Option #1: The Data



This paper presents an analysis conducted using SAS OnDemand for Academics, structured into four main sections: 1) The Data, 2) Time Series, 3) Forecasting, and 4) Insights. The dataset analyzed corresponds to Option #1 of the Module 6 Critical Thinking assignment (Bateh, 2024). Screenshots documenting the process are included in Figures 1–48 in the Appendix. The paper highlights the key findings aligned with the analysis objective. Due to the extensive nature of the process, detailed images of data cleaning, preparation, code, and log reports have been minimized or limited to representative examples to avoid redundancy.

The dataset consisted of 144 sales observations across seven numeric variables: Month, KC (Kansas City), Chicago, Houston, OKCity (Oklahoma City), Omaha, and Little Rock. Initially, the data was cleaned and transformed through transposing, formatting, and filtering, resulting in six subsets, each containing sales data for one location along with their corresponding 24-month period, formatted from 01JAN2023 to 01DEC2024 (Figure 1-4). This preparation enabled a Time Series Analysis for each location and allowed for a three-month sales forecast. The objective was to identify potential seasonality and provide three-month sales projections for each location to support inventory and marketing strategies. The hypotheses are as follows:

- Null Hypothesis (H₀): There is no significant relationship between the time period (month) and motor sales across the six locations.

- Alternate Hypothesis (H₁): There is a significant relationship between the time period (month) and motor sales across the six locations.

## Time Series Analysis



The code used for the Kansas City (KC) time series analysis, along with its log details and subset overview, is presented in Figures 5–7. The same code and format were applied to the time series analyses for the other locations; therefore, screenshots for those were not included. However, the results for all six time series analyses are displayed in Figures 8–21. This section highlights the key findings from these analyses. Specifically, the results for the KC time series are shown in Figures 8–11, Chicago's results in Figures 12–13, Houston's in Figures 14–15, Oklahoma City's in Figures 16–17, Omaha's in Figures 18–19, and Little Rock's in Figures 20–21.

Although the same settings were applied to each location, Kansas City (KC) generated two additional plots that were not produced for the other locations: 1) Seasonal Cycles for Sales (Figure 9) and 2) Seasonal Decomposition/Adjustment for Sales (Figure 11). The reason for this discrepancy is unclear, though user error cannot be ruled out. The Seasonal Cycles for Sales plot overlay the 12-month sales periods as red and blue lines, illustrating seasonal patterns across two years. The seasonal cycles exhibit relatively consistent patterns, with minor variations between the years. For example, the red line dips in March (Month 3), while the blue line dips in May (Month 5), highlighting subtle differences in seasonal behavior.

The Seasonal Decomposition/Adjustment for Sales provides valuable insights into the data. The Trend-Cycle (Top Left Plot) indicates that, despite some fluctuations, sales are showing an overall upward trend, suggesting gradual improvement over time. The Seasonal-Irregular component (Top Right Plot) reveals a consistent seasonal pattern, which aligns with the seasonal cycle identified in Figure 9. The Irregular Component (Bottom Left Plot) demonstrates minimal unexplained variation, indicating that the model effectively captures the trends and seasonality, making it reliable. Finally, the Seasonally Adjusted plot (Bottom Right Plot) mirrors the fluctuations of the Trend-Cycle, further highlighting the gradual upward trend in sales.

The remaining plot types generated for the locations were consistent, making side-by-side comparisons more straightforward. Based solely on the Series Values for Sales plots, Kansas City (Figure 8) exhibits a strong seasonal component, while Omaha (Figure 18) shows a weaker seasonal component, as indicated by its peaks and troughs. Seasonality is unclear in Chicago (Figure 12) and Houston (Figure 14), and it does not appear to be present in Oklahoma City (Figure 16) or Little Rock (Figure 20). However, all locations demonstrate some form of a time-based relationship with sales trends.

The Correlations for Sales plots for each location include Autocorrelation Function (ACF), Partial Autocorrelation Function (PACF), and Inverse Autocorrelation Function (IACF) plots. Significant spikes are observed at Lag 1 for Kansas City (Figure 10) and Omaha (Figure 19). Spikes extend up to Lag 3 for Chicago (Figure 13), Houston (Figure 15), Oklahoma City (Figure 17), and Little Rock (Figure 21). However, the White Noise Probability plots indicate that only the Kansas City and Omaha models are capturing meaningful, non-random time-based relationships, while the other locations' models exhibit patterns more consistent with randomness.

Although seasonality could not be confirmed, it is evident that a time-based relationship between the month and motor sales exists in Kansas City and Omaha. This conclusion is supported by the visuals and further validated by the White Noise Probability plots, which indicate that the findings for these locations are not random. Therefore, the Alternate Hypothesis (H₁) is supported for Kansas City and Omaha. In contrast, for Chicago, Houston, Oklahoma City, and Little Rock, no significant time-based relationships were identified beyond what could be attributed to randomness. As a result, the Null Hypothesis (H₀) is supported for these locations.

## Forecasting



The screenshots documenting the three-month sales projections for each location are provided in Figures 22–48 of the Appendix. The code in Figure 22, originally used for the Kansas City model, was adapted for all locations. Details of the forecast log and input overview for the KC model are shown in Figures 23-24, respectively. The analysis includes a comparison of the different plot types across locations. The strengths and weaknesses of the models, and the location summaries will connect these comparisons to actionable insights.

The three-month sales forecast for Kansas City (Figures 25–28) remains steady at approximately 3,000 units. The flat trend, combined with narrow confidence intervals, indicates a stable sales pattern and suggests that the model is highly reliable, with minimal variability in its predictions. In contrast, the three-month forecast for Chicago (Figures 29–31) shows a significant upward trend, with sales expected to range between 3,750 and 4,250 units. While the model appears reasonably reliable, the widening confidence intervals indicate increasing uncertainty in the longer-term predictions.

The forecast for Houston (Figures 33–36) indicates a decline in sales following a peak in January 2024. The confidence intervals are moderate, suggesting that the model is fairly reliable, with a three-month sales forecast ranging from approximately 3,750 to 4,250 units. In contrast, the forecast for Oklahoma City (Figures 37–40) reveals a consistent decline in sales accompanied by wide confidence intervals, reflecting significant uncertainty in the predictions. This pattern suggests potential external influences affecting sales, which may require immediate corrective action. The three-month forecast for Oklahoma City ranges broadly, from about 1,000 to 5,250 units.

The Omaha forecast (Figures 41–44) shows slight fluctuations, maintaining stability around 5,020 units. The flat trend and narrow confidence intervals indicate a reliable sales pattern, similar to that observed in Kansas City, presenting an opportunity to optimize resources and streamline operations. In contrast, the forecast for Little Rock (Figures 45–48) reflects declining sales following a peak similar to Houston’s trend. The confidence intervals widen slightly, with a three-month projection ranging between approximately 4,550 and 4,800 units, suggesting moderate uncertainty in the predictions.

In contrast, the forecast for Little Rock (Figures 45–48) reflects declining sales following a peak similar to Houston’s trend. The confidence intervals widen slightly, with a three-month projection ranging between approximately 4,550 and 4,800 units, suggesting moderate uncertainty in the predictions.

## Insights



Both Kansas City and Omaha exhibit stable sales trends, reflecting consistent demand. Chicago and Houston show significant upward trends, potentially indicating seasonality or growth opportunities. Little Rock may also exhibit a seasonal component; however, seasonality could not be conclusively confirmed for any of the models. These locations could consider increasing inventory and staffing levels around peak periods to capitalize on potential surges in demand.

Oklahoma City’s declining sales trend highlights potential underlying challenges. Local promotional campaigns, partnerships, or market research could help address these issues. Incorporating additional variables into the model or using regression analysis might identify factors contributing to the decline. Resources could be strategically redistributed from declining markets like Oklahoma City to high-performing locations such as Chicago. Additionally, product offerings or services could be expanded in stable markets like Kansas City and Omaha to further optimize operations.

## References

Bateh, M. (2024, November). Module 6: Critical Thinking. 24FD-MIS540. Canvas Student; Canvas Student.

Cody, R. (n.d.). A gentle introduction to statistics using SAS Studio in the cloud. Retrieved from https://platform.virdocs.com/read/1951169/20/

SAS OnDemand for Academics. SAS OnDemand for Academics. (n.d.). https://welcome.oda.sas.com

## Appendix A: Proof of Work Screenshots

[Figure index and all 48 screenshots](FIGURES.md)
