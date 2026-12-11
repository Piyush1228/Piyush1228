# Piyush Kumar | Data Engineer

**Microsoft Certified: Fabric Data Engineer Associate (DP-700)**

**Connect** · [LinkedIn](https://linkedin.com/in/piyyush-kumar) · [Email](mailto:piyushkumar9526311@gmail.com)

I build data pipelines and models that make source data usable for analytics and reporting. My hands-on work spans ingestion and orchestration in Azure Data Factory, notebook development in Databricks, and publishing semantic models and reports in Microsoft Fabric.

## What I’ve built

- **Data pipelines and notebooks** — Built multiple dynamic pipelines in Azure Data Factory and developed notebooks in Databricks.
- **Data models** — Designed models across multiple data projects, with experience in Power BI semantic modeling.
- **Reporting and publishing** — Built **more than 10 Power BI reports** and used Microsoft Fabric to publish reports and semantic models.

## Technical skills

| Area | Skills and tools |
| --- | --- |
| Data engineering | Azure Data Factory, dynamic pipelines, Databricks notebooks |
| Programming and modeling | Advanced SQL, Python, data modeling, semantic models |
| Cloud and analytics | Azure fundamentals, Microsoft Fabric, Fabric apps, Power BI, Power BI Service |

## Selected public projects

### Databricks project

**Metadata-driven ingestion with Azure Data Factory**

The repository contains the orchestration layer for the project. A master pipeline reads configuration from SQL Server and routes each source to a reusable ingestion pipeline. The REST pipeline copies JSON data to Azure Data Lake Storage as Parquet and logs the outcome.

[Explore the project](https://github.com/Piyush1228/databricks_project) · [Browse the pipeline definitions](https://github.com/Piyush1228/databricks_project/tree/main/pipeline)

| Pipeline | What to look for |
| --- | --- |
| [Master orchestration](https://github.com/Piyush1228/databricks_project/blob/main/pipeline/PL_Master.json) | Reads source configuration and processes each metadata entry. |
| [Source routing](https://github.com/Piyush1228/databricks_project/blob/main/pipeline/PL_Process_Metadata.json) | Dispatches work to the SQL Server, Azure SQL, or REST pipeline. |
| [REST ingestion](https://github.com/Piyush1228/databricks_project/blob/main/pipeline/PL_Generic_REST.json) | Writes Parquet to the data lake and records success or failure. |

### India Tech Talent Intelligence Platform 2026

**Job-market analytics and Power BI reporting**

Classified 97,929 job postings to identify 32,438 tech roles, then analyzed hiring trends, in-demand skills, salary benchmarks, and opportunities for fresh graduates. The project includes a Power BI dashboard and a Fresher Opportunity Index to compare cities.

[Explore the project](https://github.com/Piyush1228/india-tech-talent-intelligence-2026) · [Preview the dashboard](https://github.com/Piyush1228/india-tech-talent-intelligence-2026/blob/main/powerbi/dashboard_p1_executive.png)
