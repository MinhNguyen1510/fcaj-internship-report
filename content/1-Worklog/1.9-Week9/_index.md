---
title: "Week 9 Worklog"
date: 2026-11-28
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Summary

This week focused on **managing AWS resources with code** and **monitoring errors**. Instead of complex CI/CD setups, I learned the basics of **Terraform** (to create and delete AWS resources cleanly), simple Python testing with `pytest`, and checking pipeline logs/alerts with **CloudWatch**.

---

### What I Learned & Practiced (Tue – Thu – Fri)

| Day | Topic | What I Learned | Hands-on Practice |
| :---: | :--- | :--- | :--- |
| **Tue (24/11)** | **Creating AWS Resources with Terraform** | • **Why Terraform:** Clicking in the AWS Console is slow and easy to forget when cleaning up. Writing resource definitions in Terraform lets you build an S3 bucket, IAM Role, and Glue Job with `terraform apply` and delete everything cleanly with `terraform destroy`. | • Wrote a simple Terraform script creating an S3 bucket, IAM Role, and Glue database, then cleaned it up with `terraform destroy`.<br>• [Terraform AWS Provider Docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) |
| **Thu (26/11)** | **Simple Automated Tests (`pytest`)** | • **Why test Python data code:** Catching bugs (like missing columns or duplicate rows) on your laptop in seconds saves time and money compared to failing in the cloud. | • Split a data-cleaning function out of the Glue script and wrote 3–4 simple `pytest` unit tests.<br>• [pytest Documentation](https://docs.pytest.org/) |
| **Fri (27/11)<br>*(Office)*** | **Checking Logs & Alerts (CloudWatch)** | • **CloudWatch Logs & Alarms:** Central place where Lambda, Glue, and Step Functions write their logs. You can set an Alarm to email you via SNS whenever a job fails.<br>• **CloudTrail:** Security log recording *who* changed or deleted an AWS resource. | • Viewed Glue/Lambda logs in CloudWatch and set up a basic failure alert to SNS.<br>• [Amazon CloudWatch Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |

---

### Key Takeaways

1. **Terraform** makes creating and deleting AWS test environments fast and repeatable (`terraform apply` / `terraform destroy`).
2. Writing a few **`pytest` tests** catches common Python data bugs before running on AWS.
3. **CloudWatch Logs & Alarms** let you spot and fix failed jobs right away.
