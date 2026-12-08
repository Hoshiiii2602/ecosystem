# Development Guidelines

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [ARCHITECTURE.md](file://ARCHITECTURE.md)
- [API_SPECIFICATION.md](file://API_SPECIFICATION.md)
- [DATABASE_DESIGN.md](file://DATABASE_DESIGN.md)
- [backend/package.json](file://backend/package.json)
- [backend/tsconfig.json](file://backend/tsconfig.json)
- [backend/.prettierrc](file://backend/.prettierrc)
- [cms/package.json](file://cms/package.json)
- [cms/eslint.config.mjs](file://cms/eslint.config.mjs)
- [mobile/pubspec.yaml](file://mobile/pubspec.yaml)
- [mobile/analysis_options.yaml](file://mobile/analysis_options.yaml)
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
This document provides comprehensive development guidelines for contributing to the ECOSYSTEM project, covering code standards, Git workflow, coding conventions per platform, debugging and logging best practices, environment setup, IDE configuration, documentation maintenance, API specification updates, and quality assurance through automated checks and testing. The goal is to ensure consistent, high-quality contributions across Backend (NestJS), CMS (Next.js), and Mobile (Flutter).

## Project Structure
The repository contains three main applications and shared infrastructure:
- backend: NestJS API with Prisma ORM and PostgreSQL
- cms: Next.js web administration
- mobile: Flutter mobile application
- scripts: Operational scripts for starting/stopping services

```mermaid
graph TB
subgraph "Client Apps"
A["CMS Web (Next.js)"]
B["Mobile App (Flutter)"]
end
subgraph "Backend"
C["NestJS API"]
D["Prisma ORM"]
end
subgraph "Infrastructure"
E["PostgreSQL"]
F["Redis"]
G["MinIO"]
H["Ngrok Tunnel"]
end
A --> H
B --> H
H --> C
C --> D
D --> E
C --> F
C --> G
```

**Diagram sources**
- [ARCHITECTURE.md:1-56](file://ARCHITECTURE.md#L1-L56)

**Section sources**
- [README.md:1-63](file://README.md#L1-L63)
- [ARCHITECTURE.md:1-56](file://ARCHITECTURE.md#L1-L56)

## Core Components
- Backend (NestJS): Modular architecture, JWT authentication, RBAC guards/decorators, Prisma integration, multi-tenancy via store_id.
- CMS (Next.js): Component-based UI, server state management, ESLint configured with Next.js rules.
- Mobile (Flutter): Clean Architecture, Riverpod state management, JSON serialization with Freezed/json_serializable, Dio HTTP client.

Key configuration files:
- TypeScript: strict mode enabled, ES2023 target, NodeNext module resolution
- Linting: Oxlint for backend, ESLint for CMS, Dart analyzer for mobile
- Formatting: Prettier for backend
- Testing: Vitest for backend, Flutter test framework for mobile

**Section sources**
- [backend/package.json:1-64](file://backend/package.json#L1-L64)
- [backend/tsconfig.json:1-24](file://backend/tsconfig.json#L1-L24)
- [cms/package.json:1-32](file://cms/package.json#L1-L32)
- [cms/eslint.config.mjs:1-19](file://cms/eslint.config.mjs#L1-L19)
- [mobile/pubspec.yaml:1-91](file://mobile/pubspec.yaml#L1-L91)
- [mobile/analysis_options.yaml:1-29](file://mobile/analysis_options.yaml#L1-L29)

## Architecture Overview
The system follows a microservices-ready monolith approach with clear separation between client apps and backend services. Ngrok exposes the backend to clients during local development. Multi-tenancy is enforced at the database layer using store_id.

```mermaid
sequenceDiagram
participant Client as "Client App"
participant Ngrok as "Ngrok Tunnel"
participant API as "NestJS API"
participant ORM as "Prisma ORM"
participant DB as "PostgreSQL"
Client->>Ngrok : HTTP Request
Ngrok->>API : Forward Request
API->>ORM : Data Access
ORM->>DB : Query/Transaction
DB-->>ORM : Result
ORM-->>API : Typed Data
API-->>Ngrok : Response
Ngrok-->>Client : Response
```

**Diagram sources**
- [ARCHITECTURE.md:1-56](file://ARCHITECTURE.md#L1-L56)

## Detailed Component Analysis

### Backend (NestJS) Development Guidelines
- TypeScript Configuration
  - Strict mode enabled; ES2023 target; NodeNext module resolution; isolated modules; decorator metadata enabled; source maps; incremental builds; skipLibCheck enabled.
  - Types include vitest globals and node.
- Linting and Formatting
  - Linting uses Oxlint with type-aware checks.
  - Formatting uses Prettier with single quotes and trailing commas.
- Scripts and Tooling
  - Build, start, debug, lint, format, test, coverage, e2e tests are available.
  - Postinstall syncs Prisma skills.
- Coding Conventions
  - Use DTOs for request validation and transformation.
  - Apply Guards and Decorators for auth and authorization.
  - Organize by feature modules with controllers, services, DTOs, and tests co-located.
- Error Handling
  - Use NestJS exception filters and standardized error responses aligned with API spec.
- Logging
  - Centralized logging recommended; avoid console logs in production.
- Testing
  - Unit tests with Vitest; E2E tests with separate config.

```mermaid
flowchart TD
Start(["Request"]) --> Validate["Validate DTO"]
Validate --> Auth["Auth Guard"]
Auth --> Role["Role/Permission Guard"]
Role --> Controller["Controller Handler"]
Controller --> Service["Service Logic"]
Service --> Prisma["Prisma Query"]
Prisma --> DB["PostgreSQL"]
DB --> Prisma
Prisma --> Service
Service --> Format["Format Response"]
Format --> End(["Response"])
```

**Diagram sources**
- [backend/package.json:1-64](file://backend/package.json#L1-L64)
- [backend/tsconfig.json:1-24](file://backend/tsconfig.json#L1-L24)
- [backend/.prettierrc:1-5](file://backend/.prettierrc#L1-L5)

**Section sources**
- [backend/package.json:1-64](file://backend/package.json#L1-L64)
- [backend/tsconfig.json:1-24](file://backend/tsconfig.json#L1-L24)
- [backend/.prettierrc:1-5](file://backend/.prettierrc#L1-L5)

### CMS (Next.js) Development Guidelines
- TypeScript and Linting
  - Uses ESLint with Next.js core web vitals and TypeScript configs.
  - Ignores generated folders like .next, out, build.
- Scripts
  - dev, build, start, lint scripts provided.
- Coding Conventions
  - Component-based architecture; colocate styles and components.
  - Use Zod for runtime validation where applicable.
- Error Handling
  - Handle fetch errors and display user-friendly messages.
- Testing
  - Add unit/integration tests as needed; keep CI checks passing.

```mermaid
flowchart TD
DevStart["npm run dev"] --> Lint["ESLint Checks"]
Lint --> Build["Build Process"]
Build --> Run["Run Server"]
Run --> Serve["Serve Pages"]
```

**Diagram sources**
- [cms/package.json:1-32](file://cms/package.json#L1-L32)
- [cms/eslint.config.mjs:1-19](file://cms/eslint.config.mjs#L1-L19)

**Section sources**
- [cms/package.json:1-32](file://cms/package.json#L1-L32)
- [cms/eslint.config.mjs:1-19](file://cms/eslint.config.mjs#L1-L19)

### Mobile (Flutter) Development Guidelines
- SDK and Dependencies
  - Dart SDK ^3.11.4; dependencies include Dio, Riverpod, GoRouter, Secure Storage, JSON annotations, Freezed, Shared Preferences.
- Analysis Options
  - Includes flutter_lints; linter rules can be customized.
- Code Generation
  - Use build_runner to generate Freezed and JSON serializable models.
- Coding Conventions
  - Follow Clean Architecture layers: data, domain, presentation.
  - Use Riverpod for state management; GoRouter for navigation.
- Error Handling
  - Centralize network error handling; map API errors to UI states.
- Testing
  - Use flutter_test for widget/unit tests.

```mermaid
flowchart TD
GetDeps["flutter pub get"] --> GenCode["build_runner generate"]
GenCode --> Analyze["flutter analyze"]
Analyze --> Test["flutter test"]
Test --> Run["flutter run"]
```

**Diagram sources**
- [mobile/pubspec.yaml:1-91](file://mobile/pubspec.yaml#L1-L91)
- [mobile/analysis_options.yaml:1-29](file://mobile/analysis_options.yaml#L1-L29)

**Section sources**
- [mobile/pubspec.yaml:1-91](file://mobile/pubspec.yaml#L1-L91)
- [mobile/analysis_options.yaml:1-29](file://mobile/analysis_options.yaml#L1-L29)

## Dependency Analysis
High-level dependency relationships across platforms:
- Backend depends on Prisma and PostgreSQL; optional Redis and MinIO.
- CMS depends on Next.js ecosystem and ESLint.
- Mobile depends on Dart SDK and Flutter packages; communicates with Backend via HTTP.

```mermaid
graph LR
CMS["CMS (Next.js)"] --> API["NestJS API"]
MOBILE["Mobile (Flutter)"] --> API
API --> PRISMA["Prisma ORM"]
PRISMA --> PG["PostgreSQL"]
API --> REDIS["Redis"]
API --> MINIO["MinIO"]
```

[No sources needed since this diagram shows conceptual relationships]

## Performance Considerations
- Backend
  - Enable incremental builds and use source maps for faster iteration.
  - Prefer Prisma query optimization and indexing on store_id for multi-tenancy.
- CMS
  - Leverage Next.js optimizations; keep bundle size small.
- Mobile
  - Use Riverpod providers efficiently; avoid unnecessary rebuilds.
  - Cache responses locally when appropriate; respect offline scenarios.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Environment Setup
  - Ensure Docker Compose services are running; verify Ngrok token configuration.
  - For mobile, set correct baseUrl for emulator or real device.
- Common Issues
  - Database migrations: ensure auto-migrate on startup; check migration logs.
  - Authentication: validate JWT flow and refresh token usage.
  - CORS and networking: confirm Ngrok tunnel and base URLs.
- Logs and Debugging
  - Backend: use debug script and centralized logging.
  - CMS: inspect browser devtools and server logs.
  - Mobile: use Flutter inspector and log network requests.

**Section sources**
- [README.md:1-63](file://README.md#L1-L63)
- [API_SPECIFICATION.md:1-42](file://API_SPECIFICATION.md#L1-L42)

## Conclusion
Adhering to these guidelines ensures consistent, maintainable, and scalable contributions across the ECOSYSTEM project. By following platform-specific configurations, coding conventions, and quality checks, teams can deliver robust features with predictable behavior and high code quality.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Git Workflow Guidelines
- Branch Strategy
  - Use feature branches named feature/<short-description>.
  - Use bugfix branches named bugfix/<issue-id>-<short-description>.
  - Maintain main branch for stable releases; use release/* for versioned releases.
- Commit Message Conventions
  - Use conventional commits: feat:, fix:, docs:, style:, refactor:, test:, chore:.
  - Keep messages concise and descriptive; reference issue numbers when applicable.
- Pull Request Process
  - Create PR from feature branch to main or target branch.
  - Include description, linked issues, screenshots if UI changes.
  - Require passing CI checks and at least one review approval.
- Code Review Requirements
  - Reviewers must verify functionality, code quality, tests, and documentation updates.
  - Address all comments before merging.

[No sources needed since this section provides general guidance]

### Coding Conventions Summary
- Naming
  - Backend: PascalCase classes, camelCase methods/variables, kebab-case routes.
  - CMS: PascalCase components, camelCase hooks/functions.
  - Mobile: camelCase variables/methods, PascalCase classes, snake_case constants.
- File Organization
  - Backend: feature modules with controller/service/dto/test files.
  - CMS: app directory pages and lib utilities.
  - Mobile: lib/core, lib/features structure; follow Clean Architecture.
- Architectural Patterns
  - Backend: modular NestJS with guards/decorators for security.
  - CMS: component-based with server state management.
  - Mobile: Clean Architecture with Riverpod state management.

[No sources needed since this section provides general guidance]

### Documentation and API Specifications
- Update API Specification when endpoints change; include method, path, request/response schema, and status codes.
- Keep ARCHITECTURE.md and DATABASE_DESIGN.md current with structural and schema changes.
- Write clear README updates for new features or environment changes.

**Section sources**
- [API_SPECIFICATION.md:1-42](file://API_SPECIFICATION.md#L1-L42)
- [ARCHITECTURE.md:1-56](file://ARCHITECTURE.md#L1-L56)
- [DATABASE_DESIGN.md:1-37](file://DATABASE_DESIGN.md#L1-L37)

### Automated Checks and Testing Requirements
- Backend
  - Run lint and format before committing; ensure tests pass.
  - Use Vitest for unit tests and separate config for E2E.
- CMS
  - Run ESLint; ensure no warnings/errors.
- Mobile
  - Run flutter analyze; add tests for critical flows.

**Section sources**
- [backend/package.json:1-64](file://backend/package.json#L1-L64)
- [cms/package.json:1-32](file://cms/package.json#L1-L32)
- [mobile/pubspec.yaml:1-91](file://mobile/pubspec.yaml#L1-L91)