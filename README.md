# Global Auth Service – System Design & Implementation Plan  
**Backend Assignment**  
**Domain Chosen:** 2. Global Auth Service (SSO, Centralized User Management, Role-Based Access Control)   
This document outlines the system design and implementation plan for the Global Auth Service, selected from the provided domains. The service will provide Single Sign-On (SSO), centralized user management, and Role-Based Access Control (RBAC) for multiple independent projects (e.g., ShopCardd, OMS, DMS, Courier App). It will act as a standalone microservice that these projects can integrate with, ensuring secure, scalable authentication without duplicating logic across apps.

The design prioritizes scalability, security, and isolation between projects via multi-tenancy. We assume the service will handle high traffic, potentially from 10+ projects, and include features like token-based auth, session management, and role permissions.

### 1. High-Level Architecture Diagram  
![High-Level Architecture](diagrams/architecture.png)  
*Client apps (ShopCardd, OMS, DMS, Courier) → API Gateway → Global Auth Service backed by PostgreSQL + Redis + Kafka*

**Key Components:**
- API Gateway (Kong/Traefik/Nginx) – validates X-API-Key, rate limiting, routing
- Auth Service – Node.js + Express (core business logic)
- PostgreSQL – persistent storage with strict multi-tenancy
- Redis – session store, token blacklist, refresh tokens
- Kafka – async events (email verification, audit logs, password reset)

**Data Flow Example (Login from ShopCardd):**
1. ShopCardd sends → POST /login + X-API-Key header
2. API Gateway validates API key → identifies project_id
3. Auth Service checks credentials against users table filtered by project_id
4. Generates JWT (with project_id & roles in claims)
5. Stores refresh token in Redis
6. Returns access_token + refresh_token to ShopCardd

---

### 2. Database Schema & Multi-Tenancy Strategy  

![Database ER Diagram](diagrams/er-diagram.png)

**Multi-Tenancy Approach (Most Critical Part):**
- Shared database, shared schema
- Every table has project_id column (foreign key to projects table)
- API key → project_id mapping done at API Gateway / middleware level
- All queries automatically filter by project_id (enforced in code + PostgreSQL Row-Level Security as defense-in-depth)
- Project A can NEVER see or touch Project B’s users/roles

**Core Tables:**
- projects (id, name, api_key [unique], created_at)
- users (id, project_id*, email [unique per project], password_hash, is_verified, created_at)
- roles (id, project_id*, name, permissions JSONB → ["users:read", "orders:write"])
- user_roles (user_id*, role_id*)
- sessions (session_id, user_id*, jwt_token_hash, expires_at, ip, device)

**Why PostgreSQL + RLS?**  
→ ACID compliance, excellent JSONB support for permissions, native Row-Level Security gives guaranteed isolation even if code has a bug.

---

### 3. Integration & Implementation Plan  

**Key API Endpoints (REST + JSON):**
- POST   /api/v1/auth/register
- POST   /api/v1/auth/login          → returns access_token (JWT) + refresh_token
- POST   /api/v1/auth/refresh
- POST   /api/v1/auth/logout
- GET    /api/v1/auth/me             → validates token + returns user + roles
- POST   /api/v1/roles/create
- POST   /api/v1/roles/assign

**Failure Handling & Resilience:**
- 3rd-party failure (e.g. SendGrid down) → exponential backoff + dead-letter queue
- Redis down → fallback to DB (slower but safe)
- DB connection loss → connection pool with retry
- Brute-force protection → 5 failed logins → 15 min lockout per email/IP
- Rate limiting at gateway → 100 req/min per API key
- Circuit breaker on external calls

### 4. Roadmap – Micro-Steps 

**Phase 1** – Setup & Foundation   
- Repo + Docker Compose (Postgres + Redis + Kafka)  
- ORM setup (Prisma/Sequelize) + migrations  

**Phase 2** – Core Auth Flow   
- Register / Login / JWT generation  
- Password hashing + email verification via Kafka  

**Phase 3** – Security & Multi-Tenancy 
- X-API-Key middleware → extract project_id  
- Enforce project_id filter on every query  
- RBAC middleware (check permissions from JWT claims)  
- Row-Level Security policies in PostgreSQL  

**Phase 4** – Advanced Features  
- Refresh token rotation + Redis blacklist  
- Social login (Google OAuth2)  
- Audit logging to Kafka  

**Phase 5** – Testing & Deployment 
- Load test (10k concurrent logins)  
- Kubernetes manifests + CI/CD  
- Monitoring (Prometheus + Grafana dashboards)

Scales effortlessly to 50+ projects – just add more pods and horizontal DB sharding later if needed.

**Diagrams**  
- [Architecture Diagram]
- [Database ER Diagram]

**Full Detailed PDF**  
→ [Global Auth Service Design.pdf]

Ready to discuss or jump into implementation.ResponseClient App e.g., ShopCarddAPI GatewayClient App e.g., OMSClient App e.g., DMSGlobal Auth ServicePostgreSQL DBRedis CacheKafka Queue
This diagram shows how multiple apps connect securely, with data isolation enforced at the service level.
