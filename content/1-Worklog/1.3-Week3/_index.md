---
title: "Week 3 Worklog"
date: 2026-10-17
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Summary

This week focused on **querying S3 files with SQL**. Instead of setting up a database server, I learned how **AWS Glue Data Catalog** registers S3 files as tables, how **Amazon Athena** runs SQL directly on S3, and how **Apache Iceberg** supports row updates and deletes.

---

### What I Learned & Practiced (Tue – Thu – Fri)

| Day | Topic | What I Learned | Hands-on Practice |
| :---: | :--- | :--- | :--- |
| **Tue (13/10)** | **Glue Data Catalog & Crawlers** | • **Data Catalog:** A central directory storing table names, column types, and S3 folder paths.<br>• **Glue Crawler:** A tool that scans S3 folders and creates those catalog tables automatically so you do not have to type `CREATE TABLE` by hand. | • Ran a Glue Crawler on `bronze/` and `silver/` from Week 2 and inspected the auto-created tables.<br>• [AWS Glue Data Catalog Docs](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html) |
| **Thu (15/10)** | **Querying S3 with Amazon Athena** | • **Serverless SQL:** Athena runs SQL directly on S3 with zero servers. You pay **5 USD per 1 TB scanned**.<br>• **Keeping Bills Tiny:** Setting a **Workgroup scan limit** (e.g., 1 GB/query), querying **Parquet**, and filtering by date folders (`WHERE year=...`) cuts data scanned by over 90%. | • Created an Athena Workgroup with a 1 GB scan cap and compared data scanned between raw CSV and partitioned Parquet.<br>• [Amazon Athena User Guide](https://docs.aws.amazon.com/athena/latest/ug/what-is.html) |
| **Fri (16/10)<br>*(Office)*** | **Updating Rows on S3 (Apache Iceberg)** | • **Why Iceberg:** Regular S3 files cannot easily update or delete individual rows.<br>• **Apache Iceberg:** Adds reliable `INSERT`, `UPDATE`, `DELETE`, `MERGE`, and **Time Travel** (viewing yesterday's table state) right on S3. | • Created an Iceberg table in Athena, tested `UPDATE`, `DELETE`, and `Time Travel`, and ran `OPTIMIZE` to merge small files.<br>• [Querying Iceberg in Athena](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html) |

---

### Key Takeaways

1. **Glue Data Catalog + Athena** lets you run SQL on S3 without managing any database server.
2. Using **Parquet**, **date filters**, and **Workgroup scan limits** keeps Athena costs very low.
3. **Apache Iceberg** brings reliable row-level updates, deletes, and Time Travel to S3.
