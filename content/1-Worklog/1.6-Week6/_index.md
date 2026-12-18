---
title: "Week 6 Worklog"
date: 2026-11-07
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Summary

This week focused on **transforming larger datasets with AWS Glue (PySpark)**. I learned how Spark splits work across multiple workers, how to test Glue scripts for free locally in Docker, and how **Job Bookmarks** avoid reprocessing old files.

---

### What I Learned & Practiced (Tue – Thu – Sat)

| Day | Topic | What I Learned | Hands-on Practice |
| :---: | :--- | :--- | :--- |
| **Tue (03/11)** | **Spark Basics & Free Local Testing** | • **Why Spark:** When files are too large for Lambda, Spark splits data across multiple workers in parallel.<br>• **Testing Locally for Free:** Using the **AWS Glue Docker image** on my laptop lets me write and fix PySpark scripts for free before paying for Glue cloud runs. | • Pulled the AWS Glue Docker image and ran a sample PySpark script converting raw CSV/JSON to Parquet locally.<br>• [Developing Glue Scripts Locally](https://docs.aws.amazon.com/glue/latest/dg/develop-local-docker-image.html) |
| **Thu (05/11)** | **AWS Glue ETL & Job Bookmarks** | • **Glue ETL Jobs:** Running PySpark on AWS without managing servers.<br>• **Job Bookmarks:** A memory feature so Glue remembers which S3 files it already processed yesterday and only reads **new files** today.<br>• **Glue Studio:** A visual drag-and-drop editor when you want a quick ETL flow. | • Ran a Glue PySpark job cleaning `bronze/` into `silver/` Parquet with **Job Bookmarks** turned on, and verified a second run skipped old files.<br>• [AWS Glue Programming Guide](https://docs.aws.amazon.com/glue/latest/dg/programming-etl.html) |
| **Sat (07/11)** | **Simple Speed Tips & EMR Overview** | • **Two Practical Tips:** Use **Broadcast Join** when joining a huge table with a small lookup table, and avoid creating thousands of tiny files (`coalesce`).<br>• **Glue vs EMR Serverless:** Glue covers most daily ETL needs; **EMR Serverless** is an alternative when you need custom Spark versions or very large jobs. | • Tested a small join optimization in PySpark, set a 15-minute job timeout for cost safety, and confirmed no Glue sessions were left open.<br>• [AWS Glue Best Practices](https://docs.aws.amazon.com/glue/latest/dg/best-practices.html) |

---

### Key Takeaways

1. Always test PySpark scripts **locally in Docker** first so debugging on AWS Glue costs almost nothing.
2. Turn on **Job Bookmarks** to process only new S3 files instead of re-reading the entire bucket every day.
3. Setting a short timeout and worker cap on Glue jobs protects against runaway cloud bills.
