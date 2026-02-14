## PRD – Social Feed Platform V4 (Ranking & Relevance)

### 1. Summary

Introduce **feed ranking algorithms** to show users the most relevant and engaging posts first, rather than purely chronological order.

### 2. Goals

- Rank posts in feeds by **relevance and engagement**.
- Improve user engagement by showing **interesting content first**.
- Balance **recency and relevance** in feed ordering.

### 3. Non-goals

- No complex machine learning models initially (can use rule-based ranking).
- No A/B testing framework for ranking algorithms (can be simplified).

### 4. New/Updated Functional Requirements (on top of V1–V3)

- **Ranking Algorithm**
  - Score posts based on factors:
    - recency (how recent is the post),
    - engagement (likes, comments, shares if those features exist),
    - user relationship (close friends vs casual follows),
    - post type (photo vs text, video if supported).
  - Combine factors into a relevance score.

- **Ranked Feed**
  - Show posts in **ranked order** (most relevant first).
  - Still include all posts from followed users, just reordered.
  - Support "See latest posts" option to view chronological feed.

- **Ranking Signals**
  - Collect signals for ranking:
    - post timestamp,
    - engagement metrics (if available),
    - user interaction history,
    - post content type.

- **Feed Personalization**
  - Ranking can be personalized per user:
    - learn from user behavior (what they engage with),
    - adjust ranking weights based on preferences.

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Ranking should not significantly slow down feed generation.
  - Ranked feeds should load within acceptable time (< 1 second).

- **Quality**
  - Ranking should improve user engagement.
  - Users should see diverse content (not just from one person).

### 6. Success Metrics

- User engagement increases with ranked feeds.
- Feed generation time remains acceptable with ranking.
- Users find ranked feeds more relevant than chronological feeds.

### 7. Open Questions (for you to decide)

- What factors do you use for ranking and how do you weight them?
- How do you balance showing recent posts vs highly engaging older posts?
- How do you prevent ranking from creating filter bubbles?
