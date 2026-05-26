# 🗄️ Data Warehouse & Analytics Project 🚀

Welcome to the **Data Warehouse & Analytics Project**! This repository contains a comprehensive SQL-based data warehousing and business intelligence solution designed to transform raw transactional data into high-value actionable insights. 🌟

The project sets up a **Star Schema** data warehouse architecture under a specialized `gold` schema layer, loads data via bulk operations, and performs multi-tiered advanced analytics—ranging from trend analysis to customer segmentation and predictive performance KPIs.

---

## 👥 Project Metadata
- **Author:** Hemant Mundane ✍️
- **Year:** 2026 📅
- **Database Engine:** Microsoft SQL Server (T-SQL) 💻
- **Environment Layer:** Gold Schema (Cleaned, Aggregated, Business-Ready Data) 🪙

---

## 🏗️ Architecture & Data Model

This project follows a classic **Dimensional Modeling (Star Schema)** approach to ensure optimal query performance and intuitive reporting. 🎯



![Data Model](Data_Model_Image-1.png)



### 🗂️ Database Schemas & Tables

#### 1. 👥 `gold.dim_customers`
Stores master data regarding customers, allowing full demographic analysis.
* `customer_key` (INT) - Primary Key surrogating the customer.
* `customer_id` (INT) - Business identifier for the customer.
* `customer_number` (NVARCHAR) - Unique unique tracking number.
* `first_name` & `last_name` (NVARCHAR) - Customer identity names.
* `country` (NVARCHAR) - Geographic classification.
* `marital_status` & `gender` (NVARCHAR) - Demographic segment keys.
* `birthdate` (DATE) - Used for dynamic age-group generation.
* `create_date` (DATE) - Account creation timestamp for lifespan tracking.

#### 2. 📦 `gold.dim_products`
Contains extensive attributes for catalog items to enable deep performance categorization.
* `product_key` (INT) - Surrogated unique product identifier.
* `product_id` (INT) - System catalog ID.
* `product_number` & `product_name` (NVARCHAR) - Public product labels.
* `category_id`, `category`, & `subcategory` (NVARCHAR) - Hierarchical groupings.
* `maintenance` (NVARCHAR) - Operational classification.
* `cost` (INT) - Base product financial cost.
* `product_line` (NVARCHAR) - Business division.
* `start_date` (DATE) - Introduction date.

#### 3. 💰 `gold.fact_sales`
The central transaction table tracking actual commercial orders.
* `order_number` (NVARCHAR) - Invoice/Receipt tracking code.
* `product_key` (INT) - Foreign key referencing `gold.dim_products`.
* `customer_key` (INT) - Foreign key referencing `gold.dim_customers`.
* `order_date`, `shipping_date`, `due_date` (DATE) - Process milestones.
* `sales_amount` (INT) - Total revenue from the line item.
* `quantity` (TYNYINT) - Volume of units purchased.
* `price` (INT) - Per-unit selling price.

---

## 🚀 Data Pipeline & Ingestion

The ingestion script is fully idempotent. Every execution drops the existing database, rebuilds schemas, creates structures, and re-imports the underlying source data via optimized SQL Server operations.

1.  **Database Re-creation:** Safeguards against data drift by forcing a clean database reset. 🔄
2.  **Table Truncation:** Ensures tables are completely wiped before fresh insertions. 🧹
3.  **BULK INSERT Mechanism:** Utilizes native high-performance file streams to read directly from flat-file CSV datasets with configurations for fast loading (`TABLOCK`, skipping headers via `FIRSTROW = 2`). ⚡

> ⚠️ **Configuration Note:** Update the local directory paths within the `BULK INSERT` statements (e.g., `H:\Data Analytics Material\...`) to point to your respective system storage before executing the file.

---

## 📊 Analytical Deep-Dives

The project breaks down analysis into **5 strategic stages** designed to cover standard business metrics requirements:

### ⏳ Stage 1: Change Over Time Analysis
Tracks critical growth metrics grouped by precise time boundaries.
* Aggregates `total_sales`, `total_customers`, and `total_quantity` by Year, Month, and specific Date Truncations.
* Calculates customer acquisition rates over time, answering: *"How many new customers are onboarding each year?"* 📈

