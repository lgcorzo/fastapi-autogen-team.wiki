---
iso_doc_type: "Specification"
iso_viewpoint: "ComponentView"
type: "module"
title: "infrastructure::telemetry — Metrics & Observability"
source_path: "src/infrastructure/telemetry.rs"
description: "Prometheus metrics registry, request counters, latency histograms, and tracing subscribers."
tags: ["infrastructure", "telemetry", "prometheus", "metrics"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# `src/infrastructure/telemetry.rs` — Observability & Metrics

> **Source**: `src/infrastructure/telemetry.rs`

---

## Metrics Exported
- `http_requests_total`: Counter by route and HTTP status code.
- `http_request_duration_seconds`: Histogram measuring end-to-end request duration.
- `agent_search_duration_seconds`: Latency distribution per enterprise tool search.

---

> *Related: [Deployment View](deployment_view)*
