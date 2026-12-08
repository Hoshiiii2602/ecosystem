# Application Structure

<cite>
**Referenced Files in This Document**
- [main.ts](file://backend/src/main.ts)
- [app.module.ts](file://backend/src/app.module.ts)
- [app.controller.ts](file://backend/src/app.controller.ts)
- [app.service.ts](file://backend/src/app.service.ts)
- [auth.module.ts](file://backend/src/auth/auth.module.ts)
- [jwt-auth.guard.ts](file://backend/src/common/guards/jwt-auth.guard.ts)
- [prisma.module.ts](file://backend/src/prisma/prisma.module.ts)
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
This section documents the NestJS application structure with a focus on how the server boots, how modules are organized, and how global configuration such as validation, CORS, and dependency injection is applied. It also provides practical guidance for extending the application by adding new modules, configuring global pipes, and using environment-specific settings.

## Project Structure
The backend follows a standard NestJS layout:
- Entry point: main.ts bootstraps the application and applies global middleware and pipes.
- Root module: app.module.ts wires together feature modules and global configuration.
- Feature modules: auth, users, stores, products, categories, customers, suppliers, orders, employees, reports each encapsulate controllers, services, and related providers.
- Shared infrastructure: common guards and decorators; prisma module exposes a globally available database service.

```mermaid
graph TB
A["main.ts<br/>Bootstrap"] --> B["AppModule<br/>Root Module"]
B --> C["ConfigModule<br/>Global Config"]
B --> D["PrismaModule<br/>Global DB Service"]
B --> E["AuthModule"]
B --> F["UsersModule"]
B --> G["StoresModule"]
B --> H["ProductsModule"]
B --> I["CategoriesModule"]
B --> J["CustomersModule"]
B --> K["SuppliersModule"]
B --> L["OrdersModule"]
B --> M["EmployeesModule"]
B --> N["ReportsModule"]
```

**Diagram sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)

**Section sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)

## Core Components
- Bootstrap process (main.ts): Creates the Nest application instance, registers a global ValidationPipe with whitelist and transform enabled, enables CORS, and starts listening on an environment-defined port or default 3000.
- Root module (app.module.ts): Registers ConfigModule.forRoot as global, imports PrismaModule and all feature modules, and declares the root controller and service.
- Global Prisma service (prisma.module.ts): Declares PrismaService as a global provider so any module can inject it without importing PrismaModule again.
- Authentication setup (auth.module.ts): Registers JwtModule asynchronously using ConfigService to read JWT_SECRET and sign options.
- Guard-based authentication (jwt-auth.guard.ts): Extracts bearer token from Authorization header, verifies it via JwtService, attaches payload to request, and throws UnauthorizedException on failure.

Key responsibilities:
- main.ts: Application lifecycle entry, global pipes, CORS, server start.
- app.module.ts: Central wiring of modules and top-level controllers/providers.
- prisma.module.ts: Global database access abstraction.
- auth.module.ts: JWT configuration and export of AuthService.
- jwt-auth.guard.ts: Request-level authentication enforcement.

**Section sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)
- [prisma.module.ts:1-10](file://backend/src/prisma/prisma.module.ts#L1-L10)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)

## Architecture Overview
The application uses a layered architecture where controllers handle HTTP requests, services implement business logic, and modules encapsulate features. Dependency injection is provided by NestJS’s container, configured at bootstrap and per-module.

```mermaid
sequenceDiagram
participant Client as "HTTP Client"
participant App as "NestApplication"
participant Pipe as "ValidationPipe"
participant Controller as "Controller"
participant Service as "Service"
participant Guard as "JwtAuthGuard"
participant Jwt as "JwtService"
participant Config as "ConfigService"
Client->>App : HTTP Request
App->>Pipe : Validate DTO
Pipe-->>App : Validated Payload
App->>Guard : canActivate()
Guard->>Config : get("JWT_SECRET")
Guard->>Jwt : verifyAsync(token, secret)
Jwt-->>Guard : payload
Guard-->>App : allow
App->>Controller : Route Handler
Controller->>Service : Business Logic
Service-->>Controller : Result
Controller-->>Client : Response
```

**Diagram sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)

## Detailed Component Analysis

### Bootstrap Process in main.ts
- Creates the Nest application instance with AppModule.
- Registers a global ValidationPipe with whitelist and transform enabled to sanitize and validate incoming payloads across all routes.
- Enables CORS to accept cross-origin requests.
- Starts the HTTP server on PORT from environment variables or defaults to 3000.

```mermaid
flowchart TD
Start(["Start"]) --> Create["Create NestApplication(AppModule)"]
Create --> Pipes["Register Global ValidationPipe<br/>whitelist + transform"]
Pipes --> CORS["Enable CORS"]
CORS --> Listen["Listen on PORT or 3000"]
Listen --> End(["Ready"])
```

**Diagram sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)

**Section sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)

### AppModule Configuration
- Imports ConfigModule.forRoot with isGlobal set to true, making configuration available everywhere.
- Imports PrismaModule and all feature modules (auth, users, stores, products, categories, customers, suppliers, orders, employees, reports).
- Declares the root controller and service.

```mermaid
classDiagram
class AppModule {
+imports
+controllers
+providers
}
class ConfigModule
class PrismaModule
class AuthModule
class UsersModule
class StoresModule
class ProductsModule
class CategoriesModule
class CustomersModule
class SuppliersModule
class OrdersModule
class EmployeesModule
class ReportsModule
AppModule --> ConfigModule : "forRoot(global)"
AppModule --> PrismaModule
AppModule --> AuthModule
AppModule --> UsersModule
AppModule --> StoresModule
AppModule --> ProductsModule
AppModule --> CategoriesModule
AppModule --> CustomersModule
AppModule --> SuppliersModule
AppModule --> OrdersModule
AppModule --> EmployeesModule
AppModule --> ReportsModule
```

**Diagram sources**
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)

**Section sources**
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)

