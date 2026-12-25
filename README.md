![Awesome Enterprise Messaging & Queuing Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Aweoome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/>
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Enterprise-Messaging-Queuing?style=flat-square&color=blue" alt="Last Commit"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Enterprise Messaging & Queuing

**A curated, SEO-friendly directory of top Enterprise Messaging, Distributed Event Streaming Logs, AMQP/MQTT Message Brokers, Cloud-Native Pub/Sub Systems, Zero-Copy IPC Queues, and Durable Task Workers.**

> **Last updated:** December 2026

This repository tracks leading **SaaS/commercial platforms** and **open-source GitHub projects** for **Enterprise Messaging & Queuing**. Modern distributed systems rely on these brokers, streaming logs, and task-queue engines to decouple microservices, absorb bursty traffic spikes, guarantee at-least-once or exactly-once message delivery, route topics across multi-region edge clusters, and power asynchronous background job processing.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [🤝 How to Contribute](#-how-to-contribute)

---

## 📊 Sector Overview & Market Dynamics

The global enterprise messaging and event streaming sector is a multi-billion-dollar backbone of modern cloud architecture, with the **Message Queue market** estimated at **~$6.8 billion** (growing at ~11.8% CAGR) and the **Event Stream Processing (ESP) market** valued at **~$1.78B–$1.91B** in 2026 (growing at 10.6%–16.4% CAGR). At the commercial provider level, the market is **moderately concentrated**—dominated by cloud hyperscalers (AWS, Azure, GCP, OCI) and consolidated enterprise leaders like Confluent (acquired by IBM)—while remaining **technologically fragmented** at the open-source ecosystem layer across Kafka, RabbitMQ, NATS, Pulsar, and specialized task queues.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Revenue / Valuation, descending).*

| Product | Description | Company Size (Revenue / Valuation) | Pricing (Starting Tier) | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon SQS, SNS & EventBridge](https://amazon.com)** | Serverless AWS messaging trio uniting durable standard/FIFO queues (SQS), high-fanout pub/sub notifications (SNS), and schema-validated event buses (EventBridge). | **>$2T Market Cap** (~$638B+ annual revenue, Amazon/AWS) | SQS: **$0.40/1M** Standard (**$0.50/1M** FIFO); SNS: **$0.50/1M** publishes; EventBridge: **$1.00/1M** custom events | **Free forever**: SQS **1M requests/mo**; SNS **1M publishes**, **100K HTTP/S**, **1K email**, **1M mobile push/mo**; EventBridge Scheduler **14M invocations/mo** |
| **[Amazon MQ (Managed ActiveMQ & RabbitMQ)](https://amazon.com)** | Managed message broker service for Apache ActiveMQ and RabbitMQ simplifying migration of legacy enterprise JMS, AMQP, STOMP, and OpenWire workloads. | **>$2T Market Cap** (~$638B+ annual revenue, Amazon/AWS) | Pay-as-you-go hourly broker instance + GB-month storage (no minimum fee) | **750 hours/mo** of `mq.t3.micro` + **5 GB EFS** (ActiveMQ) or **20 GB EBS** (RabbitMQ) under AWS Free Tier (12-mo / intro credit terms) |
| **[Microsoft Azure Service Bus & Event Hubs](https://microsoft.com)** | Enterprise cloud messaging broker supporting AMQP 1.0 queues, pub/sub topics, sessions, dead-lettering, and Kafka-compatible Event Hubs telemetry ingestion. | **>$3T Market Cap** (~$260B+ annual revenue, Microsoft) | Event Hubs Basic: **$0.015/TU/hr** (~**$10.95/mo**) + **$0.028/1M** ingress events; Standard: **$0.03/TU/hr** (~**$21.90/mo**) | No permanent free tier for Event Hubs; new Azure accounts include **$200 credit for 30 days** (Service Bus Standard base unit in select Azure free allowances) |
| **[Google Cloud Pub/Sub](https://google.com)** | Globally distributed, serverless asynchronous messaging service engineered for at-least-once/exactly-once event ingestion and real-time BigQuery/Dataflow streaming. | **>$2T Market Cap** (~$350B+ annual revenue, Alphabet/Google) | **$40 per TiB** (~**$0.039/GiB**) for message delivery throughput | **Free forever**: first **10 GiB/mo** of message delivery throughput & **first 24 hours** of message storage |
| **[Oracle Cloud Infrastructure (OCI) Streaming & Queue](https://oracle.com)** | Fully managed, Kafka-compatible real-time event streaming and durable message queuing service integrated with OCI GoldenGate, Functions, and Autonomous Database. | **~$450B+ Market Cap** (~$57B+ annual revenue, Oracle) | Pay-as-you-go: billed per GB/hour storage & GB PUT/GET data transfer (starts at 50 partitions, 1 MB/s write, 2 MB/s read) | **30-day free trial** with **$300 in credits** (OCI Streaming is not included in Always Free) |
| **[Confluent Cloud](https://confluent.io)** | Cloud-native, fully managed Apache Kafka platform powered by the Kora engine featuring Freight/Enterprise clusters, Schema Registry, Tableflow, and managed Flink. | **$11B Valuation** (acquired by IBM; $1.17B FY25 revenue) | Consumption-based (CKUs/eCKUs billed hourly); Developer Support starts at **$29/mo** (or 5% of monthly usage) | **30-day free trial** with **$400 in free credits** (no upfront payment required) |
| **[Redpanda Cloud](https://redpanda.com)** | Kafka-API-compatible streaming data platform written in C++ delivering tiered object storage, ultra-low tail latency, and zero-JVM overhead across cloud and BYOC. | **$1B Valuation** (~$26M–$30M est. ARR) | Serverless: **$0 base/cluster fee**, pay-as-you-go per GB written/read, stored, and active partitions | No permanent free-forever managed tier; **30-day trial** for Enterprise features (self-hosted Community Edition free up to **50 CPU cores / 3 nodes**) |
| **[Solace PubSub+](https://solace.com)** | Enterprise event broker and event mesh platform supporting dynamic topic routing across AMQP, JMS, MQTT, REST, and WebSockets for hybrid cloud and IoT. | **~$350M–$1B Est. Valuation** (~$100M ARR) | Custom quote for managed HA cloud tiers (Foundation, Accelerate, Scale) | **30-day free trial** of PubSub+ Cloud (self-hosted PubSub+ Software Free Standard Edition is **free forever**) |
| **[Synadia Cloud (Managed NATS.io)](https://synadia.com)** | Globally distributed connectivity and messaging platform powered by NATS offering multi-cloud superclusters, edge leaf nodes, JetStream persistence, and KV/Object stores. | **~$100M–$250M Est. Valuation** (~$5M–$10M est. revenue) | Starter: **$49/mo** (3 accounts, 100 connections, 100 GiB data); Pro: **$199/mo** | **Free forever** (Personal Plan): **2 accounts**, **10 connections**, **2 leaf nodes**, **10 GiB** network data, **5 GiB** storage, **10 streams** |
| **[CloudAMQP (Managed RabbitMQ & LavinMQ)](https://cloudamqp.com)** | Leading managed message-broker-as-a-service hosting dedicated RabbitMQ and high-throughput LavinMQ clusters across AWS, GCP, Azure, and DigitalOcean. | **~$10M–$25M Est. Revenue** (bootstrapped, 31m AB) | Starts at **$0/mo** (Little Lemur shared plan) | **Free forever** (Little Lemur / Loyal Lemming): up to **2M messages/mo** and **40 concurrent connections** |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[Apache Kafka (`apache/kafka`)](https://github.com/apache/kafka)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  Flagship open-source distributed event streaming platform powering high-throughput, fault-tolerant publish-subscribe commit logs, Kafka Connect integrations, and KRaft consensus without ZooKeeper.

- **[Celery (`celery/celery`)](https://github.com/celery/celery)** [![GitHub_Stars](https://img.shields.io/github/stars/celery/celery?style=social&color=white)](https://github.com/celery/celery/stargazers)  
  Ubiquitous Python distributed task queue and asynchronous job worker system supporting RabbitMQ, Redis/Valkey, scheduling, retries, and workflows.

- **[NATS (`nats-io/nats-server`)](https://github.com/nats-io/nats-server)** [![GitHub_Stars](https://img.shields.io/github/stars/nats-io/nats-server?style=social&color=white)](https://github.com/nats-io/nats-server/stargazers)  
  Ultra-fast, lightweight, single-binary open-source distributed messaging system written in Go supporting Core NATS pub/sub, request-reply, JetStream at-least-once/exactly-once streaming, and edge leaf nodes.

- **[EMQX (`emqx/emqx`)](https://github.com/emqx/emqx)** [![GitHub_Stars](https://img.shields.io/github/stars/emqx/emqx?style=social&color=white)](https://github.com/emqx/emqx/stargazers)  
  Massively scalable, cloud-native distributed MQTT 5.0 & 3.1.1 broker for IoT, connected vehicles, and real-time edge-to-cloud messaging.

- **[Apache Pulsar (`apache/pulsar`)](https://github.com/apache/pulsar)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/pulsar?style=social&color=white)](https://github.com/apache/pulsar/stargazers)  
  Cloud-native distributed messaging and streaming platform with compute-storage separation (Apache BookKeeper), multi-tenancy, and geo-replication.

- **[Temporal (`temporalio/temporal`)](https://github.com/temporalio/temporal)** [![GitHub_Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers)  
  Mission-critical open-source durable execution and task-queue engine guaranteeing fault-tolerant, stateful workflow orchestration across distributed microservices.

- **[RabbitMQ (`rabbitmq/rabbitmq-server`)](https://github.com/rabbitmq/rabbitmq-server)** [![GitHub_Stars](https://img.shields.io/github/stars/rabbitmq/rabbitmq-server?style=social&color=white)](https://github.com/rabbitmq/rabbitmq-server/stargazers)  
  Industry-standard, battle-tested open-source multi-protocol message broker written in Erlang/OTP supporting AMQP 0-9-1, AMQP 1.0, MQTT, STOMP, Raft-replicated Quorum Queues, and Streams.

- **[Redpanda (`redpanda-data/redpanda`)](https://github.com/redpanda-data/redpanda)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/redpanda?style=social&color=white)](https://github.com/redpanda-data/redpanda/stargazers)  
  Kafka-API-compatible streaming data platform written in C++ using Seastar thread-per-core architecture for ultra-low tail latency and zero JVM overhead.

- **[ZeroMQ (`zeromq/libzmq`)](https://github.com/zeromq/libzmq)** [![GitHub_Stars](https://img.shields.io/github/stars/zeromq/libzmq?style=social&color=white)](https://github.com/zeromq/libzmq/stargazers)  
  Ultra-low-latency, brokerless open-source asynchronous messaging library providing high-speed socket patterns (Pub/Sub, Push/Pull, Router/Dealer) over TCP, IPC, and in-process transports.

- **[KEDA (`kedacore/keda`)](https://github.com/kedacore/keda)** [![GitHub_Stars](https://img.shields.io/github/stars/kedacore/keda?style=social&color=white)](https://github.com/kedacore/keda/stargazers)  
  CNCF graduated event-driven autoscaler dynamically scaling Kubernetes consumer pods from `0 -> N` based on Kafka consumer lag, RabbitMQ queue depth, NATS JetStream, or SQS metrics.

- **[Redpanda Connect (`redpanda-data/connect`)](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  Fast, single-binary open-source stream processor and message bridge written in Go routing and transforming payloads seamlessly between Kafka, NATS, RabbitMQ, SQS, S3, and HTTP.

- **[Aeron (`real-logic/aeron`)](https://github.com/real-logic/aeron)** [![GitHub_Stars](https://img.shields.io/github/stars/real-logic/aeron?style=social&color=white)](https://github.com/real-logic/aeron/stargazers)  
  Financial-grade, ultra-low-latency open-source reliable UDP unicast, UDP multicast, and IPC message transport engineered in Java and C++ for sub-microsecond capital markets and gaming pipelines.

- **[BullMQ (`taskforcesh/bullmq`)](https://github.com/taskforcesh/bullmq)** [![GitHub_Stars](https://img.shields.io/github/stars/taskforcesh/bullmq?style=social&color=white)](https://github.com/taskforcesh/bullmq/stargazers)  
  High-performance Node.js/TypeScript distributed background job and task queue backed by Redis/Valkey featuring delayed jobs, rate-limited workers, parent-child flows, and retries.

- **[Strimzi (`strimzi/strimzi-kafka-operator`)](https://github.com/strimzi/strimzi-kafka-operator)** [![GitHub_Stars](https://img.shields.io/github/stars/strimzi/strimzi-kafka-operator?style=social&color=white)](https://github.com/strimzi/strimzi-kafka-operator/stargazers)  
  CNCF open-source Kubernetes Operator automating the deployment, rolling upgrades, TLS certificate management, Cruise Control rebalancing, and MirrorMaker2 replication of Apache Kafka.

- **[River (`riverqueue/river`)](https://github.com/riverqueue/river)** [![GitHub_Stars](https://img.shields.io/github/stars/riverqueue/river?style=social&color=white)](https://github.com/riverqueue/river/stargazers)  
  Modern open-source transactional job queue built in Go directly on PostgreSQL (`SKIP LOCKED` and `LISTEN/NOTIFY`) enabling atomic enqueueing inside existing database transactions.

- **[Apache Iggy (`apache/iggy`)](https://github.com/apache/iggy)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iggy?style=social&color=white)](https://github.com/apache/iggy/stargazers)  
  Persistent, high-throughput message streaming platform written in Rust supporting QUIC, TCP, and HTTP transports with zero-copy serialization.

- **[Apache ActiveMQ Artemis (`apache/activemq-artemis`)](https://github.com/apache/activemq-artemis)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/activemq-artemis?style=social&color=white)](https://github.com/apache/activemq-artemis/stargazers)  
  High-performance, non-blocking asynchronous messaging broker supporting JMS, AMQP 1.0, STOMP, MQTT, and OpenWire.

- **[Apicurio Registry (`Apicurio/apicurio-registry`)](https://github.com/Apicurio/apicurio-registry)** [![GitHub_Stars](https://img.shields.io/github/stars/Apicurio/apicurio-registry?style=social&color=white)](https://github.com/Apicurio/apicurio-registry/stargazers)  
  Leading open-source Schema Registry (Avro, Protobuf, JSON Schema, AsyncAPI) enforcing data contracts and backward/forward compatibility across event streams.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Messaging-Queuing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Messaging-Queuing&type=date&legend=top-left)

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update entries. Please keep descriptions factual, include official links, and follow the existing table/list formatting.

---

## 💖 Support

Thank you for visiting **Awesome Enterprise Messaging & Queuing**! If you found this curated list helpful, please consider:

- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team and community
- ☕ **[Buying me a coffee / Sponsoring on GitHub](https://github.com/sponsors/ishandutta2007)**
