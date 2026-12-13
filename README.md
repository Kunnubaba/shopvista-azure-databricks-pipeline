# 🛒 ShopVista — End-to-End E-Commerce Data Engineering on Azure Databricks

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Databricks](https://img.shields.io/badge/Azure_Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD4?style=flat&logo=delta&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)

A centralized, automated data platform on **Microsoft Azure** that turns scattered e-commerce source files into analytics-ready data using **Azure Databricks**, **ADLS Gen2**, **Unity Catalog**, **Delta Lake** and the **Medallion (Bronze → Silver → Gold) architecture**, served to an interactive **Power BI** dashboard.

---

## 📑 Table of Contents
- [Business Problem](#-business-problem)
- [Solution Overview](#-solution-overview)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Medallion Layers](#-medallion-layers)
- [Data Model](#-data-model-gold-layer)
- [Orchestration](#-orchestration--automation)
- [Getting Started](#-getting-started)
- [Key Learnings](#-key-learnings)
- [Future Enhancements](#-future-enhancements)

---

## 🎯 Business Problem
ShopVista is a fast-growing e-commerce platform whose data was spread across multiple source systems and flat files. Business teams consolidated data manually and relied on static reports, which led to:

- Fragmented data across raw files and systems
- Manual reconciliation and inconsistent reporting
- No single source of truth for analytics
- Slow reporting cycles and limited analytical flexibility

## 💡 Solution Overview
| Need | How it is addressed |
|---|---|
| Central storage | ADLS Gen2 as the data lake (raw zone for source CSVs) |
| Scalable processing | Azure Databricks (PySpark / Spark SQL) |
| Governance | Unity Catalog for catalog, schema and access management |
| Reliability | Delta Lake tables with ACID transactions and schema enforcement |
| Progressive refinement | Medallion architecture — Bronze → Silver → Gold |
| Automation | Databricks Jobs (daily and monthly) with task dependencies |
| Consumption | Power BI dashboards on Gold tables |

## 🧱 Architecture
![Pipeline Architecture](project_architecture.png)

**Data flow**
1. Source CSV files land in the **ADLS Gen2 raw zone**
2. Databricks ingests raw files into **Bronze** Delta tables
3. Data is cleaned, standardized and validated into **Silver** tables
4. Business-ready **fact and dimension** tables are built in **Gold**
5. **Power BI** reads Gold tables for reporting

## 🛠️ Tech Stack
| Category | Tools |
|---|---|
| Cloud | Microsoft Azure |
| Storage | Azure Data Lake Storage Gen2 |
| Compute / ETL | Azure Databricks, PySpark, Spark SQL |
| Table format | Delta Lake |
| Governance | Unity Catalog |
| Orchestration | Databricks Jobs (Workflows) |
| Visualization | Power BI |

## 🥉🥈🥇 Medallion Layers
| Layer | Purpose | Key operations |
|---|---|---|
| 🥉 **Bronze** | Raw, audit-friendly copy of source data | Ingestion from ADLS, minimal transformation, schema enforcement, history retained |
| 🥈 **Silver** | Clean, conformed, trusted data | Null and duplicate handling, invalid-record filtering, standardization, referential integrity checks |
| 🥇 **Gold** | Business-ready analytics layer | Star schema modeling, aggregations and enrichment, optimized for BI |

## ⭐ Data Model (Gold Layer)
Star schema built for analytics:

| Type | Tables |
|---|---|
| **Dimensions** | `dim_customers`, `dim_products`, `dim_categories`, `dim_brands`, `dim_date` |
| **Facts** | `fact_order_items`, `fact_order_returns`, `fact_order_shipments` |

## ⚙️ Orchestration & Automation
| Job | Schedule | Processes | Notes |
|---|---|---|---|
| **Daily Refresh** | Daily | All dimensions + `fact_order_items` | Dimension tasks run before the fact task to guarantee consistency |
| **Monthly Processing** | Monthly | `fact_order_returns`, `fact_order_shipments` | Separate cadence to save compute while keeping history accurate |

## 🚀 Getting Started
**Prerequisites**
- Azure subscription with an ADLS Gen2 storage account
- Azure Databricks workspace with Unity Catalog enabled
- Power BI Desktop

**Setup**
1. Create the raw container in ADLS Gen2 and upload the source CSV files
2. Configure a Unity Catalog external location / storage credential for the container
3. Create the catalog and the `bronze`, `silver` and `gold` schemas
4. Import the notebooks into your Databricks workspace and run Bronze → Silver → Gold
5. Create the daily and monthly Databricks Jobs with the task dependencies above
6. Connect Power BI to the Gold tables via the Databricks connector

## 📚 Key Learnings
- Designing a Medallion lakehouse with clear responsibilities per layer
- Using Unity Catalog for centralized governance across layers
- Enforcing data quality and referential integrity before the Gold layer
- Splitting jobs by refresh cadence to balance freshness and compute cost

## 🔮 Future Enhancements
- Incremental ingestion with Auto Loader
- Data quality checks with Delta Live Tables expectations
- CI/CD with Databricks Asset Bundles
- Slowly Changing Dimensions (SCD Type 2) for customer and product history

---

## 👤 Author
**Kunnubaba** — [GitHub](https://github.com/Kunnubaba)

⭐ If you found this project useful, consider giving it a star!
