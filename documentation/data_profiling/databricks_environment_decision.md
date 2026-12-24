# Databricks Environment and Storage Decision

## 1. Purpose

This document records the decisions made when establishing the Databricks environment for the Ubuntu Nexus Bank data engineering project.

The purpose is to explain the selected Databricks environment, how data assets are organized, where source files are stored, and why the current storage approach was selected.

It also considers how the current learning environment compares with a more production-oriented architecture using Microsoft Azure Data Lake Storage Gen2 (ADLS Gen2).

## 2. Databricks Environment Selection

For this project, I selected **Databricks Free Edition** as the primary environment for developing and exploring the banking data platform.

The project is intended to demonstrate practical data engineering concepts using synthetic banking datasets. Databricks provides an environment in which I can explore Apache Spark, Spark SQL, Delta Lake, data ingestion, transformation, and data quality practices.

The Free Edition provides a starting point without requiring me to provision and maintain a separate cloud infrastructure environment for the initial development activities.

This environment is intended for learning and portfolio development. It should not be considered equivalent to a production banking deployment.

## 3. Data Organization Using Unity Catalog

I used **Unity Catalog** to organize and manage the data assets associated with the project.

Unity Catalog provides a governance and organization layer for data assets within Databricks.

I created a dedicated catalog named:

ubuntu_nexus_bank

Within this catalog, I created a schema named:

profiling

The schema is intended to group the data objects associated with the initial data profiling activities.

The resulting structure is:

```text
ubuntu_nexus_bank
    |
    └── profiling
```

This separation provides a dedicated workspace for the initial investigation of the source datasets before implementing the broader Bronze, Silver, and Gold data layers.

## 4. Source File Storage Using a Managed Volume

Within the profiling schema, I created a managed volume named:

source_data

The volume provides a governed location for storing and accessing files that are not yet registered as structured database tables.

For the initial profiling exercise, I uploaded the customers.csv source file into this volume.

The resulting location is:

`/Volumes/ubuntu_nexus_bank/profiling/source_data/`

The volume currently contains the source CSV file. It is important to distinguish between storing a CSV file in a volume and loading that file into a Delta table. These are separate operations.

## 5. Default Storage Decision

When creating the ubuntu_nexus_bank catalog, I selected the **Use default storage** option.

This allowed Databricks to use its configured default managed storage rather than requiring me to configure a separate external cloud storage location at this stage.

I selected this approach for the following reasons:

- It simplifies the initial environment setup.
- It allows me to focus on learning Databricks and Spark SQL.
- It avoids introducing additional cloud infrastructure and configuration before it is needed.
- It provides a managed location for the project's initial data profiling activities.

This decision does not mean that the project has been configured with its own Azure Storage Account or ADLS Gen2 data lake.

The current source file is stored in a Databricks-managed volume using the environment's default storage configuration.

## 6. Azure Data Lake Storage Gen2: Production-Oriented Consideration

In a more extensive Azure-based data engineering environment, an organization may use **Azure Data Lake Storage Gen2 (ADLS Gen2)** as its central data lake storage platform.

ADLS Gen2 is built on Azure Blob Storage and supports a hierarchical namespace, allowing data to be organized into directories and files.

A typical storage structure could look like this:

```text
Azure Storage Account
    |
    └── Container
          |
          ├── raw/
          ├── bronze/
          ├── silver/
          └── gold/
```

In such an architecture, Databricks can access data stored in ADLS Gen2 and use Apache Spark to process and transform it.

Unity Catalog can govern access to external storage through appropriately configured storage credentials and external locations, with identity and permissions configured for the environment.

This approach provides a clearer separation between the storage infrastructure and the data processing platform.

For example:

- **Azure Data Lake Storage Gen2:** Stores source and processed data.
- **Databricks:** Performs data ingestion, transformation, and processing.
- **Unity Catalog:** Provides governance and access management for data assets.

The exact configuration depends on the Databricks edition, workspace setup, identity configuration, and available permissions.

## 7. Current Environment Versus Future Architecture

The current implementation uses Databricks-managed default storage. This is a deliberate choice for the initial learning and development phase.

A future Azure-integrated implementation could introduce an independently configured ADLS Gen2 storage account.

| Area | Current Implementation | Future Azure-Oriented Approach |
|---|---|---|
| Processing platform | Databricks Free Edition | Azure Databricks |
| Storage | Databricks-managed default storage | Azure Data Lake Storage Gen2 |
| Data organization | Unity Catalog | Unity Catalog |
| Source files | Managed volume | Azure storage accessed through configured external locations |
| Data processing | Apache Spark / Spark SQL | Apache Spark / Spark SQL |
| Governance | Unity Catalog | Unity Catalog with configured identity and access controls |


## 8. Decision Summary

For the initial Ubuntu Nexus Bank development environment, I selected Databricks Free Edition, created a dedicated Unity Catalog catalog and profiling schema, and established a managed volume for the source datasets.

I selected default managed storage to keep the initial environment straightforward and avoid unnecessary infrastructure configuration.

This provides a suitable foundation for the current data profiling activities while allowing me to understand how an Azure-based architecture using ADLS Gen2 could be introduced as the project evolves.