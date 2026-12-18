---
title: "Week 8 Worklog"
date: 2026-11-21
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Summary

This week focused on **automating multi-step data pipelines** using **AWS Step Functions**. Instead of spending days setting up heavy Apache Airflow servers, I built a clean Step Functions workflow with automatic retries and alerts, and learned when teams choose Airflow/MWAA.

---

### What I Learned & Practiced (Tue – Thu – Sat)

| Day | Topic | What I Learned | Hands-on Practice |
| :---: | :--- | :--- | :--- |
| **Tue (17/11)** | **AWS Step Functions Basics** | • **What Step Functions does:** A visual flowchart that runs tasks in order—finish Glue Crawler, then run Glue ETL, then run an Athena check.<br>• **Direct Integrations:** Calls Glue, Athena, and SNS directly without writing extra Lambda wrapper code. | • Built a Step Functions workflow: Run Glue Crawler → Run Glue ETL Job → Run Athena validation query.<br>• [AWS Step Functions Guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) |
| **Thu (19/11)** | **Retries, Alerts & Scheduled Runs** | • **Handling Glitches:** Adding **Retry** rules (try again if a temporary error happens) and **Catch** rules (send an SNS email alert if it still fails).<br>• **Automatic Schedules:** Using **EventBridge** to run the pipeline automatically at a set time (e.g., daily at 2:00 AM). | • Added Retry + Catch → SNS email alerts, tested a simulated failure, and disabled the test schedule afterward.<br>• [Error Handling in Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html) |
| **Sat (21/11)** | **Apache Airflow & MWAA Overview** | • **What Airflow is:** A popular Python-based scheduler where pipelines are written as step-by-step graphs (DAGs) that never loop.<br>• **Step Functions vs Airflow (MWAA):** **Step Functions** is serverless and great for AWS-native pipelines; **Airflow/MWAA** is useful for complex Python workflows across many external tools (note: MWAA costs ~200–300 USD/month, so I only reviewed its concepts). | • Compared Step Functions vs Airflow/MWAA in a quick decision note and verified no scheduled triggers remained active.<br>• [AWS Data Orchestration Overview](https://aws.amazon.com/what-is/data-orchestration/) |

---

### Key Takeaways

1. **AWS Step Functions** is the fastest, lowest-cost way to automate Glue, Athena, and SNS workflows on AWS.
2. Always include **Retry** and **Catch** alert steps so temporary network blips recover automatically and real errors notify you.
3. Understand when to pick **Step Functions** (simple, serverless AWS) vs **Airflow/MWAA** (complex multi-tool Python workflows).
