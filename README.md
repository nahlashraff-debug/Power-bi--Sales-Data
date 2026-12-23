# Sales-Data Analysis
## Project Overview

This project focuses on analyzing sales data using Microsoft Power BI. The dataset contains customer order information, including regions, products, sales, costs, and profits.
The main objective is to clean the dataset, create meaningful visualizations, and perform DAX calculations to gain useful business insights.

## 1. Data Cleaning and Loading

Performed the following data cleaning steps using Power Query Editor:

* Checked missing values using Column Quality.
* Removed rows containing missing values.
* Removed duplicate rows.
* Standardized the OrderDate column using the Date data type.
* Loaded the cleaned dataset into the Power BI model.

## 2. Visualizations and Insights

Created the following visualizations:

### A. Pie Chart – Region-wise Order Distribution

* Displayed order distribution across different regions.
* Compared East, West, North, and South regions.

### B. Column Chart – Top 5 Trending Products

* Displayed the top 5 products based on the number of orders.
* Used Count of OrderID to identify popular products.

### C. Line Chart – Profit Trend Over Time

* Analyzed profit trends
* Used OrderDate on the X-axis and Sum of Profit on the Y-axis.

## 3. DAX Calculations

### A. Calculated Table – EastRegionOrders
EastRegionOrders =FILTER( 'SalesData_1000Rows_WithIssues_copy', 'SalesData_1000Rows_WithIssues_copy'[Region] = "East")

### B. Calculated Column – ProfitCostDifference
 ProfitCostDifference ='​SalesData_1000Rows_WithIssues_copy'[Profit] -'​SalesData_1000Rows_WithIssues_copy'[Cost)

  ### C. Calculated Measure – TotalProfit
 TotalProfit =SUM('SalesData_1000Rows_WithIssues_copy'[Profit])
 
## Conclusion

This project helped me understand data cleaning, data transformation, data visualization, and DAX calculations in Power BI.
It also improved my practical knowledge of analyzing sales data and presenting meaningful business insights through interactive visualizations.
