# Cloud Infrastructure Setup (Azure)

## Overview

This project leverages **Microsoft Azure** to build a comprehensive Big Data analytics and forecasting platform. The infrastructure was designed and deployed to provide a scalable environment for data storage, processing, and advanced machine learning.

### Infrastructure Goals:

- **Data Storage:** Scalable and secure storage for massive datasets.
- **Big Data Processing:** Distributed computing using Apache Spark.
- **Machine Learning Environment:** A dedicated space for model training and forecasting.

---

## Architecture Overview

The system architecture integrates three core Azure services to create a seamless end-to-end data pipeline.

### 1. Azure Data Lake Storage Gen2

- **Purpose:** Acts as the central "Single Source of Truth."
- **Storage Strategy:** Utilizes a tiered data structure:
  - `Raw`: Original, unmodified source data.
  - `Cleaned`: Data after initial validation and formatting.
  - `Processed`: Final datasets optimized for analytics and ML.

### 2. Azure Synapse Analytics

- **Purpose:** Handles heavy-duty Big Data processing.
- **Engine:** Apache Spark.
- **Core Tasks:**
  - Data cleaning and transformation.
  - Feature engineering for ML readiness.
  - Complex analytical queries.
- **Connectivity:** Native integration with Azure Data Lake for high-throughput data access.

### 3. Azure Machine Learning

- **Purpose:** Experimental environment for forecasting and predictive modeling.
- **Core Tasks:**
  - **Time Series Forecasting:** Generating future insights.
  - **Model Training:** Implementing algorithms such as **Prophet** and **LSTM**.
  - **Evaluation:** Assessing model performance and accuracy.

---

## Data Flow

The following sequence outlines the movement of data through the infrastructure:

1.  **Ingest:** Raw dataset is uploaded to **Azure Data Lake**.
2.  **Process:** **Azure Synapse** reads from the Lake, processes data via Spark, and writes the **Cleaned/Processed** data back to the Lake.
3.  **Train:** **Azure ML** ingests the processed data to train and tune forecasting models.
4.  **Predict:** Models generate predictions which are stored for consumption.
5.  **Visualize:** Results are pushed to **Power BI** for business intelligence and data visualization.

---

## Access Management

Security and access control are governed by **Azure RBAC (Role-Based Access Control)**:

| Role             | Target Group       | Responsibilities                                         |
| :--------------- | :----------------- | :------------------------------------------------------- |
| **Contributors** | Engineers          | Resource management, coding, and pipeline configuration. |
| **Readers**      | Visualization/Docs | Viewing reports, monitoring, and documentation.          |

---

## Final Result

A fully functional, enterprise-grade **Cloud Big Data Pipeline** ready for development and production-level analytics.
