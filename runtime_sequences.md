---
iso_doc_type: "Description"
iso_viewpoint: "SequenceView"
type: "architecture"
title: "ISO 42010 Sequence View: Multi-Agent Pipeline & Interaction Flows"
description: "Sequence View depicting language detection, parallel translation, planner execution, RAG searching, and SSE streaming."
tags: ["iso42010", "sequence_view", "sequence_diagram", "multi_agent"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# ISO 42010 Sequence View: Multi-Agent Pipeline & Interaction Flows

## 1. Multi-Agent Pipeline Execution Sequence

This diagram depicts the end-to-end multi-agent orchestration performed inside `AgentTeam::run` and `AgentTeam::run_stream`:

```mermaid
sequenceDiagram
    autonumber
    participant Client as HTTP Client / Frontend
    participant Route as Axum Route Handler (route_query)
    participant Team as AgentTeam (domain::agent::team)
    participant Router as IntentRouter (domain::agent::router)
    participant Pre as Preprocessor (Language & Translation)
    participant RAG as Enterprise Searchers (Jira / Confluence / R2R)
    participant QA as QA Agent (Final Synthesis)

    Client->>Route: POST /agent/api/v1beta/chat/completions (stream=true)
    Route->>Team: run_stream(input)
    
    par Parallel Language Detection & Translation
        Team->>Pre: Detect Language (qwen2.5:7b)
        Team->>Pre: Translate to English (qwen2.5:7b)
    end
    Pre-->>Team: (detected_language, english_message)
    Team-->>Client: SSE Event: Progress { stage: "preprocessing" }

    Team->>Router: route(english_message, history)
    alt UserIntent::DirectChat
        Router-->>Team: DirectChat
        Team->>QA: stream conversational reply directly
    else UserIntent::KnowledgeRetrieval
        Router-->>Team: KnowledgeRetrieval { queries }
        Team-->>Client: SSE Event: Progress { stage: "router", message: "Queries generated" }

        loop For each extracted query (max 3)
            Team->>RAG: Execute Tool Search (JiraTool / ConfluenceTool / R2RTool)
            RAG-->>Team: Search Result Content
            Team-->>Client: SSE Event: Progress { stage: "searcher", message: "Search completed" }
        end

        Team->>QA: stream_prompt(synthesize search results in detected_language)
    end

    loop Stream Tokens
        QA-->>Team: StreamedAssistantContent::Text(delta)
        Team-->>Client: SSE Event: Delta(chunk)
    end
    Team-->>Client: SSE Event: Done
```

---

> *Related: [Component Structure](component_structure) · [API Contracts](api_contracts)*
