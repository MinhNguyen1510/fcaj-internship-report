---
title: "Week 2 Worklog"
date: 2026-10-10
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Summary

This week focused on **Amazon S3**—the main storage layer for Data Lakes on AWS. I learned how to organize data folders cleanly, save storage money automatically, and convert raw CSV files into **Parquet** using Python.

---

### What I Learned & Practiced (Tue – Thu – Sat)

| Day | Topic | What I Learned | Hands-on Practice |
| :---: | :--- | :--- | :--- |
| **Tue (06/10)** | **Amazon S3 & Saving Storage Costs** | • **Object Storage:** S3 stores files inside Buckets with practically unlimited capacity.<br>• **Safety & Savings:** Turning on **Versioning** keeps old copies if a file is overwritten; **Lifecycle Rules** automatically move old files to cheaper tiers (*Standard-IA*, *Glacier*) or delete temporary files. | • Created an S3 Data Lake bucket with Block Public Access, Versioning, and a 30-day/90-day Lifecycle Rule.<br>• [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| **Thu (08/10)** | **Organizing a Data Lake (3 Folders)** | • **Medallion Layout:** Splitting S3 into 3 clear stages: **Bronze** (raw files), **Silver** (cleaned data), and **Gold** (summary tables for dashboards).<br>• **Partitioning:** Grouping files into date folders (`year=2026/month=10/day=16/`) so analytics tools only open the dates they need. | • Designed the Bronze/Silver/Gold folder layout and date partitions for a sample dataset.<br>• [What is a Data Lake on AWS](https://aws.amazon.com/big-data/datalakes-and-analytics/what-is-a-data-lake/) |
| **Sat (10/10)** | **Converting CSV to Parquet in Python** | • **Why Parquet:** CSV reads entire rows slowly. **Parquet** stores data column-by-column and compresses it (e.g., Snappy), making files 70–90% smaller and queries much faster.<br>• **Uploading with Python:** Using `boto3` and `pyarrow`/`awswrangler` to convert and upload partitioned Parquet files to S3. | • Wrote a Python script converting a sample CSV into date-partitioned Parquet and uploaded both Bronze (CSV) and Silver (Parquet) to S3.<br>• [Apache Parquet Docs](https://parquet.apache.org/docs/) |

---

### Key Takeaways

1. Splitting S3 into **Bronze → Silver → Gold** keeps raw history safe while giving analysts clean tables.
2. Date folders (**Partitioning**) + **Parquet** format cut storage size and speed up every query.
3. **Lifecycle Rules** keep storage bills low without manual cleanup.
