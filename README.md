# ☕ Coffee Sales Analysis & Interactive Excel Dashboard

<img src="https://github.com/user-attachments/assets/97416620-d7ae-4dd9-b431-36ff9daf7944" width="100%" alt="Coffee Sales Dashboard" />

## 📌 Project Overview
This project presents an end-to-end Data Analysis solution for a retail **Coffee Sales Dataset** using **Microsoft Excel**. The primary goal is to transform raw sales, customer, and product data into actionable business insights and visualize key metrics through an **Interactive Dynamic Dashboard**.

The dataset covers order transactions spanning from **January 2019 to August 2022**, containing over 1,000 orders across three main regions: the **United States**, **Ireland**, and the **United Kingdom**.

---

## 🎯 Objectives
* **Data Cleaning & Integration:** Extract and populate missing order details using advanced Excel lookup formulas (`XLOOKUP`, `INDEX & MATCH`).
* **Exploratory Data Analysis (EDA):** Identify revenue trends, top-performing product categories, key geographic markets, and customer loyalty behavior.
* **Dynamic Visualization:** Build an interactive dashboard utilizing Pivot Tables, Pivot Charts, Timelines, and Slicers.
* **Business Insights:** Generate data-driven recommendations to help management optimize product stocking and marketing strategies.

---

## 🛠️ Tools & Excel Concepts Used
* **Lookup & Reference Formulas:** `XLOOKUP`, `INDEX`, `MATCH`, `IF`
* **Data Transformation:** `TRIM`, `TEXT` functions, Number Formatting, Custom Date Groupings
* **Data Aggregation:** `Pivot Tables` & Calculated Fields
* **Visualizations:** Line Charts (Sales Over Time), Clustered Bar Charts (Regional & Top Customer Breakdown)
* **Interactivity:** Custom Styled `Slicers` & `Timeline Filter`

---

## 🧹 Data Cleaning & Preparation Steps
1. **Data Normalization & Lookup:**
   * Used `XLOOKUP` / `INDEX & MATCH` to populate customer info (*Name, Email, Country*) from the `customers` sheet into the main `orders` sheet based on `Customer ID`.
   * Pulled product details (*Coffee Type, Roast Type, Size, Unit Price*) from the `products` sheet using `Product ID`.
2. **Feature Engineering:**
   * Calculated `Sales Amount` = `Quantity` × `Unit Price`.
   * Standardized Coffee Type Abbreviations (`Ara` ➔ Arabica, `Exc` ➔ Excelsa, `Rob` ➔ Robusta, `Lib` ➔ Liberica).
   * Formatted currency (`$`), dates (`YYYY-MM-DD`), and size representations (`kg`).
3. **Data Integrity Check:**
   * Verified no duplicate order IDs exist.
   * Handled blank values in optional fields (e.g., missing customer emails).

---

## 📊 Key Insights & Analytics Summary

* **Total Revenue:** Generated over **$45,134** in total sales across 3,550+ units sold.
* **Top Market:** The **United States** dominates sales with **$35,639 (~79% of total revenue)**, followed by **Ireland ($6,697)** and the **United Kingdom ($2,799)**.
* **Best-Selling Coffee Types:**
  1. **Excelsa:** ~$12,306
  2. **Liberica:** ~$12,054
  3. **Arabica:** ~$11,768
  4. **Robusta:** ~$9,005
* **Top Customers:** The highest individual spending customer is **Allis Wilmore ($317)**, followed closely by **Brenn Dundredge ($307)** and **Terri Farra ($289)**.

---

## 🎛️ Interactive Dashboard Features
The dashboard allows users to dynamically filter and drill down into the data using:
* 📅 **Order Date Timeline:** Filter data across specific years (2019, 2020, 2021, 2022) or months.
* ☕ **Roast Type Slicer:** Filter by *Dark*, *Light*, or *Medium* roast profiles.
* 📦 **Package Size Slicer:** Analyze sales performance by package sizes (*0.2 kg, 0.5 kg, 1.0 kg, 2.5 kg*).
* 💳 **Loyalty Card Filter:** Compare sales performance between loyalty program members and non-members.

---

## 📂 Repository Structure
```text
├── coffeeOrdersRaw_Data.xlsx        # Main Excel Workbook (Raw Data, Lookup Formulas, Pivots, & Dashboard)
├── Dashboard_CoffeeOrderProject.png # High-Resolution Screenshot of the Dashboard
└── README.md                        # Documentation
