# Product Management System API

REST API for managing products, categories, suppliers, and customers — built for small businesses that need a clean backend for catalog and inventory data.

## Overview

| Endpoint group | Operations |
|----------------|------------|
| `/api/products` | GET, POST, PUT, DELETE |
| `/api/categories` | Full CRUD |
| `/api/suppliers` | Full CRUD |
| `/api/customers` | Full CRUD |

Products include relational links to categories and suppliers. Responses use JSON with cycle-reference handling for nested entities.

## Tech stack

- ASP.NET Core Web API
- Entity Framework Core
- SQL Server
- Swagger / OpenAPI

## Getting started

### Prerequisites

- .NET 10 SDK (or compatible .NET version per `.csproj`)
- SQL Server Express

### Run

1. Open the solution in Visual Studio
2. Update connection string in `appsettings.json`
3. Apply migrations:
   ```powershell
   Update-Database
   ```
4. Run the project and open Swagger UI at `/swagger`

### Example request

```http
POST /api/products
Content-Type: application/json

{
  "name": "Canned Sardines",
  "description": "155g tin",
  "price": 28.50,
  "categoryId": 1,
  "supplierId": 1
}
```

## Architecture notes

- Primary constructor injection on controllers
- `AsNoTracking()` on read queries for performance
- Validation on foreign keys before insert/update
- Proper HTTP status codes: `201 Created`, `404 Not Found`, `400 Bad Request`

## Author

**Jhon Kenneth Aguilar**
