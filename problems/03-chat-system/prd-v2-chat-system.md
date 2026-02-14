## PRD – Chat System V2 (Group Chat)

### 1. Summary

Extend the chat system to support **group conversations** with multiple participants.

### 2. Goals

- Allow users to create and participate in **group chats**.
- Ensure **correct message fan-out** and ordering per group.
- Manage **group membership and roles** (basic).

### 3. Non-goals

- No complex admin tools or moderation workflows.
- No advanced group features like channels, threads, or subgroups.

### 4. New/Updated Functional Requirements

- **Group Creation & Management**
  - Users can create a group with:
    - name,
    - initial member list.
  - Basic operations:
    - add/remove members,
    - leave group.

- **Group Messaging**
  - Messages sent to a group are delivered to **all current members**.
  - Message history is stored per group and retrievable in order.

- **Notifications (Basic)**
  - Members should be notified of new group messages similarly to 1–1.

### 5. Non-functional Requirements & Constraints

- **Scalability**
  - Handle groups up to a reasonable size (e.g. hundreds of members).

- **Performance**
  - Efficient **fan-out** of messages to group members.

### 6. Success Metrics

- Group messages reach all members reliably and promptly.
- Group membership changes are reflected quickly in who receives messages.

### 7. Open Questions (for you to decide)

- How do you store message offsets/cursors per user per conversation?
- How do you handle very large groups in future (beyond V2 scope)?
- What permissions model do you use for member management (owner vs members)?

