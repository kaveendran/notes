# LAB 06 — Persistence & High Availability

## Goal
Prove durability with RDB + AOF, set up primary/replica replication, watch automatic failover with Sentinel, and shard with Redis Cluster. By the end you'll know which topology to choose and why.

---

## Part A — Persistence (RDB + AOF)

### A1: Inspect current config
```redis
CONFIG GET save              # RDB snapshot triggers, e.g. "3600 1 300 100 60 10000"
CONFIG GET appendonly        # yes/no
CONFIG GET appendfsync       # everysec / always / no
CONFIG GET dir               # where the files live
```

### A2: RDB snapshot
```redis
SET durable:1 "value"
BGSAVE                        # background snapshot (forks, non-blocking)
LASTSAVE                      # unix time of last successful save
```
```bash
docker exec redis ls -lh /data        # see dump.rdb
```

### A3: Enable AOF and prove ≤1s durability
```redis
CONFIG SET appendonly yes
CONFIG SET appendfsync everysec
SET durable:2 "survives restart"
```
```bash
docker restart redis
docker exec -it redis redis-cli GET durable:2     # → "survives restart"
docker exec redis ls -lh /data                     # appendonlydir/ present
BGREWRITEAOF                                        # compact the AOF
```

### A4: Durability trade-off table

| Setting | Max data loss on crash | Throughput |
|---------|------------------------|------------|
| RDB only (`save 900 1`) | up to 15 min | highest |
| AOF `everysec` (recommended) | ≤ 1 second | high |
| AOF `always` | ~0 (fsync per write) | lowest |
| Both RDB + AOF | ≤ 1s + fast restart/backup | balanced (**use this**) |

---

## Part B — Replication (read scaling + redundancy)

Run a primary and a replica with Docker:
```bash
docker network create redisnet
docker run -d --name r-primary --network redisnet redis:7-alpine \
  redis-server --appendonly yes
docker run -d --name r-replica --network redisnet redis:7-alpine \
  redis-server --replicaof r-primary 6379
```
```bash
# Write to primary
docker exec r-primary redis-cli SET k1 "hello"
# Read from replica — replicated automatically
docker exec r-replica  redis-cli GET k1            # "hello"
# Replica is read-only:
docker exec r-replica  redis-cli SET k2 "x"        # (error) READONLY
# Inspect:
docker exec r-primary redis-cli INFO replication   # connected_slaves:1
docker exec r-replica  redis-cli INFO replication   # role:slave, master_link_status:up
```
> Replication is **async** → a replica can lag; a primary crash can lose the un-replicated tail. Replication alone gives redundancy but **no automatic failover** — that's Sentinel's job.

---

## Part C — Sentinel (automatic failover)

`sentinel.conf`:
```
port 26379
sentinel monitor mymaster r-primary 6379 2     # quorum = 2
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 10000
```
Run 3 sentinels (odd number for quorum), then simulate failure:
```bash
docker stop r-primary
# Within ~5s, sentinels detect the outage, elect a new primary, promote the replica.
docker exec <sentinel> redis-cli -p 26379 SENTINEL get-master-addr-by-name mymaster
# → returns the NEW primary's address; clients reconnect there.
```
**Clients** connect *through* Sentinel (ask it for the current master) rather than hardcoding a host.
```python
from redis.sentinel import Sentinel
sentinel = Sentinel([("localhost", 26379)], socket_timeout=0.5)
master = sentinel.master_for("mymaster", decode_responses=True)
master.set("k", "v")                # always routed to the current primary
```

---

## Part D — Redis Cluster (sharding for scale)

When data or write throughput exceeds one node, shard across the **16384 hash slots**.
```bash
# Quickest path: redis-cli --cluster create with 6 nodes (3 primaries + 3 replicas)
redis-cli --cluster create \
  127.0.0.1:7000 127.0.0.1:7001 127.0.0.1:7002 \
  127.0.0.1:7003 127.0.0.1:7004 127.0.0.1:7005 \
  --cluster-replicas 1
```
```redis
CLUSTER INFO
CLUSTER NODES
CLUSTER KEYSLOT user:1042          # which slot does this key hash to?
```
### Hash tags — co-locate related keys in the same slot
Multi-key ops (`MGET`, transactions, Lua over multiple keys) require all keys in **one slot**:
```redis
SET user:{1042}:profile "..."      # only "1042" inside {} is hashed
SET user:{1042}:cart    "..."      # → same slot as :profile  ✅
MGET user:{1042}:profile user:{1042}:cart    # works (same slot)
```

---

## Topology decision

| Question | Standalone | Sentinel | Cluster |
|----------|:---------:|:--------:|:-------:|
| Dataset fits one node's RAM? | ✅ | ✅ | ❌ (too big) |
| Need automatic failover / HA? | ❌ | ✅ | ✅ |
| Need to scale writes horizontally? | ❌ | ❌ | ✅ |
| Operational complexity | Lowest | Medium | Highest |
| Multi-key ops across all keys | ✅ | ✅ | ⚠️ same-slot only |

---

## Checkpoint
- [ ] Triggered `BGSAVE` and located `dump.rdb`
- [ ] Enabled AOF and proved a key survived a restart
- [ ] Can state the data-loss window for RDB vs AOF `everysec` vs `always`
- [ ] Set up primary + replica; confirmed replication and read-only replica
- [ ] Triggered a Sentinel failover and connected a client via Sentinel
- [ ] Created a cluster, found a key's slot, co-located keys with a hash tag
- [ ] Can choose Standalone vs Sentinel vs Cluster for a given requirement

→ Next: `PROJECT_AGENT_BACKPLANE.md` — put it all together.
