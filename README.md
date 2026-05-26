# Frontier — Centralized API Gateway & N-to-N Middleware Router

> **System Design Case Study** | N-to-N Routing | 5,000 req/min | 10K DAU

## Overview

Frontier is a centralized API gateway and middleware router built to orchestrate **N-to-N connectivity** between mobile applications and content servers.

Rather than functioning as a standalone content backend, Frontier manages a routing flow where:
- **N mobile apps** connect through a **universal API endpoint**
- Requests are **validated via app signatures**
- Proxied to **N corresponding external content servers**
- Returned data is **sanitized, standardized, and transformed** into consistent JSON payloads

## Architecture

![Frontier Ecosystem Architecture](docs/architecture.png)

### Core Components

| Component | Technology | Role |
|-----------|-----------|------|
| **API Gateway** | Frappe Framework | Central router, request validation, orchestration |
| **Database** | MariaDB | Central store for users, configs, global data (30GB → 100GB) |
| **Message Broker** | Redis | Queue management, caching, pub/sub |
| **Background Workers** | Python RQ | Async task processing, data synchronization |
| **Mobile Clients** | React Native / Flutter | N apps connecting via universal endpoint |
| **Content Servers** | Various backends | N distinct app data sources |

### Data Flow

```
Mobile App (App ID + Signature)
    ↓
Universal API Endpoint (Frontier)
    ↓
App Signature Validation
    ↓
Route to Content Server N
    ↓
Fetch Raw Data
    ↓
Sanitize & Standardize
    ↓
Transform to JSON Payload
    ↓
Return to Mobile App
```

## Scale & Performance

| Metric | Value |
|--------|-------|
| **Peak Traffic** | 500–5,000 API requests/minute |
| **Daily Active Users** | 10,000+ |
| **Database Size** | 30GB (scaling to 100GB) |
| **API Latency (P95)** | <500ms (down from 2,500ms) |
| **Latency Reduction** | 80% |

## Key Design Decisions

### 1. N-to-N Routing vs. Point-to-Point
Traditional architectures require each mobile app to connect to its own backend. Frontier's N-to-N model:
- **Reduces client complexity** — apps use one endpoint
- **Centralizes authentication** — single signature validation layer
- **Standardizes responses** — consistent JSON schema across all apps

### 2. Async Background Processing
Python RQ workers handle:
- Data synchronization between content servers
- Cache warming and invalidation
- Batch processing for analytics
- Report generation

### 3. Multi-Tenant Data Isolation
Each app operates in a logical tenant space:
- App ID prefixes all cache keys
- Database queries filtered by app signature
- Worker queues segregated by app

## Performance Optimization

### Before → After

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| API Response Time (P95) | 2,500ms | <500ms | **80% faster** |
| User Complaints | High | Minimal | Satisfaction ↑ |
| Server Load | Unoptimized | Cached + Queued | Efficiency ↑ |

### Techniques Applied
- **Algorithm optimization** — Rewrote slow endpoints, reduced time/space complexity
- **Redis caching** — Hot data cached, cache-aside pattern
- **Query optimization** — Database indexing, query restructuring
- **Async processing** — Moved heavy ops to background workers
- **Connection pooling** — Reused DB connections, reduced overhead

## Tech Stack

```
Backend:     Python, Frappe Framework, Python RQ
Database:    MariaDB (central), Redis (cache/queue)
API Style:   RESTful JSON
Clients:     Mobile apps (iOS, Android)
Infra:       AWS EC2, API Gateway, Route53
```

## My Role

**Lead Architect & Developer** at KAS Mentor

- Designed the entire system architecture from scratch
- Implemented the N-to-N routing middleware
- Built the app signature validation layer
- Optimized API performance (2.5s → 500ms)
- Managed deployment and scaling strategy

## Live Application

The Frontier ecosystem powers **KAS Mentor**, a live e-learning platform:

- **Android**: [Play Store](https://play.google.com/store/apps/details?id=com.kasmentor.studentapp)
- **iOS**: [App Store](https://apps.apple.com/in/app/kas-mentor/id6463204258)
- **Users**: 10,000+ active users

## Status

⚠️ **Architecture documentation only.** Source code is proprietary and not publicly available.

This repository contains:
- ✅ System architecture diagrams
- ✅ Design documentation
- ✅ Performance case studies
- ✅ API contract examples (sanitized)
- ❌ Production source code
- ❌ Database schemas
- ❌ Configuration files

## Contact

**Rohith Mohanan** — Python Backend Engineer  
📧 mohananrohith476@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/rinoricardo)  
🌐 [Portfolio](https://rinothedev.vercel.app)

---

*Open to relocation and visa sponsorship for mid-level backend engineering roles.*
