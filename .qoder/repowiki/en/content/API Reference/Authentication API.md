# Authentication API

<cite>
**Referenced Files in This Document**
- [auth.controller.ts](file://backend/src/auth/auth.controller.ts)
- [auth.service.ts](file://backend/src/auth/auth.service.ts)
- [register.dto.ts](file://backend/src/auth/dto/register.dto.ts)
- [jwt-auth.guard.ts](file://backend/src/common/guards/jwt-auth.guard.ts)
- [stores.controller.ts](file://backend/src/stores/stores.controller.ts)
- [stores.service.ts](file://backend/src/stores/stores.service.ts)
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

## Introduction
This document provides detailed API documentation for the authentication subsystem, including store registration, user login, JWT token management, refresh token rotation, and logout. It specifies HTTP methods, URL patterns, request/response schemas, authentication requirements, error codes, and practical integration examples using curl and JavaScript fetch. Security considerations such as password hashing, token expiration, and session management are also covered.

## Project Structure
The authentication endpoints are implemented in a NestJS backend:
- Controller layer defines HTTP routes for auth operations.
- Service layer implements business logic for login, refresh, logout, and token generation.
- Guards enforce JWT validation on protected routes.
- DTOs validate input payloads.
- Prisma schema models users, stores, roles, and permissions.

```mermaid
graph TB
Client["Client App"] --> AC["AuthController<br/>POST /auth/login<br/>POST /auth/refresh<br/>POST /auth/logout"]
AC --> AS["AuthService"]
AS --> DB["PostgreSQL (Prisma)"]
AC --> Guard["JwtAuthGuard"]
Guard --> AS
subgraph "Stores Module"
SC["StoresController<br/>POST /stores/register"]
SS["StoresService"]
end
SC --> SS
SS --> DB
```

**Diagram sources**
- [auth.controller.ts:6-27](file://backend/src/auth/auth.controller.ts#L6-L27)
- [auth.service.ts:8-139](file://backend/src/auth/auth.service.ts#L8-L139)
- [jwt-auth.guard.ts:10-40](file://backend/src/common/guards/jwt-auth.guard.ts#L10-L40)
- [stores.controller.ts:6-20](file://backend/src/stores/stores.controller.ts#L6-L20)
- [stores.service.ts:6-87](file://backend/src/stores/stores.service.ts#L6-L87)

**Section sources**
- [auth.controller.ts:1-28](file://backend/src/auth/auth.controller.ts#L1-L28)
- [auth.service.ts:1-140](file://backend/src/auth/auth.service.ts#L1-L140)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [stores.controller.ts:1-21](file://backend/src/stores/stores.controller.ts#L1-L21)
- [stores.service.ts:1-87](file://backend/src/stores/stores.service.ts#L1-L87)

## Core Components
- AuthController: Exposes POST /auth/login, POST /auth/refresh, and POST /auth/logout.
- AuthService: Implements login, refresh token rotation, logout, and JWT token generation.
- JwtAuthGuard: Validates Bearer tokens and attaches payload to request.user.
- StoresController + StoresService: Handles store registration and creates initial admin user with hashed password.
- RegisterDto: Validates email, password, fullName, storeName, phone.

Key responsibilities:
- Login verifies credentials, builds roles/permissions, issues access and refresh tokens, and persists hashed refresh token.
- Refresh validates stored hashed refresh token, rotates it, and returns new tokens.
- Logout clears the stored refresh token.
- Store registration hashes passwords and sets up default role and branch.

**Section sources**
- [auth.controller.ts:6-27](file://backend/src/auth/auth.controller.ts#L6-L27)
- [auth.service.ts:15-139](file://backend/src/auth/auth.service.ts#L15-L139)
- [jwt-auth.guard.ts:19-39](file://backend/src/common/guards/jwt-auth.guard.ts#L19-L39)
- [stores.controller.ts:10-19](file://backend/src/stores/stores.controller.ts#L10-L19)
- [stores.service.ts:10-76](file://backend/src/stores/stores.service.ts#L10-L76)
- [register.dto.ts:1-23](file://backend/src/auth/dto/register.dto.ts#L1-L23)

## Architecture Overview
Authentication flow overview:
- Store Registration: Creates store, default branch, admin role, and admin user with hashed password.
- Login: Verifies email/password, computes roles/permissions, generates short-lived access token and longer-lived refresh token, persists hashed refresh token.
- Refresh: Validates stored hashed refresh token, rotates it, and issues new tokens.
- Logout: Clears stored refresh token.

```mermaid
sequenceDiagram
participant C as "Client"
participant A as "AuthController"
participant S as "AuthService"
participant G as "JwtAuthGuard"
participant D as "Database"
Note over C,D : Store Registration
C->>A : POST /stores/register {email,password,fullName,storeName,phone}
A-->>C : {storeId,userId,message}
Note over C,D : Login
C->>A : POST /auth/login {email,password}
A->>S : login(email,password)
S->>D : findUserByEmail + roles/permissions
D-->>S : User + Roles
S->>S : generateTokens()
S->>D : updateRefreshToken(hashed)
S-->>A : {access_token,refresh_token,user}
A-->>C : 200 OK
Note over C,D : Protected Request
C->>A : GET ... Authorization : Bearer <access_token>
A->>G : canActivate()
G->>G : verifyAsync(JWT_SECRET)
G-->>A : request.user = payload
A-->>C : 200 OK or 401 Unauthorized
Note over C,D : Refresh Token Rotation
C->>A : POST /auth/refresh {userId,refreshToken}
A->>S : refreshToken(userId,refreshToken)
S->>D : findUserById
S->>S : bcrypt.compare(refreshToken, stored)
S->>S : generateTokens()
S->>D : updateRefreshToken(hashed)
S-->>A : {access_token,refresh_token}
A-->>C : 200 OK
Note over C,D : Logout
C->>A : POST /auth/logout Authorization : Bearer <access_token>
A->>S : logout(userId)
S->>D : set refreshToken=null
S-->>A : {message}
A-->>C : 200 OK
```

**Diagram sources**
- [stores.controller.ts:10-13](file://backend/src/stores/stores.controller.ts#L10-L13)
- [stores.service.ts:10-76](file://backend/src/stores/stores.service.ts#L10-L76)
- [auth.controller.ts:10-26](file://backend/src/auth/auth.controller.ts#L10-L26)
- [auth.service.ts:15-139](file://backend/src/auth/auth.service.ts#L15-L139)
- [jwt-auth.guard.ts:19-39](file://backend/src/common/guards/jwt-auth.guard.ts#L19-L39)

## Detailed Component Analysis

### Store Registration
- Endpoint: POST /stores/register
- Authentication: None
- Request body schema:
  - email: string, valid email
  - password: string, min length 6
  - fullName: string, non-empty
  - storeName: string, non-empty
  - phone: string, non-empty
- Response:
  - storeId: string
  - userId: string
  - message: string
- Error handling:
  - 409 Conflict if email already registered
- Notes:
  - Password is hashed before storage.
  - Default branch and admin role are created; admin user is assigned the admin role.

Practical examples:
- curl
  - curl -X POST http://localhost:3000/stores/register -H "Content-Type: application/json" -d '{"email":"admin@example.com","password":"secret123","fullName":"Admin User","storeName":"My Store","phone":"+1234567890"}'
- JavaScript fetch
  - fetch('http://localhost:3000/stores/register', { method: 'POST', headers: {'Content-Type':'application/json'}, body: JSON.stringify({email:'admin@example.com',password:'secret123',fullName:'Admin User',storeName:'My Store',phone:'+1234567890'}) })

Security considerations:
- Password hashing uses bcrypt with salt rounds configured in service.
- Transactional creation ensures consistent setup of store, branch, role, and user.

**Section sources**
- [stores.controller.ts:10-13](file://backend/src/stores/stores.controller.ts#L10-L13)
- [stores.service.ts:10-76](file://backend/src/stores/stores.service.ts#L10-L76)
- [register.dto.ts:1-23](file://backend/src/auth/dto/register.dto.ts#L1-L23)

### User Login
- Endpoint: POST /auth/login
- Authentication: None
- Request body schema:
  - email: string
  - password: string
- Response:
  - access_token: string (JWT, expires in 15 minutes)
  - refresh_token: string (JWT, expires in 7 days)
  - user: object with id, email, fullName, storeId, roles, permissions
- Error handling:
  - 401 Unauthorized if invalid credentials

Flow details:
- Fetches user with roles and permissions.
- Compares password using bcrypt.
- Generates access and refresh tokens.
- Persists hashed refresh token.

Practical examples:
- curl
  - curl -X POST http://localhost:3000/auth/login -H "Content-Type: application/json" -d '{"email":"admin@example.com","password":"secret123"}'
- JavaScript fetch
  - fetch('http://localhost:3000/auth/login', { method: 'POST', headers: {'Content-Type':'application/json'}, body: JSON.stringify({email:'admin@example.com',password:'secret123'}) }).then(r => r.json()).then(console.log)

Security considerations:
- Access token has short TTL to limit exposure.
- Refresh token is hashed before storage to protect against database compromise.

**Section sources**
- [auth.controller.ts:10-14](file://backend/src/auth/auth.controller.ts#L10-L14)
- [auth.service.ts:15-58](file://backend/src/auth/auth.service.ts#L15-L58)

### Refresh Token Rotation
- Endpoint: POST /auth/refresh
- Authentication: None
- Request body schema:
  - userId: string
  - refreshToken: string (the current refresh token)
- Response:
  - access_token: string
  - refresh_token: string (rotated)
- Error handling:
  - 401 Unauthorized if user not found, no refresh token, or mismatched refresh token

Flow details:
- Retrieves user by ID with roles/permissions.
- Compares provided refresh token with stored hashed value.
- Generates new tokens and rotates stored refresh token.

Practical examples:
- curl
  - curl -X POST http://localhost:3000/auth/refresh -H "Content-Type: application/json" -d '{"userId":"<user-id>","refreshToken":"<current-refresh-token>"}'
- JavaScript fetch
  - fetch('http://localhost:3000/auth/refresh', { method: 'POST', headers: {'Content-Type':'application/json'}, body: JSON.stringify({userId:'<user-id>',refreshToken:'<current-refresh-token>'}) }).then(r => r.json()).then(console.log)

Integration tips:
- On 401 from protected endpoints, call refresh with stored userId and refresh token.
- Update both access and refresh tokens upon successful rotation.

**Section sources**
- [auth.controller.ts:16-20](file://backend/src/auth/auth.controller.ts#L16-L20)
- [auth.service.ts:60-98](file://backend/src/auth/auth.service.ts#L60-L98)

### Logout
- Endpoint: POST /auth/logout
- Authentication: Required (Bearer token)
- Request headers:
  - Authorization: Bearer <access_token>
- Response:
  - message: string ("Logged out successfully")
- Error handling:
  - 401 Unauthorized if token missing or invalid

Flow details:
- Guard verifies JWT and attaches payload to request.user.
- Service sets refresh token to null for the user.

Practical examples:
- curl
  - curl -X POST http://localhost:3000/auth/logout -H "Authorization: Bearer <access_token>"
- JavaScript fetch
  - fetch('http://localhost:3000/auth/logout', { method: 'POST', headers: {'Authorization':'Bearer <access_token>'}}).then(r => r.json()).then(console.log)

**Section sources**
- [auth.controller.ts:22-26](file://backend/src/auth/auth.controller.ts#L22-L26)
- [auth.service.ts:100-106](file://backend/src/auth/auth.service.ts#L100-L106)
- [jwt-auth.guard.ts:19-39](file://backend/src/common/guards/jwt-auth.guard.ts#L19-L39)

### Token Management and Security
- JWT secret:
  - Configured via environment variable JWT_SECRET and used by guard verification.
- Token lifetimes:
  - Access token: 15 minutes
  - Refresh token: 7 days
- Password hashing:
  - bcrypt used for both login comparison and refresh token storage.
- Session management:
  - Stateless access tokens; server-side state limited to hashed refresh token per user.

```mermaid
flowchart TD
Start(["Protected Request"]) --> Extract["Extract Bearer Token"]
Extract --> HasToken{"Token Present?"}
HasToken --> |No| Deny["401 Unauthorized"]
HasToken --> |Yes| Verify["Verify JWT with JWT_SECRET"]
Verify --> Valid{"Valid?"}
Valid --> |No| Deny
Valid --> Attach["Attach payload to request.user"]
Attach --> Proceed["Proceed to handler"]
```

**Diagram sources**
- [jwt-auth.guard.ts:19-39](file://backend/src/common/guards/jwt-auth.guard.ts#L19-L39)

**Section sources**
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [auth.service.ts:108-139](file://backend/src/auth/auth.service.ts#L108-L139)

## Dependency Analysis
- Controllers depend on services for business logic.
- Services depend on Prisma client for data access and JwtService for token operations.
- Guards depend on JwtService and ConfigService for JWT verification.
- Stores module reuses RegisterDto for input validation.

```mermaid
classDiagram
class AuthController {
+login(loginDto)
+refresh(body)
+logout(req)
}
class AuthService {
+login(email, pass)
+refreshToken(userId, refreshToken)
+logout(userId)
-generateTokens(userId, email, storeId, roles, permissions)
-updateRefreshToken(userId, refreshToken)
}
class JwtAuthGuard {
+canActivate(context)
-extractTokenFromHeader(request)
}
class StoresController {
+register(data)
+getStoreInfo(req)
}
class StoresService {
+registerStore(data)
+getStoreInfo(storeId)
}
class PrismaService
class JwtService
class ConfigService
AuthController --> AuthService : "uses"
StoresController --> StoresService : "uses"
AuthService --> PrismaService : "uses"
AuthService --> JwtService : "uses"
JwtAuthGuard --> JwtService : "uses"
JwtAuthGuard --> ConfigService : "uses"
```

**Diagram sources**
- [auth.controller.ts:1-27](file://backend/src/auth/auth.controller.ts#L1-L27)
- [auth.service.ts:1-139](file://backend/src/auth/auth.service.ts#L1-L139)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [stores.controller.ts:1-20](file://backend/src/stores/stores.controller.ts#L1-L20)
- [stores.service.ts:1-87](file://backend/src/stores/stores.service.ts#L1-L87)

**Section sources**
- [auth.controller.ts:1-27](file://backend/src/auth/auth.controller.ts#L1-L27)
- [auth.service.ts:1-139](file://backend/src/auth/auth.service.ts#L1-L139)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [stores.controller.ts:1-20](file://backend/src/stores/stores.controller.ts#L1-L20)
- [stores.service.ts:1-87](file://backend/src/stores/stores.service.ts#L1-L87)

## Performance Considerations
- Use short-lived access tokens to minimize risk and reduce server-side checks.
- Rotate refresh tokens on each use to prevent reuse attacks.
- Hashing costs:
  - bcrypt salt rounds should be tuned based on server capacity.
- Database queries:
  - Include only necessary relations (roles/permissions) during login/refresh to avoid over-fetching.
- Network overhead:
  - Batch token refresh attempts to avoid thundering herds when many requests fail simultaneously.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Invalid credentials on login:
  - Ensure email exists and password matches the stored hash.
  - Check that password was hashed during registration.
- Access Denied on refresh:
  - Confirm userId matches the token subject.
  - Ensure refresh token matches the stored hashed value.
  - If mismatch, rotate by calling refresh again after obtaining a valid refresh token.
- 401 Unauthorized on protected endpoints:
  - Verify Authorization header format: "Bearer <token>".
  - Ensure JWT_SECRET matches between guard and token issuer.
- Email already registered:
  - Handle 409 response and prompt user to log in instead.

Error codes summary:
- 401 Unauthorized: Invalid credentials, invalid/missing token, mismatched refresh token.
- 409 Conflict: Email already registered during store registration.

**Section sources**
- [auth.service.ts:35-37](file://backend/src/auth/auth.service.ts#L35-L37)
- [auth.service.ts:80-87](file://backend/src/auth/auth.service.ts#L80-L87)
- [stores.service.ts:17-19](file://backend/src/stores/stores.service.ts#L17-L19)
- [jwt-auth.guard.ts:22-32](file://backend/src/common/guards/jwt-auth.guard.ts#L22-L32)

## Conclusion
The authentication API provides secure store registration, user login, token-based authorization, refresh token rotation, and logout. Tokens are short-lived and securely managed, with hashed refresh tokens stored server-side. Clients should implement robust error handling and automatic refresh strategies to maintain seamless user experiences.

[No sources needed since this section summarizes without analyzing specific files]