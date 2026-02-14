## PRD – Social Feed Platform V2 (Followers & Following)

### 1. Summary

Add **following and followers** functionality so users can follow other users and see a personalized feed of posts from users they follow.

### 2. Goals

- Enable users to **follow** other users.
- Enable users to **unfollow** users they previously followed.
- Provide **followers and following lists** for each user.
- Show a **personalized feed** of posts from followed users.

### 3. Non-goals

- No feed ranking or relevance algorithms yet.
- No suggestions for who to follow.
- No private accounts or follow requests.

### 4. New/Updated Functional Requirements (on top of V1)

- **Follow/Unfollow**
  - Users can follow other users.
  - Users can unfollow users they previously followed.
  - Prevent users from following themselves.
  - Track follow relationships (who follows whom).

- **Followers & Following Lists**
  - Users can view:
    - list of users they follow (following),
    - list of users who follow them (followers),
    - follower count and following count.
  - Support pagination for large lists.

- **Personalized Feed**
  - Users see a feed of posts from:
    - users they follow,
    - in reverse chronological order.
  - If user follows no one, show empty feed or suggest following users.

- **Feed Updates**
  - When a followed user posts, it appears in follower feeds.
  - Feed should update in near real-time or on refresh.

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Feed generation should be fast even with many followed users.
  - Follow/unfollow operations should be quick.

- **Scalability**
  - Handle users with many followers (e.g., celebrities with millions of followers).
  - Efficiently query follow relationships.

### 6. Success Metrics

- Users can follow/unfollow quickly.
- Personalized feeds load efficiently.
- System handles users with large follower counts.

### 7. Open Questions (for you to decide)

- How do you store and query follow relationships efficiently?
- How do you generate feeds for users who follow many people?
- How do you handle the case where a user with many followers posts (fan-out problem)?
