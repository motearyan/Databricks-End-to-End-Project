# End-to-End Data Engineering Project on Azure Databricks

## Project Overview
This project demonstrates a complete **Data Engineering workflow** using **Azure Databricks**, **PySpark**, **Spark Streaming**, and **Delta Live Tables**. The pipeline handles both **batch and real-time data processing**, implements **Slowly Changing Dimensions (SCDs)**, and constructs a **Star Schema** for analytics. The project follows best practices for production-ready data pipelines and explores real-world use cases in data engineering.

## Features
- **Data Ingestion:** Used Databricks Autoloader and structured streaming to ingest real-time and batch datasets.  
- **ETL Pipelines:** Implemented extraction, transformation, and loading using **PySpark** with advanced functions.  
- **Data Modeling:** Designed **Dimensional Models** and implemented **Slowly Changing Dimensions (SCD Type 2)**.  
- **Pipeline Orchestration:** Built end-to-end pipelines with **Delta Live Tables** and **Databricks Jobs**.  
- **Analytics-Ready Schema:** Created a **Star Schema** suitable for BI tools and reporting.  
- **Best Practices:** Applied **Python OOP**, modular code structure, and production-oriented workflow design.

## Tools & Technologies
- **Platform:** Azure Databricks  
- **Data Processing:** PySpark, Spark Structured Streaming  
- **Data Management:** Delta Live Tables, Unity Catalog  
- **Data Modeling:** Dimensional Data Modeling, Star Schema, Slowly Changing Dimensions  
- **Programming:** Python (OOP concepts applied in PySpark)  

## Project Workflow
1. **Data Understanding & Architecture:**  
   - Analyzed datasets and defined schema  
   - Designed data architecture and pipeline flow  

2. **Azure Setup:**  
   - Created Azure free account and resources  
   - Configured Databricks workspace and Unity Catalog  

3. **Data Ingestion:**  
   - Ingested raw datasets using **Autoloader** and Spark Streaming  
   - Performed initial data cleaning and validation  

4. **ETL & Transformation:**  
   - Built modular ETL jobs using PySpark  
   - Applied transformations, aggregations, and advanced PySpark functions  

5. **Data Modeling:**  
   - Implemented **SCD Type 2** for historical tracking  
   - Created **Star Schema** for analytics  

6. **Pipeline Orchestration & Deployment:**  
   - Automated pipeline execution using Databricks Jobs and Delta Live Tables  
   - Ensured real-time and batch data consistency  

## Learning Outcomes
- Hands-on experience with **Azure Databricks** and Spark ecosystem  
- Real-world understanding of **ETL pipelines, data modeling, and streaming workflows**  
- Practical exposure to **production-ready data engineering practices**  
- Prepared for **data engineering and analytics interviews** with advanced use cases  

## References
- [Azure Databricks Documentation](https://docs.microsoft.com/en-us/azure/databricks/)  
- [PySpark Official Documentation](https://spark.apache.org/docs/latest/api/python/index.html)  
- [Delta Live Tables Guide](https://docs.databricks.com/workflows/delta-live-tables/index.html)
