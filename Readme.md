## E-Commerce Sales and Profitability Analysis

## Project Overview
This project presents an end-to-end analysis of a real-world e-commerce dataset containing 30,000 records and 38 columns. The objective was to examine business performance, identify purchasing patterns, 
evaluate product and customer contributions, and uncover opportunities for improving profitability and operational efficiency.
Using Python and Microsoft Power BI, I carried out data preparation, data quality assessment, exploratory data analysis, business analysis, KPI development and interactive dashboard reporting.
The project demonstrates how raw transactional data can be transformed into meaningful business insights that support data-driven decision-making.

## Project Objectives
The main objectives were to:

- Examine and prepare the e-commerce dataset for analysis.
- Identify missing values, inconsistencies and potential data-quality issues.
- Validate important financial calculations.
- Analyse sales performance and monthly trends.
- Evaluate product, category, subcategory and brand performance.
- Understand customer purchasing behaviour and segmentation.
- Examine discount patterns and profitability.
- Analyse traffic sources and market performance.
- Evaluate shipping, delivery, cancellations and product returns.
- Develop interactive Power BI dashboards and business recommendations.

## Dataset Overview

Description| Details
Dataset| Real-world e-commerce dataset
Records| 30,000
Columns| 38
Business areas| Sales, customers, products, marketing and operations
Main tools| Python and Power BI

The dataset contains information relating to 
1. Orders 
2. Customers 
3. Products
4. Pricing
5. Discounts
6. Payment methods
7. Traffic sources
8. Shipping
9. Delivery
10. Returns
11. Cancellation
11. Profitability.

## Tools and Technologies

-Python: Data inspection, cleaning, validation and exploratory analysis.
- Microsoft Power BI: Data modelling, DAX calculations, KPI development and interactive visualisation.
- DAX: Creation of business measures and performance indicators.
- GitHub: Project documentation and portfolio presentation.

## Analytical Process
The project followed an end-to-end data analytics workflow:

1. Data understanding and inspection.
2. Data cleaning and preparation.
3. Data quality assessment and validation.
4. Exploratory Data Analysis (EDA).
5. Business question development.
6. KPI calculation and analytical modelling.
7. Power BI dashboard development.
8. Business insights and recommendations.

## Key Business Questions
The analysis investigated questions such as:

- How has sales performance changed over time?
- Which product categories contribute the most revenue and profit?
- Which customer segments generate the highest financial value?
- How do brands differ in sales and return performance?
- How do discounts vary across product categories?
- How does seasonal activity relate to sales performance?
- Which traffic sources contribute to order activity and financial performance?
- How do shipping methods differ in delivery duration and cost?
- How do cancellation and return rates vary across warehouse regions?
- What relationship exists between delivery duration and product returns?

## Key Performance Indicators

The following headline KPIs were recorded in the Power BI analysis:

KPI| Result
Total Order Amount| $11,370,043.99
Total Profit| $2,215,916.27
Average Order Amount| $379.00
Total Orders| 30,000
Average Delivery Days| 4.44
Average Discount Rate| 12.62%
Cancellation Rate| 5.90%
Delivery Rate| 64.99%
Return Rate| 10.11%

##  Business Insights

### 1. Product Category Performance

Electronics recorded the highest total order amount, approximately $6.32 million, and the highest total profit, approximately $1.04 million, among the analysed product categories.

### 2. Customer Segment Performance

Returning customers generated the highest total order amount, approximately $4.58 million, and the highest total profit, approximately $888,003.

New customers recorded the highest average order amount among the customer segments.

### 3. Product Returns

Fashion recorded a return rate of 13.87%, the highest among the product categories in the category comparison.

### 4. Shipping Performance

Same Day delivery recorded the shortest average delivery duration at 1.67 days, alongside the highest average shipping cost of 21.79.

### 5. Warehouse Performance

West recorded the highest total order amount and profit among the warehouse regions. Regional cancellation and return rates were also examined to compare operational performance.

## Power BI Dashboard
The dashboard was organised around the major business areas:

### Sales Performance

- Financial KPIs
- Monthly sales trends
- Sales growth analysis

### Customer Analysis

- Customer segment performance
- Gender and age-group analysis
- Customer lifetime value

### Product Performance

- Category and subcategory analysis
- Brand performance
- Discount and return-rate comparisons

### Operations  Experience

- Order status distribution
- Shipping method performance
- Delivery duration
- Warehouse region comparison
- Cancellation and return analysis

## Dashboard Screenshots

### Sales Performance

![Sales Performance](Dashboard%20Screenshots/Sales_Performance.png)

### Customer Analysis

![Customer behaviour 1](Dashboard%20Screenshots/Customer_Behaviour_1.png)
![Customer behaviour 2](Dashboard%20Screenshots/Customer_Behaviour_2.png)

### Product Performance

![Product Performance 1](Dashboard%20Screenshots/Product_Performance_1.png)
![Product Performance 2](Dashboard%20Screenshots/Product_Performance_2.png)

### Operations Analysis

![Operation Analysis 1](Dashboard%20Screenshots/Operation_Analysis_1.png)
![Operation Analysis 2](Dashboard%20Screenshots/Operation_Analysis_2.png)

## Data Quality Considerations

The project included financial validation and geographical consistency checks.
1. The order amount calculation was validated against its component values, with all 30,000 records matching within a tolerance of 0.01.
2. A country-city consistency assessment also identified geographical data-quality issues requiring further verification. These limitations      were considered when interpreting geographical findings.

## Business Recommendations
Based on the analysis:

1. Monitor Electronics inventory and profitability because of its significant financial contribution.
2. Strengthen customer retention strategies to maintain the contribution of returning customers.
3. Investigate Fashion returns to identify possible product-quality, sizing or expectation issues.
4. Evaluate discount strategies alongside profit rather than sales alone.
5. Review the cost and customer value of faster shipping options.
6. Investigate warehouse-level differences in cancellation and return rates.
7. Examine longer delivery durations alongside customer returns to identify possible operational issues.
8. Compare traffic sources using order volume, order amount and profit to support marketing decisions.

## Project Limitations

- Geographical fields contained inconsistencies requiring further validation.
- Return-rate calculations and order-status classifications represent different definitions.
- Traffic-source analysis does not establish advertising ROI because advertising expenditure and campaign cost data were not available.
- Descriptive relationships do not establish causation.

## Project Deliverables

- Cleaned and validated analytical dataset.
- Python-based data preparation and exploratory analysis.
- Power BI interactive dashboard.
- Business insights and recommendations.
- Project documentation and final analytical report.

## Conclusion

This project demonstrates the use of data analytics to examine e-commerce business performance from multiple perspectives, including sales, customers, products, marketing and operations.
By combining Python-based analysis with Power BI visualisation, the project transformed transactional data into structured business insights and practical recommendations.
It strengthened my ability to work through the complete analytics process, validate data, develop KPIs, communicate findings and connect analytical results to business decisions.


Author: Umeh Chikosolu Sandra
Role: Junior Data Analyst
Focus: Sales Analytics | Business Intelligence | E-Commerce Analytics