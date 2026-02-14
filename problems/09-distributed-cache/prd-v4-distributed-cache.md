## PRD – Distributed Cache V4 (Replication)

### 1. Summary

Add **replication** to the cache cluster so data is stored on multiple nodes, improving availability and read performance.

### 2. Goals

- **Replicate data** across multiple nodes.
- Improve **read performance** by serving reads from nearby replicas.
- Increase **availability** (data available even if some nodes fail).

### 3. Non-goals

- No automatic failover or leader election yet (that comes in V5).
- No cross-region replication (focus on single-region replication).

### 4. New/Updated Functional Requirements (on top of V1–V3)

- **Data Replication**
  - Each key is replicated to multiple nodes:
    - primary node (owner),
    - replica nodes (backups).
  - Configurable replication factor (e.g., 3 replicas per key).

- **Write Propagation**
  - When key is written:
    - write to primary node,
    - propagate write to replica nodes,
    - confirm write after replication (configurable consistency level).

- **Read from Replicas**
  - Reads can be served from:
    - primary node (strong consistency),
    - replica nodes (eventual consistency, better performance).
  - Support read preference (primary vs replica).

- **Replication Consistency**
  - Support consistency levels:
    - **strong**: read from primary (always consistent),
    - **eventual**: read from replica (may be slightly stale).
  - Replicas eventually catch up with primary.

- **Replica Management**
  - Handle replica failures:
    - detect failed replicas,
    - create new replicas to maintain replication factor.
  - Rebalance replicas when nodes added/removed.

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Replication should not significantly slow down writes.
  - Reads from replicas should be fast.

- **Consistency**
  - Strong consistency reads always return latest data.
  - Eventual consistency reads may return slightly stale data (acceptable for cache).

- **Availability**
  - Data available as long as at least one replica is up.
  - Handle node failures gracefully.

### 6. Success Metrics

- Replication improves read performance (reads from nearby replicas).
- System handles node failures without data loss (if replication factor maintained).
- Write performance remains acceptable with replication.

### 7. Open Questions (for you to decide)

- How do you ensure consistency between primary and replicas?
- What happens if primary node fails (who becomes new primary)?
- How do you handle network partitions between nodes?
