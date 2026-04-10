# Databricks-medallion-transport
## Overview
The `transportation_pipeline` is an end-to-end data engineering solution built using Lakeflow Spark Declarative Pipelines (SDP) on Databricks. It implements a medallion architecture (Bronze → Silver → Gold) to process transportation and ride-sharing data for analytics and reporting. The pipeline runs continuously on a serverless, Photon-enabled cluster and publishes datasets to the `transportation` Unity Catalog.

## Business Context
This pipeline processes ride/trip data from multiple Indian cities to support operational analytics, city performance monitoring, and business intelligence. It handles both fact data (trips) and dimensions (cities, calendar) with support for incremental processing and change data capture.

---

## Data Sources
* **Trips Data:** Streaming CSV files from S3 (`s3://goodcabs-ka1/data-store/trips`) containing trip transactions with passenger ratings, driver ratings, fare amounts, and distances.
* **City Data:** Static CSV files from S3 (`s3://goodcabs-ka1/data-store/city`) with city reference data.
* **Calendar Data:** Generated programmatically for the year 2025 with Indian national holidays.

---

## Architecture

### Bronze Layer (Raw Ingestion)
* `transportation.bronze.trips`: Streaming table using Auto Loader with schema inference and evolution, handling column renaming for problematic CSV headers.
* `transportation.bronze.city`: Materialized view for batch loading of city reference data.

### Silver Layer (Cleansed & Validated)
* `transportation.silver.trips`: Streaming table with Auto CDC (SCD Type 1) for upserts, data quality expectations on ratings and dates, and standardized column names.
* `transportation.silver.city`: Materialized view with a standardized city dimension.
* `transportation.silver.calendar`: Generated calendar dimension (2025) with comprehensive date attributes including Indian holidays (Republic Day, Independence Day, Gandhi Jayanti), weekday/weekend flags, and time hierarchies.

### Gold Layer (Business-Ready Analytics)
* `transportation.gold.fact_trips`: Core fact table joining trips with city and calendar dimensions, providing enriched analytical attributes.
* **City-Specific Views:** 10 pre-built views for individual city analysis (Mysore, Chandigarh, Vadodara, Jaipur, Lucknow, Visakhapatnam, Indore, Kochi, Coimbatore, Surat).

---

## Key Features
* **Incremental Processing:** Auto CDC for efficient upsert operations on trips data.
* **Data Quality:** Built-in expectations for rating validations and date ranges.
* **Schema Evolution:** Rescue mode enabled for handling schema changes in source data.
* **Performance Optimization:** Delta optimizations (`optimizeWrite`, `autoCompact`) and Photon acceleration enabled.
* **Change Data Feed:** Enabled across all layers for downstream tracking.
* **Parameterized:** Date range controlled via pipeline configuration (`start_date`, `end_date`).

---

## Technical Implementation

| Component | Details |
| :--- | :--- |
| **Language** | Python (Bronze/Silver) and SQL (Gold) |
| **Compute** | Serverless with Photon enabled |
| **Mode** | Continuous (always-on streaming) |
| **Catalog** | `transportation` |
| **Default Schema** | `bronze` |
| **Libraries Pattern** | Glob pattern (`transformations/**`) for automatic file discovery |

---

## Use Cases
* City-level performance analysis and comparison.
* Temporal analysis with calendar dimensions (weekday/weekend patterns, holiday impacts).
* Passenger and driver satisfaction tracking via ratings.
* Distance and revenue analytics by city and time period.