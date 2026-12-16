# medicare-inpatient-analytics


# Medicare Inpatient Analytics | Databricks & Power BI

## Project Overview

An end-to-end healthcare data engineering and business intelligence project analyzing 2024 Medicare inpatient hospital utilization, charges, and payments across the United States.

The project implements a medallion architecture in Databricks, transforming raw CMS data into a validated dimensional model, orchestrating the ETL pipeline with Lakeflow Jobs, and delivering interactive analytical dashboards in Power BI.

## Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Data engineering and analytics platform |
| PySpark | Data ingestion, transformation, and validation |
| SQL | Dimensional modeling and analytical queries |
| Delta Lake | Reliable table storage |
| Unity Catalog | Data organization and governance |
| Lakeflow Jobs | ETL orchestration and failure recovery |
| Power BI | Semantic modeling and data visualization |
| DAX | Analytical measures and dynamic benchmarking |

## Dashboard Preview

### National Overview

Provides a national summary of Medicare inpatient utilization and payments, including hospital reporting counts, estimated payments, and the highest-volume states and diagnosis-related groups (DRGs).

![National Overview](images/national_overview.png)

### State Benchmarking

Compares state-level discharge volumes and weighted average Medicare payments against national benchmarks. Includes dynamic rankings, percentage variances, conditional formatting, and interactive filtering.

![State Benchmarking](images/state_benchmarking.png)

## Data Source