### Global Setup: ValidationPipe, CORS, Middleware Pipeline
- ValidationPipe: Applied globally to enforce DTO validation and type transformation across all endpoints. Whitelist ensures only whitelisted properties are kept.
- CORS: Enabled globally to allow cross-origin requests.
- Middleware pipeline: Controllers and guards participate in the pipeline. Guards like JwtAuthGuard run before route handlers to authenticate requests.

```mermaid
flowchart TD
Req(["Incoming Request"]) --> GPipe["Global ValidationPipe"]
GPipe --> Guard{"Guard canActivate?"}
Guard --> |Yes| Ctrl["Controller Handler"]
Guard --> |No| Err["Unauthorized Error"]
Ctrl --> Resp(["Response"])
```

**Diagram sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)

**Section sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)

### Dependency Injection System and Module Organization
- NestJS DI: Services are marked Injectable and injected into controllers or other services via constructor parameters.
- Module organization: Each feature has its own module that groups controllers, services, and providers. The root module aggregates them.
- Global providers: PrismaModule is marked Global so PrismaService can be injected anywhere without explicit import.

```mermaid
classDiagram
class AppService {
+getHello() string
}
class AppController {
-appService AppService
+getHello() string
}
class PrismaService
class AuthService
class JwtAuthGuard {
+canActivate(context) boolean
}
AppController --> AppService : "injects"
JwtAuthGuard --> AuthService : "uses JwtService"
PrismaService ..> AppModule : "global provider"
```

