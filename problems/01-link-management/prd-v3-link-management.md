## PRD – Link Management Platform V3 (Scale & Custom Domains)

### 1. Summary

Evolve the link platform to handle **hundreds of millions of links and redirects per day**, add **custom domains** for customers, and operate with high availability and low latency, potentially across regions.

### 2. Goals

- Support large-scale usage:
  - ~**200M stored links**.
  - ~**500M redirects/day**.
- Introduce **custom domains** (e.g. `https://brand.com/xYz123`) per customer.
- Achieve **high availability (99.99%)** and low end-user latency (< 50ms from edge).

### 3. Non-goals

- No deep multi-tenant billing, RBAC, or org hierarchies yet.
- No advanced enterprise controls (that comes in V4).
- No full multi-region active-active consistency decisions beyond what’s needed for redirects.

### 4. New/Updated Functional Requirements (on top of V1–V2)

- **Custom Domains**
  - Customers can map their own domains (e.g. `links.company.com`) to the service.
  - Short links can be created and served under those custom domains.
  - System must route redirects correctly based on domain + short code.

- **High-volume Redirects**
  - Redirect path must remain **very fast** under 500M redirects/day.
  - Service should be resilient to regional failures where possible.

### 5. Non-functional Requirements & Constraints

- **Scale**
  - ~200M rows (or more) in URL storage.
  - ~500M redirect events per day (analytics continues from V2).

- **Performance**
  - Target **p95 latency < 50ms** for redirect at the edge (excluding client network).
  - High cache hit rate for popular links.

- **Availability**
  - Target **99.99%** uptime for redirect service.
  - Minimize single points of failure.

### 6. Success Metrics

- System can store 200M+ links without severe performance degradation.
- 500M redirects/day sustained with target latency and error rate.
- Support for thousands of custom domains without operational pain (certs, routing).

### 7. Open Questions (for you to decide)

- What sharding key do you choose (short code, hash, customer, etc.) and why?
- How do you mitigate hotspots for viral links?
- How do you roll out multi-region support while minimizing data inconsistency?

