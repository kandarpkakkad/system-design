## PRD – Link Management Platform V1 (MVP)

### 1. Summary

Build a simple **URL shortening service** where users can input a long URL and receive a short URL that redirects to the original. No authentication, minimal features, optimized for low cost and simplicity.

### 2. Goals

- Provide a **reliable short-link generator** for public use.
- Ensure **fast redirects** for a modest traffic volume.
- Keep **infrastructure and operational complexity low**.

### 3. Non-goals

- No user accounts, teams, or permissions.
- No analytics or reporting.
- No custom domains or branding.
- No enterprise SLAs or multi-region requirements.

### 4. Users & Use Cases

- **Anonymous web users**
  - Shorten long URLs to share via chat, email, or social media.
  - Click short links to be redirected to the original URL.

### 5. Functional Requirements

- **Create Short URL**
  - Input: long URL (valid HTTP/HTTPS).
  - Output: short URL (base domain + short path, e.g. `https://s.io/abc123`).
  - Validate that the input is a well-formed URL.
  - Reject obviously invalid or unsupported schemes.

- **Redirect Short URL**
  - When a user visits a short URL, look up the corresponding long URL.
  - Return an HTTP redirect (e.g. 301/302) to the original URL.
  - Handle unknown short codes with a friendly error page.

- **Basic Operations**
  - Service health endpoint for monitoring.
  - Admin-only operation to remove/break a link (can be manual/DB-level in V1).

### 6. Non-functional Requirements & Constraints

- **Traffic & Scale**
  - Up to **10K new URLs/day**.
  - Redirect volume is modest (read-heavy vs writes) but still should be responsive.

- **Performance**
  - Redirect latency: target **< 100ms** from service (excluding client network).

- **Reliability**
  - Occasional downtime acceptable (no strict SLA).
  - Data durability for created links is required (links must keep working).

- **Cost & Deployment**
  - **Single region** deployment.
  - Prefer a **single DB instance** and a **small stateless API**.
  - Minimize cloud services to keep cost low.

### 7. Success Metrics

- > 99% of redirects succeed without error.
- Median redirect latency (server-side) < 100ms.
- System can handle 10K URL creations/day without manual intervention.

### 8. Open Questions (for you to decide in the design)

- Should short codes be **deterministic** per URL or always unique?
- How to handle **malicious or unsafe URLs** (if at all) at this stage?
- What HTTP status code will be used for redirects (301 vs 302) and why?

