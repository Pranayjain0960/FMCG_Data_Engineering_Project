# FMCG Data Engineering Project using Databricks

## Overview

Built an end-to-end Data Engineering solution using AWS S3, Databricks, PySpark, SQL, and Delta Lake to integrate sales and operational data from a parent company and an acquired child company into a unified analytics platform.

Designed and implemented a Medallion Architecture (Bronze, Silver, Gold) to ingest, cleanse, transform, and enrich raw datasets into analytics-ready data products. Implemented incremental loading using Delta Lake MERGE operations and leveraged features such as Schema Enforcement, Time Travel, and Change Data Feed (CDF) to improve data reliability and scalability.

The final Gold layer provides a consolidated analytics-ready foundation for dashboarding and business reporting.

## Project Architecture

The project follows a standard ETL pipeline architecture:

![Project Architecture](resources/project_architecture.png)

```mermaid
graph LR
    subgraph Sources
    A[Parent Company Data]
    subgraph AWS_S3
    B1[Child Data - Landing]
    B2[Child Data - Processed]
    end
    end

    subgraph Bronze_Layer
    C[Raw Ingestion]
    end

    subgraph Silver_Layer
    D[Cleaned Data]
    E[Dimensions & Facts]
    end

    subgraph Gold_Layer
    F[Aggregated Views]
    end

    subgraph Visualization
    G[Databricks Dashboard]
    end

    A --> C
    B1 --> C
    B1 -.-> B2
    C --> D
    D --> E
    E --> F
    F --> G
```


1.  **Ingestion**: Raw data is ingested from multiple sources (Parent and Child companies).
2.  **Bronze Layer**: Raw data is stored in its original format.
3.  **Silver Layer**: Data is cleaned, validated, and normalized (Dimension and Fact tables).
4.  **Gold Layer**: Business-level aggregates and enriched views are created for reporting.
5.  **Dashboarding**: Insights are visualized using dashboards (e.g., `fmcg_dashboard.pdf`).

## Use Case

*   **Domain**: FMCG (Fast-Moving Consumer Goods)
*   **Goal**: Unified analytics for parent and child companies.
*   **Challenge**: Fragmented data sources (CSV/Parquet) and need for scalable storage.

## Technology Stack

*   **Cloud Platform**: AWS (S3 for raw storage), Databricks (Compute & Processing)
*   **Architecture**: Lakehouse (Bronze, Silver, Gold Medallion Architecture)
*   **Storage Formats**: Parquet, Delta Lake
*   **Delta Lake Features**: Schema Enforcement, Time Travel, Change Data Feed (CDF), MERGE Operations
*   **Key Features**: Schema Enforcement, Time Travel, Change Data Feed
*   **Language**: Python (PySpark), SQL
*   **Orchestration**: Databricks Workflows
*   **Dashboarding**: Databricks Dashboard (Lakeview)

## Data Quality Checks

Implemented validation and cleansing steps before loading data into curated layers:

- Null value validation on critical business columns.
- Duplicate record detection and removal.
- Data type validation and standardization.
- Schema enforcement using Delta Lake.
- Business rule-based data cleansing.

These checks help improve data consistency and reporting accuracy.

## Business Problem

Organizations often acquire smaller companies that operate on different systems and data formats. This results in fragmented datasets, inconsistent reporting, and difficulty generating consolidated business insights.

This project addresses that challenge by:

- Integrating data from parent and child companies.
- Standardizing business entities and reporting structures.
- Creating a centralized analytics layer for reporting.
- Delivering analytics-ready datasets through a scalable Lakehouse architecture.

## Project Structure

The repository is organized as follows:

```text
.
├── 0_data/                         # Raw data files (CSV, Parquet, etc.)
│   ├── 1_parent_company/           # Data from the parent company
│   ├── 2_child_company/            # Data from child companies
│   └── Imp/                        # Important intermediate or reference data
├── 1_codes/                        # Source code notebooks
│   ├── 1_setup/                    # Setup scripts (Mounting, Catalog creation)
│   ├── 2_dimension_data_processing/# Notebooks for processing Dimension tables
│   ├── 3_fact_data_processing/     # Notebooks for processing Fact tables
│   └── scripts/                    # Utility scripts
├── 2_dashboarding/                 # Dashboarding resources and queries
│   ├── denormalise_table_query_fmcg.txt # SQL query for Gold layer view
│   └── fmcg_dashboard.pdf          # Sample output dashboard
├── resources/                      # Project assets (images, diagrams)
├── WORKFLOW.md                     # Detailed data pipeline workflow documentation
├── CONTRIBUTING.md                 # Guidelines for contributing
└── LICENSE                         # Project License
```

## Setup Instructions

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/Pranayjain0960/FMCG_Data_Engineering_Project.git
    ```

2.  **Import to Databricks**:
    *   Import the `1_codes` folder into your Databricks Workspace.

3.  **Data Setup**:
    *   Upload the contents of `0_data` to your Databricks File System (DBFS) or mount your S3/Blob Storage containing the data.
    *   Update the file paths in the `1_setup/utilities.ipynb` or relevant configuration notebooks to match your data location.

4.  **Run the Pipeline**:
    *   Execute the notebooks in the following order (or use the provided Workflow if available):
        1.  `1_setup/setup_catalog.ipynb` (to create databases/schemas)
        2.  `2_dimension_data_processing/*.ipynb` (to load Dimensions)
        3.  `3_fact_data_processing/*.ipynb` (to load Facts)
        4.  Run the Gold layer queries in `2_dashboarding`.

5.  **View the Dashboard**:
    *   This project uses the **Databricks Dashboard (Lakeview)** for visualization.
    *   In your Databricks Workspace, go to **SQL** -> **Dashboards**.
    *   Run the Gold layer query from `2_dashboarding/denormalise_table_query_fmcg.txt` to create the `vw_fact_orders_enriched` view.
    *   Import or recreate the dashboard using that view as the data source.


## Incremental Processing

Implemented incremental loading using Delta Lake MERGE operations.

### Highlights

- Insert new records without reprocessing historical data.
- Update existing records using UPSERT logic.
- Avoid full table reloads.
- Enabled Change Data Feed (CDF) for efficient change tracking.

### Benefits

- Faster pipeline execution.
- Reduced compute costs.
- Improved scalability.
- Reliable handling of data updates.

## Key Features

*   **Data Enrichment**: Merges data from disparate sources to create a unified view.
*   **Incremental Loading**: Implemented Delta Lake MERGE operations for efficient UPSERT-based fact processing.
*   **Data Quality**: Implements basic data cleaning and validation steps.
*   **Analytics Ready**: Produces a `vw_fact_orders_enriched` view optimized for BI tools.

## Business Impact

This solution provides:

- Unified analytics across parent and child companies.
- Centralized reporting and data access.
- Improved consistency of business reporting.
- Reduced manual effort required for data consolidation.
- Analytics-ready datasets for dashboards and BI reporting.
