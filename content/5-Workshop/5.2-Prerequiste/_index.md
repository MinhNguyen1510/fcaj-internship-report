---
title: "Prerequisites & Local Setup"
date: 2026-11-15
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### 1. Required Tools

Before running the workshop locally at **$0 cloud cost**, ensure you have:
* **Python 3.11+** (with virtual environment support)
* **Docker & Docker Compose** (runs LocalStack, MinIO, Iceberg REST Catalog, and Trino)
* **AWS CLI v2** and **AWS CDK CLI** *(only needed when deploying to an AWS account)*

---

### 2. Local Docker Stack

The local Docker setup spins up 4 services that mirror the AWS serverless architecture:
* **LocalStack (port 4566):** Emulates S3 Raw, DynamoDB, and SQS FIFO + DLQ.
* **MinIO (port 9000 / console 9001):** Stores Iceberg data files and Bronze JSON objects.
* **Iceberg REST Catalog (port 8181):** Manages local Apache Iceberg table metadata.
* **Trino (port 8080):** Executes SQL MERGE, table compaction, and BI KPI queries identically to Amazon Athena Engine v3.

---

### 3. Step-by-Step Environment Initialization

1. **Create and activate the Python virtual environment:**
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements-dev.txt
```

2. **Start containers and initialize local storage & tables:**
```bash
cp .env.example .env
docker compose up -d

python3 scripts/init_local_env.py
python3 scripts/init_lakehouse_local.py
python3 scripts/sync_dimensions.py --target local
python3 scripts/validate_local_env.py
```

3. **Run unit tests and linter (no Docker/AWS required):**
```bash
ruff check src cdk tests scripts
pytest -m "not integration and not e2e"
python3 run_tests.py
```
