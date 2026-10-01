---
iso_doc_type: "Specification"
iso_viewpoint: "ComponentView"
type: "module"
title: "domain::agent::router — Intent Router & Query Rewriter"
source_path: "src/domain/agent/router.rs"
description: "Classifies user intent into DirectChat or KnowledgeRetrieval and rewrites queries for Jira, Confluence, and R2R."
tags: ["domain", "router", "intent", "rag"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# `src/domain/agent/router.rs` — Intent Router

> **Source**: `src/domain/agent/router.rs:L1-L91`

---

## Intent Classification UML

```mermaid
classDiagram
    class IntentRouter {
        -client: &openai::Client
        -model: &str
        +new(client, model) IntentRouter
        +route(message, history) Result~UserIntent~
    }

    class UserIntent {
        <<enumeration>>
        DirectChat
        KnowledgeRetrieval { queries: Vec~String~ }
    }

    IntentRouter ..> UserIntent : classifies
```

---

> *Related: [Agent Team](domain_agent_team) · [V2 Architecture](v2_architecture)*
