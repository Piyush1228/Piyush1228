# Piyush | Data Engineer

I focus on building data pipelines that turn source data into reliable datasets for reporting and analysis. My toolkit includes SQL, Python, Databricks, and Azure Data Factory.

## Featured project · Databricks

**Metadata-driven ingestion with Azure Data Factory**

The repository contains the orchestration layer for the project. A master pipeline reads configuration from SQL Server and routes each source to a reusable ingestion pipeline. The REST pipeline copies JSON data to Azure Data Lake Storage as Parquet and logs the outcome.

[Explore the project](https://github.com/Piyush1228/databricks_project) · [Browse the pipeline definitions](https://github.com/Piyush1228/databricks_project/tree/main/pipeline)

| Pipeline | What to look for |
| --- | --- |
| [Master orchestration](https://github.com/Piyush1228/databricks_project/blob/main/pipeline/PL_Master.json) | Reads source configuration and processes each metadata entry. |
| [Source routing](https://github.com/Piyush1228/databricks_project/blob/main/pipeline/PL_Process_Metadata.json) | Dispatches work to the SQL Server, Azure SQL, or REST pipeline. |
| [REST ingestion](https://github.com/Piyush1228/databricks_project/blob/main/pipeline/PL_Generic_REST.json) | Writes Parquet to the data lake and records success or failure. |

## India Tech Talent Intelligence Platform 2026

**Job-market analytics and Power BI reporting**

Classified 97,929 job postings to identify 32,438 tech roles, then analyzed hiring trends, in-demand skills, salary benchmarks, and opportunities for fresh graduates. The project includes a Power BI dashboard and a Fresher Opportunity Index to compare cities.

[Explore the project](https://github.com/Piyush1228/india-tech-talent-intelligence-2026) · [Preview the dashboard](https://github.com/Piyush1228/india-tech-talent-intelligence-2026/blob/main/powerbi/dashboard_p1_executive.png)
