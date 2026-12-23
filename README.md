# Data Intelligence Dashboard

An Excel workbook that analyses 250 retail sales transactions using formulas, scenario analysis, regression, pivot tables, charts and slicers.

**File:** `Data_Intelligence_Dashboard.xlsx`
**Data period:** 11 Apr 2024 to 11 Apr 2025

## Key metrics

| Metric | Value |
|---|---|
| Total revenue | 229,192.47 |
| Total transactions | 250 |
| Average order value | 916.77 |
| Unique customers | 50 |
| Units sold | 753 |

## Highlights

- **Category:** Electronics leads with 171,756.05 (about 75% of revenue), followed by Furniture (49,097.68) and Appliances (8,338.74).
- **Region:** East earns the most (59,288.39) and South the least (36,398.75). North has the most transactions (59).
- **Product:** Laptop has the highest revenue (67,499.25). Bookshelf sells the most units (102).
- **Customer segment:** Premium 36.9%, Standard 35.9%, Basic 27.1% of revenue.

## Dataset

Sheet `Data_Intelligence_Dataset`, Excel table `Table1`.

| Column | Description |
|---|---|
| Transaction_ID, Date | Transaction identifier and date |
| Customer_ID, Customer_Name | Customer details |
| Customer_Segment, Customer_Since | Basic / Standard / Premium, and joining date |
| Product_ID, Product_Name, Category | Product details |
| Quantity, Unit_Price, Total_Amount | Sale figures |
| Payment_Method | Cash, Credit Card, Debit Card, PayPal |
| Region | North, South, East, West, Central |

## Sheets

| Sheet | Purpose | Main functions / features |
|---|---|---|
| Data_Intelligence_Dataset | Source data | Excel table |
| Date_Time | Date and time examples | TODAY, NOW, DATEDIF, EOMONTH |
| Filter_Function | Electronics, Furniture and Premium lists | INDEX, AGGREGATE |
| Conditional_Formatting | Amount with trend symbol per transaction | INDEX, MATCH, COUNTIF, IF |
| What_if_Analysis | Price change and revenue target | Scenario Manager, Goal Seek |
| Scenario Summary | Average transaction under 0% to 20% price change | Scenario report |
| Linear_Regression | Total amount predicted from quantity | SLOPE, INTERCEPT, RSQ, CORREL |
| High_Value_Customers | Customers with total spend of 1,000 or more | SUMIFS, IF |
| Product_Analysis | Revenue, units and average price per product | SUMIFS, COUNTIFS, AVERAGEIFS |
| Regional_Analysis | Revenue, transactions and unique customers per region | SUMIFS, SUMPRODUCT |
| Abbrevation | Customer initials | LEFT, MID, FIND |
| Pivot_and_Charts | Summaries by month, category, region, segment, payment method | Pivot tables, charts |
| KPI's | Headline metrics | SUM, COUNTA, SUMPRODUCT |
| Dashboard | Visual overview | Charts and slicers |

## Regression note

Predicted amount = 353.79 × Quantity − 148.85. R² is 0.21, so quantity explains only about 21% of the variation in amount. Treat predictions as rough estimates.

## How to use

1. Open the file in desktop Microsoft Excel.
2. Go to `Dashboard` and use the slicers to filter.
3. After changing source data, click **Data > Refresh All** to update the pivot tables.
4. To try price scenarios, edit `What_if_Analysis!B7`.

The Scenario Summary sheet is a static report and does not update automatically.

## Known issues

- **Goal Seek:** `B16` was set to 350,000, which is a *total revenue* target, but it holds an average transaction value. The required increase shows as about 38,078%; for total revenue of 350,000 it is about 52.7%.
- **Trend symbols:** the formula uses `D=1500` for ►, so amounts from 1,500 to 3,000 show ▼ unless exactly 1,500. `D>=1500` is probably intended.
- **Date_Time:** the DATEDIF label says days, but the formula returns years. The EOMONTH label says current month, but it uses the first transaction's date.
