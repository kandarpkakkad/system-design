## PRD – Payment System V5 (Fraud Detection)

### 1. Summary

Add **fraud detection capabilities** to identify and prevent fraudulent payment attempts, protecting both merchants and customers from financial losses.

### 2. Goals

- Detect **suspicious payment patterns** and potential fraud.
- **Block or flag** fraudulent transactions before they are processed.
- Reduce **chargebacks and financial losses** from fraud.

### 3. Non-goals

- No complex machine learning models (can use rule-based detection initially).
- No full identity verification or KYC (focus on payment fraud detection).

### 4. New/Updated Functional Requirements (on top of V1–V4)

- **Fraud Detection Rules**
  - Implement fraud detection rules:
    - velocity checks (too many payments in short time),
    - amount anomalies (unusually large amounts),
    - geographic inconsistencies (card used in multiple locations quickly),
    - known bad card numbers or patterns.
  - Score transactions based on risk factors.

- **Risk Scoring**
  - Assign risk scores to payments:
    - low risk → process normally,
    - medium risk → flag for review,
    - high risk → block or require additional verification.
  - Combine multiple signals for scoring.

- **Fraud Response**
  - Automatically block high-risk payments.
  - Flag medium-risk payments for manual review.
  - Notify merchants of flagged/blocked payments.
  - Allow merchants to override blocks (with audit trail).

- **Fraud Monitoring**
  - Track fraud metrics:
    - fraud rate,
    - false positive rate,
    - blocked transaction value.
  - Alert on unusual fraud patterns.

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Fraud checks should be fast (< 100ms) to not delay payment processing.
  - Fraud detection should not become a bottleneck.

- **Accuracy**
  - Minimize false positives (legitimate payments blocked).
  - Catch actual fraud without blocking too many legitimate transactions.

- **Privacy**
  - Fraud detection should comply with privacy regulations.
  - Customer data used for fraud detection should be secured.

### 6. Success Metrics

- Fraud detection reduces chargeback rate and financial losses.
- False positive rate remains low (< 1–2% of legitimate transactions).
- Fraud checks complete quickly without impacting payment latency.

### 7. Open Questions (for you to decide)

- How do you balance fraud detection accuracy with false positives?
- What data do you use for fraud detection (IP, device fingerprint, history)?
- How do you handle fraud detection across multiple merchants or regions?
