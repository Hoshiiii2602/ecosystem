# Project Overview

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [ARCHITECTURE.md](file://ARCHITECTURE.md)
- [docker-compose.yml](file://docker-compose.yml)
- [backend/package.json](file://backend/package.json)
- [cms/package.json](file://cms/package.json)
- [mobile/pubspec.yaml](file://mobile/pubspec.yaml)
- [backend/src/app.module.ts](file://backend/src/app.module.ts)
- [backend/prisma/schema.prisma](file://backend/prisma/schema.prisma)
- [cms/src/lib/api.ts](file://cms/src/lib/api.ts)
- [mobile/lib/main.dart](file://mobile/lib/main.dart)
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
ECOSYSTEM is a multi-platform retail management system designed to unify store operations across devices and teams. It combines:
- Backend API (NestJS) for business logic, data access, and security
- CMS Web Admin (Next.js) for store administration and reporting
- Mobile POS App (Flutter) for cashier workflows on the shop floor

The system supports multi-tenant stores with per-store isolation, inventory tracking, POS transactions, customer and supplier management, and reporting capabilities. It is containerized via Docker Compose and can expose the backend through a tunnel for mobile and web clients.

Practical value examples:
- A small chain can onboard multiple stores, each with its own products, customers, suppliers, and sales history.
- Cashiers use the mobile POS to create orders quickly while inventory updates in real time.
- Store managers use the CMS to manage products, categories, employees, and view reports.

[No sources needed since this section provides a high-level overview]

## Project Structure
At a high level, ECOSYSTEM consists of three main applications plus infrastructure services:
- backend: NestJS API server with Prisma ORM and PostgreSQL
- cms: Next.js web admin interface
- mobile: Flutter mobile app for POS operations
- scripts: Operational scripts for starting/stopping services
- docker-compose.yml: Orchestrates Postgres, Redis, Backend, and CMS

```mermaid
graph TB
subgraph "Clients"
Mobile["Flutter Mobile App"]
CMS["Next.js CMS Web"]
end
subgraph "Infrastructure"
Ngrok["Ngrok Tunnel"]
DC["Docker Compose"]
end
subgraph "Backend Services"
API["NestJS Backend API"]
Prisma["Prisma ORM"]
end
subgraph "Storage"
DB["PostgreSQL"]
Cache["Redis"]
Storage["MinIO"]
end
Mobile --> Ngrok
CMS --> Ngrok
Ngrok --> API
API --> Prisma
Prisma --> DB
API --> Cache
API --> Storage
```

**Diagram sources**
- [ARCHITECTURE.md:6-36](file://ARCHITECTURE.md#L6-L36)

**Section sources**
- [README.md:1-63](file://README.md#L1-L63)
- [ARCHITECTURE.md:1-56](file://ARCHITECTURE.md#L1-L56)
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)

## Core Components
This section outlines the core modules and their responsibilities within the system.

- Backend (NestJS)
  - Modular architecture with feature modules for authentication, users, stores, products, categories, customers, suppliers, orders, employees, and reports
  - Multi-tenancy by store_id across entities
  - Security via JWT access/refresh tokens and role-based access control
  - Data persistence via Prisma ORM and PostgreSQL

- CMS (Next.js)
  - Web administration for managing stores, products, categories, customers, suppliers, employees, and viewing reports
  - Communicates with the backend API using Axios with Bearer token injection

- Mobile (Flutter)
  - Clean Architecture with Riverpod state management
  - Auth-gated entry that routes to Login or POS screen based on auth state
  - Uses Dio for HTTP calls and secure storage for tokens

- Infrastructure
  - PostgreSQL for relational data
  - Redis for caching
  - MinIO for object storage
  - Docker Compose for local orchestration
  - Ngrok tunnel for exposing the backend to mobile and web during development

**Section sources**
- [backend/src/app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)
- [backend/prisma/schema.prisma:1-320](file://backend/prisma/schema.prisma#L1-L320)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [mobile/lib/main.dart:1-76](file://mobile/lib/main.dart#L1-L76)
- [ARCHITECTURE.md:38-56](file://ARCHITECTURE.md#L38-L56)

## Architecture Overview
ECOSYSTEM follows a microservices-ready monolith design at the backend layer, with clear separation between client apps and shared services. The backend exposes REST APIs consumed by both the CMS and the mobile POS. Data is persisted in PostgreSQL, with optional caching via Redis and file/object storage via MinIO. During development, Ngrok tunnels allow remote access from mobile devices.

```mermaid
graph TB
ClientA["CMS Web (Next.js)"]
ClientB["Mobile POS (Flutter)"]
Gateway["Ngrok Tunnel"]
Server["NestJS Backend API"]
ORM["Prisma ORM"]
DB["PostgreSQL"]
Cache["Redis"]
Obj["MinIO"]
ClientA --> Gateway
ClientB --> Gateway
Gateway --> Server
Server --> ORM
ORM --> DB
Server --> Cache
Server --> Obj
```

**Diagram sources**
- [ARCHITECTURE.md:6-36](file://ARCHITECTURE.md#L6-L36)
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)

## Detailed Component Analysis

### Backend (NestJS)
Responsibilities:
- Feature modules: auth, users, stores, products, categories, customers, suppliers, orders, employees, reports
- Multi-tenant isolation using store_id on key entities
- Authentication and authorization via JWT and RBAC
- Data modeling and migrations via Prisma

Key implementation highlights:
- AppModule wires all feature modules and global configuration
- Prisma schema defines multi-tenant entities such as Store, User, Role, Product, Category, Inventory, Order, Supplier, Customer, and related models
- Inventory tracking includes transaction types for IN, OUT, ADJUST, TRANSFER

```mermaid
classDiagram
class Store {
+string id
+string name
+string domain
+string address
+string phone
+string email
+DateTime createdAt
+DateTime updatedAt
+DateTime deletedAt
}
class User {
+string id
+string email
+string password
+string fullName
+string phone
+string avatar
+bool isActive
+string refreshToken
+string storeId
+DateTime createdAt
+DateTime updatedAt
+DateTime deletedAt
}
class Role {
+string id
+string name
+string description
+string storeId
+DateTime createdAt
+DateTime updatedAt
}
class Permission {
+string id
+string name
+string description
+string module
+DateTime createdAt
+DateTime updatedAt
}
class UserRole {
+string userId
+string roleId
+DateTime createdAt
}
class RolePermission {
+string roleId
+string permissionId
+DateTime createdAt
}
class Product {
+string id
+string name
+string sku
+string barcode
+string description
+decimal costPrice
+decimal salePrice
+string categoryId
+string brand
+string unit
+bool isActive
+json images
+string storeId
+DateTime createdAt
+DateTime updatedAt
+DateTime deletedAt
}
class Category {
+string id
+string name
+string parentId
+string storeId
+DateTime createdAt
+DateTime updatedAt
}
class Inventory {
+string id
+string productId
+string branchId
+int quantity
+int minStock
+int maxStock
+DateTime createdAt
+DateTime updatedAt
}
class InventoryTransaction {
+string id
+string inventoryId
+enum type
+int quantity
+string note
+string referenceId
+DateTime createdAt
}
class Branch {
+string id
+string name
+string address
+string phone
+string storeId
+bool isMain
+DateTime createdAt
+DateTime updatedAt
}
class Customer {
+string id
+string name
+string phone
+string email
+string address
+string storeId
+DateTime createdAt
+DateTime updatedAt
+DateTime deletedAt
}
class Supplier {
+string id
+string name
+string phone
+string email
+string address
+string storeId
+DateTime createdAt
+DateTime updatedAt
+DateTime deletedAt
}
class Order {
+string id
+string code
+string storeId
+string branchId
+string customerId
+string userId
+decimal totalAmount
+decimal discount
+decimal tax
+decimal finalAmount
+string status
+string note
+DateTime createdAt
+DateTime updatedAt
}
class OrderItem {
+string id
+string orderId
+string productId
+string variantId
+int quantity
+decimal price
+decimal costPrice
+decimal discount
+decimal total
}
class Payment {
+string id
+string orderId
+decimal amount
+string method
+string reference
+DateTime createdAt
}
Store "1" --> "*" User
Store "1" --> "*" Role
Store "1" --> "*" Product
Store "1" --> "*" Category
Store "1" --> "*" Customer
Store "1" --> "*" Supplier
Store "1" --> "*" Order
Store "1" --> "*" PurchaseOrder
User "1" --> "*" UserRole
Role "1" --> "*" RolePermission
Product "1" --> "*" Inventory
Product "1" --> "*" OrderItem
Category "1" --> "*" Product
Inventory "1" --> "*" InventoryTransaction
Branch "1" --> "*" Inventory
Customer "1" --> "*" Order
Supplier "1" --> "*" PurchaseOrder
Order "1" --> "*" OrderItem
Order "1" --> "*" Payment
```

**Diagram sources**
- [backend/prisma/schema.prisma:11-320](file://backend/prisma/schema.prisma#L11-L320)

Operational notes:
- AppModule imports all feature modules and configures global settings
- Prisma client connects to PostgreSQL; migrations are applied automatically on startup

**Section sources**
- [backend/src/app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)
- [backend/prisma/schema.prisma:1-320](file://backend/prisma/schema.prisma#L1-L320)

### CMS (Next.js)
Responsibilities:
- Provide an administrative UI for managing stores, products, categories, customers, suppliers, employees, and viewing reports
- Authenticate users and call backend endpoints with Bearer tokens

Key implementation highlights:
- Axios instance configured with base URL and automatic Authorization header injection from localStorage
- Environment variable NEXT_PUBLIC_API_URL controls the backend endpoint

```mermaid
sequenceDiagram
participant Admin as "Admin Browser"
participant CMS as "Next.js CMS"
participant API as "NestJS Backend API"
Admin->>CMS : Open login page
CMS->>API : POST /auth/login
API-->>CMS : { accessToken, refreshToken }
CMS->>CMS : Save token to localStorage
Admin->>CMS : Navigate to dashboard
CMS->>API : GET /products (with Authorization header)
API-->>CMS : Products list
CMS-->>Admin : Render dashboard
```

**Diagram sources**
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

**Section sources**
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

### Mobile POS (Flutter)
Responsibilities:
- Provide a fast, touch-friendly POS experience for cashiers
- Manage authentication state and route to Login or POS screen accordingly
- Call backend endpoints for product lookup, cart operations, and order creation

Key implementation highlights:
- App initializes Flutter bindings and sets up ProviderScope for Riverpod
- AuthGate checks auth state and shows either LoginScreen or POSScreen
- Uses Dio for HTTP requests and flutter_secure_storage for token persistence

```mermaid
flowchart TD
Start(["App Launch"]) --> Init["Initialize Flutter & System UI"]
Init --> Scope["Setup ProviderScope (Riverpod)"]
Scope --> Gate{"Auth State"}
Gate --> |Initializing| Loading["Show loading screen"]
Gate --> |Authenticated| POS["Render POSScreen"]
Gate --> |Not Authenticated| Login["Render LoginScreen"]
Login --> AuthFlow["Authenticate via Backend"]
AuthFlow --> Gate
POS --> End(["POS Ready"])
```

**Diagram sources**
- [mobile/lib/main.dart:1-76](file://mobile/lib/main.dart#L1-L76)

**Section sources**
- [mobile/lib/main.dart:1-76](file://mobile/lib/main.dart#L1-L76)

### Conceptual Overview
For beginners:
- Stores register in the CMS and get their own isolated data space (multi-tenant).
- Cashiers log in on the mobile POS to sell items; inventory updates automatically.
- Managers track stock levels, supplier purchases, and sales performance via reports.

For experienced developers:
- Backend uses modular NestJS with Prisma ORM and PostgreSQL for strong typing and safe queries.
- Multi-tenancy is enforced by store_id on core entities.
- Clients communicate over HTTP with JWT-based auth; CMS injects Authorization headers, and mobile persists tokens securely.

[No sources needed since this section provides conceptual guidance]

## Dependency Analysis
Technology stack summary:
- Backend: NestJS, Prisma, PostgreSQL, JWT, Passport, RxJS
- CMS: Next.js, React, Tailwind CSS, Axios, Zod
- Mobile: Flutter, Riverpod, Dio, GoRouter, Secure Storage
- Infrastructure: Docker Compose, PostgreSQL, Redis, MinIO, Ngrok

```mermaid
graph LR
Backend["NestJS Backend"] --> Prisma["Prisma ORM"]
Prisma --> Postgres["PostgreSQL"]
Backend --> Redis["Redis"]
Backend --> MinIO["MinIO"]
CMS["Next.js CMS"] --> Axios["Axios"]
Axios --> Backend
Mobile["Flutter Mobile"] --> Dio["Dio"]
Dio --> Backend
```

**Diagram sources**
- [backend/package.json:25-41](file://backend/package.json#L25-L41)
- [cms/package.json:11-20](file://cms/package.json#L11-L20)
- [mobile/pubspec.yaml:30-48](file://mobile/pubspec.yaml#L30-L48)
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)

**Section sources**
- [backend/package.json:1-64](file://backend/package.json#L1-L64)
- [cms/package.json:1-32](file://cms/package.json#L1-L32)
- [mobile/pubspec.yaml:1-91](file://mobile/pubspec.yaml#L1-L91)
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)

## Performance Considerations
- Use Redis for caching frequently accessed data such as product catalogs and session tokens to reduce database load.
- Indexes on store_id, sku, and other query-heavy fields improve multi-tenant filtering and search performance.
- Keep payloads lean in POS flows; paginate lists and batch updates where possible.
- Offload heavy reporting queries to read replicas or scheduled jobs if needed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Database connectivity: Ensure DATABASE_URL points to the correct Postgres service and credentials match docker-compose environment variables.
- Redis availability: Confirm Redis container is running and REDIS_URL is set correctly in backend environment.
- CORS and URLs: Verify NEXT_PUBLIC_API_URL in CMS matches the backend port exposed by Docker Compose.
- Mobile network: When testing on a physical device, configure the mobile app’s baseUrl to the Ngrok tunnel URL; for Android emulator, use http://10.0.2.2:3000.
- Token handling: Ensure the CMS attaches Authorization headers and the mobile app persists tokens securely.

**Section sources**
- [README.md:25-48](file://README.md#L25-L48)
- [docker-compose.yml:1-56](file://docker-compose.yml#L1-L56)
- [cms/src/lib/api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

## Conclusion
ECOSYSTEM delivers a cohesive retail solution spanning backend services, web administration, and mobile POS. Its multi-tenant design, robust inventory tracking, and clear separation of concerns make it suitable for single stores and small chains alike. With Docker Compose and Ngrok, teams can quickly spin up the full ecosystem for development and testing.

[No sources needed since this section summarizes without analyzing specific files]