## PRD – Chat System V5 (Scale to ~100M DAU)

### 1. Summary

Scale the chat system architecture to support **tens or hundreds of millions of daily active users** while maintaining reliability and acceptable latency globally.

### 2. Goals

- Support **~100M DAU** with a mix of 1–1 and group chats.
- Maintain or improve **latency, durability, and availability** at scale.
- Introduce **sharding, partitioning, and horizontal scaling** patterns where needed.

### 3. Non-goals

- No full reimplementation of all features; build on previous versions.
- No exhaustive cost optimization beyond basic tradeoff discussions.

### 4. New/Updated Functional & Operational Requirements

- **Massive Concurrency**
  - Many concurrent connections (e.g. WebSockets) sustained globally.

- **High Throughput**
  - Large volume of messages per second across regions.

- **Resilience**
  - System recovers gracefully from node/zone/regional failures.

### 5. Non-functional Requirements & Constraints

- **Scalability**
  - Horizontal scale-out for:
    - connection handling,
    - message routing,
    - storage.

- **Availability**
  - High availability targets appropriate for consumer messaging (e.g. 99.9%+).

- **Consistency**
  - Per-conversation ordering guarantees must still hold.

### 6. Success Metrics

- System supports expected DAU with stable latency and error rates.
- No single component becomes a bottleneck or SPOF at target scale.

### 7. Open Questions (for you to decide)

- What are your primary sharding keys and why?
- How do you route user connections to shards and keep them sticky?
- How do you handle migration and rebalancing as load patterns change?

