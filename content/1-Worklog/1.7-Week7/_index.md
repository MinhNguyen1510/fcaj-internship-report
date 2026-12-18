---
title: "Week 7 Worklog"
date: 2026-11-14
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Summary

This week focused on **Amazon Redshift Serverless**—AWS's cloud Data Warehouse for fast reporting SQL. I skipped complex cluster administration and focused on designing simple **Fact & Dimension** tables, loading data from S3 with `COPY`, and connecting a dashboard.

---

### What I Learned & Practiced (Tue – Wed – Thu)

| Day | Topic | What I Learned | Hands-on Practice |
| :---: | :--- | :--- | :--- |
| **Tue (10/11)** | **Amazon Redshift Serverless Basics** | • **What a Data Warehouse is:** A database optimized for summarizing millions of rows quickly for business reports.<br>• **Why Serverless:** **Redshift Serverless** turns on when queries run and pauses automatically when idle, so there are no 24/7 servers to manage. | • Created a **Redshift Serverless** workgroup with a daily usage limit and ran test SQL in **Query Editor v2**.<br>• [Amazon Redshift Serverless Guide](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-serverless.html) |
| **Wed (11/11)<br>*(Office)*** | **Reporting Tables & Loading from S3 (`COPY`)** | • **Fact & Dimension Tables:** **Fact tables** hold numbers (sales, quantities); **Dimension tables** hold context (customer, product, date).<br>• **Loading Data with `COPY`:** Never insert bulk rows one by one—`COPY` loads Parquet/CSV files from S3 in parallel in seconds.<br>• **Sort Keys:** Sorting by date lets Redshift skip unrelated data blocks. | • Created a simple Star Schema (`dim_customer`, `dim_product`, `fact_orders`) and loaded Gold Parquet files from S3 using `COPY`.<br>• [Using COPY in Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/dg/r_COPY.html) |
| **Thu (12/11)** | **Connecting Dashboards & Cleanup** | • **BI Visualization:** Connecting **Amazon QuickSight** (or local Metabase) to Athena/Redshift to build KPI charts.<br>• **Athena vs Redshift:** Use Athena for quick SQL checks on S3; use Redshift when many dashboard users need fast, consistent reports.<br>• **Cleanup:** Deleted the Redshift Serverless workgroup and namespace after finishing. | • Built a 3-chart KPI view on Gold data, then deleted the Redshift Serverless workgroup/namespace.<br>• [Amazon QuickSight Guide](https://docs.aws.amazon.com/quicksight/latest/user/welcome.html) |

---

### Key Takeaways

1. **Redshift Serverless** lets you run a fast Data Warehouse without managing 24/7 server clusters.
2. Always use **`COPY`** to load bulk data from S3 into **Fact & Dimension** tables.
3. Choose **Athena** for occasional exploration on S3, and **Redshift** for frequent business dashboards.
