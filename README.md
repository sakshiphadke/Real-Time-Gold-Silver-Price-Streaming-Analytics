# Real-Time-Gold-Silver-Price-Streaming-Analytics
A real-time data engineering project that streams Gold (XAU) and Silver (XAG) prices into Azure Event Hub, processed them using Spark Structured Streaming and build analytical dashboards using Delta Lake (Medallion Architecture) on Azure Databricks.
This project demonstrates end-to-end real-time data pipeline design using modern lakehouse principles.

API used: https://www.goldapi.io/dashboard 

## Architecture Overview

### Data flow
GoldAPI / Synthetic Data  
        ↓  
Azure Event Hub  
        ↓  
Azure Databricks (Structured Streaming)  
        ↓  
Delta Lake (Bronze → Silver → Gold)  
        ↓  
Unity Catalog Tables  
        ↓  
Databricks Dashboards  

## Architecture Components

### Data Ingestion Layer 
- **Azure Event Hub** for real-time event streaming
- Python Producer using `azure-eventhub` SDK
- Synthetic data generation to simulate realistic price movements
- Secure secrets management using **Azure Key Vault**
  
### Secure Configuration
- API keys and Event Hub Connection String stored in Azure Key Vault. 
- Accessed inside Databricks using dbutils.secrets.get()

### Streaming Processing (Databricks)
- Spark Structured Streaming
- Event Hub Connector
- JSON parsing with predefined schema
- Checkpointing enabled for fault tolerance
- Partitioned Delta writes by `metal` 

## Medallion Architecture Implementation

### Bronze Layer (Raw)
- Raw streaming ingestion
- Stored in delta format
- Separate raw_tables: gold_raw, silver_raw

### Silver Layer (Processed)
- Converted UNIX timestamps to proper timestamps
- Cleaned schema
- Structured data ready for analytics
- Tables: gold_processed, silver_processed

### Gold Layer (Presentation)
- 5-minute window aggregations
- Average/ Max/ Min price
- Gold-Silver ratio calculation

## Analytics & Dashboards

### Gold Price Dashboard
- Gold price trend
- Volatility tracking
- 5-minute aggregated average trend
  
### Silver Price Dashboard
- Silver price trend
- Volatility visualization
- Aggregated time-window analysis
  
### Gold VS Silver comparison
- Gold-Silver ratio calculation
- Ratio trend over time
- Relative performance analysis

## Security & best practices implemented
- Azure Key Vault for secret management
- No credentials stored in notebooks
- Structured Streaming checkpointing
- Partitioned Delta tables
- Unity Catalog for governance
- Clean Bronze → Silver → Gold separation

## Synthetic Data Generation
Since API rate limits were encountered, synthetic data was generated to simulate:
- Realistic price fluctuations
- Controlled volatility
- Continuous streaming behaviour

This ensures the pipeline can be tested at scale without API limitations.

## Technologies Used
- Azure Event Hub
- Azure Key Vault
- Azure Databricks
- Apache Spark (Pyspark Structured Streaming)
- Delta Lake
- Unity Catalog
- Python
- SQL
- Databricks Dashboards

## How to Run
- Create Azure Event Hub
- Store secrets in Azure Key Vault
- Configure Databricks secret scope
- Run producer notebook (fetch_data)
- Run ingestion notebook
- Query processed tables
- Build dashboards

## Future Enhancements
- Implement Delta Live Tables
- Add CI/CD with Azure DevOps
- Add automated data quality checks
- Integrate Azure Monitor alerts
- Add streaming watermarking & late event handling
- Add Power BI integration
- Scale to additional commodities (Oil, Platinum, Copper)