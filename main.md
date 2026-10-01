---
iso_doc_type: "Specification"
iso_viewpoint: "ComponentView"
type: "module"
title: "main.rs — Application Binary Entrypoint"
source_path: "src/main.rs"
description: "Initializes Tokio runtime, tracing telemetry, Axum HTTP listener, and launches server."
tags: ["rust", "binary", "main"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# `src/main.rs` — Binary Entrypoint

> **Source**: `src/main.rs`  
> **Layer**: Interface / Runtime Bootstrap

---

## Server Initialization Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Main as main()
    participant Tracing as Telemetry / Tracing
    participant Router as interface::http::routes
    participant Axum as axum::serve

    Main->>Tracing: init_telemetry()
    Main->>Router: create_router()
    Main->>Axum: bind(0.0.0.0:PORT)
    Axum-->>Main: Listening on port 8000
```

---

> *Related: [HTTP Routes](interface_http_routes) · [Deployment View](deployment_view)*
