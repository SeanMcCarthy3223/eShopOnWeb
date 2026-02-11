# eShopOnWeb SQL Server to MongoDB Migration Analysis

## Document Purpose
This document provides a comprehensive analysis of the current SQL Server database structure and all data access patterns in the eShopOnWeb application. This analysis serves as the foundation for migrating from SQL Server to MongoDB document-based collections.

---

## Executive Summary

The eShopOnWeb application currently uses:
- **Primary Database**: SQL Server with Entity Framework Core ORM
- **Secondary Database**: ASP.NET Identity (separate SQL Server database)
- **Architecture Pattern**: Repository Pattern with Specification Pattern
- **Data Access**: Entity Framework Core with LINQ queries
- **Key Aggregates**: 7 main aggregate roots (CatalogItem, CatalogBrand, CatalogType, Basket, Order, Buyer, ApplicationUser)

---

## 1. SQL Database Structure

### 1.1 Database Contexts

#### CatalogContext (Primary Business Database)
**Location**: `src/Infrastructure/Data/CatalogContext.cs`

**DbSets (Tables)**:
- `Baskets` - Shopping baskets for users
- `CatalogItems` - Product catalog items
- `CatalogBrands` - Product brands
- `CatalogTypes` - Product categories/types
- `Orders` - Customer orders
- `OrderItems` - Line items within orders
- `BasketItems` - Items within shopping baskets

**Connection String**: `CatalogConnection` (configured in appsettings.json)

#### AppIdentityDbContext (Identity/Authentication Database)
**Location**: `src/Infrastructure/Identity/AppIdentityDbContext.cs`

**Purpose**: Manages ASP.NET Core Identity (users, roles, claims)
**Connection String**: `IdentityConnection` (configured in appsettings.json)
**Note**: Uses standard ASP.NET Identity tables (AspNetUsers, AspNetRoles, etc.)

---

## 2. Complete Table Schema Analysis

### 2.1 CatalogItem (Table: "Catalog")

**Entity Location**: `src/ApplicationCore/Entities/CatalogItem.cs`
**Configuration**: `src/Infrastructure/Data/Config/CatalogItemConfiguration.cs`

**Schema**:
```
Table: Catalog
Primary Key: Id (int, HiLo sequence: catalog_hilo, increments by 10)

Columns:
- Id: int (PK, generated via HiLo)
- Name: nvarchar(50), NOT NULL
- Description: nvarchar(max), nullable
- Price: decimal(18,2), NOT NULL
- PictureUri: nvarchar(max), nullable
- CatalogTypeId: int, NOT NULL (FK)
- CatalogBrandId: int, NOT NULL (FK)

Foreign Keys:
- CatalogTypeId -> CatalogTypes.Id (CASCADE DELETE)
- CatalogBrandId -> CatalogBrands.Id (CASCADE DELETE)

Indexes:
- IX_Catalog_CatalogBrandId
- IX_Catalog_CatalogTypeId
```

**Business Logic**:
- Immutable properties (private setters)
- Update methods: `UpdateDetails()`, `UpdateBrand()`, `UpdateType()`, `UpdatePictureUri()`
- Guard clauses for validation
- Aggregate root (implements `IAggregateRoot`)

**Seed Data**: 12 preconfigured catalog items (mugs, t-shirts, sheets, USB sticks)

---

### 2.2 CatalogBrand

**Entity Location**: `src/ApplicationCore/Entities/CatalogBrand.cs`
**Configuration**: `src/Infrastructure/Data/Config/CatalogBrandConfiguration.cs`

**Schema**:
```
Table: CatalogBrands
Primary Key: Id (int, HiLo sequence: catalog_brand_hilo, increments by 10)

Columns:
- Id: int (PK, generated via HiLo)
- Brand: nvarchar(100), NOT NULL

Indexes:
- PK_CatalogBrands (Primary Key)
```

**Seed Data**: 5 brands (Azure, .NET, Visual Studio, SQL Server, Other)

---

### 2.3 CatalogType

