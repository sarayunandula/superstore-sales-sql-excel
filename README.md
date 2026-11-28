# Superstore Sales Analysis (SQL + Excel)

## Project goal
To analyze Superstore sales data with SQL and build an Excel dashboard that shows how sales vary by region, category, state and year.

## Dataset
Superstore Sales dataset from Kaggle (`train.csv`): 9,800 order lines, 4,922 orders, 18 columns, order dates from January 2015 to December 2018. Total sales: 2,261,536.78.

## Steps
1. **Loading:** read the CSV into Pandas and loaded it into a SQLite database in Google Colab.
2. **Cleaning:**
   1. Converted `Order Date` and `Ship Date` from text (day/month/year) into proper dates.
3. **SQL analysis:** wrote queries using SELECT, WHERE, COUNT, SUM, AVG, GROUP BY, ORDER BY and LIMIT to answer questions about sales by region, category, sub-category, ship mode, state and year.
4. **Excel dashboard:** built pivot tables and three charts (sales by region, sales by category, yearly sales) and checked that the totals match the SQL results.

## Dashboard
![Dashboard](dashboard.png)

## Key findings
1. **Growth:** sales grew about 50% from 2015 to 2018 (479,856 to 722,052), with a 4.3% dip in 2016.
2. **Smaller orders:** orders grew about 75% (947 to 1,661), faster than sales, so the average order value fell from about 507 to about 435.
3. **Categories:** Technology brings in about 37% of sales from only about 18% of order lines. Office Supplies has about 60% of the lines but only about 31% of sales.
4. **Sub-categories:** Phones (about 14.5%) and Chairs (about 14.3%) lead on total sales. Copiers have the highest average sale (about 2,216) but only 66 order lines.
5. **Regions:** West (about 31%) and East (about 30%) lead, and South is the smallest (about 17%).
6. **States:** California alone accounts for about 19.7% of sales, and the top 5 states (California, New York, Texas, Washington, Pennsylvania) make up about 52%.
7. **Shipping:** Standard Class accounts for about 59% of sales value.

## Tools used
Python, Pandas, SQLite (SQL), Google Colab, Microsoft Excel (pivot tables and charts)

## Limitations
- This version of the dataset has no `Profit` column, so the analysis covers sales only, not profitability.
- Each row is an order line (one product in an order), not a full order.
- The data can't explain why the average order value fell. That would need further analysis, for example of discounts or product mix.

## Files
- `superstore_sales_sql_analysis.ipynb`: the Colab notebook with the Pandas and SQL code
- `superstore_clean.xlsx`: the Excel dashboard
- `dashboard.png`: a screenshot of the dashboard
- `train.csv`: the original dataset
