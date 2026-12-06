# AdventureWorks Sales Analysis – Business Analysis Report

**Prepared by:** [Your Name] | **Role:** Data / Business Analyst (portfolio project)
**Data period analysed:** 1 Jan 2015 – 30 Jun 2017 (30 months)
**Source files:** `AdventureWorks_db_style_RawData_for_Practice.xlsx` (raw data) and `AdventureWorks_Sales_Dashboard.xlsx` (Excel dashboard)

> **How to read this report.** Every number below was recalculated directly from the raw data (Python/pandas, independent of Excel) and then compared with the values stored in the Excel dashboard. Where the data cannot answer a question, the report says so instead of guessing. Currency is shown in dollars ($) as in the dashboard. "Revenue" means the `Total Sale` column (Order Quantity × list price); "Gross profit" means Revenue − (Quantity × Product Cost).

---

## Table of Contents
1. [Business Context](#1-business-context)
2. [Business Questions](#2-business-questions)
3. [Exploratory Data Analysis](#3-exploratory-data-analysis-eda)
4. [Key Business Insights](#4-key-business-insights)
5. [Business Problems](#5-business-problems)
6. [Actionable Recommendations](#6-actionable-recommendations)
7. [Executive Summary](#7-executive-summary)
8. [Dashboard Cross-Check](#8-dashboard-cross-check-excel-vs-raw-data)
9. [Data Limitations and Gaps](#9-data-limitations-and-gaps)

---

## 1. Business Context

**What the data represents.** The dataset is a sales database for a bicycle company in the AdventureWorks style. It has seven linked tables:

| Table | Rows | What it holds |
|---|---|---|
| Sales | 56,046 | One row per product line on an order (date, order number, product, customer, territory, quantity, total sale) |
| Customers | 18,148 | Name, birth date, marital status, gender, annual income, number of children |
| Products | 293 | SKU, name, cost, list price, subcategory |
| Product categories / subcategories | 4 / 37 | Bikes, Components, Clothing, Accessories and their subcategories |
| Territories | 10 | Region, country, continent (6 countries: US, Canada, Australia, UK, Germany, France) |
| Calendar | 912 | Dates and years |

**Industry and domain.** Retail / consumer goods – specifically bicycles and cycling accessories, sold across North America, Europe and the Pacific (Australia). The domain is **sales and revenue analytics**.

**Business activities the data covers.** Customers place orders; each order has one or more product lines; each order is booked to one sales territory. The data therefore covers selling, pricing, product mix, customer purchasing and regional sales. It does **not** cover marketing, discounts, returns, inventory, targets, sales channel or salespeople.

**Main business objective.** Grow revenue **profitably**: know which products, regions and customer groups create revenue and gross profit, and where the business depends too heavily on one area.

**Scale of the business in this data**

| KPI | Value |
|---|---|
| Revenue | **$24,914,587** |
| Gross profit | **$10,457,715** (gross margin **41.97%**) |
| Orders | 25,164 |
| Units sold | 84,174 |
| Active customers (bought at least once) | 17,416 (of 18,148 in the customer table; 732 or 4.0% never bought) |
| Average order value (AOV) | $990.09 |
| Revenue per active customer | $1,430.56 |
| Products with sales | 130 of 293 (55.6% of the catalogue never sold) |

---

## 2. Business Questions

These four questions are ones management would ask, and each can be answered with the available data.

| # | Business question | Focus area |
|---|---|---|
| **Q1** | How fast is revenue and gross profit growing, and is that growth coming from more volume, higher prices or a wider product range? | Sales, revenue, trends, profitability |
| **Q2** | Which categories and products generate the revenue and the profit, and where is margin strongest or weakest? | Product / category performance, profitability |
| **Q3** | Which countries and territories drive sales, and which are under-performing or losing share? | Regional performance |
| **Q4** | Who are our customers, how often do they buy, and which groups are most valuable? | Customer behaviour |

*Questions deliberately not asked* because the data cannot answer them: target vs actual performance, discount effectiveness, return rates, channel or salesperson performance, inventory efficiency, marketing ROI.

---

## 3. Exploratory Data Analysis (EDA)

### 3.1 Data quality check

| Check | Result |
|---|---|
| Missing values | Only `Gender` – 130 of 18,148 customers (0.7%). Shown as "Not recorded" in the dashboard |
| Duplicate sales rows (same order + product) | 0 |
| Sales rows with unmatched product, customer or territory | 0 |
| Zero or negative revenue lines | 0 |
| `Total Sale` = Quantity × Product Price | True for all 56,046 rows (no discounts exist in the data) |
| Products priced below cost | 0 |
| Repeated customer names | 157 records share 78 names (79 extra records). Not merged because `CustomerKey` is the identifier |
| Unusual birth dates | 12 customers are aged 100+ on 30 Jun 2017 (oldest is 106), so some birth dates look wrong. No customer is younger than 36 |
| Incomplete year | 2017 holds January–June only, so full-year 2017 cannot be compared with 2016 directly |

### 3.2 Revenue and growth

| Period | Revenue | Gross profit | Gross margin | Orders | Customers | Units |
|---|---|---|---|---|---|---|
| 2015 | $6,404,934 | $2,601,602 | 40.6% | 2,630 | 2,630 | 2,630 |
| 2016 | $9,324,204 | $3,967,084 | 42.5% | 10,695 | 9,133 | 36,230 |
| 2017 (Jan–Jun) | $9,185,449 | $3,889,029 | 42.3% | 11,839 | 10,502 | 45,314 |

- Revenue grew **+45.6%** from 2015 to 2016 ($6.40M → $9.32M).
- Six months of 2017 ($9.19M) already equal **98.5%** of all of 2016.

![Half-year revenue](images/02_half_year_revenue.png)

| Half-year | Total revenue | Bike revenue | Bike orders (= bike units) |
|---|---|---|---|
| 2015 H1 | $3,743,654 | $3,743,654 | 1,169 |
| 2015 H2 | $2,661,280 | $2,661,280 | 1,461 |
| 2016 H1 | $2,952,868 | $2,952,868 | 1,706 |
| 2016 H2 | $6,371,336 | $5,815,839 | 3,904 |
| 2017 H1 | $9,185,449 | $8,468,855 | 5,689 |

**Like-for-like (bikes only, same months):**
- Jan–Jun 2016 vs Jan–Jun 2015: **−21.1%** ($3.74M → $2.95M), even though bike units rose +45.9% (1,169 → 1,706).
- Jan–Jun 2017 vs Jan–Jun 2016: **+186.8%** ($2.95M → $8.47M).
- Jan–Jun 2017 vs Jan–Jun 2015: **+126.2%**.
- Total revenue, H1 2017 vs H1 2016: +211.1%. This is *not* like-for-like, because Accessories and Clothing did not exist in the data before July 2016.

**Momentum.** Revenue rose from $1.27M (Jan 2017) to $1.83M (Jun 2017), **+43.4%** in five months. Jun 2017 is the highest month in the data. Dec 2016 spiked +44.2% over Nov 2016, and Dec 2015 spiked +72.6% over Nov 2015. Sep–Nov 2015 was weak (average $358K per month vs $661K in Apr–Jun 2015, −45.8%), but the same dip did **not** repeat in 2016, so there is not enough history to call it seasonal. Only the December peak appears in both years.

![Monthly revenue by category](images/01_monthly_revenue_by_category.png)

### 3.3 Category and product performance

| Category | Revenue | Share of revenue | Gross profit | Share of gross profit | Gross margin | Orders | Units |
|---|---|---|---|---|---|---|---|
| Bikes | $23,642,495 | **94.9%** | $9,726,168 | 93.0% | 41.1% | 13,929 | 13,929 |
| Accessories | $906,673 | 3.6% | $569,760 | 5.4% | **62.8%** | 16,983 | 57,809 |
| Clothing | $365,419 | 1.5% | $161,787 | 1.5% | 44.3% | 6,976 | 12,436 |

Accessories are in **67.5%** of all orders and **68.7%** of all units, yet bring only 3.6% of revenue. Components (132 products, 45% of the catalogue) have **zero sales** in the data.

![Category share and margin](images/03_category_share_margin.png)

**Subcategories (top and bottom)**

| Subcategory | Revenue | Share | Gross margin |
|---|---|---|---|
| Road Bikes | $11,287,183 | 45.3% | 38.7% |
| Mountain Bikes | $8,583,748 | 34.5% | **45.8%** |
| Touring Bikes | $3,771,565 | 15.1% | 37.8% |
| Tires and Tubes | $380,827 | 1.5% | 62.6% |
| Helmets | $205,834 | 0.8% | 63.7% |
| Jerseys | $158,565 | 0.6% | **28.4%** (lowest) |
| Caps | $35,882 | 0.1% | 34.0% |

**Products**
- Top product: Mountain-200 Black, 46 – $1,241,754 (5.0% of revenue). It matches the dashboard.
- The six **Mountain-200** variants together earn **$7.17M = 28.8% of all revenue** at a 46.0% margin.
- Top 10 products = 39.3% of revenue; top 20 = 59.6%.
- Products priced $1,500–$3,000 deliver **63.7%** of revenue from only 8.9% of units. Products priced $50 or less deliver 3.9% of revenue from 78.5% of units.
- Lowest-margin lines with meaningful sales: Short-Sleeve Classic Jersey (23.0%), Long-Sleeve Logo Jersey (34.0%), AWC Logo Cap (34.0%), Road-350-W Yellow (36.4%).

![Top 10 products](images/07_top_products.png)

**Price and range changes inside Bikes (important pattern)**

| Half-year | Revenue per bike | Gross profit per bike | Bike margin | Bike products sold | Road / Mountain / Touring share of bike revenue |
|---|---|---|---|---|---|
| 2015 H1 | $3,202 | $1,289 | 40.2% | 25 | 80% / 20% / – |
| 2015 H2 | $1,822 | $750 | 41.2% | 31 | 70% / 30% / – |
| 2016 H1 | $1,731 | $734 | 42.4% | 31 | 53% / 47% / – |
| 2016 H2 | $1,490 | $613 | 41.2% | 60 | 37% / 39% / 24% |
| 2017 H1 | $1,489 | $611 | 41.1% | 60 | 32% / 40% / 28% |

- Revenue per bike fell **53.5%** and gross profit per bike fell **52.6%** between 2015 H1 and 2017 H1, while margin % stayed around 41–42%.
- Bikes priced above $2,000 still grew: units 1,031 → 2,533 (+145.7%) and revenue $3.65M → $5.51M (+51.1%). Bikes priced $2,000 or less grew from 138 to 3,156 units, so most of the unit growth is in lower-priced models.
- The bike range widened from 25 to 60 products (41 bike products first sold in Jul 2016 alone).
- Premium **Road** bikes (above $2,000) fell from 812 units (2015 H1) to 297 units (2017 H1), −63.4%. Road Bikes' share of bike revenue dropped from 80% to 32%.

![Bike mix by half-year](images/05_bike_mix_by_half.png)

### 3.4 Regional performance

| Country | Revenue | Share | Customers | Orders | AOV | Revenue per customer | Gross margin |
|---|---|---|---|---|---|---|---|
| United States | $7,938,999 | 31.9% | 7,235 | 8,700 | $913 | $1,097 | 42.4% |
| Australia | $7,416,456 | 29.8% | 3,480 | 6,060 | $1,224 | **$2,131** | 41.5% |
| United Kingdom | $2,902,562 | 11.7% | 1,822 | 2,771 | $1,047 | $1,593 | 41.9% |
| Germany | $2,524,680 | 10.1% | 1,675 | 2,294 | $1,101 | $1,507 | 41.8% |
| France | $2,362,643 | 9.5% | 1,705 | 2,315 | $1,021 | $1,386 | 41.9% |
| Canada | $1,769,246 | 7.1% | 1,499 | 3,024 | **$585** | $1,180 | 42.8% |

- The US and Australia together are **61.6%** of revenue.
- Inside the US, **Southwest** ($4.82M, 19.4%) and **Northwest** ($3.10M, 12.4%) carry the business. **Southeast, Northeast and Central** together made only **$21,130 (0.08% of revenue)** from 33 orders and 26 customers in 30 months.
- Gross margin is almost identical across countries (41.5%–42.8%), so regional differences come from volume and mix, not margin.
- **Canada** has the lowest AOV ($585). Only 28.4% of its orders contain a bike (US 51.6%, Australia 66.3%, Germany 65.0%).
- **Australia's share is falling**: 33.1% (2015) → 31.0% (2016) → 26.2% (2017 H1). The US share moved 32.8% → 29.1% → 34.1%.
- Bikes-only growth, Jan–Jun 2017 vs Jan–Jun 2016: Canada +432.6%, US +350.3%, UK +197.0%, Germany +180.0%, France +134.2%, **Australia +91.9%** (slowest). The 2016 base was unusually low in the US (−52.6% vs 2015 H1) and Canada (−76.0%), so those two growth figures partly reflect recovery.

![Revenue by territory](images/04_territory_revenue.png)

### 3.5 Customer behaviour

**Income.** Income is grouped into five bands (the same bands used in the dashboard).

| Income band | Customers | Revenue | Share of revenue | Revenue per customer | AOV |
|---|---|---|---|---|---|
| Under $40K | 4,922 | $5,386,393 | 21.6% | $1,094 | $825 |
| $40K–$69K | 6,075 | $7,796,539 | **31.3%** | $1,283 | $912 |
| $70K–$99K | 4,348 | $7,619,247 | 30.6% | $1,752 | $1,122 |
| $100K–$149K | 1,779 | $3,460,497 | 13.9% | $1,945 | $1,224 |
| $150K+ | 292 | $651,910 | 2.6% | **$2,233** | $1,384 |

Revenue per customer rises steadily with income (2.0× from the lowest to the highest band), but the correlation between income and a customer's total spend is weak (r = 0.16). **Number of orders** matters more (r = 0.40).

![Income bands](images/06_income_band.png)

**Gender, marital status, family, age**
- Gender is balanced: Female 50.2% of revenue, Male 49.1%, Not recorded 0.6%. Revenue per customer: F $1,468, M $1,397 (+5.1%). Category mix is almost the same for both.
- Single customers spend **$1,506** each vs **$1,367** for married customers (+10.2%).
- Customers with 0–2 children spend $1,478–$1,586; customers with 4–5 children spend $1,134–$1,188.
- Ages 40–59 give **66.3%** of revenue. Ages 30–39 give 4.8% and 70+ gives 9.0%. The average buyer is 54.9 years old (median 53).

**Purchase frequency and loyalty**
- 66.4% of buyers (11,559) placed **one** order. 33.6% (5,857) placed two or more and generate **72.1%** of revenue.
- 48.5% of bike buyers (4,267 of 8,793) bought bikes in more than one order.
- Top 10% of customers = 40.3% of revenue; top 20% = 65.2%.
- Of the 2,630 customers acquired in 2015, 45.8% bought again in 2016 and 93.2% bought again at some point in 2016–17.
- Of the 6,223 customers first seen in 2016 H2, 16.4% (1,021) bought again in 2017 H1. This window is short (up to 12 months), so treat it as an early indicator.

**Bike vs non-bike customers**
- **8,623 customers (49.5% of buyers) never bought a bike.** They spent $760,505 in total (3.1% of revenue), about **$88 each**, versus about **$2,747 each** for the 8,793 bike buyers.
- Share of buyers who never bought a bike: Canada 57.4%, US 53.7%, France 53.1%, Germany 47.5%, UK 45.1%, Australia 38.9%.
- Since July 2016, **62.9%** of bike orders also include an accessory and **28.5%** include clothing.
- Accessories and Clothing grew more slowly than Bikes between 2016 H2 and 2017 H1: Accessories +27.0%, Clothing +34.0%, Bikes +45.6%. Their combined share of revenue slipped from 8.7% to 7.8%.

### 3.6 Outliers and unusual patterns

| Pattern | Evidence | Why it matters |
|---|---|---|
| Very frequent small buyers in Canada | 32 customers (31 in Canada, 1 in France) placed **13–26 orders each**, all Accessories or Clothing. Together $39,253 (0.16% of revenue). Typical Canadian customer places 1–2 orders (mean 2.02) | Inflates Canada's order count and pulls its AOV down. Worth checking whether this is real behaviour or a data artefact |
| Extreme ages | 12 customers aged 100+ (max 106); 48 aged 90+ | Birth-date errors would distort age analysis |
| Largest single orders | Top orders are $3,578.27 (one Road-150 bike) | No extreme outlier orders; the maximum order equals the highest list price |
| No Components sales | 132 products, $0 revenue | Either the company did not sell components in this period, or the data is incomplete |
| Bike orders are always 1 unit | 13,929 bike orders = 13,929 bike units | Bike revenue depends on the number of orders, not on quantity per order |
| Very weak US territories | Southeast, Northeast, Central: 0.08% of revenue | Possible coverage gap or mapping issue |

### 3.7 Risks and opportunities found in EDA

**Risks**
- 94.9% of revenue and 93.0% of gross profit depend on bikes.
- Revenue and gross profit per bike have roughly halved; growth is coming from more bikes at lower prices.
- 28.8% of revenue sits in six Mountain-200 products.
- Two-thirds of customers have bought only once.
- Almost half of all customers never buy a bike.

**Opportunities**
- Accessories earn 62.8% margin and appear in 67.5% of orders, but are only 3.6% of revenue.
- 8,623 accessory-only customers are already in the customer base.
- Mountain Bikes earn 45.8% margin versus 37.8%–38.7% for Touring and Road Bikes.
- Australia's customers spend the most ($2,131 each) – a high-value market that is growing slowest.
- Premium bikes (above $2,000) are still growing (+145.7% in units).

---

## 4. Key Business Insights

### Insight 1 – Sales volume is surging, but each bike earns about half of what it did in 2015
- **What happened?** Revenue grew from $6.40M (2015) to $9.32M (2016), and the first six months of 2017 reached $9.19M. Bike units rose from 1,169 (2015 H1) to 5,689 (2017 H1).
- **What does the data show?** Revenue per bike fell from $3,202 to $1,489 (−53.5%) and gross profit per bike from $1,289 to $611 (−52.6%). In 2016 H1, bike units grew +45.9% while bike revenue fell −21.1%.
- **Why it matters.** Growth in order count is not the same as growth in profit per sale. More bikes must be sold just to keep gross profit flat.
- **Possible reason (supported by data).** The bike range grew from 25 to 60 products, and 41 bike products first sold in July 2016. Units priced $2,000 or less grew from 138 to 3,156, while units above $2,000 grew from 1,031 to 2,533. The data has no marketing, pricing-strategy or competitor fields, so it cannot explain *why* the company widened the range.

### Insight 2 – The business is a one-category company
- **What happened?** Bikes produce 94.9% of revenue and 93.0% of gross profit. Accessories (3.6%) and Clothing (1.5%) first appeared in July 2016.
- **What does the data show?** Accessories appear in 67.5% of orders and 68.7% of units but give only 3.6% of revenue. Their margin is 62.8%, against 41.1% for bikes. Between 2016 H2 and 2017 H1, Accessories grew +27.0% and Clothing +34.0%, slower than Bikes (+45.6%), so their combined revenue share slipped from 8.7% to 7.8%.
- **Why it matters.** Any bike-demand shock hits almost the whole business. Accessories are profitable but are not scaling with bikes.
- **Possible reason.** Accessories are low-ticket items (AOV $53), and 62.9% of bike orders already include one, so growth is tied to bike volume. The data does not show product placement or promotion, so the cause of the slower growth is unknown.

### Insight 3 – Mountain Bikes are the most profitable bike line, and six products carry 28.8% of revenue
- **What happened?** Mountain Bikes' share of bike revenue rose from 20% (2015 H1) to 40% (2017 H1), while Road Bikes fell from 80% to 32%.
- **What does the data show?** Mountain Bikes earn a 45.8% margin vs 38.7% (Road) and 37.8% (Touring). The six Mountain-200 variants alone generate $7.17M (28.8% of all revenue) at 46.0% margin. The top 10 products are 39.3% of revenue.
- **Why it matters.** The shift toward Mountain Bikes is the main reason overall margin held at ~41–42% while revenue per bike fell. It also creates dependence on a single product family.
- **Possible reason.** Mountain bike volume grew 9.4× (219 → 2,052 units) between 2015 H1 and 2017 H1. The data cannot show whether this was demand-led or supply-led.

### Insight 4 – North America had a sharp bike-revenue dip in H1 2016; Australia is now the slowest-growing major market
- **What happened?** Bike revenue in Jan–Jun 2016 versus Jan–Jun 2015 fell −52.6% in the US and −76.0% in Canada, but rose in France (+50.3%), the UK (+41.8%) and Germany (+29.1%); Australia was −5.1%.
- **What does the data show?** By 2017 H1 the US had recovered to 34.1% of revenue (29.1% in 2016). Australia's share has dropped every period: 33.1% → 31.0% → 26.2%, and its bikes-only growth in Jan–Jun 2017 was +91.9%, the lowest of six countries (next lowest: France +134.2%).
- **Why it matters.** Australia is the most valuable market per customer ($2,131 vs $1,097 in the US) but is losing share. North America was the least stable region.
- **Possible reason.** The dataset has no marketing, pricing or competitor data, so the causes are not known and should be investigated by the business.

### Insight 5 – Three US territories are almost empty, and Canada sells mostly small baskets
- **What happened?** Southeast, Northeast and Central together generated $21,130 (0.08% of revenue) from 33 orders. Canada has the lowest AOV ($585).
- **What does the data show?** Only 28.4% of Canadian orders include a bike (US 51.6%, Australia 66.3%). 57.4% of Canadian buyers never bought a bike. 31 Canadian customers placed 13–26 small orders each.
- **Why it matters.** Revenue from these regions is negligible, so they either hold untapped potential or are not worth current effort. Canada's order count looks healthy but its revenue per order does not.
- **Possible reason.** Canada's mix leans toward accessories and clothing. For the three small US territories, the data does not contain enough information (no customer counts, no market size) to explain the gap.

### Insight 6 – Half of the customer base has never bought a bike, and two-thirds have bought only once
- **What happened?** 8,623 of 17,416 buyers (49.5%) bought only Accessories or Clothing. 11,559 buyers (66.4%) placed a single order.
- **What does the data show?** Accessories-only customers spent about $88 each ($760,505 in total, 3.1% of revenue), versus about $2,747 for bike buyers. Repeat customers (33.6%) bring 72.1% of revenue. Only 16.4% of customers first seen in 2016 H2 bought again in 2017 H1. Among the 2015 cohort, 45.8% bought again in 2016.
- **Why it matters.** The customer base is large but shallow; there is a big pool of customers who could be converted to bike buyers, and repeat buying drives most of the value.
- **Possible reason.** Accessories are cheap, low-commitment purchases. The data does not tell us whether these customers own a bike bought elsewhere.

### Insight 7 – Customer value rises with income, and the best segments are middle-aged and middle-income
- **What happened?** The $40K–$69K and $70K–$99K bands generate 31.3% and 30.6% of revenue. The $150K+ band is just 292 customers.
- **What does the data show?** Revenue per customer climbs from $1,094 (under $40K) to $2,233 ($150K+). Ages 40–59 give 66.3% of revenue. Gender is balanced (F 50.2% / M 49.1%). Single customers spend 10.2% more per head than married customers.
- **Why it matters.** Targeting can focus on 40–59-year-olds with household income of $40K–$99K for volume, and on higher-income customers for premium models.
- **Possible reason.** Higher income allows more expensive bikes (AOV rises from $825 to $1,384). However, income explains little of an individual customer's spend (r = 0.16); how often a customer orders matters more (r = 0.40).

---

## 5. Business Problems

| # | Problem | Supporting evidence | Business impact | KPI affected |
|---|---|---|---|---|
| **P1** | **Over-dependence on one category** | Bikes = 94.9% of revenue and 93.0% of gross profit; Components have no sales | Revenue and profit are exposed to any slowdown in bike demand | Category revenue mix; revenue concentration |
| **P2** | **Falling revenue and profit per bike** | Revenue per bike $3,202 → $1,489 (−53.5%); gross profit per bike $1,289 → $611 (−52.6%) | The business needs about twice as many bike sales to earn the same profit it earned in 2015 | Average bike price; gross profit per unit; AOV |
| **P3** | **Weak cross-sell and a low-value accessory-only customer group** | 49.5% of buyers never bought a bike; their average spend is $88; Accessories/Clothing share slipped 8.7% → 7.8% | High-margin (62.8%) products are under-used; large customer base brings little revenue | Revenue per customer; accessory attach rate; gross margin % |
| **P4** | **Low repeat purchase** | 66.4% of buyers order once; only 16.4% of 2016 H2 new customers returned in 2017 H1 | Growth depends on constantly finding new customers | Repeat purchase rate; customer lifetime value |
| **P5** | **Uneven regional performance** | Three US territories = 0.08% of revenue; Canada AOV $585; Australia share 33.1% → 26.2% | Sales effort may be misallocated; highest-value market is losing share | Revenue by region; regional AOV; market share |
| **P6** | **Product concentration and an idle catalogue** | Six Mountain-200 products = 28.8% of revenue; 163 of 293 products (55.6%) have no sales | Supply or demand problems on a few SKUs would hit revenue hard; unsold range may carry hidden costs (not measurable here) | SKU concentration; % of catalogue with sales |
| **P7** | **Low-margin product lines** | Jerseys 28.4%, Caps 34.0%, Road-350-W 36.4%, Touring 37.8%, Road 38.7% vs 41.97% overall | Growth in these lines dilutes gross margin | Gross margin % by product/subcategory |

---

## 6. Actionable Recommendations

| # | Recommendation | Why | Supporting insight | KPI to improve | How to measure success |
|---|---|---|---|---|---|
| **R1** | **Manage bike price/mix actively.** Report average revenue and gross profit per bike every month. Review whether lower-priced models are adding new customers or replacing sales of higher-priced models | Gross profit per bike has halved even though units grew 4.9× | Insight 1 | Gross profit per bike; AOV | Gross profit per bike stops falling (baseline $611 in 2017 H1) and total bike gross profit grows faster than bike units |
| **R2** | **Protect and grow Mountain Bikes while reducing single-family risk.** Keep strong availability on the Mountain-200 family, and test promotion of other Mountain models | Highest bike margin (45.8%); six products carry 28.8% of revenue | Insight 3 | Bike gross margin %; share of revenue from top 10 products | Bike margin ≥ 41.1% baseline; top-10 share of revenue (39.3%) moves down without a fall in revenue |
| **R3** | **Review pricing and cost on low-margin lines**: Short-Sleeve Classic Jersey (23.0%), logo jerseys and cap (34.0%), Road-350-W (36.4%), Touring-1000 (37.8%) | These lines sell well but earn less than the 41.97% average | Insight 3, Problem P7 | Gross margin % by subcategory | Margin on these lines rises after a price or cost change, with no sharp fall in units |
| **R4** | **Build accessory and clothing bundles with bikes** (e.g. helmet + bottle + tubes at bike checkout) and track attach rate | Accessories earn 62.8% margin; today 62.9% of bike orders include one and 28.5% include clothing. Every extra $100K of accessory revenue adds about $62.8K gross profit | Insight 2 | Accessory/clothing share of revenue (7.8%); accessory attach rate (62.9%); gross margin % | Share of revenue and attach rate rise month over month; overall gross margin rises above 41.97% |
| **R5** | **Run a "first bike" campaign for the 8,623 accessory-only customers**, starting with Canada, the US and France where the share is highest (53%–57%) | These customers already buy from the company but spend only $88 on average, versus about $2,747 for bike buyers | Insight 6 | Revenue per customer; share of customers who never bought a bike (49.5%) | Conversion rate of accessory-only customers to bike purchase (baseline to be measured); share of non-bike-only customers falls |
| **R6** | **Launch a repeat-purchase programme** for first-time buyers (follow-up offers 30–90 days after purchase, accessory replenishment such as tubes and cleaners) | 66.4% buy once; repeat customers deliver 72.1% of revenue | Insight 6 | Repeat purchase rate (33.6%); orders per customer | Repeat rate rises; share of 2016 H2 customers buying again within 12 months moves above 16.4% |
| **R7** | **Set a regional plan.** (a) Australia: find out why growth (+91.9%) lags other markets and defend share. (b) Canada: push bike promotions, because only 28.4% of its orders contain a bike. (c) Southeast, Northeast and Central: decide whether to invest or fold into neighbouring territories | Australia has the highest revenue per customer ($2,131) but a falling share; Canada's AOV is $585; three territories bring 0.08% | Insights 4 and 5 | Revenue share by region; Canada AOV; Australia growth | Australia share stops falling from 26.2%; Canada AOV rises from $585; decision on the three territories made using customer and order counts |
| **R8** | **Clean up the catalogue and data.** Confirm whether the 163 unsold products (including all 132 Components) are discontinued, not yet launched or missing from the data; correct birth dates; capture gender; investigate the 32 high-frequency Canadian customers | 55.6% of the catalogue has no sales; data issues limit analysis | Section 3.1, 3.6, Insight 5 | % of catalogue with sales; data completeness | Unsold SKUs classified; data-quality checks pass; Components either loaded or removed from reporting |

*Targets are deliberately not invented in this report. Baselines come from the data; the business should set targets once it knows its budget and capacity.*

---

## 7. Executive Summary

**Overall performance.** Between January 2015 and June 2017 the company recorded **$24.9M revenue** and **$10.5M gross profit** (41.97% margin) from 25,164 orders and 17,416 customers. Revenue grew +45.6% from 2015 to 2016, and the first half of 2017 ($9.19M) is already 98.5% of full-year 2016. June 2017 was the strongest month ($1.83M), and revenue rose 43.4% from January to June 2017.

**Major findings**
- Growth is **volume-led, not price-led**. Bike units grew from 1,169 (2015 H1) to 5,689 (2017 H1), but revenue per bike fell 53.5% to $1,489 and gross profit per bike fell 52.6% to $611. The bike range widened from 25 to 60 products.
- **Bikes = 94.9% of revenue and 93.0% of gross profit.** Accessories earn a 62.8% margin and appear in 67.5% of orders but are only 3.6% of revenue.
- **Mountain Bikes** have the best bike margin (45.8%), and six Mountain-200 products generate 28.8% of revenue.
- **The US (31.9%) and Australia (29.8%)** produce 61.6% of revenue. Australia's customers are the most valuable ($2,131 each), but its share is falling.
- **Customers:** 49.5% never bought a bike, 66.4% bought once, and the 40–59 age group and $40K–$99K incomes produce most of the revenue.

**Biggest challenges.** (1) Dependence on one category; (2) shrinking profit per bike; (3) shallow customer relationships (one-time and accessory-only buyers); (4) concentration in a few products; (5) negligible sales in three US territories and a low-value basket in Canada.

**Growth opportunities.** Cross-selling high-margin accessories; converting 8,623 accessory-only customers to bike buyers; growing Mountain Bikes; lifting repeat purchases; recovering Australia's share; and developing Canada's bike sales.

**Top 3 recommended actions**
1. **Protect profit per bike** – track revenue and gross profit per bike monthly, grow Mountain Bikes, and review pricing and cost on Road, Touring and apparel lines with margins below 39% (R1–R3).
2. **Diversify through cross-sell and conversion** – bundle accessories with bikes and run a "first bike" campaign for the 8,623 accessory-only customers (R4–R5).
3. **Deepen customer and regional relationships** – launch a repeat-purchase programme and set a clear plan for Australia, Canada and the three inactive US territories (R6–R7).

---

## 8. Dashboard Cross-Check (Excel vs Raw Data)

I compared the values stored in the dashboard workbook (`Dashboard`, `Analysis`, `Validation` and `Notes` sheets) against figures recalculated from the raw workbook.

| Dashboard figure | Dashboard value | Recalculated from raw data | Result |
|---|---|---|---|
| Revenue | $24,914,586.82 | $24,914,586.82 | ✅ Match |
| Gross profit | $10,457,715.43 | $10,457,715.43 | ✅ Match |
| Gross margin | 41.97% | 41.97% | ✅ Match |
| Units sold | 84,174 | 84,174 | ✅ Match |
| Orders / active customers | 25,164 / 17,416 | 25,164 / 17,416 | ✅ Match |
| AOV / revenue per customer | $990.09 / $1,430.56 | $990.09 / $1,430.56 | ✅ Match |
| Bikes share and margin | 94.9% / 41.1% | 94.9% / 41.1% | ✅ Match |
| Accessories margin and share | 62.8% / 3.6% | 62.8% / 3.6% | ✅ Match |
| Country revenue (all 6) | e.g. US $7,938,999; Australia $7,416,456 | Same to the dollar | ✅ Match |
| Australia + Southwest share | 49.1% | 49.1% | ✅ Match |
| Three smallest territories | 0.1% | 0.08% | ✅ Match (rounded) |
| Top subcategory | Road Bikes 45.3% | 45.3% | ✅ Match |
| Top product | Mountain-200 Black, 46 – $1,241,754 | $1,241,754 | ✅ Match |
| $40K–$69K income share | 31.3% | 31.3% | ✅ Match |
| Jun 2017 revenue and growth | $1,826,987 (+242.2%) | $1,826,987 (+242.2% vs Jun 2016) | ✅ Match |
| Monthly revenue and gross profit (all 30 months, `Analysis` sheet) | 30 monthly values | Same for every month (0 mismatches) | ✅ Match |

The `Validation` sheet lists 16 reconciliation checks, all marked PASS. I independently confirmed the key ones: row count, total revenue, distinct orders and customers, no unmatched keys, no duplicates and no zero or negative sales.

**Limits of this cross-check.** I read the values saved in the file. I did not run the dropdown filters inside Excel, so filtered views were not tested.

**Observations on the dashboard (for improvement, not errors)**
1. **Growth tiles can mislead.** Selecting 2017 compares Jan–Jun 2017 with Jan–Jun 2016, but Accessories and Clothing only started in July 2016. The workbook's own notes explain this; consider showing a bikes-only growth line next to it.
2. **Some important measures are missing:** revenue and gross profit per bike, accessory attach rate, repeat purchase rate and a new-vs-returning customer split. These drive Insights 1, 2 and 6.
3. **Number formatting is mixed.** Insight text shows `$2,49,14,587` (Indian digit grouping), while KPI cards and other text use `$1,431` style. Pick one style.
4. **"Select one year for growth" appears under every KPI** when "All" is selected. This is accurate, but a default view such as "H1 2017 vs H1 2016" would be more useful on first open.
5. **Filters are dropdowns, not slicers.** This is documented in the Notes sheet and is a valid design choice.

---

## 9. Data Limitations and Gaps

- **No targets/budgets, discounts, returns, freight, tax, channel, salesperson, order status or marketing fields**, so target-vs-actual, discount, return and channel analysis are not possible.
- **Revenue = list price × quantity.** Because there are no discounts, differences in AOV and revenue per bike come entirely from product mix, not from price changes on the same product.
- **One cost per product, with no date.** Margin trends therefore reflect product mix only; they cannot show cost inflation or supplier changes.
- **Customer country is taken from the sales territory.** The Customers table has no location column. Every customer appears in exactly one territory.
- **The period is short and incomplete.** Only 30 months, with 2017 ending in June, so seasonality cannot be confirmed (the Dec spike appears in both years; the 2015 autumn dip does not repeat in 2016).
- **Why July 2016 changed so much is not in the data.** Accessories, Clothing, Touring Bikes and 41 bike products all first appear in that month. All growth conclusions are about *what* changed, not *why*.
- **This is a practice/sample-style dataset.** Some patterns (for example the very high repeat rate among 2015 customers, and customers who place 26 small orders) may be artefacts of how the data was built, so treat the conclusions as an analytical exercise rather than facts about a real company.
- **Customer demographics have quality issues:** 130 missing genders, 12 customers aged 100+, and 157 records sharing 78 names.