**Entity Location**: `src/ApplicationCore/Entities/CatalogType.cs`
**Configuration**: `src/Infrastructure/Data/Config/CatalogTypeConfiguration.cs`

**Schema**:
```
Table: CatalogTypes
Primary Key: Id (int, HiLo sequence: catalog_type_hilo, increments by 10)

Columns:
- Id: int (PK, generated via HiLo)
- Type: nvarchar(100), NOT NULL

Indexes:
- PK_CatalogTypes (Primary Key)
```

**Seed Data**: 4 types (Mug, T-Shirt, Sheet, USB Memory Stick)

---

### 2.4 Basket

**Entity Location**: `src/ApplicationCore/Entities/BasketAggregate/Basket.cs`
**Configuration**: `src/Infrastructure/Data/Config/BasketConfiguration.cs`

**Schema**:
```
Table: Baskets
Primary Key: Id (int, IDENTITY)

Columns:
- Id: int (PK, IDENTITY)
- BuyerId: nvarchar(256), NOT NULL

Relationships:
- One-to-Many with BasketItems (navigation property: Items)

Indexes:
- PK_Baskets (Primary Key)
```

**Business Logic**:
- Aggregate root
- Contains collection of BasketItems
- Methods: `AddItem()`, `RemoveEmptyItems()`, `SetNewBuyerId()`
- Calculated property: `TotalItems` (sum of all item quantities)

---

### 2.5 BasketItem

**Entity Location**: `src/ApplicationCore/Entities/BasketAggregate/BasketItem.cs`
**Configuration**: `src/Infrastructure/Data/Config/BasketItemConfiguration.cs`

**Schema**:
```
Table: BasketItems
Primary Key: Id (int, IDENTITY)

Columns:
- Id: int (PK, IDENTITY)
- UnitPrice: decimal(18,2), NOT NULL
- Quantity: int, NOT NULL
- CatalogItemId: int, NOT NULL
- BasketId: int, NOT NULL (FK)

Foreign Keys:
- BasketId -> Baskets.Id (CASCADE DELETE)

Indexes:
- PK_BasketItems (Primary Key)
- IX_BasketItems_BasketId
```

**Business Logic**:
- Entity (not aggregate root)
- Methods: `AddQuantity()`, `SetQuantity()`
- Guard clauses prevent negative quantities

---

### 2.6 Order

**Entity Location**: `src/ApplicationCore/Entities/OrderAggregate/Order.cs`
**Configuration**: `src/Infrastructure/Data/Config/OrderConfiguration.cs`

**Schema**:
```
Table: Orders
Primary Key: Id (int, IDENTITY)

Columns:
- Id: int (PK, IDENTITY)
- BuyerId: nvarchar(256), NOT NULL
- OrderDate: datetimeoffset, NOT NULL (default: current timestamp)

Owned Entity (ShipToAddress - stored in same table):
- ShipToAddress_Street: nvarchar(180), NOT NULL
- ShipToAddress_City: nvarchar(100), NOT NULL
- ShipToAddress_State: nvarchar(60), nullable
- ShipToAddress_Country: nvarchar(90), NOT NULL
- ShipToAddress_ZipCode: nvarchar(18), NOT NULL

Relationships:
- One-to-Many with OrderItems (navigation property: OrderItems)

Indexes:
- PK_Orders (Primary Key)
```

**Business Logic**:
- Aggregate root
- Encapsulated collection of OrderItems (private field, read-only property)
- Owned entity: `Address` (value object)
- Method: `Total()` - calculates order total

---

### 2.7 OrderItem

**Entity Location**: `src/ApplicationCore/Entities/OrderAggregate/OrderItem.cs`
**Configuration**: `src/Infrastructure/Data/Config/OrderItemConfiguration.cs`

**Schema**:
```
Table: OrderItems
Primary Key: Id (int, IDENTITY)

Columns:
- Id: int (PK, IDENTITY)
- UnitPrice: decimal(18,2), NOT NULL
- Units: int, NOT NULL
- OrderId: int, nullable (FK)

Owned Entity (ItemOrdered - stored in same table):
- ItemOrdered_CatalogItemId: int, NOT NULL
- ItemOrdered_ProductName: nvarchar(50), NOT NULL
- ItemOrdered_PictureUri: nvarchar(max), nullable

Foreign Keys:
- OrderId -> Orders.Id (no cascade specified)

Indexes:
- PK_OrderItems (Primary Key)
- IX_OrderItems_OrderId
```

