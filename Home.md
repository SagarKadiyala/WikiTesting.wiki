### Detailed Architecture for Data Integration and Processing Framework

Our architecture leverages two transactional database systems as the primary data sources:

1. **CMS1-AD**: A SQL Server database
2. **CMS2-IC**: An Azure SQL database

These databases are currently operating without **Change Data Capture (CDC)** functionality, and due to the complexities and multiple approvals required to enable CDC, it is not expected to be enabled.

This architecture facilitates the movement of data from these source systems to an Azure-based data lake and warehouse, incorporating Databricks and Azure Data Factory (ADF) for orchestration, transformation, and loading into a Data Vault model, followed by creation of views for reporting in Power BI. The following steps outline the process:

---

### 1. **ADF Orchestration**
At the core of our data integration process is a **master pipeline** within **Azure Data Factory (ADF)**, which orchestrates all related activities. This master pipeline controls the execution of multiple **child pipelines**, each responsible for distinct tasks, such as data extraction, transformation, and loading. 

---

### 2. **Databricks Workspace Setup**
After the master pipeline is triggered, we **mount the Databricks workspace**. Databricks is crucial for managing large data sets, transforming data into a suitable format, and applying advanced logic for change detection and history tracking.

---

### 3. **Data Extraction from Source Systems**
Once Databricks is mounted, a **child pipeline** is triggered to handle data extraction. The extraction process is governed by metadata stored in an **Azure Data Lake Storage Gen2 (ADLS Gen2)** file.

Key steps in the extraction process include:
- **Schema Detection**: The pipeline retrieves the schema and column details of each table in the source system using metadata queries.
- **Full Data Export**: The entire dataset for each table is exported to **Parquet format** and stored in a **Landing Zone folder** within **ADLS Gen2**. There are no restrictions on the volume of data being exported.
  - Some tables are extremely large, containing between **5 to 50 million rows**, and can take approximately **30 minutes** to export.

---

### 4. **Delta Lake Conversion and SCD Type-2 Transformation**
After the data is exported into Parquet format, the pipeline utilizes a **Databricks notebook** to transform the raw data into **Delta format**, using **Slowly Changing Dimension (SCD) Type-2** for versioning. The transformed data is then stored in a **Delta folder** within ADLS Gen2, structured as follows:

- **isCurrent=true**: This folder stores the current (active) data.
- **isCurrent=false**: This folder stores the historical data.

For each table, corresponding **external tables** are created to access both the active and historical data.

---

### 5. **Union and Masking of Data**
A **union view** is created, combining both the active (`isCurrent=true`) and historical (`isCurrent=false`) data. This consolidated view provides a complete view of the data history and current state.

Additionally, **data masking** is applied to **Personally Identifiable Information (PII)** columns, based on a masking policy defined in a **metadata file**. This ensures that sensitive data is protected while retaining the overall structure for analysis.

---

### 6. **Data Vault Processing**
To facilitate the creation of a **Data Vault** architecture, custom views are generated based on the union views. These views are identical to the original tables, except for a unique **HashKey** that is generated during insertion. This key ensures proper linking within the Data Vault model.

Steps involved include:
- The **DVTables metadata file** in ADLS Gen2 contains the table and view names for Data Vault processing.
- An external table is created from **DVTables** to systematically loop through each table and process it into the Data Vault.

The Data Vault allows for the scalable, auditable storage of data, providing flexibility for historical tracking and auditing.

---

### 7. **Custom Business Logic**
Once the Data Vault tables are created, custom stored procedures are executed against them to apply specific **business logic**. These procedures are defined by the business requirements and ensure that the data conforms to organizational rules and standards.

---

### 8. **Star Schema Creation and Power BI Integration**
After the business logic is applied, views are created in a **star schema** format in the data warehouse. This star schema optimizes the data for querying and reporting.

Finally, these views are made accessible through a **Power BI semantic model**, enabling seamless reporting and data visualization. Power BI dashboards and reports are built on top of this model, allowing end-users to interact with the data in real-time, supporting data-driven decision-making.

---

### Summary of Key Components:
- **ADF Pipelines**: Master pipeline orchestrating child pipelines for data extraction, transformation, and loading.
- **Databricks**: Used for large-scale data processing, conversion of Parquet to Delta format, and managing SCD Type-2 data.
- **ADLS Gen2**: Storage layer where raw and transformed data is stored, along with metadata files governing the pipeline operations.
- **Delta Lake**: Facilitates SCD Type-2 tracking and history preservation for large tables.
- **Data Vault**: A flexible, scalable architecture for historical data storage.
- **Power BI**: Front-end reporting tool used to create interactive visualizations based on the star schema data model.

This architecture ensures a scalable, auditable, and efficient data processing pipeline, from data extraction to final reporting in Power BI.