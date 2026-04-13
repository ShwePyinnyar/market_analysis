# 🛒 Market Data Analysis with Power BI

This project demonstrates end-to-end data preparation, modeling, and analysis using Power BI. It covers connecting multiple data sources, shaping data in Power Query, building a relational data model, and creating DAX measures for business insights.

---

## 📌 Project Overview

The goal of this project is to:

* Clean and transform raw CSV data
* Build a structured data model (star/snowflake schema)
* Create calculated columns and measures using DAX
* Generate meaningful business metrics such as revenue, profit, and return rate

---

# 🔹 PART 1: Connecting & Shaping the Data

### 1. Customers Table

* Connected `Market_Customers.csv`
* Renamed table to **Customers**
* Verified data types:

  * `customer_id` → Whole Number
  * `customer_acct_num`, `customer_postal_code` → Text
* Created:

  * `full_name` → first + last name
  * `birth_year` → extracted from birthdate
  * `has_children` →

    * "N" if `total_children = 0`
    * "Y" otherwise

---

### 2. Products Table

* Connected `Market_Products.csv`

* Renamed to **Products**

* Verified data types:

  * `product_id` → Whole Number
  * `product_sku` → Text
  * `product_retail_price`, `product_cost` → Decimal

* Performed:

  * Distinct count check
  * Created `discount_price` = 90% of retail price
  * Rounded to 2 decimal places
  * Grouped by `product_brand` to calculate **Avg Retail Price**
  * Reverted grouping step
  * Replaced `null` values with `0` in:

    * `recyclable`, `low-fat`

---

### 3. Stores Table

* Connected `Market_Stores.csv`

* Renamed to **Stores**

* Verified:

  * `store_id`, `region_id` → Whole Number

* Created:

  * `full_address` → city, state, country
  * `area_code` → extracted from phone

---

### 4. Regions Table

* Connected `Market_Regions.csv`
* Renamed to **Regions**
* Verified:

  * `region_id` → Whole Number

---

### 5. Calendar Table

* Connected `Market_Calendar.csv`
* Renamed to **Calendar**

Added:

* Start of Week (Sunday)
* Day Name
* Start of Month
* Month Name
* Quarter
* Year

---

### 6. Returns Table

* Connected `Market_Returns.csv`
* Renamed to **Return_Data**
* Verified all IDs & quantities as Whole Numbers

---

### 7. Transactions Table (Folder Import)

* Combined:

  * `Market_Transactions_1997`
  * `Market_Transactions_1998`
* Removed `Source.Name`
* Renamed to **Transaction_Data**
* Verified:

  * All IDs & quantities → Whole Numbers

✅ Date range check:

* 01/01/1997 → 12/30/1998

---

### 8. Final Steps

* Disabled **Include in Report Refresh** for lookup tables
* Confirmed all 7 tables in:

  * Data View
  * Relationship View

---

# 🔹 PART 2: Creating the Data Model

### Model Design

* Lookup tables placed above data tables
* Relationships created:

#### Transaction_Data →

* Customers
* Products
* Stores
* Calendar

  * Active: `transaction_date`
  * Inactive: `stock_date`

#### Return_Data →

* Products
* Stores
* Calendar

#### Stores →

* Regions (Snowflake schema)

---

### Model Validation

* ✅ One-to-many relationships
* ✅ Single-direction filtering
* ✅ Filter flows from lookup → data tables
* ✅ No direct relationship between fact tables

---

### Cleanup

* Hidden:

  * Foreign keys in fact tables
  * `region_id` in Stores

---

# 🔹 PART 3: Adding DAX Measures

## 📊 Some of the Calculated Columns

### Calendar Table

* `Weekend` → Y/N
* `End of Month` → last date of month

### Customers Table

* `Priority` →

  * High (Homeowner + Golden card)
  * Standard otherwise
* `Short_Country` → first 3 letters (uppercase)

### Products Table

