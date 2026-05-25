# Supply_chain_project
Power BI Supply Chain Performance &amp; Risk Analysis Dashboard with KPI Tracking, Inventory Analysis, Supplier Performance &amp; Business Insights

# Supply Chain Performance & Risk Analysis Dashboard

## Project Overview

**Project Title:** Supply Chain Performance & Risk Analysis Dashboard
**Tool Used:** Power BI
**Domain:** Supply Chain Analytics

This project focuses on analyzing supply chain performance using Power BI to identify operational inefficiencies, inventory risks, supplier performance issues, and profitability challenges.
The dashboard provides interactive visualizations and KPI tracking to help businesses make data-driven decisions related to inventory management, product performance, logistics optimization, and supplier efficiency.

# Objectives
The primary objectives of this project are:
* Analyze overall supply chain performance
* Monitor key business KPIs
* Identify high-risk products
* Detect inventory and lead time inefficiencies
* Evaluate supplier performance
* Analyze product profitability
* Provide actionable business recommendations

# Dataset Overview
The dataset contains supply chain-related information including:

* Product Type
* SKU
* Price
* Manufacturing Costs
* Products Sold
* Stock Levels
* Lead Time
* Shipping Time
* Supplier Name
* Location
* Defect Rates
* Shipping Costs
* Revenue and Profit-related metrics

# Data Cleaning & Preparation
The data was cleaned and transformed using Power Query in Power BI.

## Data Cleaning Steps

* Removed duplicate records
* Checked and handled null values
* Standardized data types
* Renamed columns for readability
* Created calculated columns and KPIs

# KPI & Feature Engineering

The following calculated metrics were created:

## 1. Total Revenue

DAX
Total Revenue = SUM(supply_chain_data[Revenue])

## 2. Total Profit

DAX
Profit =
SUM(supply_chain_data[Revenue]) -
SUM(supply_chain_data[Costs])

## 3. Total Products Sold

DAX
Total Products Sold =
SUM(supply_chain_data[Products_Sold])

## 4. Inventory Turnover

DAX
Inventory Turnover =
DIVIDE(
    SUM(supply_chain_data[Products_Sold]),
    SUM(supply_chain_data[Stock_Levels])
)

## 5. Average Lead Time

DAX
Avg Lead Time =
AVERAGE(supply_chain_data[Lead_times])

# Risk Indicators Created

## Stock Alert

DAX
Stock Alert =
IF(supply_chain_data[Stock_Levels] < 10,
   "Low Stock",
   "OK")

## Lead Time Alert

DAX
Lead Time Alert =
IF(
    supply_chain_data[Lead_times] +
    supply_chain_data[Shipping_times] > 25,
    "Delayed",
    "On Time"
)

## Defect Alert

DAX
Defect Alert =
IF(supply_chain_data[Defect_Rates] > 5,
   "High Defect",
   "OK")

# Dashboard Features

The dashboard provides a centralized and interactive view of supply chain performance.

## KPI Cards

* Total Revenue
* Total Profit
* Total Products Sold
* Inventory Turnover
* Average Lead Time

## Interactive Filters

* Product Type
* Supplier Name
* Location

## Visualizations Included:

### 1. Revenue by Product Type

* Donut chart showing revenue contribution by category

### 2. Sales Distribution

* Pie chart showing sales share across product categories

### 3. Profit by SKU

* Bar chart highlighting top-performing SKUs

### 4. Manufacturing Cost vs Profitability

* Scatter plot identifying high-cost low-profit products

### 5. Supplier Performance

* Table comparing supplier-wise profitability

### 6. High Risk Products Overview

* Risk table identifying low stock and delayed products

### 7. Lead Time vs Profit Relationship

* Scatter plot analyzing impact of lead time on profitability.

# Business Insights & Findings

## 1. Product Dependency Risk
Skincare is the highest-performing category, contributing the largest share of revenue and profit.
However, the business is highly dependent on a single category, creating concentration risk.

### Business Risk
* Revenue is not evenly distributed
* Demand fluctuation may impact overall performance
* Limits scalability and diversification

### Recommendation
* Maintain safety stock for top-performing skincare SKUs
* Increase cross-selling using bundled products
* Diversify revenue contribution across categories

## 2. Cost vs Profit Analysis
The analysis reveals that several SKUs incur high manufacturing costs without generating proportional profit.

### Business Risk
* Margin reduction
* Resource wastage
* Inefficient cost allocation

### Recommendation
* Identify high-cost low-profit SKUs
* Optimize supplier pricing
* Improve production efficiency
* Re-evaluate pricing strategy

## 3. Inventory Turnover Insight
Inventory turnover (~9.65) indicates fast-moving inventory and strong product demand.

### Business Risk
* Potential stockouts
* Low inventory buffer
* Inventory planning inefficiencies

### Recommendation
* Maintain safety stock (10–20%)
* Implement reorder point system
* Segment fast-moving and slow-moving products

## 4. Lead Time Performance
Average lead time is 16 days, with some products experiencing significantly higher delays.

### Business Risk
* Delayed product availability
* Increased supplier dependency
* Operational inefficiencies

### Recommendation
* Optimize supplier selection
* Improve logistics and transportation routes
* Define SLA thresholds for suppliers

## 5. Overall Supply Chain Performance
The business demonstrates:
* Strong demand
* High profitability
* Efficient inventory movement

However, operational optimization is still required in:
* Cost structure
* Inventory management
* Lead time reduction

# Business Recommendations
Based on the analysis, the following recommendations are proposed:
* Maintain safety stock for high-demand SKUs
* Improve supplier performance monitoring
* Reduce lead time through logistics optimization
* Eliminate or optimize low-profit SKUs
* Implement demand-based inventory planning
* Use dashboard for continuous KPI tracking and risk monitoring

# Business Impact
Implementation of these recommendations can lead to:
* Improved inventory availability
* Reduced stockouts and delays
* Better operational efficiency
* Increased profitability
* Enhanced supplier accountability
* Improved decision-making through data insights

# Key Skills Demonstrated
* Data Cleaning & Transformation
* Power BI Dashboard Development
* DAX Calculations
* KPI Development
* Risk Analysis
* Inventory Analysis
* Supply Chain Analytics
* Business Insight Generation
* Interactive Dashboard Design
* Data Storytelling
  
# Dashboard Preview

<img width="1295" height="695" alt="Screenshot 2026-04-23 022248" src="https://github.com/user-attachments/assets/5d87d693-48f2-4ec6-9d8a-c74e37baf594" />


# Conclusion
This project demonstrates how Power BI can be used to transform raw supply chain data into actionable business insights.
The dashboard enables businesses to monitor operational performance, identify risks proactively, optimize inventory and supplier performance, and improve overall supply chain efficiency.
This project reflects practical business analysis skills, analytical thinking, and dashboard development capabilities required for real-world Data Analyst and Supply Chain Analyst roles.

# Author
Vidya Bharti
Data Analyst | Power BI Developer | Supply Chain Analytics
