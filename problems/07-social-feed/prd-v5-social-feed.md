## PRD – Social Feed Platform V5 (Scale to 100M Users)

### 1. Summary

Scale the social feed platform to support **100 million daily active users** while maintaining fast feed generation, low latency, and high availability.

### 2. Goals

- Support **100M+ daily active users**.
- Handle **billions of posts** and **trillions of feed reads**.
- Maintain **low latency** for feed generation and post creation.
- Ensure **high availability** (99.9%+ uptime).

### 3. Non-goals

- No international expansion complexities (focus on scale within one region or simplified multi-region).
- No advanced ML infrastructure (focus on infrastructure scale).

### 4. New/Updated Functional & Operational Requirements

- **Massive Scale**
  - Handle:
    - millions of posts per day,
    - billions of feed reads per day,
    - millions of follow/unfollow operations per day.

- **Distributed Architecture**
  - Partition data across multiple shards:
    - user data,
    - posts,
    - follow relationships,
    - feed data.
  - Distribute load across many servers.

- **Caching Strategy**
  - Multi-level caching:
    - CDN for static content,
    - distributed cache for feeds,
    - application-level caching.
  - High cache hit rates to reduce database load.

- **Feed Generation at Scale**
  - Optimize feed generation for scale:
    - efficient fan-out strategies,
    - background feed pre-computation,
    - incremental feed updates.

- **High Availability**
  - Multi-region deployment for redundancy.
  - Graceful degradation during failures.
  - Automatic failover for critical services.

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Feed generation: < 500ms p95 latency.
  - Post creation: < 1 second p95 latency.
  - Feed reads: < 100ms p95 latency (with caching).

- **Scalability**
  - Horizontal scaling for all services.
  - No single points of failure.
  - Efficient resource utilization.

- **Reliability**
  - 99.9%+ uptime.
  - Data durability guarantees.
  - Graceful handling of traffic spikes.

### 6. Success Metrics

- System handles 100M+ DAU with stable performance.
- Feed generation and reads meet latency targets.
- System recovers gracefully from failures.

### 7. Open Questions (for you to decide)

- How do you partition users, posts, and follow relationships?
- How do you handle viral posts that need to be added to millions of feeds?
- What is your strategy for handling celebrity users with millions of followers?
- How do you ensure data consistency across partitions?
