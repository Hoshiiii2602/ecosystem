# Application Structure & Layout

<cite>
**Referenced Files in This Document**
- [layout.tsx](file://cms/src/app/layout.tsx)
- [globals.css](file://cms/src/app/globals.css)
- [page.tsx](file://cms/src/app/page.tsx)
- [products/page.tsx](file://cms/src/app/products/page.tsx)
- [login/page.tsx](file://cms/src/app/login/page.tsx)
- [register/page.tsx](file://cms/src/app/register/page.tsx)
- [pos/page.tsx](file://cms/src/app/pos/page.tsx)
- [api.ts](file://cms/src/lib/api.ts)
- [package.json](file://cms/package.json)
- [next.config.ts](file://cms/next.config.ts)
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
This document explains the CMS application’s structure and layout system built with Next.js App Router. It covers root layout configuration, Geist fonts integration, global CSS setup, page organization patterns, metadata configuration, HTML structure optimization, font loading strategies, CSS custom properties, responsive design foundations, layout composition patterns, component hierarchy, and performance optimizations for server-side rendering. It also provides guidelines for extending the layout system and maintaining consistent UI patterns across pages.

## Project Structure
The CMS is a Next.js App Router project under the cms directory. The key layout and styling are centralized at the app level, while feature pages live in their own route folders.

```mermaid
graph TB
A["cms/src/app/layout.tsx"] --> B["cms/src/app/globals.css"]
A --> C["cms/src/app/page.tsx"]
A --> D["cms/src/app/products/page.tsx"]
A --> E["cms/src/app/login/page.tsx"]
A --> F["cms/src/app/register/page.tsx"]
A --> G["cms/src/app/pos/page.tsx"]
D --> H["cms/src/lib/api.ts"]
E --> H
F --> H
G --> H
I["cms/next.config.ts"] --> A
J["cms/package.json"] --> A
```

**Diagram sources**
- [layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)
- [page.tsx:1-6](file://cms/src/app/page.tsx#L1-L6)
- [products/page.tsx:1-477](file://cms/src/app/products/page.tsx#L1-L477)
- [login/page.tsx:1-106](file://cms/src/app/login/page.tsx#L1-L106)
- [register/page.tsx:1-134](file://cms/src/app/register/page.tsx#L1-L134)
- [pos/page.tsx:1-222](file://cms/src/app/pos/page.tsx#L1-L222)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [next.config.ts:1-18](file://cms/next.config.ts#L1-L18)
- [package.json:1-32](file://cms/package.json#L1-L32)

**Section sources**
- [layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)
- [page.tsx:1-6](file://cms/src/app/page.tsx#L1-L6)
- [products/page.tsx:1-477](file://cms/src/app/products/page.tsx#L1-L477)
- [login/page.tsx:1-106](file://cms/src/app/login/page.tsx#L1-L106)
- [register/page.tsx:1-134](file://cms/src/app/register/page.tsx#L1-L134)
- [pos/page.tsx:1-222](file://cms/src/app/pos/page.tsx#L1-L222)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [next.config.ts:1-18](file://cms/next.config.ts#L1-L18)
- [package.json:1-32](file://cms/package.json#L1-L32)

## Core Components
- Root layout defines the HTML shell, language, font variables, and base body classes. It also exports metadata for SEO and branding.
- Global CSS imports Tailwind, declares CSS custom properties for background and foreground colors, maps them to Tailwind theme tokens, and sets up dark mode via prefers-color-scheme.
- Pages implement feature-specific UIs using client components where interactivity is required.

Key responsibilities:
- layout.tsx: HTML root, font variable injection, metadata, base body layout.
- globals.css: Tailwind import, CSS variables, theme mapping, dark mode, base typography.
- page.tsx: Root redirect to products.
- products/page.tsx: Product listing, search, pagination, create/edit modal, delete confirmation.
- login/page.tsx: Login form with validation and navigation.
- register/page.tsx: Store registration form with validation and navigation.
- pos/page.tsx: Point-of-sale grid, cart management, checkout flow.

**Section sources**
- [layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)
- [page.tsx:1-6](file://cms/src/app/page.tsx#L1-L6)
- [products/page.tsx:1-477](file://cms/src/app/products/page.tsx#L1-L477)
- [login/page.tsx:1-106](file://cms/src/app/login/page.tsx#L1-L106)
- [register/page.tsx:1-134](file://cms/src/app/register/page.tsx#L1-L134)
- [pos/page.tsx:1-222](file://cms/src/app/pos/page.tsx#L1-L222)

## Architecture Overview
The CMS uses Next.js App Router with a single root layout that applies shared HTML attributes and font variables. Each route folder contains its own page component. Client-only features use 'use client' directives. Styling is centralized through Tailwind with CSS custom properties and theme mapping. API calls are routed through a shared axios instance that injects auth headers.

```mermaid
graph TB
subgraph "App Router"
L["Root Layout<br/>layout.tsx"]
P["Home Redirect<br/>page.tsx"]
PR["Products Page<br/>products/page.tsx"]
LG["Login Page<br/>login/page.tsx"]
RG["Register Page<br/>register/page.tsx"]
POS["POS Page<br/>pos/page.tsx"]
end
subgraph "Styling"
GC["Global CSS<br/>globals.css"]
end
subgraph "API Layer"
API["Axios Instance<br/>lib/api.ts"]
end
L --> GC
L --> P
L --> PR
L --> LG
L --> RG
L --> POS
PR --> API
LG --> API
RG --> API
POS --> API
```

**Diagram sources**
- [layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)
- [page.tsx:1-6](file://cms/src/app/page.tsx#L1-L6)
- [products/page.tsx:1-477](file://cms/src/app/products/page.tsx#L1-L477)
- [login/page.tsx:1-106](file://cms/src/app/login/page.tsx#L1-L106)
- [register/page.tsx:1-134](file://cms/src/app/register/page.tsx#L1-L134)
- [pos/page.tsx:1-222](file://cms/src/app/pos/page.tsx#L1-L222)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

## Detailed Component Analysis

### Root Layout and Metadata
- The root layout configures the html element with lang and className that includes font variables and utility classes for full-height layout and antialiasing.
- It imports global styles and defines metadata (title and description).
- Geist Sans and Mono fonts are loaded from next/font/google and exposed as CSS variables for Tailwind theme mapping.

```mermaid
flowchart TD
Start(["Render Root Layout"]) --> ImportFonts["Import Geist Fonts<br/>create CSS variables"]
ImportFonts --> SetHTML["Set html lang and className<br/>with font variables"]
SetHTML --> ApplyBody["Apply body min-h-full flex-col"]
ApplyBody --> RenderChildren["Render children (pages)"]
RenderChildren --> End(["Complete"])
```

**Diagram sources**
- [layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)

**Section sources**
- [layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)

### Global CSS and Theme Mapping
- Tailwind is imported via @import "tailwindcss".
- CSS custom properties define background and foreground colors.
- @theme inline maps these variables to Tailwind color tokens and font families.
- Dark mode is handled by media query overriding variables.
- Body uses the CSS variables for background and text color, with a fallback font stack.

```mermaid
flowchart TD
A["@import tailwindcss"] --> B[":root variables<br/>--background, --foreground"]
B --> C["@theme inline<br/>map to --color-* and --font-*"]
C --> D["@media (prefers-color-scheme: dark)<br/>override variables"]
D --> E["body uses variables<br/>and font-family fallback"]
```

**Diagram sources**
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)

**Section sources**
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)

### Home Page Redirect
- The root page redirects to /products using Next navigation redirect.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Page as "Home Page<br/>page.tsx"
Browser->>Page : Navigate to "/"
Page->>Page : Call redirect('/products')
Page-->>Browser : Redirect to "/products"
```

**Diagram sources**
- [page.tsx:1-6](file://cms/src/app/page.tsx#L1-L6)

**Section sources**
- [page.tsx:1-6](file://cms/src/app/page.tsx#L1-L6)

### Products Page
- Implements product listing with search, pagination, create/edit modal, and delete confirmation.
- Uses client state for UI interactions and fetches data via the shared api instance.
- Displays loading states, empty states, and error handling paths.

```mermaid
flowchart TD
S(["Mount Products Page"]) --> FetchList["Fetch products list<br/>with page and search params"]
FetchList --> RenderTable["Render table rows<br/>or loading/empty states"]
RenderTable --> UserAction{"User Action?"}
UserAction --> |Search| UpdateSearch["Update search and reset page"]
UpdateSearch --> FetchList
UserAction --> |Create/Edit| OpenModal["Open modal with form"]
OpenModal --> Save["Validate and save via API"]
Save --> RefreshList["Refresh product list"]
UserAction --> |Delete| ConfirmDelete["Show confirm dialog"]
ConfirmDelete --> DeleteItem["Delete item via API"]
DeleteItem --> RefreshList
RefreshList --> RenderTable
```

**Diagram sources**
- [products/page.tsx:1-477](file://cms/src/app/products/page.tsx#L1-L477)

**Section sources**
- [products/page.tsx:1-477](file://cms/src/app/products/page.tsx#L1-L477)

### Login Page
- Validates email and password using Zod schema.
- Submits credentials to the backend via api.post.
- Stores token and user info in localStorage and navigates to dashboard.

```mermaid
sequenceDiagram
participant User as "User"
participant Form as "Login Form<br/>login/page.tsx"
participant API as "Axios Instance<br/>lib/api.ts"
participant Router as "Next Navigation"
User->>Form : Submit credentials
Form->>Form : Validate with Zod
Form->>API : POST /auth/login
API-->>Form : Response { access_token, user }
Form->>Form : Save token and user to localStorage
Form->>Router : Push to /dashboard
```

**Diagram sources**
- [login/page.tsx:1-106](file://cms/src/app/login/page.tsx#L1-L106)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

**Section sources**
- [login/page.tsx:1-106](file://cms/src/app/login/page.tsx#L1-L106)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

### Register Page
- Validates store registration fields using Zod schema.
- Submits to backend and navigates to login with a registered flag.

```mermaid
sequenceDiagram
participant User as "User"
participant Form as "Register Form<br/>register/page.tsx"
participant API as "Axios Instance<br/>lib/api.ts"
participant Router as "Next Navigation"
User->>Form : Submit registration data
Form->>Form : Validate with Zod
Form->>API : POST /stores/register
API-->>Form : Success
Form->>Router : Push to /login?registered=true
```

**Diagram sources**
- [register/page.tsx:1-134](file://cms/src/app/register/page.tsx#L1-L134)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

**Section sources**
- [register/page.tsx:1-134](file://cms/src/app/register/page.tsx#L1-L134)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

### POS Page
- Displays product grid with search, manages cart state, and supports checkout via cash or transfer.
- Retrieves branch information before checkout and posts order data.

```mermaid
sequenceDiagram
participant User as "User"
participant POS as "POS Page<br/>pos/page.tsx"
participant API as "Axios Instance<br/>lib/api.ts"
User->>POS : Search products
POS->>API : GET /products?search=...
API-->>POS : Product list
User->>POS : Add items to cart
POS->>POS : Update cart state
User->>POS : Checkout (CASH or TRANSFER)
POS->>API : GET /stores/me
API-->>POS : Branch id
POS->>API : POST /orders/checkout
API-->>POS : Success
POS->>POS : Clear cart and show success
```

**Diagram sources**
- [pos/page.tsx:1-222](file://cms/src/app/pos/page.tsx#L1-L222)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

**Section sources**
- [pos/page.tsx:1-222](file://cms/src/app/pos/page.tsx#L1-L222)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

## Dependency Analysis
- The root layout depends on next/font/google and global CSS.
- Pages depend on React hooks, Next navigation, and the shared axios instance.
- The axios instance reads environment variables and attaches Authorization headers when available.

```mermaid
graph LR
L["layout.tsx"] --> F["Geist Fonts"]
L --> G["globals.css"]
P["products/page.tsx"] --> A["lib/api.ts"]
LG["login/page.tsx"] --> A
RG["register/page.tsx"] --> A
POS["pos/page.tsx"] --> A
A --> ENV["process.env.NEXT_PUBLIC_API_URL"]
```

**Diagram sources**
- [layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)
- [products/page.tsx:1-477](file://cms/src/app/products/page.tsx#L1-L477)
- [login/page.tsx:1-106](file://cms/src/app/login/page.tsx#L1-L106)
- [register/page.tsx:1-134](file://cms/src/app/register/page.tsx#L1-L134)
- [pos/page.tsx:1-222](file://cms/src/app/pos/page.tsx#L1-L222)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

**Section sources**
- [layout.tsx:1-30](file://cms/src/app/layout.tsx#L1-L30)
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)
- [products/page.tsx:1-477](file://cms/src/app/products/page.tsx#L1-L477)
- [login/page.tsx:1-106](file://cms/src/app/login/page.tsx#L1-L106)
- [register/page.tsx:1-134](file://cms/src/app/register/page.tsx#L1-L134)
- [pos/page.tsx:1-222](file://cms/src/app/pos/page.tsx#L1-L222)
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)

## Performance Considerations
- Server-side rendering: The root layout and static metadata are rendered on the server. Pages that require interactivity use 'use client', which shifts rendering to the client.
- Font loading: Using next/font/google with CSS variables avoids layout shift and reduces FOIT/FOUT.
- CSS strategy: Tailwind via @import and @theme inline ensures minimal CSS and fast theme resolution.
- Build optimizations: next.config.ts enables cacheComponents and partialPrefetching; Turbopack rules configure CSS loader for faster development builds.
- Network requests: Shared axios instance centralizes interceptors; consider adding retry logic and request cancellation for large lists.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Authentication header missing: Ensure localStorage contains a valid token; the axios interceptor adds Authorization only when the token exists.
- API URL misconfiguration: Verify NEXT_PUBLIC_API_URL environment variable points to the correct backend host.
- Validation errors: Zod schemas enforce field constraints; check formState.errors for messages.
- Dark mode not applying: Ensure prefers-color-scheme media query is active and CSS variables are overridden correctly.

**Section sources**
- [api.ts:1-16](file://cms/src/lib/api.ts#L1-L16)
- [login/page.tsx:1-106](file://cms/src/app/login/page.tsx#L1-L106)
- [register/page.tsx:1-134](file://cms/src/app/register/page.tsx#L1-L134)
- [globals.css:1-27](file://cms/src/app/globals.css#L1-L27)

## Conclusion
The CMS leverages Next.js App Router with a clean root layout, robust global styling via Tailwind and CSS variables, and clear page-level organization. Font integration is optimized with next/font/google, and build-time optimizations are enabled in next.config.ts. For consistency and scalability, extend the root layout for shared chrome, centralize API calls via the axios instance, and maintain uniform UI patterns across pages using Tailwind utilities and CSS variables.

[No sources needed since this section summarizes without analyzing specific files]