## PRD – Multi-region Database V2 (Multi-leader Setup)

### 1. Summary

Extend the database to support **multiple leader nodes** where writes can be accepted at any leader, enabling lower write latency and better availability.

### 2. Goals

- Enable **writes to multiple leaders** in different regions.
- Reduce **write latency** by writing to nearby leader.
- Improve **write availability** (writes possible even if one leader fails).

### 3. Non-goals

- No conflict resolution yet (that comes in V3).
- No complex consistency guarantees (focus on multi-leader architecture).

### 4. New/Updated Functional Requirements (on top of V1)

- **Multi-leader Architecture**
  - Multiple leader nodes, each can accept writes.
  - Leaders replicate writes to each other.
  - Each leader also has replicas.

- **Write Routing**
  - Applications can write to any leader:
    - write to nearest leader for low latency,
    - or write to specific leader.
  - Leaders accept writes independently.

- **Leader-to-Leader Replication**
  - Leaders replicate writes to other leaders:
    - write at leader A → replicates to leader B,
    - write at leader B → replicates to leader A.
  - Replication can be synchronous or asynchronous.

- **Read from Any Node**
  - Reads can be served from:
    - any leader (may have latest data),
    - any replica (may lag behind).

- **Conflict Potential**
  - Document that conflicts can occur:
    - same key written at multiple leaders,
    - conflicts need resolution (handled in V3).

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Writes have lower latency (write to nearby leader).
  - Replication between leaders adds some overhead.

- **Consistency**
  - Eventual consistency between leaders.
  - Conflicts possible if same data written at multiple leaders.

- **Availability**
  - Writes available as long as at least one leader is up.
  - Better availability than single-leader setup.

### 6. Success Metrics

- Writes have lower latency (write to nearby leader).
- System handles writes even if one leader fails.
- Leaders successfully replicate writes to each other.

### 7. Open Questions (for you to decide)

- How do you route writes to leaders (client-side routing, proxy)?
- How do you handle network partitions between leaders?
- What happens if two leaders write to the same key simultaneously?
