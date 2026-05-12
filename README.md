<!-- # New Pipeline 2025-12-22 15:28

This folder defines all source code for the 'New Pipeline 2025-12-22 15:28' pipeline:

- `explorations`: Ad-hoc notebooks used to explore the data processed by this pipeline.
- `transformations`: All dataset definitions and transformations.
- `utilities`: Utility functions and Python modules used in this pipeline.

## Getting Started

Insurance Claims Data Platform (Medallion Architecture)
Overview
This project implements an end-to-end Insurance Claims data pipeline using the Medallion Architecture (Bronze, Silver, Gold) on Databricks with Delta Lake.

The pipeline ingests raw source files, applies data quality and business transformations, enriches claims data with master data, and produces analytics-ready summary tables for reporting.

Architecture
Bronze → Silver → Gold

Bronze: Raw ingestion from source files
Silver: Cleaned, validated, and standardized data
Gold: Business-ready enriched and aggregated datasets
Project Structure
Source Tables (Bronze)
insurance.claims_db.bronze_claims
insurance.claims_db.bronze_broker_master
insurance.claims_db.bronze_cedent_master
insurance.claims_db.bronze_lob_master
insurance.claims_db.bronze_policy_master
insurance.claims_db.bronze_country_master
insurance.claims_db.bronze_cause_of_loss_master
Silver Layer
Table
insurance.claims_db.silver_claims
Features
Data cleansing and standardization
Deduplication
Validations and filtering
Standardized column naming
Business key enforcement
Gold Layer
1. gold_claims_enriched
Grain: Claim-level (detail)

Description: Enriched claims dataset created by joining silver_claims with all master tables.

Key Features:

LEFT JOINs with master tables
Graceful handling of lookup failures using COALESCE
Derived business columns
Derived Columns:

claim_age_days
loss_year
loss_month
loss_quarter
paid_ratio
is_large_loss
2. gold_claims_summary_by_cedent
Grain: Cedent

Columns:

cedent_id
cedent_name
total_claims
total_incurred
total_paid
total_reserve
avg_claim_size
3. gold_claims_summary_by_lob
Grain: Line of Business (LOB)

Columns:

lob_cd
lob_name
claim_count
incurred_amt
open_claims
closed_claims
4. gold_monthly_loss_report
Grain: Month + Region + LOB Category

Columns:

loss_year
loss_month
region
lob_category
new_claims
closed_claims
total_incurred
total_paid
Business Rules
New Claims: Identified using claim reported date (FNOL), not claim status
Closed Claims: claim_status = 'CLOSED'
Reopened Claims: Not treated as new claims
Large Loss: incurred_amt > 1,000,000
Total Reserve: incurred_amt - paid_amt
Job Orchestration
Execution Order
DDL Notebook (run once or on-demand)
Bronze Master Load
Bronze Claims Load
Silver Transformations
Gold Enriched
Gold Summary Tables
Scheduling
DDL: One-time / manual
Bronze → Silver → Gold: Scheduled (daily/hourly)
Technology Stack
Databricks
Apache Spark (PySpark)
Delta Lake
Databricks Jobs
Git (Databricks Repos)
Data Quality & Governance
Schema enforcement with Delta Lake
Schema evolution using mergeSchema
Lookup failure handling using defaults (UNKNOWN, NA)
Clear separation of Medallion layers
Author
Sivakumar Mekapilla

Notes
This project follows Databricks and Delta Lake best practices
Designed for scalability, maintainability, and analytics consumption -->