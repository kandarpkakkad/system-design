## PRD – Distributed Cache V2 (Cluster Mode)

### 1. Summary

Extend the cache to support **cluster mode** where data is distributed across multiple nodes, enabling horizontal scaling and larger cache capacity.

### 2. Goals

- Distribute cache data across **multiple nodes**.
- Enable **horizontal scaling** to increase capacity.
- Maintain **high performance** in distributed setup.

### 3. Non-goals

- No replication or data redundancy yet.
- No automatic failover.
- No cross-region distribution (focus on single-region cluster).

### 4. New/Updated Functional Requirements (on top of V1)

- **Cluster Architecture**
  - Support multiple cache nodes in a cluster.
  - Distribute keys across nodes:
    - consistent hashing,
    - or other partitioning strategy.
  - Clients can connect to any node (or cluster-aware client).

- **Key Distribution**
  - Keys are distributed across cluster nodes:
    - each key maps to a specific node,
    - clients route requests to correct node.
  - Support adding/removing nodes (rebalancing).

- **Cluster Management**
  - Node discovery:
    - nodes know about other nodes in cluster,
    - cluster membership management.
  - Health checks between nodes.

- **Request Routing**
  - Clients route requests to correct node:
    - client-side routing (consistent hashing),
    - or proxy/router that routes requests.
  - Handle node failures gracefully (redirect to other nodes if needed).

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Cluster should maintain low latency (< 1ms for local node, slightly higher for remote).
  - Minimal overhead from distribution.

- **Scalability**
  - Support adding nodes to increase capacity.
  - Efficient rebalancing when nodes added/removed.

- **Consistency**
  - Each key has a single "owner" node (no replication yet).

### 6. Success Metrics

- Cluster handles more data than single node.
- Performance remains good with multiple nodes.
- Adding/removing nodes works smoothly.

### 7. Open Questions (for you to decide)

- What partitioning strategy do you use (consistent hashing, range-based, etc.)?
- How do you handle rebalancing when nodes are added or removed?
- How do clients discover cluster nodes?
