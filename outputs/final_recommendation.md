# Final Business Recommendation

---

## Executive Summary

A multiple regression model was built using 320 store-month observations across 80 stores. The final model explains **82.5% of the variation in monthly sales** (R² = 0.8249), giving leadership a statistically grounded basis for prioritising investment and operational decisions.

---

## Which Factors Are Most Strongly Associated With Monthly Sales?

Based on regression evidence, the following variables show the strongest and most statistically reliable association with higher monthly sales:

| Rank | Factor | Coefficient | Statistical Strength |
|---|---|---|---|
| 1 | **Footfall** | +£28.33 per visitor | *** (p < 0.0001) |
| 2 | **Inventory Availability %** | +£3,174 per 1% improvement | *** (p < 0.0001) |
| 3 | **Marketing Spend** | +£1.15 per £1 spent | *** (p < 0.0001) |
| 4 | **Store Type: Airport** | +£39,757 vs Residential | *** (p < 0.0001) |
| 5 | **Store Type: Mall** | +£29,314 vs Residential | *** (p < 0.0001) |
| 6 | **Store Type: High Street** | +£17,980 vs Residential | ** (p = 0.003) |
| 7 | **Holiday Flag** | +£14,064 in holiday months | * (p = 0.036) |
| 8 | **Staff Count** | +£2,780 per staff member | * (p = 0.029) |

---

## Which Variables Should Leadership Focus On?

**1. Footfall - the primary lever**
Footfall has the strongest individual relationship with sales (simple R² = 0.74). In the multiple model, each additional monthly visitor is associated with £28 in additional sales. Leadership should prioritise initiatives that increase in-store visits: targeted local marketing, event partnerships, loyalty programmes, and improved store accessibility.

**2. Inventory Availability - the highest-return operational fix**
Each 1 percentage point improvement in stock availability is associated with £3,174 in additional monthly sales. This is the most actionable variable in the model because it is directly controllable through better replenishment processes, demand forecasting, and supplier agreements. Stores averaging below 85% availability are leaving meaningful revenue on the table.

**3. Marketing Spend - positive but diminishing returns likely**
Each £1 of marketing spend is associated with £1.15 in additional sales - a small but statistically significant positive relationship. The model does not capture diminishing returns, so spending more is not always better. Leadership should focus on spend efficiency: targeting the right channels and store catchment areas rather than simply increasing budgets.

**4. Store Type - use as a planning input, not a decision lever**
Airport and Mall stores consistently outperform Residential stores by £29,000–£40,000 per month after controlling for other factors. This reflects inherent location advantages that cannot easily be changed for existing stores. For new store investment or lease renewal decisions, however, this finding strongly favours airport and mall formats.

**5. Holiday Planning**
Holiday periods add approximately £14,064 in sales on average. Leadership should use this to plan staffing, inventory, and promotional budgets around known holiday periods to fully capture the uplift.

---

## Which Variables Should Not Be Over-Interpreted?

**Average Discount %**
This variable was not statistically significant in simple regression (p = 0.104) and was excluded from the final model. There is no evidence in this dataset that discounting drives total sales volume. Discounting may shift which products sell rather than increasing overall revenue, and it typically reduces margin. Leadership should not expect blanket discounting campaigns to improve top-line sales.

**Customer Rating**
Customer rating showed no meaningful association with monthly sales (simple R² = 0.0007, p = 0.638). This does not mean customer satisfaction is unimportant - it likely affects long-term repeat visits and brand reputation - but in this short four-month window, it does not predict sales differences between stores. It should not be used as a short-term sales lever.

**Competitor Distance**
Competitor distance was not included in the final model as its correlation with sales was unclear and the variable had missing values. It may matter for specific store locations but cannot be reliably generalised across the chain.

---

## What Business Actions Would You Recommend?

1. **Prioritise inventory management improvement across all stores.** Set a minimum inventory availability target of 90%. Stores below this threshold should receive immediate supply chain attention. The regression evidence suggests this could generate over £3,000 in additional monthly sales per percentage point recovered.

2. **Invest in footfall-driving activities at lower-traffic stores.** Stores with footfall below 5,000 per month appear to underperform significantly. Consider local digital advertising, partnerships with nearby businesses, and in-store events to draw customers in.

3. **Review marketing spend allocation.** The positive but modest ROI of £1.15 per £1 spent suggests the current marketing mix could be optimised. Conduct channel-level analysis to identify which spend categories (digital, print, in-store) drive the footfall gains captured in the model.

4. **Use the model for store-level sales benchmarking.** The residual analysis identified stores that consistently under- or over-perform their predicted sales. Stores with large positive residuals may have unlocked best practices worth sharing. Stores with large negative residuals warrant operational review.

5. **Plan stock, staffing, and marketing budgets around holiday periods.** The holiday uplift of ~£14,000 is reliable and actionable - it should be built into planning cycles rather than treated as a surprise.

---

## Risks and Limitations Leadership Should Keep in Mind

**1. The model shows association, not causation.**
Regression identifies variables that move together with sales but does not prove that changing one variable will cause sales to change. For example, stores with high footfall may also benefit from better locations, more experienced managers, or stronger brand presence - factors not captured in this dataset. An increase in marketing spend will not automatically deliver the same footfall uplift that historical high-footfall stores enjoy.

**2. Only four months of data.**
The dataset covers a single quarter. Seasonal effects, long-term trends, and store maturity are not captured. Results should be treated as a starting point for analysis rather than a definitive long-run model.

**3. Store-level variation is not fully explained.**
18% of the variation in monthly sales remains unexplained (1 − R² = 0.175). Factors such as local competition, store age, manager quality, local demographics, and macroeconomic conditions are missing from the model and could matter significantly.

**4. Multicollinearity is a risk.**
Footfall and staff count are likely correlated - larger stores need more staff and attract more customers. The model's coefficients for each variable should be interpreted with this in mind. The condition number flagged by the regression software (1.05 × 10⁶) confirms some degree of multicollinearity, which can make individual coefficients less stable.

**5. The model assumes linear relationships.**
Reality may involve non-linear effects. For example, there may be a point of diminishing returns to footfall growth, or a threshold level of inventory availability below which sales drop sharply. These effects would require more advanced modelling techniques to capture.

**6. Causality requires experimental evidence.**
To confirm that, say, improving inventory availability by 5% will increase sales by £15,870, a controlled pilot - increasing stock levels in a subset of stores while holding others constant - would be necessary. Regression alone cannot substitute for that evidence.

---

*Analysis based on 320 store-month observations, 80 stores, Q1 2025 data. Final model: OLS multiple regression, R² = 0.8249, adjusted R² = 0.8204.*
