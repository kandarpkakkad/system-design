## PRD – Media Upload & Storage Service V3 (Global Users)

### 1. Summary

Adapt the service for **global users**, reducing latency and improving availability across regions while still providing reliable uploads/downloads.

### 2. Goals

- Provide **low-latency access** to uploads and downloads from multiple geographic regions.
- Improve **availability** and resiliency to regional failures.
- Keep data **durable and consistent enough** for typical personal-storage use cases.

### 3. Non-goals

- No strict multi-region strong consistency guarantees for all operations.
- No fully optimized data sovereignty/compliance (can be simplified or assumed).

### 4. New/Updated Functional & Operational Requirements

- **Regional Access**
  - Users from different continents should experience:
    - improved upload and download speeds,
    - lower connection setup latency.

- **Multi-region Architecture**
  - Introduce additional regions for:
    - API endpoints,
    - data access (object storage and/or caches).

- **Failover**
  - If one region is unavailable, users can still:
    - access critical features (at least downloads) via another region where feasible.

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Target significantly better latency for users near new regions vs single-region baseline.

- **Availability**
  - Improve uptime by tolerating loss of a single region.

- **Consistency**
  - Accept some level of **eventual consistency** between regions for non-critical metadata.

### 6. Success Metrics

- Reduced median latency for global users compared to single-region setup.
- Service continues to operate (with reduced performance) when one region is down.

### 7. Open Questions (for you to decide)

- Do you replicate data across regions or rely on a single home region + caches?
- How do you handle writes when a user’s “home” region is unavailable?
- What tradeoffs do you make between latency, consistency, and cost?

