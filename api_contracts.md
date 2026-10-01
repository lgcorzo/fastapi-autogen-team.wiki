---
iso_doc_type: "Specification"
iso_viewpoint: "ComponentView"
type: "specifications"
title: "API Contract Specification: OpenAI Chat Completions Endpoint"
description: "Formal specification for HTTP route POST /agent/api/v1beta/chat/completions including SSE streaming protocols."
tags: ["specifications", "api_contracts", "openapi", "sse"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# API Contract Specification: OpenAI Chat Completions Endpoint

## Endpoint: `POST /agent/api/v1beta/chat/completions`

### Request Headers
- `Content-Type`: `application/json`
- `Authorization`: `Bearer <token>` (optional, required if auth enabled)

### Request Body Schema
Conforms to [`Input`](application_dtos):
- `model` (string, required): Target model ID.
- `messages` (array, required): Array of message objects (`role`, `content`).
- `stream` (boolean, optional, default: false): Enables Server-Sent Events (SSE).
- `conversation_id` (string, optional): Contextual session identifier.

### Server-Sent Events (SSE) Protocol
When `stream: true`:
- Event `progress`: Emits JSON `{ "stage": "...", "message": "..." }`.
- Event `data`: Emits standard OpenAI chunk `{ "choices": [{ "delta": { "content": "..." } }] }`.
- Event `data: [DONE]`: Signals termination of stream.

---

> *Related: [Data Models](data_models) · [Routes Module](interface_http_routes)*
