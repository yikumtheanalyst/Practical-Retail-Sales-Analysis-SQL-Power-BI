# Awesome Chocolates Sales Analytics

An end-to-end **SQL + Power BI analytics project** built by expanding a basic tutorial dataset into a multi-year business intelligence solution focused on sales performance, product opportunities, and salesperson performance.

## Project Overview

The original dataset contained 2021 through Q1 2022 sales data and supported a small set of introductory Power BI visuals.

I expanded the project to include:

* Q2–Q4 2022 and full-year 2023 data
* Current Year vs Previous Year analysis
* Region, Country, and Location reporting
* Product growth and risk analysis
* Recent 3-month sales momentum
* Salesperson performance analysis
* Salesperson-to-product drill-down
* Business-focused performance classifications and opportunities

The objective was to move beyond descriptive reporting and build a dashboard that helps answer:

> **What happened, where are the opportunities, and what is driving performance?**

---

## Dashboard Pages

### 1. Executive Sales Overview

Provides an executive-level view of overall sales performance.

**Key analysis:**

* Total Sales
* Total Boxes
* Shipment Count
* Cost per Box
* Current vs Previous Year performance
* Monthly sales trends
* Sales by Region, Country, and Location
* Top 10 Salespeople

![Executive Sales Overview](images/executive-sales-overview.png)

---

### 2. Product Growth & Opportunity

Identifies products that are growing, declining, consistently selling, or showing signs of recent deterioration.

**Key analysis:**

* Growing Products
* Declining Products
* Consistent Sellers
* Products at Risk
* YoY Sales %
* Recent 3-Month Sales Change %
* Cost per Box
* Product growth trends
* Product opportunity classification

Products can be classified for actions such as:

**Expand | Investigate | At Risk | Review**

A product can still show positive YoY growth while being flagged as at risk when recent sales momentum deteriorates significantly.

![Product Growth and Opportunity](images/product-growth-opportunity.png)

---

### 3. Salesperson Performance

Evaluates salesperson performance beyond simple sales rankings.

**Key analysis:**

* Active Salespeople
* Top Performers
* Improving Performers
* Declining Performers
* Needs Attention / At Risk
* YoY Sales Growth
* Recent 3-Month Sales Momentum
* Regional contribution
* Sales vs YoY performance
* Salesperson → Product drill-down

The product-level drill-down helps identify **which products are driving an individual salesperson's performance and which products may require attention**.

![Salesperson Performance](images/salesperson-performance.png)

---

## Key Business Logic

### Growing Products

Products with positive YoY sales growth.

### Declining Products

Products with negative YoY sales growth.

### Products at Risk

Products whose most recent three months of sales declined by at least 5% compared with the preceding three-month period.

### Improving Performers

Active salespeople with:

* Positive YoY sales growth
* Positive recent 3-month sales momentum
* Consistent activity during the selected period

### Declining Performers

Active salespeople with:

* Negative YoY sales growth
* Negative recent 3-month sales momentum
* Consistent activity during the selected period

### Needs Attention / At Risk

Salespeople experiencing significant deterioration in recent sales momentum and requiring further investigation.

---

## Tools & Technologies

* **Power BI**
* **DAX**
* **SQL**
* Data modeling
* Time-intelligence analysis
* Data visualization
* Business performance analysis

---

## Key DAX Concepts

The project uses DAX for:

* Current vs Previous Year calculations
* YoY %
* Recent 3-month sales
* Previous 3-month sales
* Recent sales momentum %
* Cost per Box
* Dynamic salesperson/product classification
* Product opportunity classification
* Active-month calculations
* Performance segmentation

Detailed measures are documented in:

`all measures`

---

## Business Questions Addressed

The project was designed to answer questions such as:

* How is the business performing compared with the previous year?
* Which regions, countries, and locations drive sales?
* Which products are growing or declining?
* Which products are losing recent momentum?
* Which products represent expansion opportunities?
* Who are the strongest salespeople?
* Which salespeople are improving or declining?
* Which salespeople may require attention?
* Which individual products are driving a salesperson's performance?

---

## Project Evolution

This project began by revisiting **Chandoo's "How to use SQL with Power BI" tutorial**.

Rather than stopping with the tutorial dashboard, I used the underlying concept as a starting point and expanded it into a larger analytics project with additional data, business logic, DAX measures, performance classifications, and dashboard pages.

The project demonstrates how a simple learning exercise can be extended into a more realistic **end-to-end business analytics solution**.

---

## Repository Structure

```text
Awesome Chocolates Sales Analysis/
│
├── README.md
├── powerbi/
│   └── Awesome Chocolates Sales Analysis.pbix
├── sql/
│   ├── awesome_chocolates_data.sql (mysql code imported to Databricks)
├── images/
│   ├── executive-sales-overview.png
│   ├── product-growth-opportunity.png
│   └── salesperson-performance.png
└── data/
    └── geo.csv
    └── people.csv
    └── products.csv
    └── sales.csv 
```

## Credits

Inspired by Chandoo's introductory **SQL + Power BI** tutorial and expanded independently into a multi-page sales analytics and performance analysis project.

# Author

**Yikum Shiferaw**

Developed as part of a professional **Data Analytics & Business Intelligence portfolio**, showcasing practical retail sales analysis using **SQL, Power BI, DAX, and data visualization**.