**Diagram sources**
- [app.service.ts:1-9](file://backend/src/app.service.ts#L1-L9)
- [app.controller.ts:1-12](file://backend/src/app.controller.ts#L1-L12)
- [prisma.module.ts:1-10](file://backend/src/prisma/prisma.module.ts#L1-L10)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)

**Section sources**
- [app.service.ts:1-9](file://backend/src/app.service.ts#L1-L9)
- [app.controller.ts:1-12](file://backend/src/app.controller.ts#L1-L12)
- [prisma.module.ts:1-10](file://backend/src/prisma/prisma.module.ts#L1-L10)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)

### Practical Examples

#### Creating a New Module
- Create a folder under src with controller, service, and module files.
- Define the module with @Module, include controllers and providers, and export services if needed.
- Import the new module in app.module.ts under imports.

Steps:
1. Add controller and service classes.
2. Create module file exporting the module decorator with controllers and providers.
3. Register the module in app.module.ts imports array.

**Section sources**
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)

#### Configuring Global Pipes
- Use app.useGlobalPipes in main.ts to register ValidationPipe with desired options.
- Options used: whitelist to remove non-whitelisted fields, transform to convert payload types based on DTOs.

Guidance:
- Keep DTOs strict and use class-validator decorators for validation rules.
- Prefer whitelist to prevent unexpected properties from reaching handlers.

**Section sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)

#### Setting Up Environment-Specific Configurations
- Use ConfigModule.forRoot with isGlobal to make configuration available everywhere.
- Read values via ConfigService.get in services, guards, or modules.
- Example usage: reading JWT_SECRET in JwtAuthGuard and JwtModule registration.

Guidance:
- Store secrets and environment-specific values in .env or platform-managed secrets.
- Avoid hardcoding sensitive values in code.

**Section sources**
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)

### Application Lifecycle
- Bootstrap: NestFactory.create initializes the DI container and resolves dependencies.
- Global setup: Pipes, CORS, and other global configurations are applied before starting the server.
- Server start: listen binds the HTTP server to the configured port.

Lifecycle stages:
- Initialization: Module graph built, providers resolved.
- Global configuration: Pipes and CORS registered.
- Listening: HTTP server accepts requests.

**Section sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)

### Error Handling Strategies
- Authentication failures: JwtAuthGuard throws UnauthorizedException when token is missing or invalid.
- Validation errors: ValidationPipe returns structured validation errors for malformed payloads.
- Strategy:
  - Use guards to centralize authentication checks.
  - Use DTOs and ValidationPipe to ensure input integrity.
  - Throw domain-specific exceptions in services and handle them with exception filters if needed.

**Section sources**
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)

### Logging Implementation
- Logging is not explicitly configured in the referenced files.
- Recommendation:
  - Integrate a logging library (e.g., Winston or Pino) via a custom provider or interceptor.
  - Log request/response cycles, errors, and critical events.
  - Centralize log formatting and destinations (console, file, external services).

[No sources needed since this section provides general guidance]

## Dependency Analysis
The root module aggregates feature modules and global configuration. PrismaModule is global, reducing coupling across modules. AuthModule configures JwtModule asynchronously using ConfigService. Guards depend on JwtService and ConfigService.

```mermaid
graph LR
AppModule --> ConfigModule
AppModule --> PrismaModule
AppModule --> AuthModule
AppModule --> OtherModules["Other Feature Modules"]
AuthModule --> JwtModule
JwtAuthGuard --> JwtService
JwtAuthGuard --> ConfigService
```

**Diagram sources**
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)

**Section sources**
- [app.module.ts:1-38](file://backend/src/app.module.ts#L1-L38)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)

## Performance Considerations
- ValidationPipe with transform adds overhead but improves safety and reduces downstream parsing costs.
- CORS enablement is lightweight; ensure origins are restricted in production if possible.
- Global providers reduce repeated imports but should be used judiciously to avoid unnecessary coupling.
- Asynchronous module configuration (e.g., JwtModule.registerAsync) defers initialization until dependencies are ready.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Validation errors: Check DTO decorators and ensure ValidationPipe is registered globally.
- CORS issues: Verify enableCors and client origin policies.
- Authentication failures: Ensure JWT_SECRET is set and token format matches expected Bearer scheme.
- Missing dependencies: Confirm modules are imported in app.module.ts and services are exported where needed.

Common checks:
- Confirm environment variables are loaded and accessible via ConfigService.
- Verify guards are applied to protected routes.
- Review error responses from ValidationPipe and adjust DTOs accordingly.

**Section sources**
- [main.ts:1-18](file://backend/src/main.ts#L1-L18)
- [jwt-auth.guard.ts:1-41](file://backend/src/common/guards/jwt-auth.guard.ts#L1-L41)
- [auth.module.ts:1-24](file://backend/src/auth/auth.module.ts#L1-L24)

## Conclusion
The NestJS application structure centers around a clear bootstrap process, modular organization, and robust dependency injection. Global configuration via ConfigModule and ValidationPipe ensures consistent behavior across modules. Extending the application involves creating feature modules, registering them in the root module, and leveraging guards and services for secure, maintainable code. Following these patterns will help scale the backend while keeping it organized and predictable.