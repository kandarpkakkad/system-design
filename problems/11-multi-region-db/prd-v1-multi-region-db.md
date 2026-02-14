## PRD – Multi-region Database V1 (Single Leader Replication)

### 1. Summary

Design a **database replication system** with a single primary/leader node that replicates data to multiple secondary/replica nodes in different regions for read scalability and disaster recovery.

### 2. Goals

- Replicate data from **primary** to **replica** nodes.
- Enable **read scaling** by serving reads from replicas.
- Provide **disaster recovery** with replicas in different regions.

### 3. Non-goals

- No multi-leader or active-active writes.
- No conflict resolution (single leader handles all writes).
- No cross-region write consistency guarantees beyond eventual consistency.

### 4. Users & Use Cases

- **Applications**
  - Write to primary node.
  - Read from primary or replica nodes.
  - Benefit from lower read latency via nearby replicas.

### 5. Functional Requirements

- **Primary-Replica Architecture**
  - **Primary node**: handles all writes, serves as source of truth.
  - **Replica nodes**: receive replication from primary, serve reads.
  - Replicas in multiple regions.

- **Replication**
  - Primary replicates writes to replicas:
    - synchronous replication (strong consistency, higher latency),
    - or asynchronous replication (eventual consistency, lower latency).
  - Replicas apply writes in order.

- **Read Routing**
  - Applications can:
    - read from primary (strong consistency),
    - read from replica (eventual consistency, lower latency).
  - Route reads to nearest replica.

- **Failover (Manual)**
  - If primary fails:
    - promote replica to primary (manual process),
    - update application configuration.
  - Basic failover support.

### 6. Non-functional Requirements & Constraints

- **Consistency**
  - Primary has latest data (strong consistency).
  - Replicas may lag behind primary (eventual consistency).
  - Read from primary for strong consistency.

- **Performance**
  - Writes go to primary (may have higher latency for remote writes).
  - Reads from nearby replicas have lower latency.

- **Availability**
  - System available if primary is up.
  - Replicas provide read availability if primary fails (after failover).

### 7. Success Metrics

- Data is successfully replicated to replicas.
- Reads from replicas have lower latency.
- System can recover from primary failure (with manual intervention).

### 8. Open Questions (for you to decide)

- Do you use synchronous or asynchronous replication? Why?
- How do you handle replica lag and ensure eventual consistency?
- How do you detect primary failure and trigger failover?
