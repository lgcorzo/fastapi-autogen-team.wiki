---
iso_doc_type: "Specification"
iso_viewpoint: "ComponentView"
type: "architecture"
title: "Data Models & Schemas — OpenAI Chat Completions Standard"
description: "Specification of Request and Response DTO models conforming to OpenAI API specifications."
tags: ["data_models", "schemas", "dtos", "openai"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# Data Models & Schemas — OpenAI Chat Completions Standard

> **Source**: `src/application/dtos.rs`  
> **Conformance**: OpenAI Chat Completions Specification (v1/chat/completions).

---

## 1. Request Data Model (`Input`)

```json
{
  "model": "ollama/qwen2.5:7b",
  "messages": [
    {
      "role": "user",
      "content": "Where is the deployment pipeline documented?"
    }
  ],
  "conversation_id": "conv-10294",
  "temperature": 0.7,
  "top_p": 0.9,
  "stream": true
}
```

---

## 2. Response Data Model (`Output`)

```json
{
  "id": "chatcmpl-8e104f21",
  "object": "chat.completion",
  "created": 1722443880,
  "model": "ollama/qwen2.5:7b",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "The deployment pipeline is documented in Confluence space ENG-DOCS."
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 42,
    "completion_tokens": 18,
    "total_tokens": 60
  }
}
```

---

> *Related: [DTO Module](application_dtos) · [API Contracts](api_contracts)*
