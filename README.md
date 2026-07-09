#  Decathlon Sales & Customer Analytics Dashboard

<p align="center">

![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-FFB000?style=for-the-badge)
![Power Pivot](https://img.shields.io/badge/Power%20Pivot-0078D4?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-512BD4?style=for-the-badge)
![Dashboard](https://img.shields.io/badge/Interactive%20Dashboard-4285F4?style=for-the-badge)

</p>

> An interactive **Sales & Customer Analytics Dashboard** built entirely in **Microsoft Excel** using **Power Query, Power Pivot, Calendar Table, Data Modeling, DAX, Pivot Tables, Pivot Charts, and Interactive Visualizations**.

---

#  Table of Contents

- <a href="#project-overview">Project Overview</a><br>
- <a href="#business-problem">Business Problem</a><br>
- <a href="#objectives">Objectives</a><br>
- <a href="#dashboard-preview">Dashboard Preview</a><br>
- <a href="#dataset-information">Dataset Information</a><br>
- <a href="#data-model">Data Model</a><br>
- <a href="#etl-process">ETL Process</a><br>
- <a href="#dax-measures">DAX Measures</a><br>
- <a href="#dashboard-kpis">Dashboard KPIs</a><br>
- <a href="#dashboard-features">Dashboard Features</a><br>
- <a href="#business-insights">Business Insights</a><br>
- <a href="#project-structure">Project Structure</a><br>
- <a href="#skills-demonstrated">Skills Demonstrated</a><br>
- <a href="#future-improvements">Future Improvements</a><br>
- <a href="#connect-with-me">Connect with me</a><br>
---

#  Project Overview

This project analyzes **Decathlon retail sales data** to provide meaningful business insights into customer behavior, sales performance, category contribution, customer retention, and Year-over-Year (YOY) growth.

The dashboard helps business stakeholders monitor key performance indicators (KPIs), identify trends, and make data-driven decisions through interactive Excel reports.

---

#  Business Problem

Retail businesses often need answers to questions like:

- Which sports categories generate the highest revenue?
- Are customers increasing every year?
- Is customer retention improving?
- What is the Average Order Value (AOV)?
- Which months perform best?
- Is the business growing compared to the previous year?

This dashboard provides answers through interactive Excel analytics.

---

#  Objectives

- Analyze Total Sales
- Track Customer Growth
- Monitor Customer Retention
- Measure Average Order Value (AOV)
- Perform Year-over-Year (YOY) Analysis
- Analyze Sports Category Performance
- Compare Gender-wise Sales
- Build an Interactive Executive Dashboard

---

#  Dashboard Preview

> Replace this image with your dashboard screenshot.

<p align="center">
<img src="Dashboard/Decathlon-Dashboard-Screenshort.png" width="100%">
</p>

---

#  Dataset Information


The dashboard is built using a **synthetic retail dataset** containing **30,000 transaction records** and **39 business-related attributes**. The dataset covers customer, product, sales, payment, delivery, and time dimensions, enabling comprehensive retail sales analysis.

###  Dataset Summary

| Attribute | Details |
|-----------|---------|
| Total Records | 30,000 |
| Total Columns | 39 |
| Dataset Type | Synthetic Retail Sales Data |
| Industry | Sports Retail |
| Company | Decathlon (Synthetic Dataset) |

---

##  Key Columns

###  Customer Information

- Customer ID
- Customer Name
- Gender
- Age
- Age Group
- City
- State
- Membership Type
- Customer Segment

###  Product Information

- Product ID
- Product Name
- Product Category
- Brand
- Sport Type

###  Sales Information

- Order ID
- Order Date
- Order Time
- Quantity
- Unit Price
- Discount %
- Discount Amount
- Sales Amount
- Final Amount
- Cost Price
- Profit

###  Store Information

- Store ID
- Store Name
- Sales Channel
- Salesperson

###  Delivery Information

- Delivery Type
- Delivery Days

###  Transaction Information

- Payment Method
- Customer Rating
- Return Status
- Return Reason
- Promotion Campaign

###  Time Dimension

- Quarter
- Month
- Year

---

##  Data Usage

The dataset was used to perform:

- Sales Performance Analysis
- Customer Analytics
- Product Category Analysis
- Customer Retention Analysis
- Year-over-Year (YOY) Analysis
- Average Order Value (AOV) Analysis
- Gender-wise Sales Analysis
- Interactive KPI Reporting

---

> **Note:** This is a **synthetic dataset** created for learning and portfolio purposes. It does not contain real customer or business information.
---

#  Data Model

This project uses **Power Pivot Data Model** for efficient analytics.

```
Dataset
      │
      │ Relationship
      ▼
Calendar Table
```

### Calendar Table Includes

- Date
- Year
- Quarter
- Month
- Month Number
- Month Name
- Weekday

The Calendar Table enables accurate **Time Intelligence** calculations using DAX.

---

#  ETL Process

Data preparation was performed using **Power Query**.

### Steps Performed

- Removed duplicate records
- Checked missing values
- Converted data types
- Cleaned inconsistent values
- Prepared analytical dataset
- Loaded data into Power Pivot

---

#  DAX Measures

The dashboard includes custom DAX measures such as:

- Total Sales
- Total Orders
- Total Customers
- Average Order Value (AOV)
- Previous Year Sales
- Previous Year Orders
- Previous Year Customers
- Previous Year AOV
- YOY Sales %
- YOY Orders %
- YOY Customer %
- YOY AOV %
- Customer Retention %

---

#  Dashboard KPIs

| KPI | Description |
|------|-------------|
|  Total Sales | Overall Revenue |
|  Total Orders | Total Orders Placed |
|  Total Customers | Unique Customers |
|  Average Order Value | Average Revenue per Order |
|  Customer Retention | Returning Customer Percentage |
|  YOY Sales | Year-over-Year Sales Growth |
|  YOY Orders | Year-over-Year Order Growth |
|  YOY Customers | Customer Growth |
|  YOY AOV | Average Order Value Growth |

---

#  Dashboard Features

- Executive KPI Cards
- Interactive Slicers
- Sales Trend Analysis
- Customer Trend Analysis
- Sports Category Analysis
- Gender-wise Sales Analysis
- Customer Retention Analysis
- Pivot Tables
- Pivot Charts
- Conditional Formatting
- Dynamic Dashboard Navigation

---

#  Business Insights

### Overall Business Performance

-  Total Sales: **₹36.7 Cr**
-  Total Orders: **30,000**
-  Unique Customers: **8,998**
-  Average Order Value: **₹12,236**
-  Customer Retention Rate: **64.58%**

### Growth Analysis

-  Sales Growth: **40.8%**
-  Orders Growth: **40.1%**
-  Customer Growth: **13.5%**
-  AOV Growth: **0.5%**

### Customer Insights

- Male and Female sales contribution is nearly balanced.
- Customer retention remains above 64%.
- Strong YOY growth indicates consistent business expansion.

---

#  Project Structure

```
Decathlon-Sales-Customer-Analytics
│
├── Dashboard
│   ├── Dashboard.xlsx
│   ├── Dashboard.pdf
│   ├── Dshboard-Screenshort
├── Dataset
│   └── Decathlon_Synthetic_Data_30000.xlsx
│  
├── Insights
│   └── Business_Insights.pdf
│
├── README.md
```

---

#  Skills Demonstrated

- Microsoft Excel
- Power Query
- Power Pivot
- Data Modeling
- Calendar Table
- DAX
- Pivot Tables
- Pivot Charts
- Interactive Dashboard Design
- KPI Reporting
- Time Intelligence
- Business Analytics
- Sales Analytics
- Customer Analytics
- Data Visualization

---

#  Future Improvements

- Regional Sales Dashboard
- Product-Level Analysis
- Profit Analysis
- Top Customers Analysis
- Dynamic Top-N Filters
- Forecasting
- RFM Customer Segmentation

---

##  Created By

**Akshay Kumar**

#  Connect with me

<p align="center">
<a href="https://www.linkedin.com/in/akshay-paswan7645/">
<img src="https://skillicons.dev/icons?i=linkedin" height="55"/>
</a>
<p align="center">
<a href="https://github.com/Akshay7645">
<img src="https://skillicons.dev/icons?i=github" height="55"/>
</a>
</p>

#  Support

If you found this project helpful, don't forget to **Star** this repository.

It motivates me to build and share more Data Analytics projects.

---
<h2 align="center">
 Thank You for Visiting My Project 
</h2



