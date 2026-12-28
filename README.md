# Excel Sales Performance Analysis

An Excel dashboard analysing 500 sales transactions from 2025.

> The dataset is synthetic and was created for learning and portfolio use.

![Dashboard](images/dashboard.png)

## Business questions
1. What are total revenue, profit, orders and units sold?
2. Which regions and products drive revenue and profit?
3. How do revenue and profit change month by month?
4. How do sales channels and categories compare?

## Headline numbers
| Revenue | Profit | Profit margin | Orders | Units |
|---|---|---|---|---|
| ₹2.41 crore | ₹73.7 lakh | 30.7% | 500 | 2,198 |

## Key findings
- **Top region:** North has the highest revenue (₹65.8 lakh, 27.3% of total) but the lowest profit margin of any region (26.1%). West has the lowest revenue but the highest margin (35.3%).
- **Product concentration:** Laptops generate 47.1% of revenue and 30.2% of profit, with the lowest product margin (19.7%).
- **Monthly trend:** May had the highest revenue (₹29.5 lakh) and January the lowest (₹10.3 lakh). August had the highest profit (₹8.3 lakh). One year of data cannot show seasonality.
- **Sales channel:** Wholesale is the largest channel (43.8% of revenue). Retail has the highest margin (33.5%).
- **Recommendation:** Review laptop pricing, discounts and cost, and test bundling higher-margin items (such as headphones, 62.9% margin) with laptops. Measure the result before rolling it out.

## Excel skills used
Excel tables, SUMIF, SUMIFS, COUNTIF, COUNTIFS, IFERROR, KPI reporting and charts.

## Files
- `Sales_Performance_Analysis.xlsx`: dashboard, insights, data and summary sheets
- `data/sales_data.csv`: source data
- `data/data_dictionary.md`: column definitions
- `insights.md`: findings and recommendation
