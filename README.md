# 🛒 Sales & Customer Analysis – Tableau Dashboard

A two-part **Tableau analytics dashboard** built to analyze sales performance and customer behavior, delivering actionable insights across **revenue trends, product performance, and customer value**.
This project focuses on translating formal **user requirements** into a clean data model, calculated fields, and a professional, stakeholder-ready dashboard pair.

---

## 📌 Project Overview

Retail and sales organizations generate large volumes of transactional data across products, regions, and customers daily. Turning that raw data into **decisions** — on pricing, inventory, marketing spend, and customer retention — requires a structured analytics layer.
This project was built against formal user requirements and delivers **two interconnected Tableau dashboards**: a Sales Dashboard covering revenue and product trends, and a Customer Dashboard covering customer behavior and value.

---

## 🎯 Business Objectives

- Track total sales, profit, and quantity trends year-over-year
- Compare performance across product subcategories and profit margins
- Monitor weekly sales and profit trends against average benchmarks
- Understand customer segments by order volume and loyalty
- Identify top customers by profitability for retention and account focus
- Support pricing, marketing, and inventory decisions with data

---

## 📂 Dataset Overview

The dataset is **transaction-level sales data** modeled around sales and customer records, including:

- Order Date, Order ID
- Product Category and Subcategory
- Sales, Profit, and Quantity
- Customer ID and Customer Name
- Region, State, City
- Order count and order history per customer

---

## 🧱 Dashboard Architecture

The report is structured into **two interconnected dashboards**, each serving a specific set of user requirements:

1. Sales Dashboard
2. Customer Dashboard

Interactive icons allow seamless navigation between the two.

---

## 📊 Dashboard-wise Business Explanation

---

### 1️⃣ Sales Dashboard

**Business Requirement** Give stakeholders an overview of sales metrics and trends, enabling year-over-year performance analysis and quick identification of top and bottom performers.

**KPIs Displayed**

- Total Sales — **$733K** (▲ 20.4% vs. PY)
- Total Profit — **$93K** (▲ 12.5% vs. PY)
- Total Quantity — **12K units** (▲ 26.8% vs. PY)

**Key Features**

- **KPI Overview** cards summarizing total sales ($733K), total profit ($93K), and total quantity (12K), each with a YoY % change and a sparkline marking the highest and lowest month
- **Sales Trends** chart plotting each KPI on a monthly basis, 2023 vs. 2022, with highest and lowest months called out
- **Product Subcategory Comparison** chart comparing 2023 vs. 2022 sales across 17 subcategories (Phones, Chairs, Binders, Storage, Copiers, etc.), paired with a profit/loss chart by subcategory — Machines, Envelopes, and Fasteners are flagged as loss-making
- **Weekly Sales & Profit Trends** chart showing current-year weekly sales and profit against the yearly average ($14K sales avg, $2K profit avg), with above/below-average weeks color-coded
- **Dynamic Year Selection** filter to view historical data for any year
- Filters for product information (category, subcategory) and location (region, state, city)

**Business Value**

- Gives a quick, executive-level read on sales and profit performance across time
- Flags underperforming subcategories and weeks for pricing or promotional review
- Supports year-over-year benchmarking for planning and forecasting

---

![Sales Dashboard](screenshots/sales-dashboard.png)

---

### 2️⃣ Customer Dashboard

**Business Requirement** Help marketing and management teams understand customer segments, order behavior, and customer value to improve satisfaction and retention.

**Key Features**

- **KPI Overview** cards summarizing total customers, total sales per customer, and total orders for the current and previous years
- **Customer Trends** chart presenting monthly data for each KPI, current year vs. previous year, with highest and lowest months called out
- **Customer Distribution by Number of Orders** chart showing how customers are distributed by order count, surfacing loyalty and engagement patterns
- **Top 10 Customers by Profit** table listing rank, number of orders, current sales, profit, and last order date for the most profitable customers — topped by Raymond Buch ($6,781 profit, $14,203 sales, 3 orders) and Hunter Lopez ($5,046 profit, $10,523 sales, 2 orders)
- Same dynamic year selection and product/location filters as the Sales Dashboard, for consistent drill-down
- Interactive navigation icon linking back to the Sales Dashboard

**Business Value**

- Identifies high-value customers for retention and account management focus
- Reveals engagement patterns through order-count distribution, useful for loyalty program design
- Gives marketing a clear, filterable view of customer trends over time

---

![Customer Dashboard](screenshots/customer-dashboard.png)

---

## 🛠 Tools & Technologies Used

- **Tableau Desktop**
- Calculated Fields — KPI logic, year-over-year comparisons, above/below-average flags
- Data Modeling — connecting and structuring the sales/customer data source, renaming fields and tables for clarity, verifying data types
- Container-Based Layout — vertical and horizontal containers for a flexible, organized dashboard structure
- Interactive Filters & Navigation Icons — dynamic year selection, category/location filters, dashboard-to-dashboard navigation
- Dashboard Mockups — pre-build layout planning for both dashboards and their container structure

---

## 📈 Business Impact

This dashboard pair enables sales and marketing stakeholders to:

- Track sales, profit, and quantity performance at a glance, year over year
- Spot top and bottom performing months, subcategories, and weeks
- Understand customer segments by order behavior and loyalty
- Identify and prioritize the most profitable customers for retention
- Filter any view by product or location to drill into specific segments

---

## 📚 Key Learnings

- Designing two interconnected dashboards with consistent navigation and filtering
- Building calculated fields for year-over-year and above/below-average comparisons
- Using container-based layouts in Tableau for a clean, responsive design
- Planning dashboard layout with mockups before development
- Translating written user requirements into a working analytics product

---

## 🚀 Future Enhancements

- Customer segmentation using RFM (Recency, Frequency, Monetary) analysis
- Cohort-based retention tracking
- Predictive churn modeling for at-risk customers
- Automated data refresh from a live data source

---

📌 GitHub Repository:
<https://github.com/whoisaustin7/Sales_Customer_Dashboard>

---

## 📎 Note

This project was built against formal **user requirements** covering the Sales and Customer dashboards, using Tableau Desktop and calculated fields for all modeling and visualizations.
