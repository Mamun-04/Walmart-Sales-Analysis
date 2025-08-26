Retail Sales Analytics Project
 Overview

This project demonstrates an end-to-end data pipeline and analytics workflow for retail sales forecasting.
The goal was to extract raw sales data, process it into a SQL database, and build interactive dashboards and forecasting models for business insights.

Tools & Technologies

Azure Data Factory → for ETL pipeline (Blob → SQL Database)

Azure SQL Database → storage, data cleaning, and querying

Power BI → visualization and dashboarding

Python (Prophet) → time-series forecasting

GitHub → project documentation & reproducibility

Workflow

Data Ingestion

Raw sales files uploaded to Azure Blob Storage.

Azure Data Factory pipeline copied the data into an Azure SQL Database.

Data Processing (SQL)

Created processed tables with columns: store_id, dept, sales_date, weekly_sales, is_holiday.

Defined views for key aggregations:

Weekly sales by store

Department-level trends

Visualization (Power BI)

Built 3 interactive dashboards:
Sales over time
Store-level comparison
Forecasting



Presentation

The full presentation slides are available in the attached powerpoint



Extend forecasting with additional features (e.g., promotions, external events).

Deploy as a web app/dashboard for real-time access.
