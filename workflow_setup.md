# Databricks Workflow Pipeline

## Execution Order
1. Patient
2. Encounter
3. Observation
4. Condition

## Description
- Pipeline orchestrates API ingestion and transformation
- Each task depends on the previous one
- Implemented using Databricks Workflows

## Steps
- Fetch API data
- Store raw data
- Transform to Bronze
- Clean into Silver
- Prepare Gold for analytics