# Real-Time Streaming Pipeline — E-Commerce Fraud Detection

**Apache Kafka · Apache Flink · PySpark Streaming · Redis · Delta Lake · Azure Databricks · Terraform**

A real-time event streaming system detecting fraudulent e-commerce transactions at sub-second latency using Kafka, Flink, and a dual-sink architecture for both instant scoring and historical analysis.

---

## Overview

This pipeline simulates high-throughput e-commerce checkout events (15,000/sec peak) via Python generators, processes them through Apache Flink with rolling window aggregations, and routes results to both Redis (fast fraud scoring) and Delta Lake (batch analysis and model retraining). PySpark Structured Streaming on Azure Databricks enriches the stream with customer behavioral context to reduce false positives.

---

## Architecture

```
Python Event Generators (15,000 events/sec)
        |
        v
  Apache Kafka (5 Topics)
        |
        v
  Apache Flink (10-sec Rolling Window Aggregations)
        |
   _____|_____
  |           |
  v           v
Redis       Delta Lake on Azure ADLS Gen2
(Real-time  (Batch Historical Analysis
 Fraud       + Model Retraining)
 Scoring)
        |
        v
  PySpark Structured Streaming
  (Customer History Enrichment)
```

---

## Key Features

- **High-Throughput Kafka Ingestion** — Apache Kafka with 5 topics handling 15,000 events/sec peak from Python-based e-commerce transaction simulators
- - **Real-Time Anomaly Detection** — Apache Flink stream processing with 10-second rolling window aggregations detects anomalous transaction patterns at sub-second end-to-end latency
  - - **Dual-Sink Architecture** — Real-time aggregations to Redis for fast fraud scoring lookups; raw streams to Delta Lake on Azure ADLS Gen2 for batch historical analysis and model retraining
    - - **Behavioral Enrichment** — PySpark Structured Streaming joins live transactions against customer history dimensions on Azure Databricks, reducing false-positive fraud alerts
      - - **Infrastructure as Code** — Full infrastructure deployed via Terraform with GitHub Actions automated validation; zero manual cloud configuration across environments
       
        - ---

        ## Tech Stack

        | Category | Technology |
        |---|---|
        | Message Queue | Apache Kafka (5 topics) |
        | Stream Processing | Apache Flink |
        | Batch/Stream | PySpark Structured Streaming |
        | Real-Time Store | Redis |
        | Lakehouse Storage | Delta Lake on Azure ADLS Gen2 |
        | Processing Cluster | Azure Databricks |
        | IaC / CI/CD | Terraform, GitHub Actions |

        ---

        ## Results

        - Sub-second end-to-end latency at 15,000 events/sec peak throughput
        - - Reduced false-positive fraud alerts via PySpark behavioral context enrichment
          - - Dual-sink design enables both real-time scoring and long-term model retraining
            - - Zero manual cloud configuration — fully automated via Terraform + GitHub Actions CI/CD
              - 
