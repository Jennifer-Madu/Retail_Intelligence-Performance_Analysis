# Global Superstore – Excel Data Analysis

## Overview

This workbook contains the data preparation, validation, and exploratory analysis performed on the Global Superstore dataset using Microsoft Excel.

The analysis focuses on sales performance, profitability, customer activity, product demand, and shipping efficiency across markets, regions, and countries.

## Workbook Structure

The workbook contains four worksheets:

### 1. Raw Data
Contains the original Global Superstore transaction dataset, consisting of 51,290 records and 24 columns.

The dataset includes information on:
- Orders and shipping dates
- Customer details and segments
- Products, categories, and sub-categories
- Sales, quantity, discounts, and profit
- Markets, regions, and countries
- Shipping costs and order priorities

### 2. Cleaned Data
Contains the prepared dataset used for analysis.

Data preparation activities included:
- Reviewing missing values across columns.
- Identifying 41,296 missing values in Postal Code, representing approximately 80.51% of the records.
- Excluding Postal Code from the cleaned dataset due to its high proportion of missing values.
- Checking Row ID values for duplicates; none were detected.
- Inspecting repeated Order IDs and retaining them because individual orders can contain multiple product records.
- Formatting Order Date and Ship Date correctly.
- Validating shipping dates against order dates.
- Creating a Shipping Duration column by calculating the difference between Ship Date and Order Date.

### 3. Pivot Table
Contains seven pivot-table analyses developed to examine different aspects of business performance:

| Analysis | Focus |
|---|---|
| Shipping Mode Performance | Average shipping duration and order volume by shipping mode |
| Regional Performance | Sales, profit, and profit margin by region |
| Country Performance | Sales, profit, and profit margin by country |
| Product Demand by Region | Quantity sold across product categories and regions |
| Regional Shipping Performance | Average shipping duration by region |
| Customer and Discount Analysis | Distinct customer count and average discount by country |
| Market Performance | Sales, profit, and profit margin by market |

### 4. Findings
Summarises the key data-quality checks, validation results, and shipping-related metrics identified during the analysis.

## Key Metrics and Calculations

The following calculations were used:

- **Profit Margin:** Total Profit ÷ Total Sales × 100
- **Shipping Duration:** Ship Date − Order Date
- **Average Discount:** Average of transaction-level Discount values
- **Unique Customers:** Distinct count of Customer ID
- **Average Shipping Duration:** Average of Shipping Duration

## Key Findings

- Total sales amounted to approximately $12.64 million.
- Total profit was approximately $1.47 million.
- Overall profit margin was 11.61%.
- APAC recorded the highest sales and total profit among the markets.
- Central recorded the highest sales and profit among the regions.
- Canada recorded the highest market-level profit margin at 26.62%.
- North Asia had the highest regional profit margin at 19.52%.
- Office Supplies recorded the highest quantity sold, with 108,182 units.
- Average shipping duration across all transactions was approximately 3.97 days.

## Tools and Techniques

**Tool:** Microsoft Excel

**Techniques:**
- Data inspection and cleaning
- Missing-value assessment
- Duplicate checks
- Date validation and transformation
- Calculated columns
- Pivot tables
- Aggregation and comparative analysis
- Business performance analysis

## Purpose of the Workbook
This workbook provides the analytical foundation for the Global Superstore project. It documents the preparation of the transaction data and the exploratory analysis used to identify business performance patterns and generate insights.

This workbook provides the analytical foundation for the Global Superstore project. It documents the preparation of the transaction data and the exploratory analysis used to identify business performance patterns and generate insights.
