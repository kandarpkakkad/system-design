## PRD – Video Streaming Platform V4 (CDN Integration)

### 1. Summary

Integrate a **Content Delivery Network (CDN)** to distribute video content globally, reducing latency and improving playback performance for users worldwide.

### 2. Goals

- Distribute video content via **CDN** for low latency.
- Improve **playback performance** for global users.
- Reduce **origin server load** by caching videos at edge.

### 3. Non-goals

- No complex CDN management or multi-CDN strategies.
- No advanced CDN features like edge computing (focus on caching).

### 4. New/Updated Functional Requirements (on top of V1–V3)

- **CDN Integration**
  - Serve video content through CDN:
    - cache videos at edge locations,
    - route users to nearest edge server,
    - reduce latency for global users.

- **CDN Caching Strategy**
  - Cache transcoded video files at CDN:
    - cache all quality levels,
    - cache thumbnails and metadata.
  - Define cache TTL and invalidation policies.

- **CDN URL Generation**
  - Generate CDN URLs for video playback:
    - signed URLs for private videos (optional),
    - public URLs for public videos.
  - Route video requests through CDN.

- **Cache Invalidation**
  - Invalidate CDN cache when:
    - video is deleted,
    - video is updated/re-transcoded,
    - video access permissions change.

- **Origin Fallback**
  - If CDN cache miss or CDN unavailable:
    - fall back to origin server,
    - ensure videos still play.

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Significant latency reduction for users far from origin.
  - Playback start time improves with CDN.

- **Cost**
  - CDN bandwidth costs should be reasonable.
  - Optimize cache hit rates to reduce origin traffic.

- **Reliability**
  - CDN should not be single point of failure.
  - Graceful fallback if CDN has issues.

### 6. Success Metrics

- Reduced playback latency for global users.
- High CDN cache hit rate (> 80–90%).
- Reduced origin server bandwidth usage.

### 7. Open Questions (for you to decide)

- How do you handle CDN cache invalidation for updated videos?
- How do you balance CDN costs with performance?
- How do you handle private videos that shouldn't be cached publicly?
