## PRD – Social Feed Platform V3 (Feed Generation)

### 1. Summary

Optimize **feed generation** to handle users who follow many people and ensure feeds are generated efficiently and updated in near real-time.

### 2. Goals

- Efficiently generate feeds for users who follow **hundreds or thousands** of people.
- Ensure feeds are **up-to-date** with new posts from followed users.
- Support **high read traffic** on feeds.

### 3. Non-goals

- No feed ranking or relevance algorithms yet (still chronological).
- No machine learning for feed personalization.

### 4. New/Updated Functional Requirements (on top of V1–V2)

- **Feed Generation Strategy**
  - Choose between:
    - **fan-out on write** (pre-compute feeds when posts are created),
    - **fan-out on read** (compute feeds when users request them),
    - **hybrid approach** (pre-compute for active users, compute on-demand for others).
  - Ensure feeds include all posts from followed users.

- **Feed Caching**
  - Cache generated feeds for fast access.
  - Invalidate cache when:
    - new posts are created by followed users,
    - user follows/unfollows someone.

- **Feed Updates**
  - New posts from followed users appear in feeds:
    - within seconds (near real-time), or
    - on next feed refresh.
  - Support "pull to refresh" or auto-refresh.

- **Feed Pagination**
  - Efficiently paginate through feed:
    - cursor-based pagination,
    - load more posts on scroll.

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Feed generation should be fast (< 500ms) even for users following many people.
  - Feed reads should be very fast (< 100ms) with caching.

- **Scalability**
  - Handle millions of feed reads per day.
  - Efficiently update feeds when popular users post.

### 6. Success Metrics

- Feeds load quickly for all users regardless of how many people they follow.
- New posts appear in follower feeds promptly.
- System handles high feed read traffic efficiently.

### 7. Open Questions (for you to decide)

- Do you use fan-out on write, fan-out on read, or a hybrid approach? Why?
- How do you handle users who follow thousands of people?
- How do you ensure feed consistency (no missing or duplicate posts)?
