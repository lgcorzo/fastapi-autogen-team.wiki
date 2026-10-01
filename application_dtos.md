---
iso_doc_type: "Specification"
iso_viewpoint: "ComponentView"
type: "module"
title: "application::dtos — Data Transfer Objects"
source_path: "src/application/dtos.rs"
description: "Data Transfer Objects for OpenAI Chat Completion API compliance."
tags: ["application", "dtos", "openai", "schemas"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# `src/application/dtos.rs` — Data Transfer Objects

> **Source**: `src/application/dtos.rs:L1-L148`  
> **Upstream Dependencies**: `serde`, `serde_json`  
> **Downstream Consumers**: `domain::agent::team`, `interface::http::handlers`

---

## Class Diagram

```mermaid
classDiagram
    class Input {
        +String model
        +Option~String~ user
        +Option~String~ conversation_id
        +Vec~Message~ messages
        +Option~f32~ temperature
        +Option~f32~ top_p
        +Option~bool~ stream
    }

    class Message {
        +String role
        +ContentType content
        +Option~String~ name
        +text_content() String
    }

    class ContentType {
        <<enumeration>>
        String(String)
        List(Vec~Content~)
    }

    class Content {
        <<enumeration>>
        Image { image_url: ImageUrl }
        Text { text: String }
    }

    class ImageUrl {
        +String url
        +Option~String~ detail
    }

    Input --> Message
    Message --> ContentType
    ContentType --> Content
    Content --> ImageUrl
```

---

> *Related: [Data Models Schema](data_models)*
