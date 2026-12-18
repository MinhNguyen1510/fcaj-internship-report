---
title: "Week 4 Worklog"
date: 2026-10-24
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Summary

This week focused on **bringing data into AWS automatically**. I learned how **Lambda + SQS** process new S3 files automatically without losing broken files, and how **AWS DMS** copies database changes into S3.

---

### What I Learned & Practiced (Tue – Wed – Fri)

| Day | Topic | What I Learned | Hands-on Practice |
| :---: | :--- | :--- | :--- |
| **Tue (20/10)** | **Auto-Processing New Files (Lambda + EventBridge)** | • **AWS Lambda:** Runs short Python code (up to 15 mins) only when triggered—no idle server cost.<br>• **Event-Driven Trigger:** Whenever a new file lands in `bronze/incoming/`, S3/EventBridge triggers Lambda automatically to validate and move clean data to `silver/`. | • Built an S3 → EventBridge → Lambda flow that validates incoming JSON files and saves clean output.<br>• [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| **Wed (21/10)<br>*(Office)*** | **Handling Bad Files (SQS & Dead-Letter Queue)** | • **SQS Queue:** Acts as a waiting line so spikes of incoming files do not overwhelm Lambda.<br>• **Dead-Letter Queue (DLQ):** A separate error-handling queue where broken files go after failing retries, so they never block healthy files. | • Connected an SQS queue + DLQ in front of Lambda and sent a malformed JSON file to verify it landed in the DLQ.<br>• [Amazon SQS & DLQ Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| **Fri (23/10)<br>*(Office)*** | **Database Sync Basics (AWS DMS) & Cleanup** | • **What DMS does:** Copies tables and ongoing changes (`INSERT`, `UPDATE`, `DELETE`) from a database (like PostgreSQL) into S3.<br>• **Awareness of Other Tools:** Briefly reviewed Transfer Family (SFTP) and AppFlow (SaaS apps).<br>• **Cleanup:** Deleted the test RDS and DMS instance right after testing. | • Tested a small RDS PostgreSQL → AWS DMS → S3 sync, merged changes into Iceberg, and deleted both RDS and DMS afterward.<br>• [AWS DMS User Guide](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html) |

---

### Key Takeaways

1. **Lambda + SQS + DLQ** is a simple, reliable pattern for processing incoming S3 files automatically.
2. **AWS DMS** copies database tables and live edits into S3 without writing custom extraction scripts.
3. Always delete test RDS and DMS instances immediately after finishing a lab.
