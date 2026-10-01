---
iso_doc_type: "Specification"
iso_viewpoint: "ComponentView"
type: "module"
title: "interface::http::handlers — Request Controllers"
source_path: "src/interface/http/handlers.rs"
description: "Controllers handling Chat Completion requests, switching between synchronous and SSE streaming responses."
tags: ["interface", "http", "handlers"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# `src/interface/http/handlers.rs` — Request Controllers

> **Source**: `src/interface/http/handlers.rs`

Handles `POST /agent/api/v1beta/chat/completions`. Inspects the `stream` flag:
- `stream: false`: Awaits `AgentTeam::run` and responds with JSON `Output`.
- `stream: true`: Calls `AgentTeam::run_stream` and returns an `Sse<impl Stream>` of `AgentEvent`.

---

> *Related: [Routes](interface_http_routes) · [Middleware](interface_http_middleware)*
