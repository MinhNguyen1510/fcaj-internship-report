---
title: "Week 1 Worklog"
date: 2026-10-03
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Summary

This week focused on the essential first steps before working with AWS data services: securing the account, setting a budget alert, managing permissions with **IAM**, and understanding the basics of a private cloud network (**VPC**).

---

### What I Learned & Practiced (Thu – Fri – Sat)

| Day | Topic | What I Learned | Hands-on Practice |
| :---: | :--- | :--- | :--- |
| **Thu (01/10)** | **AWS Basics, MFA & Cost Alerts** | • **Regions & Availability Zones:** AWS groups data centers into Regions around the world so services stay reliable.<br>• **Shared Responsibility:** AWS secures the cloud hardware; we secure our own accounts, data, and settings.<br>• **Cost Control:** Always lock the Root account with MFA and set **AWS Budgets** alerts on Day 1. | • Enabled MFA on Root, created an Admin user, and set a 5 USD monthly budget alert.<br>• [AWS Budgets Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| **Fri (02/10)** | **Permissions with IAM & AWS CLI** | • **IAM Users vs Roles:** Users are for people; **Roles** are temporary badges worn by AWS services (like Glue or Lambda) so passwords never live in code.<br>• **Least Privilege:** Grant only the exact permissions needed.<br>• **AWS CLI & `boto3`:** Installing AWS CLI v2 and Python `boto3` to interact with AWS from the terminal. | • Wrote a simple IAM Policy for one S3 folder, attached it to a Role, and tested `aws sts get-caller-identity`.<br>• [AWS IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) |
| **Sat (03/10)** | **Private Network Basics (VPC & S3 Endpoint)** | • **Public vs Private Subnets:** Public subnets reach the internet; Private subnets stay hidden (where databases and data workers should run).<br>• **S3 Gateway Endpoint:** A free internal shortcut inside AWS so private data jobs reach S3 without paying NAT Gateway fees. | • Built a basic VPC with Public/Private Subnets and attached an **S3 Gateway Endpoint**.<br>• [VPC Endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) |

---

### Key Takeaways

1. Enable **MFA** and **AWS Budgets** alerts before creating any AWS resources.
2. Use **IAM Roles** with minimum permissions instead of saving access keys in scripts.
3. Adding an **S3 Gateway Endpoint** keeps S3 data transfers private and free.
