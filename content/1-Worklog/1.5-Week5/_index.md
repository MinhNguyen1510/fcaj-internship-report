---
title: "Week 5 Worklog"
date: 2026-10-31
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Summary

This week focused on **real-time streaming data** using **Amazon Kinesis Data Streams** and **Amazon Data Firehose**. Instead of heavy cluster tools like Kafka or Flink, I kept the focus on how AWS collects live events and saves them directly into S3 as Parquet files.

---

### What I Learned & Practiced (Tue – Thu – Fri)

| Day | Topic | What I Learned | Hands-on Practice |
| :---: | :--- | :--- | :--- |
| **Tue (27/10)** | **Kinesis Data Streams Basics** | • **What Kinesis does:** Receives live events every second (like website clicks or orders) and holds them temporarily.<br>• **Shards & Partition Keys:** Streams are split into lanes (**Shards**). A good **Partition Key** spreads events evenly across lanes so no single lane gets overloaded. | • Created a Kinesis Data Stream and wrote a short Python script sending simulated JSON click/order events.<br>• [Amazon Kinesis Data Streams Guide](https://docs.aws.amazon.com/streams/latest/dev/introduction.html) |
| **Thu (29/10)** | **Saving Streams to S3 (Amazon Data Firehose)** | • **Zero-Code Delivery:** **Data Firehose** collects incoming events from Kinesis (buffering every 60 seconds or a few MB) and writes them straight into S3.<br>• **Built-in Parquet Conversion:** Firehose can automatically convert JSON into **Parquet** and sort files into date folders on the way in. | • Connected Kinesis Data Streams → **Amazon Data Firehose** → S3 with automatic Parquet conversion.<br>• [Amazon Data Firehose Guide](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html) |
| **Fri (30/10)<br>*(Office)*** | **Querying Live Data in Athena & Cleanup** | • **Near Real-Time SQL:** Once Firehose lands Parquet files in S3, Athena can query them right away.<br>• **Kinesis vs Kafka (MSK) Overview:** Briefly noted that **MSK** is for teams already using Apache Kafka, while Kinesis + Firehose is much simpler on AWS.<br>• **Cleanup:** Deleted Kinesis and Firehose immediately so idle shards would not bill overnight. | • Queried the newly arrived Parquet files in Athena, then deleted the Kinesis stream and Firehose.<br>• [AWS Streaming Data Overview](https://aws.amazon.com/streaming-data/) |

---

### Key Takeaways

1. **Kinesis Data Streams + Data Firehose** is the easiest way on AWS to collect live events and save them into S3 as ready-to-query Parquet files.
2. Spreading events evenly with a good **Partition Key** prevents shard bottlenecks.
3. Always delete test Kinesis streams right after practice so hourly shard fees do not accumulate.
