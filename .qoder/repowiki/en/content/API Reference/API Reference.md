# API Reference

<cite>
**Referenced Files in This Document**
- [API_SPECIFICATION.md](file://API_SPECIFICATION.md)
- [auth.controller.ts](file://backend/src/auth/auth.controller.ts)
- [auth.service.ts](file://backend/src/auth/auth.service.ts)
- [jwt-auth.guard.ts](file://backend/src/common/guards/jwt-auth.guard.ts)
- [permissions.guard.ts](file://backend/src/common/guards/permissions.guard.ts)
- [permissions.decorator.ts](file://backend/src/common/decorators/permissions.decorator.ts)
- [roles.guard.ts](file://backend/src/common/guards/roles.guard.ts)
- [roles.decorator.ts](file://backend/src/common/decorators/roles.decorator.ts)
- [products.controller.ts](file://backend/src/products/products.controller.ts)
- [products.service.ts](file://backend/src/products/products.service.ts)
- [orders.controller.ts](file://backend/src/orders/orders.controller.ts)
- [orders.service.ts](file://backend/src/orders/orders.service.ts)
- [categories.controller.ts](file://backend/src/categories/categories.controller.ts)
- [categories.service.ts](file://backend/src/categories/categories.service.ts)
- [schema.prisma](file://backend/prisma/schema.prisma)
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
This document provides comprehensive API reference documentation for the ECOSYSTEM RESTful API, focusing on authentication, product management, order management, and category hierarchy endpoints. It includes HTTP methods, URL patterns, request/response schemas, authentication requirements, error codes, pagination, versioning notes, security considerations, input validation, best practices, and troubleshooting guidance.

## Project Structure
The backend is a NestJS application organized by feature modules:
- Authentication module with login, refresh token rotation, and logout
- Products module with CRUD operations, search, filtering, and pagination
- Orders module with checkout workflow, listing, and detail retrieval
- Categories module with hierarchical categories (parent-child)
- Common guards and decorators for JWT auth, roles, and permissions

```mermaid
graph TB
subgraph "Backend"
A["AuthController<br/>POST /auth/login<br/>POST /auth/refresh<br/>POST /auth/logout"]
B["ProductsController<br/>GET/POST/PATCH/DELETE /products"]
C["OrdersController<br/>POST /orders/checkout<br/>GET /orders<br/>GET /orders/:id"]
D["CategoriesController<br/>GET/POST/PATCH/DELETE /categories"]
E["JwtAuthGuard"]
F["PermissionsGuard"]
G["RolesGuard"]
H["AuthService"]
I["ProductsService"]
J["OrdersService"]
K["CategoriesService"]
L["PrismaService"]
end
A --> H
B --> I
C --> J
D --> K
B --> E
C --> E
D --> E
E --> L
F --> E
G --> E
H --> L
I --> L
J --> L
K --> L
```

**Diagram sources**
- [auth.controller.ts:1-28](file://backend/src/auth/auth.controller.ts#L1-L28)
- [auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)
- [products.controller.ts:1-50](file://backend/src/products/products.controller.ts#L1-L50)
- [products.service.ts:1-125](file://backend/src/products/products.service.ts#L1-L125)
- [orders.controller.ts:1-34](file://backend/src/orders/orders.controller.ts#L1-L34)
- [orders.service.ts:1-175](file://backend/src/orders/orders.service.ts#L1-L175)
- [categories.controller.ts:1-53](file://backend/src/categories/categories.controller.ts#L1-L53)
- [categories.service.ts:1-49](file://backend/src/categories/categories.service.ts#L1-L49)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [permissions.guard.ts:1-24](file://backend/src/common/guards/permissions.guard.ts#L1-L24)
- [roles.guard.ts:1-20](file://backend/src/common/guards/roles.guard.ts#L1-L20)

**Section sources**
- [auth.controller.ts:1-28](file://backend/src/auth/auth.controller.ts#L1-L28)
- [products.controller.ts:1-50](file://backend/src/products/products.controller.ts#L1-L50)
- [orders.controller.ts:1-34](file://backend/src/orders/orders.controller.ts#L1-L34)
- [categories.controller.ts:1-53](file://backend/src/categories/categories.controller.ts#L1-L53)

## Core Components
- Authentication: Login, refresh token rotation, logout; JWT-based access tokens with short expiry; refresh tokens hashed and rotated per use.
- Products: Full CRUD with store scoping, search by name/SKU, filter by category, pagination.
- Orders: Checkout transaction that validates stock, updates inventory, records transactions, creates order items, and payment record.
- Categories: Hierarchical categories with parent-child relationships.

Key response envelope and error codes are defined in the API specification.

**Section sources**
- [API_SPECIFICATION.md:1-42](file://API_SPECIFICATION.md#L1-L42)
- [auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)
- [products.service.ts:1-125](file://backend/src/products/products.service.ts#L1-L125)
- [orders.service.ts:1-175](file://backend/src/orders/orders.service.ts#L1-L175)
- [categories.service.ts:1-49](file://backend/src/categories/categories.service.ts#L1-L49)

## Architecture Overview
The API uses a layered architecture:
- Controllers handle HTTP routing and extract request context (user, query params).
- Services implement business logic and orchestrate Prisma queries.
- Guards enforce authentication and authorization.
- Prisma models define the data schema and relationships.

```mermaid
sequenceDiagram
participant Client as "Client"
participant AuthCtrl as "AuthController"
participant AuthSvc as "AuthService"
participant Guard as "JwtAuthGuard"
participant DB as "PrismaService"
Client->>AuthCtrl : POST /auth/login {email,password}
AuthCtrl->>AuthSvc : login(email,password)
AuthSvc->>DB : find user + roles + permissions
DB-->>AuthSvc : User with roles/permissions
AuthSvc->>AuthSvc : generateTokens()
AuthSvc->>DB : updateRefreshToken(hashed)
AuthSvc-->>AuthCtrl : {access_token, refresh_token, user}
AuthCtrl-->>Client : 200 OK JSON
```

**Diagram sources**
- [auth.controller.ts:1-28](file://backend/src/auth/auth.controller.ts#L1-L28)
- [auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)

## Detailed Component Analysis

### Authentication Endpoints
- Base URL: http://localhost:3000
- All responses follow the standard envelope: success, data, message, meta.

Endpoints:
- POST /auth/login
  - Request body: email, password
  - Response: access_token, refresh_token, user (id, email, fullName, storeId, roles, permissions)
  - Auth: none
  - Errors: 401 Unauthorized if credentials invalid

- POST /auth/refresh
  - Request body: userId, refreshToken
  - Response: access_token, refresh_token
  - Auth: none
  - Errors: 401 Unauthorized if refresh token invalid or missing

- POST /auth/logout
  - Auth: Bearer JWT required
  - Response: message
  - Behavior: clears stored refresh token for the user

Authentication flow details:
- Access token: short-lived (15 minutes), contains sub, email, storeId, roles, permissions
- Refresh token: long-lived (7 days), hashed in DB, rotated on each refresh
- Logout: sets refresh token to null

```mermaid
flowchart TD
Start(["Login Entry"]) --> Validate["Validate email/password"]
Validate --> Valid{"Valid?"}
Valid --> |No| Err401["Return 401 Unauthorized"]
Valid --> |Yes| GenTokens["Generate access & refresh tokens"]
GenTokens --> HashRT["Hash refresh token"]
HashRT --> SaveRT["Save hashed refresh token"]
SaveRT --> Resp["Return tokens + user"]
Resp --> End(["Done"])
```

**Diagram sources**
- [auth.service.ts:15-58](file://backend/src/auth/auth.service.ts#L15-L58)
- [auth.service.ts:108-138](file://backend/src/auth/auth.service.ts#L108-L138)

**Section sources**
- [auth.controller.ts:1-28](file://backend/src/auth/auth.controller.ts#L1-L28)
- [auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [API_SPECIFICATION.md:1-42](file://API_SPECIFICATION.md#L1-L42)

### Product Management Endpoints
- Base path: /products
- Auth: Bearer JWT required at controller level

Endpoints:
- GET /products
  - Query params: page, limit, search, categoryId
  - Response: items[], total, page, limit
  - Filtering: by storeId, deletedAt=null, optional search (name/SKU insensitive), optional categoryId

- POST /products
  - Body: product fields + optional variants[]
  - Behavior: creates product, initializes inventory rows for all branches in the store, optionally creates variants
  - Response: created product with variants and inventories

- GET /products/:id
  - Response: product with category, variants, inventories (with branch)

- PATCH /products/:id
  - Body: partial product fields
  - Behavior: updates product within store scope

- DELETE /products/:id
  - Behavior: soft delete via deletedAt timestamp

Search and filtering:
- Search supports case-insensitive matching on name and SKU
- Category filter supported by categoryId

Pagination:
- Default page=1, limit=10
- Returns total count alongside items

```mermaid
flowchart TD
A["Create Product"] --> B["Create product row"]
B --> C{"Has variants?"}
C --> |Yes| D["Create variants"]
C --> |No| E["Skip variants"]
D --> F["Find branches for store"]
E --> F
F --> G["For each branch create inventory(0)"]
G --> H["Return product with variants+inventories"]
```

**Diagram sources**
- [products.service.ts:9-54](file://backend/src/products/products.service.ts#L9-L54)

**Section sources**
- [products.controller.ts:1-50](file://backend/src/products/products.controller.ts#L1-L50)
- [products.service.ts:1-125](file://backend/src/products/products.service.ts#L1-L125)

### Order Management Endpoints
- Base path: /orders
- Auth: Bearer JWT required at controller level

Endpoints:
- POST /orders/checkout
  - Body: branchId, customerId, items[], paymentMethod, discount?, tax?, note?
  - Validation: at least one item; product existence; sufficient stock per branch
  - Behavior: calculates totals, decrements inventory, records inventory transactions, creates order with items, creates payment record
  - Status: order status set to COMPLETED
  - Response: created order with items

- GET /orders
  - Query params: branchId, customerId, status, page, limit
  - Response: items[], total, page, limit

- GET /orders/:id
  - Response: order with items (including product), customer, payments

Checkout workflow:
- Validates items and stock
- Updates inventory atomically within a transaction
- Records OUT inventory transactions
- Creates order and payment in a single transaction

```mermaid
sequenceDiagram
participant Client as "Client"
participant OrdersCtrl as "OrdersController"
participant OrdersSvc as "OrdersService"
participant DB as "PrismaService"
Client->>OrdersCtrl : POST /orders/checkout {branchId,customerId,items,paymentMethod,...}
OrdersCtrl->>OrdersSvc : checkout(storeId,userId,checkoutDto)
OrdersSvc->>DB : validate products & stock
DB-->>OrdersSvc : ok
OrdersSvc->>DB : decrement inventory + create transactions
OrdersSvc->>DB : create order + items
OrdersSvc->>DB : create payment
OrdersSvc-->>OrdersCtrl : order
OrdersCtrl-->>Client : 200 OK JSON
```

**Diagram sources**
- [orders.controller.ts:1-34](file://backend/src/orders/orders.controller.ts#L1-L34)
- [orders.service.ts:10-123](file://backend/src/orders/orders.service.ts#L10-L123)

**Section sources**
- [orders.controller.ts:1-34](file://backend/src/orders/orders.controller.ts#L1-L34)
- [orders.service.ts:1-175](file://backend/src/orders/orders.service.ts#L1-L175)

### Category Hierarchy Endpoints
- Base path: /categories
- Auth: Bearer JWT required at controller level

Endpoints:
- POST /categories
  - Body: category fields including parentId (optional)
  - Behavior: creates category scoped to store

- GET /categories
  - Response: categories with children included

- GET /categories/:id
  - Response: category with children and products

- PATCH /categories/:id
  - Body: partial category fields

- DELETE /categories/:id
  - Behavior: deletes category within store scope

Hierarchy:
- Parent-child relationship via parentId
- findAll returns nested children

**Section sources**
- [categories.controller.ts:1-53](file://backend/src/categories/categories.controller.ts#L1-L53)
- [categories.service.ts:1-49](file://backend/src/categories/categories.service.ts#L1-L49)

### Security and Authorization
- JWT guard extracts Bearer token from Authorization header and verifies against secret configured via environment
- UnauthorizedException thrown for missing or invalid tokens
- Roles and permissions guards available for fine-grained control:
  - RolesGuard checks user.roles array
  - PermissionsGuard checks user.permissions array
- Decorators Roles(...) and Permissions(...) set metadata consumed by guards

```mermaid
classDiagram
class JwtAuthGuard {
+canActivate(context) bool
-extractTokenFromHeader(request) string
}
class RolesGuard {
+canActivate(context) bool
}
class PermissionsGuard {
+canActivate(context) bool
}
class RolesDecorator {
+Roles(...roles)
}
class PermissionsDecorator {
+Permissions(...permissions)
}
RolesGuard --> RolesDecorator : "reads metadata"
PermissionsGuard --> PermissionsDecorator : "reads metadata"
JwtAuthGuard <.. RolesGuard : "used together"
JwtAuthGuard <.. PermissionsGuard : "used together"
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
- Controllers depend on services for business logic
- Services depend on PrismaService for data access
- Guards depend on JwtService and ConfigService for token verification
- Data model relationships defined in Prisma schema drive include statements in services

```mermaid
graph LR
PC["ProductsController"] --> PS["ProductsService"]
OC["OrdersController"] --> OS["OrdersService"]
CC["CategoriesController"] --> CS["CategoriesService"]
AC["AuthController"] --> AS["AuthService"]
PS --> PR["PrismaService"]
OS --> PR
CS --> PR
AS --> PR
AG["JwtAuthGuard"] --> JS["JwtService"]
AG --> CFG["ConfigService"]
```

**Diagram sources**
- [products.controller.ts:1-50](file://backend/src/products/products.controller.ts#L1-L50)
- [products.service.ts:1-125](file://backend/src/products/products.service.ts#L1-L125)
- [orders.controller.ts:1-34](file://backend/src/orders/orders.controller.ts#L1-L34)
- [orders.service.ts:1-175](file://backend/src/orders/orders.service.ts#L1-L175)
- [categories.controller.ts:1-53](file://backend/src/categories/categories.controller.ts#L1-L53)
- [categories.service.ts:1-49](file://backend/src/categories/categories.service.ts#L1-L49)
- [auth.controller.ts:1-28](file://backend/src/auth/auth.controller.ts#L1-L28)
- [auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)

**Section sources**
- [schema.prisma:1-320](file://backend/prisma/schema.prisma#L1-L320)

## Performance Considerations
- Pagination: Use page and limit to avoid large payloads; default limit is 10
- Filtering: Leverage server-side filters (search, categoryId, branchId, customerId, status) to reduce client-side processing
- Transactions: Checkout uses database transactions to ensure consistency across inventory, order items, and payments
- Indexes: Product SKU and storeId are indexed; consider adding indexes for frequently filtered fields like order status and createdAt
- Include optimization: Services selectively include related entities to minimize payload size

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- 401 Unauthorized on protected endpoints
  - Ensure Authorization header is set to Bearer <token>
  - Verify token is not expired; use refresh endpoint to obtain new access token
  - Confirm token was not invalidated by logout

- 400 Bad Request on checkout
  - Ensure items array is non-empty
  - Verify product IDs exist and have sufficient stock in the specified branch
  - Check numeric fields (price, quantity, discount, tax)

- Empty results on product/order lists
  - Verify store scoping; requests are scoped to req.user.storeId
  - Check query parameters (page, limit, filters)

- Inventory discrepancies after checkout
  - Review inventory transactions recorded during checkout
  - Ensure branchId matches the intended branch

Debugging tips:
- Log request headers to confirm Authorization format
- Inspect service-layer errors thrown by services (e.g., insufficient stock)
- Validate Prisma queries and includes for expected relations

**Section sources**
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [orders.service.ts:10-123](file://backend/src/orders/orders.service.ts#L10-L123)
- [products.service.ts:56-96](file://backend/src/products/products.service.ts#L56-L96)

## Conclusion
The ECOSYSTEM API provides secure, store-scoped operations for authentication, products, orders, and categories. Authentication uses JWT with refresh token rotation and optional role/permission guards. Products support search, filtering, and pagination. Orders implement a robust checkout workflow with inventory validation and transactional integrity. Follow the provided examples and best practices to integrate reliably.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### HTTP Methods, URL Patterns, and Schemas Summary
- Authentication
  - POST /auth/login
    - Request: { email, password }
    - Response: { access_token, refresh_token, user }
  - POST /auth/refresh
    - Request: { userId, refreshToken }
    - Response: { access_token, refresh_token }
  - POST /auth/logout
    - Auth: Bearer JWT
    - Response: { message }

- Products
  - GET /products?page=&limit=&search=&categoryId=
    - Response: { items[], total, page, limit }
  - POST /products
    - Request: product fields + variants[]
    - Response: product with variants and inventories
  - GET /products/:id
    - Response: product with category, variants, inventories
  - PATCH /products/:id
    - Request: partial product fields
  - DELETE /products/:id

- Orders
  - POST /orders/checkout
    - Request: { branchId, customerId, items[], paymentMethod, discount?, tax?, note? }
    - Response: order with items
  - GET /orders?branchId=&customerId=&status=&page=&limit=
    - Response: { items[], total, page, limit }
  - GET /orders/:id
    - Response: order with items, customer, payments

- Categories
  - POST /categories
    - Request: category fields (parentId optional)
  - GET /categories
    - Response: categories with children
  - GET /categories/:id
    - Response: category with children and products
  - PATCH /categories/:id
  - DELETE /categories/:id

Response envelope and error codes:
- Envelope: { success, data, message, meta }
- Error codes: 400, 401, 403, 404, 500

**Section sources**
- [API_SPECIFICATION.md:1-42](file://API_SPECIFICATION.md#L1-L42)
- [auth.controller.ts:1-28](file://backend/src/auth/auth.controller.ts#L1-L28)
- [products.controller.ts:1-50](file://backend/src/products/products.controller.ts#L1-L50)
- [orders.controller.ts:1-34](file://backend/src/orders/orders.controller.ts#L1-L34)
- [categories.controller.ts:1-53](file://backend/src/categories/categories.controller.ts#L1-L53)

### Practical Examples

- cURL
  - Login
    - curl -X POST http://localhost:3000/auth/login -H "Content-Type: application/json" -d '{"email":"user@example.com","password":"secret"}'
  - Refresh Token
    - curl -X POST http://localhost:3000/auth/refresh -H "Content-Type: application/json" -d '{"userId":"USER_ID","refreshToken":"REFRESH_TOKEN"}'
  - Logout
    - curl -X POST http://localhost:3000/auth/logout -H "Authorization: Bearer ACCESS_TOKEN"
  - List Products
    - curl "http://localhost:3000/products?page=1&limit=10&search=shirt&categoryId=CAT_ID" -H "Authorization: Bearer ACCESS_TOKEN"
  - Create Product
    - curl -X POST http://localhost:3000/products -H "Content-Type: application/json" -H "Authorization: Bearer ACCESS_TOKEN" -d '{...}'
  - Checkout
    - curl -X POST http://localhost:3000/orders/checkout -H "Content-Type: application/json" -H "Authorization: Bearer ACCESS_TOKEN" -d '{...}'

- JavaScript fetch
  - Login
    - fetch("http://localhost:3000/auth/login", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ email: "user@example.com", password: "secret" }) }).then(r => r.json()).then(console.log)
  - Protected Resource
    - fetch("http://localhost:3000/products?page=1&limit=10", { headers: { "Authorization": "Bearer ACCESS_TOKEN" } }).then(r => r.json()).then(console.log)

[No sources needed since this section provides usage examples]

### Security Considerations and Best Practices
- Always send Authorization as Bearer token
- Store refresh tokens securely and rotate them on each refresh
- Validate inputs server-side; rely on service-layer validations
- Use roles and permissions guards for sensitive endpoints
- Keep secrets out of code; configure JWT_SECRET via environment
- Implement rate limiting at gateway/proxy layer (not shown in code)

[No sources needed since this section provides general guidance]