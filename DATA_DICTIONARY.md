# Data dictionary and analytical conventions

All internal data are **synthetic, not real Boston customer or studio records**.

| Dataset | Grain | Intended use |
|---|---|---|
| campaign_performance.csv | Campaign-period | Spend, impressions, clicks, leads, attributed acquisitions |
| customers.csv | Customer | Acquisition sources, segments and customer cohorts |
| customer_purchases.csv | Purchase | Repeat revenue and modeled contribution |
| monthly_budget.csv | Month/channel | Illustrative marketing planning assumptions |
| synthetic_consumer_survey.csv | Simulated response | Segmentation demonstration — NOT empirical Boston survey research |

## Key relationships
`campaign_performance.campaign_id` → `customers.campaign_id`; `customers.customer_id` → `customer_purchases.customer_id`.

## Metric definitions
- **CAC:** aligned acquisition spend / new attributed customers.
- **ROAS:** attributed revenue / ad spend, not the same as ROI.
- **Gross contribution:** revenue − estimated service-delivery costs.
- **Contribution after marketing:** cohort contribution − related acquisition spend, subtracting spend once.
- Use comparable 30/60/90-day mature cohorts.
- Attribution measures association, not incrementality; holdouts or defensible experiments are required for causal lift.

## Quality checks
Validate joins and unique IDs, overlapping date ranges, money units, duplicate records, cohort maturity, assumptions and research-source provenance. Never infer competitor profitability or customer value from public prices/reviews.