### 📈 Stage 2: Cumulative Analysis
Implements **Window Functions** to understand long-term running trends.
* **Running Total Sales:** Evaluates month-on-month cumulative revenue trajectories using `SUM(...) OVER (ORDER BY order_date)`.
* **Moving Average Price:** Smoothes annual sales data to compute moving price baselines via windowed `AVG(...)` aggregates. 🌊

### 🏆 Stage 3: Performance Analysis
An advanced matrix combining Product Performance with historical trends.
* Utilizes **Common Table Expressions (CTEs)** and window partitions to evaluate whether a product is performing `Above Avg`, `Below Avg`, or exactly on target.
* Leverages the `LAG()` function to unlock **Year-over-Year (YoY) Analysis**, automatically marking whether product lines are seeing an `Increase`, `Decrease`, or `No Change` compared to the prior year's numbers. 🎉

### 🍕 Stage 4: Part-to-Whole Analysis
Uncovers structural share of revenue.
* Computes exact market-share contributions for each Product Category.
* Employs `SUM(total_sales) OVER ()` globally to perform on-the-fly floating-point division and format precise strings like `"34.52%"` of overall organization sales. 🍰

### 📊 Stage 5: Data Segmentation
Gathers items or users into operational cohorts using rule-based algorithms.
* **Cost Segmentation:** Groups products dynamically into ranges: `Below 100`, `100-500`, `500-1000`, and `Above 1000`. 🏷️
* **Customer Tiering:** Classes customers based on loyalty matrices:
    * 👑 **VIP:** Lifespan $\ge$ 12 months AND total spend $> \$5,000$.
    * 🤝 **Regular:** Lifespan $\ge$ 12 months AND total spend $\le \$5,000$.
    * 🌱 **New:** Active customer relationship for less than 12 months.

---

## 📋 Specialized Reporting Views

To support operational dashboards (Power BI / Tableau / Excel), the warehouse embeds production-grade analytical views that automatically compute customer and product metrics.

### 👥 1. Customer Report View (`gold.report_Customers`)
Consolidates behavior markers down to a single master record per customer:
* **Demographic Slicing:** Dynamically computes true age based on `GETDATE()` and aggregates them into brackets (`Under 20`, `20-29`, `30-39`, `40-49`, `50 and above`). 🎂
* **Recency Calculation:** Determines precisely how many months have elapsed since that specific customer placed their last order (`DATEDIFF(month, last_order_date, GETDATE())`). ⏱️
* **Core KPIs Included:** Total Orders, Total Sales, Total Quantity, Unique Products Bought, and Relationship Lifespan.
* **Advanced Ratios:** Average Order Value (AOV) and Average Monthly Spend.

### 📦 2. Product Report View (`gold.report_products`)
Consolidates performance data across the catalog:
* **Performance Tiering:** Segments items based on absolute sales figures into `High-Performer`, `Mid-Range`, or `Low-Performer`. 🚀
* **Commercial Recency:** Tracks months since an item was last ordered to quickly spot inventory stagnation.
* **Core KPIs Included:** Lifetime Order Count, Total Units Sold, Unique Customer Reach, and average actual selling price.
* **Financial Metrics:** Average Order Revenue (AOR) and Average Monthly Revenue.

---

## 🛠️ How to Run & Deploy

Follow these simple steps to deploy this analytics solution on your local instance:

1.  **Open Management Studio:** Launch SQL Server Management Studio (SSMS) or Azure Data Studio. 🖥️
2.  **Configure File Paths:** Open `DataWarehouseAnalyticsProject.sql` and modify the path strings inside the `BULK INSERT` blocks to align with your local `.csv` file directories. 📁
3.  **Execute the Script:** Press `F5` or click **Execute** to run the complete query script. ⚡
4.  **Verify Setup:** Check that your data warehouse populated successfully by querying the reporting views:


    ```sql
    SELECT * FROM gold.report_Customers;
    SELECT * FROM gold.report_products;
    ```

---

### 🏛️ Final Conclusion
This analytics infrastructure provides a solid framework for corporate decision-making. By organizing messy operational source records into neat dimension and fact matrices under the **Gold Layer**, stakeholders can access clean, high-performance dashboards with zero operational friction! 💎🎉
