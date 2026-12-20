---
title: "Blogs Posted"
date: 2026-12-16
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section features technical engineering articles published on the **[AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)** community during the First Cloud AI Journey internship program.

These articles focus on modern Cloud Data Engineering practices—decoupling event-driven pipelines with Amazon SQS and optimizing Extract, Transform, and Load (ETL) workflows with AWS Glue and AWS Lambda:

---

### [Blog 1: Amazon SQS - Why You Shouldn't Let S3 Invoke Lambda Directly in Every Case](3.4-Blog4/)
* **Author:** Nguyen Vu Minh (HelloWorld Group)
* **Publication Date:** 16/12/2026
* **Community Post:** [AWS Study Group Article](https://www.facebook.com/share/p/1CbcqNqv67/)
* **Abstract:** Practical breakdown of placing **Amazon SQS** between Amazon S3 and AWS Lambda for decoupling, burst buffering, Visibility Timeout tuning (6x Lambda timeout), handling at-least-once duplicate messages, and isolating failures with Dead-Letter Queues.

---

### [Blog 2: AWS Glue - ETL for Beginners](3.1-Blog1/)
* **Author:** Nguyen Dinh Tan Loc (HelloWorld Group)
* **Publication Date:** 20/10/2026
* **Community Post:** [AWS Study Group Article](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2310454073052885/)
* **Abstract:** Comprehensive introduction to AWS Glue and its role in modern Lakehouse architectures. Step-by-step guidance on authoring serverless PySpark ETL jobs to clean and transform datasets on Amazon S3.

---

### [Blog 3: AWS Glue vs AWS Lambda - Which One Fits Your ETL Workload?](3.2-Blog2/)
* **Author:** Nguyen Dinh Tan Loc (HelloWorld Group)
* **Publication Date:** 28/10/2026
* **Community Post:** [AWS Study Group Article](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2319155848849374/)
* **Abstract:** Deep architectural comparison between AWS Glue and AWS Lambda. Outlines a decision framework evaluating execution timeouts, payload volumes, distributed compute requirements, and operational cost models.

---

### [Blog 4: AWS Glue Bookmarks - Incremental Data Processing with Zero Extra Cost](3.3-Blog3/)
* **Author:** Nguyen Dinh Tan Loc (HelloWorld Group)
* **Publication Date:** 03/11/2026
* **Community Post:** [AWS Study Group Article](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2325017111596581/)
* **Abstract:** Technical breakdown of AWS Glue Job Bookmarks for state tracking and automated incremental data loading, significantly reducing DPU runtime fees and preventing record duplication.
