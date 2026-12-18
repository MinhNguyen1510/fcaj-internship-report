---
title: "Worklog"
date: 2026-10-09
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

This section summarizes what I learned and practiced during the **12-Week AWS Data Engineering** internship journey. Each weekly log captures key technical concepts, hands-on practice, and references.

### Background & Study Pace

* **Core Foundation:** Basic SQL, basic Python (`pandas`), and basic Git/terminal commands.
* **Weekly Schedule:** **3 flexible sessions/week** (~6–8 hours/week), combining remote study and on-site office days.
* **Cost Safety Habit:** Set up **AWS Budgets** alerts from Day 1 and always delete temporary lab resources right after practice.

---

### Summary of the 12-Week Journey

#### Phase 1: Cloud Foundations, S3 & SQL on Data Lake (Weeks 1–3)

* **[Week 1: AWS Basics, Account Permissions (IAM) & Private Network (VPC)](1.1-week1/)**
  * Learned how AWS accounts stay safe (MFA + Budget alerts), how **IAM Roles** grant permissions without passwords, and how **VPC + S3 Gateway Endpoints** keep data traffic private and free.

* **[Week 2: Storing Data on Amazon S3 & Parquet Format](1.2-week2/)**
  * Learned how **Amazon S3** stores files, how to save money with storage tiers and auto-archive rules, how to organize folders (`Bronze / Silver / Gold`), and how to convert CSV to **Parquet** in Python.

* **[Week 3: Querying S3 with SQL (Athena) & Iceberg Basics](1.3-week3/)**
  * Learned how **Glue Catalog & Crawlers** organize S3 files as tables, how **Amazon Athena** runs SQL directly on S3, and how **Apache Iceberg** supports row updates and deletes.

#### Phase 2: Collecting & Transforming Data (Weeks 4–6)

* **[Week 4: Auto-Processing S3 Files & Database Sync Basics](1.4-week4/)**
  * Learned how **Lambda + SQS** automatically process new files uploaded to S3 without losing broken files, plus how **AWS DMS** copies database changes into S3.

* **[Week 5: Live Streaming Data with Kinesis & Firehose](1.5-week5/)**
  * Learned how **Kinesis Data Streams** and **Amazon Data Firehose** collect live events and land them as queryable Parquet files in S3.

* **[Week 6: Transforming Large Data with AWS Glue (PySpark)](1.6-week6/)**
  * Learned how to write **PySpark** scripts in **AWS Glue**, test them for free on my laptop with Docker, avoid reprocessing old files (**Job Bookmarks**), and understand **EMR Serverless**.

#### Phase 3: Data Warehouse, Automation & Operations (Weeks 7–9)

* **[Week 7: Data Warehousing with Amazon Redshift Serverless](1.7-week7/)**
  * Learned how **Redshift Serverless** runs fast reporting SQL, how to design **Fact & Dimension** tables, load data from S3 with `COPY`, and build simple charts.

* **[Week 8: Automating Pipelines with AWS Step Functions](1.8-week8/)**
  * Learned how **AWS Step Functions** connects Crawler, Glue, and Athena into an automated pipeline with retries and email alerts, plus a brief overview of Apache Airflow.

* **[Week 9: Infrastructure as Code (Terraform), Testing & CloudWatch](1.9-week9/)**
  * Learned how **Terraform** creates and deletes AWS resources from code, how `pytest` catches Python bugs early, and how **CloudWatch** monitors pipeline failures.

#### Phase 4: Security, Team Project (Member 5) & Final Report (Weeks 10–12)

* **[Week 10: Data Permissions, Encryption & Quality Checks](1.10-week10/)**
  * Learned how **AWS Lake Formation** hides sensitive columns, how **KMS** and **Secrets Manager** protect keys/passwords, and how **Glue Data Quality** catches bad data before starting team project QA.

* **[Week 11: Team Project (Member 5) — Chaos Testing, Reconciliation & QuickSight BI](1.11-week11/)**
  * Implemented the QA, Chaos Testing, and BI module for **GHN Logistics Analytics Platform**: 10,000-order event simulator, 69/69 automated test suite, 6 Chaos Tests (TC-01 → TC-06), 3-layer reconciliation, and a 7-KPI **Amazon QuickSight** dashboard.

* **[Week 12: Cost & Speed Review, Report Finalization & Billing Cleanup](1.12-week12/)**
  * Reviewed AWS cost/speed best practices, practiced **DEA-C01** sample questions, finalized the bilingual Hugo Internship Report (Workshop, Self-Assessment, Feedback), and verified 0 USD AWS billing.
