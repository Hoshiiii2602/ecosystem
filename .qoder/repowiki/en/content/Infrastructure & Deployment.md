# Infrastructure & Deployment

<cite>
**Referenced Files in This Document**
- [docker-compose.yml](file://docker-compose.yml)
- [backend/Dockerfile](file://backend/Dockerfile)
- [cms/Dockerfile](file://cms/Dockerfile)
- [scripts/start.sh](file://scripts/start.sh)
- [scripts/stop.sh](file://scripts/stop.sh)
- [scripts/restart.sh](file://scripts/restart.sh)
- [scripts/logs.sh](file://scripts/logs.sh)
- [backend/src/main.ts](file://backend/src/main.ts)
- [backend/package.json](file://backend/package.json)
- [cms/package.json](file://cms/package.json)
- [cms/src/lib/api.ts](file://cms/src/lib/api.ts)
- [backend/src/auth/auth.module.ts](file://backend/src/auth/auth.module.ts)
- [backend/src/common/guards/jwt-auth.guard.ts](file://backend/src/common/guards/jwt-auth.guard.ts)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive infrastructure and deployment guidance for the ECOSYSTEM system. It covers Docker container orchestration with docker-compose, environment configuration, secrets management, containerized services (PostgreSQL, Redis, Backend API, CMS), operational scripts, scaling considerations, monitoring setup, backup and disaster recovery procedures, maintenance tasks, troubleshooting, and performance optimization recommendations.

## Project Structure
The project uses a multi-service architecture orchestrated by Docker Compose:
- PostgreSQL database service
- Redis cache service
- Backend API (NestJS) service
- CMS (Next.js) service

Each service is defined in docker-compose.yml with explicit dependencies, networking via the default compose network, and persistent volumes for data durability. The backend and CMS are built from their respective Dockerfiles. Operational scripts provide start, stop, restart, and log viewing capabilities.

```mermaid
graph TB
subgraph "Compose Network"
PG["postgres<br/>Port 5432"]
RD["redis<br/>Port 6379"]
BE["backend<br/>Container Port 3000 -> Host 3002"]
CMS["cms<br/>Container Port 3000 -> Host 3001"]
end
BE --> |DATABASE_URL| PG
BE --> |REDIS_URL| RD
CMS --> |NEXT_PUBLIC_API_URL| BE
```

**Diagram sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [backend/src/main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [backend/Dockerfile:1-23](file://backend/Dockerfile#L1-L23)
- [cms/Dockerfile:1-23](file://cms/Dockerfile#L1-L23)

## Core Components
- Postgres: Relational database with persistent volume. Credentials and DB name are supplied via environment variables.
- Redis: In-memory cache with persistent volume.
- Backend: NestJS application that runs Prisma migrations on startup and exposes port 3000 inside the container, mapped to host port 3002.
- CMS: Next.js application configured to call the backend via NEXT_PUBLIC_API_URL.

Environment variables used by services:
- POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB
- DATABASE_URL (constructed from DB credentials and service names)
- REDIS_URL
- JWT_SECRET
- NEXT_PUBLIC_API_URL

Volumes:
- postgres_data: persists PostgreSQL data
- redis_data: persists Redis data

Networking:
- All services share the default Docker Compose network; services resolve each other by service name (e.g., postgres, redis).

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [backend/Dockerfile:1-23](file://backend/Dockerfile#L1-L23)
- [cms/Dockerfile:1-23](file://cms/Dockerfile#L1-L23)

## Architecture Overview
The runtime architecture consists of four primary services:
- PostgreSQL stores relational data and schema migrations are applied at backend startup.
- Redis provides caching and session-related storage as needed by the backend.
- Backend API serves REST endpoints, validates requests, enforces authentication using JWT, and connects to both PostgreSQL and Redis.
- CMS is a Next.js frontend that calls the backend API using NEXT_PUBLIC_API_URL.

```mermaid
sequenceDiagram
participant Client as "Client"
participant CMS as "CMS (Next.js)"
participant BE as "Backend (NestJS)"
participant PG as "PostgreSQL"
participant RD as "Redis"
Client->>CMS : HTTP request
CMS->>BE : API call (NEXT_PUBLIC_API_URL)
BE->>PG : Query/Write data
BE->>RD : Cache operations
BE-->>CMS : JSON response
CMS-->>Client : Rendered UI / Data
```

**Diagram sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [backend/src/main.ts:1-18](file://backend/src/main.ts#L1-L18)

## Detailed Component Analysis

### Docker Compose Orchestration
- Services:
  - postgres: image postgres:15, persistent volume postgres_data, exposed on host port 5432.
  - redis: image redis:7, persistent volume redis_data, exposed on host port 6379.
  - backend: builds from ./backend/Dockerfile, maps host 3002 to container 3000, depends on postgres and redis, sets DATABASE_URL, REDIS_URL, JWT_SECRET.
  - cms: builds from ./cms/Dockerfile, maps host 3001 to container 3000, depends on backend, sets NEXT_PUBLIC_API_URL.
- Networking: Default bridge network; service discovery by name.
- Volumes: Named volumes for data persistence.

```mermaid
flowchart TD
Start(["Compose Up"]) --> Build["Build Images<br/>backend, cms"]
Build --> InitDB["Start postgres + redis"]
InitDB --> StartBE["Start backend<br/>migrate + run"]
StartBE --> StartCMS["Start cms"]
StartCMS --> Ready(["Services Ready"])
```

**Diagram sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [backend/Dockerfile:1-23](file://backend/Dockerfile#L1-L23)
- [cms/Dockerfile:1-23](file://cms/Dockerfile#L1-L23)

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)

### Environment Variables and Secrets Management
- Development vs Production:
  - Use .env files or external secret managers to supply values for DB_USER, DB_PASSWORD, DB_NAME, JWT_SECRET, and NEXT_PUBLIC_API_URL.
  - For production, avoid hardcoding secrets; inject via orchestrator secrets or environment injection mechanisms.
- Key variables:
  - POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB
  - DATABASE_URL (constructed from DB credentials and service hostname)
  - REDIS_URL
  - JWT_SECRET (used by backend auth module and guards)
  - NEXT_PUBLIC_API_URL (used by CMS client)

Best practices:
- Never commit secrets to version control.
- Rotate JWT_SECRET regularly.
- Validate environment presence before starting services.

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [backend/src/auth/auth.module.ts:1-23](file://backend/src/auth/auth.module.ts#L1-L23)
- [backend/src/common/guards/jwt-auth.guard.ts:1-40](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L40)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

### Containerized Services

#### PostgreSQL
- Image: postgres:15
- Persistent storage: postgres_data mounted at /var/lib/postgresql/data
- Ports: 5432 exposed to host
- Configuration: POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB

Operational notes:
- Ensure backups of postgres_data for disaster recovery.
- Use strong passwords and restrict host port exposure in production.

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)

#### Redis
- Image: redis:7
- Persistent storage: redis_data mounted at /data
- Ports: 6379 exposed to host
- Configuration: none required beyond defaults

Operational notes:
- Back up redis_data if stateful usage is enabled.
- Consider TLS and access controls in production.

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)

#### Backend (NestJS)
- Build context: ./backend
- Exposes port 3000 inside container, mapped to host 3002
- Startup command runs Prisma migrations then starts the server
- Reads DATABASE_URL, REDIS_URL, JWT_SECRET
- Enables CORS and global validation pipes

```mermaid
classDiagram
class BackendApp {
+listen(port)
+useGlobalPipes()
+enableCors()
}
class AuthModule {
+registerJwt(secret)
}
class JwtAuthGuard {
+canActivate(context)
-extractTokenFromHeader(request)
}
BackendApp --> AuthModule : "imports"
AuthModule --> JwtAuthGuard : "uses"
```

**Diagram sources**
- [backend/src/main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [backend/src/auth/auth.module.ts:1-23](file://backend/src/auth/auth.module.ts#L1-L23)
- [backend/src/common/guards/jwt-auth.guard.ts:1-40](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L40)

**Section sources**
- [backend/Dockerfile:1-23](file://backend/Dockerfile#L1-L23)
- [backend/src/main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [backend/package.json:1-64](file://backend/package.json#L1-L64)

#### CMS (Next.js)
- Build context: ./cms
- Exposes port 3000 inside container, mapped to host 3001
- Uses NEXT_PUBLIC_API_URL to call the backend
- Axios client attaches Authorization header when token exists

```mermaid
flowchart TD
A["CMS Request"] --> B["axios.create(baseURL=NEXT_PUBLIC_API_URL)"]
B --> C{"Token present?"}
C --> |Yes| D["Add Authorization header"]
C --> |No| E["Send without token"]
D --> F["Call Backend API"]
E --> F
```

**Diagram sources**
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

**Section sources**
- [cms/Dockerfile:1-23](file://cms/Dockerfile#L1-L23)
- [cms/package.json:1-32](file://cms/package.json#L1-32)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

### Deployment Scripts
- start.sh: Builds and starts all services in detached mode.
- stop.sh: Stops and removes containers.
- restart.sh: Stops then starts services.
- logs.sh: Streams live logs for all services.

Usage:
- Run from repository root.
- Ensure Docker Compose is installed and available.

**Section sources**
- [scripts/start.sh:1-3](file://scripts/start.sh#L1-L3)
- [scripts/stop.sh:1-3](file://scripts/stop.sh#L1-L3)
- [scripts/restart.sh:1-4](file://scripts/restart.sh#L1-L4)
- [scripts/logs.sh:1-3](file://scripts/logs.sh#L1-L3)

## Dependency Analysis
Service dependency order enforced by docker-compose:
- backend depends on postgres and redis
- cms depends on backend

```mermaid
graph LR
PG["postgres"] --> BE["backend"]
RD["redis"] --> BE
BE --> CMS["cms"]
```

**Diagram sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)

## Performance Considerations
- Database:
  - Tune PostgreSQL parameters (shared_buffers, work_mem, effective_cache_size) based on workload.
  - Index frequently queried columns; review slow queries.
- Redis:
  - Configure memory limits and eviction policies appropriate for your use case.
- Backend:
  - Enable connection pooling for database and Redis clients.
  - Use compression for API responses where applicable.
  - Profile CPU and memory usage; adjust container resource limits.
- CMS:
  - Leverage Next.js static generation and incremental regeneration where possible.
  - Optimize images and assets; enable CDN for static content.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Backend cannot connect to PostgreSQL:
  - Verify DATABASE_URL includes correct user, password, host (service name), and database name.
  - Check that postgres container is running and ports are accessible.
- Backend cannot connect to Redis:
  - Confirm REDIS_URL points to redis service and port 6379 is reachable.
- Authentication failures:
  - Ensure JWT_SECRET matches between auth module and guard verification.
  - Validate Authorization header format (Bearer token).
- CMS cannot reach backend:
  - Verify NEXT_PUBLIC_API_URL points to the correct host and port (default http://localhost:3002).
  - Check CORS settings on backend if cross-origin requests fail.
- Logs and debugging:
  - Use logs.sh to stream logs across services.
  - Inspect container status and restart as needed.

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [backend/src/auth/auth.module.ts:1-23](file://backend/src/auth/auth.module.ts#L1-L23)
- [backend/src/common/guards/jwt-auth.guard.ts:1-40](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L40)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [scripts/logs.sh:1-3](file://scripts/logs.sh#L1-L3)

## Conclusion
ECOSYSTEM’s infrastructure is orchestrated via Docker Compose with clear service boundaries and dependencies. Environment configuration is centralized through environment variables, enabling separation between development and production. Operational scripts simplify daily tasks such as starting, stopping, restarting, and logging. For production readiness, adopt robust secret management, tune performance parameters, implement monitoring and alerting, and establish backup and disaster recovery procedures.

[No sources needed since this section summarizes without analyzing specific files]