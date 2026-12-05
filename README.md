# AI--assisted-excel-dashboard
## AdventureWorks Sales Performance Analysis – Excel Dashboard & Business Analysis

An end-to-end sales analysis of a bicycle company's data (Jan 2015 – Jun 2017): an interactive **Excel dashboard**, an independent **data validation**, and a **business analysis report** with insights, problems and recommendations.

📄 **Full report:** 

## 1. Project Overview

This project analyses 56,046 sales lines, 25,164 orders and 17,416 customers from an AdventureWorks-style sales database. I built a formula-driven Excel dashboard (KPIs, charts, dropdown filters, reconciliation checks) and then reviewed the data and dashboard the way a business analyst would: checking the numbers, finding patterns, and turning them into decisions for management.
## 2. Business Problem

Management wants to grow revenue **profitably**. The data shows strong sales growth, but it is not clear:
- whether growth is coming from higher prices, more volume or a wider product range;
- which products, regions and customers create the profit;
- where the business is too dependent on one area.

## 3. Project Objectives

- Understand revenue, gross profit and order trends over 30 months.
- Find the best and weakest categories, products and regions.
- Understand customer behaviour (income, age, repeat buying, bike vs non-bike buyers).
- Validate dashboard figures against the raw data.
- Give practical, data-backed recommendations with KPIs to track.

## 4. Dataset Description

**Source:** `AdventureWorks_db_style_RawData_for_Practice.xlsx` | **Period:** 1 Jan 2015 – 30 Jun 2017

| Table | Rows | Key fields |
|---|---|---|
| Sales | 56,046 | OrderDate, OrderNumber, ProductKey, CustomerKey, TerritoryKey, OrderQuantity, Total Sale |
| Customers | 18,148 | BirthDate, MaritalStatus, Gender, AnnualIncome, TotalChildren |
| Products | 293 | ProductSKU, ProductName, ProductCost, ProductPrice, Subcategory |
| Categories / Subcategories | 4 / 37 | Bikes, Components, Clothing, Accessories |
| Territories | 10 | Region, Country, Continent |
| Calendar | 912 | Date, Year |
**Definitions:** Revenue = `Total Sale` (Quantity × Price) · Gross Profit = Revenue − (Quantity × Cost) · Gross Margin % = Gross Profit ÷ Revenue · AOV = Revenue ÷ Orders.

**Data quality notes:** no duplicate sales rows, no unmatched keys, no zero/negative sales; 130 customers have no gender; 12 customers have implausible ages (100+); 2017 contains only six months; Components have no sales; the data has no discounts, returns, targets or channel fields.

## 5. Tools and Technologies Used

- **Microsoft Excel** – data model, formulas (INDEX/MATCH, SUMIFS, COUNTIFS), data-validation dropdown filters, charts, reconciliation checks
- **Python (pandas, matplotlib)** – independent recalculation of every figure and report charts
- **Markdown / GitHub** – documentation
## 6. Business Questions

1. How fast are revenue and gross profit growing, and is growth driven by volume, price or a wider range?
2. Which categories and products generate revenue and profit, and where is margin strongest or weakest?
3. Which countries and territories drive sales, and which are under-performing?
4. Who are the customers, how often do they buy, and which groups are most valuable?

## 7. Key Insights

1. **Volume is surging, but profit per bike has halved.** Bike units rose from 1,169 (2015 H1) to 5,689 (2017 H1), while revenue per bike fell from $3,202 to $1,489 and gross profit per bike from $1,289 to $611. The bike range grew from 25 to 60 products.
2. **A one-category business.** Bikes = 94.9% of revenue and 93.0% of gross profit. Accessories earn a 62.8% margin and appear in 67.5% of orders but are only 3.6% of revenue.
3. **Mountain Bikes lead on margin (45.8%)**, and six Mountain-200 products carry 28.8% of all revenue.
4. **Regional shifts:** the US (31.9%) and Australia (29.8%) generate 61.6% of revenue. Australia has the highest revenue per customer ($2,131) but its share fell from 33.1% to 26.2% and it has the slowest bike growth in 2017 H1 (+91.9%).
5. **Weak spots:** Southeast, Northeast and Central US together made only $21,130 (0.08%); Canada has the lowest AOV ($585).
6. **Shallow customer base:** 49.5% of buyers never bought a bike (average spend $88), and 66.4% bought only once.
7. **Best customer segments:** ages 40–59 (66.3% of revenue) and incomes of $40K–$99K (61.9% of revenue); revenue per customer rises with income ($1,094 → $2,233).
