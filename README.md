<p align="center">
  <img src="assets/ubuntu_banner.png"
       alt="Ubuntu Nexus Bank - Banking Data Platform"
       width="100%">
</p>

## 🚀 Project Overview

Ubuntu Nexus Bank is a fictional South African retail banking environment developed to explore how modern data engineering can support banking operations and enable data-driven decision-making.

For this project, I have taken on the role of a Data Engineer, responsible for designing and developing an end-to-end data platform that brings together operational data from the bank's various business channels. My focus is on building a reliable and structured environment that supports data ingestion, transformation, validation, monitoring and analytical consumption.

The project will leverage Python, Databricks, Delta Lake and Microsoft Azure, applying modern data engineering practices and the Medallion Architecture (Bronze, Silver and Gold).

---

## 🏦 Business Context

Ubuntu Nexus Bank operates within the South African retail banking environment, serving customers through a combination of traditional and digital banking channels. These include physical branches, ATMs, mobile banking applications, internet banking and customer support centres.

Each channel generates operational data relating to customer activity, account usage, financial transactions, payments and service interactions.

As customers increasingly interact with the bank across multiple channels, the volume and variety of operational data continue to grow. Integrating this information into a consistent and accessible environment is essential for developing a unified understanding of banking activities and supporting informed business decisions.

---

## ⚠️ Business Problem

The bank needs a more structured approach to managing and integrating data generated across its different banking channels.

With operational data distributed across separate sources, obtaining a consistent view of customer activity, transaction patterns and service performance can be challenging. Differences in data formats, data quality issues and limited visibility into processing activities can further affect the accuracy and reliability of business reporting.

Ubuntu Nexus Bank therefore requires a centralised data platform capable of consolidating information from these sources, applying standardised processing and validation rules, and establishing a Single Source of Truth (SSOT) for trusted and consistent data. This will provide a reliable foundation for business intelligence, operational reporting and data-driven decision-making.

---

## 🎯 Project Objectives

The objective is to design and implement an end-to-end banking data platform that addresses these business needs through modern data engineering practices.

The platform will focus on:

- **Data Integration:** Bringing together synthetic operational datasets representing the bank's different banking channels.
- **Data Processing:** Implementing structured data ingestion and transformation using the Medallion Architecture.
- **Data Quality:** Establishing validation checks, data quality rules and exception handling.
- **Audit and Monitoring:** Tracking data loads, pipeline execution, processing outcomes and failures.
- **Pipeline Orchestration:** Implementing parameterised and repeatable pipeline execution.
- **Analytical Readiness:** Preparing trusted, business-ready datasets for reporting and analytical consumption.

The resulting platform will support analytical use cases such as customer activity analysis, transaction trends, digital channel utilisation, payment behaviour, service performance and the identification of potential fraud indicators.

---

## 🔍 Data Understanding and Profiling

This stage focuses on examining the structure, characteristics, relationships and quality of the synthetic banking datasets. The objective is to understand the information contained in each dataset, identify potential data quality issues, and establish a clear understanding of the source data before proceeding with data engineering activities.

### 🛠️ Profiling Environment

I selected **Databricks Free Edition** as the primary environment for the initial data exploration and profiling activities.

Using Unity Catalog, I established a dedicated catalog and profiling schema, together with a managed volume for storing the source CSV files. Spark SQL will be used to investigate and profile the datasets.

The initial environment setup included:

- Creating the ubuntu_nexus_bank catalog.
- Establishing the profiling schema.
- Creating the source_data managed volume.
- Uploading the source datasets.
- Creating SQL notebooks for data exploration and profiling.

**📸 Environment Setup Evidence**

**Unity Catalog**

[View Unity Catalog Setup](./assets/screenshots/databricks/01_unity_catalog.png)

**Profiling Schema**

[View Profiling Schema](./assets/screenshots/databricks/02_profiling_schema.png)

**Source Data Volume**

[View Source Data Volume](./assets/screenshots/databricks/03_source_data_volume.png)

**Customer Dataset Upload**

[View Customer Dataset Upload](./assets/screenshots/databricks/04_customers_upload.png)

### 🎯 What This Stage Aims to Achieve

The profiling exercise will establish a better understanding of each source dataset through:

- Dataset structure, column definitions and data types.
- Record counts and dataset grain.
- Business keys and potential relationships.
- Missing values, duplicate records and invalid data.
- Categorical distributions and value patterns.
- Potential data quality issues requiring further investigation.

The findings will provide the foundation for developing the Bronze, Silver and Gold layers of the banking data platform.

### 📚 Detailed Documentation

Each source dataset will have its own profiling report documenting the investigation, findings, data quality observations and relevant SQL queries.

The detailed reports and supporting technical documentation are maintained separately from this README.

**[Explore Data Profiling Documentation →](Documentation/Data%20Profiling/)**

---