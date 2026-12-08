
# Mobile Phone Sales Dashboard | Power BI

An interactive 3-page Power BI dashboard that analyses mobile phone sales from **2021 to 2024** across five brands (Apple, Samsung, OnePlus, Vivo and Xiaomi). It covers sales performance, product and brand analysis, and customer insights.

## Objective

Help a business understand **what is selling, where, how customers pay, and who the customers are**, so that sales, inventory and marketing decisions can be based on data.

## Tools and Skills

- **Power BI Desktop**: data modelling, interactive visuals, slicers, page navigation
- **Power Query**: data cleaning and transformation
- **DAX**: measures and calculated columns
- Dashboard design: KPI cards, drill-down visuals, a consistent theme and navigation buttons

## Dataset

- About **4,000 transactions** and **19,000 units sold**
- 5 brands, multiple phone models, customers across many Indian cities
- Source: _add your dataset name / link here_

## Data Preparation (Power Query)

- Removed duplicate records
- Handled null / missing values
- Corrected data types
- Created calculated columns (for example age group)

## Key KPIs

| KPI | Value |
|---|---|
| Total Sales | Rs. 769.20M |
| Total Units Sold | 19K (19,150) |
| Total Transactions | 4K |
| Average Selling Price | Rs. 40.17K |
| YoY % | 44.3% |

## Dashboard Pages

### 1. Overview
KPI cards, monthly sales trend, sales by brand, sales by payment method and sales by city.

![Overview](images/01_overview.png)

### 2. Product Analysis
Total sales by brand, units sold by year and brand, and a ranked table of mobile models with sales, share, units and average selling price.

![Product Analysis](images/02_product_analysis.png)

### 3. Customer Insights
Customers by age group, average rating by brand, customers by brand and customers by year.

![Customer Insights](images/03_customer_insights.png)

## Key Insights

- **Brand performance:** Apple led with Rs. 161.62M (21.01%), followed closely by Samsung at Rs. 160.04M (20.81%). OnePlus (19.98%), Vivo (19.51%) and Xiaomi (18.69%) are also close, so the market is evenly split between brands.
- **Top models:** iPhone SE (7.7% of sales, 1,430 units), OnePlus Nord (7.5%) and Galaxy Note 20 (7.3%) were the top three models.
- **Payment methods:** UPI was the most used at 26.22% (Rs. 201.67M), followed by Debit Card (25.45%), Credit Card (24.27%) and Cash (24.06%). Sales are spread fairly evenly across all four.
- **Cities:** Delhi had the highest sales, followed by Mumbai. The other cities contributed much smaller amounts.
- **Monthly trend:** Monthly sales stayed in a stable range of roughly Rs. 20M to Rs. 25M from 2022 to 2024.
- **Customers:** The 26-35 age group was the largest (609 customers), followed by 36-45 (602) and 46-55 (586). The 55+ group was the smallest (297).
- **Ratings:** Average ratings were about 3.7 for Xiaomi, Apple, Samsung and OnePlus, and 3.6 for Vivo.
- **Customer trend:** Total customers grew from 2021 to 2022, stayed steady in 2023 and declined in 2024.

## Recommendations

- Focus marketing and stock on **Delhi and Mumbai**, the top sales cities.
- Target the **26-45 age groups**, and run offers to attract the 55+ segment.
- Work on customer satisfaction and ratings, especially for **Vivo**.
- Investigate the **decline in customers and units in 2024**.
- Promote UPI and digital payment offers.

## How to Use

1. Download or clone this repository.
2. Open `Mobile_Sales_Dashboard.pbix` in **Power BI Desktop**.
3. Use the slicers (Year, Month, Brand) and the page navigation buttons to explore. Use "Clear all slicers" to reset.

## Repository Structure

```
Mobile-Sales-Power-BI-Dashboard/
|-- README.md
|-- Mobile_Sales_Dashboard.pbix
|-- data/
|-- images/
    |-- 01_overview.png
    |-- 02_product_analysis.png
    |-- 03_customer_insights.png
```

## Author

**Joyal Reji**, Data Analyst (Fresher), Kerala, India

- LinkedIn: _add your LinkedIn profile link_
- GitHub: _add your GitHub profile link_
