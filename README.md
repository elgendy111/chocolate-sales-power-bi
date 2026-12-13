# Chocolate Sales Analytics in Power BI

![Chocolate sales overview in Power BI showing five KPI cards, monthly net sales and sales by chocolate category](dashboard-preview.png)

An interactive Power BI report for reviewing chocolate sales performance across products, stores, and discounts. The model imports 1,000,000 sales rows and reconciles to 25,486,128.86 in net sales and 10,194,564.63 in reported profit. The source currency is unspecified.

## Report pages

- **Sales overview** — Track headline sales and profit metrics.
- **Products & stores** — Compare performance by product and store characteristics.
- **Discounts & data quality** — Explore discounts and review source-data issues.

The report supports page-level filtering by year, category, store format, and brand. Two unmatched product IDs are retained under **Unmapped**. Country assignments and the meaning of the customer join date require source verification.

## Open the report

Open `Chocolate.pbix` in Power BI Desktop to explore the imported model. Refreshing the model requires the source CSVs and an updated `SourceFolder` parameter.
