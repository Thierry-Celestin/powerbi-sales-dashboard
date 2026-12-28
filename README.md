# Sales Dashboard (Power BI)

A one-page Power BI dashboard that shows sales performance by country, dealer location, brand and model.

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811) ![Model](https://img.shields.io/badge/model-star%20schema-blue)

> Add a screenshot of the report page here: save it as `docs/dashboard.png` and uncomment the line below.
> <!-- ![Dashboard](docs/dashboard.png) -->

## What the dashboard shows

| Visual | Question it answers |
|---|---|
| KPI cards: revenue, profit, quantity | How large is the business over the selected period? |
| Donut chart: **Revenue by Country** | Which countries bring the most revenue? |
| Map: revenue and quantity by dealer city | Where are the dealers that sell the most? |
| Combo chart: **Quantity by Model** | Which models sell the most units? |
| Combo chart: revenue and profit by brand | Which brands are the most profitable? |
| Column chart: quantity by model price (USD) | How does demand change with the price? |
| Date slicer | Filters every visual on one period. |

## Data model

The report is built on three tables, organised as a star schema around one fact table:

- `factSales`: the sales transactions (date, quantity, revenue, total price, profit)
- `dimModels`: the product dimension (brand, model, price in USD)
- `dimDealers`: the dealer dimension (city, country)


## Open it

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Open `Sales_dashboard.pbix`.

## Skills shown

Dimensional modelling (fact and dimension tables), data visualisation, KPI design, interactive filtering, Power BI Desktop.

## Possible next steps

- Add a year-over-year comparison and a profit-margin measure.
- Publish the report to the Power BI service and add row-level security by country.
