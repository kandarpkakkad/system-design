## PRD – Chat System V3 (Offline Delivery)

### 1. Summary

Improve the chat system to ensure **reliable message delivery** to users who are **offline**, with appropriate storage and sync when they reconnect.

### 2. Goals

- Guarantee that messages sent while a user is offline are **not lost**.
- Deliver missed messages when the user comes back online.
- Support **multi-device** scenarios where possible (optional).

### 3. Non-goals

- No full end-to-end encryption design (can be assumed or deferred).
- No complex device sync conflict resolution beyond message ordering.

### 4. New/Updated Functional Requirements

- **Offline Message Storage**
  - If recipient is offline:
    - messages are stored durably in the backend.

- **Reconnection & Sync**
  - When user reconnects:
    - they receive all messages since last acknowledged point.
  - Ensure messages are not delivered **out of order** for a conversation.

- **Read Status (Optional/Basic)**
  - Track which messages have been:
    - delivered,
    - read (optional).

### 5. Non-functional Requirements & Constraints

- **Durability**
  - Strong guarantees that offline messages are stored safely until delivered or expired.

- **Scalability**
  - Efficiently handle queues of undelivered messages for large user bases.

### 6. Success Metrics

- Near-zero loss of messages for temporarily offline users.
- Reasonable time to sync history on reconnection.

### 7. Open Questions (for you to decide)

- How do you track each user’s last-read or last-received position per conversation?
- What is the retention policy for undelivered messages?
- How do you prevent unbounded growth of undelivered backlog (e.g. for long-abandoned accounts)?

