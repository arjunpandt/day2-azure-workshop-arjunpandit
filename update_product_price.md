# Update Product Price Endpoint

## Goal
Change the price of a specific product.

## Input
- `target_id` — the ProductID of the product to update
- `new_price` — the new price to set

## Pseudocode

```
FUNCTION updateProductPrice(target_id, new_price):

    IF new_price is NULL OR new_price <= 0:
        RETURN error "Invalid price"

    product = findProductById(target_id)

    IF product does NOT exist:
        RETURN error "Product not found"

    EXECUTE SQL UPDATE statement with target_id and new_price as parameters

    IF rows_affected == 0:
        RETURN error "Update failed"
    ELSE:
        RETURN success "Price updated"
```

## SQL

```sql
UPDATE Products
SET Price = @new_price
WHERE ProductID = @target_id;
```

