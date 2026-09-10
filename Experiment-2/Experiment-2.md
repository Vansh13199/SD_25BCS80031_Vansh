# Experiment 2 — System Design of Netflix

**Name:** Vansh  
**UID:** 25BCS80031  
**Subject:** System Design  

---

### Screenshots

![High-Level Architecture Diagram](Screenshot%202026-09-10%20100033.png)

![Functional & Non-Functional Requirements](Screenshot%202026-09-10%20100042.png)

![Core API Endpoints](Screenshot%202026-09-10%20100048.png)

![Detailed Capacity Estimation](Screenshot%202026-09-10%20100102.png)

---

## 1. Objective

To design a scalable, highly available video streaming platform (Netflix) covering functional & non-functional requirements, capacity estimation, API design, high-level architecture, and data storage strategy.

---

## 2. Functional Requirements

| # | Feature |
|---|---------|
| 1 | User signup / login |
| 2 | User profiles |
| 3 | Watch video |
| 4 | Pause / resume / seek |
| 5 | Adaptive video quality (ABR) |
| 6 | Continue watching |
| 7 | Watch history |
| 8 | My List |
| 9 | Subscription / payment |

---

## 3. Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| **High Availability** | 99.99%+ uptime |
| **Scalability** | Millions of concurrent users |
| **Low Latency** | API response < 200–500 ms |
| **Playback Startup** | ~1–3 sec |
| **Fault Tolerance** | No single point of failure |
| **Durability** | No loss of user / watch data |
| **Global Availability** | Multi-region deployment |
| **Security** | Encryption, authentication, authorization |

---

## 4. Capacity Estimation

### 4.1 Users

| Metric | Value |
|--------|-------|
| Total users | 300 M |
| DAU (Daily Active Users) | 100 M |
| Peak concurrent users (30% of DAU) | 30 M |
| Average session duration | 1.5 hours |

### 4.2 API Requests

- Assume **10 API requests/user/min**
- Peak: `30M × 10 / 60 ≈ 5M RPS`
- With **2× capacity buffer** → Design for **≈ 10M RPS**

### 4.3 Video Streaming Bandwidth

| Metric | Value |
|--------|-------|
| Average bitrate | 5 Mbps/user |
| Concurrent users | 30 M |
| Bandwidth | 30M × 5 Mbps = **150 Tbps** |
| With 2× headroom | **≈ 300 Tbps** |

> Therefore, use a **distributed CDN** (Open Connect).

### 4.4 Video Storage

| Metric | Value |
|--------|-------|
| Titles | ~100K |
| Average encoded video size | 5 GB/title |
| Base storage | 100K × 5 GB = **500 TB** |
| Multiple resolutions/codecs/audio/subtitles (≈10×) | **≈ 5 PB** |
| With replicas, 4K, future growth | **~5–50 PB** |

### 4.5 User Data

| Metric | Value |
|--------|-------|
| DAU | 100 M |
| User/profile data | ≈ 10 KB/user |
| Base | 100M × 10 KB ≈ **1 TB** |
| With watch history, preferences, devices, etc. | **~5–50 TB** |

### 4.6 Cache

- Cache popular: movie metadata, recommendations, search results, user sessions
- Rough requirement: **100 GB – 1 TB+ per region**

### 4.7 Availability

- Target: **99.99%+**
- Multi-region deployment
- Replication
- Automatic failover
- CDN redundancy

---

## 5. Core API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/auth/login` | Login / signup |
| `GET` | `/api/v1/home` | Homepage + recommendations |
| `GET` | `/api/v1/search?q={query}` | Search movies / shows |
| `GET` | `/api/v1/content/{contentId}` | Movie / show details |
| `POST` | `/api/v1/playback` | Create playback session and get signed HLS manifest URL |
| `POST` | `/api/v1/history` | Update watch progress / history |
| `GET` | `/api/v1/my-list` | Get user's list |
| `POST` | `/api/v1/my-list/{contentId}` | Add / remove content |
| `GET` | `/api/v1/subscription` | Get subscription / plan |

---

## 6. High-Level Architecture

```
Client
  │
  ▼
DNS / GeoDNS
  │
  ▼
External Load Balancer  ←  (handles DDoS mitigation)
  │
  ▼
API Gateway
  │
  ▼
Internal Load Balancer
  │
  ▼
┌─────────────────────────────────────────┐
│             Microservices               │
│                                         │
│  ┌──────────┐  ┌──────────────────┐     │
│  │  Search   │  │  Auth/User Svc  │     │
│  └──────────┘  └──────────────────┘     │
│  ┌──────────────┐  ┌────────────────┐   │
│  │ Subscription │  │ Recommendation │   │
│  │   Service    │  │    Service     │   │
│  └──────────────┘  └────────────────┘   │
│  ┌──────────┐  ┌──────────────────┐     │
│  │ Payment  │  │ Playback Service │     │
│  └──────────┘  └──────────────────┘     │
└─────────────────────────────────────────┘
```

### 6.1 Media Playback Pipeline (for media playback only)

```
Playback Service
      │
      ▼
Open Connect ISP CDN  ──►  S3 / Object Storage  ──►  ABR, DRM, Transcoding
```

### 6.2 Search Pipeline

```
Search Service  ──►  OpenSearch / Elasticsearch  ──►  Fuzzy Search / Typo Correction
```

### 6.3 Notification Pipeline

```
Microservices  ──►  Message Queue (Kafka, SQS)  ──►  Push Notification & Email Workers
                                                        (FCM, APNs, SES)
                          │
                          ▼
                   Dead Letter Queue (DLQ)
                   (for retries & failure handling)
```

### 6.4 Caching & Database Layer

```
Microservices
      │
      ▼  (Cache Hit)
Redis / Memcached
      │  (Cache Miss)
      ▼
Multi-AZ Replication & Sharding Database  ──►  Read Replicas
```

---

## 7. Database Design

| Database | Type | Use Case |
|----------|------|----------|
| **PostgreSQL** | SQL | Payment data, financial records, hashed login info (with salt & pepper) |
| **Cassandra** | NoSQL | Viewing history, bookmark/resume points, device tokens, user profiles |

---

## 8. Key Design Decisions

1. **CDN (Open Connect):** Netflix's custom CDN deployed inside ISP networks to minimize latency and bandwidth costs for video delivery.
2. **Microservices Architecture:** Each domain (auth, search, payment, playback, etc.) is an independent service enabling independent scaling and deployment.
3. **API Gateway:** Centralized entry point for rate limiting, authentication, routing, and DDoS mitigation.
4. **Message Queues (Kafka/SQS):** Decouple notification and async workflows from request-response paths; DLQ handles failures gracefully.
5. **Multi-AZ Replication & Sharding:** Ensures high availability, fault tolerance, and horizontal scalability at the database layer.
6. **Redis/Memcached Caching:** Reduces database load for hot data like metadata, recommendations, and sessions.
7. **ABR + DRM + Transcoding:** Adaptive Bitrate streaming ensures optimal quality per client; DRM protects content; transcoding generates multiple resolution variants.

---

## 9. Conclusion

This experiment demonstrates the end-to-end system design of a Netflix-like video streaming platform. The architecture addresses scalability (10M+ RPS), high availability (99.99%+), low-latency playback (~1–3 sec startup), and global reach through a microservices-based approach with distributed CDN, caching layers, message queues, and a polyglot persistence strategy using both SQL (PostgreSQL) and NoSQL (Cassandra) databases.
