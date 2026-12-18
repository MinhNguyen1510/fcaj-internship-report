---
title: "Week 11 Worklog"
date: 2026-12-12
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Summary

This week focused on implementing my **Member 5 (QA, Chaos Testing & BI)** responsibilities for the **GHN Logistics Analytics Platform** team project: building the 10,000-order event simulator, running the 69/69 automated test suite and 6 Chaos Test scenarios (TC-01 → TC-06), verifying 3-layer reconciliation, and designing the **Amazon QuickSight** dashboard with **7 core KPIs**.

---

### What I Built & Verified (Tue – Thu – Sat)

| Day | Milestone | What Was Built | Hands-on Practice & References |
| :---: | :--- | :--- | :--- |
| **Tue (08/12)** | **10,000-Order Simulator & 69/69 Test Suite** | • Built an event simulator generating **10,000 orders (~53,326 webhook events)** with HMAC signing, **500 clock-skew orders**, and **>500 out-of-order events** to stress-test the pipeline.<br>• Ran and verified the automated unit test suite passing **69/69 test cases**. | • Generated the 10k-order dataset and verified all 69/69 unit tests pass cleanly.<br>• [AWS HMAC / API Security Concepts](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-control-access-to-api.html) |
| **Thu (10/12)** | **6 Chaos Tests (TC-01 → TC-06) & 3-Layer Reconciliation** | • Executed **6 Chaos Test scenarios** verifying count & MD5 checksum match (**Drift = 0.00%**), 2nd-attempt delivery updates, rejection of late out-of-order events, idempotent Iceberg merges, fencing lease locking, and small-file compaction.<br>• Confirmed zero data loss across Source, DynamoDB, and Iceberg. | • Ran the full chaos test suite (6/6 passed) and 3-layer reconciliation against LocalStack, MinIO, and Trino.<br>• [Amazon DynamoDB Conditional Writes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html#WorkingWithItems.ConditionalUpdate) |
| **Sat (12/12)** | **Amazon QuickSight Dashboard (7 Core KPIs)** | • Designed the **GHN Logistics Operations & SLA Analytics** dashboard in **Amazon QuickSight** on the **3,901-order BI reporting dataset** covering **7 zero-PII KPIs** (Total Orders, FADR %, Return Rate %, Avg Lead Time, SLA Compliance %, Route Heatmap, and Merchant Shop Leaderboard).<br>• Verified 0 PII exposure across all BI queries. | • Exported the verified QuickSight dashboard PDF and confirmed 0 PII leaks across masked views and Gold tables.<br>• [Amazon QuickSight User Guide](https://docs.aws.amazon.com/quicksight/latest/user/welcome.html) |

---

### Key Outcomes

1. **Verified Pipeline Resilience:** Proved the system handles 10,000-order loads, clock skew, and out-of-order events with **0.00% drift** across DynamoDB and Apache Iceberg.
2. **Zero-PII BI Analytics:** Delivered an executive **Amazon QuickSight** dashboard tracking **7 core KPIs** strictly from Gold tables and masked views.
