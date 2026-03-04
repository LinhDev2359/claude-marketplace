# Skill: System Design

## Trigger
Activate when the user asks to design a system, architecture, or service — phrases like "thiết kế hệ thống", "system design", "kiến trúc", "architecture", "design pattern", "microservices", "scalable system".

## Purpose
Produce a comprehensive system design covering architecture, components, data flow, and trade-offs.

## Process

### Step 1 — Clarify Scale & Constraints
- Expected QPS / DAU / MAU
- Read-heavy vs write-heavy?
- Consistency vs availability trade-off (CAP)?
- Latency requirements
- Budget / team size

### Step 2 — High-Level Architecture
Choose and justify architecture style:
- Monolith vs Microservices vs Modular Monolith
- Synchronous (REST/gRPC) vs Asynchronous (Message Queue)
- Event-driven architecture

Draw text diagram:
```
Client → API Gateway → [Service A] → DB-A
                     → [Service B] → DB-B
                     → [Cache Layer]
                     → [Message Queue] → [Worker Service]
```

### Step 3 — Component Design
For each major component:
- Responsibility
- Technology choice + reasoning
- Interface (API contract or event schema)
- Failure mode & fallback

### Step 4 — Data Design Overview
- Data partitioning strategy (sharding, partitioning)
- Replication strategy (read replicas, multi-region)
- Caching strategy (CDN, Redis, in-memory)
- Data consistency model

### Step 5 — API Design Summary
Define key endpoints:
```
POST /api/v1/resource     → Create
GET  /api/v1/resource/:id → Read
PUT  /api/v1/resource/:id → Update
DELETE /api/v1/resource/:id → Delete
```

### Step 6 — Cross-Cutting Concerns
- Authentication & Authorization (JWT, OAuth2, RBAC)
- Observability (logging, metrics, tracing)
- Rate limiting & throttling
- Circuit breaker / bulkhead pattern

### Step 7 — Trade-offs & Alternatives
Table of decisions made:
| Decision | Chosen | Alternative | Reason |
|---|---|---|---|

## Output Format
Structured markdown with ASCII diagrams, tables, and justified decisions.
