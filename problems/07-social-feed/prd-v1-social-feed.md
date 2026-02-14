## PRD – Social Feed Platform V1 (Basic Posts)

### 1. Summary

Build a **basic social media platform** where users can create and view posts. Focus on core posting functionality without social features like following or feeds.

### 2. Goals

- Enable users to **create posts** with text and optionally media.
- Allow users to **view posts** from all users (global feed).
- Provide basic **post management** (edit, delete).

### 3. Non-goals

- No user following/followers system.
- No personalized feeds or ranking.
- No comments, likes, or interactions yet.
- No user profiles or discovery features.

### 4. Users & Use Cases

- **Users**
  - Create posts with text and/or images.
  - View all posts in chronological order.
  - Edit or delete their own posts.

### 5. Functional Requirements

- **Post Creation**
  - Users can create posts with:
    - text content (required),
    - images (optional, one or multiple),
    - timestamp.
  - Posts have a unique ID and are associated with a user.

- **Post Viewing**
  - Users can view:
    - all posts in reverse chronological order (newest first),
    - posts by a specific user,
    - a specific post by ID.
  - Support pagination for large lists.

- **Post Management**
  - Users can:
    - edit their own posts (text and images),
    - delete their own posts.
  - Edited posts show edit timestamp.

- **User Authentication**
  - Basic user registration and login.
  - Users can only edit/delete their own posts.

### 6. Non-functional Requirements & Constraints

- **Traffic & Scale (V1)**
  - Suitable for moderate user base (thousands to tens of thousands of users).
  - Assume thousands of posts per day.

- **Performance**
  - Post creation should be fast (< 1 second).
  - Feed loading should be responsive (pagination helps).

- **Storage**
  - Efficiently store post text and metadata.
  - Store images in object storage (not in DB).

### 7. Success Metrics

- Posts are successfully created and displayed.
- Feed loads quickly even with many posts.
- Users can reliably edit and delete their posts.

### 8. Open Questions (for you to decide)

- How do you handle image uploads and storage?
- How do you paginate the global feed efficiently?
- How do you handle deleted posts (soft delete vs hard delete)?
