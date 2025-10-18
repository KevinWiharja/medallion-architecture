# 📄 University Student Data Pipeline – Delman Data Lab (Medallion Architecture)

## 📌 Project Overview

This project focuses on building a structured and scalable data pipeline for university student information. Using **Delman Data Lab** as the main data integration platform, the pipeline follows the **Medallion Architecture (Bronze → Silver → Gold)** to ensure data quality, organization, and readiness for analysis.
The final processed data is exported to **Google Sheets** to be consumed by data analysts for further insights and reporting.

---

## 🧱 Medallion Architecture Stages

### 🥉 Bronze Layer – Raw Data Ingestion

* **Source**: University’s original student data files and records.
* **Process**: Import raw data into Delman Data Lab without transformations.
* **Purpose**: Preserve original data for traceability and auditing.

### 🥈 Silver Layer – Data Cleansing & Transformation

* **Process**:

  * Standardize column names and formats.
  * Handle missing values and data inconsistencies.
  * Filter out duplicates and invalid records.
* **Purpose**: Create a clean and structured version of the raw dataset suitable for downstream use.

### 🥇 Gold Layer – Analytics-Ready Data

* **Process**:

  * Create a **new table** consisting of key student information (e.g., student ID, demographics, academic performance, enrollment data).
  * Join with other relevant datasets if needed.
  * Prepare data for reporting and analytics.
* **Purpose**: Provide a trusted, high-quality dataset ready for data analysis and visualization.

---

## 🌐 Data Integration

* **Tool**: [Delman Data Lab](https://delman.io/)
* **Import**: Raw student data from various sources into Bronze layer.
* **Transform**: Apply data cleaning and structuring rules through Delman workflows to reach Silver and Gold layers.
* **Export**: Push the final Gold dataset to **Google Sheets**, allowing data analysts to work with up-to-date and reliable information without needing direct access to raw systems.

---

## 👷‍♂️ Role: Data Engineer

As the **Data Engineer**, the responsibilities include:

* Designing and implementing the Medallion data flow.
* Configuring Delman Data Lab workflows for ingestion, transformation, and export.
* Ensuring data quality, consistency, and pipeline automation.
* Collaborating with data analysts to understand their reporting needs and deliver usable datasets.

---

## 📊 Output

* **Google Sheets** with a clean, structured, and analysis-ready student dataset.
* Enables data analysts to perform various analyses such as:

  * Enrollment trends
  * Demographic breakdowns
  * Academic performance insights
  * Custom reporting dashboards

---

## 🚀 Future Enhancements

* Automate scheduled data refresh from source to Google Sheets.
* Implement data validation rules and alerts for data quality issues.
* Integrate visualization tools (e.g., Looker Studio, Tableau) for real-time reporting.
