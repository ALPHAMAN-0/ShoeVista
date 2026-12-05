# C4 Level 1: System Context, ShoeVista

ShoeVista as one box, the people who use it and the external systems it depends on. For everyone
who needs the big picture.

```mermaid
flowchart TB
    shopper(["<b>Shopper</b><br/>[Person]<br/>Browses, searches, filters and saves shoes"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Changes the code and adds products"])
    shoevista["<b>ShoeVista</b><br/>[Software System]<br/>Footwear shop front end and product API"]
    images["<b>Product Image Hosts</b><br/>[External System]<br/>Serve product image files by URL"]
    cdns["<b>Font and CSS CDNs</b><br/>[External System]<br/>Serve web fonts and carousel CSS"]

    shopper -->|"Browses and shops using<br/>[HTTPS]"| shoevista
    maintainer -->|"Adds products using<br/>[JSON over HTTP POST /api/product]"| shoevista
    shopper -->|"Loads product images from<br/>[HTTPS]"| images
    shoevista -->|"Loads fonts and CSS from<br/>[HTTPS]"| cdns

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class shopper,maintainer c4person
    class shoevista c4system
    class images,cdns c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Shopper | Person | Web browser | Browses the catalogue, searches, filters, keeps a cart and wishlist |
| Maintainer | Person | Any HTTP client | Adds product records. The API does not check who calls it (see [R-01](../02-arc42/11-risks-and-technical-debt.md)). |
| ShoeVista | Software system | React, Express, MongoDB | The shop: the Client App, the API Server and the database |
| Product Image Hosts | External system | Any HTTP host set per product | Serve the images whose URLs are in product records. The host is not defined in the repo. |
| Font and CSS CDNs | External system | Google Fonts, cdnjs | Serve the Poppins and Josefin Sans fonts and the slick carousel CSS (`Testing/client/index.html`) |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Shopper | ShoeVista | Browses and shops | HTTPS |
| Maintainer | ShoeVista | Adds products | JSON over HTTP, `POST /api/product` |
| Shopper | Product Image Hosts | Loads product images | HTTPS |
| ShoeVista | Font and CSS CDNs | Loads fonts and CSS | HTTPS |

Not in this system: payment, shipping and customer accounts. The code has no integration with them.

**Evidence:** `Testing/client/src/main.jsx`, `Testing/server/routes/productRoutes.js`, `Testing/server/models/productModel.js`, `Testing/client/index.html`, `Testing/client/src/components/Carousel.jsx`
