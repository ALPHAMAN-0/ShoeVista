# 3. C4 model: ShoeVista diagrams

The C4 model shows a software architecture as maps at different zoom levels: from the whole system
down to its code. Each page below is one level. The diagrams here are the single source: arc42 links
to them instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | ShoeVista as one box, its shoppers, maintainer and external systems | Everyone |
| 2 | [Container](02-container.md) | Client App, API Server, browser storage and MongoDB, and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the API Server and the Client App | Developers |
| 4 | [Code](04-code.md) | The product data model | Developers |
| + | [Deployment](05-deployment.md) | Where the parts run. The repo shows no hosting target, so this shows the local setup | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

Notation rules used on every page:

1. Every element has its name, type in brackets, technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase plus the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. At most about 15 to 20 elements per diagram.
5. The same names are used on every level, in arc42, in the ADRs and in the RTM.
6. Only what the code or config shows. Platform behaviour that the code does not call directly is marked `(inferred)`.

**Evidence:** `Testing/client/src/main.jsx`, `Testing/server/index.js`, `Testing/server/routes/productRoutes.js`, `Testing/client/index.html`
