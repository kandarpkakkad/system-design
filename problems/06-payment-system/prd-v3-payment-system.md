## PRD – Payment System V3 (Idempotency)

### 1. Summary

Add **idempotency guarantees** to ensure that duplicate payment requests (e.g., due to network retries or client errors) result in only one actual payment being processed.

### 2. Goals

- Ensure **exactly-once payment processing** semantics.
- Prevent **duplicate charges** from retries or duplicate requests.
- Provide **idempotency keys** for safe retries.

### 3. Non-goals

- No distributed transaction coordination (focus on idempotency at the payment level).
- No complex distributed locking mechanisms.

### 4. New/Updated Functional Requirements (on top of V1–V2)

- **Idempotency Keys**
  - Clients provide an **idempotency key** with each payment request.
  - Same idempotency key + same parameters = same result (no duplicate charge).
  - Idempotency keys are unique per merchant or customer.

- **Idempotency Handling**
  - Check if payment with same idempotency key was already processed.
  - If found:
    - return the original payment result (success/failure),
    - do not process payment again.
  - If not found:
    - process payment normally,
    - store idempotency key with result.

- **Idempotency Key Validation**
  - Validate that idempotency key is provided.
  - Reject requests with duplicate idempotency keys but different payment parameters (amount, card, etc.).

- **Idempotency Key Expiration**
  - Idempotency keys expire after a period (e.g., 24 hours).
  - After expiration, same key can be reused (for new payments).

### 5. Non-functional Requirements & Constraints

- **Consistency**
  - Idempotency checks must be atomic and consistent.
  - No race conditions that could allow duplicate payments.

- **Performance**
  - Idempotency checks should be fast (not significantly slow down payment processing).

- **Storage**
  - Efficiently store and lookup idempotency keys.
  - Clean up expired idempotency keys.

### 6. Success Metrics

- No duplicate charges occur from retries or duplicate requests.
- Idempotency checks complete quickly (< 50ms overhead).
- System correctly handles concurrent requests with same idempotency key.

### 7. Open Questions (for you to decide)

- How long should idempotency keys be retained?
- How do you handle idempotency keys across multiple payment service instances?
- What happens if a client sends the same idempotency key with different amounts?
