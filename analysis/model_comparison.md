# Model Comparison


## Overview

Six regression models were evaluated. Five used a single independent variable (simple regression); one combined multiple predictors (multiple regression). All models use `monthly_sales` as the dependent variable. The multiple regression model (Model 6) was selected as the final model.

---

## Model 1 - Simple Regression: Footfall

| Item | Detail |
|---|---|
| **Dependent Variable** | Monthly Sales |
| **Independent Variable** | Footfall (monthly visitor count) |
| **Regression Equation** | Sales = 446,411 + 35.68 × Footfall |
| **R-Squared** | 0.7363 |
| **Coefficient** | £35.68 per additional visitor |
| **P-Value** | < 0.0001 |
| **Significant?** | Yes |
| **Business Usefulness** | High. Footfall alone explains 74% of sales variance - the strongest single predictor found. |
| **Limitations** | Does not account for marketing, store format, or inventory. Cannot support multi-lever decisions. |

---

## Model 2 - Simple Regression: Marketing Spend

| Item | Detail |
|---|---|
| **Dependent Variable** | Monthly Sales |
| **Independent Variable** | Marketing Spend (£) |
| **Regression Equation** | Sales = 560,777 + 2.13 × Marketing Spend |
| **R-Squared** | 0.1672 |
| **Coefficient** | £2.13 per £1 of marketing spend |
| **P-Value** | < 0.0001 |
| **Significant?** | Yes |
| **Business Usefulness** | Low-moderate. Confirms marketing matters but explains only 17% of variance alone. |
| **Limitations** | Large unexplained variance. Marketing spend is likely mediated through footfall and not captured here. |

---

## Model 3 - Simple Regression: Staff Count

| Item | Detail |
|---|---|
| **Dependent Variable** | Monthly Sales |
| **Independent Variable** | Staff Count |
| **Regression Equation** | Sales = 400,551 + 16,984 × Staff Count |
| **R-Squared** | 0.6523 |
| **Coefficient** | £16,984 per additional staff member |
| **P-Value** | < 0.0001 |
| **Significant?** | Yes |
| **Business Usefulness** | High as a proxy. Staff count reflects store size; larger stores have more staff and higher sales. |
| **Limitations** | Likely correlated with footfall - hiring alone will not necessarily drive the modelled uplift. |

---

## Model 4 - Simple Regression: Average Discount %

| Item | Detail |
|---|---|
| **Dependent Variable** | Monthly Sales |
| **Independent Variable** | Average Discount % |
| **Regression Equation** | Sales = 697,836 − 138,730 × Avg Discount % |
| **R-Squared** | 0.0083 |
| **Coefficient** | −£138,730 per unit increase in discount rate |
| **P-Value** | 0.1040 |
| **Significant?** | No (p > 0.05) |
| **Business Usefulness** | Minimal. Discounting has no statistically significant relationship with total sales volume alone. |
| **Limitations** | Discounting may shift product mix rather than total revenue. Does not account for margin impact. |

---

## Model 5 - Simple Regression: Inventory Availability %

| Item | Detail |
|---|---|
| **Dependent Variable** | Monthly Sales |
| **Independent Variable** | Inventory Availability % |
| **Regression Equation** | Sales = 484,814 + 2,218 × Inventory Availability % |
| **R-Squared** | 0.0131 |
| **Coefficient** | £2,218 per 1% improvement in availability |
| **P-Value** | 0.0406 |
| **Significant?** | Marginally Yes (p < 0.05) |
| **Business Usefulness** | Low standalone but conceptually important. Its effect is much better captured in the multiple model. |
| **Limitations** | Explains less than 2% of variance alone. Requires other variables to demonstrate practical impact. |

---

## Model 6 - Multiple Regression (Final Model)

| Item | Detail |
|---|---|
| **Dependent Variable** | Monthly Sales |
| **Independent Variables** | Footfall, Marketing Spend, Staff Count, Inventory Availability %, Holiday Flag, Store Type Dummies (Airport, High Street, Mall vs Residential reference) |
| **R-Squared** | **0.8249** |
| **Adjusted R-Squared** | **0.8204** |
| **F-Statistic p-value** | < 0.0001 |
| **Significant Variables** | Footfall (***), Marketing Spend (***), Inventory Avail % (***), Holiday Flag (*), Staff Count (*), Airport (***), Mall (***), High Street (**) |
| **Business Usefulness** | Very High. Explains 82% of variance; captures all major business levers. Suitable for strategic planning and benchmarking. |
| **Limitations** | Assumes linear relationships; does not capture competitive dynamics, store maturity, or macroeconomic factors. Multicollinearity risk between footfall and staff count. Four-month window only. |

---

## Comparative Summary Table

| Model | Type | R-Squared | Sig. Variables | Business Usefulness | Recommended? |
|---|---|---|---|---|---|
| Model 1 – Footfall | Simple | 0.7363 | Footfall *** | High (partial) | Partial |
| Model 2 – Marketing | Simple | 0.1672 | Marketing Spend *** | Low-moderate | No |
| Model 3 – Staff Count | Simple | 0.6523 | Staff Count *** | High (partial) | Partial |
| Model 4 – Discount % | Simple | 0.0083 | None | Minimal | No |
| Model 5 – Inventory % | Simple | 0.0131 | Inventory Avail % * | Low | No |
| **Model 6 – Multiple** | **Multiple** | **0.8249** | **All 8 predictors** | **Very High** | **YES - FINAL** |

---

## Why Model 6 Was Selected

Model 6 outperforms all simpler models across every relevant criterion:

- **Explanatory power:** R² improves from 0.74 (best simple model) to 0.82 - an 8-percentage-point gain by incorporating operational and structural variables.
- **Coverage:** It is the only model that simultaneously captures footfall, marketing, staffing, inventory, seasonality, and store format - the full set of levers available to leadership.
- **Statistical robustness:** All eight predictors are significant at the 5% level; the model's F-statistic confirms joint significance.
- **Business relevance:** The model answers the core business question - not just what correlates with sales in isolation, but which combination of factors best explains performance across the full chain.

Models 1 and 3 are useful for exploratory understanding but insufficient for decision-making. Models 4 and 5 lack the statistical power to be actionable on their own.
