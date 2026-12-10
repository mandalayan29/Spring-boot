# Apache Kafka with Spring Boot — Complete Tutorial

> A step-by-step guide from zero to advanced. Every concept is explained in simple English, with diagrams, annotated code, comparison tables, anti-patterns, a quick-reference summary, and practice Q&A.

---

## Table of Contents

1. [What is Apache Kafka?](#1-what-is-apache-kafka)
2. [Why Kafka? Problems it solves](#2-why-kafka-problems-it-solves)
3. [Core Concepts (Theory)](#3-core-concepts-theory)
4. [Kafka Architecture](#4-kafka-architecture)
5. [How Kafka Stores and Delivers Data](#5-how-kafka-stores-and-delivers-data)
6. [Producer Deep Dive (Theory)](#6-producer-deep-dive-theory)
7. [Consumer Deep Dive (Theory)](#7-consumer-deep-dive-theory)
8. [Delivery Guarantees](#8-delivery-guarantees)
9. [Install and Run Kafka Locally](#9-install-and-run-kafka-locally)
10. [Kafka CLI Basics](#10-kafka-cli-basics)
11. [Spring for Apache Kafka — Overview](#11-spring-for-apache-kafka--overview)
12. [Project Setup](#12-project-setup)
13. [Step 1: Configuration with application.yml](#13-step-1-configuration-with-applicationyml)
14. [Step 2: Create Topics with Spring](#14-step-2-create-topics-with-spring)
15. [Step 3: Your First Producer](#15-step-3-your-first-producer)
16. [Step 4: Your First Consumer](#16-step-4-your-first-consumer)
17. [Step 5: Sending JSON Objects](#17-step-5-sending-json-objects)
18. [Step 6: Keys, Partitions and Ordering](#18-step-6-keys-partitions-and-ordering)
19. [Step 7: Consumer Groups in Practice](#19-step-7-consumer-groups-in-practice)
20. [Step 8: Offsets and Acknowledgment Modes](#20-step-8-offsets-and-acknowledgment-modes)
21. [Step 9: Error Handling, Retry and Dead Letter Topic](#21-step-9-error-handling-retry-and-dead-letter-topic)
22. [Step 10: Non-Blocking Retry Topics (@RetryableTopic)](#22-step-10-non-blocking-retry-topics-retryabletopic)
23. [Step 11: Batch Listeners](#23-step-11-batch-listeners)
24. [Step 12: Idempotent Producer and Transactions](#24-step-12-idempotent-producer-and-transactions)
25. [Step 13: Custom Serializers and Deserializers](#25-step-13-custom-serializers-and-deserializers)
26. [Step 14: Message Headers and Interceptors](#26-step-14-message-headers-and-interceptors)
27. [Step 15: Securing Kafka (SASL/SSL)](#27-step-15-securing-kafka-saslssl)
28. [Step 16: Testing Kafka Code](#28-step-16-testing-kafka-code)
29. [Step 17: Monitoring and Actuator](#29-step-17-monitoring-and-actuator)
30. [Real-World Mini Project: Order → Payment → Notification](#30-real-world-mini-project-order--payment--notification)
31. [Kafka Streams (Short Intro)](#31-kafka-streams-short-intro)
32. [Kafka Connect and Schema Registry (Short Intro)](#32-kafka-connect-and-schema-registry-short-intro)
33. [Performance Tuning](#33-performance-tuning)
34. [Anti-Patterns and Common Mistakes](#34-anti-patterns-and-common-mistakes)
35. [Quick-Reference Summary Tables](#35-quick-reference-summary-tables)
36. [Practice Q&A](#36-practice-qa)

---

# 1. What is Apache Kafka?

**Apache Kafka** is a **distributed event streaming platform**. In simple words:

> Kafka is a very fast, very reliable "post office" for data. Some applications drop messages into it (producers). Other applications pick messages from it (consumers). Kafka keeps the messages safe on disk for as long as you want.

Kafka was created at **LinkedIn** and later became an open-source **Apache** project. Today, it is used by companies for:

- Real-time data pipelines
- Event-driven microservices
- Log and metrics collection
- Activity tracking (clicks, searches, views)
- Stream processing (fraud detection, recommendations)
- Data integration between databases and systems

### What is an "event"?

An **event** is a record that something happened. Examples:

- "User `ayan` placed order #101"
- "Payment of ₹500 was successful"
- "Temperature sensor reads 31.5°C"

An event in Kafka has:

| Part | Meaning |
|------|---------|
| **Key** | Optional. Used to decide partition and keep related events together |
| **Value** | The actual data (often JSON, Avro, or Protobuf) |
| **Timestamp** | When the event happened (or was stored) |
| **Headers** | Optional extra metadata (like tags) |

Kafka calls an event a **record** or a **message**. They mean the same thing in this tutorial.

---

# 2. Why Kafka? Problems it solves

### The problem: tight coupling

Imagine an e-commerce system **without** Kafka:

```mermaid
flowchart LR
    O[Order Service] --> P[Payment Service]
    O --> I[Inventory Service]
    O --> N[Notification Service]
    O --> A[Analytics Service]
```

Problems:

1. **Order Service must know every other service.** If you add a new service, you must change Order Service.
2. **If one service is slow or down, Order Service is stuck.** Everything is synchronous.
3. **Traffic spikes** can crash downstream services.
4. **No history.** Once a call is done, the data is gone.

### The solution: Kafka in the middle

```mermaid
flowchart LR
    O[Order Service] -->|publishes event| K[(Kafka Topic: orders)]
    K --> P[Payment Service]
    K --> I[Inventory Service]
    K --> N[Notification Service]
    K --> A[Analytics Service]
```

Benefits:

| Benefit | Explanation |
|---------|-------------|
| **Decoupling** | Producer does not know who consumes. You can add new consumers without touching the producer |
| **Scalability** | Topics are split into partitions; many consumers read in parallel |
| **Durability** | Messages are stored on disk and replicated across brokers |
| **High throughput** | Millions of messages per second on normal hardware |
| **Replay** | Consumers can re-read old messages by moving their offset |
| **Fault tolerance** | If a broker dies, replicas take over |
| **Buffering** | Kafka absorbs traffic spikes; slow consumers catch up later |

### Kafka vs traditional message queues

| Feature | Kafka | RabbitMQ / ActiveMQ (traditional queue) |
|---------|-------|------------------------------------------|
| Model | Distributed commit log | Message broker with queues |
| Message after being read | **Stays** (until retention expires) | Usually **removed** after ack |
| Replay old messages | Yes, easily | Hard / not typical |
| Throughput | Very high | Medium to high |
| Ordering | Guaranteed **per partition** | Per queue |
| Consumer model | Pull (consumer asks for data) | Usually push |
| Scaling consumers | Consumer groups + partitions | Competing consumers |
| Best for | Streaming, event sourcing, big data | Task queues, complex routing |

---

# 3. Core Concepts (Theory)

Learn these terms well. Everything else builds on them.

## 3.1 Broker

A **broker** is one Kafka server. It stores data and serves producers and consumers.

## 3.2 Cluster

A **cluster** is a group of brokers working together. A production cluster usually has **3 or more** brokers.

## 3.3 Topic

A **topic** is a named category or feed of messages. Think of it like a **table** in a database or a **folder** in a file system.

Examples: `orders`, `payments`, `user-clicks`.

## 3.4 Partition

A topic is split into one or more **partitions**. Each partition is an **ordered, append-only log** of messages.

```mermaid
flowchart TB
    subgraph Topic: orders
        P0["Partition 0: [0][1][2][3][4] →"]
        P1["Partition 1: [0][1][2] →"]
        P2["Partition 2: [0][1][2][3] →"]
    end
```

Key facts:

- Messages inside **one partition** are strictly ordered.
- Across partitions there is **no global order**.
- More partitions = more parallelism (more consumers can read at the same time).
- Each message in a partition has a number called an **offset**.

## 3.5 Offset

An **offset** is the unique, increasing number of a message **inside one partition**. It starts at 0.

```
Partition 0:
Offset:   0    1    2    3    4    5
        [msg][msg][msg][msg][msg][msg] → new messages are added here
```

A consumer remembers "I have read up to offset 3" — this is its **position**. 

## 3.6 Producer

A **producer** is an application that **sends** messages to a topic.

## 3.7 Consumer

A **consumer** is an application that **reads** messages from a topic.

## 3.8 Consumer Group

A **consumer group** is a set of consumers that share the work of reading a topic. They share one `group.id`.

Golden rule:

> Inside one consumer group, **each partition is read by only one consumer** at a time.

```mermaid
flowchart LR
    subgraph Topic
        P0[Partition 0]
        P1[Partition 1]
        P2[Partition 2]
    end
    subgraph Group A
        C1[Consumer 1]
        C2[Consumer 2]
        C3[Consumer 3]
    end
    P0 --> C1
    P1 --> C2
    P2 --> C3
```

- If a group has **more consumers than partitions**, the extra consumers sit **idle**.
- If a group has **fewer consumers than partitions**, some consumers read multiple partitions.
- **Different groups** each get **all** messages (like separate subscribers).

```mermaid
flowchart LR
    T[(Topic: orders)] --> GA[Group: payment-service]
    T --> GB[Group: analytics-service]
```

Both groups get every message independently.

## 3.9 Replication, Leader and Follower

Each partition is **copied** to multiple brokers.

- **Replication factor** = number of copies (including the original). Example: `3`.
- One copy is the **leader**. All reads/writes go to the leader.
- Other copies are **followers**. They copy data from the leader.
- If the leader dies, a follower is promoted to leader.

```mermaid
flowchart LR
    subgraph Broker 1
        L[Partition 0 - LEADER]
    end
    subgraph Broker 2
        F1[Partition 0 - Follower]
    end
    subgraph Broker 3
        F2[Partition 0 - Follower]
    end
    L -->|replicates| F1
    L -->|replicates| F2
```

## 3.10 ISR (In-Sync Replicas)

**ISR** is the list of replicas that are fully caught up with the leader. Only ISR members can become the new leader safely.

## 3.11 Retention

Kafka does **not** delete a message when it is consumed. It deletes by **policy**:

| Policy | Setting | Meaning |
|--------|---------|---------|
| Time-based | `retention.ms` (default 7 days) | Delete messages older than this |
| Size-based | `retention.bytes` | Delete oldest when partition is bigger than this |
| Compaction | `cleanup.policy=compact` | Keep only the **latest value per key** |

## 3.12 Log Compaction

With compaction, Kafka keeps the **last** message for each key. Good for "current state" topics (like user profile updates).

```
Before: (A,1) (B,1) (A,2) (C,1) (B,2) (A,3)
After : (C,1) (B,2) (A,3)
```

## 3.13 Controller, ZooKeeper and KRaft

Someone must manage cluster metadata (who is leader, which topics exist).

| Mode | Description |
|------|-------------|
| **ZooKeeper (old)** | An external system stored metadata. Removed in Kafka 4.0 |
| **KRaft (new)** | Kafka manages metadata itself using the Raft protocol. No ZooKeeper needed |

This tutorial uses **KRaft** (modern and simpler).

---

# 4. Kafka Architecture

```mermaid
flowchart TB
    subgraph Producers
        P1[Producer App 1]
        P2[Producer App 2]
    end
    subgraph Kafka Cluster
        B1[Broker 1]
        B2[Broker 2]
        B3[Broker 3]
        C[(KRaft Controller Quorum)]
    end
    subgraph Consumers
        CG1[Consumer Group 1]
        CG2[Consumer Group 2]
    end
    P1 --> B1
    P2 --> B2
    B1 <--> B2
    B2 <--> B3
    B1 <--> B3
    C -.metadata.- B1
    C -.metadata.- B2
    C -.metadata.- B3
    B1 --> CG1
    B3 --> CG2
```

### Request flow

1. Producer asks any broker for **metadata** (which broker is leader of which partition).
2. Producer sends the message **directly to the leader** of the right partition.
3. Leader writes it to its log and followers replicate it.
4. Consumer **pulls** messages from the leader, starting at its offset.
5. Consumer **commits** its offset to a special internal topic `__consumer_offsets`.

### Internal topics

| Topic | Purpose |
|-------|---------|
| `__consumer_offsets` | Stores each group's committed offsets |
| `__transaction_state` | Stores transaction info |

---

# 5. How Kafka Stores and Delivers Data

### 5.1 Log segments

Each partition is stored as a folder of **segment files** on disk.

```
orders-0/
 ├─ 00000000000000000000.log      (data)
 ├─ 00000000000000000000.index    (offset → file position)
 ├─ 00000000000000000000.timeindex (timestamp → offset)
 ├─ 00000000000000052311.log      (next segment)
 └─ ...
```

- Writes are **sequential appends** → very fast on disk.
- Old segments are deleted/compacted by the retention policy.

### 5.2 Why Kafka is so fast

| Reason | Explanation |
|--------|-------------|
| **Sequential disk I/O** | Appending to a file is much faster than random access |
| **Page cache** | Uses the OS memory cache instead of its own heavy cache |
| **Zero-copy** | Data goes from disk cache to network without extra copies (`sendfile`) |
| **Batching** | Messages are sent and stored in batches |
| **Compression** | Batches can be compressed (gzip, snappy, lz4, zstd) |
| **Partitioning** | Work is spread across many brokers and threads |

### 5.3 High watermark

The **high watermark** is the offset up to which **all ISR replicas** have copied. Consumers can only read messages **below** the high watermark. This guarantees they never read data that could be lost.

---

# 6. Producer Deep Dive (Theory)

### 6.1 What happens when you call `send()`

```mermaid
flowchart LR
    A[send record] --> B[Serializer: key & value to bytes]
    B --> C[Partitioner: choose partition]
    C --> D[Record Accumulator: batch per partition]
    D --> E[Sender thread]
    E --> F[Broker leader]
    F --> G[Ack back to producer]
```

1. **Serializer** converts key and value into bytes.
2. **Partitioner** picks the partition.
3. Record goes into a **batch** in memory buffer.
4. A background **sender thread** sends batches to the broker.
5. Broker replies with an **acknowledgment (ack)**.

### 6.2 How the partition is chosen

| Case | Rule |
|------|------|
| Partition given explicitly | Use that partition |
| Key is present | `partition = hash(key) % numberOfPartitions` (murmur2 hash) |
| No key | Sticky partitioner: fills one batch for a partition, then switches (spreads load evenly) |

> **Same key → same partition → same order.** This is the most important rule for ordering.

### 6.3 Important producer settings

| Setting | Meaning | Common value |
|---------|---------|--------------|
| `bootstrap.servers` | First broker addresses to connect | `localhost:9092` |
| `key.serializer` / `value.serializer` | How to convert objects to bytes | `StringSerializer`, `JsonSerializer` |
| `acks` | How many replicas must confirm | `all` (safest) |
| `retries` | Retry count for temporary errors | large number (default is very high) |
| `delivery.timeout.ms` | Total time allowed to deliver (including retries) | 120000 |
| `enable.idempotence` | Prevent duplicates on retry | `true` |
| `batch.size` | Max bytes per batch | 16384 (16 KB) |
| `linger.ms` | Wait time to fill a batch | 0 (use 5–20 for better batching) |
| `buffer.memory` | Total memory for unsent records | 33554432 (32 MB) |
| `compression.type` | Compress batches | `lz4`, `snappy`, `zstd` |
| `max.in.flight.requests.per.connection` | Unacked requests per connection | 5 (with idempotence) |
| `max.request.size` | Max size of one request | 1 MB |

### 6.4 The `acks` setting explained

| `acks` | Meaning | Speed | Safety |
|--------|---------|-------|--------|
| `0` | Do not wait for any ack ("fire and forget") | Fastest | Can lose data |
| `1` | Wait for leader to write | Fast | Can lose data if leader dies before replicating |
| `all` (or `-1`) | Wait for **all in-sync replicas** | Slower | Safest |

`acks=all` works together with the **topic/broker setting `min.insync.replicas`**.

Example: replication factor = 3, `min.insync.replicas` = 2, `acks=all` → a write succeeds only if at least 2 replicas have it. You can lose 1 broker with no data loss and no downtime for writes.

### 6.5 Idempotent producer

Problem: a network glitch causes a **retry**, so the broker may store the message **twice**.

Solution: `enable.idempotence=true`. The producer gets a **Producer ID** and each message has a **sequence number**. The broker ignores duplicates. (In modern Kafka clients this is on by default.)

---

# 7. Consumer Deep Dive (Theory)

### 7.1 Poll loop

A consumer works in a loop:

```mermaid
flowchart LR
    A[poll] --> B[Receive batch of records]
    B --> C[Process records]
    C --> D[Commit offsets]
    D --> A
```

Kafka consumers **pull** data. This lets a consumer control its own speed.

### 7.2 Important consumer settings

| Setting | Meaning | Common value |
|---------|---------|--------------|
| `bootstrap.servers` | Broker addresses | `localhost:9092` |
| `group.id` | Name of consumer group | `payment-service` |
| `key.deserializer` / `value.deserializer` | Bytes → objects | `StringDeserializer`, `JsonDeserializer` |
| `auto.offset.reset` | What to do when no committed offset exists | `earliest` / `latest` / `none` |
| `enable.auto.commit` | Commit offsets automatically in the background | `false` (Spring manages it) |
| `max.poll.records` | Max records per `poll()` | 500 |
| `max.poll.interval.ms` | Max time between polls before the consumer is considered dead | 300000 (5 min) |
| `session.timeout.ms` | Time without heartbeat before consumer is removed | 45000 |
| `heartbeat.interval.ms` | How often to send heartbeat | 3000 |
| `fetch.min.bytes` | Minimum data the broker returns per fetch | 1 |
| `fetch.max.wait.ms` | Max wait for `fetch.min.bytes` | 500 |
| `isolation.level` | `read_uncommitted` or `read_committed` | `read_committed` with transactions |

### 7.3 `auto.offset.reset`

| Value | Behavior |
|-------|----------|
| `earliest` | Start from the oldest available message |
| `latest` | Start from only new messages (default) |
| `none` | Throw error if no offset found |

> It only applies when the group has **no committed offset** (new group) or the committed offset is out of range.

### 7.4 Rebalancing

When a consumer **joins**, **leaves**, or **crashes**, or when partitions change, Kafka **rebalances**: it reassigns partitions among the group's consumers.

```mermaid
sequenceDiagram
    participant C1 as Consumer 1
    participant C2 as Consumer 2
    participant GC as Group Coordinator
    C1->>GC: Join group
    GC-->>C1: Assigned P0, P1, P2
    C2->>GC: Join group
    GC-->>C1: Rebalance: now P0, P1
    GC-->>C2: Assigned P2
```

Assignment strategies:

| Strategy | Description |
|----------|-------------|
| `RangeAssignor` | Assigns ranges of partitions per topic |
| `RoundRobinAssignor` | Spreads partitions evenly |
| `StickyAssignor` | Tries to keep old assignments to reduce movement |
| `CooperativeStickyAssignor` | Incremental rebalance, avoids "stop the world" (recommended) |

### 7.5 Heartbeats and liveness

- A background thread sends **heartbeats** to the group coordinator.
- If heartbeats stop for `session.timeout.ms` → consumer is declared dead → rebalance.
- If `poll()` is not called within `max.poll.interval.ms` (processing too slow) → consumer is removed too.

### 7.6 Committing offsets

A **commit** tells Kafka: "I have finished processing messages up to offset X."

- **Auto commit**: Kafka client commits every few seconds. Risk: may commit before processing finishes.
- **Manual commit**: You decide when. Safer.
- Committed offset = **next offset to read** (last processed + 1).

---

# 8. Delivery Guarantees

| Guarantee | Meaning | How |
|-----------|---------|-----|
| **At most once** | Message may be lost, never duplicated | Commit offset **before** processing |
| **At least once** | Message never lost, may be duplicated | Commit offset **after** processing (default best practice) |
| **Exactly once** | No loss, no duplicates | Idempotent producer + transactions + `read_committed` |

```mermaid
flowchart TD
    A[Consumer reads message] --> B{When to commit?}
    B -->|Before processing| C[At most once - may lose message if crash]
    B -->|After processing| D[At least once - may reprocess if crash]
    B -->|Transaction: process + commit atomically| E[Exactly once]
```

> In real systems, **at-least-once + idempotent consumer** is the most common and practical design.

---

# 9. Install and Run Kafka Locally

The easiest way is **Docker**. Kafka 3.3+ supports KRaft mode, so no ZooKeeper is needed.

### 9.1 Option A: Docker Compose (single broker, KRaft)

Create `docker-compose.yml`:

```yaml
services:
  kafka:
    image: apache/kafka:latest          # Official Apache Kafka image
    container_name: kafka
    ports:
      - "9092:9092"                     # Port for your Spring Boot app (outside Docker)
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller        # This node is both broker and controller
      KAFKA_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092   # Address clients use
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@localhost:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1     # Single broker, so only 1 copy
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
```

Run it:

```bash
docker compose up -d
docker logs -f kafka
```

> **Important:** `KAFKA_ADVERTISED_LISTENERS` is the address Kafka tells clients to use. If your Spring Boot app runs **outside** Docker, `localhost:9092` is right. If it runs **inside** another container, you need a different listener (like `kafka:29092`).

### 9.2 Option B: Install manually

1. Download Kafka from the Apache Kafka website and unzip.
2. Generate a cluster ID and format storage:

```bash
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"
bin/kafka-storage.sh format -t $KAFKA_CLUSTER_ID -c config/kraft/server.properties
```

3. Start the broker:

```bash
bin/kafka-server-start.sh config/kraft/server.properties
```

### 9.3 Optional: a web UI (Kafka UI)

Add to `docker-compose.yml`:

```yaml
  kafka-ui:
    image: provectuslabs/kafka-ui:latest
    ports:
      - "8081:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: local
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
    depends_on:
      - kafka
```

> Note: for the UI container to reach Kafka by name `kafka:9092`, Kafka needs an internal listener too. For learning, you can skip the UI and use CLI commands.

---

# 10. Kafka CLI Basics

Run these inside the Kafka container (`docker exec -it kafka bash`) or from the `bin` folder. In the official Docker image, scripts are in `/opt/kafka/bin/`.

### Create a topic

```bash
kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic orders --partitions 3 --replication-factor 1
```

### List topics

```bash
kafka-topics.sh --bootstrap-server localhost:9092 --list
```

### Describe a topic

```bash
kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic orders
```

### Console producer

```bash
kafka-console-producer.sh --bootstrap-server localhost:9092 --topic orders
> hello
> world
```

With keys:

```bash
kafka-console-producer.sh --bootstrap-server localhost:9092 --topic orders \
  --property parse.key=true --property key.separator=:
> user1:order-created
```

### Console consumer

```bash
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic orders --from-beginning
```

Show keys and partitions:

```bash
kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic orders \
  --from-beginning --property print.key=true --property print.partition=true
```

### Consumer group commands

```bash
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group payment-service
```

The describe output shows `CURRENT-OFFSET`, `LOG-END-OFFSET` and **LAG** (how far behind the consumer is).

### Delete a topic / change config

```bash
kafka-topics.sh --bootstrap-server localhost:9092 --delete --topic orders
kafka-configs.sh --bootstrap-server localhost:9092 --alter --entity-type topics \
  --entity-name orders --add-config retention.ms=86400000
```

### Reset consumer group offsets (group must be stopped)

```bash
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group payment-service \
  --topic orders --reset-offsets --to-earliest --execute
```

---

# 11. Spring for Apache Kafka — Overview

**Spring for Apache Kafka** (`spring-kafka`) is a library that makes using Kafka in Spring apps easy. It wraps the plain Kafka client.

| Plain Kafka client | Spring Kafka gives you |
|--------------------|------------------------|
| Manual `KafkaProducer` | `KafkaTemplate` — simple `send()` |
| Manual poll loop | `@KafkaListener` — just annotate a method |
| Manual config | Spring Boot auto-configuration with `application.yml` |
| Manual thread handling | `ConcurrentMessageListenerContainer` — multiple consumer threads |
| Manual error handling | `DefaultErrorHandler`, retries, Dead Letter Topics |
| Manual topic creation | `NewTopic` beans / `TopicBuilder` |
| Manual transactions | `KafkaTransactionManager` |

### Main Spring Kafka building blocks

```mermaid
flowchart LR
    subgraph Producer side
        KT[KafkaTemplate] --> PF[ProducerFactory]
        PF --> KP[Kafka Producer Client]
    end
    subgraph Consumer side
        KL["@KafkaListener"] --> LC[Listener Container]
        LC --> CF[ConsumerFactory]
        CF --> KC[Kafka Consumer Client]
    end
    KP --> B[(Kafka Broker)]
    B --> KC
```

| Component | Role |
|-----------|------|
| `KafkaTemplate<K,V>` | High-level class to **send** messages |
| `ProducerFactory<K,V>` | Creates Kafka producers (with config) |
| `ConsumerFactory<K,V>` | Creates Kafka consumers (with config) |
| `@KafkaListener` | Marks a method as a message consumer |
| `ConcurrentKafkaListenerContainerFactory` | Builds listener containers (threads, error handler, ack mode) |
| `KafkaAdmin` | Creates topics at startup from `NewTopic` beans |
| `NewTopic` / `TopicBuilder` | Describes a topic to create |
| `DefaultErrorHandler` | Handles listener exceptions with retry/backoff |
| `DeadLetterPublishingRecoverer` | Sends failed messages to a DLT |
| `@RetryableTopic` | Non-blocking retries with retry topics |
| `Acknowledgment` | Manual offset commit handle |
| `ConsumerRecord<K,V>` | Full record: key, value, partition, offset, timestamp, headers |
| `SendResult<K,V>` | Result of a send: metadata + record |

---

# 12. Project Setup

### 12.1 Create the project

Use **Spring Initializr** (start.spring.io):

- Project: Maven
- Language: Java (17 or newer)
- Spring Boot: 3.x
- Dependencies: **Spring for Apache Kafka**, **Spring Web**, **Lombok** (optional), **Spring Boot Actuator**, **Validation**

### 12.2 `pom.xml` dependencies

```xml
<dependencies>
    <!-- Spring Web: REST controllers to trigger messages -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Spring for Apache Kafka -->
    <dependency>
        <groupId>org.springframework.kafka</groupId>
        <artifactId>spring-kafka</artifactId>
    </dependency>

    <!-- Actuator for health and metrics -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

    <!-- Lombok (optional) -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>

    <!-- Testing -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.kafka</groupId>
        <artifactId>spring-kafka-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

> Spring Boot manages the `spring-kafka` version for you. You do not need to write a version number.

### 12.3 Project structure

```
src/main/java/com/example/kafkademo
 ├─ KafkaDemoApplication.java
 ├─ config/
 │    ├─ KafkaTopicConfig.java
 │    ├─ KafkaProducerConfig.java      (optional, advanced)
 │    └─ KafkaConsumerConfig.java      (optional, advanced)
 ├─ model/
 │    └─ OrderEvent.java
 ├─ producer/
 │    └─ OrderProducer.java
 ├─ consumer/
 │    └─ OrderConsumer.java
 └─ controller/
      └─ OrderController.java
src/main/resources/application.yml
```

---

# 13. Step 1: Configuration with application.yml

Spring Boot auto-configures Kafka from properties starting with `spring.kafka`.

```yaml
spring:
  application:
    name: kafka-demo

  kafka:
    bootstrap-servers: localhost:9092        # Where Kafka runs

    # ---------- PRODUCER SETTINGS ----------
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all                              # Wait for all in-sync replicas
      retries: 3
      properties:
        enable.idempotence: true             # No duplicates on retry
        linger.ms: 10                        # Wait 10 ms to build bigger batches
        batch.size: 32768                    # 32 KB batch
        compression.type: lz4                # Compress batches

    # ---------- CONSUMER SETTINGS ----------
    consumer:
      group-id: order-service-group
      auto-offset-reset: earliest            # New group starts from the beginning
      enable-auto-commit: false              # Spring will commit offsets
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: "com.example.kafkademo.model"   # Allowed classes
        max.poll.records: 100

    # ---------- LISTENER SETTINGS ----------
    listener:
      ack-mode: record                       # Commit after each record is processed
      concurrency: 3                         # 3 consumer threads
```

### Line-by-line notes

| Property | Why it matters |
|----------|----------------|
| `bootstrap-servers` | Initial contact points. Give 2–3 brokers in production, comma separated |
| `acks: all` | Strongest durability |
| `enable.idempotence` | Safe retries |
| `linger.ms` | Small delay gives better batching → higher throughput |
| `auto-offset-reset: earliest` | Useful in development to see old messages |
| `enable-auto-commit: false` | Avoids committing before work is done |
| `spring.json.trusted.packages` | **Security**: JSON deserializer only creates classes from these packages |
| `listener.concurrency` | Number of consumer threads. Should be ≤ number of partitions |
| `listener.ack-mode` | Controls when offsets are committed (see Step 8) |

---

# 14. Step 2: Create Topics with Spring

Spring Boot's `KafkaAdmin` creates topics at startup if they do not exist.

```java
package com.example.kafkademo.config;

import org.apache.kafka.clients.admin.NewTopic;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.config.TopicBuilder;

@Configuration
public class KafkaTopicConfig {

    // Topic with 3 partitions and 1 replica (single local broker)
    @Bean
    public NewTopic ordersTopic() {
        return TopicBuilder.name("orders")
                .partitions(3)
                .replicas(1)                 // In production use 3
                .build();
    }

    // Topic with custom configs
    @Bean
    public NewTopic paymentsTopic() {
        return TopicBuilder.name("payments")
                .partitions(3)
                .replicas(1)
                .config("retention.ms", "604800000")      // keep 7 days
                .config("min.insync.replicas", "1")
                .build();
    }

    // Compacted topic: keeps latest value per key
    @Bean
    public NewTopic userProfileTopic() {
        return TopicBuilder.name("user-profile")
                .partitions(1)
                .replicas(1)
                .compact()
                .build();
    }
}
```

### Good to know

- If the topic **already exists** with fewer partitions, `KafkaAdmin` will **increase** partitions (never decrease).
- **You can never reduce partitions** in Kafka.
- In production, many teams create topics through scripts or tools (Terraform, GitOps) instead of application code.
- Auto topic creation on the broker (`auto.create.topics.enable`) should be **off** in production.

### How many partitions?

| Factor | Advice |
|--------|--------|
| Target throughput | `partitions ≥ target MB/s ÷ per-partition MB/s` |
| Max parallel consumers | Partitions ≥ number of consumers you may need |
| Ordering needs | Ordering is per partition, so key your messages |
| Too many partitions | More open files, slower leader election, more memory |

A starting point for many apps is 3–12 partitions per topic.

---

# 15. Step 3: Your First Producer

### 15.1 Simple String producer using `KafkaTemplate`

```java
package com.example.kafkademo.producer;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.support.SendResult;
import org.springframework.stereotype.Service;

import java.util.concurrent.CompletableFuture;

@Service
public class SimpleProducer {

    private final KafkaTemplate<String, String> kafkaTemplate;   // Spring injects this automatically

    public SimpleProducer(KafkaTemplate<String, String> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void send(String message) {
        // send(topic, value) → no key, so Kafka spreads messages across partitions
        CompletableFuture<SendResult<String, String>> future =
                kafkaTemplate.send("orders", message);

        // send() is ASYNC. We attach a callback to know the result.
        future.whenComplete((result, ex) -> {
            if (ex == null) {
                var meta = result.getRecordMetadata();
                System.out.println("Sent OK → topic=" + meta.topic()
                        + " partition=" + meta.partition()
                        + " offset=" + meta.offset());
            } else {
                System.err.println("Send FAILED: " + ex.getMessage());
            }
        });
    }
}
```

> **Note:** If your `application.yml` uses `JsonSerializer` as value-serializer, a `KafkaTemplate<String,String>` would still try the JSON serializer for a String. For this simple example, you can temporarily use `StringSerializer` for values, or just keep JSON and send objects (Step 5). Later we show how to use **two templates** with different serializers.

### 15.2 Different ways to send

```java
// 1. Topic + value
kafkaTemplate.send("orders", "hello");

// 2. Topic + key + value  (same key → same partition)
kafkaTemplate.send("orders", "user-1", "order created");

// 3. Topic + partition + key + value  (force partition)
kafkaTemplate.send("orders", 0, "user-1", "order created");

// 4. Topic + partition + timestamp + key + value
kafkaTemplate.send("orders", 0, System.currentTimeMillis(), "user-1", "order created");

// 5. Using a full ProducerRecord (with headers)
ProducerRecord<String, String> record = new ProducerRecord<>("orders", "user-1", "order created");
record.headers().add("source", "web-app".getBytes());
kafkaTemplate.send(record);

// 6. Using Spring's Message<?> with MessageBuilder
Message<String> msg = MessageBuilder.withPayload("order created")
        .setHeader(KafkaHeaders.TOPIC, "orders")
        .setHeader(KafkaHeaders.KEY, "user-1")
        .build();
kafkaTemplate.send(msg);

// 7. Default topic: set kafkaTemplate.setDefaultTopic("orders"), then:
kafkaTemplate.sendDefault("hello");
```

### 15.3 Sync vs Async sending

| Style | Code | When to use |
|-------|------|-------------|
| **Async** (default) | `send(...).whenComplete(...)` | Best throughput. Use callbacks for errors |
| **Sync** | `send(...).get(10, TimeUnit.SECONDS)` | Need to be 100% sure before continuing. Slower |

```java
try {
    SendResult<String, String> result = kafkaTemplate.send("orders", "hello").get(10, TimeUnit.SECONDS);
} catch (Exception e) {
    // handle failure: timeout, broker down, etc.
}
```

### 15.4 `flush()`

`kafkaTemplate.flush()` forces all buffered messages to be sent immediately. Rarely needed in normal apps.

---

# 16. Step 4: Your First Consumer

### 16.1 Basic `@KafkaListener`

```java
package com.example.kafkademo.consumer;

import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;

@Component
public class SimpleConsumer {

    // Spring creates a listener container that polls Kafka and calls this method
    @KafkaListener(topics = "orders", groupId = "order-service-group")
    public void listen(String message) {
        System.out.println("Received: " + message);
    }
}
```

That is all! Spring handles:

- Creating the consumer
- The poll loop
- Deserialization
- Committing offsets
- Threads

### 16.2 Getting full record details

```java
import org.apache.kafka.clients.consumer.ConsumerRecord;

@KafkaListener(topics = "orders", groupId = "order-service-group")
public void listen(ConsumerRecord<String, String> record) {
    System.out.println("Topic     : " + record.topic());
    System.out.println("Partition : " + record.partition());
    System.out.println("Offset    : " + record.offset());
    System.out.println("Key       : " + record.key());
    System.out.println("Value     : " + record.value());
    System.out.println("Timestamp : " + record.timestamp());
}
```

### 16.3 Using annotations for metadata

```java
import org.springframework.kafka.support.KafkaHeaders;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.messaging.handler.annotation.Payload;

@KafkaListener(topics = "orders", groupId = "order-service-group")
public void listen(@Payload String message,
                   @Header(KafkaHeaders.RECEIVED_KEY) String key,
                   @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
                   @Header(KafkaHeaders.OFFSET) long offset,
                   @Header(KafkaHeaders.RECEIVED_TOPIC) String topic) {
    System.out.printf("key=%s partition=%d offset=%d msg=%s%n", key, partition, offset, message);
}
```

### 16.4 Important `@KafkaListener` attributes

| Attribute | Meaning | Example |
|-----------|---------|---------|
| `topics` | Topic names | `topics = {"orders", "payments"}` |
| `topicPattern` | Regex for topics | `topicPattern = "order-.*"` |
| `topicPartitions` | Specific partitions and offsets | see below |
| `groupId` | Consumer group | `groupId = "my-group"` |
| `id` | Unique listener id (can be used to start/stop) | `id = "orderListener"` |
| `concurrency` | Number of threads for this listener | `concurrency = "3"` |
| `containerFactory` | Which container factory bean to use | `containerFactory = "batchFactory"` |
| `autoStartup` | Start with app or not | `autoStartup = "false"` |
| `properties` | Extra consumer properties | `properties = {"max.poll.records=50"}` |
| `errorHandler` | Custom error handler bean | |
| `clientIdPrefix` | Client id prefix | |

### 16.5 Reading from specific partitions and offsets

```java
@KafkaListener(
    id = "partitionListener",
    groupId = "debug-group",
    topicPartitions = {
        @TopicPartition(topic = "orders", partitions = {"0", "1"}),
        @TopicPartition(topic = "payments",
            partitionOffsets = @PartitionOffset(partition = "0", initialOffset = "0"))
    })
public void listenSpecific(String message) { ... }
```

### 16.6 Controlling a listener (start / stop / pause)

```java
@Service
public class ListenerController {

    private final KafkaListenerEndpointRegistry registry;

    public ListenerController(KafkaListenerEndpointRegistry registry) {
        this.registry = registry;
    }

    public void stop()   { registry.getListenerContainer("orderListener").stop(); }
    public void start()  { registry.getListenerContainer("orderListener").start(); }
    public void pause()  { registry.getListenerContainer("orderListener").pause(); }   // stops polling messages, keeps group membership
    public void resume() { registry.getListenerContainer("orderListener").resume(); }
}
```

### 16.7 What happens inside the listener container

```mermaid
sequenceDiagram
    participant App as Spring Boot App
    participant LC as Listener Container Thread
    participant K as Kafka Broker
    App->>LC: Start container at startup
    loop Every poll
        LC->>K: poll()
        K-->>LC: Batch of records
        LC->>App: Call @KafkaListener method for each record
        App-->>LC: Method returns (success)
        LC->>K: Commit offset (based on ack-mode)
    end
```

---

# 17. Step 5: Sending JSON Objects

Real apps send **objects**, not plain strings.

### 17.1 The event model

```java
package com.example.kafkademo.model;

import java.math.BigDecimal;
import java.time.Instant;

// Using a Java record (Java 16+). You can use a normal class with getters/setters as well.
public record OrderEvent(
        String orderId,
        String userId,
        String product,
        int quantity,
        BigDecimal amount,
        Instant createdAt
) {}
```

> If you use a normal class, it needs a **no-args constructor** and getters/setters so Jackson can read and write JSON.
> For `Instant`, add `jackson-datatype-jsr310` (included with Spring Boot's starter-json) — Spring Boot configures it automatically.

### 17.2 Producer for JSON

Make sure `application.yml` uses `JsonSerializer` (from Step 1).

```java
@Service
public class OrderProducer {

    private static final String TOPIC = "orders";
    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;

    public OrderProducer(KafkaTemplate<String, OrderEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void sendOrder(OrderEvent event) {
        // Use orderId as the KEY → all events for the same order go to the same partition (ordered)
        kafkaTemplate.send(TOPIC, event.orderId(), event)
                .whenComplete((result, ex) -> {
                    if (ex != null) {
                        System.err.println("Failed to send " + event.orderId() + ": " + ex.getMessage());
                    } else {
                        System.out.println("Sent " + event.orderId()
                                + " → partition " + result.getRecordMetadata().partition()
                                + ", offset " + result.getRecordMetadata().offset());
                    }
                });
    }
}
```

### 17.3 Consumer for JSON

```java
@Component
public class OrderConsumer {

    @KafkaListener(topics = "orders", groupId = "order-service-group")
    public void consume(OrderEvent event) {
        System.out.println("Processing order " + event.orderId()
                + " for user " + event.userId()
                + " amount " + event.amount());
        // business logic here: save to DB, call another service, etc.
    }
}
```

### 17.4 A REST controller to trigger it

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderProducer producer;

    public OrderController(OrderProducer producer) {
        this.producer = producer;
    }

    @PostMapping
    public ResponseEntity<String> createOrder(@RequestBody OrderEvent request) {
        OrderEvent event = new OrderEvent(
                UUID.randomUUID().toString(),
                request.userId(),
                request.product(),
                request.quantity(),
                request.amount(),
                Instant.now());
        producer.sendOrder(event);
        return ResponseEntity.accepted().body("Order accepted: " + event.orderId());
    }
}
```

Test with curl:

```bash
curl -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -d '{"userId":"u1","product":"Laptop","quantity":1,"amount":55000}'
```

### 17.5 How JSON conversion works

```mermaid
flowchart LR
    A[OrderEvent object] -->|JsonSerializer + Jackson| B[JSON bytes]
    B --> C[(Kafka)]
    C --> D[JSON bytes]
    D -->|JsonDeserializer + Jackson| E[OrderEvent object]
```

By default, `JsonSerializer` adds a **type header** (`__TypeId__`) containing the Java class name. `JsonDeserializer` uses it to know what class to create.

### 17.6 Type-mapping problem and solutions

Problem: Producer and consumer are **different applications** with different package names. The header `com.producer.OrderEvent` does not exist in the consumer.

Solutions:

**Option 1: Ignore type headers and set a default type (on consumer)**

```yaml
spring:
  kafka:
    consumer:
      properties:
        spring.json.use.type.headers: false
        spring.json.value.default.type: com.consumer.model.OrderEvent
        spring.json.trusted.packages: "com.consumer.model"
```

**Option 2: Type mapping (logical names)**

Producer:

```yaml
spring:
  kafka:
    producer:
      properties:
        spring.json.type.mapping: order:com.producer.OrderEvent
```

Consumer:

```yaml
spring:
  kafka:
    consumer:
      properties:
        spring.json.type.mapping: order:com.consumer.OrderEvent
```

**Option 3: Do not send type headers**

```yaml
spring:
  kafka:
    producer:
      properties:
        spring.json.add.type.headers: false
```

### 17.7 Handling bad (poison) messages with `ErrorHandlingDeserializer`

If a message cannot be deserialized (bad JSON), the consumer gets stuck in an endless loop. Fix this by wrapping the deserializer:

```yaml
spring:
  kafka:
    consumer:
      key-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.key.delegate.class: org.apache.kafka.common.serialization.StringDeserializer
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JsonDeserializer
        spring.json.trusted.packages: "com.example.kafkademo.model"
```

Now deserialization errors are passed to the error handler (Step 9) instead of crashing the poll loop.

---

# 18. Step 6: Keys, Partitions and Ordering

### 18.1 Why keys matter

```mermaid
flowchart LR
    subgraph Producer
        M1["user-1: created"]
        M2["user-2: created"]
        M3["user-1: paid"]
        M4["user-1: shipped"]
    end
    M1 --> P0["Partition 0: user-1 created → user-1 paid → user-1 shipped"]
    M3 --> P0
    M4 --> P0
    M2 --> P1["Partition 1: user-2 created"]
```

With the same key, all events for `user-1` land in **one partition** and are read **in order**.

### 18.2 Without keys

Without a key, messages go to different partitions and **order is not guaranteed** across them.

### 18.3 Custom partitioner

```java
public class VipPartitioner implements Partitioner {

    @Override
    public int partition(String topic, Object key, byte[] keyBytes,
                         Object value, byte[] valueBytes, Cluster cluster) {
        int numPartitions = cluster.partitionCountForTopic(topic);
        if ("VIP".equals(key)) {
            return 0;                                  // VIP always goes to partition 0
        }
        // others → partitions 1..n-1 using hash
        return 1 + (Utils.toPositive(Utils.murmur2(keyBytes)) % (numPartitions - 1));
    }

    @Override public void close() {}
    @Override public void configure(Map<String, ?> configs) {}
}
```

Register it:

```yaml
spring:
  kafka:
    producer:
      properties:
        partitioner.class: com.example.kafkademo.config.VipPartitioner
```

### 18.4 Warning about changing partition count

If you add partitions later, `hash(key) % partitions` changes. The **same key may go to a different partition**, breaking ordering for existing keys. Plan partition count early.

### 18.5 Hot partitions (skew)

If one key has far more traffic than others (for example a very big customer), one partition gets overloaded. Solve it by using a more even key (like `orderId` instead of `customerId`) or by adding a salt to the key.

---

# 19. Step 7: Consumer Groups in Practice

### 19.1 Scaling with the same group

Run the app **three times** (different ports) with the same `group-id`. Kafka splits the 3 partitions among them.

```bash
java -jar app.jar --server.port=8080
java -jar app.jar --server.port=8081
java -jar app.jar --server.port=8082
```

### 19.2 Different groups = broadcast

```java
@Component
public class MultiGroupConsumers {

    @KafkaListener(topics = "orders", groupId = "payment-group")
    public void payment(OrderEvent e) { System.out.println("[Payment] " + e.orderId()); }

    @KafkaListener(topics = "orders", groupId = "inventory-group")
    public void inventory(OrderEvent e) { System.out.println("[Inventory] " + e.orderId()); }

    @KafkaListener(topics = "orders", groupId = "notification-group")
    public void notification(OrderEvent e) { System.out.println("[Notification] " + e.orderId()); }
}
```

Each group receives **every** message.

```mermaid
flowchart LR
    T[(orders topic)] --> G1[payment-group]
    T --> G2[inventory-group]
    T --> G3[notification-group]
```

### 19.3 Concurrency inside one app

```java
@KafkaListener(topics = "orders", groupId = "payment-group", concurrency = "3")
public void consume(OrderEvent e) { ... }
```

This creates **3 consumer threads** in one JVM. They join the same group, so each gets some partitions. Make sure `concurrency ≤ partitions`.

```mermaid
flowchart LR
    subgraph One JVM
        T1[Thread 1]
        T2[Thread 2]
        T3[Thread 3]
    end
    P0[Partition 0] --> T1
    P1[Partition 1] --> T2
    P2[Partition 2] --> T3
```

### 19.4 Static membership

Setting `group.instance.id` makes a consumer "static". If it restarts quickly, Kafka does **not** rebalance. This is helpful during rolling deployments.

```yaml
spring:
  kafka:
    consumer:
      properties:
        group.instance.id: order-service-1
        session.timeout.ms: 60000
```

### 19.5 Cooperative rebalancing

```yaml
spring:
  kafka:
    consumer:
      properties:
        partition.assignment.strategy: org.apache.kafka.clients.consumer.CooperativeStickyAssignor
```

This avoids the "stop the world" pause where all consumers stop during rebalance.

---

# 20. Step 8: Offsets and Acknowledgment Modes

### 20.1 Ack modes in Spring Kafka

Set with `spring.kafka.listener.ack-mode`.

| AckMode | When offsets are committed | Notes |
|---------|----------------------------|-------|
| `BATCH` (default) | After all records from one `poll()` are processed | Good performance, may re-process a batch on crash |
| `RECORD` | After each record is processed | Safest automatic mode, slower |
| `TIME` | After `ackTime` has passed since the last commit | |
| `COUNT` | After `ackCount` records processed | |
| `COUNT_TIME` | Whichever of COUNT or TIME comes first | |
| `MANUAL` | When you call `ack.acknowledge()`; commits are batched | You control it |
| `MANUAL_IMMEDIATE` | Commit immediately when you call `ack.acknowledge()` | You control it, one commit per call |

### 20.2 Manual acknowledgment

```yaml
spring:
  kafka:
    listener:
      ack-mode: manual
    consumer:
      enable-auto-commit: false
```

```java
@KafkaListener(topics = "orders", groupId = "order-service-group")
public void consume(OrderEvent event, Acknowledgment ack) {
    try {
        process(event);          // business logic
        ack.acknowledge();       // commit ONLY after success
    } catch (Exception e) {
        // Do not ack → message will be redelivered after restart or via error handler
        throw e;
    }
}
```

### 20.3 Manual `nack` (negative acknowledgment)

```java
@KafkaListener(topics = "orders", groupId = "order-service-group")
public void consume(OrderEvent event, Acknowledgment ack) {
    try {
        process(event);
        ack.acknowledge();
    } catch (TemporaryException e) {
        ack.nack(Duration.ofSeconds(5));   // pause 5s then redeliver this record
    }
}
```

### 20.4 Offset flow diagram

```mermaid
sequenceDiagram
    participant K as Kafka
    participant C as Consumer
    participant DB as Database
    K->>C: Record offset 10
    C->>DB: Save data
    DB-->>C: OK
    C->>K: Commit offset 11 (next to read)
    Note over C,K: If crash happens BEFORE commit, offset 10 is delivered again (at-least-once)
```

### 20.5 Seeking (moving offsets in code)

Implement `ConsumerSeekAware` to jump to any offset:

```java
@Component
public class ReplayConsumer extends AbstractConsumerSeekAware {

    @KafkaListener(id = "replay", topics = "orders", groupId = "replay-group")
    public void listen(String msg) { System.out.println(msg); }

    public void replayFromBeginning() {
        getSeekCallbacksFor(new TopicPartition("orders", 0)); // example hook
        seekToBeginning();   // moves all assigned partitions to the beginning
    }
}
```

---

# 21. Step 9: Error Handling, Retry and Dead Letter Topic

### 21.1 Types of errors

| Error type | Example | Strategy |
|------------|---------|----------|
| **Transient** | DB temporarily down, network timeout | Retry with backoff |
| **Permanent** | Invalid data, business rule violation | Do not retry; send to Dead Letter Topic |
| **Deserialization** | Bad JSON | `ErrorHandlingDeserializer` + DLT |
| **Poison pill** | A message that always fails and blocks the partition | Skip it / send to DLT |

### 21.2 Default behavior

By default, Spring Kafka (3.x) uses `DefaultErrorHandler`. It retries a failed record **9 more times** (10 attempts total) with no delay, then logs and skips it. That is usually **not** what you want in production.

### 21.3 Custom `DefaultErrorHandler` with backoff and DLT

```java
@Configuration
public class KafkaErrorConfig {

    @Bean
    public DefaultErrorHandler errorHandler(KafkaTemplate<Object, Object> template) {

        // 1. After retries are exhausted, publish the failed record to "<topic>.DLT"
        DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(template,
                (record, ex) -> new TopicPartition(record.topic() + ".DLT", record.partition()));

        // 2. Retry 3 times, waiting 2 seconds each time (exponential is also possible)
        ExponentialBackOffWithMaxRetries backOff = new ExponentialBackOffWithMaxRetries(3);
        backOff.setInitialInterval(1000);   // 1 second
        backOff.setMultiplier(2.0);         // 1s, 2s, 4s
        backOff.setMaxInterval(10000);      // never more than 10 s

        DefaultErrorHandler handler = new DefaultErrorHandler(recoverer, backOff);

        // 3. Some exceptions are NOT worth retrying → go straight to DLT
        handler.addNotRetryableExceptions(
                IllegalArgumentException.class,
                JsonProcessingException.class);

        return handler;
    }
}
```

Spring Boot picks up a single `CommonErrorHandler` bean automatically and applies it to the default listener container factory.

> Create the DLT topic too: `orders.DLT` with the **same or higher** number of partitions (the code above sends to the same partition number).

```java
@Bean
public NewTopic ordersDlt() {
    return TopicBuilder.name("orders.DLT").partitions(3).replicas(1).build();
}
```

### 21.4 Flow

```mermaid
flowchart TD
    A[Record received] --> B[Listener method runs]
    B -->|Success| C[Commit offset]
    B -->|Exception| D{Retryable?}
    D -->|No| G[Publish to orders.DLT]
    D -->|Yes| E[Wait backoff then retry]
    E --> F{Retries left?}
    F -->|Yes| B
    F -->|No| G
    G --> C
```

### 21.5 Listening to the Dead Letter Topic

```java
@KafkaListener(topics = "orders.DLT", groupId = "dlt-group")
public void handleDlt(ConsumerRecord<String, OrderEvent> record,
                      @Header(KafkaHeaders.DLT_EXCEPTION_MESSAGE) String errorMessage,
                      @Header(KafkaHeaders.DLT_ORIGINAL_TOPIC) String originalTopic,
                      @Header(KafkaHeaders.DLT_ORIGINAL_OFFSET) long originalOffset) {
    System.err.println("DLT message from " + originalTopic + "@" + originalOffset
            + " error: " + errorMessage);
    // Save to DB for manual review, send alert, etc.
}
```

The `DeadLetterPublishingRecoverer` adds headers with the original topic, partition, offset, exception class, message and stack trace.

### 21.5.1 Ready-made DLT note on blocking retry

With `DefaultErrorHandler`, retries are **blocking**: the partition is paused while waiting. Other messages behind it wait. Fine for short backoffs. For long delays use `@RetryableTopic` (Step 10).

### 21.6 Error handler on a specific listener

```java
@KafkaListener(topics = "orders", errorHandler = "orderListenerErrorHandler")
public void consume(OrderEvent e) { ... }

@Bean
public KafkaListenerErrorHandler orderListenerErrorHandler() {
    return (message, exception) -> {
        System.err.println("Listener error: " + exception.getMessage());
        return null;   // swallow, or return a value to send as a reply
    };
}
```

### 21.7 Producer-side errors

| Error | Cause | What to do |
|-------|-------|------------|
| `TimeoutException` | Broker unreachable / metadata not found | Retry, check connectivity |
| `RecordTooLargeException` | Message bigger than `max.request.size` | Shrink the message or raise limits (broker `message.max.bytes`, topic `max.message.bytes`, producer `max.request.size`) |
| `NotEnoughReplicasException` | ISR smaller than `min.insync.replicas` | Fix the cluster |
| `SerializationException` | Cannot serialize | Fix the data |

Always handle the `CompletableFuture` result for important messages.

---

# 22. Step 10: Non-Blocking Retry Topics (@RetryableTopic)

Blocking retries delay everything behind the failing message. **Non-blocking retry** moves the failed message to a **retry topic** and continues with other messages.

### 22.1 How it works

```mermaid
flowchart LR
    M[orders] -->|fail| R1[orders-retry-0 : delay 2s]
    R1 -->|fail| R2[orders-retry-1 : delay 4s]
    R2 -->|fail| R3[orders-retry-2 : delay 8s]
    R3 -->|fail| D[orders-dlt]
```

### 22.2 Code

```java
@Component
public class RetryableOrderConsumer {

    @RetryableTopic(
        attempts = "4",                                   // 1 original + 3 retries
        backoff = @Backoff(delay = 2000, multiplier = 2.0, maxDelay = 20000),
        autoCreateTopics = "true",
        topicSuffixingStrategy = TopicSuffixingStrategy.SUFFIX_WITH_INDEX_VALUE,
        dltStrategy = DltStrategy.FAIL_ON_ERROR,
        exclude = { IllegalArgumentException.class }      // do not retry these
    )
    @KafkaListener(topics = "orders", groupId = "retry-group")
    public void consume(OrderEvent event) {
        System.out.println("Processing " + event.orderId());
        if (shouldFail(event)) {
            throw new RuntimeException("Temporary failure");
        }
    }

    // Called when all retries fail
    @DltHandler
    public void dlt(OrderEvent event, @Header(KafkaHeaders.RECEIVED_TOPIC) String topic) {
        System.err.println("DLT reached from " + topic + " for " + event.orderId());
    }
}
```

### 22.3 Blocking vs non-blocking retry

| Feature | `DefaultErrorHandler` (blocking) | `@RetryableTopic` (non-blocking) |
|---------|----------------------------------|----------------------------------|
| Where retry happens | In the same consumer, same partition | In separate retry topics |
| Other messages | Wait | Keep flowing |
| Ordering | Preserved | **Not preserved** (failed message arrives later) |
| Long delays | Bad idea (can exceed `max.poll.interval.ms`) | Good |
| Extra topics | Only DLT | Retry topics + DLT |
| Complexity | Simple | More moving parts |

---

# 23. Step 11: Batch Listeners

Process many records at once for higher throughput (for example, bulk database insert).

### 23.1 Container factory for batch

```java
@Configuration
public class BatchConsumerConfig {

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, OrderEvent> batchFactory(
            ConsumerFactory<String, OrderEvent> consumerFactory) {

        ConcurrentKafkaListenerContainerFactory<String, OrderEvent> factory =
                new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory);
        factory.setBatchListener(true);      // IMPORTANT
        factory.setConcurrency(3);
        return factory;
    }
}
```

### 23.2 Batch listener

```java
@KafkaListener(topics = "orders", groupId = "batch-group", containerFactory = "batchFactory")
public void consumeBatch(List<OrderEvent> events) {
    System.out.println("Got batch of " + events.size());
    // e.g. repository.saveAll(...)
}
```

You can also receive `List<ConsumerRecord<String, OrderEvent>>`, or `ConsumerRecords<String, OrderEvent>`.

### 23.3 Tuning

- `max.poll.records`: max batch size.
- `fetch.min.bytes` and `fetch.max.wait.ms`: help build bigger batches.
- If one record in the batch fails, throw `BatchListenerFailedException(message, index)` so Spring can retry **from that record** only.

---

# 24. Step 12: Idempotent Producer and Transactions

### 24.1 Why transactions?

Common pattern: **consume → process → produce**. For "exactly once", the consumed offset commit and the produced message must happen **together** (atomic).

```mermaid
flowchart LR
    A[(Input topic)] --> B[Consume]
    B --> C[Process]
    C --> D[Produce to output topic]
    D --> E[Commit input offset]
    subgraph One atomic transaction
        D
        E
    end
```

### 24.2 Enable transactions in Spring

```yaml
spring:
  kafka:
    producer:
      transaction-id-prefix: tx-order-      # Turns on transactions
      acks: all
    consumer:
      isolation-level: read_committed       # Only read committed messages
      enable-auto-commit: false
```

When `transaction-id-prefix` is set, Spring Boot configures a `KafkaTransactionManager` and the listener container starts a transaction for each record, so **offset commit + sends** are atomic.

### 24.3 Example: consume-transform-produce

```java
@Component
public class TransactionalProcessor {

    private final KafkaTemplate<String, PaymentEvent> kafkaTemplate;

    public TransactionalProcessor(KafkaTemplate<String, PaymentEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    @KafkaListener(topics = "orders", groupId = "payment-group")
    public void process(OrderEvent order) {
        // This runs inside a Kafka transaction (started by the listener container)
        PaymentEvent payment = new PaymentEvent(order.orderId(), order.amount(), "PAID");
        kafkaTemplate.send("payments", order.orderId(), payment);
        // If an exception is thrown here, the send is rolled back AND the offset is not committed
    }
}
```

### 24.4 Using `@Transactional` / `executeInTransaction`

```java
// Only for producers (no consumer involved):
kafkaTemplate.executeInTransaction(t -> {
    t.send("orders", "k1", event1);
    t.send("orders", "k2", event2);
    return true;      // commit. If an exception is thrown → abort.
});
```

### 24.5 Important notes

- Transactions give exactly-once **inside Kafka**. If you also write to a **database**, Kafka cannot make the DB part of its transaction.
- For DB + Kafka consistency, use the **Transactional Outbox pattern** (below) or make consumers **idempotent**.

### 24.6 Idempotent consumer pattern

Because at-least-once can deliver duplicates, make processing safe to repeat:

```java
@KafkaListener(topics = "payments", groupId = "ledger-group")
@Transactional
public void consume(PaymentEvent event) {
    // Use the unique event id to detect duplicates
    if (processedRepo.existsById(event.paymentId())) {
        return;                                   // already handled → skip
    }
    ledgerService.apply(event);
    processedRepo.save(new ProcessedEvent(event.paymentId()));
}
```

### 24.7 Transactional Outbox pattern (short)

Problem: "Save order in DB" and "send Kafka message" are two systems → one can succeed while the other fails.

Solution:

```mermaid
flowchart LR
    A[Service] -->|1 single DB transaction| B[(DB: orders + outbox table)]
    B -->|2 poller or CDC e.g. Debezium| C[Outbox relay]
    C -->|3 publish| D[(Kafka)]
```

1. In **one DB transaction**, save the order and a row in an `outbox` table.
2. A separate process (poller or Debezium CDC) reads the outbox and publishes to Kafka.
3. Mark the row as sent. Consumers must be idempotent.

---

# 25. Step 13: Custom Serializers and Deserializers

Use when you do not want JSON (for example, Avro, Protobuf, or a custom binary format).

### 25.1 Custom serializer

```java
public class OrderSerializer implements Serializer<OrderEvent> {

    private final ObjectMapper mapper = new ObjectMapper().registerModule(new JavaTimeModule());

    @Override
    public byte[] serialize(String topic, OrderEvent data) {
        try {
            return data == null ? null : mapper.writeValueAsBytes(data);
        } catch (JsonProcessingException e) {
            throw new SerializationException("Cannot serialize OrderEvent", e);
        }
    }
}
```

### 25.2 Custom deserializer

```java
public class OrderDeserializer implements Deserializer<OrderEvent> {

    private final ObjectMapper mapper = new ObjectMapper().registerModule(new JavaTimeModule());

    @Override
    public OrderEvent deserialize(String topic, byte[] data) {
        try {
            return data == null ? null : mapper.readValue(data, OrderEvent.class);
        } catch (IOException e) {
            throw new SerializationException("Cannot deserialize OrderEvent", e);
        }
    }
}
```

### 25.3 Use them

```yaml
spring:
  kafka:
    producer:
      value-serializer: com.example.kafkademo.serde.OrderSerializer
    consumer:
      value-deserializer: com.example.kafkademo.serde.OrderDeserializer
```

### 25.4 Serialization format comparison

| Format | Size | Schema | Speed | Human readable | Notes |
|--------|------|--------|-------|----------------|-------|
| JSON | Big | No (loose) | Medium | Yes | Easy to start |
| Avro | Small | Yes (Schema Registry) | Fast | No | Great schema evolution |
| Protobuf | Small | Yes | Very fast | No | Strong typing, cross-language |
| String | Varies | No | Fast | Yes | Simple cases |
| Byte array | Varies | No | Fastest | No | Raw data |

### 25.5 Multiple templates with different types

You can create more than one `KafkaTemplate` for different value types:

```java
@Configuration
public class MultiTemplateConfig {

    @Bean
    public ProducerFactory<String, String> stringProducerFactory(KafkaProperties props) {
        Map<String, Object> cfg = props.buildProducerProperties(null);
        cfg.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        return new DefaultKafkaProducerFactory<>(cfg);
    }

    @Bean
    public KafkaTemplate<String, String> stringKafkaTemplate(ProducerFactory<String, String> pf) {
        return new KafkaTemplate<>(pf);
    }
}
```

> Note: when you define your own `KafkaTemplate` beans of a type, Spring Boot's auto-configured template may be created only if no bean of that exact type exists. Use qualifiers (`@Qualifier`) if you have several.

### 25.6 Full manual Java configuration (without YAML)

```java
@Configuration
public class KafkaProducerConfig {

    @Bean
    public ProducerFactory<String, OrderEvent> producerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
        props.put(ProducerConfig.ACKS_CONFIG, "all");
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
        return new DefaultKafkaProducerFactory<>(props);
    }

    @Bean
    public KafkaTemplate<String, OrderEvent> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }
}

@Configuration
@EnableKafka
public class KafkaConsumerConfig {

    @Bean
    public ConsumerFactory<String, OrderEvent> consumerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ConsumerConfig.GROUP_ID_CONFIG, "order-service-group");
        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
        props.put(JsonDeserializer.TRUSTED_PACKAGES, "com.example.kafkademo.model");
        return new DefaultKafkaConsumerFactory<>(props);
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, OrderEvent> kafkaListenerContainerFactory() {
        ConcurrentKafkaListenerContainerFactory<String, OrderEvent> factory =
                new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory());
        factory.setConcurrency(3);
        factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.RECORD);
        return factory;
    }
}
```

> `@EnableKafka` is not needed with Spring Boot auto-configuration, but it is harmless and helps in plain Spring apps.

---

# 26. Step 14: Message Headers and Interceptors

### 26.1 Sending headers

```java
ProducerRecord<String, OrderEvent> record =
        new ProducerRecord<>("orders", event.orderId(), event);
record.headers().add("correlation-id", UUID.randomUUID().toString().getBytes(StandardCharsets.UTF_8));
record.headers().add("source", "web".getBytes(StandardCharsets.UTF_8));
kafkaTemplate.send(record);
```

### 26.2 Reading headers

```java
@KafkaListener(topics = "orders", groupId = "g1")
public void consume(OrderEvent event,
                    @Header(name = "correlation-id", required = false) String correlationId) {
    System.out.println("Correlation: " + correlationId);
}
```

> Spring converts header bytes to `String` for you when you use `@Header` with a String parameter.

### 26.3 Producer interceptor (runs before sending)

```java
public class AuditProducerInterceptor implements ProducerInterceptor<String, Object> {
    @Override
    public ProducerRecord<String, Object> onSend(ProducerRecord<String, Object> record) {
        record.headers().add("sent-at", Instant.now().toString().getBytes());
        return record;
    }
    @Override public void onAcknowledgement(RecordMetadata m, Exception e) {}
    @Override public void close() {}
    @Override public void configure(Map<String, ?> configs) {}
}
```

```yaml
spring:
  kafka:
    producer:
      properties:
        interceptor.classes: com.example.kafkademo.config.AuditProducerInterceptor
```

### 26.4 Record filter (skip records before the listener)

```java
@Bean
public ConcurrentKafkaListenerContainerFactory<String, OrderEvent> filteredFactory(
        ConsumerFactory<String, OrderEvent> cf) {
    var factory = new ConcurrentKafkaListenerContainerFactory<String, OrderEvent>();
    factory.setConsumerFactory(cf);
    // return true to DISCARD the record
    factory.setRecordFilterStrategy(record -> record.value().amount().intValue() < 100);
    return factory;
}
```

### 26.5 Request-reply pattern (`ReplyingKafkaTemplate`)

Kafka is mostly one-way, but Spring supports request/reply:

```mermaid
sequenceDiagram
    participant A as Requester
    participant K as Kafka
    participant B as Replier
    A->>K: Send to "requests" (reply topic header + correlation id)
    K->>B: Deliver request
    B->>K: Send result to "replies" (same correlation id)
    K->>A: Deliver reply
```

Replier side uses `@SendTo`:

```java
@KafkaListener(topics = "requests", groupId = "replier")
@SendTo        // reply goes to the topic set in the reply header
public String handle(String request) {
    return request.toUpperCase();
}
```

Use it sparingly. For synchronous calls, HTTP/gRPC is usually simpler.

---

# 27. Step 15: Securing Kafka (SASL/SSL)

### 27.1 Security layers

| Layer | Meaning | Options |
|-------|---------|---------|
| **Encryption in transit** | Stop people from reading network traffic | SSL/TLS |
| **Authentication** | Prove who you are | SSL client certs, SASL (PLAIN, SCRAM, GSSAPI/Kerberos, OAUTHBEARER) |
| **Authorization** | What you are allowed to do | ACLs (Access Control Lists) |

### 27.2 Spring Boot configuration (SASL_SSL + SCRAM)

```yaml
spring:
  kafka:
    bootstrap-servers: broker1:9093,broker2:9093
    security:
      protocol: SASL_SSL
    ssl:
      trust-store-location: file:/etc/kafka/truststore.jks
      trust-store-password: ${TRUSTSTORE_PASSWORD}
    properties:
      sasl.mechanism: SCRAM-SHA-512
      sasl.jaas.config: >
        org.apache.kafka.common.security.scram.ScramLoginModule required
        username="${KAFKA_USER}" password="${KAFKA_PASSWORD}";
```

### 27.3 Tips

- Never hard-code passwords. Use environment variables or a secrets manager.
- Give each application its own user and only the ACLs it needs (principle of least privilege).
- Example ACL: allow user `orders-app` to **write** to topic `orders`, and user `payments-app` to **read** `orders` with group `payment-group`.

---

# 28. Step 16: Testing Kafka Code

### 28.1 Options

| Approach | Description | Pros | Cons |
|----------|-------------|------|------|
| **EmbeddedKafka** | In-memory Kafka broker started in the test JVM | Fast, no Docker | Not 100% like real Kafka |
| **Testcontainers** | Real Kafka in Docker | Very realistic | Needs Docker, slower |
| **Mocks** | Mock `KafkaTemplate` | Fast unit tests | Does not test real Kafka behavior |

### 28.2 Embedded Kafka test

```java
@SpringBootTest
@EmbeddedKafka(partitions = 1, topics = {"orders"},
        bootstrapServersProperty = "spring.kafka.bootstrap-servers")
class OrderKafkaTest {

    @Autowired private OrderProducer producer;
    @Autowired private TestConsumerCollector collector;   // a bean that stores received messages

    @Test
    void shouldSendAndReceive() throws Exception {
        OrderEvent event = new OrderEvent("o1", "u1", "Phone", 1, new BigDecimal("999"), Instant.now());

        producer.sendOrder(event);

        // wait up to 10 seconds for the listener to receive
        boolean received = collector.getLatch().await(10, TimeUnit.SECONDS);
        assertTrue(received);
        assertEquals("o1", collector.getLastOrder().orderId());
    }
}
```

Test collector:

```java
@Component
public class TestConsumerCollector {
    private final CountDownLatch latch = new CountDownLatch(1);
    private volatile OrderEvent lastOrder;

    @KafkaListener(topics = "orders", groupId = "test-group")
    public void listen(OrderEvent e) { this.lastOrder = e; latch.countDown(); }

    public CountDownLatch getLatch() { return latch; }
    public OrderEvent getLastOrder() { return lastOrder; }
}
```

### 28.3 Testcontainers test

Dependencies: `org.testcontainers:kafka` and `org.testcontainers:junit-jupiter`.

```java
@SpringBootTest
@Testcontainers
class OrderKafkaContainerTest {

    @Container
    static KafkaContainer kafka = new KafkaContainer(DockerImageName.parse("apache/kafka:latest"));

    @DynamicPropertySource
    static void kafkaProps(DynamicPropertyRegistry registry) {
        registry.add("spring.kafka.bootstrap-servers", kafka::getBootstrapServers);
    }

    // ... tests same as above
}
```

> Check the Testcontainers docs for the exact Kafka container class name for your Testcontainers version. Newer versions have `org.testcontainers.kafka.KafkaContainer` for the Apache image.

### 28.4 Use Awaitility instead of `Thread.sleep`

```java
await().atMost(10, TimeUnit.SECONDS).untilAsserted(() ->
        assertEquals(1, repository.count()));
```

### 28.5 Unit test with mocks

```java
@ExtendWith(MockitoExtension.class)
class OrderProducerTest {
    @Mock KafkaTemplate<String, OrderEvent> template;
    @InjectMocks OrderProducer producer;

    @Test
    void sendsWithOrderIdAsKey() {
        when(template.send(anyString(), anyString(), any()))
            .thenReturn(CompletableFuture.completedFuture(null));
        OrderEvent e = new OrderEvent("o1", "u1", "P", 1, BigDecimal.TEN, Instant.now());
        producer.sendOrder(e);
        verify(template).send("orders", "o1", e);
    }
}
```

---

# 29. Step 17: Monitoring and Actuator

### 29.1 Enable Actuator

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics, prometheus
  endpoint:
    health:
      show-details: always
```

Spring Kafka automatically publishes **Micrometer metrics**, such as:

- `kafka.producer.*`, `kafka.consumer.*` (client metrics)
- `spring.kafka.template` timer (send latency)
- `spring.kafka.listener` timer (listener processing time)

Enable timers/observation:

```yaml
spring:
  kafka:
    template:
      observation-enabled: true
    listener:
      observation-enabled: true
```

### 29.2 Key metrics to watch

| Metric | Meaning | Alert when |
|--------|---------|------------|
| **Consumer lag** | How many messages behind the log end | Growing continuously |
| Records consumed rate | Throughput | Drops suddenly |
| Request latency | Time to send / fetch | Increases |
| Error rate | Failed sends / listener exceptions | Above normal |
| Rebalance count | How often group rebalances | Frequent rebalances |
| Under-replicated partitions (broker) | Followers falling behind | Greater than 0 |
| ISR shrinks (broker) | Replica problems | Frequent |
| Disk usage (broker) | Storage | High |

### 29.3 Consumer lag

```
Lag = Log End Offset − Committed Offset
```

```mermaid
flowchart LR
    A["Log End Offset = 1000"] --- B["Committed Offset = 940"]
    B --> C["Lag = 60 messages"]
```

Lag growing = consumers are too slow. Fix by adding consumers (up to partition count), optimizing processing, or increasing partitions.

### 29.4 Tools

- **Kafka UI**, **AKHQ**, **Conduktor** — visual management
- **Prometheus + Grafana** — metrics dashboards
- **Burrow / Kafka Exporter** — consumer lag monitoring
- **Cruise Control** — cluster balancing

---

# 30. Real-World Mini Project: Order → Payment → Notification

We build an event-driven flow with **three consumers** reacting to events.

### 30.1 Architecture

```mermaid
flowchart LR
    U[Client] -->|POST /orders| OS[Order Service]
    OS -->|OrderCreated| T1[(orders)]
    T1 --> PS[Payment Service]
    PS -->|PaymentCompleted / PaymentFailed| T2[(payments)]
    T2 --> NS[Notification Service]
    T2 --> OS
    T1 --> IS[Inventory Service]
    NS -->|send email / SMS| U
    PS -.fail after retries.-> D[(orders.DLT)]
```

### 30.2 Events

```java
public record OrderCreated(String orderId, String userId, String product, int quantity, BigDecimal amount) {}

public record PaymentResult(String orderId, String status, String reason) {}
```

### 30.3 Topics

```java
@Configuration
public class ProjectTopics {
    @Bean NewTopic orders()      { return TopicBuilder.name("orders").partitions(3).replicas(1).build(); }
    @Bean NewTopic payments()    { return TopicBuilder.name("payments").partitions(3).replicas(1).build(); }
    @Bean NewTopic ordersDlt()   { return TopicBuilder.name("orders.DLT").partitions(3).replicas(1).build(); }
}
```

### 30.4 Order Service (producer)

```java
@Service
public class OrderService {

    private final KafkaTemplate<String, Object> kafka;

    public OrderService(KafkaTemplate<String, Object> kafka) { this.kafka = kafka; }

    public String placeOrder(String userId, String product, int qty, BigDecimal amount) {
        String orderId = UUID.randomUUID().toString();
        OrderCreated event = new OrderCreated(orderId, userId, product, qty, amount);

        // key = orderId → all events of this order stay in order
        kafka.send("orders", orderId, event);
        return orderId;
    }
}
```

### 30.5 Payment Service (consumer + producer)

```java
@Component
public class PaymentListener {

    private final KafkaTemplate<String, Object> kafka;

    public PaymentListener(KafkaTemplate<String, Object> kafka) { this.kafka = kafka; }

    @KafkaListener(topics = "orders", groupId = "payment-group")
    public void onOrder(OrderCreated order) {
        PaymentResult result;
        if (order.amount().compareTo(new BigDecimal("100000")) > 0) {
            result = new PaymentResult(order.orderId(), "FAILED", "Amount limit exceeded");
        } else {
            // call payment gateway here...
            result = new PaymentResult(order.orderId(), "SUCCESS", null);
        }
        kafka.send("payments", order.orderId(), result);
    }
}
```

### 30.6 Notification Service (consumer)

```java
@Component
public class NotificationListener {

    @KafkaListener(topics = "payments", groupId = "notification-group")
    public void onPayment(PaymentResult result) {
        if ("SUCCESS".equals(result.status())) {
            System.out.println("📧 Email: Order " + result.orderId() + " confirmed!");
        } else {
            System.out.println("📧 Email: Order " + result.orderId() + " failed: " + result.reason());
        }
    }
}
```

### 30.7 Inventory Service (consumer)

```java
@Component
public class InventoryListener {

    @KafkaListener(topics = "orders", groupId = "inventory-group")
    public void reserve(OrderCreated order) {
        System.out.println("📦 Reserving " + order.quantity() + " x " + order.product());
    }
}
```

### 30.8 Handling mixed types in one topic with `@KafkaHandler`

If a topic has **different event types**, use a class-level listener:

```java
@Component
@KafkaListener(topics = "events", groupId = "multi-type-group")
public class MultiTypeListener {

    @KafkaHandler
    public void handleOrder(OrderCreated e) { ... }

    @KafkaHandler
    public void handlePayment(PaymentResult e) { ... }

    @KafkaHandler(isDefault = true)
    public void handleUnknown(Object o) { ... }
}
```

### 30.9 Saga pattern (short)

For a distributed business process across services, use **Saga**:

- **Choreography**: each service listens to events and reacts (the example above).
- **Orchestration**: a central coordinator tells services what to do.
- On failure, services publish **compensating events** (for example `PaymentFailed` → inventory releases stock).

```mermaid
sequenceDiagram
    participant O as Order
    participant P as Payment
    participant I as Inventory
    O->>P: OrderCreated
    P->>I: PaymentSucceeded
    I-->>O: StockReserved
    Note over P,I: If payment fails, publish PaymentFailed → Order cancels
```

---

# 31. Kafka Streams (Short Intro)

**Kafka Streams** is a Java library to process data in Kafka topics in real time (filter, map, join, aggregate, window).

### 31.1 Concepts

| Term | Meaning |
|------|---------|
| **KStream** | Endless stream of events (each record is independent) |
| **KTable** | Latest value per key (like a table that updates) |
| **GlobalKTable** | A KTable fully copied to every instance |
| **Windowing** | Group events by time (tumbling, hopping, session) |
| **State store** | Local storage (RocksDB) backed by a changelog topic |

### 31.2 Spring Boot example: count orders per user

Dependency:

```xml
<dependency>
    <groupId>org.apache.kafka</groupId>
    <artifactId>kafka-streams</artifactId>
</dependency>
```

```java
@Configuration
@EnableKafkaStreams
public class StreamsConfig {

    @Bean
    public KStream<String, OrderEvent> orderCountStream(StreamsBuilder builder) {
        KStream<String, OrderEvent> orders = builder.stream("orders",
                Consumed.with(Serdes.String(), new JsonSerde<>(OrderEvent.class)));

        orders.groupBy((key, value) -> value.userId(),
                        Grouped.with(Serdes.String(), new JsonSerde<>(OrderEvent.class)))
              .count(Materialized.as("orders-per-user"))
              .toStream()
              .to("orders-per-user-count", Produced.with(Serdes.String(), Serdes.Long()));

        return orders;
    }
}
```

```yaml
spring:
  kafka:
    streams:
      application-id: order-stats-app
      properties:
        default.key.serde: org.apache.kafka.common.serialization.Serdes$StringSerde
```

---

# 32. Kafka Connect and Schema Registry (Short Intro)

### 32.1 Kafka Connect

A framework to move data **into** and **out of** Kafka **without writing code**.

```mermaid
flowchart LR
    DB[(MySQL / Postgres)] -->|Source Connector, e.g. Debezium| K[(Kafka)]
    K -->|Sink Connector| ES[(Elasticsearch / S3 / Data Warehouse)]
```

- **Source connector**: external system → Kafka
- **Sink connector**: Kafka → external system
- Used for **CDC (Change Data Capture)**, data lakes, search indexing.

### 32.2 Schema Registry

A separate service that stores **schemas** (Avro, Protobuf, JSON Schema) for your topics.

Benefits:

- Producers and consumers agree on the data structure.
- **Schema evolution** rules (backward / forward / full compatibility) prevent breaking changes.
- Messages store only a small **schema ID**, not the full schema.

| Compatibility | Meaning |
|---------------|---------|
| BACKWARD | New schema can read old data (safe to upgrade consumers first) |
| FORWARD | Old schema can read new data (safe to upgrade producers first) |
| FULL | Both |

---

# 33. Performance Tuning

### 33.1 Producer tuning

| Goal | Settings |
|------|----------|
| **High throughput** | Bigger `batch.size` (64–128 KB), `linger.ms=10–50`, `compression.type=lz4/zstd`, more partitions |
| **Low latency** | `linger.ms=0`, smaller batches, `acks=1` (if loss is OK) |
| **Max durability** | `acks=all`, `enable.idempotence=true`, topic `min.insync.replicas=2`, replication factor 3 |

### 33.2 Consumer tuning

| Goal | Settings |
|------|----------|
| Higher throughput | Batch listener, larger `fetch.min.bytes`, `max.poll.records`, more consumers/threads |
| Avoid rebalances | Tune `max.poll.interval.ms`, lower `max.poll.records` if processing is slow, static membership, cooperative assignor |
| Low latency | `fetch.min.bytes=1`, small `fetch.max.wait.ms` |

### 33.3 Broker/topic tuning (overview)

- Use **SSD** or fast disks; give the OS plenty of **page cache** memory.
- Keep replication factor 3, `min.insync.replicas=2`.
- Disable unclean leader election (`unclean.leader.election.enable=false`).
- Choose retention based on storage and replay needs.
- Spread partitions evenly across brokers.

### 33.4 Application tips

- Do **not** do slow blocking work in the listener thread; or use more threads/partitions.
- Use **virtual threads** in Spring Boot 3.2+ (Java 21) for blocking I/O-heavy listeners if appropriate (check Spring Kafka docs for listener container thread support in your version).
- Keep messages **small** (a few KB). For big files, store them elsewhere (S3) and send a **reference**.
- Reuse the same `KafkaTemplate` (it is thread-safe).

---

# 34. Anti-Patterns and Common Mistakes

> ⚠️ **Anti-Pattern 1: Using Kafka as a database for everything**
> Kafka is a log, not a query engine. You cannot easily search by field. Use a database (or Kafka Streams state stores) for queries.

> ⚠️ **Anti-Pattern 2: Auto-commit with slow processing**
> `enable.auto.commit=true` can commit offsets before work finishes → **lost messages**. Use Spring's ack modes.

> ⚠️ **Anti-Pattern 3: No keys when ordering matters**
> Without a key, messages for the same entity may reach different partitions → out-of-order processing.

> ⚠️ **Anti-Pattern 4: More consumers than partitions**
> Extra consumers sit idle. Increase partitions or lower consumers.

> ⚠️ **Anti-Pattern 5: Too few partitions at the start**
> You cannot reduce partitions, and adding partitions changes key-to-partition mapping. Plan ahead.

> ⚠️ **Anti-Pattern 6: Infinite retries on a poison message**
> One bad message blocks the partition forever. Use `ErrorHandlingDeserializer`, backoff limits and a Dead Letter Topic.

> ⚠️ **Anti-Pattern 7: Slow listener → rebalance storms**
> If processing exceeds `max.poll.interval.ms`, the consumer is kicked out and the message is re-delivered to another consumer → duplicates and loops. Reduce `max.poll.records` or speed up processing.

> ⚠️ **Anti-Pattern 8: Ignoring duplicates**
> At-least-once means duplicates **will** happen. Make consumers idempotent.

> ⚠️ **Anti-Pattern 9: Huge messages**
> Messages of several MB hurt performance. Send references instead.

> ⚠️ **Anti-Pattern 10: Trusting all packages in JSON deserializer**
> `spring.json.trusted.packages: "*"` is a security risk (deserialization attacks). Limit it to your model packages.

> ⚠️ **Anti-Pattern 11: `acks=0` or `acks=1` for important data**
> Data can be lost. Use `acks=all`.

> ⚠️ **Anti-Pattern 12: Replication factor 1 in production**
> One broker failure = data loss. Use 3.

> ⚠️ **Anti-Pattern 13: Changing event schemas carelessly**
> Removing/renaming fields breaks consumers. Use schema evolution rules, add optional fields only, or version your events.

> ⚠️ **Anti-Pattern 14: Writing to DB and Kafka separately without a plan**
> One may succeed and the other fail. Use the Outbox pattern or idempotent flows.

> ⚠️ **Anti-Pattern 15: Using `Thread.sleep` in a listener**
> Blocks the poll loop. Use `nack` with a duration, or `@RetryableTopic`.

> ⚠️ **Anti-Pattern 16: Creating one `KafkaTemplate` or producer per request**
> Producers are heavy and thread-safe. Reuse one.

> ⚠️ **Anti-Pattern 17: Wrong `advertised.listeners`**
> Clients connect to bootstrap, then Kafka tells them the advertised address. If wrong, you see "connection refused" or timeouts even though the broker is up (very common in Docker).

---

# 35. Quick-Reference Summary Tables

### 35.1 Concept cheat sheet

| Concept | One-line meaning |
|---------|------------------|
| Broker | A Kafka server |
| Cluster | Group of brokers |
| Topic | Named stream of messages |
| Partition | Ordered log, unit of parallelism |
| Offset | Position of a message in a partition |
| Producer | Sends messages |
| Consumer | Reads messages |
| Consumer group | Consumers sharing the work; each partition → one consumer in the group |
| Replication factor | Number of copies of a partition |
| Leader / Follower | Active copy / backup copies |
| ISR | Replicas in sync with the leader |
| Retention | How long messages are kept |
| Compaction | Keep only the latest value per key |
| Lag | How far a consumer is behind |
| Rebalance | Reassigning partitions in a group |
| KRaft | Kafka's built-in metadata management (replaces ZooKeeper) |

### 35.2 Spring Kafka cheat sheet

| Task | Code / Setting |
|------|----------------|
| Add dependency | `org.springframework.kafka:spring-kafka` |
| Set broker | `spring.kafka.bootstrap-servers` |
| Create topic | `@Bean NewTopic` + `TopicBuilder` |
| Send | `kafkaTemplate.send(topic, key, value)` |
| Receive | `@KafkaListener(topics=..., groupId=...)` |
| JSON | `JsonSerializer` / `JsonDeserializer` + `trusted.packages` |
| Safe bad JSON | `ErrorHandlingDeserializer` |
| Parallel threads | `spring.kafka.listener.concurrency` or `concurrency=` |
| Manual commit | `ack-mode: manual` + `Acknowledgment` |
| Retry blocking | `DefaultErrorHandler` + `BackOff` |
| Retry non-blocking | `@RetryableTopic` |
| Dead letter | `DeadLetterPublishingRecoverer` |
| Batch | `factory.setBatchListener(true)` + `List<...>` parameter |
| Transactions | `spring.kafka.producer.transaction-id-prefix` + `isolation-level: read_committed` |
| Start/stop listener | `KafkaListenerEndpointRegistry` |
| Test | `@EmbeddedKafka` or Testcontainers |

### 35.3 Producer `acks` summary

| acks | Durability | Speed |
|------|-----------|-------|
| 0 | None | Fastest |
| 1 | Leader only | Fast |
| all | All ISR | Slowest, safest |

### 35.4 Ack mode summary

| AckMode | Commit time |
|---------|-------------|
| RECORD | After each record |
| BATCH | After each poll batch |
| TIME / COUNT / COUNT_TIME | By time / count |
| MANUAL | When you call `acknowledge()` (batched) |
| MANUAL_IMMEDIATE | Immediately on `acknowledge()` |

### 35.5 Delivery semantics summary

| Semantics | Producer | Consumer |
|-----------|----------|----------|
| At most once | `acks=0/1`, no retries | Commit before process |
| At least once | `acks=all`, retries | Commit after process |
| Exactly once | Idempotence + transactions | `read_committed` + transactional commit |

### 35.6 Common errors and fixes

| Error | Likely cause | Fix |
|-------|--------------|-----|
| `Connection to node -1 could not be established` | Wrong bootstrap server or listener config | Check `bootstrap-servers`, `advertised.listeners`, firewall |
| `LEADER_NOT_AVAILABLE` | Topic just created / broker not ready | Retry; ensure topic exists |
| `UnknownTopicOrPartitionException` | Topic missing and auto-create off | Create the topic |
| `IllegalArgumentException: The class '...' is not in the trusted packages` | JSON deserializer security | Set `spring.json.trusted.packages` |
| `ClassNotFoundException` on `__TypeId__` | Different class names across apps | Use type mapping or `use.type.headers=false` + default type |
| `CommitFailedException` / rebalance loop | Processing took too long | Lower `max.poll.records` or raise `max.poll.interval.ms` |
| `RecordTooLargeException` | Message too big | Reduce size or raise size limits |
| `NotEnoughReplicasException` | ISR < `min.insync.replicas` | Bring replicas back |
| Consumer receives nothing | `auto-offset-reset=latest` with new group; wrong topic; wrong group | Use `earliest`, check names |
| Messages out of order | No key, or multiple partitions without key | Use key; check retries/idempotence |

---

# 36. Practice Q&A

**Q1. What is a Kafka topic and a partition?**
A topic is a named stream of messages. It is split into partitions, which are ordered, append-only logs. Partitions allow parallel reading and writing.

**Q2. Is order guaranteed in Kafka?**
Only **inside a single partition**. To keep related messages ordered, send them with the same key so they go to the same partition.

**Q3. How does a producer choose a partition?**
If a partition is given, it uses that. If a key is given, it uses `hash(key) % partitions`. If neither, it uses the sticky partitioner to spread batches evenly.

**Q4. What is a consumer group?**
A set of consumers with the same `group.id` that share the partitions of a topic. Each partition is consumed by only one consumer in the group. Different groups each receive all messages.

**Q5. What happens if there are more consumers than partitions in a group?**
The extra consumers stay idle.

**Q6. What is an offset and where is it stored?**
It is the position of a message in a partition. Committed offsets are stored in the internal topic `__consumer_offsets`.

**Q7. Difference between `earliest` and `latest` for `auto.offset.reset`?**
`earliest` starts from the oldest available message; `latest` starts from new messages only. It applies only when the group has no valid committed offset.

**Q8. Explain `acks=all` and `min.insync.replicas`.**
`acks=all` makes the leader wait until all in-sync replicas have the message. `min.insync.replicas` is the minimum number of in-sync replicas required for a write to succeed. Together (RF=3, min ISR=2) they protect against losing data when one broker fails.

**Q9. How do you avoid duplicate messages from the producer?**
Enable `enable.idempotence=true` (producer ID + sequence numbers). For consumers, make processing idempotent using unique event IDs.

**Q10. What is a rebalance and why is it bad?**
It is the reassignment of partitions when group membership changes. During it, consumers may pause. Frequent rebalances reduce throughput. Reduce them with static membership, cooperative assignor, and by keeping processing within `max.poll.interval.ms`.

**Q11. What is the difference between `RECORD` and `BATCH` ack mode?**
`RECORD` commits after each record; `BATCH` commits after all records from one poll. `BATCH` is faster but may reprocess more records after a crash.

**Q12. How does Spring Kafka retry failed messages?**
`DefaultErrorHandler` with a `BackOff` retries in place (blocking). `@RetryableTopic` sends the message to retry topics with delays (non-blocking). After retries, a `DeadLetterPublishingRecoverer` or DLT handler takes the message.

**Q13. What is a Dead Letter Topic?**
A special topic where messages that fail all retries are stored, so they can be inspected or reprocessed without blocking the main flow.

**Q14. How can you get exactly-once semantics with Spring Kafka?**
Set `transaction-id-prefix` on the producer, use `isolation-level: read_committed` on consumers, and process in a consume-transform-produce flow so the consumer offset commit and produced messages are in one transaction. For database operations, use idempotent consumers or the Outbox pattern.

**Q15. Why use `ErrorHandlingDeserializer`?**
If a message cannot be deserialized, the consumer would fail on every poll and get stuck. This wrapper catches the error and passes it to the error handler so the record can be skipped or sent to a DLT.

**Q16. How do you scale consumers in Spring Boot?**
Run more instances with the same `group-id`, or set `concurrency` on the listener. The maximum useful parallelism equals the number of partitions.

**Q17. What is consumer lag and how do you reduce it?**
Lag is the log-end offset minus the committed offset. Reduce it by adding consumers/partitions, speeding up processing, using batch processing, or tuning fetch settings.

**Q18. Kafka vs RabbitMQ — when to choose which?**
Choose Kafka for high throughput, event streaming, replay, and many independent consumers. Choose RabbitMQ for flexible routing, task queues, and per-message acknowledgment with lower volume.

**Q19. What is log compaction?**
A cleanup policy that keeps only the latest record for each key, useful for "current state" topics.

**Q20. What is the Outbox pattern and why is it used?**
It solves the dual-write problem. The service writes the business data and an outbox row in one DB transaction. A separate relay publishes the outbox row to Kafka. This ensures that the DB and Kafka stay consistent.

**Q21. Why should `spring.json.trusted.packages` not be `*` in production?**
Because JSON deserialization can instantiate arbitrary classes, which can be a security risk. Limit it to your own model packages.

**Q22. What happens if the broker leader of a partition fails?**
The controller elects a new leader from the in-sync replicas. Producers and consumers refresh metadata and continue with the new leader.

**Q23. Can you decrease the number of partitions?**
No. You can only increase them, and doing so changes the key-to-partition mapping for new messages.

**Q24. What is `linger.ms`?**
The time the producer waits to collect more records into a batch before sending. A small value (like 10 ms) improves throughput with a tiny latency cost.

**Q25. How do you read old messages again?**
Use a new consumer group with `auto-offset-reset=earliest`, reset offsets with `kafka-consumer-groups.sh --reset-offsets`, or use `seek` methods in `ConsumerSeekAware`. Messages must still be within the retention period.

---

## Learning Path Suggestion

1. Understand theory (sections 1–8).
2. Run Kafka locally and use the CLI (sections 9–10).
3. Build producer + consumer with Spring Boot (sections 12–17).
4. Learn keys, groups, offsets (sections 18–20).
5. Learn error handling and retries (sections 21–22).
6. Learn batches, transactions, serialization (sections 23–25).
7. Learn testing, security, monitoring (sections 27–29).
8. Build the mini project (section 30).
9. Explore Kafka Streams, Connect, Schema Registry (sections 31–32).

---

*End of the tutorial.*