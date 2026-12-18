---
title: "Week 10 Worklog"
date: 2026-12-05
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Summary

This week focused on **keeping data secure and clean**. I learned the essentials of **AWS Lake Formation** (hiding sensitive columns), **KMS & Secrets Manager** (encryption and password safety), and **AWS Glue Data Quality** (catching bad data automatically).

---

### What I Learned & Practiced (Tue – Wed – Fri)

| Day | Topic | What I Learned | Hands-on Practice |
| :---: | :--- | :--- | :--- |
| **Tue (01/12)** | **Hiding Sensitive Columns (Lake Formation)** | • **Why S3 permissions aren't enough:** S3 alone can only block whole folders—it cannot hide just the `phone_number` column inside a table.<br>• **AWS Lake Formation:** Lets you grant table and **column-level** permissions so analysts only see non-sensitive columns in Athena. | • Set up Lake Formation on a test table so `DataAnalyst` sees public columns while `DataEngineer` sees all columns.<br>• [AWS Lake Formation Guide](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html) |
| **Wed (02/12)<br>*(Office)*** | **Encryption & Password Safety (KMS & Secrets Manager)** | • **AWS KMS:** Manages encryption keys so stored data stays scrambled and protected.<br>• **Secrets Manager:** Stores database passwords safely so they never sit in Python scripts.<br>• **Masking Personal Info:** Hashing or masking emails/phones during ETL before saving to Silver/Gold. | • Stored a mock DB password in Secrets Manager, read it from Python, and added a simple masking step for email/phone columns.<br>• [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| **Fri (04/12)<br>*(Office)*** | **Catching Bad Data (Glue Data Quality) & Cleanup** | • **Glue Data Quality:** Lets you write simple checks (e.g., `order_id` is never empty, `amount >= 0`). If bad data arrives, the job flags or stops it before reaching Gold tables.<br>• **Cleanup:** Deleted test Secrets Manager entries and scheduled deletion for any test KMS key. | • Added a basic Glue Data Quality check on a sample table, tested a negative-amount row, and cleaned up test security resources.<br>• [AWS Glue Data Quality Guide](https://docs.aws.amazon.com/glue/latest/dg/glue-data-quality.html) |

---

### Key Takeaways

1. **AWS Lake Formation** lets you hide sensitive columns from specific user roles in Athena.
2. Keep passwords in **Secrets Manager** (never in code) and mask personal data early in ETL.
3. **AWS Glue Data Quality** acts as an automatic check so bad records do not break dashboards.
