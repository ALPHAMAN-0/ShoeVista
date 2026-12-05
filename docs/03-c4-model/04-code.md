# C4 Level 4: Code, the product model

The core domain model is one entity: the product. It is the only data record the code defines.
Source: `Testing/server/models/productModel.js`. Field types and rules are from the Mongoose schema.

```mermaid
classDiagram
    class Product {
        +string img
        +string brand
        +string title
        +number rating  (0 to 5)
        +number reviews  (at least 0)
        +number sellPrice
        +string orders  (default "0")
        +string mrp
        +number discount  (0 to 100)
        +string category
        +date createdAt
        +date updatedAt
    }
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Product | Entity | Mongoose model `Product` | One shoe listing in the catalogue |

## Relationships

No relations between entities. The cart and wishlist hold only product IDs in the browser
(see [ADR-0003](../04-adr/0003-cart-and-wishlist-in-browser-storage.md)).

## Notes

- Required fields: `img`, `brand`, `title`, `sellPrice`, `category`. The create handler does not pass `category` ([R-02](../02-arc42/11-risks-and-technical-debt.md)).
- `timestamps: true` adds `createdAt` and `updatedAt`.
- No personal data is modelled.

**Evidence:** `Testing/server/models/productModel.js`, `Testing/server/controllers/productControllers.js`
