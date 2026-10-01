---
iso_doc_type: "Specification"
iso_viewpoint: "ComponentView"
type: "module"
title: "interface::http::routes — Axum Route Mapping"
source_path: "src/interface/http/routes.rs"
description: "Maps HTTP paths to controller handlers and applies middleware layers."
tags: ["interface", "http", "routes", "axum"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# `src/interface/http/routes.rs` — Route Mapping

> **Source**: `src/interface/http/routes.rs`

Configures the Axum application router:
- `POST /agent/api/v1beta/chat/completions`: Dispatches to `handlers::route_query`.
- `GET /health`: Readiness and liveness check.
- `GET /metrics`: Prometheus telemetry scraping endpoint.

---

> *Related: [Handlers](interface_http_handlers) · [API Contracts](api_contracts)*
