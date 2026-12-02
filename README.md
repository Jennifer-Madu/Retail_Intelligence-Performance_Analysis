# Retail Intelligence & Performance Analysis

## Project Overview

This project analyses the Global Superstore dataset to evaluate sales performance, profitability, customer activity, product demand, and shipping efficiency across different markets, regions, and countries.

Using Microsoft Excel and Power BI, I cleaned and validated the transaction data, performed exploratory analysis, developed pivot tables, and built an interactive dashboard to communicate key business insights.

## Business Objectives

- Evaluate overall sales and profit performance.
- Compare business performance across markets, regions, and countries.
- Identify high-performing and low-performing product categories and sub-categories.
- Examine customer distribution and discount patterns.
- Assess shipping efficiency across shipping modes and regions.
- Present key performance indicators through an interactive dashboard.

## Tools Used

- **Microsoft Excel:** Data cleaning, validation, pivot tables, and exploratory analysis.
- **Power BI:** Data transformation, data modelling, visualisation, and dashboard development.

## Dataset Overview

The dataset contains 51,290 transaction records and 24 original columns covering orders, customers, products, sales, discounts, profits, and shipping information.

Key fields include:

- Order ID and Order Date
- Customer ID and Customer Segment
- Country, Market, and Region
- Product Category and Sub-Category
- Sales, Quantity, Discount, and Profit
- Ship Mode, Ship Date, and Shipping Cost

## Data Cleaning and Preparation

Data preparation was carried out in Excel and Power BI.

The process included:

1. Reviewed the dataset structure and checked for missing values.
2. Identified 41,296 missing values in the Postal Code column, representing approximately 80.51% of the records. The column was excluded from the cleaned dataset due to its high proportion of missing values.
3. Checked Row ID values for duplicates; no duplicate Row IDs were detected.
4. Inspected repeated Order IDs and retained them because an order can contain multiple product-line records.
5. Converted Order Date and Ship Date into valid date formats.
6. Validated shipping dates against order dates; no records had a shipping date earlier than the order date.
7. Created a Shipping Duration field by calculating the difference between Ship Date and Order Date.
8. Reviewed data types and removed four blank rows identified during Power BI preparation.

The final Power BI dataset contained 51,290 transaction records.

## Analysis Performed

Seven pivot-table analyses were developed in Excel:

1. **Shipping Mode Performance:** Compared average shipping duration and order volume across shipping modes.
2. **Regional Performance:** Evaluated sales, profit, and profit margin across regions.
3. **Country Performance:** Examined sales, profit, and profitability at country level.
4. **Product Demand by Region:** Analysed product quantity across regions and categories.
5. **Regional Shipping Performance:** Compared average shipping duration across regions.
6. **Customer and Discount Analysis:** Examined distinct customer counts and average discount by country.
7. **Market Performance:** Compared sales, profit, and profit margin across markets.

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Sales | $12.64M |
| Total Profit | $1.47M |
| Profit Margin | 11.61% |
| Unique Customers | 1,590 |
| Total Orders | Approximately 25K |
| Total Quantity Sold | Approximately 178K |
| Average Discount | 14.29% |
| Average Order Value | $504.97 |
| Average Shipping Duration | 3.97 days |

## Key Findings

### Sales and Profitability
- APAC recorded the highest sales and total profit among the markets, with approximately $3.59M in sales and $436K in profit.
- Central recorded the highest sales and profit among the regions, generating approximately $2.82M in sales and $311K in profit.
- Canada recorded the highest market-level profit margin at 26.62%, although its total sales were comparatively low.
- North Asia recorded the highest regional profit margin at 19.52%.
- Southeast Asia had the lowest regional profit margin at 2.02%.

### Product Performance
- Office Supplies recorded the highest total quantity sold, with 108,182 units.
- Product performance varied across categories and sub-categories, with some products contributing more strongly to sales and profitability than others.

### Shipping Performance
- Average shipping duration across all transactions was approximately 3.97 days.
- First Class orders averaged 2.18 days.
- Same Day orders averaged 0.04 days.
- Second Class orders averaged 3.23 days.
- Standard Class orders averaged 5.00 days.

### Customer and Discount Analysis
- The dataset contained 1,590 unique customers.
- The overall average discount was 14.29%.

## Power BI Dashboard

The interactive Power BI report contains four pages:

1. **Executive Overview:** Summarises overall business performance through key metrics and sales and profit comparisons.
2. **Product Performance:** Explores product category and sub-category performance.
3. **Customer and Discount Analysis:** Examines customer activity and discount patterns.
4. **Geographic and Shipping Analysis:** Presents geographic performance and shipping-related metrics.

## Project Files


## Project Files

- [Download Excel Workbook](excel/Retail_Performance%28Global%20Super%20Store%29.xlsx) – Contains the cleaned dataset, pivot tables, and findings.
- [View Power BI Dashboard](Retail_Performance%20%28Global%20SuperStore%29.pbix) – Interactive Power BI report.


## Conclusion

The analysis provides a consolidated view of Global Superstore's sales, profitability, product demand, customer activity, and shipping performance. It highlights differences in performance across markets and regions, identifies areas of strong and weak profitability, and demonstrates how spreadsheet analysis and business intelligence tools can support data-driven business decisions.