**Business Logic**:
- Entity (not aggregate root)
- Owned entity: `CatalogItemOrdered` (value object - snapshot of catalog item at time of order)
- Immutable after creation

---

### 2.8 Buyer (Not Currently Used in Migrations)

**Entity Location**: `src/ApplicationCore/Entities/BuyerAggregate/Buyer.cs`

**Schema** (Theoretical - not in current migrations):
```
Table: Buyers (not created in current schema)

Columns:
- Id: int (PK)
- IdentityGuid: string, NOT NULL

Relationships:
- One-to-Many with PaymentMethods
```

**Note**: This entity exists in the domain model but is NOT included in the current database migrations. It appears to be planned for future use.

---

### 2.9 PaymentMethod (Not Currently Used)

**Entity Location**: `src/ApplicationCore/Entities/BuyerAggregate/PaymentMethod.cs`

**Schema** (Theoretical):
```
Table: PaymentMethods (not created in current schema)

Columns:
- Id: int (PK)
- Alias: string, nullable
- CardId: string, nullable
- Last4: string, nullable
```

**Note**: Not implemented in current database schema.

---

## 3. Database Sequences

SQL Server HiLo sequences are used for primary key generation:

```sql
Sequence: catalog_hilo
- Increments by: 10
- Used by: CatalogItem.Id

Sequence: catalog_brand_hilo
- Increments by: 10
- Used by: CatalogBrand.Id

Sequence: catalog_type_hilo
- Increments by: 10
- Used by: CatalogType.Id
```

**Migration Consideration**: MongoDB uses ObjectId or auto-incrementing integers. The HiLo pattern will need to be replaced with MongoDB's native ID generation or a custom counter service.

---

## 4. Entity Relationships & Foreign Keys

### 4.1 Relationship Diagram

```
CatalogBrand (1) ----< (Many) CatalogItem
CatalogType (1) -----< (Many) CatalogItem

Basket (1) ----------< (Many) BasketItem
  - BasketItem references CatalogItemId (no FK constraint)

Order (1) -----------< (Many) OrderItem
  - Order owns Address (value object)
  - OrderItem owns CatalogItemOrdered (value object snapshot)

Buyer (1) -----------< (Many) PaymentMethod (not implemented)
```

### 4.2 Cascade Delete Behavior

- **CatalogItem -> CatalogBrand**: CASCADE DELETE
- **CatalogItem -> CatalogType**: CASCADE DELETE
- **Basket -> BasketItem**: CASCADE DELETE
- **Order -> OrderItem**: No explicit cascade (default behavior)

---

## 5. Data Access Patterns

### 5.1 Repository Pattern Implementation

**Base Repository**: `src/Infrastructure/Data/EfRepository.cs`

```csharp
public class EfRepository<T> : RepositoryBase<T>, IReadRepository<T>, IRepository<T> 
    where T : class, IAggregateRoot
```

**Key Interfaces**:
- `IRepository<T>` - Write operations (Add, Update, Delete)
- `IReadRepository<T>` - Read operations (Get, List, Count)

**Base Methods** (from Ardalis.Specification):
- `GetByIdAsync<TId>(TId id)`
- `ListAsync()` / `ListAsync(ISpecification<T>)`
- `FirstOrDefaultAsync(ISpecification<T>)`
- `CountAsync()` / `CountAsync(ISpecification<T>)`
- `AddAsync(T entity)`
- `UpdateAsync(T entity)`
- `DeleteAsync(T entity)`

---

### 5.2 Specification Pattern

All complex queries use the Specification pattern (Ardalis.Specification library).

**Specifications Inventory**:

