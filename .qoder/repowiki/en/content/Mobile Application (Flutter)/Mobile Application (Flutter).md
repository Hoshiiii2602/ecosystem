# Mobile Application (Flutter)

<cite>
**Referenced Files in This Document**
- [main.dart](file://mobile/lib/main.dart)
- [pubspec.yaml](file://mobile/pubspec.yaml)
- [api_client.dart](file://mobile/lib/core/api/api_client.dart)
- [api_exception.dart](file://mobile/lib/core/api/api_exception.dart)
- [auth_provider.dart](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart)
- [auth_repository_impl.dart](file://mobile/lib/features/auth/data/repositories/auth_repository_impl.dart)
- [user_model.dart](file://mobile/lib/features/auth/data/models/user_model.dart)
- [login_screen.dart](file://mobile/lib/features/auth/presentation/screens/login_screen.dart)
- [pos_screen.dart](file://mobile/lib/features/pos/presentation/screens/pos_screen.dart)
- [cart_provider.dart](file://mobile/lib/features/pos/presentation/providers/cart_provider.dart)
- [pos_repository.dart](file://mobile/lib/features/pos/data/repositories/pos_repository.dart)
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
This document explains the Flutter mobile application that implements Point-of-Sale functionality. It covers Clean Architecture layers, state management with Riverpod, routing and authentication gating, POS interface components, cart management, payment processing workflows, offline-first patterns, local persistence, synchronization strategies, responsive design, accessibility considerations, performance optimization, and guidelines for adding new features and integrating hardware peripherals like barcode scanners and receipt printers.

## Project Structure
The mobile app follows a feature-based structure under lib:
- core: shared infrastructure such as API client and error parsing
- features: feature modules organized by domain (auth, pos), each split into data, presentation, and models
- main entry point initializes providers, theme, and auth gate

```mermaid
graph TB
A["main.dart<br/>App bootstrap + AuthGate"] --> B["features/auth/presentation/providers/auth_provider.dart<br/>Riverpod providers + StateNotifier"]
A --> C["features/pos/presentation/screens/pos_screen.dart<br/>POS UI + Cart panel"]
B --> D["features/auth/data/repositories/auth_repository_impl.dart<br/>AuthRepository"]
D --> E["core/api/api_client.dart<br/>Dio + secure storage + refresh"]
E --> F["core/api/api_exception.dart<br/>parseApiError"]
C --> G["features/pos/presentation/providers/cart_provider.dart<br/>CartState + CartNotifier"]
C --> H["features/pos/data/repositories/pos_repository.dart<br/>POSRepository"]
H --> E
```

**Diagram sources**
- [main.dart:1-76](file://mobile/lib/main.dart#L1-L76)
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)
- [auth_repository_impl.dart:1-44](file://mobile/lib/features/auth/data/repositories/auth_repository_impl.dart#L1-L44)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [api_exception.dart:1-36](file://mobile/lib/core/api/api_exception.dart#L1-L36)
- [pos_screen.dart:1-798](file://mobile/lib/features/pos/presentation/screens/pos_screen.dart#L1-L798)
- [cart_provider.dart:1-74](file://mobile/lib/features/pos/presentation/providers/cart_provider.dart#L1-L74)
- [pos_repository.dart:1-29](file://mobile/lib/features/pos/data/repositories/pos_repository.dart#L1-L29)

**Section sources**
- [main.dart:1-76](file://mobile/lib/main.dart#L1-L76)
- [pubspec.yaml:1-91](file://mobile/pubspec.yaml#L1-L91)

## Core Components
- App bootstrap and theming: MaterialApp with Material3 theme, transparent status bar, ProviderScope root
- Authentication gate: decides between LoginScreen and POSScreen based on auth state
- API client: Dio configured with base URL, timeouts, interceptors for token injection, auto-refresh on 401, and logging
- Error parsing: centralized parseApiError mapping DioException to user-friendly messages
- Auth provider: Riverpod StateNotifier managing login/logout, secure storage of tokens and user JSON, initialization from persisted tokens
- Auth repository: thin layer calling /auth/login and /stores/register, converting responses and errors
- POS screen: product grid, search, cart panel, checkout button wired to checkout provider
- Cart provider: immutable CartState with add/remove/update/clear operations and total calculation
- POS repository: checkout and store info endpoints

**Section sources**
- [main.dart:1-76](file://mobile/lib/main.dart#L1-L76)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [api_exception.dart:1-36](file://mobile/lib/core/api/api_exception.dart#L1-L36)
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)
- [auth_repository_impl.dart:1-44](file://mobile/lib/features/auth/data/repositories/auth_repository_impl.dart#L1-L44)
- [pos_screen.dart:1-798](file://mobile/lib/features/pos/presentation/screens/pos_screen.dart#L1-L798)
- [cart_provider.dart:1-74](file://mobile/lib/features/pos/presentation/providers/cart_provider.dart#L1-L74)
- [pos_repository.dart:1-29](file://mobile/lib/features/pos/data/repositories/pos_repository.dart#L1-L29)

## Architecture Overview
Clean Architecture is applied per feature:
- Presentation: screens and Riverpod providers
- Data: repositories and models
- Core: cross-cutting concerns (API client, error handling)

```mermaid
classDiagram
class ApiClient {
+dio
+_tryRefresh()
}
class AuthRepository {
+login(email,password)
+registerStore(...)
}
class AuthNotifier {
+state
+login(...)
+logout()
}
class UserModel {
+id
+email
+fullName
+phone
+storeId
+roles
}
class AuthResponse {
+access_token
+refresh_token
+user
}
class CartNotifier {
+addToCart(...)
+removeFromCart(...)
+updateQuantity(...)
+clear()
}
class CartState {
+items
+total
}
class POSRepository {
+checkout(request)
+getStoreInfo()
}
class POSScreen {
+build(...)
}
AuthNotifier --> AuthRepository : "uses"
AuthRepository --> ApiClient : "uses"
AuthResponse --> UserModel : "contains"
POSScreen --> CartNotifier : "reads/writes"
POSScreen --> POSRepository : "calls via provider"
```

**Diagram sources**
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [auth_repository_impl.dart:1-44](file://mobile/lib/features/auth/data/repositories/auth_repository_impl.dart#L1-L44)
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)
- [user_model.dart:1-66](file://mobile/lib/features/auth/data/models/user_model.dart#L1-L66)
- [cart_provider.dart:1-74](file://mobile/lib/features/pos/presentation/providers/cart_provider.dart#L1-L74)
- [pos_repository.dart:1-29](file://mobile/lib/features/pos/data/repositories/pos_repository.dart#L1-L29)
- [pos_screen.dart:1-798](file://mobile/lib/features/pos/presentation/screens/pos_screen.dart#L1-L798)

## Detailed Component Analysis

### Authentication Flow
Authentication uses Riverpod StateNotifier to manage state and persist tokens securely. On app start, the notifier checks for stored tokens and user JSON to restore session without network calls. Login writes access_token, refresh_token, user_id, and user_json to secure storage. Logout clears all keys.

```mermaid
sequenceDiagram
participant User as "User"
participant Login as "LoginScreen"
participant Auth as "AuthNotifier"
participant Repo as "AuthRepository"
participant API as "ApiClient/Dio"
participant Store as "SecureStorage"
User->>Login : Enter email/password
Login->>Auth : login(email,password)
Auth->>Repo : login(email,password)
Repo->>API : POST /auth/login
API-->>Repo : {access_token, refresh_token, user}
Repo-->>Auth : AuthResponse
Auth->>Store : write access_token, refresh_token, user_id, user_json
Auth-->>Login : update state (isAuthenticated=true)
Login-->>User : navigate to POS
```

**Diagram sources**
- [login_screen.dart:1-282](file://mobile/lib/features/auth/presentation/screens/login_screen.dart#L1-L282)
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)
- [auth_repository_impl.dart:1-44](file://mobile/lib/features/auth/data/repositories/auth_repository_impl.dart#L1-L44)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [user_model.dart:1-66](file://mobile/lib/features/auth/data/models/user_model.dart#L1-L66)

Key behaviors:
- Initialization reads persisted tokens and user JSON to set isAuthenticated without extra network calls
- Errors are parsed centrally and surfaced via SnackBar in the login screen
- Auto-refresh on 401 is handled by ApiClient interceptor; if refresh fails, original request is not retried

**Section sources**
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)
- [auth_repository_impl.dart:1-44](file://mobile/lib/features/auth/data/repositories/auth_repository_impl.dart#L1-L44)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [api_exception.dart:1-36](file://mobile/lib/core/api/api_exception.dart#L1-L36)
- [login_screen.dart:1-282](file://mobile/lib/features/auth/presentation/screens/login_screen.dart#L1-L282)

### POS Interface and Cart Management
The POS screen composes:
- Top bar with branding and logout
- Search bar filtering products
- Product grid showing name, price, unit, and cart badge
- Cart panel with item list, quantity controls, totals, and checkout button

Cart state is managed by CartNotifier:
- addToCart merges quantities when product already exists
- removeFromCart filters out items
- updateQuantity handles zero/negative by removing item
- clear resets cart
- total computed from salePrice * quantity

```mermaid
flowchart TD
Start(["POSScreen build"]) --> Watch["Watch cartProvider, checkoutStateProvider, productsProvider"]
Watch --> Grid{"Products loaded?"}
Grid --> |No| Loading["Show loader"]
Grid --> |Yes| RenderGrid["Render _ProductGrid"]
RenderGrid --> AddToCart["Tap product -> CartNotifier.addToCart"]
AddToCart --> UpdateUI["Rebuild widgets with updated cart"]
UpdateUI --> Checkout{"Items > 0?"}
Checkout --> |No| DisableCheckout["Disable checkout button"]
Checkout --> |Yes| EnableCheckout["Enable checkout button"]
EnableCheckout --> CallCheckout["Call posNotifier.checkout('CASH')"]
CallCheckout --> ShowResult["Show success/error snack"]
```

**Diagram sources**
- [pos_screen.dart:1-798](file://mobile/lib/features/pos/presentation/screens/pos_screen.dart#L1-L798)
- [cart_provider.dart:1-74](file://mobile/lib/features/pos/presentation/providers/cart_provider.dart#L1-L74)

**Section sources**
- [pos_screen.dart:1-798](file://mobile/lib/features/pos/presentation/screens/pos_screen.dart#L1-L798)
- [cart_provider.dart:1-74](file://mobile/lib/features/pos/presentation/providers/cart_provider.dart#L1-L74)

### Payment Processing Workflow
Checkout flow:
- User taps checkout button
- Screen calls checkout provider method with payment type 'CASH'
- Repository posts OrderRequest to /orders/checkout
- Success shows success snack; error shows error snack

```mermaid
sequenceDiagram
participant UI as "POSScreen"
participant Cart as "CartNotifier"
participant PosProv as "POS Provider"
participant Repo as "POSRepository"
participant API as "ApiClient/Dio"
UI->>PosProv : checkout('CASH')
PosProv->>Repo : checkout(OrderRequest)
Repo->>API : POST /orders/checkout
API-->>Repo : response
Repo-->>PosProv : void
PosProv-->>UI : AsyncValue.data
UI->>UI : show success snack
```

**Diagram sources**
- [pos_screen.dart:1-798](file://mobile/lib/features/pos/presentation/screens/pos_screen.dart#L1-L798)
- [pos_repository.dart:1-29](file://mobile/lib/features/pos/data/repositories/pos_repository.dart#L1-L29)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)

**Section sources**
- [pos_screen.dart:1-798](file://mobile/lib/features/pos/presentation/screens/pos_screen.dart#L1-L798)
- [pos_repository.dart:1-29](file://mobile/lib/features/pos/data/repositories/pos_repository.dart#L1-L29)

### Offline-First Patterns and Local Persistence
Current implementation persists authentication tokens and user JSON using flutter_secure_storage:
- On init, AuthNotifier reads access_token and user_json to restore session
- On login, tokens and user JSON are written to secure storage
- On logout, all keys are deleted

Synchronization strategy:
- ApiClient injects Authorization header automatically
- On 401, ApiClient attempts to refresh tokens via /auth/refresh and retries the original request once
- For offline-first behavior beyond auth, consider caching products and orders locally and syncing when online

```mermaid
flowchart TD
Init(["App starts"]) --> CheckTokens["Read access_token + user_json"]
CheckTokens --> HasTokens{"Tokens present?"}
HasTokens --> |Yes| Restore["Restore user from JSON"]
HasTokens --> |No| Guest["Guest state"]
Restore --> Ready["Ready to use app"]
Guest --> Ready
```

**Diagram sources**
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)

**Section sources**
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)

### Routing Setup with GoRouter
GoRouter is declared as a dependency but the current app uses a simple AuthGate widget to switch between LoginScreen and POSScreen based on auth state. To adopt GoRouter:
- Define routes for login, register, and pos
- Use go_router package and wrap MaterialApp with RouterConfig
- Guard routes by checking auth state in route guards or initial redirect logic

[No sources needed since this section provides general guidance]

### Dependency Injection Patterns
- Providers are defined in Riverpod: apiClientProvider, authRepositoryProvider, authStateProvider, cartProvider
- Repositories receive ApiClient via constructor injection
- Notifiers depend on repositories through ref.watch
- This keeps UI decoupled from infrastructure and enables testability

**Section sources**
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)
- [cart_provider.dart:1-74](file://mobile/lib/features/pos/presentation/providers/cart_provider.dart#L1-L74)

## Dependency Analysis
Top-level dependencies:
- flutter_riverpod for state management
- dio for HTTP requests
- flutter_secure_storage for secure persistence
- go_router for routing (declared but not used yet)
- json_annotation and freezed for model serialization (declared)

```mermaid
graph LR
subgraph "Presentation"
P1["LoginScreen"]
P2["POSScreen"]
P3["AuthNotifier"]
P4["CartNotifier"]
end
subgraph "Data"
D1["AuthRepository"]
D2["POSRepository"]
D3["UserModel"]
end
subgraph "Core"
C1["ApiClient"]
C2["parseApiError"]
end
P1 --> P3
P2 --> P4
P3 --> D1
P2 --> D2
D1 --> C1
D2 --> C1
D1 --> C2
P3 --> D3
```

**Diagram sources**
- [auth_provider.dart:1-94](file://mobile/lib/features/auth/presentation/providers/auth_provider.dart#L1-L94)
- [cart_provider.dart:1-74](file://mobile/lib/features/pos/presentation/providers/cart_provider.dart#L1-L74)
- [auth_repository_impl.dart:1-44](file://mobile/lib/features/auth/data/repositories/auth_repository_impl.dart#L1-L44)
- [pos_repository.dart:1-29](file://mobile/lib/features/pos/data/repositories/pos_repository.dart#L1-L29)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [api_exception.dart:1-36](file://mobile/lib/core/api/api_exception.dart#L1-L36)
- [user_model.dart:1-66](file://mobile/lib/features/auth/data/models/user_model.dart#L1-L66)

**Section sources**
- [pubspec.yaml:1-91](file://mobile/pubspec.yaml#L1-L91)

## Performance Considerations
- Use ConsumerWidget and ref.watch to minimize rebuilds
- Keep lists virtualized (ListView.builder, GridView.builder) as implemented in POS screen
- Avoid heavy computations in build; compute totals in state classes
- Debounce search input before triggering network calls
- Cache products locally and paginate large catalogs
- Reuse Dio instance and configure timeouts to prevent long waits
- Minimize allocations in hot paths (e.g., avoid creating new lists unnecessarily)

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Network timeout or connection errors: parseApiError maps DioException types to friendly messages; ensure correct base URL and connectivity
- 401 Unauthorized: ApiClient attempts automatic refresh; verify refresh endpoint and stored refresh_token
- Login failures: check server response message mapping and ensure email/password format
- Checkout errors: inspect snackbar messages and backend order creation logs

**Section sources**
- [api_exception.dart:1-36](file://mobile/lib/core/api/api_exception.dart#L1-L36)
- [api_client.dart:1-90](file://mobile/lib/core/api/api_client.dart#L1-L90)
- [login_screen.dart:1-282](file://mobile/lib/features/auth/presentation/screens/login_screen.dart#L1-L282)
- [pos_screen.dart:1-798](file://mobile/lib/features/pos/presentation/screens/pos_screen.dart#L1-L798)

## Conclusion
The mobile app implements a clean, layered architecture with Riverpod for state management, Dio for networking, and secure storage for persistence. The POS interface provides a responsive product grid, cart management, and checkout workflow. While GoRouter is available, the current routing relies on an AuthGate widget. Future enhancements should include robust offline-first caching, comprehensive tests, and hardware integrations for barcode scanners and receipt printers.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Guidelines for Adding New POS Features
- Create a new feature folder under features/<feature>/data and features/<feature>/presentation
- Implement models and repositories in data layer
- Add Riverpod providers in presentation layer
- Wire UI components to providers
- Follow existing patterns for error handling and loading states

[No sources needed since this section provides general guidance]

### Integrating Hardware Peripherals
- Barcode scanner: integrate platform-specific plugins or keyboard wedge input; map scanned codes to product SKU lookup and addToCart
- Receipt printer: use platform plugins for thermal printers; send ESC/POS commands after successful checkout
- Ensure permissions and device capability checks before invoking hardware APIs

[No sources needed since this section provides general guidance]