# 🔄 Data Transformation and Presentation Layer

This section describes how data is cleaned, joined, and transformed using Dataflow Gen2, then loaded into the Presentation Layer (Warehouse) for Power BI reporting.

---

## 🧽 Data Cleaning & Transformation

- Created a **Dataflow Gen2** to:
  - Clean staging data (fact and dimension tables)
  - Apply business rules and format adjustments
  - Join fact with related dimension tables

---

## 🏛️ Loading into Presentation DB

- Processed data from Dataflow Gen2 is **appended** into a Presentation table within the **Warehouse**
- This creates a cumulative dataset suitable for monthly reporting

---

## ⚙️ Pipeline for Presentation

- Created a new **pipeline** to run the Dataflow Gen2
- Included a **stored procedure** to log pipeline status, row counts, and timestamps into metadata

---

## ⏱️ Orchestration & Scheduling

- Developed a **master pipeline** that:
  - Runs both Staging and Presentation pipelines in sequence
  - Ensures each month's data flows through the full pipeline
- Configured a **monthly schedule trigger** to automate the full ETL process

---

## 📌 Summary

- Cleaned, enriched data is stored in the Presentation Layer
- Automated monthly data flow using Pipelines and Dataflows Gen2
- Metadata tracking ensures full observability of the pipeline

---

⬅️ [Back to Data Ingestion](./Data-Ingestion-and-Staging-Process) | 📊 [View Power BI Report](./Power-BI-Dashboard-Insights)
