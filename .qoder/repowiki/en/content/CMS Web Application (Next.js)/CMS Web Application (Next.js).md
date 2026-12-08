# CMS Web Application (Next.js)

<cite>
**Referenced Files in This Document**
- [layout.tsx](file://cms/src/app/layout.tsx)
- [page.tsx](file://cms/src/app/page.tsx)
- [login/page.tsx](file://cms/src/app/login/page.tsx)
- [register/page.tsx](file://cms/src/app/register/page.tsx)
- [products/page.tsx](file://cms/src/app/products/page.tsx)
- [pos/page.tsx](file://cms/src/app/pos/page.tsx)
- [api.ts](file://cms/src/lib/api.ts)
- [globals.css](file://cms/src/app/globals.css)
- [package.json](file://cms/package.json)
- [README.md](file://cms/README.md)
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
This document explains the CMS Web Application built with Next.js App Router. It covers the layout and page organization, authentication flow to the backend API, session handling via browser storage, role-based UI rendering patterns, admin dashboard components, navigation structure, data visualization approaches, API client configuration, request/response handling, error management, loading states, responsive design, accessibility considerations, performance optimizations, and guidelines for extending the application with new administrative features and additional data sources.

## Project Structure
The CMS uses the Next.js App Router with a feature-oriented folder layout under src/app. Each route is implemented as a page component. Shared utilities live under src/lib. Global styles are defined in globals.css. The root layout sets up fonts and base CSS variables.

```mermaid
graph TB
subgraph "App Router"
L["Root Layout<br/>src/app/layout.tsx"]
P["Home Redirect<br/>src/app/page.tsx"]
LP["Login Page<br/>src/app/login/page.tsx"]
RP["Register Page<br/>src/app/register/page.tsx"]
PP["Products Page<br/>src/app/products/page.tsx"]
POS["POS Page<br/>src/app/pos/page.tsx"]
end
subgraph "Shared"
API["API Client<br/>src/lib/api.ts"]
CSS["Global Styles<br/>src/app/globals.css"]
end
L --> P
L --> LP
L --> RP
L --> PP
L --> POS
LP --> API
RP --> API
PP --> API
POS --> API
L --> CSS
```

**Diagram sources**
- [layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)
- [page.tsx:1-6](file://cms/src/app/page.tsx#L1-L6)
- [login/page.tsx:1-106](file://cms/src/app/login/page.tsx#L1-L106)
- [register/page.tsx:1-134](file://cms/src/app/register/page.tsx#L1-L134)
- [products/page.tsx:1-477](file://cms/src/app/products/page.tsx#L1-L477)
- [pos/page.tsx:1-222](file://cms/src/app/pos/page.tsx#L1-L222)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)

**Section sources**
- [layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)
- [page.tsx:1-6](file://cms/src/app/page.tsx#L1-L6)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)
- [package.json:1-32](file://cms/package.json#L1-L32)
- [README.md:1-37](file://cms/README.md#L1-L37)

## Core Components
- Root layout: Provides global metadata, font setup, and base body styling. It wraps all pages and applies Tailwind classes for full-height layout and antialiasing.
- Home redirect: The root page redirects users to the products page.
- Login page: Handles email/password validation using Zod, submits credentials to the backend, stores tokens and user info in localStorage, and navigates to the dashboard.
- Register page: Validates store registration form fields, posts to the backend, and redirects to login upon success.
- Products page: Implements CRUD operations for products, including search, pagination, modal forms, and delete confirmation.
- POS page: Implements product search, cart management, and checkout with payment methods.

Key implementation references:
- Root layout and fonts: [layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)
- Home redirect: [page.tsx:1-6](file://cms/src/app/page.tsx#L1-L6)
- Login flow: [login/page.tsx:1-106](file://cms/src/app/login/page.tsx#L1-L106)
- Register flow: [register/page.tsx:1-134](file://cms/src/app/register/page.tsx#L1-L134)
- Products CRUD: [products/page.tsx:1-477](file://cms/src/app/products/page.tsx#L1-L477)
- POS workflow: [pos/page.tsx:1-222](file://cms/src/app/pos/page.tsx#L1-L222)
- API client: [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- Global styles: [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)

**Section sources**
- [layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)
- [page.tsx:1-6](file://cms/src/app/page.tsx#L1-L6)
- [login/page.tsx:1-106](file://cms/src/app/login/page.tsx#L1-L106)
- [register/page.tsx:1-134](file://cms/src/app/register/page.tsx#L1-L134)
- [products/page.tsx:1-477](file://cms/src/app/products/page.tsx#L1-L477)
- [pos/page.tsx:1-222](file://cms/src/app/pos/page.tsx#L1-L222)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)

## Architecture Overview
The frontend follows a client-side rendered pattern for interactive pages. Authentication is handled by posting credentials to the backend and storing tokens in localStorage. The API client injects the Authorization header on subsequent requests. Pages manage their own state and communicate with the backend through the centralized axios instance.

```mermaid
sequenceDiagram
participant User as "User"
participant LoginPage as "Login Page"
participant API as "API Client"
participant Backend as "Backend API"
User->>LoginPage : Enter email/password
LoginPage->>API : POST /auth/login
API->>Backend : Request with JSON payload
Backend-->>API : { access_token, user }
API-->>LoginPage : Response
LoginPage->>LoginPage : Save token & user to localStorage
LoginPage->>User : Navigate to /dashboard
```

**Diagram sources**
- [login/page.tsx:31-48](file://cms/src/app/login/page.tsx#L31-L48)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

## Detailed Component Analysis

### Root Layout and Global Styling
- Sets up Google Fonts (Geist Sans and Mono) and exposes CSS variables for theme colors.
- Applies Tailwind utility classes for full-height layout and antialiased text.
- Defines global CSS variables and dark mode preferences.

Implementation references:
- Font setup and metadata: [layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)
- Theme variables and dark mode: [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)

**Section sources**
- [layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)

### Home Redirect
- The root page redirects to the products page to streamline initial navigation.

Implementation reference:
- Redirect logic: [page.tsx:1-6](file://cms/src/app/page.tsx#L1-L6)

**Section sources**
- [page.tsx:1-6](file://cms/src/app/page.tsx#L1-L6)

### Authentication Flow
- Validation: Uses Zod schema to validate email and password.
- Submission: Posts to /auth/login, stores access_token and user object in localStorage.
- Navigation: Redirects to /dashboard after successful login.
- Error handling: Displays server-provided messages or generic errors.

```mermaid
flowchart TD
Start(["Submit Login"]) --> Validate["Validate Email & Password"]
Validate --> Valid{"Valid?"}
Valid --> |No| ShowError["Show Validation Errors"]
Valid --> |Yes| PostAuth["POST /auth/login"]
PostAuth --> Success{"Success?"}
Success --> |Yes| StoreToken["Save token & user to localStorage"]
StoreToken --> Navigate["Navigate to /dashboard"]
Success --> |No| HandleError["Display error message"]
Navigate --> End(["Done"])
HandleError --> End
ShowError --> End
```

**Diagram sources**
- [login/page.tsx:11-48](file://cms/src/app/login/page.tsx#L11-L48)

**Section sources**
- [login/page.tsx:1-106](file://cms/src/app/login/page.tsx#L1-L106)

### Registration Flow
- Validation: Uses Zod schema to validate store name, representative name, email, phone, and password.
- Submission: Posts to /stores/register.
- Navigation: Redirects to /login with a registered flag upon success.
- Error handling: Shows server-provided messages or generic errors.

Implementation reference:
- Registration logic: [register/page.tsx:11-49](file://cms/src/app/register/page.tsx#L11-L49)

**Section sources**
- [register/page.tsx:1-134](file://cms/src/app/register/page.tsx#L1-L134)

### Products Management
- Data fetching: Retrieves paginated products and categories from the backend.
- Search and pagination: Supports search by name/SKU and page navigation.
- Create/Edit: Modal form validates required fields and posts or patches product data.
- Delete: Confirmation dialog triggers soft delete via API.
- Loading states: Spinner shown during fetches; empty states displayed when no data.

```mermaid
flowchart TD
Load(["Mount Products Page"]) --> FetchProducts["GET /products?page&limit&search"]
FetchProducts --> FetchCategories["GET /categories"]
FetchCategories --> RenderTable["Render Product Table"]
RenderTable --> Actions{"User Action"}
Actions --> |Create| OpenCreate["Open Create Modal"]
Actions --> |Edit| OpenEdit["Open Edit Modal"]
Actions --> |Delete| ConfirmDelete["Confirm Delete"]
OpenCreate --> SaveNew["POST /products"]
OpenEdit --> SaveUpdate["PATCH /products/:id"]
ConfirmDelete --> DoDelete["DELETE /products/:id"]
SaveNew --> Refresh["Refresh Products"]
SaveUpdate --> Refresh
DoDelete --> Refresh
Refresh --> RenderTable
```

**Diagram sources**
- [products/page.tsx:51-149](file://cms/src/app/products/page.tsx#L51-L149)

**Section sources**
- [products/page.tsx:1-477](file://cms/src/app/products/page.tsx#L1-L477)

### Point of Sale (POS)
- Product search: Queries products by name, SKU, or barcode.
- Cart management: Adds items, updates quantities, removes items, calculates totals.
- Checkout: Retrieves branch ID from current store, posts order checkout with payment method, handles success and error states.

```mermaid
sequenceDiagram
participant User as "User"
participant POS as "POS Page"
participant API as "API Client"
participant Backend as "Backend API"
User->>POS : Search products
POS->>API : GET /products?search
API-->>POS : Product list
User->>POS : Add to cart
POS->>POS : Update cart state
User->>POS : Choose payment method
POS->>API : GET /stores/me
API-->>POS : Branch info
POS->>API : POST /orders/checkout
API-->>POS : Order result
POS->>User : Show success or error
```

**Diagram sources**
- [pos/page.tsx:31-108](file://cms/src/app/pos/page.tsx#L31-L108)

**Section sources**
- [pos/page.tsx:1-222](file://cms/src/app/pos/page.tsx#L1-L222)

### API Client Configuration
- Base URL: Configured via environment variable or fallback to localhost.
- Interceptors: Automatically attaches Bearer token from localStorage to Authorization header.
- Usage: All pages import the shared axios instance for consistent request handling.

Implementation reference:
- Axios instance and interceptor: [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

**Section sources**
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

## Dependency Analysis
The CMS depends on React hooks for state management, react-hook-form for form handling, zod for schema validation, lucide-react for icons, and axios for HTTP requests. Tailwind CSS provides styling utilities.

```mermaid
graph LR
A["React Hooks"] --> B["Components"]
C["react-hook-form"] --> B
D["zod"] --> B
E["lucide-react"] --> B
F["axios"] --> G["API Client"]
H["Tailwind CSS"] --> I["Styles"]
B --> J["Pages"]
G --> J
I --> J
```

**Diagram sources**
- [package.json:11-20](file://cms/package.json#L11-L20)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)

**Section sources**
- [package.json:1-32](file://cms/package.json#L1-L32)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)

## Performance Considerations
- Client-side rendering: Interactive pages use 'use client' directives to enable hooks and local state.
- Form validation: Zod schemas provide fast, declarative validation without extra round-trips.
- Pagination: Products page limits data per page to reduce payload size.
- Loading states: Spinners and disabled buttons prevent redundant actions during network calls.
- Styling: Tailwind utilities minimize custom CSS overhead and leverage utility-first approach.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Authentication failures: Check backend response messages and ensure token is stored correctly in localStorage. Verify that the Authorization header is attached by the API interceptor.
- Network errors: Inspect axios error responses and confirm baseURL configuration matches your backend deployment.
- Form validation: Ensure Zod schemas match expected input types and constraints.
- Empty states: If tables show no data, verify API endpoints return expected structures and pagination parameters.

**Section sources**
- [login/page.tsx:31-48](file://cms/src/app/login/page.tsx#L31-L48)
- [register/page.tsx:34-49](file://cms/src/app/register/page.tsx#L34-L49)
- [products/page.tsx:51-149](file://cms/src/app/products/page.tsx#L51-L149)
- [pos/page.tsx:31-108](file://cms/src/app/pos/page.tsx#L31-L108)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

## Conclusion
The CMS Web Application leverages Next.js App Router for clear routing, client-side components for interactivity, and a centralized API client for consistent request handling. Authentication integrates with the backend via token storage and header injection. Admin features like product management and POS workflows demonstrate robust state management, validation, and error handling. Responsive design and accessibility are supported through Tailwind utilities and semantic HTML patterns. Extensibility is straightforward: add new routes under src/app, implement client components with shared API client, and follow existing patterns for validation, loading, and error handling.

[No sources needed since this section summarizes without analyzing specific files]