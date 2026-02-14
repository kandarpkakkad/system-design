# System Design

## Overview

This repository contains **13 system design problems** with incremental Product Requirements Documents (PRDs). Each problem evolves through 5 versions (V1-V5), simulating real-world system growth from MVP to enterprise scale.

The incremental approach helps you:
- Practice system design interviews step-by-step
- Understand how systems evolve with new requirements
- Learn to design systems that can scale gracefully
- Avoid spoilers by revealing requirements incrementally

## Repository Structure

```
System Design/
├── README.md                    # This file
├── docs/
│   └── plan.md                 # 13-week learning plan with detailed scenarios
└── problems/                    # All problem statements and PRDs
    ├── README.md               # Problem index
    ├── 01-link-management/     # Problem 1
    ├── 02-media-storage/       # Problem 2
    ├── 03-chat-system/         # Problem 3
    ├── 04-metrics-logging/     # Problem 4
    ├── 05-food-delivery/       # Problem 5
    ├── 06-payment-system/      # Problem 6
    ├── 07-social-feed/         # Problem 7
    ├── 08-video-streaming/     # Problem 8
    ├── 09-distributed-cache/   # Problem 9
    ├── 10-search-engine/       # Problem 10
    ├── 11-multi-region-db/     # Problem 11
    ├── 12-internal-platform/   # Problem 12
    └── 13-chess-platform/      # Problem 13
```

Each problem folder contains:
- `README.md` - Navigation guide for that problem
- `prd-v1-*.md` through `prd-v5-*.md` - Incremental PRD files

## How to Use This Repository

1. **Start with V1**: Open `prd-v1-*.md` for your chosen problem
2. **Design the system**: Create your design based on V1 requirements
3. **Move to V2**: Only after completing V1, open `prd-v2-*.md`
4. **Iterate**: Continue through V3, V4, and V5 incrementally
5. **Avoid spoilers**: Don't peek at later versions until you've designed for current requirements

## Problem Statements

### 🟢 Weeks 1–4 — Foundations

#### 01 – Link Management Platform (TinyURL → Bitly → Enterprise)
**Evolution**: MVP → Analytics → Scale & Custom Domains → Enterprise Features → Traffic Spikes

**Key Concepts**: Hashing, base62, DB schema, caching, sharding, CDN, queues, event streaming

**PRDs**: [`problems/01-link-management/`](problems/01-link-management/)

---

#### 02 – Media Upload & Storage Service (Dropbox-like)
**Evolution**: Basic Upload → Large Files & Resumable → Global Users → Versioning & Sharing → CDN & Deduplication

**Key Concepts**: Object storage, chunking, presigned URLs, metadata DB, CDN, replication

**PRDs**: [`problems/02-media-storage/`](problems/02-media-storage/)

---

#### 03 – Chat System (WhatsApp-like)
**Evolution**: 1–1 Chat → Group Chat → Offline Delivery → Typing & Presence → Scale to 100M DAU

**Key Concepts**: WebSockets, message queues, fan-out, storage models, sharding

**PRDs**: [`problems/03-chat-system/`](problems/03-chat-system/)

---

#### 04 – Metrics & Logging Platform (Datadog-lite)
**Evolution**: Collect Logs → Search Logs → 1TB/day Ingestion → Real-time Alerts → Retention Policies

**Key Concepts**: Append-only logs, indexing, streaming, batch processing, retention

**PRDs**: [`problems/04-metrics-logging/`](problems/04-metrics-logging/)

---

### 🟡 Weeks 5–8 — Real Systems

#### 05 – Food Delivery (Swiggy/Zomato-like)
**Evolution**: Basic Orders → Order Tracking → Surge Pricing → Live Location → Scale to Multiple Cities

**Key Concepts**: Geo queries, real-time updates, consistency, location tracking, dynamic pricing

**PRDs**: [`problems/05-food-delivery/`](problems/05-food-delivery/)

---

#### 06 – Payment System (Stripe-lite)
**Evolution**: Basic Payments → Retries & Reliability → Idempotency → Ledger & Audit → Fraud Detection

**Key Concepts**: Transactions, exactly-once semantics, audit logs, idempotency, fraud detection

**PRDs**: [`problems/06-payment-system/`](problems/06-payment-system/)

