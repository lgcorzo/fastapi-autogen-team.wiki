---
iso_doc_type: "Specification"
iso_viewpoint: "ComponentView"
type: "module"
title: "interface::http::middleware — Tracing & Metrics Middleware"
source_path: "src/interface/http/middleware.rs"
description: "Axum middleware capturing request latency, correlation IDs, and Prometheus metrics."
tags: ["interface", "http", "middleware", "metrics"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# `src/interface/http/middleware.rs` — Middleware

> **Source**: `src/interface/http/middleware.rs`

Captures `X-Request-Id` headers, starts latency timers, logs request arrival, and records execution metrics into Prometheus histograms.

---

> *Related: [Routes](interface_http_routes) · [Telemetry](infrastructure_telemetry)*
