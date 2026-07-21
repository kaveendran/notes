# Month 5 — Kafka: Real-Time Streaming

**Why:** Kafka appears in ~25% of data engineering job postings and represents the highest-paying data sub-skill. Senior Kafka engineers can name their price.

---

## Week 1 — Kafka Architecture (The Mental Model)

### Core Concepts
- **Broker:** A Kafka server. A cluster has multiple brokers.
- **Topic:** A named stream of records. Like a table, but append-only and ordered.
- **Partition:** Topics are split into partitions. Each partition is an ordered, immutable log.
- **Offset:** Position of a message within a partition. Consumers track their own offset.
- **Producer:** Writes messages to topics. Can choose which partition (round-robin, key-based, custom).
- **Consumer:** Reads messages from topics by polling.
- **Consumer Group:** Multiple consumers cooperating. Each partition assigned to one consumer per group.
- **Replication:** Each partition has a leader + N replicas. Leader handles reads/writes. Replicas are standby.
- **ZooKeeper / KRaft:** ZooKeeper was the old metadata store. KRaft (Kafka Raft) is the new built-in replacement. Learn KRaft — it's the current standard.

### Key Design Decisions to Understand
- Why Kafka is fast: sequential disk I/O, zero-copy (sendfile syscall), batching
- Why partitions enable parallelism: more partitions = more consumers can work in parallel
- Why partition count matters: can only scale up, never down. Choose carefully.
- Retention: Kafka stores messages for a configured time (default 7 days). Not just a queue.

### Resource
- *Kafka: The Definitive Guide* — free PDF from Confluent: https://www.confluent.io/resources/kafka-the-definitive-guide/
- Confluent blog: https://www.confluent.io/blog/

### Practice Tasks
- [ ] Set up a local Kafka cluster with Docker Compose (use Confluent's docker-compose or Bitnami)
- [ ] Create a topic with 3 partitions, replication factor 1 (local only)
- [ ] Write a Python producer that sends 1000 messages using `confluent-kafka`
- [ ] Write a Python consumer that reads from the beginning
- [ ] Observe: which messages go to which partition when using key-based routing

### Done When
- [ ] Can draw the Kafka architecture (brokers, topics, partitions, producers, consumers) from memory
- [ ] Understand why adding more consumers than partitions does nothing

---

## Week 2 — Producers, Consumers, and Schema Registry

### What to Learn
**Producers:**
- `acks`: 0 (fire and forget), 1 (leader only), `all` (all replicas) — tradeoffs
- `retries` and `retry.backoff.ms`
- `batch.size` and `linger.ms`: batching for throughput
- `compression.type`: snappy, lz4, gzip — when each makes sense
- Idempotent producers: `enable.idempotence=true` — prevents duplicate messages on retry

**Consumers:**
- `auto.offset.reset`: `earliest` vs `latest`
- Manual offset commit: `commit_sync()` vs `commit_async()` — when to use each
- Consumer lag: the gap between latest offset and consumer offset. This is your health metric.
- Rebalancing: what happens when a consumer joins or leaves a group

**Schema Registry:**
- Why schemas matter: producers and consumers must agree on message format
- Avro vs Protobuf vs JSON Schema: Avro is most common in Kafka ecosystems
- Schema evolution: backward vs forward vs full compatibility
- `confluent-kafka` with Schema Registry: serializers and deserializers

### Practice Tasks
- [ ] Set up Confluent Schema Registry locally
- [ ] Write an Avro schema for an e-commerce order event
- [ ] Producer serializes orders to Avro. Consumer deserializes correctly.
- [ ] Evolve the schema (add a new optional field). Verify backward compatibility.
- [ ] Monitor consumer lag using `kafka-consumer-groups.sh`

### Done When
- [ ] Know why `acks=all` is important for financial data
- [ ] Can explain schema evolution and why it matters

---

## Week 3 — Kafka Streams + ksqlDB

### What to Learn
**Kafka Streams (Java library, but understand the concepts):**
- KStream vs KTable: stream of events vs changelog (current state)
- Stateless operations: `filter`, `map`, `flatMap`
- Stateful operations: `groupBy`, `aggregate`, `windowedBy`
- Joining streams: stream-stream, stream-table
- State stores: RocksDB-backed local state

**ksqlDB (SQL interface over Kafka Streams):**
- Streams vs Tables in ksqlDB
- `CREATE STREAM`, `CREATE TABLE`, `CREATE STREAM AS SELECT`
- Push queries (continuous) vs pull queries (point-in-time)
- Aggregations with windowing: tumbling, hopping, session windows
- Joining streams in SQL

### Practice Tasks
- [ ] Set up ksqlDB locally
- [ ] Create a stream from your order topic
- [ ] Write a windowed aggregation: total orders per 5-minute tumbling window
- [ ] Create a table of current customer order counts (running total)
- [ ] Join the orders stream with a customer table

### Done When
- [ ] Understand the difference between KStream and KTable
- [ ] Have a running ksqlDB query that aggregates events in real time

---

## Week 4 — Production Kafka: Reliability + Monitoring

### What to Learn
- **Exactly-once semantics (EOS):** Transactions API, `transactional.id`, idempotent producers + transactions
- **Consumer group rebalancing:** cooperative rebalancing vs eager rebalancing
- **Topic design patterns:** event-carried state transfer, event sourcing, CQRS with Kafka
- **Monitoring metrics to know:**
  - `UnderReplicatedPartitions` (should be 0)
  - `OfflinePartitionsCount` (should be 0)
  - Consumer lag per consumer group
  - Producer request rate + error rate
  - Broker disk usage, network throughput
- **Kafka on Kubernetes:** Strimzi operator — how to deploy a production cluster on K8s
- **Kafka Connect:** source and sink connectors for integrating with external systems

### Practice Tasks
- [ ] Deploy Kafka on Minikube using the Strimzi operator
- [ ] Set up Kafka Connect with a FileStream source connector (simple, just to understand the pattern)
- [ ] Write a transactional producer (exactly-once guarantees)
- [ ] Set up JMX metrics export and view broker metrics in a dashboard

### Done When
- [ ] Strimzi Kafka cluster running on Kubernetes
- [ ] Can explain exactly-once semantics and when you need them

---

## Month 5 Milestone

**A real-time order processing pipeline:**
- Kafka on Kubernetes (Strimzi)
- Python producer generating simulated e-commerce order events with Avro serialization
- ksqlDB aggregating: orders per minute per product category
- Python consumer persisting enriched events to PostgreSQL
- Consumer lag visible in a monitoring dashboard

Put this on GitHub with a docker-compose for local development and Kubernetes manifests for production deployment.
