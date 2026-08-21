# SQL_Data_WareHouse_Project

# Data Warehouse and Analytics Project

## 📌 Overview

This project demonstrates the design and implementation of a **modern data warehouse using Microsoft SQL Server**. The project follows a layered architecture to transform raw source data into clean, structured, and analytics-ready data.

The main objective was to build an end-to-end data pipeline covering **data ingestion, transformation, data quality checks, dimensional modeling, and analytical reporting**.

---

## 🎯 Project Objectives

* Build a structured data warehouse using SQL Server.
* Load data from CSV/source files into the warehouse.
* Implement a **Bronze, Silver, and Gold layer architecture**.
* Perform data cleaning and transformation using SQL.
* Implement data quality checks during the ETL process.
* Create an analytics-ready data model.
* Automate data warehouse loading using **SQL Server Agent**.
* Generate business insights from the processed data.

---

## 🏗️ Data Warehouse Architecture

The project follows a three-layer architecture:

### 🥉 Bronze Layer

The Bronze layer stores the data in its raw form after ingestion from the source files.

**Purpose:**

* Preserve raw source data.
* Provide an initial landing area for the ETL pipeline.
* Maintain the original structure of incoming data.

### 🥈 Silver Layer

The Silver layer contains cleaned and transformed data.

**Operations include:**

* Data cleaning
* Standardization
* Handling inconsistent values
* Data type transformations
* Removing/handling duplicate or invalid records

### 🥇 Gold Layer

The Gold layer contains business-ready data structured for analytical queries and reporting.

**Purpose:**

* Provide clean and meaningful datasets for analysis.
* Support business reporting and dashboard development.
* Improve usability of the warehouse for analytical workloads.

---

## 🔄 ETL Process

The ETL workflow implemented in this project is:

**Source Files → Bronze Layer → Silver Layer → Gold Layer → Analytics**

### Extract

Data is collected from the provided source files.

### Transform

SQL-based transformations are performed to clean, standardize, validate, and organize the data.

### Load

The transformed data is loaded into the appropriate warehouse layers.

Stored procedures are used to organize and execute the ETL operations.

---

## 🛠️ Technologies Used

| Technology                              | Purpose                             |
| --------------------------------------- | ----------------------------------- |
| **Microsoft SQL Server**                | Database and data warehouse         |
| **SQL / T-SQL**                         | Data transformation and querying    |
| **SQL Server Management Studio (SSMS)** | Database development and management |
| **Stored Procedures**                   | ETL processing                      |
| **SQL Server Agent**                    | ETL job automation                  |
| **CSV**                                 | Source data                         |

---

## 🔍 Data Quality Checks

Data quality checks were incorporated into the ETL process to identify and handle issues such as:

* Missing values
* Duplicate records
* Invalid data
* Inconsistent formats
* Incorrect data types
* Unexpected values

These checks help ensure that the final Gold layer contains reliable data for analysis.

---

## 📊 Analytics

The Gold layer was designed to support analytical queries and business reporting.

The project demonstrates how raw operational data can be transformed into structured datasets that can be used for:

* KPI analysis
* Customer analysis
* Product analysis
* Sales analysis
* Trend analysis
* Business reporting

---

## ⚙️ Automation

The ETL workflow was automated using **SQL Server Agent**.

This allows the data loading and transformation procedures to be executed through scheduled jobs instead of requiring every step to be performed manually.

---

## 📁 Project Structure

```text
DataWarehouse/
│
├── datasets/
│   └── source CSV files
│
├── scripts/
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
├── stored_procedures/
│   └── ETL procedures
│
├── quality_checks/
│   └── data quality validation queries
│
├── documentation/
│   └── architecture / project documentation
│
└── README.md
```
---

## 📈 Key Skills Demonstrated

* SQL
* T-SQL
* Data Warehousing
* ETL
* Data Cleaning
* Data Transformation
* Dimensional Modeling
* Data Quality
* Stored Procedures
* SQL Server
* SQL Server Agent
* Analytical SQL
* Database Design

---

## 💡 Key Learning Outcomes

Through this project, I gained practical experience in:

1. Designing a layered data warehouse architecture.
2. Working with raw and transformed datasets.
3. Building SQL-based ETL pipelines.
4. Writing stored procedures for data processing.
5. Implementing data quality checks.
6. Structuring data for analytical workloads.
7. Automating ETL processes using SQL Server Agent.
8. Using SQL Server and SSMS for end-to-end data warehouse development.

---

## 🚀 Future Improvements

Possible improvements to the project include:

* Connecting the Gold layer to Power BI.
* Adding incremental data loading.
* Implementing more advanced data quality monitoring.
* Adding error logging and ETL audit tables.
* Improving pipeline performance for larger datasets.
* Building automated Power BI dashboards.

---

## 👤 Author

**Bimal Deep**

B.Tech — Materials Science & Engineering
Indian Institute of Technology Kanpur

---

## ⭐ Project Note

This project was developed as part of my learning journey in **Data Analytics, SQL, and Data Warehousing**. It focuses on applying practical data engineering and analytical concepts using Microsoft SQL Server.
