## PRD – Distributed Cache V1 (Single Node Cache)

### 1. Summary

Build a **basic in-memory key-value cache** that stores frequently accessed data to reduce database load and improve application performance.

### 2. Goals

- Provide **fast key-value storage** in memory.
- Support **common cache operations** (get, set, delete).
- Improve application performance by caching database queries.

### 3. Non-goals

- No distributed or cluster mode.
- No persistence or durability guarantees.
- No advanced eviction policies.
- No replication or high availability.

### 4. Users & Use Cases

- **Applications**
  - Cache frequently accessed data (e.g., user sessions, database query results).
  - Reduce database load.
  - Improve response times.

### 5. Functional Requirements

- **Basic Operations**
  - **SET**: Store a key-value pair with optional TTL (time-to-live).
  - **GET**: Retrieve value by key (returns null if not found or expired).
  - **DELETE**: Remove a key-value pair.
  - **EXISTS**: Check if a key exists.

- **Data Types**
  - Support common data types:
    - strings,
    - numbers,
    - basic data structures (lists, sets, hashes - optional for V1).

- **TTL (Time-to-Live)**
  - Support expiration for keys:
    - set TTL when storing key,
    - keys automatically expire after TTL,
    - expired keys are not returned.

- **Basic Eviction**
  - When memory is full:
    - reject new writes, or
    - evict oldest/least recently used keys (basic LRU).

### 6. Non-functional Requirements & Constraints

- **Performance**
  - GET operations: < 1ms latency.
  - SET operations: < 1ms latency.
  - High throughput (hundreds of thousands of ops/sec).

- **Memory**
  - Configurable memory limit.
  - Efficient memory usage.

- **Reliability**
  - Data loss acceptable (cache is volatile).
  - Handle memory exhaustion gracefully.

### 7. Success Metrics

- Cache operations complete very quickly (< 1ms).
- Cache reduces database load significantly.
- System handles expected cache traffic without issues.

### 8. Open Questions (for you to decide)

- What eviction policy do you use when memory is full (LRU, FIFO, random)?
- How do you handle concurrent access to the same key?
- What is the maximum key and value size you support?
