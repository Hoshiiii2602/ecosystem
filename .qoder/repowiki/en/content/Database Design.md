# Database Design

<cite>
**Referenced Files in This Document**
- [schema.prisma](file://backend/prisma/schema.prisma)
- [DATABASE_DESIGN.md](file://DATABASE_DESIGN.md)
- [20261117141416_init/migration.sql](file://backend/prisma/migrations/20261117141416_init/migration.sql)
- [20261117141910_add_customers_suppliers_orders/migration.sql](file://backend/prisma/migrations/20261117141910_add_customers_suppliers_orders/migration.sql)
- [20261117142205_update_order_schema_v2/migration.sql](file://backend/prisma/migrations/20261117142205_update_order_schema_v2/migration.sql)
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
This document provides comprehensive data model documentation for the ECOSYSTEM database schema implemented with Prisma and PostgreSQL. It covers entity relationships, primary and foreign keys, indexes, constraints, multi-tenancy via store_id, validation rules, business constraints, referential integrity, soft delete patterns, audit trail fields, security considerations, access control patterns, performance optimization through indexing, and migration strategy including versioning, rollback procedures, and seeding approaches.

## Project Structure
The database schema is defined in a single Prisma schema file and evolved through a series of migrations under backend/prisma/migrations. The high-level structure includes:
- Core entities: Store, User, Role, Permission, UserRole, RolePermission
- Catalog: Product, ProductVariant, Category
- Inventory: Branch, Inventory, InventoryTransaction
- Sales: Customer, Order, OrderItem, Payment
- Supply Chain: Supplier, PurchaseOrder, PurchaseOrderItem

```mermaid
graph TB
subgraph "Tenant Context"
Store["Store"]
end
subgraph "Access Control"
User["User"]
Role["Role"]
Permission["Permission"]
UserRole["UserRole"]
RolePermission["RolePermission"]
end
subgraph "Catalog"
Product["Product"]
ProductVariant["ProductVariant"]
Category["Category"]
end
subgraph "Inventory"
Branch["Branch"]
Inventory["Inventory"]
InventoryTransaction["InventoryTransaction"]
end
subgraph "Sales"
Customer["Customer"]
Order["Order"]
OrderItem["OrderItem"]
Payment["Payment"]
end
subgraph "Supply Chain"
Supplier["Supplier"]
PurchaseOrder["PurchaseOrder"]
PurchaseOrderItem["PurchaseOrderItem"]
end
Store --> User
Store --> Role
Store --> Product
Store --> Category
Store --> Branch
Store --> Customer
Store --> Supplier
Store --> Order
Store --> PurchaseOrder
User --> UserRole
Role --> UserRole
Role --> RolePermission
Permission --> RolePermission
Product --> ProductVariant
Product --> Category
Product --> Inventory
Product --> OrderItem
Product --> PurchaseOrderItem
Branch --> Inventory
Customer --> Order
Order --> OrderItem
Order --> Payment
Supplier --> PurchaseOrder
PurchaseOrder --> PurchaseOrderItem
```

**Diagram sources**
- [schema.prisma:11-320](file://backend/prisma/schema.prisma#L11-L320)

**Section sources**
- [schema.prisma:1-320](file://backend/prisma/schema.prisma#L1-L320)
- [DATABASE_DESIGN.md:1-37](file://DATABASE_DESIGN.md#L1-L37)

## Core Components
This section summarizes key entities, their primary keys, important attributes, and relationships.

- Store
  - Primary key: id (UUID)
  - Attributes: name, domain (unique), address, phone, email, timestamps, deletedAt
  - Relationships: users, roles, branches, products, categories, customers, suppliers, orders, purchaseOrders

- User
  - Primary key: id (UUID)
  - Attributes: email (unique), password, fullName, phone, avatar, isActive, refreshToken, storeId, timestamps, deletedAt
  - Relationships: store (FK), roles (via UserRole)

- Role
  - Primary key: id (UUID)
  - Attributes: name, description, storeId, timestamps
  - Unique constraint: (name, storeId)
  - Relationships: store (FK), permissions (via RolePermission), users (via UserRole)

- Permission
  - Primary key: id (UUID)
  - Attributes: name (unique), description, module, timestamps

- UserRole (junction)
  - Composite primary key: (userId, roleId)
  - Relationships: user (FK), role (FK)

- RolePermission (junction)
  - Composite primary key: (roleId, permissionId)
  - Relationships: role (FK), permission (FK)

- Product
  - Primary key: id (UUID)
  - Attributes: name, sku (unique), barcode, description, costPrice, salePrice, categoryId, brand, unit, isActive, images (JSON), storeId, timestamps, deletedAt
  - Indexes: storeId, sku
  - Relationships: store (FK), category (FK), variants, inventories, orderItems, purchaseOrderItems

- ProductVariant
  - Primary key: id (UUID)
  - Attributes: productId, sku (unique), name, price, attributes (JSON), images (JSON), timestamps
  - Index: productId
  - Relationships: product (FK)

- Category
  - Primary key: id (UUID)
  - Attributes: name, parentId, storeId, timestamps
  - Unique constraint: (name, storeId)
  - Relationships: store (FK), parent (self-referencing), children (self-referencing), products

- Branch
  - Primary key: id (UUID)
  - Attributes: name, address, phone, storeId, isMain, timestamps
  - Relationships: store (FK), inventories

- Inventory
  - Primary key: id (UUID)
  - Attributes: productId, branchId, quantity, minStock, maxStock, timestamps
  - Unique constraint: (productId, branchId)
  - Relationships: product (FK), branch (FK), transactions

- InventoryTransaction
  - Primary key: id (UUID)
  - Attributes: inventoryId, type (enum), quantity, note, referenceId, createdAt
  - Relationships: inventory (FK)

- Customer
  - Primary key: id (UUID)
  - Attributes: name, phone, email, address, storeId, timestamps, deletedAt
  - Unique constraint: (phone, storeId)
  - Relationships: store (FK), orders

- Supplier
  - Primary key: id (UUID)
  - Attributes: name, phone, email, address, storeId, timestamps, deletedAt
  - Unique constraint: (phone, storeId)
  - Relationships: store (FK), purchaseOrders

- Order
  - Primary key: id (UUID)
  - Attributes: code (unique), storeId, branchId, customerId (nullable), userId, totalAmount, discount, tax, finalAmount, status, note, timestamps
  - Relationships: store (FK), customer (FK), items, payments

- OrderItem
  - Primary key: id (UUID)
  - Attributes: orderId, productId, variantId (nullable), quantity, price, costPrice, discount, total
  - Relationships: order (FK), product (FK)

- Payment
  - Primary key: id (UUID)
  - Attributes: orderId, amount, method, reference, createdAt
  - Relationships: order (FK)

- PurchaseOrder
  - Primary key: id (UUID)
  - Attributes: code (unique), storeId, branchId, supplierId (nullable), totalAmount, status, timestamps
  - Relationships: store (FK), supplier (FK), items

- PurchaseOrderItem
  - Primary key: id (UUID)
  - Attributes: purchaseOrderId, productId, variantId (nullable), quantity, price, total
  - Relationships: purchaseOrder (FK), product (FK)

**Section sources**
- [schema.prisma:11-320](file://backend/prisma/schema.prisma#L11-L320)
- [20261117141416_init/migration.sql:1-224](file://backend/prisma/migrations/20261117141416_init/migration.sql#L1-L224)
- [20261117141910_add_customers_suppliers_orders/migration.sql:1-88](file://backend/prisma/migrations/20261117141910_add_customers_suppliers_orders/migration.sql#L1-L88)
- [20261117142205_update_order_schema_v2/migration.sql:1-74](file://backend/prisma/migrations/20261117142205_update_order_schema_v2/migration.sql#L1-L74)

## Architecture Overview
The system uses a tenant-per-store architecture where every business record belongs to a Store via store_id. Access control is RBAC-based using Role, Permission, and junction tables. Sales and supply chain flows are modeled with Orders and PurchaseOrders, each with line items and associated payments or receipts. Inventory is tracked per branch with transactional history.

```mermaid
erDiagram
STORE {
uuid id PK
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
uuid id PK
string email UK
string password
string fullName
string phone
string avatar
boolean isActive
string refreshToken
uuid storeId FK
datetime createdAt
datetime updatedAt
datetime deletedAt
}
ROLE {
uuid id PK
string name
string description
uuid storeId FK
datetime createdAt
datetime updatedAt
}
PERMISSION {
uuid id PK
string name UK
string description
string module
datetime createdAt
datetime updatedAt
}
USER_ROLE {
uuid userId PK
uuid roleId PK
datetime createdAt
}
ROLE_PERMISSION {
uuid roleId PK
uuid permissionId PK
datetime createdAt
}
PRODUCT {
uuid id PK
string name
string sku UK
string barcode
text description
decimal costPrice
decimal salePrice
uuid categoryId FK
string brand
string unit
boolean isActive
json images
uuid storeId FK
datetime createdAt
datetime updatedAt
datetime deletedAt
}
PRODUCT_VARIANT {
uuid id PK
uuid productId FK
string sku UK
string name
decimal price
json attributes
json images
datetime createdAt
datetime updatedAt
}
CATEGORY {
uuid id PK
string name
uuid parentId FK
uuid storeId FK
datetime createdAt
datetime updatedAt
}
BRANCH {
uuid id PK
string name
string address
string phone
uuid storeId FK
boolean isMain
datetime createdAt
datetime updatedAt
}
INVENTORY {
uuid id PK
uuid productId FK
uuid branchId FK
int quantity
int minStock
int maxStock
datetime createdAt
datetime updatedAt
}
INVENTORY_TRANSACTION {
uuid id PK
uuid inventoryId FK
enum type
int quantity
string note
string referenceId
datetime createdAt
}
CUSTOMER {
uuid id PK
string name
string phone
string email
string address
uuid storeId FK
datetime createdAt
datetime updatedAt
datetime deletedAt
}
SUPPLIER {
uuid id PK
string name
string phone
string email
string address
uuid storeId FK
datetime createdAt
datetime updatedAt
datetime deletedAt
}
ORDER {
uuid id PK
string code UK
uuid storeId FK
uuid branchId FK
uuid customerId FK
uuid userId FK
decimal totalAmount
decimal discount
decimal tax
decimal finalAmount
string status
string note
datetime createdAt
datetime updatedAt
}
ORDER_ITEM {
uuid id PK
uuid orderId FK
uuid productId FK
uuid variantId FK
int quantity
decimal price
decimal costPrice
decimal discount
decimal total
}
PAYMENT {
uuid id PK
uuid orderId FK
decimal amount
string method
string reference
datetime createdAt
}
PURCHASE_ORDER {
uuid id PK
string code UK
uuid storeId FK
uuid branchId FK
uuid supplierId FK
decimal totalAmount
string status
datetime createdAt
datetime updatedAt
}
PURCHASE_ORDER_ITEM {
uuid id PK
uuid purchaseOrderId FK
uuid productId FK
uuid variantId FK
int quantity
decimal price
decimal total
}
STORE ||--o{ USER : "has many"
STORE ||--o{ ROLE : "has many"
STORE ||--o{ PRODUCT : "has many"
STORE ||--o{ CATEGORY : "has many"
STORE ||--o{ BRANCH : "has many"
STORE ||--o{ CUSTOMER : "has many"
STORE ||--o{ SUPPLIER : "has many"
STORE ||--o{ ORDER : "has many"
STORE ||--o{ PURCHASE_ORDER : "has many"
USER ||--o{ USER_ROLE : "joins"
ROLE ||--o{ USER_ROLE : "joins"
ROLE ||--o{ ROLE_PERMISSION : "joins"
PERMISSION ||--o{ ROLE_PERMISSION : "joins"
PRODUCT ||--o{ PRODUCT_VARIANT : "has many"
CATEGORY ||--o{ PRODUCT : "has many"
CATEGORY ||--o| CATEGORY : "parent-child"
PRODUCT ||--o{ INVENTORY : "has many"
BRANCH ||--o{ INVENTORY : "has many"
INVENTORY ||--o{ INVENTORY_TRANSACTION : "has many"
CUSTOMER ||--o{ ORDER : "has many"
ORDER ||--o{ ORDER_ITEM : "has many"
ORDER ||--o{ PAYMENT : "has many"
SUPPLIER ||--o{ PURCHASE_ORDER : "has many"
PURCHASE_ORDER ||--o{ PURCHASE_ORDER_ITEM : "has many"
PRODUCT ||--o{ ORDER_ITEM : "referenced by"
PRODUCT ||--o{ PURCHASE_ORDER_ITEM : "referenced by"
```

**Diagram sources**
- [schema.prisma:11-320](file://backend/prisma/schema.prisma#L11-L320)

## Detailed Component Analysis

### Multi-Tenancy and Data Isolation
- Every business table includes store_id as a foreign key to Store.id.
- Unique constraints on (name, storeId) for Role and Category ensure names are unique within a store context.
- Unique constraints on (phone, storeId) for Customer and Supplier ensure contact uniqueness per store.
- Indexes on store_id columns (e.g., Product.storeId) support efficient filtering by tenant.

```mermaid
flowchart TD
Start(["Request"]) --> ResolveStore["Resolve store_id from context"]
ResolveStore --> FilterByStore["Apply WHERE store_id = ?"]
FilterByStore --> QueryDB["Execute query with tenant filter"]
QueryDB --> ReturnData["Return tenant-scoped data"]
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

**Section sources**
- [schema.prisma:11-320](file://backend/prisma/schema.prisma#L11-L320)
- [DATABASE_DESIGN.md:29-32](file://DATABASE_DESIGN.md#L29-L32)

### Soft Delete Patterns and Audit Trail
- Soft delete: Store, User, Product, Customer, Supplier include deletedAt timestamp fields.
- Audit trail: Most entities include createdAt and updatedAt; some include additional fields like isActive (User).
- Business logic should treat deletedAt != NULL as soft-deleted records and exclude them from queries unless explicitly requested.

**Section sources**
- [schema.prisma:11-320](file://backend/prisma/schema.prisma#L11-L320)
- [DATABASE_DESIGN.md:33-37](file://DATABASE_DESIGN.md#L33-L37)

### Referential Integrity and Constraints
- Foreign keys enforce referential integrity across all relationships.
- ON DELETE behaviors:
  - RESTRICT: Prevent deletion when referenced (e.g., User, Role, Product, Inventory, Branch, OrderItem, Payment, PurchaseOrderItem).
  - SET NULL: Allow deletion and set referencing field to NULL (e.g., Product.categoryId, Category.parentId, Order.customerId, PurchaseOrder.supplierId).
- Unique constraints:
  - Email uniqueness for User.
  - Domain uniqueness for Store.
  - SKU uniqueness for Product and ProductVariant.
  - Name+storeId uniqueness for Role and Category.
  - Phone+storeId uniqueness for Customer and Supplier.
  - Code uniqueness for Order and PurchaseOrder.

**Section sources**
- [20261117141416_init/migration.sql:150-224](file://backend/prisma/migrations/20261117141416_init/migration.sql#L150-L224)
- [20261117141910_add_customers_suppliers_orders/migration.sql:59-88](file://backend/prisma/migrations/20261117141910_add_customers_suppliers_orders/migration.sql#L59-L88)
- [20261117142205_update_order_schema_v2/migration.sql:60-74](file://backend/prisma/migrations/20261117142205_update_order_schema_v2/migration.sql#L60-L74)

### Data Validation Rules and Business Constraints
- Monetary values use DECIMAL(12,2) for precision (costPrice, salePrice, price, total, etc.).
- Status fields default to COMPLETED for Order and PurchaseOrder.
- Boolean flags:
  - User.isActive defaults to true.
  - Product.isActive defaults to true.
  - Branch.isMain defaults to false.
- Unit defaults to "Cái" for Product.unit.
- JSON fields:
  - Product.images, ProductVariant.attributes/images store arrays or structured data.

**Section sources**
- [schema.prisma:11-320](file://backend/prisma/schema.prisma#L11-L320)

### Security Considerations and Access Control
- RBAC model:
  - Users have Roles via UserRole.
  - Roles have Permissions via RolePermission.
  - Permissions are module-scoped and globally unique by name.
- Access control pattern:
  - Enforce store_id scoping at the application layer for all queries.
  - Use JWT guards and role/permission decorators in controllers to restrict operations.

```mermaid
classDiagram
class User {
+string id
+string email
+string password
+string fullName
+string phone
+string avatar
+boolean isActive
+string refreshToken
+string storeId
+DateTime createdAt
+DateTime updatedAt
+DateTime? deletedAt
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
User --> UserRole : "many-to-many"
Role --> UserRole : "many-to-many"
Role --> RolePermission : "many-to-many"
Permission --> RolePermission : "many-to-many"
```

**Diagram sources**
- [schema.prisma:33-97](file://backend/prisma/schema.prisma#L33-L97)

**Section sources**
- [schema.prisma:33-97](file://backend/prisma/schema.prisma#L33-L97)

### Performance Optimization Through Strategic Indexing
- Explicit indexes:
  - Product.storeId and Product.sku for fast tenant-scoped lookups and SKU searches.
  - ProductVariant.productId for variant queries.
- Implicit indexes:
  - Primary keys and unique constraints automatically create indexes.
- Recommendations:
  - Add indexes on frequently filtered columns such as Order.storeId, Order.branchId, Order.status, and PurchaseOrder.storeId if not present.
  - Consider composite indexes for common query patterns (e.g., (storeId, branchId)).

**Section sources**
- [schema.prisma:99-142](file://backend/prisma/schema.prisma#L99-L142)
- [20261117141416_init/migration.sql:150-182](file://backend/prisma/migrations/20261117141416_init/migration.sql#L150-L182)

### Migration Strategy: Version Control, Rollback, and Seeding
- Version control:
  - Each migration is a timestamped folder containing SQL statements applied sequentially.
  - Example migrations:
    - Initial schema creation and relationships.
    - Adding refresh token to User.
    - Adding product images JSON field.
    - Adding inventory transactions.
    - Adding customers, suppliers, orders, and purchase orders.
    - Updating Order schema v2 with branchId, userId, discount, tax, finalAmount, note, and creating OrderItem, Payment, PurchaseOrderItem.
- Rollback procedures:
  - Maintain reversible migration scripts or keep previous versions to revert changes safely.
  - Test rollbacks in non-production environments before applying to production.
- Data seeding:
  - Seed initial stores, roles, permissions, and sample products/categories.
  - Ensure seed data respects unique constraints and foreign keys.

```mermaid
flowchart TD
Dev["Developer creates migration"] --> GenerateSQL["Generate SQL migration"]
GenerateSQL --> Review["Review migration script"]
Review --> ApplyDev["Apply to dev DB"]
ApplyDev --> Test["Run tests and validations"]
Test --> Approve{"Approved?"}
Approve --> |Yes| ApplyProd["Apply to prod DB"]
Approve --> |No| Revise["Revise migration"]
Revise --> GenerateSQL
ApplyProd --> Monitor["Monitor logs and metrics"]
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

**Section sources**
- [20261117141416_init/migration.sql:1-224](file://backend/prisma/migrations/20261117141416_init/migration.sql#L1-L224)
- [20261117141910_add_customers_suppliers_orders/migration.sql:1-88](file://backend/prisma/migrations/20261117141910_add_customers_suppliers_orders/migration.sql#L1-L88)
- [20261117142205_update_order_schema_v2/migration.sql:1-74](file://backend/prisma/migrations/20261117142205_update_order_schema_v2/migration.sql#L1-L74)

## Dependency Analysis
Key dependency chains:
- Store is the root tenant context; all business entities depend on it via store_id.
- User depends on Store; Role depends on Store; UserRole and RolePermission link users and roles to permissions.
- Product depends on Store and Category; ProductVariant depends on Product.
- Inventory depends on Product and Branch; InventoryTransaction depends on Inventory.
- Order depends on Store, Branch, Customer, and User; OrderItem depends on Order and Product; Payment depends on Order.
- PurchaseOrder depends on Store, Branch, and Supplier; PurchaseOrderItem depends on PurchaseOrder and Product.

```mermaid
graph LR
Store --> User
Store --> Role
Store --> Product
Store --> Category
Store --> Branch
Store --> Customer
Store --> Supplier
Store --> Order
Store --> PurchaseOrder
User --> UserRole
Role --> UserRole
Role --> RolePermission
Permission --> RolePermission
Product --> ProductVariant
Product --> Category
Product --> Inventory
Product --> OrderItem
Product --> PurchaseOrderItem
Branch --> Inventory
Customer --> Order
Order --> OrderItem
Order --> Payment
Supplier --> PurchaseOrder
PurchaseOrder --> PurchaseOrderItem
```

**Diagram sources**
- [schema.prisma:11-320](file://backend/prisma/schema.prisma#L11-L320)

**Section sources**
- [schema.prisma:11-320](file://backend/prisma/schema.prisma#L11-L320)

## Performance Considerations
- Use DECIMAL for monetary fields to avoid floating-point inaccuracies.
- Leverage existing indexes on store_id and sku for fast filtering and lookup.
- Avoid overuse of JSON fields for heavily queried attributes; prefer normalized columns when frequent filtering is required.
- Partition large tables (e.g., InventoryTransaction) by time or store if growth warrants it.
- Monitor query plans for complex joins involving Order, OrderItem, and Product.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Constraint violations:
  - Duplicate email or domain: Ensure uniqueness checks in application layer before insert/update.
  - Duplicate SKU or phone+store: Validate inputs and handle conflicts gracefully.
- Foreign key errors:
  - Deleting referenced records: Respect ON DELETE RESTRICT; cascade deletions only where safe (SET NULL for optional relations).
- Soft delete confusion:
  - Ensure queries filter out deletedAt != NULL unless auditing requires inclusion.
- Performance regressions:
  - Add missing indexes on frequently filtered columns.
  - Analyze slow queries and optimize joins.

**Section sources**
- [20261117141416_init/migration.sql:150-224](file://backend/prisma/migrations/20261117141416_init/migration.sql#L150-L224)
- [20261117141910_add_customers_suppliers_orders/migration.sql:59-88](file://backend/prisma/migrations/20261117141910_add_customers_suppliers_orders/migration.sql#L59-L88)
- [20261117142205_update_order_schema_v2/migration.sql:60-74](file://backend/prisma/migrations/20261117142205_update_order_schema_v2/migration.sql#L60-L74)

## Conclusion
The ECOSYSTEM database schema implements a robust, tenant-scoped architecture with clear separation of concerns across catalog, inventory, sales, and supply chain domains. Multi-tenancy is enforced via store_id, while RBAC ensures fine-grained access control. Referential integrity, soft deletes, and audit fields provide strong data governance. Strategic indexing and careful constraint design support performance and reliability. Migrations are versioned and incremental, enabling controlled evolution and safe rollbacks.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Entity Relationship Diagram (Conceptual)
```mermaid
graph TB
Store["Store"] --> User["User"]
Store --> Role["Role"]
Store --> Product["Product"]
Store --> Category["Category"]
Store --> Branch["Branch"]
Store --> Customer["Customer"]
Store --> Supplier["Supplier"]
Store --> Order["Order"]
Store --> PurchaseOrder["PurchaseOrder"]
Product --> ProductVariant["ProductVariant"]
Product --> Inventory["Inventory"]
Branch --> Inventory
Order --> OrderItem["OrderItem"]
Order --> Payment["Payment"]
PurchaseOrder --> PurchaseOrderItem["PurchaseOrderItem"]
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]