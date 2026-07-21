# Month 6 — Lakehouse Architecture: Iceberg + Spark + Delta Lake

**Why:** The lakehouse pattern has replaced the data warehouse + data lake split. Iceberg and Delta Lake are the table formats powering it. Spark is the compute engine. This is the backbone of every modern data platform.

---

## Week 5 — Apache Iceberg

### The Problem Iceberg Solves
Traditional data lakes (files on S3/GCS) had no concept of transactions, schema evolution, or efficient querying. You had raw files with no guarantees. Iceberg adds a metadata layer that gives you:
- ACID transactions on object storage
- Schema evolution without rewriting data
- Time travel: query data as it was at any point in time
- Partition evolution: change partitioning without rewriting data
- Hidden partitioning: users don't need to know partition columns

### Core Concepts
- **Snapshot:** A point-in-time view of the table. Each write creates a new snapshot.
- **Manifest file:** Lists data files belonging to a snapshot + their statistics (min/max per column)
- **Metadata file:** Points to the current snapshot and snapshot history
- **Data files:** Actual Parquet/ORC/Avro files on object storage
- **Partition spec:** How data is partitioned (by day, by category, etc.)
- **Sort order:** How data is physically sorted within files

### Key Operations
```sql
-- Time travel
SELECT * FROM orders FOR SYSTEM_TIME AS OF '2024-01-01 00:00:00';
SELECT * FROM orders FOR VERSION AS OF 12345;

-- Schema evolution (non-breaking)
ALTER TABLE orders ADD COLUMN discount DECIMAL(5,2);

-- Partition evolution (without rewriting)
ALTER TABLE orders SET PARTITION SPEC (days(order_date), category);

-- Expire old snapshots (reclaim storage)
CALL system.expire_snapshots('orders', TIMESTAMP '2024-01-01 00:00:00');
```

### Resource
- Apache Iceberg docs: https://iceberg.apache.org/docs/latest/
- Iceberg community Slack (active, engineers are responsive)

### Practice Tasks
- [ ] Set up an Iceberg table using PyIceberg + local filesystem catalog
- [ ] Insert data, update a row, delete a row — verify ACID behavior
- [ ] Time-travel: query a previous snapshot after an update
- [ ] Evolve the schema (add a column). Verify old data still readable.
- [ ] Set up compaction: merge small files into larger ones

### Done When
- [ ] Understand what a snapshot is and how time travel works
- [ ] Can explain Iceberg vs Parquet (Iceberg IS NOT a file format — it's a table format ON TOP of Parquet)

---

## Week 6 — Delta Lake + Databricks

### Delta Lake Core Concepts
- Delta Lake is the Databricks-native lakehouse table format (similar to Iceberg but different lineage)
- `_delta_log/`: the transaction log directory. Every write appends a JSON entry here.
- ACID transactions: guaranteed by the transaction log
- Time travel: `RESTORE TABLE orders TO VERSION AS OF 5`
- `OPTIMIZE`: compacts small files into larger Parquet files
- `Z-ORDER`: colocates related data within files for faster queries on high-cardinality columns
- `VACUUM`: removes old files no longer referenced by any snapshot (careful: disables time travel past retention period)

### When to Use Delta vs Iceberg
- **Delta Lake:** Databricks ecosystem, Spark-heavy workflows, Unity Catalog integration
- **Iceberg:** Multi-engine (Spark + Flink + Trino + DuckDB + Snowflake), more open ecosystem
- **Practical reality:** Both are valid. Know both. Most companies standardizing on Iceberg for openness.

### Practice Tasks
- [ ] Set up Databricks Community Edition (free)
- [ ] Load a dataset into a Delta table
- [ ] Run OPTIMIZE + ZORDER on a large-ish table. Compare query time before and after.
- [ ] Use time travel to restore a table to a previous version
- [ ] Run VACUUM and understand what it deletes

### Done When
- [ ] Understand the `_delta_log` transaction log mechanism
- [ ] Know when to use OPTIMIZE vs ZORDER vs VACUUM

---

## Week 7 — Apache Spark at Depth

### What to Learn
**Spark Architecture:**
- Driver vs Executors: driver is the coordinator, executors do the work
- DAG execution: Spark builds a logical plan → optimizes → physical plan → executes
- Stages and tasks: a stage is a set of transformations between shuffles; a task is one partition of a stage
- Shuffles: the most expensive operation in Spark. Triggered by: join, groupBy, distinct, repartition
- Lazy evaluation: transformations build a DAG, actions trigger execution

**DataFrame API:**
- Transformations: `select`, `filter`, `withColumn`, `groupBy`, `agg`, `join`
- Window functions in Spark: `Window.partitionBy().orderBy()`
- Broadcast joins: when one side is small, broadcast it to all executors to avoid shuffle
- Partitioning: `repartition()` vs `coalesce()` — when to use each

**Performance Tuning:**
- `spark.sql.shuffle.partitions`: default is 200, tune based on data size
- Data skew: one partition has much more data than others. Solutions: salting, AQE
- Adaptive Query Execution (AQE): automatically optimizes at runtime (Spark 3+)
- Predicate pushdown: Spark pushes filters to data source to reduce reads
- Columnar storage: why Parquet is much faster than CSV for analytics

**Structured Streaming:**
- Micro-batch vs continuous processing
- Source: Kafka, files, sockets
- Sink: Iceberg/Delta, Kafka, console, foreach
- Watermarking: handling late-arriving data
- Checkpointing: fault tolerance and exactly-once semantics

### Practice Tasks
- [ ] Read a 1GB Parquet file with Spark. Understand the execution plan with `.explain()`
- [ ] Write a Spark job that joins two large tables. Optimize it (broadcast the small one).
- [ ] Identify and fix a skewed join (use salting or AQE)
- [ ] Write a Spark Structured Streaming job: read from Kafka, process, write to Iceberg

### Done When
- [ ] Can read a Spark execution plan and identify shuffles
- [ ] Know what AQE does and why it matters

---

## Week 8 — Full Streaming Pipeline Integration

### Build the Month 6 Milestone

**Architecture:**
```
Kafka (from Month 5)
  → Spark Structured Streaming consumer
      → Writes to Apache Iceberg table (on local MinIO / S3)
          → dbt reads from Iceberg, builds analytics models in Snowflake
              → Final dashboards in Snowflake
```

**Steps:**
1. Kafka topic producing order events (from Month 5 pipeline)
2. Spark Structured Streaming reads from Kafka
3. Applies transformations (parse Avro, enrich with static dimension data)
4. Writes enriched events to Iceberg table (use MinIO locally as S3-compatible storage)
5. dbt model reads from Iceberg: daily order summaries, top products, customer LTV
6. dbt tests validate the output
7. Simple Snowflake dashboard or dbt docs as the final layer

### Practice Tasks
- [ ] Spark Structured Streaming reading from Kafka — working
- [ ] Writing to Iceberg table on MinIO — working
- [ ] Verify time travel on the Iceberg table works
- [ ] dbt model reading from Iceberg and building aggregations — working
- [ ] dbt tests all passing
- [ ] Document the full architecture in a README with diagram

---

## Month 6 Milestone

**Complete streaming data platform:**
- Kafka → Spark Streaming → Iceberg → dbt → Analytics Layer
- Real-time data landing in the lakehouse
- Historical queries via time travel
- Automated data quality via dbt tests

This is the data engineering layer of your capstone. Next: the ML layer on top of it.

---

## Next: ML Engineering Deep Dive
→ [[../ML_ENG/LLM_ENGINEERING]]
