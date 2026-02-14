## PRD – Media Upload & Storage Service V5 (CDN & Deduplication)

### 1. Summary

Optimize the service for **performance and storage efficiency** by integrating a **CDN** for content delivery and **deduplication** for stored objects.

### 2. Goals

- Improve global **download performance** using a CDN or edge caching.
- Reduce storage cost through **content deduplication** where safe.
- Maintain correctness of versioning and sharing while optimizing underneath.

### 3. Non-goals

- No full-blown, cross-tenant billing model for bandwidth usage.
- No user-visible changes in functional behavior other than speed.

### 4. New/Updated Functional & Operational Requirements

- **CDN Integration**
  - Serve file downloads via a **CDN or edge network**.
  - Ensure:
    - correct cache invalidation when files are updated or revoked,
    - secure access for private files (e.g. signed URLs).

- **Deduplication**
  - Detect **identical file content** (e.g. via content hash).
  - Store a **single physical copy** of identical content when appropriate.
  - Ensure that:
    - deletion of one logical file does not break others that reference same content.

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Significant latency improvement for downloads, especially at distance from origin.

- **Cost**
  - Lower storage usage due to deduplication.
  - Understand and control CDN bandwidth and request costs.

- **Security**
  - CDN caching must respect file permissions and share policies.

### 6. Success Metrics

- Improved download times for global users.
- Measurable reduction in total stored bytes for overlapping content.

### 7. Open Questions (for you to decide)

- How do you integrate CDN for both public and private/shared content?
- What granularity of deduplication do you choose (file-level vs chunk-level)?
- How do you handle hash collisions or malicious attempts to exploit deduplication?

