# Data Warehouse and Analytics Project

Welcome to the **Data Warehouse and Analytics Project** repository! 🚀  
This project demonstrates a comprehensive data warehousing and analytics solution, from building a data warehouse to generating actionable insights. Designed as a portfolio project, it highlights industry best practices in data engineering and analytics.

---
## 🏗️ Data Architecture

The data architecture for this project follows Medallion Architecture **Bronze**, **Silver**, and **Gold** layers:
![Data Architecture](docs/data_architecture.png)

1. **Bronze Layer**: Stores raw data as-is from the source systems. Data is ingested from CSV Files into SQL Server Database.
2. **Silver Layer**: This layer includes data cleansing, standardization, and normalization processes to prepare data for analysis.
3. **Gold Layer**: Houses business-ready data modeled into a star schema required for reporting and analytics.

---
## 📖 Project Overview

This project involves:

1. **Data Architecture**: Designing a Modern Data Warehouse Using Medallion Architecture **Bronze**, **Silver**, and **Gold** layers.
2. **ETL Pipelines**: Extracting, transforming, and loading data from source systems into the warehouse.
3. **Data Modeling**: Developing fact and dimension tables optimized for analytical queries.
4. **Analytics & Reporting**: Creating SQL-based reports and dashboards for actionable insights.

🎯 This repository is an excellent resource for professionals and students looking to showcase expertise in:
- SQL Development
- Data Architect
- Data Engineering  
- ETL Pipeline Developer  
- Data Modeling  
- Data Analytics  

---

## 🛠️ Important Links & Tools:

Everything is for Free!
- **[Datasets](datasets/):** Access to the project dataset (csv files).
- **[SQL Server Express](https://www.microsoft.com/en-us/sql-server/sql-server-downloads):** Lightweight server for hosting your SQL database.
- **[SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16):** GUI for managing and interacting with databases.
- **[Git Repository](https://github.com/):** Set up a GitHub account and repository to manage, version, and collaborate on your code efficiently.
- **[DrawIO](https://www.drawio.com/):** Design data architecture, models, flows, and diagrams.
---

## 🚀 Project Requirements

### Building the Data Warehouse (Data Engineering)

#### Objective
Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.

#### Specifications
- **Data Sources**: Import data from two source systems (ERP and CRM) provided as CSV files.
- **Data Quality**: Cleanse and resolve data quality issues prior to analysis.
- **Integration**: Combine both sources into a single, user-friendly data model designed for analytical queries.
- **Scope**: Focus on the latest dataset only; historization of data is not required.
- **Documentation**: Provide clear documentation of the data model to support both business stakeholders and analytics teams.

---

### BI: Analytics & Reporting (Data Analysis)

#### Objective
Develop SQL-based analytics to deliver detailed insights into:
- **Customer Behavior**
- **Product Performance**
- **Sales Trends**

The analysis uses the Gold layer of the data warehouse as its source.

#### Analytical Techniques

The project includes the following analytical scripts:

| Script | Analysis | Purpose |
|---|---|---|
| `01_database_exploration.sql` | Database Exploration | Explore the database and its available objects and data. |
| `02_dimensions_exploration.sql` | Dimension Exploration | Examine dimension tables and their values. |
| `03_date_range_exploration.sql` | Date Range Exploration | Inspect date ranges in the dataset. |
| `04_measures_exploration.sql` | Measures Exploration | Identify and examine key business measures. |
| `05_magnitude_analysis.sql` | Magnitude Analysis | Compare the magnitude of measures across business dimensions. |
| `06_ranking_analysis.sql` | Ranking Analysis | Rank customers or products using business metrics. |
| `07_change_over_time_analysis.sql` | Change Over Time Analysis | Examine how measures change over time. |
| `08_cumulative_analysis.sql` | Cumulative Analysis | Calculate cumulative values and running totals. |
| `09_performance_analysis.sql` | Performance Analysis | Evaluate performance across products or time periods. |
| `10_part_to_whole_analysis.sql` | Part-to-Whole Analysis | Examine how individual groups contribute to an overall measure. |
| `11_data_segmentation.sql` | Data Segmentation | Group data into meaningful business segments. |
| `12_report_customers.sql` | Customer Report | Generate a customer-level analytical report. |
| `13_report_products.sql` | Product Report | Generate a product-level analytical report. |

#### SQL Concepts Used

The analysis scripts cover SQL techniques such as:

- Aggregate functions
- Joins
- Common Table Expressions (CTEs)
- Window functions
- Subqueries
- CASE expressions
- Date functions
- Ranking functions
- Cumulative calculations
- Data segmentation

#### Analytical Reports

**Customer Report**

The customer report provides customer-level metrics and supports analysis of customer purchasing behavior and sales contribution.

**Product Report**

The product report provides product-level metrics and supports analysis of product performance and sales contribution.

#### Example Business Questions

The analytical scripts can be used to investigate questions such as:

- Which customers rank highest based on the selected business measures?
- Which products contribute most to sales?
- How do sales measures change over time?
- How much does each group contribute to the overall total?
- How can customers or products be grouped into segments?
- How does performance vary across products or periods?

> Add numerical findings and conclusions here after validating the results of your SQL queries. Avoid reporting example questions as confirmed business findings.


## 📂 Repository Structure
```
data-warehouse-project/
│
├── datasets/                           # Raw datasets used for the project (ERP and CRM data)
│
├── docs/                               # Project documentation and architecture details
│   ├── etl.drawio                      # Draw.io file shows all different techniquies and methods of ETL
│   ├── data_architecture.drawio        # Draw.io file shows the project's architecture
│   ├── data_catalog.md                 # Catalog of datasets, including field descriptions and metadata
│   ├── data_flow.drawio                # Draw.io file for the data flow diagram
│   ├── data_models.drawio              # Draw.io file for data models (star schema)
│   ├── naming-conventions.md           # Consistent naming guidelines for tables, columns, and files
│
├── scripts/
|   ├── analysis/                       # Scripts for analysis                           
│   ├── bronze/                         # Scripts for extracting and loading raw data
│   ├── silver/                         # Scripts for cleaning and transforming data
│   ├── gold/                           # Scripts for creating analytical models
│
├── tests/                              # Test scripts and quality files
│
├── README.md                           # Project overview and instructions
├── LICENSE                             # License information for the repository
├── .gitignore                          # Files and directories to be ignored by Git
└── requirements.txt                    # Dependencies and requirements for the project
```
---

