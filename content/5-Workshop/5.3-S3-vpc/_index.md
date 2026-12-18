---
title: "Real-Time Ingestion & Serving Layer"
date: 2026-11-15
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

This section covers the first half of the data pipeline (**Ingestion** and **Real-Time Serving**), responsible for receiving GHN delivery webhooks, preserving raw payloads, guaranteeing per-order ordering via **SQS FIFO**, and maintaining up-to-date order states in **Amazon DynamoDB**.

1. [5.3.1 Webhook Receiver, S3 Raw & SQS FIFO](5.3.1-create-gwe/)
2. [5.3.2 Lambda Processor & Two-Level State Machine](5.3.2-test-gwe/)