---

#### 07 – Social Feed (Instagram-like)
**Evolution**: Basic Posts → Followers & Following → Feed Generation → Ranking & Relevance → Scale to 100M Users

**Key Concepts**: Fan-out write vs read, caching, ranking pipeline, sharding, feed optimization

**PRDs**: [`problems/07-social-feed/`](problems/07-social-feed/)

---

#### 08 – Video Streaming (YouTube/Netflix-like)
**Evolution**: Basic Upload → Transcoding Pipeline → Streaming Playback → CDN Integration → Global Scale

**Key Concepts**: Blob storage, queues, edge caching, transcoding, CDN, multi-region

**PRDs**: [`problems/08-video-streaming/`](problems/08-video-streaming/)

---

### 🔴 Weeks 9–12 — Senior Level

#### 09 – Distributed Cache (Redis-like)
**Evolution**: Single Node → Cluster Mode → Eviction Policies → Replication → Failover & High Availability

**Key Concepts**: Consistent hashing, eviction algorithms (LRU/LFU), replication, leader election, failover

**PRDs**: [`problems/09-distributed-cache/`](problems/09-distributed-cache/)

---

#### 10 – Search Engine (Google-lite)
**Evolution**: Basic Indexing → Ranking Algorithms → Scaling Infrastructure → Near Real-time Updates → Advanced Features

**Key Concepts**: Inverted index, ranking (TF-IDF, PageRank), sharding, distributed search, indexing

**PRDs**: [`problems/10-search-engine/`](problems/10-search-engine/)

---

#### 11 – Multi-region Database
**Evolution**: Single Leader Replication → Multi-leader Setup → Conflict Resolution → Consistency Tradeoffs → Advanced Replication

**Key Concepts**: Replication, consistency models, conflict resolution, CAP theorem, quorum reads/writes

**PRDs**: [`problems/11-multi-region-db/`](problems/11-multi-region-db/)

---

#### 12 – Internal Platform (Custom)
**Evolution**: Initial Platform Scope → Scale Requirements → Failure Handling → Performance Improvements → Advanced Features

**Key Concepts**: Platform design, scaling, resilience, optimization (customize based on your platform)

**PRDs**: [`problems/12-internal-platform/`](problems/12-internal-platform/)

---

### 🎮 Week 13 — Gaming Platform

#### 13 – Chess Platform (Multiplayer Gaming)
**Evolution**: Basic Game (Bot, Local) → Online Multiplayer → Matchmaking Engine → User Profiles & Ratings → Tournaments & Scale

**Key Concepts**: Real-time synchronization, game state management, matchmaking algorithms, rating systems (ELO), WebSockets, state machines

**PRDs**: [`problems/13-chess-platform/`](problems/13-chess-platform/)

---

## Learning Plan

For a detailed 13-week learning plan with day-by-day breakdowns and interview-style scenarios, see [`docs/plan.md`](docs/plan.md).

## PRD Structure

Each PRD file follows a consistent structure:

1. **Summary** - High-level overview
2. **Goals** - What this version aims to achieve
3. **Non-goals** - What's explicitly out of scope
4. **Users & Use Cases** - Who uses the system and how
5. **Functional Requirements** - What the system must do
6. **Non-functional Requirements & Constraints** - Performance, scale, reliability
7. **Success Metrics** - How to measure success
8. **Open Questions** - Design decisions for you to make

## Key Principles

When designing each system, always ask:

> **"If traffic becomes 10× tomorrow, what breaks first?"**

This question separates senior engineers from mid-level ones.

### Design Considerations

- **Start simple**: Design for current requirements, not future ones
- **Plan for evolution**: Make minimal changes when new requirements arrive
- **Think about scale**: Consider bottlenecks early
- **Handle failures**: Design for resilience
- **Optimize later**: Don't over-engineer the MVP

## Author

- **Kandarp Kakkad**

## Contributing

This repository is designed for personal learning and interview preparation. Each problem is structured to simulate real interview scenarios where requirements evolve incrementally.

## License

This repository is for educational purposes.

---

**Happy Designing! 🚀**

Start with Problem 1 and work through each version incrementally. Remember: the goal is to design systems that can evolve gracefully with minimal changes.
