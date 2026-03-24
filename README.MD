# Healthcare Data Pipeline using Databricks

## Overview
This project builds an end-to-end healthcare data pipeline using FHIR APIs and Medallion Architecture.

## Architecture
API → Raw → Bronze → Silver → Gold → Power BI

## Features
- Incremental ingestion with pagination
- Raw storage in Unity Catalog Volume
- Bronze layer with metadata
- Silver layer with cleaned data
- Gold layer for analytics
- Workflow orchestration

## Tables

### Bronze
- bronze_patient
- bronze_encounter
- bronze_observation
- bronze_condition

### Silver
- silver_patient
- silver_encounter
- silver_observation
- silver_condition

### Gold
- gold_health_patient
- gold_health_encounter
- gold_health_analytics

## Pipeline Flow
Patient → Encounter → Observation → Condition

## Tools
- Databricks
- PySpark
- FHIR API
- Delta Lake
- Power BI