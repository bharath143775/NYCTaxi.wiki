# 📥 Data Ingestion and Staging Process

This section explains how raw NYC Taxi data is ingested, staged, and prepared using Microsoft Fabric components like Lakehouse, Pipelines, and SQL.

---

## 🗂 Data Source

- Downloaded from: [NYC TLC Trip Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
- Formats used:
  - **Dimensions**: CSV files
  - **Fact**: Monthly Parquet files

---

## 🔄 Initial Ingestion

- CSVs and Parquet files manually uploaded into the **Lakehouse**
- Dimension tables ingested first for reference integrity

---

## ⚙️ Staging via Pipelines

1. Created a **pipeline** to copy dimension tables into a staging zone
2. For fact data:
   - Initially ingested one month's Parquet file manually
   - Wrote a **stored procedure** to log pipeline run metadata

---

## 🔁 Automation Logic

- Created pipeline logic to:
  - Query latest available date from staging fact table
  - Compute the **next month’s path**
  - Copy that month's Parquet file from Lakehouse to staging

---

## 🧹 Data Cleanup

- Applied a **SQL stored procedure** to:
  - Filter data to retain only rows for the intended month
  - Remove outliers or invalid values
  - Store final staging data

---

## 🗃 Metadata Logging

Each pipeline run:
- Logs start and end time
- Captures file name, row count, and status
- Stored in a custom **metadata table** in Warehouse

---

⬅️ [Back to Home](./Home) | ➡️ [Next: Transformation & Presentation](./Data-Transformation-and-Presentation-Layer)