* `Price_Tier`:

  * High > $3
  * Mid > $1
  * Low otherwise

---

## 📈 Some of the Measures

### Quantity Metrics

* **Quantity Sold** = 833,489
* **Quantity Returned** = 8,289

---

### Transaction Metrics

* **Total Transactions** = 269,720
* **Total Returns** = 7,087

---

### Performance Metrics

* **Return Rate** = Returned / Sold (%)

---

### Financial Metrics

* **Total Revenue** = $1,764,546
* **Total Cost** = $711,728
* **Total Profit** = $1,052,819
* **Profit Margin** = 59.67%

---

### Product Metrics

* **Unique Products** = 1,560

---

### Time Intelligence

* **YTD Revenue**

  * September 1998 → $872,924

---

### Monthly Comparison

* Last Month:

  * Transactions
  * Revenue
  * Profit
  * Returns

---

## 🧠 Key Skills Demonstrated

* Power Query (ETL)
* Data Modeling (Star/Snowflake Schema)
* DAX Calculations
* Time Intelligence
* Data Validation & Spot Checking
* Business KPI Development

---

# 🔹 PART 4: Visualization

The report is divided into **4 interactive pages**, each focusing on a specific analytical perspective.

### 🎨 General Design

* Applied a **consistent background** across all pages
* Added **4 navigation buttons** for seamless page switching
* Designed with a focus on **clarity, usability, and storytelling**

---

## 📊 Page 1: Overall Analysis

This page provides a high-level summary of business performance.

**Visuals included:**

* KPI Cards
* Pie Charts:

  * Total Profit by **Store Type**
  * Total Profit by **Product Brand**
* Key Influencers Visual:

  * Identifies key drivers impacting **Total Profit**

👉 Purpose: Quickly understand overall performance and key profit drivers.

---

## 📦 Page 2: Product Analysis

Focused on product-level insights and performance.

**Visuals included:**

* KPI Cards (summary metrics)
* Bar Charts:

  * Top Products by **Quantity Sold**
  * Top Products by **Profit**
* Line Chart:

  * **Total Revenue Trend over Time**
* Slicer:

  * Product Name (search-enabled)

👉 Purpose: Identify best-performing products and analyze trends.

---

## 🌍 Page 3: Region Analysis

Provides geographical insights into performance.

**Visuals included:**

* KPI Cards (regional performance)
* Treemaps:

  * Total Transactions by **Region**
  * Total Transactions by **District**
* Bar Chart:

  * **Top Performing Products by Location**
* Line Chart:

  * **Revenue Trend by Region**

👉 Purpose: Compare performance across regions and identify location-based trends.

---

## 🚫 Page 4: Unsold Items Analysis

Highlights products with no sales activity.

**Visuals included:**

* KPI Card:

  * Total count of **Unsold Items**
* Table:

  * List of **Unsold Product Names**
* Treemap:

  * Districts by Total Transactions (filtered)

**Special Logic:**

* Treemap filtered to show **bottom 10 districts**

  * Focuses on areas with the most significant unsold items
* Insight:

  * One product remains unsold across **all locations**, including top-performing districts

👉 Purpose: Detect gaps in sales and identify underperforming products and locations.

---

## 🧠 Visualization Strategy

* Used **KPI cards** for quick insights
* Applied **pie charts** for composition analysis
* Used **bar charts & treemaps** for comparison
* Added **line charts** for trend analysis
* Leveraged **Key Influencers** for AI-driven insights
* Implemented **filters and slicers** for interactivity

---

## 🚀 Summary

This visualization layer transforms the data model into an **interactive dashboard**, enabling:

* High-level performance monitoring
* Deep product and regional analysis
* Identification of business opportunities and issues

---


## 📂 File

* `Market_Report.pbix`

---

## 🚀 Summary

This project showcases a complete Power BI workflow — from raw data ingestion to building a robust analytical model with meaningful business insights.

---
