## PRD – Chat System V1 (1–1 Chat)

### 1. Summary

Build a basic **1–1 messaging system** where two users can send and receive text messages in near real-time.

### 2. Goals

- Support **direct conversations** between pairs of users.
- Provide **ordered message history** per conversation.
- Ensure messages are **delivered reliably** to online users.

### 3. Non-goals

- No group chats.
- No media messages (optional or out of scope).
- No typing indicators, presence, or read receipts.

### 4. Functional Requirements

- **Send Message (1–1)**
  - A user can send a text message to another user.
  - Message should be stored durably with:
    - sender, recipient, content, timestamp, status.

- **Receive Messages**
  - If the recipient is online:
    - they should receive new messages with low latency (e.g. via WebSocket or long-polling).

- **Conversation History**
  - Users can fetch past messages in a conversation in chronological order.

### 5. Non-functional Requirements & Constraints

- **Scale (V1)**
  - Suitable for a smaller user base (e.g. < 1M users).

- **Performance**
  - Message delivery latency for online users should be low (sub-second target).

- **Durability**
  - Messages should not be lost once acknowledged as sent.

### 6. Success Metrics

- Low message loss and resend rates.
- Low average delivery latency for online users.

### 7. Open Questions (for you to decide)

- Do you model per-conversation streams or global message table with conversation IDs?
- How do you handle duplicate sends or retries from clients?
- How do you authenticate and authorize users in V1?

