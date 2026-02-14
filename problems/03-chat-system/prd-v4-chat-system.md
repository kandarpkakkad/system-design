## PRD – Chat System V4 (Typing Indicators & Presence)

### 1. Summary

Add **real-time UX features** such as typing indicators and online/offline **presence** to make conversations feel more live and responsive.

### 2. Goals

- Show when a user is **online/offline** or recently active.
- Show **typing indicators** in 1–1 and group chats.
- Ensure these features do **not overload** the system or compromise message delivery.

### 3. Non-goals

- No exact last-seen timestamps with complex privacy controls (can be simplified).
- No advanced activity analytics; focus on basic presence only.

### 4. New/Updated Functional Requirements

- **Presence**
  - Track whether a user is:
    - online,
    - offline,
    - optionally idle/recently active.
  - Other users in conversations can see basic presence state.

- **Typing Indicators**
  - When a user is typing in a conversation:
    - show an indicator to the conversation counterpart(s).
  - Indicators should:
    - appear quickly and disappear when typing stops or after a timeout.

### 5. Non-functional Requirements & Constraints

- **Traffic**
  - Presence and typing events can be **high-frequency**; must be lightweight.

- **Reliability**
  - Inaccurate or slightly delayed indicators are acceptable.
  - Incorrect message delivery is **not** acceptable; message correctness still top priority.

### 6. Success Metrics

- Users see presence and typing changes within a short delay (e.g. < 1–2 seconds).
- These features do not significantly impact latency or reliability of messaging.

### 7. Open Questions (for you to decide)

- How do you expire or update presence state when clients disconnect unexpectedly?
- How do you scale presence across many servers or regions?
- How do you handle privacy expectations around presence/last seen?

