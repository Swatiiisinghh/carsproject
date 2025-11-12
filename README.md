# 🚗 Power BI Sales Dashboard Project

## 📊 Overview
The **Power BI Sales Dashboard Project** provides a visual, interactive overview of company sales performance across multiple dimensions — **year, region, customer, and shipping mode**.  
Using **Excel** as the data source and **Power BI** for visualization, this project focuses on tracking **current vs. previous year sales**, **growth trends**, and **budget achievement**.

The dashboard helps stakeholders identify sales opportunities, analyze customer performance, and evaluate shipping efficiency — turning raw sales data into actionable insights.

---

## 🎯 Project Objectives
- Track **Current Year Sales**, **Previous Year Sales**, and **Sales Growth (%)**.
- Compare **Budget vs. Actual Sales**.
- Analyze **performance by region and shipping mode**.
- Identify **top-performing customers** and **sales trends**.
- Provide a fully **interactive dashboard** for users to slice and drill into data.
  #PROJECT DEMO

---

#HERE IS THE DEMO
https://github.com/user-attachments/assets/cbc02acd-7805-438f-a5ae-dd6ae40bc6b1


## 🧩 Dataset Details
The dataset was imported from **Excel (`Sales_Data.xlsx`)** and contains the following key columns:

| Column Name         | Description |
|---------------------|-------------|
| `Order Date`        | Date of each sales order |
| `Region`            | Geographic region (East, West, Central, South) |
| `Ship Mode`         | Shipping method (Same Day, Standard, etc.) |
| `Customer Name`     | Name of the customer |
| `Sales`             | Actual sales amount |
| `Budget`            | Planned or target sales value |
| `Year`              | Sales year (2017–2022) |

---

## 🛠️ Tools Used
- 🧮 **Microsoft Excel** — Data cleaning and formatting  
- 📊 **Microsoft Power BI Desktop** — Data modeling, DAX measures, and dashboard design  

---

## ⚙️ Data Modeling
A simple **Star Schema** was used with:
- **Fact Table:** `Sales_Data`
- **Dimension Tables:** Date, Region, Customer, Ship Mode

Relationships were established on `Year`, `Customer Name`, and `Region`.

---

## 🧠 DAX Measures Used

Below are the key **Power BI DAX formulas** applied in the dashboard:

```DAX
# 1️⃣ Current Year Sales
Current_Year_Sales =
SUM ( Sales_Data[Sales] )

# 2️⃣ Previous Year Sales
Previous_Year_Sales =
CALCULATE (
    SUM ( Sales_Data[Sales] ),
    FILTER (
        ALL ( Sales_Data ),
        Sales_Data[Year] = MAX ( Sales_Data[Year] ) - 1
    )
)

# 3️⃣ Sales Growth %
Sales_Growth =
DIVIDE (
    [Current_Year_Sales] - [Previous_Year_Sales],
    [Previous_Year_Sales],
    0
)

# 4️⃣ Current Year Budget
Current_Year_Budget =
SUM ( Sales_Data[Budget] )

# 5️⃣ Budget vs Sales %
Budget_vs_Sales =
DIVIDE ( [Current_Year_Sales], [Current_Year_Budget], 0 )

# 6️⃣ Top Customer Sales
Top_Customer_Sales =
RANKX (
    ALL ( Sales_Data[Customer Name] ),
    CALCULATE ( SUM ( Sales_Data[Sales] ) ),
    ,
    DESC,
    SKIP
)

# 7️⃣ Total Sales by Region
Total_Sales_Region =
CALCULATE (
    SUM ( Sales_Data[Sales] ),
    ALLEXCEPT ( Sales_Data, Sales_Data[Region] )
)
## 🌟 Dashboard Highlights

### 🧭 1️⃣ Navigation and Design
- Unique **car-themed dashboard layout**, representing sales as performance metrics on a vehicle dashboard.  
- Features **arrow navigation (⟵ ⟶)** for moving between years and pages using **Power BI bookmarks**.  
- Simple and elegant **black-and-white theme** for clarity and focus.  

---

### 💡 2️⃣ KPI Indicators
- **Current Year Sales (💰)** — Total sales for the selected year.  
- **Previous Year Sales (🚘)** — Sales from the prior year.  
- **Sales Growth (📈)** — Year-over-year change in performance.  
- **Current Year Budget (🧾)** — Displays total budget target.  

🧩 *All KPIs dynamically update based on selected filters.*

---

### 🗂️ 3️⃣ Interactive Filters (Slicers)
- **Year Selector:** 2017–2022  
- **Region:** East | West | South | Central  
- **Ship Mode:** Same Day | Standard | Second Class | First Class  
- **Customer Name:** Drill down to individual customer performance  

🧩 *Example:* Selecting **South region** and **Same Day shipping** updates all visuals and KPIs instantly.

---

### 📊 4️⃣ Visual Components

| Visualization | Purpose |
|----------------|----------|
| 🚘 **Car Visual Layout** | Thematic representation of data as performance indicators |
| 💳 **KPI Cards** | Show sales, growth %, and budget |
| 📊 **Bar Chart** | Monthly or yearly sales breakdown |
| 🍩 **Donut Chart** | Sales distribution by customer or region |
| 📈 **Column Chart** | Sales vs. budget or region-wise comparison |

---

### ⚡ 5️⃣ Interactive Features
- **Bookmarks:** Switch between summary and detail pages.  
- **Dynamic Tooltips:** Hover to reveal detailed data values.  
- **Sync Slicers:** Maintain consistent filters across views.  
- **Drill-through Pages:** Explore customer or regional details.  
- **Selection Pane:** Manage visuals for a clean layout.  

---

### 🎨 6️⃣ Visual Design Highlights
- Clean, minimal, and professional aesthetic.  
- Contrasting color palette for high readability.  
- Intuitive layout for storytelling through data.  
- Emphasis on **KPI metrics and interactive experience**.  

---
