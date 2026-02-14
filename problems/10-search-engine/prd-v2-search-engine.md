## PRD – Search Engine V2 (Ranking Algorithms)

### 1. Summary

Add **ranking algorithms** to order search results by relevance and importance, ensuring the most relevant pages appear first.

### 2. Goals

- **Rank search results** by relevance.
- Consider **page importance** (e.g., PageRank-like algorithm).
- Improve **search quality** by showing best results first.

### 3. Non-goals

- No machine learning-based ranking (focus on classic algorithms).
- No personalized ranking based on user history.

### 4. New/Updated Functional Requirements (on top of V1)

- **Relevance Scoring**
  - Score pages based on:
    - keyword frequency (TF - term frequency),
    - keyword rarity (IDF - inverse document frequency),
    - keyword position (title, headings, body),
    - keyword proximity (keywords close together).
  - Combine factors into relevance score.

- **Page Importance**
  - Calculate page importance:
    - number of inbound links,
    - quality of linking pages,
    - page authority/PageRank-like score.
  - Use importance to boost ranking.

- **Ranked Results**
  - Order search results by:
    - relevance score,
    - page importance,
    - combined ranking score.
  - Show most relevant results first.

- **Ranking Factors**
  - Consider multiple signals:
    - keyword matches,
    - page quality signals,
    - link graph signals,
    - user engagement (if available).

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Ranking should not significantly slow down search (< 1 second total).
  - Efficient ranking algorithm.

- **Quality**
  - Ranking should improve search result quality.
  - Users should find relevant results in top results.

### 6. Success Metrics

- Search results are more relevant with ranking.
- Users find what they're looking for in top results.
- Ranking completes quickly without impacting search latency.

### 7. Open Questions (for you to decide)

- What ranking algorithm do you use (TF-IDF, PageRank, combination)?
- How do you weight different ranking factors?
- How do you prevent spam or low-quality pages from ranking high?
