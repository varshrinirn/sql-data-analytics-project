# SQL Data Analytics Project

## 📌 Project Overview

This project demonstrates end-to-end SQL data analytics using SQL Server. It focuses on exploring, analyzing, and reporting sales data to generate meaningful business insights.

The project uses a Gold-layer dimensional model consisting of customer, product, and sales data. SQL queries are used to perform exploratory data analysis (EDA), advanced analytics, and generate analytical reports.

## 🎯 Project Objectives

- Explore and understand the sales database.
- Analyze customer and product data.
- Identify sales trends and patterns over time.
- Evaluate customer and product performance.
- Perform data segmentation.
- Generate business-oriented analytical reports.
- Apply advanced SQL concepts to solve real-world analytical problems.

## 🛠️ Technologies Used

- **SQL Server** – Database management and querying.
- **SQL** – Data exploration and analytics.
- **SQL Server Management Studio (SSMS)** – Query execution.
- **CSV** – Dataset storage.
- **Git & GitHub** – Version control and project documentation.
- **Draw.io** – Data analytics roadmap visualization.

## 📂 Repository Structure

```text
SQL-Data-Analytics-Project/
│
├── datasets/
│   └── gold/
│       ├── dim_customers.csv
│       ├── dim_products.csv
│       └── fact_sales.csv
│
├── docs/
│   └── roadmap.drawio.png
│
├── scripts/
│   ├── init_database.sql
│   ├── database_exploration.sql
│   ├── date_range_exploration.sql
│   ├── measures_exploration.sql
│   ├── magnitude_analysis.sql
│   ├── ranking_analysis.sql
│   ├── change_over_time_analysis.sql
│   ├── cumulative_analysis.sql
│   ├── performance_analysis.sql
│   ├── part_to_whole_analysis.sql
│   ├── data_segmentation.sql
│   ├── report_customers.sql
│   └── report_products.sql
│
├── LICENSE
└── README.md

## 📊 Dataset Description

The project uses three datasets stored in CSV format:

| Dataset       | Description               | Records |
| ------------- | ------------------------- | ------- |
| dim_customers | Customer information      | 18,485  |
| dim_products  | Product information       | 296     |
| fact_sales    | Sales transaction details | 60,399  |

### Data Model

The project follows a Gold-layer dimensional model.

- **dim_customers:** Contains customer-related information.
- **dim_products:** Contains product-related information.
- **fact_sales:** Contains sales transaction details.

This model supports analytical queries by connecting customer, product, and sales information.

## 🔍 Exploratory Data Analysis (EDA)

### 1. Database Exploration

- Explored database objects and schemas.
- Examined table structures and columns.
- Retrieved metadata using SQL system views.
- Understood relationships between datasets.

### 2. Date Range Exploration

- Identified the earliest and latest sales dates.
- Examined the available sales period.
- Analyzed date-related information.

### 3. Measures Exploration

- Calculated important business metrics.
- Analyzed total sales, quantity, and customer-related measures.
- Used aggregate functions to summarize data.

### 4. Magnitude Analysis

- Compared business metrics across different categories.
- Analyzed customer and product distribution.
- Identified significant patterns in the data.

### 5. Ranking Analysis

- Ranked customers and products based on business metrics.
- Identified top-performing products and customers.
- Applied SQL ranking functions.

## 📈 Advanced Analytics

### 1. Change Over Time Analysis

Analyzed how sales-related metrics changed over different time periods to identify trends and patterns.

### 2. Cumulative Analysis

Used cumulative calculations to understand the progression of business metrics over time.

### 3. Performance Analysis

Evaluated business performance by comparing current results with previous periods and relevant benchmarks.

### 4. Part-to-Whole Analysis

Analyzed the contribution of individual categories to overall business metrics.

### 5. Data Segmentation

Segmented customers and products into meaningful groups to support deeper analysis.

## 📑 Analytical Reports

The project generates two analytical reports using SQL views.

### 1. Customer Report

The customer report provides customer-level insights to support customer analysis and business decision-making.

### 2. Product Report

The product report provides product-level insights to understand product performance and sales contributions.

## 💡 SQL Concepts Applied

| SQL Concept                  | Application                         |
| ---------------------------- | ----------------------------------- |
| Database and Schema Creation | Database organization               |
| Table Creation               | Structuring datasets                |
| BULK INSERT                  | Importing CSV datasets              |
| Data Exploration             | Understanding database objects      |
| Aggregate Functions          | Calculating business metrics        |
| GROUP BY                     | Category-wise analysis              |
| ORDER BY                     | Sorting analytical results          |
| Joins                        | Combining related datasets          |
| Date Functions               | Time-based analysis                 |
| CASE Statements              | Conditional categorization          |
| COALESCE                     | Handling NULL values                |
| Window Functions             | Ranking and analytical calculations |
| CTEs                         | Organizing complex queries          |
| Subqueries                   | Nested analytical operations        |
| UNION ALL                    | Combining query results             |
| Views                        | Creating analytical reports         |

🗺️ Project Roadmap
The following roadmap illustrates the overall workflow followed in this project.
🚀 Future Enhancements
- Develop interactive dashboards using Power BI.
- Automate data loading and transformation.
- Perform deeper business analysis.
- Extend analytical reporting with additional business metrics.

📚 Learning Outcomes
Through this project, I gained practical experience in:
- Writing SQL queries for real-world datasets.
- Exploring and understanding relational databases.
- Performing exploratory data analysis.
- Applying advanced SQL analytical techniques.
- Using window functions, CTEs, and subqueries.
- Creating analytical views and reports.
- Organizing and documenting SQL projects using GitHub.

📜 License
This project is licensed under the MIT License. See the LICENSE file for details.

👩‍💻 Author
R.N. Varshrini

- GitHub: @varshrinirn
