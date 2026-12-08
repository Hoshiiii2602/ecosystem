# Application Structure & Architecture

<cite>
**Referenced Files in This Document**
- [main.dart](file://mobile/lib/main.dart)
- [pubspec.yaml](file://mobile/pubspec.yaml)
- [api_client.dart](file://mobile/lib/core/api/api_client.dart)
- [api_exception.dart](file://mobile/lib/core/api/api_exception.dart)
- [auth_provider.dart](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart)
- [auth_repository_impl.dart](file://mobile/lib/features/auth/data/repositories/auth_repository_impl.dart)
- [user_model.dart](file://mobile/lib/features/auth/data/models/user_model.dart)
- [pos_screen.dart](file://mobile/lib/features/pos/presentation/screens/pos_screen.dart)
- [cart_provider.dart](file://mobile/lib/features/pos/presentation/providers/cart_provider.dart)
- [pos_provider.dart](file://mobile/lib/features/pos/presentation/providers/pos_provider.dart)
- [pos_repository.dart](file://mobile/lib/features/pos/data/repositories/pos_repository.dart)
- [products_provider.dart](file://mobile/lib/features/products/presentation/providers/products_provider.dart)
- [product_model.dart](file://mobile/lib/features/products/data/models/product_model.dart)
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
This document explains the Flutter mobile application’s structure and Clean Architecture implementation across Data, Domain, and Presentation layers. It covers the main entry point configuration, dependency injection with Riverpod providers, API client setup, and navigation gating based on authentication state. It also provides guidelines for adding new features while preserving architectural consistency, along with build configuration and development environment notes.

## Project Structure
The app follows a feature-based organization layered by Clean Architecture:
- core/: Cross-cutting concerns (API client, error parsing).
- features/<feature>/data/: Models and repositories.
- features/<feature>/presentation/: Providers (Riverpod), screens, and UI logic.
- main.dart: App bootstrap, theme, and initial routing gate.

```mermaid
graph TB
subgraph "App"
A["main.dart<br/>App entry, theme, AuthGate"]
end
subgraph "Core"
C1["core/api/api_client.dart<br/>Dio + interceptors + secure storage"]
C2["core/api/api_exception.dart<br/>Error parsing utility"]
end
subgraph "Feature: auth"
F1A["features/auth/data/models/user_model.dart"]
F1B["features/auth/data/repositories/auth_repository_impl.dart"]
F1C["features/auth/presentation/providers/auth_provider.dart"]
end
subgraph "Feature: pos"
F2A["features/pos/data/repositories/pos_repository.dart"]
F2B["features/pos/presentation/providers/cart_provider.dart"]
F2C["features/pos/presentation/providers/pos_provider.dart"]
F2D["features/pos/presentation/screens/pos_screen.dart"]
end
subgraph "Feature: products"
F3A["features/products/presentation/providers/products_provider.dart"]
F3B["features/products/data/models/product_model.dart"]
end
A --> F1C
A --> F2D
F1C --> F1B
F1B --> C1
F2C --> F2A
F2A --> C1
F2D --> F2C
F2D --> F2B
F2D --> F3A
F3A --> F3B
```

**Diagram sources**
- [main.dart:1-76](file://mobile/lib/main.dart#L1-L76)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)
- [auth_repository_impl.dart:1-44](file://mobile/lib/features/auth/data/repositories/auth_repository_impl.dart#L1-L44)
- [pos_screen.dart:1-798](file://mobile/lib/features/pos/presentation/screens/pos_screen.dart#L1-L798)
- [cart_provider.dart:1-74](file://mobile/lib/features/pos/presentation/providers/cart_provider.dart#L1-L74)
- [pos_provider.dart:1-59](file://mobile/lib/features/pos/presentation/providers/pos_provider.dart#L1-L59)
- [pos_repository.dart:1-29](file://mobile/lib/features/pos/data/repositories/pos_repository.dart#L1-L29)
- [products_provider.dart:1-15](file://mobile/lib/features/products/presentation/providers/products_provider.dart#L1-L15)
- [product_model.dart:1-21](file://mobile/lib/features/products/data/models/product_model.dart#L1-L21)

**Section sources**
- [main.dart:1-76](file://mobile/lib/main.dart#L1-L76)
- [pubspec.yaml:1-91](file://mobile/pubspec.yaml#L1-L91)

## Core Components
- ApiClient: Central HTTP client using Dio with base URL, timeouts, debug logging, automatic Authorization header injection from secure storage, and token refresh on 401.
- Error Parsing: Utility to convert Dio errors into user-friendly messages.
- Riverpod Providers: Feature-scoped providers for repositories, state notifiers, and async data fetching.
- Authentication Gate: Initial screen that decides between Login and POS based on persisted tokens.

Key responsibilities:
- Networking and security are isolated in core/api.
- Business rules and state live in presentation/providers and data/repositories.
- UI components consume providers via ConsumerWidget/ConsumerStatefulWidget.

**Section sources**
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [api_exception.dart:1-36](file://mobile/lib/core/api/api_exception.dart#L1-L36)
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)
- [main.dart:1-76](file://mobile/lib/main.dart#L1-L76)

## Architecture Overview
Clean Architecture is applied per feature:
- Data layer: models and repository implementations that call ApiClient.
- Presentation layer: Riverpod providers (StateNotifierProvider, FutureProvider.family, StateProvider) and screens.
- Core layer: shared networking and error handling.

```mermaid
graph TB
subgraph "Presentation"
P1["AuthGate (main.dart)"]
P2["POSScreen (pos_screen.dart)"]
P3["Products Provider (products_provider.dart)"]
P4["Cart Provider (cart_provider.dart)"]
P5["POS Provider (pos_provider.dart)"]
end
subgraph "Data"
D1["Auth Repository (auth_repository_impl.dart)"]
D2["POS Repository (pos_repository.dart)"]
D3["Product Model (product_model.dart)"]
D4["User Model (user_model.dart)"]
end
subgraph "Core"
E1["Api Client (api_client.dart)"]
E2["Error Parser (api_exception.dart)"]
end
P1 --> |watches| P5
P2 --> |reads| P3
P2 --> |reads| P4
P2 --> |calls| P5
P3 --> |uses| D1
P5 --> |uses| D2
D1 --> |uses| E1
D2 --> |uses| E1
D1 --> |parses| E2
```

**Diagram sources**
- [main.dart:1-76](file://mobile/lib/main.dart#L1-L76)
- [pos_screen.dart:1-798](file://mobile/lib/features/pos/presentation/screens/pos_screen.dart#L1-L798)
- [products_provider.dart:1-15](file://mobile/lib/features/products/presentation/providers/products_provider.dart#L1-L15)
- [cart_provider.dart:1-74](file://mobile/lib/features/pos/presentation/providers/cart_provider.dart#L1-L74)
- [pos_provider.dart:1-59](file://mobile/lib/features/pos/presentation/providers/pos_provider.dart#L1-L59)
- [auth_repository_impl.dart:1-44](file://mobile/lib/features/auth/data/repositories/auth_repository_impl.dart#L1-L44)
- [pos_repository.dart:1-29](file://mobile/lib/features/pos/data/repositories/pos_repository.dart#L1-L29)
- [product_model.dart:1-21](file://mobile/lib/features/products/data/models/product_model.dart#L1-L21)
- [user_model.dart:1-66](file://mobile/lib/features/auth/data/models/user_model.dart#L1-L66)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [api_exception.dart:1-36](file://mobile/lib/core/api/api_exception.dart#L1-L36)

## Detailed Component Analysis

### Entry Point and Authentication Gate
- Bootstraps Flutter binding, sets system UI overlay style, and wraps the app with ProviderScope.
- MyApp configures Material theme and sets AuthGate as home.
- AuthGate watches authStateProvider; shows loading while initializing, then navigates to POSScreen if authenticated or LoginScreen otherwise.

```mermaid
flowchart TD
Start(["App start"]) --> Init["Initialize bindings and theme"]
Init --> Gate["Render AuthGate"]
Gate --> CheckInit{"isInitializing?"}
CheckInit --> |Yes| Loading["Show splash/loading"]
CheckInit --> |No| AuthCheck{"isAuthenticated?"}
AuthCheck --> |Yes| Pos["Render POSScreen"]
AuthCheck --> |No| Login["Render LoginScreen"]
```

**Diagram sources**
- [main.dart:1-76](file://mobile/lib/main.dart#L1-L76)

**Section sources**
- [main.dart:1-76](file://mobile/lib/main.dart#L1-L76)

### API Client and Token Refresh Flow
- Base options include baseUrl, connect/receive timeouts, and headers.
- Interceptors:
  - onRequest: injects Authorization header from secure storage and logs requests.
  - onResponse: logs responses.
  - onError: on 401, attempts token refresh; retries original request with new token if successful.
- Secure storage keys used: access_token, refresh_token, user_id, user_json.

```mermaid
sequenceDiagram
participant UI as "UI Layer"
participant Repo as "Repository"
participant API as "ApiClient (Dio)"
participant Store as "Secure Storage"
UI->>Repo : login(email, password)
Repo->>API : POST /auth/login
API->>Store : read access_token
Store-->>API : token or null
API-->>Repo : response or error
Repo-->>UI : parsed model or error
Note over API : On 401, try refresh flow
API->>Store : read user_id, refresh_token
Store-->>API : values
API->>API : POST /auth/refresh
API->>Store : write access_token, refresh_token
API-->>Repo : retry original request with new token
```

**Diagram sources**
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [auth_repository_impl.dart:1-44](file://mobile/lib/features/auth/data/repositories/auth_repository_impl.dart#L1-L44)

**Section sources**
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [api_exception.dart:1-36](file://mobile/lib/core/api/api_exception.dart#L1-L36)

### Authentication State Management (Riverpod)
- Providers:
  - apiClientProvider: singleton ApiClient.
  - authRepositoryProvider: binds repository to ApiClient.
  - authStateProvider: StateNotifierProvider managing AuthState.
- AuthState includes user, isLoading, isInitializing, and error.
- AuthNotifier:
  - _init: reads persisted tokens and user JSON; sets isInitializing false.
  - login: calls repository, persists tokens and user, updates state.
  - logout: clears secure storage and resets state.

```mermaid
classDiagram
class AuthState {
+user
+isLoading
+isInitializing
+error
+isAuthenticated()
}
class AuthNotifier {
-_repository
-_storage
+_init()
+login(email, password)
+logout()
}
class AuthRepository {
-_apiClient
+login(email, password)
+registerStore(...)
}
class ApiClient {
-_dio
-_storage
+dio
}
AuthNotifier --> AuthRepository : "uses"
AuthRepository --> ApiClient : "uses"
```

**Diagram sources**
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)
- [auth_repository_impl.dart:1-44](file://mobile/lib/features/auth/data/repositories/auth_repository_impl.dart#L1-L44)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)

**Section sources**
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)
- [auth_repository_impl.dart:1-44](file://mobile/lib/features/auth/data/repositories/auth_repository_impl.dart#L1-L44)
- [user_model.dart:1-66](file://mobile/lib/features/auth/data/models/user_model.dart#L1-L66)

### POS Screen and Cart Workflow
- POSScreen composes:
  - Top bar with user info and logout action.
  - Search input that triggers product search.
  - Product grid bound to productsProvider(search).
  - Cart panel showing items, totals, and checkout button.
- Interactions:
  - Add to cart via cartProvider.notifier.addToCart(product).
  - Update quantity via cartProvider.notifier.updateQuantity(...).
  - Checkout via posNotifierProvider.checkout(paymentMethod).
  - Displays success/error snackbars based on checkoutStateProvider.

```mermaid
sequenceDiagram
participant User as "User"
participant POS as "POSScreen"
participant Cart as "cartProvider"
participant Products as "productsProvider"
participant POSN as "posNotifierProvider"
participant Repo as "POSRepository"
participant API as "ApiClient"
User->>POS : type search
POS->>Products : watch(search)
Products-->>POS : List<ProductModel>
User->>POS : tap product
POS->>Cart : addToCart(product)
User->>POS : tap checkout
POS->>POSN : checkout("CASH")
POSN->>Repo : getStoreInfo()
Repo->>API : GET /stores/me
API-->>Repo : store info
POSN->>Repo : checkout(OrderRequest)
Repo->>API : POST /orders/checkout
API-->>Repo : success
POSN->>Cart : clear()
POSN-->>POS : AsyncValue.data
POS-->>User : success snackbar
```

**Diagram sources**
- [pos_screen.dart:1-798](file://mobile/lib/features/pos/presentation/screens/pos_screen.dart#L1-L798)
- [cart_provider.dart:1-74](file://mobile/lib/features/pos/presentation/providers/cart_provider.dart#L1-L74)
- [pos_provider.dart:1-59](file://mobile/lib/features/pos/presentation/providers/pos_provider.dart#L1-L59)
- [pos_repository.dart:1-29](file://mobile/lib/features/pos/data/repositories/pos_repository.dart#L1-L29)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)

**Section sources**
- [pos_screen.dart:1-798](file://mobile/lib/features/pos/presentation/screens/pos_screen.dart#L1-L798)
- [cart_provider.dart:1-74](file://mobile/lib/features/pos/presentation/providers/cart_provider.dart#L1-L74)
- [pos_provider.dart:1-59](file://mobile/lib/features/pos/presentation/providers/pos_provider.dart#L1-L59)
- [pos_repository.dart:1-29](file://mobile/lib/features/pos/data/repositories/pos_repository.dart#L1-L29)

### Products Data Fetching
- productsProvider is a FutureProvider.family parameterized by optional search string.
- Uses productRepositoryProvider which depends on apiClientProvider.
- ProductModel uses Freezed annotations for immutable models and generated serialization.

```mermaid
flowchart TD
A["Search text change"] --> B["productsProvider(search)"]
B --> C["productRepositoryProvider.getProducts(search)"]
C --> D["ApiClient.dio.get(...)"]
D --> E["List<ProductModel>"]
E --> F["POSScreen renders grid"]
```

**Diagram sources**
- [products_provider.dart:1-15](file://mobile/lib/features/products/presentation/providers/products_provider.dart#L1-L15)
- [product_model.dart:1-21](file://mobile/lib/features/products/data/models/product_model.dart#L1-L21)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)

**Section sources**
- [products_provider.dart:1-15](file://mobile/lib/features/products/presentation/providers/products_provider.dart#L1-L15)
- [product_model.dart:1-21](file://mobile/lib/features/products/data/models/product_model.dart#L1-L21)

## Dependency Analysis
- Coupling:
  - Repositories depend only on ApiClient.
  - Presentation depends on providers; providers depend on repositories and core.
  - No direct UI-to-network coupling.
- Cohesion:
  - Each feature encapsulates its own data and presentation.
  - Shared concerns (HTTP, error parsing) reside in core.
- External dependencies:
  - Dio for HTTP.
  - flutter_riverpod for state management.
  - flutter_secure_storage for secure persistence.
  - freezed_annotation/json_serializable for immutable models and serialization.

```mermaid
graph LR
subgraph "Core"
AC["ApiClient"]
AE["parseApiError"]
end
subgraph "Auth Feature"
AR["AuthRepository"]
AP["AuthNotifier"]
end
subgraph "POS Feature"
PR["POSRepository"]
PN["POSNotifier"]
CP["CartNotifier"]
end
subgraph "Products Feature"
PP["productsProvider"]
end
AR --> AC
PR --> AC
PP --> AC
AP --> AR
PN --> PR
CP -.->|state| PN
```

**Diagram sources**
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [auth_repository_impl.dart:1-44](file://mobile/lib/features/auth/data/repositories/auth_repository_impl.dart#L1-L44)
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)
- [pos_repository.dart:1-29](file://mobile/lib/features/pos/data/repositories/pos_repository.dart#L1-L29)
- [pos_provider.dart:1-59](file://mobile/lib/features/pos/presentation/providers/pos_provider.dart#L1-L59)
- [cart_provider.dart:1-74](file://mobile/lib/features/pos/presentation/providers/cart_provider.dart#L1-L74)
- [products_provider.dart:1-15](file://mobile/lib/features/products/presentation/providers/products_provider.dart#L1-L15)

**Section sources**
- [pubspec.yaml:1-91](file://mobile/pubspec.yaml#L1-L91)

## Performance Considerations
- Use FutureProvider.family for debounced product searches to avoid excessive network calls.
- Keep UI widgets lean; offload business logic to Notifiers and Repositories.
- Prefer immutable state updates via copyWith to minimize rebuilds.
- Configure Dio timeouts appropriately to fail fast on poor networks.
- Avoid heavy computations in build methods; use ref.listen for side effects like snackbars.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Network errors: parseApiError maps DioException types and server messages to readable strings.
- 401 handling: ApiClient automatically attempts refresh; ensure refresh_token and user_id exist in secure storage.
- Common issues:
  - Missing secure storage keys cause refresh failure; verify login flow writes all required keys.
  - Backend URL mismatch or ngrok warning header missing will break requests; confirm baseUrl and headers.
  - Empty product list indicates no data or search filter; check backend endpoints and query parameters.

**Section sources**
- [api_exception.dart:1-36](file://mobile/lib/core/api/api_exception.dart#L1-L36)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)

## Conclusion
The mobile app implements Clean Architecture with clear separation of concerns: core networking, feature-scoped data repositories, and Riverpod-driven presentation. The authentication gate ensures secure entry, while the POS workflow demonstrates a complete flow from product selection to checkout. Following the conventions outlined here will help maintain consistency and scalability as new features are added.