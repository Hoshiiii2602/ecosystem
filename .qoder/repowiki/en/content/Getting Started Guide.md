# Getting Started Guide

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [docker-compose.yml](file://docker-compose.yml)
- [backend/package.json](file://backend/package.json)
- [cms/package.json](file://cms/package.json)
- [mobile/pubspec.yaml](file://mobile/pubspec.yaml)
- [backend/src/main.ts](file://backend/src/main.ts)
- [backend/src/app.module.ts](file://backend/src/app.module.ts)
- [cms/src/lib/api.ts](file://cms/src/lib/api.ts)
- [cms/src/app/layout.tsx](file://cms/src/app/layout.tsx)
- [mobile/lib/core/api/api_client.dart](file://mobile/lib/core/api/api_client.dart)
- [mobile/lib/main.dart](file://mobile/lib/main.dart)
- [scripts/start.sh](file://scripts/start.sh)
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
This guide helps you set up the ECOSYSTEM retail management system quickly and reliably. It covers prerequisites, Docker Compose-based quick start, environment configuration, database migration, development setup for each platform (NestJS backend, Next.js CMS, Flutter mobile app), verification steps, default credentials after store registration, network configuration for the mobile app, and Ngrok tunneling for remote testing.

The system includes:
- Backend API (NestJS)
- CMS Admin (Next.js)
- Mobile App (Flutter)
- PostgreSQL database
- Redis cache
- MinIO storage
- Ngrok tunnel for exposing the API to mobile devices

## Project Structure
At a high level, the repository is organized into three main applications plus shared infrastructure:
- backend: NestJS server with Prisma ORM and PostgreSQL
- cms: Next.js web administration panel
- mobile: Flutter mobile application
- scripts: Utility scripts for starting/stopping services
- docker-compose.yml: Defines all services and their dependencies

```mermaid
graph TB
subgraph "Infrastructure"
PG["PostgreSQL"]
RD["Redis"]
MG["MinIO"]
NG["Ngrok Tunnel"]
end
subgraph "Backend"
BE["NestJS API<br/>Port 3000 (container)<br/>Host 3002"]
end
subgraph "CMS"
CMS["Next.js Admin<br/>Port 3000 (container)<br/>Host 3001"]
end
subgraph "Mobile"
MOB["Flutter App"]
end
CMS --> BE
MOB --> NG
NG --> BE
BE --> PG
BE --> RD
BE --> MG
```

**Diagram sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [backend/src/main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [mobile/lib/core/api/api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)

**Section sources**
- [README.md:1-63](file://README.md#L1-L63)
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)

## Core Components
- Backend (NestJS): REST API with JWT authentication, Prisma ORM, and global validation pipes. Exposed on port 3000 inside the container and mapped to host port 3002.
- CMS (Next.js): Web admin UI that calls the backend via an axios client configured with NEXT_PUBLIC_API_URL.
- Mobile (Flutter): POS app using Dio for HTTP requests, secure token storage, and automatic token refresh on 401.
- Infrastructure: PostgreSQL, Redis, MinIO, and Ngrok are orchestrated by Docker Compose.

Key entry points:
- Backend bootstrap: [backend/src/main.ts](file://backend/src/main.ts)
- Backend module composition: [backend/src/app.module.ts](file://backend/src/app.module.ts)
- CMS API client: [cms/src/lib/api.ts](file://cms/src/lib/api.ts)
- Mobile API client: [mobile/lib/core/api/api_client.dart](file://mobile/lib/core/api/api_client.dart)
- Mobile app entry: [mobile/lib/main.dart](file://mobile/lib/main.dart)

**Section sources**
- [backend/src/main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [backend/src/app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [mobile/lib/core/api/api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [mobile/lib/main.dart:1-76](file://mobile/lib/main.dart#L1-L76)

## Architecture Overview
The system uses a layered architecture:
- Presentation layer: CMS (web) and Mobile (Flutter)
- API layer: NestJS backend
- Data layer: PostgreSQL, Redis, MinIO
- Networking: Ngrok exposes the backend to mobile devices over the internet

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant DC as "Docker Compose"
participant BE as "NestJS Backend"
participant DB as "PostgreSQL"
participant RD as "Redis"
participant ST as "MinIO"
participant CMS as "Next.js CMS"
participant MOB as "Flutter Mobile"
participant NG as "Ngrok Tunnel"
Dev->>DC : Start services
DC->>DB : Create/attach volume
DC->>RD : Create/attach volume
DC->>BE : Build and run
DC->>CMS : Build and run
BE->>DB : Connect and migrate schema
BE->>RD : Connect for caching
BE->>ST : Connect for storage
CMS->>BE : HTTP requests (NEXT_PUBLIC_API_URL)
MOB->>NG : HTTP requests via Ngrok URL
NG->>BE : Forward requests
```

**Diagram sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [backend/src/main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [mobile/lib/core/api/api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)

## Detailed Component Analysis

### Prerequisites
- Docker and Docker Compose installed and running
- Node.js (for local development of backend and CMS)
- Flutter SDK (for mobile app development)
- PostgreSQL client tools (optional, for direct DB access)
- Ngrok account and authtoken (for remote mobile testing)

Notes:
- The README instructs to copy .env.example to .env and fill NGROK_AUTHTOKEN before starting.
- The backend automatically migrates the database when it starts.

**Section sources**
- [README.md:1-63](file://README.md#L1-L63)

### Quick Start with Docker Compose
Steps:
1. Ensure you have copied .env.example to .env and set NGROK_AUTHTOKEN if you plan to use Ngrok.
2. Start all services:
   - Run: ./scripts/start.sh
3. Access services:
   - Backend API: http://localhost:3002
   - CMS Admin: http://localhost:3001
   - Database: PostgreSQL on localhost:5432
   - Cache: Redis on localhost:6379
   - Storage: MinIO (check compose for ports)
   - Ngrok: Exposes API to the internet for mobile apps

What happens under the hood:
- Docker Compose builds and runs backend and CMS containers, attaches volumes for PostgreSQL and Redis, and sets environment variables for connectivity.
- The backend listens on port 3000 inside the container and is exposed on host port 3002.
- The CMS listens on port 3000 inside the container and is exposed on host port 3001.

Verification:
- Check logs for successful startup and database migration.
- Open http://localhost:3001 in your browser to access the CMS.
- Use a tool like curl or Postman to call http://localhost:3002 to verify the API is reachable.

**Section sources**
- [README.md:1-63](file://README.md#L1-L63)
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [scripts/start.sh:1-3](file://scripts/start.sh#L1-L3)

### Environment Variables and Configuration
- Backend:
  - DATABASE_URL: PostgreSQL connection string (provided by compose)
  - REDIS_URL: Redis connection string (provided by compose)
  - JWT_SECRET: Secret for signing tokens
  - PORT: Defaults to 3000 inside the container; mapped to 3002 on the host
- CMS:
  - NEXT_PUBLIC_API_URL: Points to the backend host URL (default http://localhost:3002)
- Mobile:
  - Base URL is defined in the mobile API client. For Android emulator, use http://10.0.2.2:3002. For real devices, use the Ngrok URL.

Important:
- The backend enables CORS globally during bootstrap.
- The CMS axios client reads the token from localStorage and attaches Authorization header.

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [backend/src/main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [mobile/lib/core/api/api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)

### Initial Database Migration
- The backend automatically migrates the database when it starts.
- If you need to manually inspect migrations, they reside under backend/prisma/migrations.

Verification:
- Confirm the backend container logs show successful migration.
- Connect to PostgreSQL on localhost:5432 and check tables exist.

**Section sources**
- [README.md:1-63](file://README.md#L1-L63)

### Development Setup: Backend (NestJS)
Local development steps:
1. Install dependencies:
   - cd backend && npm install
2. Configure environment:
   - Copy .env.example to .env and set DATABASE_URL, REDIS_URL, JWT_SECRET, and PORT as needed.
3. Start development server:
   - npm run start:dev
4. Verify:
   - Open http://localhost:3000 (or your configured PORT).

Notes:
- The backend uses ValidationPipe globally and enables CORS.
- The module imports PrismaModule and feature modules (Auth, Users, Stores, Products, etc.).

**Section sources**
- [backend/package.json:1-64](file://backend/package.json#L1-L64)
- [backend/src/main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [backend/src/app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)

### Development Setup: CMS (Next.js)
Local development steps:
1. Install dependencies:
   - cd cms && npm install
2. Configure environment:
   - Set NEXT_PUBLIC_API_URL to point at your backend (e.g., http://localhost:3002).
3. Start development server:
   - npm run dev
4. Verify:
   - Open http://localhost:3001 (or your configured port).

Notes:
- The root layout configures fonts and metadata.
- The axios client attaches Authorization headers from localStorage.

**Section sources**
- [cms/package.json:1-32](file://cms/package.json#L1-L32)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [cms/src/app/layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)

### Development Setup: Mobile (Flutter)
Prerequisites:
- Flutter SDK installed and configured.
- Android/iOS device or emulator ready.

Steps:
1. Get dependencies:
   - cd mobile && flutter pub get
2. Generate code (Freezed, JSON Serializable):
   - flutter pub run build_runner build --delete-conflicting-outputs
3. Configure API URL:
   - For Android Emulator: set baseUrl to http://10.0.2.2:3002
   - For Real Device: set baseUrl to your Ngrok URL
4. Run the app:
   - flutter run

Notes:
- The app initializes Flutter binding, sets system UI overlay style, and uses Riverpod for state.
- The auth gate shows a loading screen while checking stored tokens, then routes to LoginScreen or POSScreen.

**Section sources**
- [mobile/pubspec.yaml:1-91](file://mobile/pubspec.yaml#L1-L91)
- [mobile/lib/core/api/api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [mobile/lib/main.dart:1-76](file://mobile/lib/main.dart#L1-L76)
- [README.md:1-63](file://README.md#L1-L63)

### Network Configuration for Mobile Connectivity
- Android Emulator: Use http://10.0.2.2:<host-port> to reach host services. In this project, the backend is exposed on host port 3002.
- Real Devices: Use Ngrok to expose the backend publicly. Update the mobile API client’s base URL to the Ngrok URL.
- Ngrok Token: Ensure NGROK_AUTHTOKEN is set in .env so the tunnel can be started.

Verification:
- Confirm the Ngrok URL responds to GET requests.
- From the mobile app, ensure requests succeed and tokens are attached.

**Section sources**
- [README.md:1-63](file://README.md#L1-L63)
- [mobile/lib/core/api/api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)

### Ngrok Tunneling Setup for Remote Testing
- Obtain an Ngrok authtoken and set NGROK_AUTHTOKEN in .env.
- Start the tunnel alongside other services.
- Update mobile API client base URL to the Ngrok URL.
- Test login and POS flows from a real device.

Verification:
- Ensure the mobile app can reach the backend via the Ngrok URL.
- Confirm token refresh works when receiving 401 responses.

**Section sources**
- [README.md:1-63](file://README.md#L1-L63)
- [mobile/lib/core/api/api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)

### Default Credentials After Store Registration
- After registering a store on the CMS, the first account will have Owner privileges.
- Use these credentials to log in to both CMS and Mobile app.

Verification:
- Log in to CMS and confirm Owner role.
- Log in to Mobile app and access POS features.

**Section sources**
- [README.md:1-63](file://README.md#L1-L63)

### Verification Steps to Ensure All Services Are Running Correctly
- Backend:
  - Curl http://localhost:3002 or open in browser to verify response.
- CMS:
  - Open http://localhost:3001 and log in.
- Database:
  - Connect to PostgreSQL on localhost:5432 and verify tables.
- Cache:
  - Connect to Redis on localhost:6379 and ping.
- Mobile:
  - Run the app and test login and POS screens.

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [backend/src/main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [mobile/lib/core/api/api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)

## Dependency Analysis
High-level dependency relationships:
- CMS depends on Backend via NEXT_PUBLIC_API_URL.
- Mobile depends on Backend via Ngrok URL or localhost for emulator.
- Backend depends on PostgreSQL, Redis, and MinIO.

```mermaid
graph LR
CMS["CMS (Next.js)"] --> BE["Backend (NestJS)"]
MOB["Mobile (Flutter)"] --> BE
BE --> PG["PostgreSQL"]
BE --> RD["Redis"]
BE --> ST["MinIO"]
```

**Diagram sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [mobile/lib/core/api/api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [cms/package.json:1-32](file://cms/package.json#L1-L32)
- [backend/package.json:1-64](file://backend/package.json#L1-L64)
- [mobile/pubspec.yaml:1-91](file://mobile/pubspec.yaml#L1-L91)

## Performance Considerations
- Use Docker Compose for consistent environments and faster iteration.
- Keep database connections pooled and avoid unnecessary queries in hot paths.
- Enable Redis caching where applicable to reduce database load.
- For mobile, prefer Ngrok only for testing; use internal networks for production.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Backend not reachable on host port 3002:
  - Ensure Docker Compose is running and the backend container is healthy.
  - Check logs for errors related to DATABASE_URL or REDIS_URL.
- CMS cannot connect to backend:
  - Verify NEXT_PUBLIC_API_URL points to http://localhost:3002.
  - Ensure CORS is enabled (it is enabled by default in backend bootstrap).
- Mobile app cannot connect:
  - For Android Emulator, use http://10.0.2.2:3002.
  - For real devices, update the base URL to your Ngrok URL and ensure NGROK_AUTHTOKEN is set.
- Token refresh failures:
  - Confirm /auth/refresh endpoint is reachable and returns new tokens.
  - Check secure storage keys (access_token, refresh_token, user_id).
- Database migration errors:
  - Inspect backend logs for migration output.
  - Ensure PostgreSQL is accessible and credentials match DATABASE_URL.

**Section sources**
- [backend/src/main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [mobile/lib/core/api/api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [README.md:1-63](file://README.md#L1-L63)

## Conclusion
You now have a complete guide to set up, configure, and verify the ECOSYSTEM retail management system across all platforms. Use Docker Compose for quick setup, follow the environment configurations, and leverage Ngrok for mobile testing. With the provided troubleshooting tips, you should be able to resolve common setup issues quickly.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Service Ports Summary
- Backend API: Host 3002 (Container 3000)
- CMS Admin: Host 3001 (Container 3000)
- PostgreSQL: Host 5432
- Redis: Host 6379
- MinIO: Refer to docker-compose.yml for exposed ports
- Ngrok: Public URL for mobile access

**Section sources**
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)