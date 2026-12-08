# Troubleshooting & FAQ

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [docker-compose.yml](file://docker-compose.yml)
- [backend/package.json](file://backend/package.json)
- [cms/package.json](file://cms/package.json)
- [mobile/pubspec.yaml](file://mobile/pubspec.yaml)
- [backend/src/main.ts](file://backend/src/main.ts)
- [backend/src/app.module.ts](file://backend/src/app.module.ts)
- [backend/src/prisma/prisma.service.ts](file://backend/src/prisma/prisma.service.ts)
- [backend/src/auth/auth.service.ts](file://backend/src/auth/auth.service.ts)
- [cms/src/lib/api.ts](file://cms/src/lib/api.ts)
- [backend/Dockerfile](file://backend/Dockerfile)
- [cms/Dockerfile](file://cms/Dockerfile)
- [scripts/start.sh](file://scripts/start.sh)
- [scripts/logs.sh](file://scripts/logs.sh)
- [scripts/restart.sh](file://scripts/restart.sh)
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
10. [Appendices](#appendices)

## Introduction
This document provides comprehensive troubleshooting and frequently asked questions for the ECOSYSTEM application, covering backend (NestJS), CMS (Next.js), mobile app (Flutter), database connectivity, authentication, build failures, deployment issues, container networking, performance tuning, logging, and escalation procedures. It is designed to help developers and operators diagnose and resolve common problems quickly.

## Project Structure
ECOSYSTEM consists of:
- Backend API (NestJS) with Prisma ORM and PostgreSQL
- CMS Admin (Next.js)
- Mobile App (Flutter)
- Shared infrastructure via Docker Compose (PostgreSQL, Redis)
- Operational scripts for start, logs, and restart

```mermaid
graph TB
subgraph "Infrastructure"
PG["PostgreSQL<br/>port 5432"]
RD["Redis<br/>port 6379"]
end
subgraph "Backend (NestJS)"
BE["ecosystem_backend<br/>container port 3000 -> host 3002"]
end
subgraph "CMS (Next.js)"
CMS["ecosystem_cms<br/>container port 3000 -> host 3001"]
end
subgraph "Mobile (Flutter)"
MOB["Mobile App"]
end
MOB --> |"HTTP"| BE
CMS --> |"HTTP"| BE
BE --> PG
BE --> RD
```

**Diagram sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [backend/src/main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

**Section sources**
- [README.md:1-63](file://README.md#L1-L63)
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)

## Core Components
- Backend bootstrap and configuration
  - Global validation pipe, CORS enabled, listens on PORT or default 3000
  - Config module loaded globally; Prisma service connects/disconnects lifecycle hooks
- Authentication flow
  - Login verifies credentials, generates access and refresh tokens, stores hashed refresh token
  - Refresh token endpoint validates stored hash and issues new tokens
- CMS API client
  - Axios instance with base URL from environment, injects Authorization header from localStorage
- Containerized services
  - Backend runs migrations at startup and serves dist
  - CMS builds and starts Next.js production server

**Section sources**
- [backend/src/main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [backend/src/app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)
- [backend/src/prisma/prisma.service.ts:1-14](file://backend/src/prisma/prisma.service.ts#L1-L14)
- [backend/src/auth/auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [backend/Dockerfile:1-23](file://backend/Dockerfile#L1-L23)
- [cms/Dockerfile:1-23](file://cms/Dockerfile#L1-L23)

## Architecture Overview
The system uses Docker Compose to orchestrate services. The backend depends on PostgreSQL and Redis, while the CMS depends on the backend. The mobile app communicates with the backend over HTTP.

```mermaid
sequenceDiagram
participant Client as "Client (Browser/Mobile)"
participant CMS as "CMS (Next.js)"
participant BE as "Backend (NestJS)"
participant DB as "PostgreSQL"
participant Cache as "Redis"
Client->>CMS : Open admin UI
CMS->>BE : HTTP request (API calls)
BE->>DB : Query/Write data
BE->>Cache : Optional cache operations
BE-->>CMS : JSON response
CMS-->>Client : Rendered pages
Note over BE,DB : PrismaService connects on module init
```

**Diagram sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [backend/src/prisma/prisma.service.ts:1-14](file://backend/src/prisma/prisma.service.ts#L1-L14)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

## Detailed Component Analysis

### Authentication Flow and Error Handling
The authentication service handles login, refresh, and logout. Errors include invalid credentials and unauthorized access when tokens are missing or invalid.

```mermaid
flowchart TD
Start(["Login Request"]) --> FindUser["Find user by email"]
FindUser --> UserFound{"User found?"}
UserFound --> |No| ErrCred["Throw UnauthorizedException"]
UserFound --> |Yes| ComparePass["Compare password"]
ComparePass --> PassOk{"Password matches?"}
PassOk --> |No| ErrCred
PassOk --> |Yes| GenTokens["Generate access + refresh tokens"]
GenTokens --> StoreRefresh["Store hashed refresh token"]
StoreRefresh --> ReturnAuth["Return tokens + user info"]
ErrCred --> End(["Exit"])
ReturnAuth --> End
```

**Diagram sources**
- [backend/src/auth/auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)

**Section sources**
- [backend/src/auth/auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)

### Database Connectivity and Lifecycle
PrismaService connects on module initialization and disconnects on destruction. The backend Dockerfile runs migrations before starting the server.

```mermaid
classDiagram
class PrismaService {
+onModuleInit()
+onModuleDestroy()
}
class AppModule {
+imports
}
AppModule --> PrismaService : "uses"
```

**Diagram sources**
- [backend/src/prisma/prisma.service.ts:1-14](file://backend/src/prisma/prisma.service.ts#L1-L14)
- [backend/src/app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)
- [backend/Dockerfile:1-23](file://backend/Dockerfile#L1-L23)

**Section sources**
- [backend/src/prisma/prisma.service.ts:1-14](file://backend/src/prisma/prisma.service.ts#L1-L14)
- [backend/Dockerfile:1-23](file://backend/Dockerfile#L1-L23)

### CMS API Client Configuration
The CMS creates an axios client with a configurable base URL and attaches Authorization headers from localStorage.

```mermaid
flowchart TD
Init(["Create axios instance"]) --> BaseURL["Set baseURL from env or default"]
BaseURL --> Interceptor["Add request interceptor"]
Interceptor --> TokenCheck{"Token present?"}
TokenCheck --> |Yes| AddHeader["Attach Authorization header"]
TokenCheck --> |No| SkipHeader["Skip header"]
AddHeader --> Send["Send request"]
SkipHeader --> Send
```

**Diagram sources**
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

**Section sources**
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

## Dependency Analysis
Key runtime dependencies and their roles:
- NestJS ecosystem modules (common, core, config, jwt, passport, platform-express)
- Prisma client for database access
- Bcrypt for password hashing
- Axios for HTTP requests in CMS
- Flutter packages for network and state management

```mermaid
graph LR
BE["Backend package.json"] --> Nest["@nestjs/*"]
BE --> Prisma["@prisma/client"]
BE --> Bcrypt["bcrypt"]
CMS["CMS package.json"] --> Next["next"]
CMS --> Axios["axios"]
MOB["Mobile pubspec.yaml"] --> Dio["dio"]
MOB --> Riverpod["flutter_riverpod"]
```

**Diagram sources**
- [backend/package.json:1-64](file://backend/package.json#L1-L64)
- [cms/package.json:1-32](file://cms/package.json#L1-L32)
- [mobile/pubspec.yaml:1-91](file://mobile/pubspec.yaml#L1-L91)

**Section sources**
- [backend/package.json:1-64](file://backend/package.json#L1-L64)
- [cms/package.json:1-32](file://cms/package.json#L1-L32)
- [mobile/pubspec.yaml:1-91](file://mobile/pubspec.yaml#L1-L91)

## Performance Considerations
- Database connection pooling: Ensure Prisma pool settings match workload; avoid excessive connections under scale-to-zero environments.
- JWT token size: Keep payloads minimal to reduce overhead.
- Network latency: Use local development proxies or tunnels carefully; ensure correct base URLs for mobile clients.
- Caching: Consider Redis usage patterns for hot reads; validate TTLs and invalidation strategies.
- Build times: Multi-stage Dockerfiles reduce image sizes and speed up deployments.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Database Connection Problems
Symptoms:
- Backend fails to start due to inability to connect to PostgreSQL
- Migration errors during startup

Checks and fixes:
- Verify PostgreSQL container is running and ports exposed correctly
- Confirm DATABASE_URL environment variable format and credentials
- Ensure migrations run at startup via Docker CMD
- Check container logs for connection errors

Commands:
- View logs: `./scripts/logs.sh`
- Restart services: `./scripts/restart.sh`

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [backend/Dockerfile:1-23](file://backend/Dockerfile#L1-L23)
- [scripts/logs.sh:1-3](file://scripts/logs.sh#L1-L3)
- [scripts/restart.sh:1-4](file://scripts/restart.sh#L1-L4)

### Authentication Errors
Symptoms:
- Invalid credentials on login
- Access Denied on refresh token
- Missing or invalid Authorization header in CMS requests

Checks and fixes:
- Validate user existence and password hash comparison
- Ensure refresh token exists and matches stored hash
- Confirm CMS axios interceptor sets Authorization header from localStorage
- Verify JWT_SECRET consistency between backend and any token consumers

**Section sources**
- [backend/src/auth/auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

### Build Failures
Symptoms:
- TypeScript compilation errors
- NestJS build fails
- Flutter code generation fails

Checks and fixes:
- Backend: Run `npm run build` inside backend directory; ensure dependencies installed
- CMS: Run `npm run build`; verify Next.js version compatibility
- Mobile: Generate Freezed and JSON Serializable files using build_runner; ensure SDK version matches pubspec constraints

Commands:
- Backend build: `cd backend && npm run build`
- CMS build: `cd cms && npm run build`
- Mobile generate: `cd mobile && flutter pub run build_runner build --delete-conflicting-outputs`

**Section sources**
- [backend/package.json:1-64](file://backend/package.json#L1-L64)
- [cms/package.json:1-32](file://cms/package.json#L1-L32)
- [mobile/pubspec.yaml:1-91](file://mobile/pubspec.yaml#L1-L91)

### Deployment Issues
Symptoms:
- Services not reachable on expected ports
- CMS cannot reach backend
- Mobile app cannot connect to backend

Checks and fixes:
- Confirm docker-compose port mappings: backend 3002, cms 3001
- Ensure NEXT_PUBLIC_API_URL points to backend host port
- For mobile, set baseUrl to Ngrok URL or emulator-specific address per README

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [README.md:1-63](file://README.md#L1-L63)

### Container-Related Issues
Symptoms:
- Port conflicts
- Containers fail to start
- Logs unavailable

Checks and fixes:
- Check for port conflicts on 5432, 6379, 3001, 3002
- Inspect container status and logs
- Use provided scripts to manage lifecycle

Commands:
- Start: `./scripts/start.sh`
- Logs: `./scripts/logs.sh`
- Restart: `./scripts/restart.sh`

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [scripts/start.sh:1-3](file://scripts/start.sh#L1-L3)
- [scripts/logs.sh:1-3](file://scripts/logs.sh#L1-L3)
- [scripts/restart.sh:1-4](file://scripts/restart.sh#L1-L4)

### Network Connectivity Problems
Symptoms:
- CMS requests timeout to backend
- Mobile app cannot reach API

Checks and fixes:
- Verify NEXT_PUBLIC_API_URL matches backend host port
- Ensure firewall rules allow traffic on required ports
- For mobile, confirm baseUrl configuration for device vs emulator

**Section sources**
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [README.md:1-63](file://README.md#L1-L63)

### Logging Configuration and Error Tracking
- Backend logging: Use NestJS logger; enable debug mode via start script if needed
- CMS logging: Browser console for client-side; server logs via Docker logs
- Mobile logging: Flutter devtools and print statements; capture network errors via Dio interceptors

Commands:
- View all service logs: `./scripts/logs.sh`

**Section sources**
- [backend/package.json:1-64](file://backend/package.json#L1-L64)
- [scripts/logs.sh:1-3](file://scripts/logs.sh#L1-L3)

### Performance Issues, Memory Leaks, Slow Queries
- Monitor backend process memory and CPU; use Node.js profiling tools
- Analyze slow queries via database logs and Prisma query logging
- Optimize JWT payload size and database queries

[No sources needed since this section provides general guidance]

### Escalation Procedures and Support Channels
- Collect logs from all containers using `./scripts/logs.sh`
- Reproduce issue locally with minimal steps
- Include environment details (Node version, Docker version, OS)
- Contact support with logs and reproduction steps

[No sources needed since this section summarizes without analyzing specific files]

## Conclusion
This guide consolidates common issues and resolutions across the ECOSYSTEM stack. Use the provided commands and checks to diagnose and fix problems efficiently. For complex issues, escalate with detailed logs and environment information.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Frequently Asked Questions
- How do I start the system?
  - Use `./scripts/start.sh` to build and run all services.
- Where is the backend API accessible?
  - Host port 3002 maps to container port 3000.
- How does the CMS connect to the backend?
  - Via NEXT_PUBLIC_API_URL set in docker-compose; defaults to http://localhost:3002.
- How do I configure the mobile app API URL?
  - Update baseUrl in mobile lib/core/api/api_client.dart per README instructions.

**Section sources**
- [scripts/start.sh:1-3](file://scripts/start.sh#L1-L3)
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [README.md:1-63](file://README.md#L1-L63)