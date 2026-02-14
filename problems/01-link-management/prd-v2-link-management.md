## PRD – Link Management Platform V2 (Analytics)

### 1. Summary

Extend the URL shortening service to **track click analytics** for each short link while maintaining fast redirects. Introduce a basic analytics dashboard for viewing aggregated stats.

### 2. Goals

- Capture **click events** for every redirect without noticeably slowing down users.
- Provide **basic analytics views** (total clicks, breakdown by time, country, device).
- Prepare the system for **much higher redirect volume**.

### 3. Non-goals

- No complex segmentation or custom reports.
- No real-time dashboard guarantees beyond “eventually consistent” aggregates.
- No per-tenant or enterprise reporting yet.

### 4. New/Updated Functional Requirements (on top of V1)

- **Click Event Capture**
  - For each redirect, record:
    - timestamp
    - inferred country (e.g. from IP/geo-IP lookup)
    - inferred device type (mobile/desktop/tablet or user-agent bucket)
    - short link identifier.
  - Ensure redirect response remains **fast** even under high write volume.

- **Analytics Storage**
  - Persist raw or semi-aggregated click events.
  - Support querying by:
    - short link
    - time range

- **Analytics Dashboard (Internal / Simple UI or API)**
  - For a given short link, show:
    - total click count
    - basic time-series trend (e.g. clicks per day)
    - breakdown by country
    - breakdown by device type.

### 5. Non-functional Requirements & Constraints

- **Traffic & Scale**
  - Up to **10M redirects/day**.
  - Writes (click logs) become **dominant** compared to URL creations.

- **Performance**
  - Redirect must stay fast; target similar latency as V1.
  - Analytics queries can be slightly slower but should still feel responsive for typical ranges (e.g. last 30 days).

- **Architecture Expectations**
  - Consider **async logging** to avoid slowing down redirect path:
    - e.g. message queue, log collector, or event stream.
  - Separate concerns:
    - redirect path vs analytics ingestion vs analytics query.

### 6. Success Metrics

- Redirect latency remains similar to V1 (no visible slowdown).
- System handles 10M redirects/day without data loss of click events.
- Typical analytics query for a single link over 30 days returns in < 2–3 seconds.

### 7. Open Questions (for you to decide)

- How “near real-time” should analytics be (acceptable delay)?
- What technology to use for the event pipeline (queue vs stream vs log store)?
- Do you store raw events forever or apply a retention/aggregation policy at this stage?