#### Basket Specifications
**File**: `src/ApplicationCore/Specifications/BasketWithItemsSpecification.cs`
```csharp
// Query basket by ID with items included
new BasketWithItemsSpecification(int basketId)
  - Where: b.Id == basketId
  - Include: b.Items

// Query basket by buyer ID with items included
new BasketWithItemsSpecification(string buyerId)
  - Where: b.BuyerId == buyerId
  - Include: b.Items
```

#### Catalog Specifications
**File**: `src/ApplicationCore/Specifications/CatalogFilterSpecification.cs`
```csharp
// Filter catalog items by brand and/or type
new CatalogFilterSpecification(int? brandId, int? typeId)
  - Where: (brandId == null OR CatalogBrandId == brandId) AND
           (typeId == null OR CatalogTypeId == typeId)
```

**File**: `src/ApplicationCore/Specifications/CatalogFilterPaginatedSpecification.cs`
```csharp
// Filter and paginate catalog items
new CatalogFilterPaginatedSpecification(int skip, int take, int? brandId, int? typeId)
  - Where: (brandId == null OR CatalogBrandId == brandId) AND
           (typeId == null OR CatalogTypeId == typeId)
  - Skip: skip
  - Take: take
```

**File**: `src/ApplicationCore/Specifications/CatalogItemsSpecification.cs`
```csharp
// Get catalog items by array of IDs
new CatalogItemsSpecification(params int[] ids)
  - Where: ids.Contains(c.Id)
```

**File**: `src/ApplicationCore/Specifications/CatalogItemNameSpecification.cs`
```csharp
// Find catalog item by name (for duplicate checking)
new CatalogItemNameSpecification(string name)
  - Where: c.Name == name
```

#### Order Specifications
**File**: `src/ApplicationCore/Specifications/CustomerOrdersSpecification.cs`
```csharp
// Get all orders for a customer
new CustomerOrdersSpecification(string buyerId)
  - Where: o.BuyerId == buyerId
  - Include: o.OrderItems
```

**File**: `src/ApplicationCore/Specifications/CustomerOrdersWithItemsSpecification.cs`
```csharp
// Get all orders for a customer with full item details
new CustomerOrdersWithItemsSpecification(string buyerId)
  - Where: o.BuyerId == buyerId
  - Include: o.OrderItems
  - ThenInclude: i.ItemOrdered
```

**File**: `src/ApplicationCore/Specifications/OrderWithItemsByIdSpec.cs`
```csharp
// Get specific order with all items
new OrderWithItemsByIdSpec(int orderId)
  - Where: order.Id == orderId
  - Include: o.OrderItems
  - ThenInclude: i.ItemOrdered
```

---

### 5.3 Query Service Pattern

**File**: `src/Infrastructure/Data/Queries/BasketQueryService.cs`

**Purpose**: Optimized queries that execute aggregations on the database server

```csharp
public async Task<int> CountTotalBasketItems(string username)
{
    // Performs SUM on database, not in memory
    var totalItems = await _dbContext.Baskets
        .Where(basket => basket.BuyerId == username)
        .SelectMany(item => item.Items)
        .SumAsync(sum => sum.Quantity);
    
    return totalItems;
}
```

**Migration Note**: This direct DbContext query will need to be converted to MongoDB aggregation pipeline.

---

## 6. Service Layer Data Operations

### 6.1 BasketService

**File**: `src/ApplicationCore/Services/BasketService.cs`

**Operations**:

1. **AddItemToBasket**
   - Query: Find basket by username (BasketWithItemsSpecification)
   - Logic: Create basket if not exists, add/update item
   - Write: AddAsync (new basket) or UpdateAsync (existing)

2. **DeleteBasketAsync**
   - Query: GetByIdAsync(basketId)
   - Write: DeleteAsync

3. **SetQuantities**
   - Query: Find basket by ID with items (BasketWithItemsSpecification)
   - Logic: Update quantities, remove empty items
   - Write: UpdateAsync

