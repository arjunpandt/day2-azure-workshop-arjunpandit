# Delete Product Endpoint

## Goal
Remove a product completely from the inventory when it is discontinued.

## Input
- `target_id` — the ProductID of the product to delete

## Pseudocode

```
FUNCTION deleteProduct(target_id):

    product = findProductById(target_id)

    IF product does NOT exist:
        RETURN error "Product not found"

    EXECUTE SQL DELETE statement with target_id as parameter

    IF rows_affected == 0:
        RETURN error "Delete failed"
    ELSE:
        RETURN success "Product deleted"
```

## SQL

```sql
DELETE FROM Products
WHERE ProductID = @target_id;
```
