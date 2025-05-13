# Microsoft Fabric NYC Taxi Data Project 🚖

## 📌 Project Overview

This end-to-end data project uses **Microsoft Fabric** services to process, transform, and visualize NYC Taxi Trip data. The pipeline integrates Lakehouse ingestion, Dataflows Gen2 for transformation, and Power BI for reporting.

---

## 🧰 Tools & Technologies Used

- Microsoft Fabric (Lakehouse, Pipelines, Dataflows Gen2, Warehouse)
- Power BI (Reports & Dashboards)
- SQL (Stored Procedures, Metadata logging)
- GitHub (Project & Wiki Documentation)

---

## 🧱 Architecture Overview

**High-level Steps**:
1. Ingest CSV & Parquet files into Lakehouse
2. Stage data using pipelines and stored procedures
3. Clean & transform using Dataflows Gen2
4. Store output in presentation layer (Warehouse)
5. Visualize in Power BI with monthly automation

📷 ![Architecture diagram](https://github.com/bharath143775/NYCTaxi/blob/211801a793ace54331b0be8aac4b89693f3ca2d8/Assets/Screenshots/Architecture.png)

---

## 📂 Repository Structure

- `/Pipelines/` – zipped JSON exports of pipelines
- `/SQLScripts/` – All T-SQL used in procedures
- `/Assets/Screenshots` – Diagrams and screenshots

---

## 📈 Key Features

- Automated monthly ingestion pipeline
- Metadata logging with stored procedures
- Outlier removal with SQL filters
- Clean presentation layer optimized for BI
- Modular structure for reuse and scalability

---
➡️ [Next: Data Ingestion](./Data-Ingestion-and-Staging-Process)