4. **TransferBasketAsync**
   - Query: Find anonymous basket (BasketWithItemsSpecification)
   - Query: Find user basket (BasketWithItemsSpecification)
   - Logic: Transfer items from anonymous to user basket
   - Write: AddAsync (if user basket doesn't exist), UpdateAsync, DeleteAsync

---

### 6.2 OrderService

**File**: `src/ApplicationCore/Services/OrderService.cs`

**Operations**:

1. **CreateOrderAsync**
   - Query: Find basket with items (BasketWithItemsSpecification)
   - Query: Get catalog items by IDs (CatalogItemsSpecification)
   - Logic: Create order from basket items, snapshot catalog item details
   - Write: AddAsync (new order)

**Dependencies**:
- `IRepository<Order>`
- `IRepository<Basket>`
- `IRepository<CatalogItem>`
- `IUriComposer` (for image URLs)

---

### 6.3 CatalogViewModelService

**File**: `src/Web/Services/CatalogViewModelService.cs`

**Operations**:

1. **GetCatalogItems** (with pagination)
   - Query: CountAsync(CatalogFilterSpecification) - get total count
   - Query: ListAsync(CatalogFilterPaginatedSpecification) - get page
   - Transform: Map to CatalogItemViewModel

2. **GetBrands**
   - Query: ListAsync() - all brands
   - Transform: Map to SelectListItem

3. **GetTypes**
   - Query: ListAsync() - all types
   - Transform: Map to SelectListItem

---

### 6.4 BasketViewModelService

**File**: `src/Web/Services/BasketViewModelService.cs`

**Operations**:

1. **GetOrCreateBasketForUser**
   - Query: FirstOrDefaultAsync(BasketWithItemsSpecification)
   - Write: AddAsync (if basket doesn't exist)
   - Query: Get catalog items for basket items (CatalogItemsSpecification)
   - Transform: Map to BasketViewModel

2. **CountTotalBasketItems**
   - Delegates to BasketQueryService.CountTotalBasketItems

---

### 6.5 CatalogItemViewModelService

**File**: `src/Web/Services/CatalogItemViewModelService.cs`

**Operations**:

1. **UpdateCatalogItem**
   - Query: GetByIdAsync(viewModel.Id)
   - Logic: Update details
   - Write: UpdateAsync

---

## 7. API Endpoints Data Operations

### 7.1 CatalogItem Endpoints

**Location**: `src/PublicApi/CatalogItemEndpoints/`

#### CatalogItemListPagedEndpoint
```csharp
// GET /api/catalog-items
- CountAsync(CatalogFilterSpecification) - total items
- ListAsync(CatalogFilterPaginatedSpecification) - page of items
- Returns: ListPagedCatalogItemResponse with pagination metadata
```

#### CatalogItemGetByIdEndpoint
```csharp
// GET /api/catalog-items/{id}
- GetByIdAsync(catalogItemId)
- Returns: GetByIdCatalogItemResponse
```

#### CreateCatalogItemEndpoint
```csharp
// POST /api/catalog-items
- CountAsync(CatalogItemNameSpecification) - check for duplicates
- AddAsync(newItem)
- UpdateAsync(newItem) - update picture URI
- Returns: CreateCatalogItemResponse
```

#### UpdateCatalogItemEndpoint
```csharp
// PUT /api/catalog-items
- GetByIdAsync(request.Id)
- UpdateAsync(existingItem)
- Returns: UpdateCatalogItemResponse
```

#### DeleteCatalogItemEndpoint
```csharp
// DELETE /api/catalog-items/{id}
- GetByIdAsync(catalogItemId)
- DeleteAsync(itemToDelete)
- Returns: DeleteCatalogItemResponse
```

---

### 7.2 CatalogBrand Endpoints

**Location**: `src/PublicApi/CatalogBrandEndpoints/`

#### CatalogBrandListEndpoint
```csharp
// GET /api/catalog-brands
- ListAsync() - all brands
- Returns: ListCatalogBrandsResponse
```

---

### 7.3 CatalogType Endpoints

**Location**: `src/PublicApi/CatalogTypeEndpoints/`

#### CatalogTypeListEndpoint
```csharp
// GET /api/catalog-types
- ListAsync() - all types
- Returns: ListCatalogTypesResponse
```

---

## 8. MediatR Handlers (CQRS Pattern)

### 8.1 Order Query Handlers

**Location**: `src/Web/Features/MyOrders/GetMyOrdersHandler.cs`
```csharp
// Query: Get all orders for a user
- ListAsync(CustomerOrdersSpecification)
- Returns: IEnumerable<OrderViewModel>
```

**Location**: `src/Web/Features/OrderDetails/GetOrderDetailsHandler.cs`
```csharp
// Query: Get specific order with details
- FirstOrDefaultAsync(OrderWithItemsByIdSpec)
- Returns: OrderDetailViewModel
```

---

## 9. Data Seeding

**File**: `src/Infrastructure/Data/CatalogContextSeed.cs`

**Seed Process**:
1. Check if database is SQL Server -> run migrations
2. Seed CatalogBrands (5 brands)
3. Seed CatalogTypes (4 types)
4. Seed CatalogItems (12 items)

**Seed Data Details**:

**Brands**: Azure, .NET, Visual Studio, SQL Server, Other

**Types**: Mug, T-Shirt, Sheet, USB Memory Stick

**Items**: 12 products with prices ranging from $8.50 to $19.50

**Migration Note**: Seed data will need to be converted to MongoDB format with proper ObjectId references.

---

## 10. Configuration & Connection Management

### 10.1 Database Configuration

**File**: `src/Infrastructure/Dependencies.cs`

**Configuration Options**:
1. **In-Memory Database** (for testing)
   - UseInMemoryDatabase("Catalog")
   - UseInMemoryDatabase("Identity")

2. **SQL Server** (production)
   - Connection String: "CatalogConnection"
   - Connection String: "IdentityConnection"

**Registration**:
```csharp
services.AddDbContext<CatalogContext>(c => c.UseSqlServer(...));
services.AddDbContext<AppIdentityDbContext>(options => options.UseSqlServer(...));
```

---

## 11. Identity Database (Separate Concern)

**File**: `src/Infrastructure/Identity/AppIdentityDbContext.cs`

**Purpose**: ASP.NET Core Identity for authentication/authorization

**Tables** (Standard ASP.NET Identity):
- AspNetUsers
- AspNetRoles
- AspNetUserRoles
- AspNetUserClaims
- AspNetUserLogins
- AspNetUserTokens
- AspNetRoleClaims

**Migration Strategy**: 
- Identity database should remain on SQL Server OR
- Migrate to MongoDB using AspNetCore.Identity.MongoDB package
- This is a separate migration from the catalog database

---

## 12. Value Objects & Owned Entities

### 12.1 Address (Value Object)
**File**: `src/ApplicationCore/Entities/OrderAggregate/Address.cs`

**Properties**:
- Street (max 180 chars)
- City (max 100 chars)
- State (max 60 chars)
- Country (max 90 chars)
- ZipCode (max 18 chars)

**Storage**: Owned by Order entity (stored in Orders table with prefix)

**MongoDB Strategy**: Embed as subdocument in Order document

---

### 12.2 CatalogItemOrdered (Value Object)
**File**: `src/ApplicationCore/Entities/OrderAggregate/CatalogItemOrdered.cs`

**Properties**:
- CatalogItemId (int)
- ProductName (max 50 chars)
- PictureUri (string)

**Purpose**: Snapshot of catalog item at time of order (immutable)

**Storage**: Owned by OrderItem entity

**MongoDB Strategy**: Embed as subdocument in OrderItem subdocument

---

## 13. Query Patterns Summary

### 13.1 Read Operations

| Operation | Pattern | Frequency | Complexity |
|-----------|---------|-----------|------------|
| Get by ID | `GetByIdAsync(id)` | High | Low |
| List all | `ListAsync()` | Medium | Low |
| List with filter | `ListAsync(specification)` | High | Medium |
| First or default | `FirstOrDefaultAsync(specification)` | High | Medium |
| Count | `CountAsync()` / `CountAsync(specification)` | Medium | Low |
| Aggregation | Direct DbContext query | Low | High |

### 13.2 Write Operations

| Operation | Pattern | Frequency | Complexity |
|-----------|---------|-----------|------------|
| Create | `AddAsync(entity)` | Medium | Low |
| Update | `UpdateAsync(entity)` | High | Low |
| Delete | `DeleteAsync(entity)` | Low | Low |
| Batch operations | Multiple calls | Low | Medium |

---

## 14. Critical Migration Considerations

### 14.1 Primary Key Generation
**Current**: SQL Server HiLo sequences (increments by 10)
**MongoDB Options**:
- ObjectId (default, 12-byte identifier)
- Auto-incrementing integers (requires counter collection)
- UUID/GUID

**Recommendation**: Implement counter service for integer IDs to maintain compatibility with existing code.

---

### 14.2 Foreign Key Relationships
**Current**: Enforced by SQL Server with cascade delete
**MongoDB Options**:
- Embed related documents (denormalization)
- Reference by ID (manual integrity management)
- Hybrid approach

**Recommendations**:
- **CatalogItem**: Keep brand/type as references (lookup collections)
- **Basket**: Embed BasketItems as subdocuments
- **Order**: Embed OrderItems and Address as subdocuments

---

### 14.3 Transactions
**Current**: Implicit transactions via Entity Framework SaveChanges
**MongoDB**: 
- Requires replica set for multi-document transactions
- Single document operations are atomic

**Recommendation**: Design aggregates to minimize need for multi-document transactions.

---

### 14.4 Specification Pattern
**Current**: Ardalis.Specification with EF Core
**MongoDB**: 
- Need to implement specification evaluator for MongoDB
- Convert LINQ expressions to MongoDB filter definitions

---

### 14.5 Query Optimization
**Current**: EF Core generates optimized SQL with indexes
**MongoDB**:
- Need to create appropriate indexes
- Aggregation pipeline for complex queries
- Consider denormalization for read-heavy operations

---

## 15. Recommended MongoDB Collection Structure

### 15.1 Collections (Top-Level)

```javascript
// catalogItems collection
{
  _id: ObjectId("...") or int,
  name: "string",
  description: "string",
  price: Decimal128,
  pictureUri: "string",
  catalogBrandId: int,
  catalogTypeId: int,
  // Denormalized for read performance
  catalogBrand: { id: int, brand: "string" },
  catalogType: { id: int, type: "string" }
}

// catalogBrands collection
{
  _id: int,
  brand: "string"
}

// catalogTypes collection
{
  _id: int,
  type: "string"
}

// baskets collection (aggregate root with embedded items)
{
  _id: ObjectId("...") or int,
  buyerId: "string",
  items: [
    {
      id: int,
      catalogItemId: int,
      unitPrice: Decimal128,
      quantity: int
    }
  ]
}

// orders collection (aggregate root with embedded items and address)
{
  _id: ObjectId("...") or int,
  buyerId: "string",
  orderDate: ISODate("..."),
  shipToAddress: {
    street: "string",
    city: "string",
    state: "string",
    country: "string",
    zipCode: "string"
  },
  orderItems: [
    {
      id: int,
      unitPrice: Decimal128,
      units: int,
      itemOrdered: {
        catalogItemId: int,
        productName: "string",
        pictureUri: "string"
      }
    }
  ]
}

// counters collection (for auto-incrementing IDs)
{
  _id: "string", // collection name
  sequence: int
}
```

---

## 16. Data Access Layer Migration Strategy

### 16.1 Repository Implementation
- Create `MongoRepository<T>` implementing `IRepository<T>`
- Implement specification evaluator for MongoDB
- Handle ID generation (counter service)

### 16.2 Specification Conversion
- Convert LINQ Where clauses to MongoDB FilterDefinition
- Convert Include/ThenInclude to aggregation pipeline lookups
- Convert Skip/Take to MongoDB pagination

### 16.3 Query Service Migration
- Convert `BasketQueryService.CountTotalBasketItems` to MongoDB aggregation:
  ```javascript
  db.baskets.aggregate([
    { $match: { buyerId: "username" } },
    { $unwind: "$items" },
    { $group: { _id: null, total: { $sum: "$items.quantity" } } }
  ])
  ```

---

## 17. Testing Considerations

### 17.1 Existing Tests
- Unit tests use in-memory database
- Integration tests use real SQL Server
- Functional tests use TestServer

### 17.2 Migration Testing Strategy
- Create MongoDB in-memory server for unit tests
- Use MongoDB Docker container for integration tests
- Ensure all existing tests pass with MongoDB implementation

---

## 18. Additional Data Sources

### 18.1 Static Files
**Location**: `wwwroot/images/products/`
**Purpose**: Product images referenced by PictureUri
**Migration**: No change required (file system remains the same)

### 18.2 Configuration Files
**Location**: `appsettings.json`, `appsettings.Development.json`
**Migration**: Add MongoDB connection strings, remove SQL Server connection strings

### 18.3 Caching
**Services**: 
- `CachedCatalogViewModelService`
- `CachedCatalogItemServiceDecorator`

**Migration**: No change required (caching layer is database-agnostic)

---

## 19. Migration Checklist

### Phase 1: Infrastructure
- [ ] Install MongoDB.Driver NuGet package
- [ ] Create MongoDbContext class
- [ ] Implement counter service for ID generation
- [ ] Create MongoDB connection configuration

### Phase 2: Repository Layer
- [ ] Implement MongoRepository<T>
- [ ] Create specification evaluator for MongoDB
- [ ] Implement all IRepository methods
- [ ] Implement all IReadRepository methods

### Phase 3: Data Migration
- [ ] Export existing SQL Server data
- [ ] Transform data to MongoDB format
- [ ] Import data to MongoDB
- [ ] Verify data integrity

### Phase 4: Service Layer
- [ ] Update BasketQueryService to use MongoDB aggregation
- [ ] Test all service methods
- [ ] Update any direct DbContext queries

### Phase 5: Testing
- [ ] Update unit tests for MongoDB
- [ ] Update integration tests for MongoDB
- [ ] Run full test suite
- [ ] Performance testing

### Phase 6: Deployment
- [ ] Update connection strings
- [ ] Deploy MongoDB instance
- [ ] Migrate production data
- [ ] Monitor and optimize

---

## 20. Potential Challenges

1. **Specification Pattern**: Converting complex LINQ expressions to MongoDB queries
2. **Transactions**: Multi-document transactions require replica set
3. **ID Generation**: Maintaining integer IDs requires custom implementation
4. **Cascade Deletes**: Must be handled in application code
5. **Performance**: May need to denormalize data for optimal read performance
6. **Testing**: Setting up MongoDB test infrastructure

---

## 21. Performance Optimization Opportunities

1. **Denormalization**: Embed brand/type names in catalog items for faster reads
2. **Indexing**: Create indexes on frequently queried fields (buyerId, catalogBrandId, catalogTypeId)
3. **Aggregation Pipeline**: Use for complex queries instead of multiple round trips
4. **Projection**: Only retrieve needed fields to reduce network traffic
5. **Caching**: Leverage existing caching layer for frequently accessed data

---

## Conclusion

This analysis provides a complete map of the SQL Server database structure and all data access patterns in the eShopOnWeb application. The application follows clean architecture principles with clear separation between domain entities, data access, and business logic. The migration to MongoDB will primarily impact the Infrastructure layer, with minimal changes required to the ApplicationCore and presentation layers due to the repository pattern abstraction.

**Key Takeaways**:
- 7 main tables (5 actively used in current schema)
- Repository pattern with Specification pattern for queries
- Clear aggregate boundaries (Basket, Order, CatalogItem)
- Value objects suitable for embedding (Address, CatalogItemOrdered)
- Separate Identity database (can be migrated independently)
- Well-structured codebase that will facilitate migration

**Next Steps**: Use this document to design the MongoDB schema, implement the repository layer, and create a data migration strategy.

---

**Document Version**: 1.0
**Date**: 2025
**Author**: Migration Analysis Agent
**Purpose**: Foundation for SQL Server to MongoDB migration