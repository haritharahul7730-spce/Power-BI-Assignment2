# Power BI - Sectional Assignment II

## Q1: Clustered Column Chart - Countries with Highest Orders
**Chart:** Count of Order ID by Country

**Final Result:**
- Top 1: France - 1000+ orders (Highest)
- Top 2: Germany - 800+ orders
- Top 3: United Kingdom - 700+ orders
Insight: France has highest order placements.

### Q2: Line Chart - Orders per Year & Month
**Final Result - Year:**
- 2011: ~750 orders to 2014: ~1300 orders - Increasing trend
**Final Result - Month (Sum of Quantity):**
- December: 265 (Highest), September: 230, June: 195, July: 85 (Lowest)
Insight: Sales peak in December holiday season.

### Q3: Pie Chart - Employee Layoffs
**Chart:** Sum of Total Laid Off by Location

**Final Result:**
- SF Bay Area: 123K (33.41%) - Highest
- Seattle: 35K (9.49%)
- New York City: 28K (7.83%)
Insight: SF Bay Area has highest layoffs.

### Q4: Calculated Column
**DAX:**
My Total Price = [Quantity] * [Price_Per_Unit]
Final Result: New column created, values match original Total Price column.

### Q5: DAX Measures
Total Sales = SUM([Total Price])
Total Rows = COUNTROWS(Table)
Valid Records = COUNT([Total Price])
Missing Values = COUNTBLANK([Total Price])
Smallest = MIN([Price])
Largest = MAX([Price])
Final Result: All measures created successfully.

File: assignment 2 power bi.pbix (3 Pages)
Tool: Power BI Desktop
Created by Haritha - 27-Nov-2026
