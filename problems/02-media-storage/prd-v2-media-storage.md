## PRD – Media Upload & Storage Service V2 (Large Files & Resumable Uploads)

### 1. Summary

Extend the service to handle **large files (GBs)** reliably by introducing **chunked/resumable uploads** and more efficient storage handling.

### 2. Goals

- Support uploads of **multi-GB files** without frequent failures.
- Allow users to **resume interrupted uploads** without starting over.
- Keep storage efficient and scalable as file sizes grow.

### 3. Non-goals

- No sync clients or continuous background sync yet.
- No content-based deduplication (comes later).
- No complex bandwidth throttling policies.

### 4. New/Updated Functional Requirements (on top of V1)

- **Chunked Uploads**
  - Split large files into **chunks/parts**.
  - API to:
    - initiate an upload session,
    - upload individual chunks (with ordering or IDs),
    - complete or abort an upload.

- **Resumable Uploads**
  - If connection drops mid-upload:
    - client can query which chunks are already uploaded,
    - only missing chunks need to be sent again.

- **Upload Status**
  - Track upload status:
    - in-progress,
    - completed,
    - failed/aborted.

### 5. Non-functional Requirements & Constraints

- **Scalability**
  - Handle many parallel large uploads without exhausting memory or local disk.

- **Durability**
  - Ensure partially uploaded data is either:
    - recoverable (for resume), or
    - garbage-collected safely.

- **Performance**
  - Minimize overhead per chunk.
  - Avoid rewriting entire files when only a few chunks fail.

### 6. Success Metrics

- Large files (several GBs) can be uploaded with **high success rate** even on unreliable networks.
- Users can reliably resume interrupted uploads without starting from zero.

### 7. Open Questions (for you to decide)

- What chunk size will you use and why?
- How long do you retain incomplete uploads before cleanup?
- How do you authenticate and authorize resumptions securely?

