# Yulu_business_case_hypothesis_testing
Yulu is India’s leading micro-mobility service provider and wants to expand its business operations by studying the current demand trajectory. With analytics and hypothesis testing we are providing vialble solutions and recommend business strategies for its expansion.

**About Yulu**

Yulu is India’s leading micro-mobility service provider, which offers unique vehicles for the daily commute. Starting off as a mission to eliminate traffic congestion in India, Yulu provides the safest commute solution through a user-friendly mobile app to enable shared, solo and sustainable commuting.

Yulu zones are located at all the appropriate locations (including metro stations, bus stands, office spaces, residential areas, corporate offices, etc) to make those first and last miles smooth, affordable, and convenient!

**Business Problem**

Yulu has recently suffered considerable dips in its revenues. They have contracted a consulting company to understand the factors on which the demand for these shared electric cycles depends. Specifically, they want to understand the factors affecting the demand for these shared electric cycles in the Indian market.


## Summary

### Core Analytical Q&A

**1. Does the 'Working Day' significantly impact bike rental volumes?**

No. Based on both  **Right-Tailed**  and  **Two-Tailed Independent T-Tests**, we failed to reject the null hypothesis. This indicates that at a 95% confidence level, the average number of cycles rented is statistically similar on both working days and non-working days.

**2. Is there a relationship between Weather and Season?**

Yes. The  **Chi-squared Test for Independence**  resulted in a near-zero p-value, leading us to reject the null hypothesis. This confirms that weather conditions are significantly dependent on the season, directly influencing how Yulu should plan for seasonal inventory.

**3. Are rental counts affected by Seasons and Weather conditions?**

Yes. Both  **ANOVA**  and  **Kruskal-Wallis**  tests confirmed significant differences in rental counts across different seasons and weather categories.

**4. What is the quantitative impact of adverse weather?**

Analysis shows a  **42.09% decrease**  in mean rental counts when weather shifts from 'Clear' to 'Light Rain/Snow'.

----------

### Key Findings & Visual Insights

-   **Commuter Patterns**: Point plots reveal that while total volume varies by season (Highest in Fall, Lowest in Spring), the peak demand hours remain consistently tied to morning and evening commute windows.
-   **Multicollinearity**: The dataset was refined by removing  `atemp`  and  `registered`  to ensure more robust statistical analysis, avoiding the 0.98 correlation between temperature metrics.
-   **Weather Sensitivity**: Tukey's HSD test pinpointed that while Clear, Cloudy, and Light Rain conditions all differ significantly from each other, 'Heavy Rain' (Category 4) lacks enough data for statistical significance, though it shows the lowest absolute demand.

----------

### Actionable Business Recommendations

-   **Dynamic Weather Discounts**: Implement automated 'Rainy Day' pricing. A 40% drop in demand suggests that price sensitivity might be a lever to maintain some volume during light precipitation.
-   **Seasonal Maintenance Scheduling**: Since demand is statistically lowest in Spring, Yulu should schedule major fleet overhauls during these months to ensure maximum availability during the high-demand Fall season.
-   **Uniform Daily Operations**: Since 'Working Day' does not statistically change demand, Yulu can maintain a consistent staffing and battery-swapping schedule throughout the week, rather than scaling down on weekends.
