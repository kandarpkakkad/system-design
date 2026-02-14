## PRD – Search Engine V4 (Near Real-time Updates)

### 1. Summary

Enable **near real-time indexing** so newly crawled or updated pages appear in search results quickly (within minutes or hours, not days).

### 2. Goals

- Index new pages **quickly** after crawling.
- Update index when pages **change**.
- Make new content **searchable** within minutes/hours.

### 3. Non-goals

- No true real-time indexing (seconds) - focus on near real-time (minutes to hours).
- No complex change detection algorithms (can use simple checksums or timestamps).

### 4. New/Updated Functional Requirements (on top of V1–V3)

- **Incremental Indexing**
  - Update index incrementally:
    - add new pages to index,
    - update changed pages,
    - remove deleted pages.
  - Avoid full index rebuilds.

- **Change Detection**
  - Detect when pages change:
    - compare content checksums,
    - check last-modified headers,
    - re-crawl changed pages.
  - Prioritize important pages for re-crawling.

- **Index Updates**
  - Update index efficiently:
    - add/update index entries for changed pages,
    - maintain index consistency,
    - handle concurrent updates.

- **Update Pipeline**
  - Fast update pipeline:
    - crawl → extract → index → searchable.
  - Minimize delay between crawl and searchability.

- **Priority Queue**
  - Prioritize indexing:
    - new pages,
    - frequently updated pages,
    - important pages (high PageRank).

### 5. Non-functional Requirements & Constraints

- **Latency**
  - New pages searchable within minutes to hours (not days).
  - Index updates don't significantly impact search performance.

- **Consistency**
  - Index updates are consistent (no partial updates visible).
  - Handle concurrent crawls and updates.

### 6. Success Metrics

- New pages appear in search results within acceptable time (hours).
- Updated pages reflect changes in search results.
- Index update pipeline keeps up with crawl rate.

### 7. Open Questions (for you to decide)

- How do you detect page changes efficiently?
- How do you prioritize which pages to re-crawl and re-index?
- How do you handle index updates without blocking searches?