Centers for Medicare & Medicaid Services (CMS):
[Medicare Inpatient Hospitals by Provider and Service](https://data.cms.gov/provider-summary-by-type-of-service/medicare-inpatient-hospitals/medicare-inpatient-hospitals-by-provider-and-service)

- Reporting year: 2024
- Source records: 145,879
- Reporting hospitals: 2,906
- Distinct DRGs: 540
- State-level jurisdictions: 51, including Washington, D.C.
- Total reported discharges: approximately 4.95 million

The dataset contains aggregated inpatient service records at the hospital and DRG level rather than individual patient encounters.

## Solution Architecture

```mermaid
flowchart TD
    A["CMS Medicare Inpatient Data - 2024"] --> B["Unity Catalog Volume - Raw CSV"]

    subgraph DB["Databricks - Medallion Architecture"]
        B --> C["Bronze - Raw Delta Table"]
        C --> D["Silver - PySpark Transformation and Validation"]
        D --> E["Gold - SQL Dimensional Model"]
        E --> F["dim_hospital"]
        E --> G["fact_inpatient_services"]
        E --> H["dim_drg"]
    end

    subgraph BI["Power BI"]
        I["Databricks SQL Warehouse"]
        I --> J["Star Schema and DAX Measures"]
        J --> K["National Overview"]
        J --> L["State Benchmarking"]
    end

    F --> I
    G --> I
    H --> I

    M["Lakeflow Jobs - ETL Orchestration"] -.-> C
    M -.-> D
    M -.-> E

    classDef bronze fill:#CD7F32,color:#fff,stroke:#996022
    classDef silver fill:#C0C0C0,color:#222,stroke:#999
    classDef gold fill:#E5BE48,color:#222,stroke:#B89830
    classDef blue fill:#264663,color:#fff,stroke:#264663

    class C bronze
    class D silver
    class E,F,G,H gold
    class I,J,K,L blue
```

## Data Engineering Pipeline

### Bronze Layer — Raw Ingestion

- Ingested the CMS CSV dataset from a Unity Catalog Volume.
- Preserved original source column names and values.
- Loaded source fields as strings to preserve identifiers and leading zeros.
- Stored raw records in a Delta table.
- Implemented source schema and record count validation.

### Silver Layer — Transformation and Data Quality

- Standardized column names using PySpark.
- Converted discharge counts to integer values and financial metrics to fixed-precision decimals.
- Preserved hospital identifiers, ZIP codes, and DRG codes as strings.
- Implemented automated data quality assertions covering:
  - Null values
  - Identifier lengths
  - Duplicate hospital and DRG combinations
  - Invalid discharge counts
  - Negative financial values
  - Schema consistency
  - Record count reconciliation

### Gold Layer — Dimensional Modeling

Developed a star schema using SQL and Delta tables.

| Table | Description | Records |
|---|---|---:|
| dim_hospital | Hospital attributes and geographic information | 2,906 |
| dim_drg | Diagnosis-related group codes and descriptions | 540 |
| fact_inpatient_services | Discharge volumes, charges, and payments | 145,879 |

The fact table grain is one record per hospital, DRG, and reporting year.

Implemented validation for dimension uniqueness, fact table grain, referential integrity, and record count consistency between the Silver and Gold layers.

## ETL Orchestration

The pipeline is orchestrated using Databricks Lakeflow Jobs with three sequential notebook tasks:

1. Bronze ingestion
2. Silver transformation
3. Gold dimensional modeling

Each downstream task depends on successful completion of the preceding task.

The pipeline was tested through successful end-to-end execution, intentional data quality failure, retry behavior, and repair-run recovery.

![Lakeflow Pipeline](images/lakeflow_pipeline.png)

The pipeline uses on-demand execution because the source dataset is an annual release.

## Power BI Semantic Model

Connected Power BI Desktop to the Databricks SQL Warehouse using Import mode.

The semantic model implements:

- One-to-many relationships between dimensions and the fact table.
- Single-direction filter propagation.
- A dedicated measures table.
- Display folders for measure organization.
- Hidden technical fields to simplify report development.
- Explicit DAX measures for reusable analytical calculations.

![Power BI Data Model](images/powerbi_data_model.png)

## Analytical Measures

Developed 16 explicit DAX measures across four categories:

| Category | Measures |
|---|---|
| Utilization | Discharge volume, hospital counts, reporting percentages |
| Financial | Estimated total charges and payments, weighted averages |
| National Benchmarking | National metrics, discharge share, payment variance |
| Rankings | State discharge and Medicare payment rankings |

The calculations demonstrate measure branching, iterator functions, filter context manipulation, and dynamic rankings.

Full measure definitions are available in [dax_measures.dax](powerbi/dax_measures.dax).

### Weighted Average Methodology

Because the source dataset contains aggregated average payments rather than individual encounter-level payments, financial metrics are weighted by discharge volume.

**Estimated total payments:**

    SUM(Discharges × Average Payment)

**Weighted average payment:**

    SUM(Discharges × Average Payment) / SUM(Discharges)

This prevents low-volume and high-volume hospital service records from contributing equally to national and state-level averages.

## Key Findings

The completed dashboard reports approximately:

| Metric | Value |
|---|---:|
| Total reported discharges | 4.95 million |
| Reporting hospitals | 2,906 |
| Estimated Medicare payments | $75.11 billion |
| Estimated total payments | $90.93 billion |
| Weighted average Medicare payment | $15,166.43 |

State-level benchmarking also reveals substantial geographic variation in reported average Medicare payments.

These differences are descriptive and are not adjusted for case mix, hospital characteristics, or geographic reimbursement policies.

## Data Quality and Analytical Validation

Automated data quality checks are embedded throughout the ETL pipeline to prevent invalid data from propagating downstream.

A separate analytical validation notebook contains SQL queries designed to independently reproduce:

- National utilization and financial metrics
- State-level weighted average payments
- National payment benchmarks and percentage variances
- State rankings
- Highest-volume DRGs
- DRG-filtered analytical metrics

Comprehensive SQL-to-Power BI reconciliation remains a potential follow-up validation step.

## Repository Structure

```text
medicare-inpatient-analytics/
├── notebooks/
│   ├── 02_Bronze_Ingestion.ipynb
│   ├── 03_Silver_Transformation.ipynb
│   ├── 04_Gold_Dimensional_Model.ipynb
│   └── 05_Analytical_Validation.ipynb
├── powerbi/
│   └── dax_measures.dax
├── images/
│   ├── national_overview.png
│   ├── state_benchmarking.png
│   ├── lakeflow_pipeline.png
│   └── powerbi_data_model.png
└── README.md
```

## Reproducing the Project

1. Create a Databricks workspace.
2. Create Bronze, Silver, and Gold schemas within the workspace catalog.
3. Create a raw_files Volume within the Bronze schema.
4. Download the 2024 CMS Medicare inpatient provider and service dataset.
5. Upload the CSV to the raw_files Volume.
6. Import the Databricks notebooks from this repository.
7. Adjust source paths and catalog references as necessary.
8. Execute the Bronze, Silver, and Gold notebooks sequentially.
9. Configure a Lakeflow Job with the corresponding task dependencies.
10. Connect Power BI Desktop to the Databricks SQL Warehouse.
11. Import the Gold tables, configure relationships, and create the documented DAX measures.

The original dataset and Power BI binary file are not included in this repository. Dashboard screenshots and DAX definitions are provided instead.

## Limitations and Future Enhancements

- The dataset represents CMS-reported inpatient services rather than all inpatient hospital activity.
- Total financial amounts are estimates derived from reported average payments and discharge volumes.
- The project uses a single reporting year and does not support historical trend analysis.
- Geographic payment comparisons are not risk-adjusted.
- Future enhancements could include multi-year ingestion, incremental processing, historical trend analysis, and automated report refreshes.

## Skills Demonstrated

- Healthcare data analytics
- ETL pipeline development
- Medallion architecture
- PySpark data transformations
- SQL and dimensional modeling
- Delta Lake
- Automated data quality validation
- Workflow orchestration and failure recovery
- Power BI semantic modeling
- DAX and analytical reporting
- Business intelligence dashboard development
