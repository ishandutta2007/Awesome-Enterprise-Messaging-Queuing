# Awesome-Enterprise-Messaging-Queuing

## Top Enterprise Messaging & Queuing Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Distributed Event Streaming Logs, AMQP/MQTT Message Brokers, Cloud-Native Pub/Sub Systems, Zero-Copy IPC Queues, Task Workers & Schema Registries*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Messaging & Queuing**. These brokers, streaming logs, and task-queue engines decouple microservices, absorb bursty traffic spikes, guarantee at-least-once or exactly-once message delivery, route topics across multi-region edge clusters, and power asynchronous background job processing.



**Examples** include Oracle Cloud Infrastructure (OCI) Streaming & Queue, Confluent Cloud, RabbitMQ (CloudAMQP), Amazon SQS & EventBridge, Azure Service Bus, Google Cloud Pub/Sub, Redpanda Cloud, Solace PubSub+, Amazon MQ (ActiveMQ), and Synadia Cloud (NATS) (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-throughput event streaming logs (Apache Kafka, Redpanda, Apache Pulsar, Apache Iggy), classic & cloud-native message brokers (RabbitMQ, NATS, Apache ActiveMQ Artemis, EMQX), durable task & background job queues (Valkey/BullMQ, Celery, Temporal, River, Faktory), and schema registries — ideal for distributed systems engineers, backend architects, SREs, and event-driven platform teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Oracle Cloud Infrastructure (OCI) Streaming & Queue](https://oracle.com)** | Fully managed, Kafka-compatible real-time event streaming and durable message queuing service integrated with OCI GoldenGate, Functions, and Oracle Autonomous Database. | Pay-as-you-go: billed per GB/hour storage & GB PUT/GET data transfer (standard tenancy starts at 50 partitions, 1 MB/s write, 2 MB/s read) | **30-day free trial** with **$300 in credits** (OCI Streaming is not included in Always Free) |
| **[Confluent Cloud](https://confluent.io)** | Cloud-native, fully managed Apache Kafka platform powered by the Kora engine featuring Freight/Enterprise clusters, Schema Registry, Tableflow (Iceberg), and managed Apache Flink. | Consumption-based (CKUs/eCKUs billed hourly); Developer Support starts at **$29/mo** (or 5% of monthly usage) | **30-day free trial** with **$400 in free credits** (no upfront payment required) |
| **[CloudAMQP (Managed RabbitMQ & LavinMQ)](https://cloudamqp.com)** | Leading managed message-broker-as-a-service hosting dedicated RabbitMQ and high-throughput LavinMQ clusters across AWS, GCP, Azure, and DigitalOcean with automated upgrades and monitoring. | Starts at **$0/mo** (Little Lemur shared plan) | **Free forever** (Little Lemur / Loyal Lemming): up to **2M messages/mo** and **40 concurrent connections** |
| **[Amazon SQS, SNS & EventBridge](https://amazon.com)** | Serverless, infinitely scalable AWS messaging trio uniting durable standard/FIFO queues (SQS), high-fanout pub/sub notifications (SNS), and schema-validated event buses (EventBridge). | SQS: **$0.40/1M** Standard (**$0.50/1M** FIFO); SNS: **$0.50/1M** publishes; EventBridge: **$1.00/1M** custom events | **Free forever**: SQS **1M requests/mo**; SNS **1M publishes**, **100K HTTP/S**, **1K email**, **1M mobile push/mo**; EventBridge Scheduler **14M invocations/mo** & Schema Discovery **5M events/mo** |
| **[Microsoft Azure Service Bus & Event Hubs](https://microsoft.com)** | Enterprise cloud messaging broker supporting AMQP 1.0 queues, pub/sub topics, sessions, dead-lettering, and Kafka-compatible Event Hubs telemetry ingestion. | Event Hubs Basic: **$0.015/TU/hr** (~**$10.95/mo**) + **$0.028/1M** ingress events; Standard: **$0.03/TU/hr** (~**$21.90/mo**) | No permanent free tier for Event Hubs; new Azure accounts include **$200 credit for 30 days** (Service Bus Standard base unit included in select Azure free monthly allowances) |
| **[Google Cloud Pub/Sub](https://google.com)** | Globally distributed, serverless asynchronous messaging service engineered for at-least-once/exactly-once event ingestion, dead-letter topics, and real-time BigQuery/Dataflow streaming. | **$40 per TiB** (~**$0.039/GiB**) for message delivery throughput | **Free forever**: first **10 GiB/mo** of message delivery throughput & **first 24 hours** of message storage |
| **[Redpanda Cloud](https://redpanda.com)** | Kafka-API-compatible streaming data platform written in C++ delivering tiered object storage, ultra-low tail latency, and zero-JVM operational overhead across cloud and BYOC deployments. | Serverless: **$0 base/cluster fee**, pay-as-you-go per GB written/read, stored, and active partitions | No permanent free-forever managed tier; **30-day trial** for Enterprise features (self-hosted Community Edition is free up to **50 CPU cores** across **3 nodes**) |
| **[Solace PubSub+](https://solace.com)** | Enterprise event broker and event mesh platform supporting dynamic topic routing across AMQP, JMS, MQTT, REST, and WebSockets for hybrid cloud and IoT architectures. | Custom quote for managed HA cloud tiers (Foundation, Accelerate, Scale) | **30-day free trial** of PubSub+ Cloud (self-hosted PubSub+ Software Free Standard Edition is **free forever**) |
| **[Amazon MQ (Managed ActiveMQ & RabbitMQ)](https://amazon.com)** | Managed message broker service for Apache ActiveMQ and RabbitMQ simplifying migration of legacy enterprise JMS, AMQP, STOMP, and OpenWire workloads to the cloud. | Pay-as-you-go hourly broker instance + GB-month storage (no minimum fee) | **750 hours/mo** of `mq.t3.micro` + **5 GB EFS** (ActiveMQ) or **20 GB EBS** (RabbitMQ) under AWS Free Tier (12-month / introductory credit terms) |
| **[Synadia Cloud (Managed NATS.io)](https://synadia.com)** | Globally distributed connectivity and messaging platform powered by NATS offering multi-cloud superclusters, edge leaf nodes, JetStream persistence, and built-in Key-Value/Object stores. | Starter: **$49/mo** (3 accounts, 100 connections, 100 GiB data); Pro: **$199/mo** | **Free forever** (Personal Plan): **2 accounts**, **10 connections**, **2 leaf nodes**, **10 GiB** network data, **5 GiB** storage, **10 streams** |



## Open-Source GitHub Projects



- **[Apache Kafka (`apache/kafka`)](https://github.com)**  

  Flagship open-source distributed event streaming platform powering high-throughput, fault-tolerant publish-subscribe commit logs, Kafka Connect integrations, and KRaft consensus without ZooKeeper.



- **[NATS (`nats-io/nats-server`)](https://github.com)**  

  Ultra-fast, lightweight, single-binary open-source distributed messaging system written in Go supporting Core NATS pub/sub, request-reply, JetStream at-least-once/exactly-once streaming, and edge leaf nodes.



- **[RabbitMQ (`rabbitmq/rabbitmq-server`)](https://github.com)**  

  Industry-standard, battle-tested open-source multi-protocol message broker written in Erlang/OTP supporting AMQP 0-9-1, AMQP 1.0, MQTT, STOMP, Raft-replicated Quorum Queues, and Streams.



- **[Redpanda (`redpanda-data/redpanda`)](https://github.com)**  

  Modern, high-performance open-source streaming platform written in C++ using a thread-per-core Seastar architecture—drop-in compatible with the Kafka API with built-in Schema Registry and HTTP Proxy.



- **[Apache Pulsar (`apache/pulsar`)](https://github.com)**  

  Cloud-native, multi-tenant open-source distributed messaging and streaming platform separating stateless serving brokers from Apache BookKeeper storage for instant topic scaling and geo-replication.



- **[Apache ActiveMQ Artemis (`apache/activemq-artemis`)](https://github.com)**  

  High-performance, non-blocking open-source multi-protocol broker supporting JMS 2.0/3.0, AMQP 1.0, MQTT, STOMP, and OpenWire with fast journal-based persistence.



- **[Apache RocketMQ (`apache/rocketmq`)](https://github.com)**  

  Distributed open-source messaging and streaming platform originally engineered at Alibaba for financial-grade transactional messages, delayed scheduling, and massive e-commerce traffic spikes.



- **[LavinMQ (`cloudamqp/lavinmq`)](https://github.com)**  

  Modern, ultra-fast open-source AMQP 0-9-1 and MQTT message broker written in Crystal capable of handling millions of queues and high message throughput on minimal hardware.



- **[Apache Iggy (`apache/iggy`)](https://github.com)**  

  Next-generation, ultra-high-throughput open-source persistent message streaming server written in Rust utilizing `io_uring` and zero-copy serialization for microsecond latencies.



- **[EMQX (`emqx/emqx`) & Eclipse Mosquitto (`eclipse/mosquitto`)](https://github.com)**  

  Leading open-source MQTT brokers engineered for connecting millions of concurrent IoT, mobile, and edge devices with rule engines and bridge connectors into Kafka/NATS.



- **[NSQ (`nsqio/nsq`)](https://github.com)**  

  Simple, resilient, topology-free open-source realtime distributed messaging platform written in Go designed for decentralized high-availability microservice queues without single points of failure.



- **[ZeroMQ (`zeromq/libzmq`) & nanomsg / NNG (`nanomsg/nng`)](https://github.com)**  

  Ultra-low-latency, brokerless open-source asynchronous messaging libraries providing high-speed socket patterns (Pub/Sub, Push/Pull, Router/Dealer) over TCP, IPC, and in-process transports.



- **[Aeron (`real-logic/aeron`)](https://github.com)**  

  Financial-grade, ultra-low-latency open-source reliable UDP unicast, UDP multicast, and IPC message transport engineered in Java and C++ for sub-microsecond capital markets and gaming pipelines.



- **[BullMQ (`taskforcesh/bullmq`) & Celery (`celery/celery`)](https://github.com)**  

  Ubiquitous open-source distributed background job and task queues backed by Valkey/Redis or RabbitMQ featuring delayed jobs, rate-limited workers, parent-child flows, and retries.



- **[River (`riverqueue/river`) & PgQueuer (`janbjorge/pgqueuer`)](https://github.com)**  

  Modern open-source transactional job queues built directly on PostgreSQL (`SKIP LOCKED` and `LISTEN/NOTIFY`) enabling atomic enqueueing inside existing database transactions.



- **[Temporal (`temporalio/temporal`)](https://github.com)**  

  Mission-critical open-source durable execution and task-queue engine guaranteeing fault-tolerant, stateful workflow orchestration across distributed microservices.



- **[Apicurio Registry (`Apicurio/apicurio-registry`) & Karapace (`Aiven-Open/karapace`)](https://github.com)**  

  Leading open-source Schema Registries (Avro, Protobuf, JSON Schema) and Kafka REST Proxies enforcing data contracts and backward/forward compatibility across event streams.



- **[Redpanda Connect (`redpanda-data/connect`)](https://github.com)**  

  Fast, single-binary open-source stream processor and message bridge written in Go routing and transforming payloads seamlessly between Kafka, NATS, RabbitMQ, SQS, S3, and HTTP.



- **[Strimzi (`strimzi/strimzi-kafka-operator`)](https://github.com)**  

  CNCF open-source Kubernetes Operator automating the deployment, rolling upgrades, TLS certificate management, Cruise Control rebalancing, and MirrorMaker2 replication of Apache Kafka.



- **[KEDA (`kedacore/keda` - Kubernetes Event-driven Autoscaling)](https://github.com)**  

  CNCF graduated event-driven autoscaler dynamically scaling Kubernetes consumer pods from `0 -> N` based on Kafka consumer lag, RabbitMQ queue depth, NATS JetStream, or SQS metrics.
