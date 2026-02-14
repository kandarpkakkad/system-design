# 🟢 Week 1 Example (Fully Detailed)

# 📌 Problem 1 — Link Management Platform (TinyURL → Bitly → Enterprise)

## 🎯 Business Context

Your company is building a **link management platform** for marketing teams.

They want:

* short links
* click analytics
* custom domains
* millions of users

You must design something that evolves over time.

---

## 🔹 V1 — MVP (Day 1)

### Requirements

* User inputs long URL → get short URL
* Redirect short → original
* No login needed

### Constraints

* 10K URLs/day
* Low cost
* Single region

### Expectations

Design:

* API
* DB schema
* ID generation strategy
* basic caching

### Focus concepts

👉 hashing, base62, DB schema, read-heavy

---

## 🔹 V2 — Analytics Added (Day 2)

Now marketing team wants:

### New requirements

* Track clicks
* store:

  * timestamp
  * country
  * device
* dashboard with click count

### Traffic

* 10M redirects/day

### Challenges

* write-heavy logging
* avoid slowing redirects

### You must rethink

* async logging?
* queue?
* OLTP vs OLAP?
* schema change?
* event pipeline?

### Focus

👉 queues, event streaming, separation of systems

---

## 🔹 V3 — Scale + Custom Domains (Day 3)

Now it’s used globally.

### Requirements

* 200M links
* 500M redirects/day
* custom domains per customer
* 99.99% availability
* < 50ms latency

### Challenges

* DB too big
* hotspots
* global traffic

### You must rethink

* sharding strategy?
* cache layer?
* CDN?
* replication?
* multi-region?

### Focus

👉 sharding, Redis, CDN, replication

---

## 🔹 V4 — Enterprise Features (Day 4)

Now enterprise customers demand:

### Requirements

* link expiration
* password protected links
* rate limiting
* abuse detection
* bulk link creation
* SLA guarantees

### Challenges

* access control
* background cleanup jobs
* heavy batch processing

### You must rethink

* auth service?
* background workers?
* rate limiter design?
* feature flags?

### Focus

👉 microservices, job queues, rate limiting, cron workers

---

## 🔹 V5 — Interview Twist (Day 5)

Interviewer says:

> Traffic spikes 100× during marketing campaigns. System crashes. Fix it.

You must discuss:

* autoscaling
* caching strategy
* backpressure
* graceful degradation
* circuit breakers

---

### 🎯 Outcome

If your design handles all 5 versions with minimal changes → you’re thinking like SDE-3.

---

# 🔥 Now your 13-Week Plan (with detailed scenarios)

I’ll give similar **deep scenarios** instead of generic titles.

---

# 🟢 Weeks 1–4 — Foundations

### Week 1 — Link Platform (above)

---

### Week 2 — Media Upload & Storage Service (Dropbox-like)

V1: upload/download files
V2: large files (GBs)
V3: global users
V4: versioning + sharing
V5: CDN + deduplication

Concepts:

* object storage
* chunking
* presigned URLs
* metadata DB
* CDN

---

### Week 3 — Chat System (WhatsApp-level evolution)

V1: 1–1 chat
V2: groups
V3: offline delivery
V4: typing/presence
V5: 100M DAU

Concepts:

* WebSockets
* message queues
* fan-out
* storage models

---

### Week 4 — Metrics & Logging Platform (Datadog-lite)

V1: collect logs
V2: search logs
V3: 1TB/day ingestion
V4: real-time alerts
V5: retention policies

Concepts:

* append-only logs
* indexing
* streaming
* batch processing

---

# 🟡 Weeks 5–8 — Real Systems

### Week 5 — Food Delivery (Swiggy/Zomato)

evolution:

* orders → tracking → surge pricing → live location → scale to cities

Concepts:

* geo queries
* real-time updates
* consistency

---

### Week 6 — Payment System (Stripe-lite)

evolution:

* basic payments → retries → idempotency → ledger → fraud detection

Concepts:

* transactions
* exactly-once
* audit logs

---

### Week 7 — Social Feed (Instagram)

evolution:

* posts → followers → feed → ranking → 100M users

Concepts:

* fan-out write vs read
* caching
* ranking pipeline

---

### Week 8 — Video Streaming (YouTube/Netflix)

evolution:

* upload → transcoding → streaming → CDN → global

Concepts:

* blob storage
* queues
* edge caching

---

# 🔴 Weeks 9–12 — Senior Level

### Week 9 — Distributed Cache (Redis-like)

evolution:

* single node → cluster → eviction → replication → failover

---

### Week 10 — Search Engine (Google-lite)

evolution:

* indexing → ranking → scaling → near real-time

---

### Week 11 — Multi-region DB

evolution:

* single leader → multi-leader → conflict resolution → consistency tradeoffs

---

### Week 12 — Design any internal platform at your company

(real SDE-3 skill)

Rewrite something from your job with:

* scale
* failures
* improvements

This gives you promotion-ready stories.

---

### Week 13 — Chess Platform (Multiplayer Gaming)

evolution:

* basic game (bot, local) → online multiplayer → matchmaking → ratings → tournaments & scale

Concepts:

* real-time synchronization
* game state management
* matchmaking algorithms
* rating systems (ELO)
* WebSockets
* state machines

---

# 🔥 Pro Tip (important)

When solving each:
Always ask yourself:

👉 “If traffic becomes 10× tomorrow, what breaks first?”

That question separates seniors from mid-level.

---

If you'd like, next we can:
✅ Deep dive one full system together (step-by-step whiteboard style)
OR
✅ I can create detailed day-by-day tasks for Week 1 only (hour-by-hour)

Pick one system and we’ll start practicing like an interview.
