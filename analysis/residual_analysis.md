# Residual Analysis - Multiple Regression

---

## Overview

Residuals are calculated as:

```
Residual = Actual Monthly Sales − Predicted Monthly Sales
```

A positive residual means the store sold more than the model predicted. A negative residual means the store sold less. Examining the largest residuals helps identify stores where the model's explanation breaks down - and where business-specific factors may be at play.

The analysis uses **Model 6** (the final multiple regression model: R² = 0.8249).

---

## Top 5 Stores with Largest Positive Residuals (Under-Predicted)

The model systematically under-predicted sales for these stores. Their actual performance exceeded what their measurable characteristics would suggest.

| Store ID | Store Type | Region | Actual Sales (£) | Predicted Sales (£) | Residual (£) |
|---|---|---|---|---|---|
| STR-1030 | Residential | West | 820,519 | 709,132 | **+111,387** |
| STR-1028 | Mall | East | 713,611 | 613,962 | **+99,649** |
| STR-1026 | Mall | East | 625,514 | 530,970 | **+94,544** |
| STR-1073 | Residential | East | 813,317 | 721,385 | **+91,932** |
| STR-1024 | Residential | West | 838,250 | 746,809 | **+91,441** |

### Business Interpretation - Over-Performing Stores

These stores outperformed their predicted sales by £90,000–£111,000 in a single month. Possible business explanations include:

- **Unrecorded local demand drivers:** A nearby construction project, population influx, or large employer may be generating footfall not reflected in the historical baseline.
- **Strong store management:** Capable store managers who improve conversion rates, customer service quality, or cross-selling are not captured in the dataset.
- **Favourable micro-location:** Factors such as proximity to a bus stop, car park, or high footfall retail anchor are not included in the model.
- **Promotional activity beyond the tracked marketing spend:** In-store events or local sponsorships not captured in `marketing_spend`.
- **Strong loyalty customer base:** Repeat customers who are not reflected in one-month footfall counts.

STR-1024 and STR-1030 (both Residential, West region) appear twice, suggesting the West Residential segment may have systematic advantages not captured in the model's store-type dummies.

---

## Top 5 Stores with Largest Negative Residuals (Over-Predicted)

The model systematically over-predicted sales for these stores. Their actual performance fell significantly short of what their characteristics would suggest.

| Store ID | Store Type | Region | Actual Sales (£) | Predicted Sales (£) | Residual (£) |
|---|---|---|---|---|---|
| STR-1017 | High Street | West | 685,379 | 850,439 | **−165,059** |
| STR-1012 | Residential | West | 595,468 | 717,437 | **−121,969** |
| STR-1023 | Mall | South | 627,172 | 739,365 | **−112,193** |
| STR-1007 | Mall | West | 800,452 | 900,174 | **−99,722** |
| STR-1001 | Residential | East | 658,920 | 756,803 | **−97,883** |

### Business Interpretation - Under-Performing Stores

These stores fell short of predicted sales by £98,000–£165,000. Possible explanations include:

- **Competitive pressure not captured:** A new or aggressive nearby competitor may be drawing customers away. The `competitor_distance_km` variable had missing values and limited variation - it may not fully capture competitive intensity.
- **Local economic downturn:** A local employer closure or reduced consumer spending in the catchment area would depress sales below the model's expectation.
- **Temporary operational issues:** Staffing shortages, maintenance disruptions, or stock delivery failures could suppress one month's performance without being reflected in averaged metrics.
- **Conversion problems:** High footfall with low conversion (browsing without buying) would make the store look stronger than it is in terms of sales.
- **STR-1017 (High Street, West)** shows the largest single negative residual at −£165,059. This store warrants specific investigation: its metrics suggest it should be performing at £850,000/month but it is achieving only £685,000.

---

## Under-Prediction vs Over-Prediction Patterns

### Are certain store types systematically over- or under-predicted?

- **Residential stores** appear in both the top positive and top negative residual lists. The model uses a single dummy baseline for all Residential stores, which may mask wide variation in Residential store locations and catchment quality.
- **Mall stores** appear in both lists (STR-1028, STR-1026 as positive; STR-1023, STR-1007 as negative), suggesting that the Mall dummy captures average Mall performance but individual Mall stores vary considerably depending on mall quality, anchor tenants, and foot traffic.
- **West region** stores appear disproportionately in both extreme lists, suggesting the West region has higher-than-average within-region performance variation that the current model does not fully capture.

### Overall Residual Pattern

The distribution of residuals appears approximately normal with a mean close to zero, which confirms that the model is unbiased on average - it does not systematically over- or under-predict across the full sample. The Durbin-Watson statistic of 1.916 (close to 2.0) indicates no severe autocorrelation in the residuals.

However, the presence of residuals as large as ±£165,000 (more than 20% of some stores' sales) confirms that store-level idiosyncrasies matter significantly. The 18% unexplained variance represents real business variation that future modelling should attempt to capture through additional variables such as store age, manager tenure, local demographic data, and competitive mapping.

---

## Residuals and Model Reliability

The model is most reliable for stores close to average on all measured dimensions. It is least reliable for:

- Stores at the extremes of footfall (very high or very low)
- Stores with unusual marketing spend relative to their store type
- Stores in the West region, which shows higher variance

Leadership should treat the model's predictions as directional estimates with a confidence interval of approximately ±£50,000–£80,000 at the individual store level.
