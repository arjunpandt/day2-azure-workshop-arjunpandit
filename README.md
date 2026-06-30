# Product API Endpoints — Pseudocode & SQL

This repository contains the backend logic (pseudocode) and SQL statements
for two API endpoints operating on a `Products` table in an online store
database.

## Table Schema

```
Products
├── ProductID       (Primary Key)
├── ProductName
├── Price
└── StockQuantity
```

## Endpoints

| Endpoint | File | Description |
|---|---|---|
| Update Product Price | [`update_product_price.md`](./update_product_price.md) | Changes the price of a specific product by `ProductID`. |
| Delete Product | [`delete_product.md`](./delete_product.md) | Permanently removes a specific product record by `ProductID`. |

## Design Notes

- Both endpoints validate that the target product exists before acting on it.
- Both SQL statements use parameterized inputs (`@target_id`, `@new_price`)
  rather than string concatenation, to prevent SQL injection.
- Both endpoints check `rows_affected` after execution to confirm the
  operation actually succeeded before returning a success response.

