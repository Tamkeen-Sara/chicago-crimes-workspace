# Chicago Crimes Analytics Platform

An end-to-end data engineering and machine learning pipeline analyzing over six million Chicago crime records from 2001 to 2017, built on Databricks using a medallion architecture (bronze, silver, gold) with Delta Lake and Unity Catalog governance.

## Authors

This was a team project. Original repository: [github.com/ekhdaisolabellatev-eng/chicago-crimes-workspace](https://github.com/ekhdaisolabellatev-eng/chicago-crimes-workspace)

This repository is an independent copy of that team's work, maintained for personal portfolio purposes.

- Rimsha Mahmood
- Muhammad Furqan Raza
- Tamkeen Sara
- Sana Khan Khitran

## Project overview

The pipeline ingests raw Chicago crime data spanning 2001 through 2017, cleans and conforms it, builds an analytics-ready star schema, and trains a clustering model over community-level features. The data flows through four stages:

```
Raw CSV crime data (2001-2017)
        |
Bronze: raw ingestion, source and timestamp metadata
        |
Silver: deduplication, type conformance, spatial correction, boolean normalization
        |
Gold: fact and dimension star schema, ML-ready feature table
        |
Machine learning (K-means clustering) and BI dashboarding
```

## Repository structure

```
.
├── 00_create_databases_and_schemas.sql   Catalog and schema setup (bronze, silver, gold, meta)
├── bronze/
│   ├── 01_bronze_create_tables.sql       Raw table definitions
│   ├── 02_bronze_bulk_insert.sql         Bulk load of source CSVs
│   └── 03_bronze_profiling_analysis.sql  Initial data profiling
├── silver/
│   ├── 04_silver_create_tables.sql
│   ├── 05_silver_quality_gates.sql       Data quality validation rules
│   ├── 06_silver_transformations.sql     Cleaning, deduplication, type casting
│   ├── 07_silver_row_deletion.sql
│   └── 08_silver_conformed_table.sql     Final conformed silver table
├── gold/
│   ├── 09_gold_create_tables.sql
│   ├── 10_gold_build.sql                 Star schema build (fact_crimes and dimensions)
│   ├── 11_gold_analytical_views.sql
│   └── 12_gold_verification_checks.sql
├── meta/
│   └── 01_meta_control_tables.sql        ETL run logs, ingestion logs, schema registry
├── analysis/
│   └── ML_ANALYSIS.ipynb                 K-means clustering on community-level features
├── docs/images/                          Schema diagram and dashboard exports
└── .gitignore
```

## Data model

The gold layer follows a star schema centered on `fact_crimes`, with dimension tables for date, crime type, location, location type, and shift. Key columns on the fact table include arrest and domestic incident flags, corrected latitude and longitude, community area number, and ward number.

![Schema diagram](docs/images/Schema.png)

A separate `gold.ml_community_features` table aggregates this fact table to the community area level (77 communities) for the clustering analysis in `analysis/ML_ANALYSIS.ipynb`.

## Analysis results

Overall crime distribution across categories:

![Overall crime distribution](docs/images/Overall_Crime_Distribution.jpeg)

Crime volume by year, month, and time of day:

![Temporal crime analysis](docs/images/Temporal_Crime_Analysis.jpeg)

Geographic distribution of incidents across community areas:

![Spatial analysis](docs/images/Spatial_Analysis.jpeg)

Arrest rates broken down by crime type and district:

![Arrest operational insights](docs/images/Arrest_Operational_Insights.jpeg)

## Data quality work in the silver layer

The silver layer handles several real data quality issues found in the raw source files: duplicate records, inconsistent date and time formats, malformed or missing coordinates (correcting over 139,000 location records), and boolean fields recorded inconsistently across years. The quality gate logic and conformance steps are in `silver/05_silver_quality_gates.sql` and `silver/06_silver_transformations.sql`.

## Machine learning

`analysis/ML_ANALYSIS.ipynb` runs K-means clustering on the community-level feature table to group Chicago's 77 community areas by crime pattern. The notebook connects to the gold layer through the Databricks SQL connector; the connection cell requires your own workspace hostname, SQL warehouse path, and access token, which are intentionally left as placeholders in this copy rather than the original project's real values.

## Reproducing this work

1. Create a Databricks workspace with Unity Catalog enabled.
2. Run `00_create_databases_and_schemas.sql` to set up the catalog and the four schemas.
3. Run the bronze, silver, and gold SQL scripts in numeric order. Each script depends on the tables created by the ones before it.
4. Load the raw Chicago crime CSVs (2001-2017) into the bronze ingestion path referenced in `02_bronze_bulk_insert.sql`. The source data is published by the City of Chicago at the Chicago Data Portal.
5. Open `analysis/ML_ANALYSIS.ipynb`, fill in your own Databricks hostname, warehouse path, and access token in the connection cell, and run it to reproduce the clustering results.

## Future work

Real-time streaming ingestion, predictive crime forecasting, geospatial clustering with density-based methods, and natural language processing on crime descriptions are documented as planned extensions in the original team repository.
