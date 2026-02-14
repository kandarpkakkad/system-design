## PRD – Multi-region Database V3 (Conflict Resolution)

### 1. Summary

Implement **conflict resolution** mechanisms to handle cases where the same data is modified at multiple leaders, ensuring data consistency.

### 2. Goals

- **Detect conflicts** when same data written at multiple leaders.
- **Resolve conflicts** automatically or with application logic.
- Ensure **data consistency** after conflict resolution.

### 3. Non-goals

- No complex distributed consensus algorithms (focus on conflict resolution strategies).
- No manual conflict resolution UI (focus on automatic resolution).

### 4. New/Updated Functional Requirements (on top of V1–V2)

- **Conflict Detection**
  - Detect conflicts when:
    - same key written at multiple leaders,
    - writes arrive out of order,
    - network partitions cause divergence.
  - Track conflict metadata (timestamps, leader IDs, values).

- **Conflict Resolution Strategies**
  - Support multiple resolution strategies:
    - **Last write wins**: use timestamp or version number.
    - **Application-defined**: call application function to resolve.
    - **Merge**: merge values if possible (e.g., sets, counters).
    - **Custom logic**: user-defined resolution rules.

- **Conflict Resolution Process**
  - When conflict detected:
    - apply resolution strategy,
    - update all leaders with resolved value,
    - log conflict for audit.
  - Ensure resolution is deterministic.

- **Version Vectors**
  - Track versions per leader:
    - version vector or vector clocks,
    - detect causal relationships,
    - identify conflicts.

- **Conflict Logging**
  - Log conflicts for:
    - debugging,
    - audit trail,
    - analysis.

### 5. Non-functional Requirements & Constraints

- **Correctness**
  - Conflict resolution should be correct (no data loss).
  - Resolution should be deterministic (same conflict → same resolution).

- **Performance**
  - Conflict detection should be fast.
  - Resolution should not significantly slow down replication.

- **Transparency**
  - Applications should understand conflict resolution behavior.
  - Conflicts should be visible if application wants to handle them.

### 6. Success Metrics

- Conflicts are detected and resolved correctly.
- No data loss from conflicts.
- Conflict resolution completes quickly.

### 7. Open Questions (for you to decide)

- What conflict resolution strategy works best for your use case?
- How do you ensure conflict resolution is deterministic?
- How do you handle conflicts that can't be automatically resolved?
