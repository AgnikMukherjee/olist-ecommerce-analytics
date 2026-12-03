# E-Commerce Sales & Business Intelligence Analytics

An end-to-end analytics project on the Olist Brazilian e-commerce dataset: raw CSVs loaded into **MySQL**, validated and indexed, modelled as **SQL views**, and visualised in an interactive **Power BI** dashboard connected through **DirectQuery**.

## Tech Stack

- **MySQL / SQL**: data loading, validation, indexing, analytical views
- **Power BI Desktop**: DirectQuery, interactive dashboards
- **DAX**: KPIs, year-over-year, rolling 30-day revenue, year-to-date measures

## Workflow

1. **Load**: imported the raw Olist CSV files into MySQL.
2. **Validate**: checked data quality (nulls, duplicates, key integrity, date consistency).
3. **Optimise**: added indexes on join and filter columns to speed up queries.
4. **Model**: built SQL views for sales and business analysis.
5. **Connect**: linked MySQL to Power BI using DirectQuery.
6. **Visualise**: designed interactive report pages with DAX measures.

## Dashboard Pages

| Page | What it shows |
| --- | --- |
| Overview | Revenue, orders, customers, AOV, on-time %, rating, YoY; monthly orders; top categories; order status |
| Revenue and Category | Revenue vs last year, rolling 30-day revenue, YTD revenue, category by year |
| Category Performance | Revenue share, AOV vs orders, ratings, on-time % by category |
| Customers and Geography | Revenue by customer state and city; state by category |
| Delivery | Late orders by month, late % by state, average delivery days by category |
| Reviews | Rating distribution, positive/negative share, rating for late vs on-time orders |
| Payments | Payment type share, installments, payment value trend |
| Sellers | Seller count, revenue per seller, top sellers, seller state by category |
| Drill-through | Detail view by selected dimension |

## Key Findings

- **Revenue:** 14.21M from 98,666 orders and about 95K customers; AOV 144.07.
- **Growth:** 2018 revenue was 18% above 2017 on 21% more orders, but AOV slipped from 145.51 to 142.76.
- **Concentration:** SP, RJ and MG give 63% of revenue; the top four categories give 33%.
- **Delivery drives satisfaction:** on-time rate is 93.23%; late orders average a 2.3 rating vs 4.2 for on-time orders.
- **Weak markets:** RJ and BA have about 88% on-time delivery and a 3.82 rating, vs about 95.5% in SP, MG and PR.
- **Retention:** about 1.04 orders per customer, so most customers buy once.
- **Payments:** credit cards are 77% of payment value, with 3.63 installments on average.

## Recommendations

1. Improve last-mile delivery in RJ, BA and ES (target 95% on-time, about 1,350 fewer late orders).
2. Plan capacity for peak months; the three worst months hold 48% of late orders.
3. Bring sellers and fulfilment closer to demand and add seller scorecards.
4. Run a late-order recovery programme (proactive messages, vouchers).
5. Lift AOV, starting in SP, with bundles, shipping thresholds and installment offers.
6. Build repeat purchase through post-purchase journeys and vouchers.
7. Tune the category mix and audit quality in diapers_and_hygiene and construction_tools_safety.
8. Direct marketing to states with strong service (PR, MG, SP, RS).

## Known Data Notes

- Some monthly charts are sorted by value rather than date; sort by Year-Month for seasonality.
- Review KPI cards and the rating donut use different percentages; align their definitions.
- Payment value (20.31M) exceeds revenue (14.21M); check for repeated payment rows in joins.
- 1,451 orders have no product category.

## Repository Structure

Adjust to match your folders.

```
.
├── data/            # raw Olist CSV files (or a link to the dataset)
├── final report     # documentation of analysis 
├── sql/             # table creation, validation, indexes, views
├── powerbi/         # .pbix report file
├── screenshots/     # dashboard images
└── README.md
```

## How to Run

1. Download the [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and load the CSVs into MySQL.
2. Run the scripts in `sql/` in order: schema, validation, indexes, views.
3. Open the `.pbix` file in Power BI Desktop.
4. Update the MySQL connection (server, database, credentials) and refresh.

## Dataset

Olist Brazilian E-Commerce Public Dataset (Kaggle), covering 2016 to 2018.

## Author

Agnik Mukherjee | agnikmukherjee78@gmail.com
