# Backend Architecture (NestJS)

<cite>
**Referenced Files in This Document**
- [main.ts](file://backend/src/main.ts)
- [app.module.ts](file://backend/src/app.module.ts)
- [package.json](file://backend/package.json)
- [schema.prisma](file://backend/prisma/schema.prisma)
- [auth.module.ts](file://backend/src/auth/auth.module.ts)
- [prisma.module.ts](file://backend/src/prisma/prisma.module.ts)
- [jwt-auth.guard.ts](file://backend/src/common/guards/jwt-auth.guard.ts)
- [roles.guard.ts](file://backend/src/common/guards/roles.guard.ts)
- [permissions.guard.ts](file://backend/src/common/guards/permissions.guard.ts)
- [roles.decorator.ts](file://backend/src/common/decorators/roles.decorator.ts)
- [permissions.decorator.ts](file://backend/src/common/decorators/permissions.decorator.ts)
- [auth.service.ts](file://backend/src/auth/auth.service.ts)
- [prisma.service.ts](file://backend/src/prisma/prisma.service.ts)
- [users.module.ts](file://backend/src/users/users.module.ts)
- [products.module.ts](file://backend/src/products/products.module.ts)
- [orders.module.ts](file://backend/src/orders/orders.module.ts)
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
This document describes the backend architecture of ECOSYSTEM, a NestJS application that provides REST APIs for retail operations including authentication, products, orders, customers, suppliers, and reporting. It explains the modular architecture, dependency injection, bootstrap process, global configuration, middleware pipeline, error handling strategies, module organization, service layer patterns, and data access via Prisma ORM. It also outlines infrastructure requirements, scalability considerations, deployment topology, and cross-cutting concerns such as authentication, logging, and monitoring.

## Project Structure
The backend follows a feature-based modular structure with shared cross-cutting components:
- Application entrypoint bootstraps NestJS, configures validation, CORS, and starts the HTTP server.
- AppModule wires global configuration, Prisma integration, and all feature modules.
- Feature modules encapsulate controllers, services, DTOs, and tests per domain area.
- Common guards and decorators implement JWT-based authentication and RBAC/ABAC-style authorization.
- Prisma is integrated as a global module providing typed database access.

```mermaid
graph TB
A["main.ts<br/>Bootstrap"] --> B["AppModule<br/>Global Config + Modules"]
B --> C["PrismaModule<br/>Global DB Access"]
B --> D["AuthModule<br/>JWT + AuthService"]
B --> E["UsersModule"]
B --> F["ProductsModule"]
B --> G["OrdersModule"]
B --> H["CategoriesModule"]
B --> I["CustomersModule"]
B --> J["SuppliersModule"]
B --> K["EmployeesModule"]
B --> L["ReportsModule"]
D --> M["JwtAuthGuard<br/>RolesGuard<br/>PermissionsGuard"]
C --> N["PostgreSQL<br/>(Prisma Client)"]
```

**Diagram sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)
- [prisma.module.ts:1-10](file://backend/src/prisma/prisma.module.ts#L1-L10)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [roles.guard.ts:1-20](file://backend/src/common/guards/roles.guard.ts#L1-L20)
- [permissions.guard.ts:1-24](file://backend/src/common/guards/permissions.guard.ts#L1-L24)

**Section sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)

## Core Components
- Bootstrap and Global Configuration
  - The application creates the Nest app, registers a global ValidationPipe with whitelist and transform enabled, enables CORS, and listens on PORT or default 3000.
  - ConfigModule.forRoot is registered globally to load environment variables across modules.
- Prisma Integration
  - PrismaModule is marked @Global() and exports PrismaService, which extends PrismaClient and connects/disconnects during lifecycle hooks.
- Authentication Module
  - AuthModule registers JwtModule asynchronously using ConfigService to read JWT_SECRET and sets token expiration options.
  - AuthService handles login, refresh, logout, token generation, and secure storage of refresh tokens.
- Authorization Guards and Decorators
  - JwtAuthGuard verifies Bearer tokens and attaches user payload to request context.
  - RolesGuard checks roles metadata from decorators.
  - PermissionsGuard checks permissions metadata from decorators.
  - Roles and Permissions decorators set metadata for handlers/classes.

Key responsibilities:
- main.ts: HTTP server setup, global pipes, CORS.
- app.module.ts: Aggregates modules and global configuration.
- prisma.service.ts: Lifecycle-managed Prisma client.
- auth.service.ts: Authentication logic and token management.
- guards and decorators: Cross-cutting security enforcement.

**Section sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)
- [prisma.module.ts:1-10](file://backend/src/prisma/prisma.module.ts#L1-L10)
- [prisma.service.ts:1-14](file://backend/src/prisma/prisma.service.ts#L1-L14)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)
- [auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [roles.guard.ts:1-20](file://backend/src/common/guards/roles.guard.ts#L1-L20)
- [permissions.guard.ts:1-24](file://backend/src/common/guards/permissions.guard.ts#L1-L24)
- [roles.decorator.ts:1-4](file://backend/src/common/decorators/roles.decorator.ts#L1-L4)
- [permissions.decorator.ts:1-5](file://backend/src/common/decorators/permissions.decorator.ts#L1-L5)

## Architecture Overview
The backend uses a layered, feature-driven architecture:
- Controllers expose endpoints per domain.
- Services encapsulate business logic and orchestrate data access.
- PrismaService provides type-safe database queries.
- Guards and decorators enforce authentication and authorization at route boundaries.
- Global pipes validate incoming payloads; CORS is enabled for cross-origin clients.

```mermaid
classDiagram
class AppModule {
+imports
+controllers
+providers
}
class PrismaModule {
+providers
+exports
}
class PrismaService {
+onModuleInit()
+onModuleDestroy()
}
class AuthModule {
+imports
+providers
+controllers
+exports
}
class AuthService {
+login(email, pass)
+refreshToken(userId, refreshToken)
+logout(userId)
-generateTokens(...)
-updateRefreshToken(...)
}
class JwtAuthGuard {
+canActivate(context)
-extractTokenFromHeader(request)
}
class RolesGuard {
+canActivate(context)
}
class PermissionsGuard {
+canActivate(context)
}
AppModule --> PrismaModule : "imports"
AppModule --> AuthModule : "imports"
PrismaModule --> PrismaService : "provides"
AuthModule --> AuthService : "provides"
JwtAuthGuard --> AuthService : "uses JWT"
RolesGuard --> AppModule : "reads metadata"
PermissionsGuard --> AppModule : "reads metadata"
```

**Diagram sources**
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)
- [prisma.module.ts:1-10](file://backend/src/prisma/prisma.module.ts#L1-L10)
- [prisma.service.ts:1-14](file://backend/src/prisma/prisma.service.ts#L1-L14)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)
- [auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [roles.guard.ts:1-20](file://backend/src/common/guards/roles.guard.ts#L1-L20)
- [permissions.guard.ts:1-24](file://backend/src/common/guards/permissions.guard.ts#L1-L24)

## Detailed Component Analysis

### Application Bootstrap and Global Setup
- Bootstrap flow:
  - Create Nest application instance.
  - Register global ValidationPipe with whitelist and transform.
  - Enable CORS.
  - Start HTTP server on PORT or default 3000.
- Global configuration:
  - ConfigModule.forRoot is global, enabling environment-driven settings across modules.

```mermaid
sequenceDiagram
participant Main as "main.ts"
participant Nest as "NestFactory"
participant App as "AppModule"
participant Server as "HTTP Server"
Main->>Nest : create(AppModule)
Nest-->>Main : app instance
Main->>Main : useGlobalPipes(ValidationPipe)
Main->>Main : enableCors()
Main->>Server : listen(PORT || 3000)
Server-->>Main : ready
```

**Diagram sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)

**Section sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)

### Module Organization Pattern
- Feature modules are organized by domain (auth, users, products, orders, categories, customers, suppliers, employees, reports).
- Each module typically contains:
  - Controller(s) for HTTP endpoints.
  - Service(s) for business logic.
  - Optional DTOs and tests.
- Shared modules:
  - PrismaModule is global and exported for any module needing database access.
  - AuthModule configures JWT and exposes AuthService.

Examples of module wiring:
- UsersModule provides UsersService.
- ProductsModule provides ProductsService and ProductsController.
- OrdersModule provides OrdersService and OrdersController.

**Section sources**
- [users.module.ts:1-8](file://backend/src/users/users.module.ts#L1-L8)
- [products.module.ts:1-10](file://backend/src/products/products.module.ts#L1-L10)
- [orders.module.ts:1-10](file://backend/src/orders/orders.module.ts#L1-L10)
- [prisma.module.ts:1-10](file://backend/src/prisma/prisma.module.ts#L1-L10)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)

### Dependency Injection System
- Nest’s DI container resolves providers:
  - PrismaService is provided globally and injected into services requiring DB access.
  - JwtService is configured via JwtModule.registerAsync and injected into AuthService.
  - ConfigService is used to read secrets like JWT_SECRET.
- Module imports define provider availability scopes.

**Section sources**
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)
- [prisma.service.ts:1-14](file://backend/src/prisma/prisma.service.ts#L1-L14)
- [auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)

### Middleware Pipeline and Error Handling
- Middleware pipeline:
  - Global ValidationPipe enforces DTO validation rules and transforms inputs.
  - CORS is enabled globally for cross-origin requests.
- Error handling:
  - UnauthorizedException thrown on invalid credentials or token verification failures.
  - Guards throw UnauthorizedException when tokens are missing or invalid.
  - Services throw domain-specific exceptions (e.g., ConflictException) where applicable.

```mermaid
flowchart TD
Start(["Request In"]) --> Validate["ValidationPipe<br/>whitelist + transform"]
Validate --> Valid{"Valid?"}
Valid --> |No| Err400["Return 400 Bad Request"]
Valid --> |Yes| Auth["JwtAuthGuard<br/>verify token"]
Auth --> AuthOK{"Authorized?"}
AuthOK --> |No| Err401["UnauthorizedException"]
AuthOK --> |Yes| RolePerm["RolesGuard / PermissionsGuard"]
RolePerm --> PermOK{"Allowed?"}
PermOK --> |No| Err403["Forbidden"]
PermOK --> |Yes| Controller["Controller -> Service"]
Controller --> End(["Response"])
Err400 --> End
Err401 --> End
Err403 --> End
```

**Diagram sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [roles.guard.ts:1-20](file://backend/src/common/guards/roles.guard.ts#L1-L20)
- [permissions.guard.ts:1-24](file://backend/src/common/guards/permissions.guard.ts#L1-L24)

**Section sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [roles.guard.ts:1-20](file://backend/src/common/guards/roles.guard.ts#L1-L20)
- [permissions.guard.ts:1-24](file://backend/src/common/guards/permissions.guard.ts#L1-L24)

### Data Access Patterns with Prisma ORM
- Database schema defines entities such as Store, User, Role, Permission, Product, Category, Inventory, Order, Payment, Supplier, Customer, Branch, and related associations.
- PrismaService extends PrismaClient and manages connection lifecycle.
- Services query via PrismaService with include relations for rich payloads (e.g., roles and permissions).

```mermaid
erDiagram
STORE {
string id PK
string name
string domain UK
string address
string phone
string email
datetime createdAt
datetime updatedAt
datetime deletedAt
}
USER {
string id PK
string email UK
string password
string fullName
string phone
string avatar
boolean isActive
string refreshToken
string storeId FK
datetime createdAt
datetime updatedAt
datetime deletedAt
}
ROLE {
string id PK
string name
string description
string storeId FK
datetime createdAt
datetime updatedAt
}
PERMISSION {
string id PK
string name UK
string description
string module
datetime createdAt
datetime updatedAt
}
PRODUCT {
string id PK
string name
string sku UK
string barcode
string description
decimal costPrice
decimal salePrice
string categoryId FK
string brand
string unit
boolean isActive
json images
string storeId FK
datetime createdAt
datetime updatedAt
datetime deletedAt
}
CATEGORY {
string id PK
string name
string parentId FK
string storeId FK
datetime createdAt
datetime updatedAt
}
INVENTORY {
string id PK
string productId FK
string branchId FK
int quantity
int minStock
int maxStock
datetime createdAt
datetime updatedAt
}
ORDER {
string id PK
string code UK
string storeId FK
string branchId FK
string customerId FK
string userId FK
decimal totalAmount
decimal discount
decimal tax
decimal finalAmount
string status
string note
datetime createdAt
datetime updatedAt
}
PAYMENT {
string id PK
string orderId FK
decimal amount
string method
string reference
datetime createdAt
}
SUPPLIER {
string id PK
string name
string phone
string email
string address
string storeId FK
datetime createdAt
datetime updatedAt
datetime deletedAt
}
CUSTOMER {
string id PK
string name
string phone
string email
string address
string storeId FK
datetime createdAt
datetime updatedAt
datetime deletedAt
}
BRANCH {
string id PK
string name
string address
string phone
string storeId FK
boolean isMain
datetime createdAt
datetime updatedAt
}
STORE ||--o{ USER : "has many"
STORE ||--o{ ROLE : "has many"
STORE ||--o{ PRODUCT : "has many"
STORE ||--o{ CATEGORY : "has many"
STORE ||--o{ CUSTOMER : "has many"
STORE ||--o{ SUPPLIER : "has many"
STORE ||--o{ ORDER : "has many"
STORE ||--o{ BRANCH : "has many"
USER ||--o{ ROLE : "via UserRole"
ROLE ||--o{ PERMISSION : "via RolePermission"
PRODUCT ||--o{ INVENTORY : "has many"
ORDER ||--o{ PAYMENT : "has many"
```

**Diagram sources**
- [schema.prisma:1-320](file://backend/prisma/schema.prisma#L1-L320)

**Section sources**
- [schema.prisma:1-320](file://backend/prisma/schema.prisma#L1-L320)
- [prisma.service.ts:1-14](file://backend/src/prisma/prisma.service.ts#L1-L14)

### Authentication Flow
- Login flow:
  - Client sends credentials.
  - AuthService validates user and password, loads roles and permissions, generates access and refresh tokens, stores hashed refresh token.
- Refresh flow:
  - Client presents refresh token.
  - AuthService verifies stored hash, regenerates tokens, updates stored refresh token.
- Logout flow:
  - Clears refresh token from user record.

```mermaid
sequenceDiagram
participant Client as "Client"
participant AuthCtrl as "AuthController"
participant AuthSvc as "AuthService"
participant DB as "PrismaService"
participant JWT as "JwtService"
Client->>AuthCtrl : POST /auth/login
AuthCtrl->>AuthSvc : login(email, pass)
AuthSvc->>DB : findUser({email}, include roles+permissions)
DB-->>AuthSvc : User with roles/permissions
AuthSvc->>AuthSvc : bcrypt.compare(password)
AuthSvc->>JWT : sign(access_token, refresh_token)
JWT-->>AuthSvc : tokens
AuthSvc->>DB : update refresh token (hashed)
AuthSvc-->>AuthCtrl : {access_token, refresh_token, user}
AuthCtrl-->>Client : 200 OK
Client->>AuthCtrl : POST /auth/refresh
AuthCtrl->>AuthSvc : refreshToken(userId, refreshToken)
AuthSvc->>DB : findUser({id})
DB-->>AuthSvc : User
AuthSvc->>AuthSvc : bcrypt.compare(refreshToken)
AuthSvc->>JWT : sign(new tokens)
AuthSvc->>DB : update refresh token (hashed)
AuthSvc-->>AuthCtrl : {access_token, refresh_token}
AuthCtrl-->>Client : 200 OK
Client->>AuthCtrl : POST /auth/logout
AuthCtrl->>AuthSvc : logout(userId)
AuthSvc->>DB : update refreshToken = null
AuthSvc-->>AuthCtrl : message
AuthCtrl-->>Client : 200 OK
```

**Diagram sources**
- [auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)

**Section sources**
- [auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)

### Authorization Guards and Decorators
- JwtAuthGuard:
  - Extracts Bearer token from Authorization header.
  - Verifies token using JwtService and ConfigService secret.
  - Attaches verified payload to request.user.
- RolesGuard:
  - Reads roles metadata from handler/class via Reflector.
  - Allows if no roles required; otherwise checks user.roles.
- PermissionsGuard:
  - Reads permissions metadata from handler/class.
  - Requires all specified permissions present in user.permissions.

```mermaid
flowchart TD
Req(["Incoming Request"]) --> Extract["Extract Bearer Token"]
Extract --> HasToken{"Token Present?"}
HasToken --> |No| Unauth["UnauthorizedException"]
HasToken --> |Yes| Verify["Verify Token (secret)"]
Verify --> Ok{"Valid?"}
Ok --> |No| Unauth
Ok --> |Yes| Attach["Attach user to request"]
Attach --> RolesCheck["RolesGuard check"]
RolesCheck --> PermsCheck["PermissionsGuard check"]
PermsCheck --> Allow["Proceed to Controller"]
```

**Diagram sources**
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [roles.guard.ts:1-20](file://backend/src/common/guards/roles.guard.ts#L1-L20)
- [permissions.guard.ts:1-24](file://backend/src/common/guards/permissions.guard.ts#L1-L24)
- [roles.decorator.ts:1-4](file://backend/src/common/decorators/roles.decorator.ts#L1-L4)
- [permissions.decorator.ts:1-5](file://backend/src/common/decorators/permissions.decorator.ts#L1-L5)

**Section sources**
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [roles.guard.ts:1-20](file://backend/src/common/guards/roles.guard.ts#L1-L20)
- [permissions.guard.ts:1-24](file://backend/src/common/guards/permissions.guard.ts#L1-L24)
- [roles.decorator.ts:1-4](file://backend/src/common/decorators/roles.decorator.ts#L1-L4)
- [permissions.decorator.ts:1-5](file://backend/src/common/decorators/permissions.decorator.ts#L1-L5)

## Dependency Analysis
- External dependencies relevant to backend runtime:
  - NestJS core and platform-express.
  - @nestjs/config for environment configuration.
  - @nestjs/jwt and passport-jwt for JWT authentication.
  - @prisma/client for database access.
  - bcrypt for password hashing.
  - class-validator and class-transformer for DTO validation and transformation.
- Module-level dependencies:
  - AppModule imports PrismaModule and all feature modules.
  - AuthModule depends on ConfigModule and JwtModule.
  - Feature modules depend on PrismaService for data access.

```mermaid
graph LR
Pkg["package.json"] --> Nest["@nestjs/*"]
Pkg --> Prisma["@prisma/client"]
Pkg --> Jwt["@nestjs/jwt"]
Pkg --> Passport["passport + passport-jwt"]
Pkg --> Bcrypt["bcrypt"]
Pkg --> Validator["class-validator + class-transformer"]
AppModule --> PrismaModule
AppModule --> AuthModule
AppModule --> FeatureModules["Feature Modules"]
AuthModule --> JwtModule
FeatureModules --> PrismaService
```

**Diagram sources**
- [package.json:1-64](file://backend/package.json#L1-L64)
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)

**Section sources**
- [package.json:1-64](file://backend/package.json#L1-L64)
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)

## Performance Considerations
- Connection pooling:
  - PrismaClient maintains a connection pool; ensure appropriate pool size for PostgreSQL under load.
- Query optimization:
  - Use selective includes to avoid over-fetching related data.
  - Leverage indexes defined in schema (e.g., product storeId and sku).
- Token strategy:
  - Short-lived access tokens reduce exposure; refresh tokens rotate securely.
- Input validation:
  - Global ValidationPipe reduces invalid payload processing overhead.
- Scalability:
  - Stateless JWT allows horizontal scaling; distribute instances behind a load balancer.
  - Consider caching frequently accessed read-only data (e.g., categories) with Redis if needed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Authentication failures:
  - Ensure JWT_SECRET is correctly set in environment.
  - Verify Bearer token format and presence in Authorization header.
  - Check refresh token hash comparison and stored value validity.
- Validation errors:
  - Confirm DTOs match expected shapes; ValidationPipe whitelists fields.
- Database connectivity:
  - Ensure DATABASE_URL is correct and reachable.
  - Verify Prisma migrations applied.
- CORS issues:
  - Confirm enableCors is active and origins are permitted.

**Section sources**
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [prisma.service.ts:1-14](file://backend/src/prisma/prisma.service.ts#L1-L14)

## Conclusion
The ECOSYSTEM backend is a well-structured NestJS application leveraging modular design, robust authentication with JWT, and type-safe data access through Prisma. Global configuration, validation, and CORS are centralized, while feature modules encapsulate domain logic. The architecture supports horizontal scaling and can be extended with caching and monitoring layers as operational needs grow.