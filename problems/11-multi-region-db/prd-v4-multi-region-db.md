## PRD – Multi-region Database V4 (Consistency Tradeoffs)

### 1. Summary

Explore **consistency tradeoffs** in multi-region databases, allowing applications to choose between strong consistency, eventual consistency, and various consistency models based on their needs.

### 2. Goals

- Support **multiple consistency models**.
- Allow applications to **choose consistency level** per operation.
- Balance **consistency, availability, and latency**.

### 3. Non-goals

- No complex distributed transaction protocols (focus on consistency models).
- No full CAP theorem implementation (focus on practical tradeoffs).

### 4. New/Updated Functional Requirements (on top of V1–V3)

- **Consistency Levels**
  - Support multiple consistency levels:
    - **Strong consistency**: read latest committed write (may have higher latency).
    - **Eventual consistency**: read may return stale data (lower latency).
    - **Causal consistency**: preserve causal relationships.
    - **Session consistency**: consistent within a session.

- **Per-operation Consistency**
  - Applications specify consistency level:
    - per read operation,
    - per write operation,
    - default consistency level.
  - Different operations can use different consistency levels.

- **Read Consistency**
  - **Strong read**: read from primary/leader, wait for replication.
  - **Eventual read**: read from replica, may be stale.
  - **Bounded staleness**: read from replica, but ensure not too stale.

- **Write Consistency**
  - **Strong write**: wait for replication to quorum before confirming.
  - **Weak write**: confirm immediately, replicate asynchronously.

- **Quorum Reads/Writes**
  - Support quorum-based operations:
    - read from majority of replicas,
    - write to majority of leaders,
    - ensure consistency with quorum.

### 5. Non-functional Requirements & Constraints

- **Latency vs Consistency**
  - Strong consistency → higher latency.
  - Eventual consistency → lower latency.
  - Applications choose based on needs.

- **Availability**
  - Eventual consistency improves availability.
  - Strong consistency may reduce availability during partitions.

- **Correctness**
  - Strong consistency ensures correctness.
  - Eventual consistency acceptable for some use cases.

### 6. Success Metrics

- Applications can choose appropriate consistency levels.
- Latency improves for operations using eventual consistency.
- Strong consistency works correctly when needed.

### 7. Open Questions (for you to decide)

- What consistency levels do you support and when should each be used?
- How do you implement quorum reads/writes?
- How do you balance consistency, availability, and partition tolerance (CAP)?
