---
iso_doc_type: "Description"
iso_viewpoint: "ComponentView"
type: "architecture"
title: "ISO 42010 Component View: Subsystems & UML 2.0 Class Diagrams"
description: "Component View detailing Domain-Driven Design layer structures, structs, traits, and UML 2.0 diagrams."
tags: ["iso42010", "component_view", "uml2", "class_diagram", "ddd"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# ISO 42010 Component View: Subsystems & UML 2.0 Class Diagrams

## 1. Domain-Driven Design Layer Hierarchy

The `fastapi-autogen-team` microservice enforces strict layer separation following Domain-Driven Design (DDD) principles:

```mermaid
graph TD
    INTERFACE["interface::http (Routes, Handlers, Middleware)"]
    APPLICATION["application (DTOs, Input, Message, Choice)"]
    DOMAIN["domain::agent (AgentTeam, IntentRouter, AgentEvent)"]
    INFRASTRUCTURE["infrastructure::tools (JiraTool, ConfluenceTool, R2RTool, Telemetry)"]

    INTERFACE --> APPLICATION
    INTERFACE --> DOMAIN
    DOMAIN --> APPLICATION
    DOMAIN --> INFRASTRUCTURE
```

---

## 2. UML 2.0 Class Diagram: Domain & Rig Tool Abstractions

```mermaid
classDiagram
    direction BT

    class AgentTeam {
        -client: openai::Client
        +new()* Result~AgentTeam~
        +run(input: Input) Result~String~
        +run_stream(input: Input) Result~Pin~Box~Stream~~~
    }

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

    class AgentEvent {
        <<enumeration>>
        Progress { stage: String, message: String }
        Delta(String)
        Done
    }

    class Tool {
        <<interface>>
        +definition()* ToolDefinition
        +call(args)* Result~String~
    }

    class JiraTool {
        +definition() ToolDefinition
        +call(args) Result~String~
    }

    class ConfluenceTool {
        +definition() ToolDefinition
        +call(args) Result~String~
    }

    class R2RTool {
        +definition() ToolDefinition
        +call(args) Result~String~
    }

    class SearchEngine {
        +search(query) Result~String~
    }

    AgentTeam --> IntentRouter : classifies intent
    IntentRouter ..> UserIntent : produces
    AgentTeam ..> AgentEvent : streams
    JiraTool ..|> Tool
    ConfluenceTool ..|> Tool
    R2RTool ..|> Tool
    AgentTeam --> JiraTool : delegates
    AgentTeam --> ConfluenceTool : delegates
    AgentTeam --> R2RTool : delegates
    AgentTeam --> SearchEngine : delegates
```

---

> *Related: [Runtime Sequences](runtime_sequences) · [Data Models](data_models) · [Agent Team](domain_agent_team)*
