# Sales Performance Dashboard

A Power BI dashboard analyzing retail sales performance — revenue, cost of goods sold (COGS), profit, and customer trends built from a ~1,200-row sales/order dataset.

## Business Problem

A retail business needs a single view of how revenue converts to profit, which brands and product categories drive that profit, who the customers are, and how demand shifts month to month broken down by region and income level.

## Dataset

Three related tables ([data/Power_BI_project_TSA.xlsx](data/Power_BI_project_TSA.xlsx)):

| Table | Rows | Fields |
|---|---|---|
| Products | 250 | ProductID, ProductName, Category, Brand, Color, Weight |
| Customers | 250 | CustomerID, CustomerName, Region, Age, Gender, IncomeLevel, SignupDate |
| Sales | ~5,200 | SaleID, ProductID, CustomerID, Quantity, SaleDate, SalesAmount, Unit Cost |

Tables were joined on `ProductID` and `CustomerID` to build a single sales model in Power BI. Cleaning involved checking each table column by column for inconsistencies before calculating revenue, cost, and profit.

## Tools

- Power BI (DAX calculated columns, chronological month sorting, interactive filtering)
- Excel (descriptive statistics, outlier detection, initial cleaning)

## Dashboard Walkthrough

### Overview
![Sales Performance Overview](assets/01-overview.jpeg)

Headline KPIs — $3.1M total revenue, $2.2M COGS, $931.9K profit, 250 total customers filterable by product category (Accessories, Electronics) and region (East, North, South, West). Supporting visuals break down revenue by year, profit by customer income level, profit by brand, monthly customer counts, and total purchases by product color.

**Key insight:** Apple leads profit by brand at $197K, roughly 23% ahead of the next closest brands (Lenovo and Samsung, tied at $160K) a meaningful concentration in a single brand's profitability.

**Key insight:** Medium and high income customers together account for roughly 68% of profit, with high-income customers alone contributing the largest single share (37.23%, $346.9K) suggesting marketing and retention efforts could reasonably prioritize these segments.

**Key insight:** Monthly customer counts dip sharply in February (1,719) before recovering by March (1,740), pointing to a seasonal pattern worth investigating alongside promotional timing.

## Skills Demonstrated

- Data cleaning (categorical field standardization, outlier detection)
- Deriving business metrics (revenue, COGS, profit) from transactional data
- DAX for calculated columns and custom sort orders
- Dashboard design for at-a-glance business performance tracking

