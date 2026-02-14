## PRD – Video Streaming Platform V5 (Global Scale)

### 1. Summary

Scale the video streaming platform to support **global operations** with millions of videos, billions of views, and users worldwide while maintaining high performance and availability.

### 2. Goals

- Support **millions of videos** and **billions of views**.
- Provide **low-latency playback** globally.
- Ensure **high availability** (99.9%+ uptime).
- Handle **viral videos** and traffic spikes.

### 3. Non-goals

- No advanced features like live streaming, VR, or interactive videos.
- Focus on infrastructure scale rather than new features.

### 4. New/Updated Functional & Operational Requirements

- **Massive Scale**
  - Handle:
    - millions of videos,
    - petabytes of video storage,
    - billions of video views per month,
    - millions of concurrent streams.

- **Multi-region Infrastructure**
  - Deploy services across multiple regions:
    - video storage replication,
    - transcoding workers in multiple regions,
    - CDN with global edge network.
  - Route users to nearest region.

- **Storage Optimization**
  - Efficient storage management:
    - tiered storage (hot vs cold),
    - video lifecycle management,
    - storage cost optimization.

- **Transcoding at Scale**
  - Scale transcoding infrastructure:
    - many concurrent transcoding jobs,
    - priority queues for popular videos,
    - efficient resource utilization.

- **Traffic Spike Handling**
  - Handle viral videos:
    - videos that suddenly get millions of views,
    - CDN and origin capacity scaling,
    - graceful degradation if needed.

- **Monitoring & Observability**
  - Comprehensive monitoring:
    - playback quality metrics,
    - CDN performance,
    - transcoding queue depth,
    - storage usage.

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Playback start time: < 2 seconds globally.
  - Smooth playback with minimal buffering.
  - High CDN cache hit rate.

- **Availability**
  - 99.9%+ uptime for video playback.
  - Graceful handling of regional failures.

- **Scalability**
  - Horizontal scaling for all services.
  - Auto-scaling for traffic spikes.
  - Efficient resource utilization.

### 6. Success Metrics

- System handles millions of videos and billions of views.
- Playback performance remains excellent globally.
- System handles viral video traffic spikes without issues.

### 7. Open Questions (for you to decide)

- How do you handle storage for millions of videos (sharding, replication)?
- How do you prioritize transcoding for popular vs new videos?
- What is your strategy for handling viral videos that suddenly get millions of views?
- How do you ensure data consistency across regions?
