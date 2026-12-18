---
title: "Workshop Overview & Architecture"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### 1. System Architecture

The **GHN Logistics Analytics Platform** follows a **Webhook-first, SQS FIFO, and Serverless Apache Iceberg** design on Amazon Athena Engine v3 (and Trino locally). Every record has a clear path from ingestion to analytics with **zero silent drops**.

```mermaid
flowchart LR
  WH[GHN Webhook] --> APIGW[API Gateway / Local Receiver]
  APIGW --> RECV[Webhook Handler]
  RECV --> RAW[(S3 Raw)]
  RECV --> WATCH[(DynamoDB Watchlist)]
  RECV --> FIFO[("SQS FIFO")]
  FIFO --> PROC[Lambda Processor]
  PROC --> DDB[(DynamoDB Orders)]
  PROC --> DLQ[SQS DLQ]
  PROC --> BRZ[(Bronze JSON + Iceberg)]
  BRZ --> STG[(Iceberg Staging)]
  STG --> SIL[(Iceberg Silver)]
  SIL --> GOLD[(Iceberg Gold KPIs)]
  GOLD --> QS[Athena / QuickSight]
```

---

### 2. Storage Layers & Source of Truth

| Layer | Storage | Role | Retention |
|---|---|---|---|
| **Raw** | S3 Raw Bucket | Immutable backup of webhook payloads, reconciliation, and DLQ quarantine | 30d Hot → Glacier → expire 365d |
| **Bronze** | S3 / MinIO Warehouse + Iceberg Events | Immutable event index with raw URI and SHA-256 checksum | 90 days |
| **Quarantine** | Iceberg Quarantine Table | Isolates invalid types, out-of-range values, or invalid statuses | 30 days (auto-cleaned 02:00 ICT) |
| **Staging** | Iceberg Normalized Orders | Flattened 28-column normalized input for SQL MERGE | 7 days (auto-cleaned 02:00 ICT) |
| **Silver** | Iceberg Order Events & Orders (+ Masked View) | Append-only event history and current order state | Unlimited (compacted daily) |
| **Dimensions** | Iceberg Dimension Tables (Shops, Provinces, Services) | Multi-shop, North–Central–South province, and SLA reference data | Idempotent sync |
| **Gold** | Iceberg KPI Tables (Delivery, Shop Daily, Route) | Daily, shop, and route KPIs & SLA compliance (0 PII) | Unlimited (compacted daily) |
| **Serving** | Amazon DynamoDB Orders Table | Sub-15ms single-order lookup by order code | Unlimited |

---

### 3. AWS CDK Stack Dependency Graph

The infrastructure is organized into 5 Python AWS CDK stacks without provisioning a VPC or NAT Gateway by default (pure serverless), keeping estimated monthly cost around **~$40/month**:

```text
BaseStack (S3 Raw/Curated/AthenaResults, KMS CMK, DynamoDB Orders & Watchlist)
├── IngestionStack   (API Gateway, WebhookReceiver, SQS FIFO + DLQ, Reconciler, MasterData, Secrets)
├── ProcessingStack  (Processor Lambda, Processing DLQ, SQS Event Source Mapping)
├── AnalyticsStack   (Glue Data Catalog, Athena v3 Workgroup)
└── MonitoringStack  (CloudWatch Dashboard, 8 Alarms, SNS Alerts, Monthly Budget)
```

---

### 4. Team Module Ownership (5 Members)

| Module | Owner | Scope |
|---|---|---|
| **1. Ingestion, Webhook & Reconciliation** | Member 1 | API Gateway/Local Receiver, S3 Raw, Watchlist, Reconciler with Fencing Lease |
| **2. Real-Time Serving & State Machine** | Member 2 | SQS FIFO Consumer, Lambda Processor, DynamoDB Two-Level State Machine |
| **3. Data Lakehouse & Apache Iceberg** | Member 3 | Bronze → Staging → Silver → Gold SQL MERGE, Step Functions Curation & Maintenance |
| **4. Data Security & Compliance** | Member 4 | KMS CMK, PII masking view, static PII scanning, order redaction (Law 91/2025/QH15) |
| **5. QA, Chaos Testing & BI Analytics** | Member 5 | 10k Chaos Simulator, 6 Chaos Tests (TC-01 → TC-06), 3-Layer Reconciliation, 7 QuickSight KPIs |
