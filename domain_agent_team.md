---
iso_doc_type: "Specification"
iso_viewpoint: "ComponentView"
type: "module"
title: "domain::agent::team — Multi-Agent Team Coordinator"
source_path: "src/domain/agent/team.rs"
description: "Core multi-agent team orchestrating preprocessing, intent routing, parallel RAG searches, and streaming token responses."
tags: ["domain", "agent_team", "rag", "sse"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# `src/domain/agent/team.rs` — Multi-Agent Team Coordinator

> **Source**: `src/domain/agent/team.rs:L1-L481`  
> **Role**: Core business orchestration unit.

---

## UML Class Diagram

```mermaid
classDiagram
    class AgentTeam {
        -client: openai::Client
        +new()* Result~AgentTeam~
        +run(input: Input) Result~String~
        +run_stream(input: Input) Result~Pin~Box~Stream~~~
    }

    class AgentEvent {
        <<enumeration>>
        Progress { stage: String, message: String }
        Delta(String)
        Done
    }

    AgentTeam ..> AgentEvent : emits during streaming
```

---

## Key Methods
- `new() -> Result<Self>`: Instantiates client using `LITELLM_API_KEY` and `LITELLM_BASE_URL`.
- `run(&self, input: Input) -> Result<String>`: Executes blocking synchronous chat completion.
- `run_stream(&self, input: Input) -> Result<Pin<Box<dyn Stream<Item = AgentEvent> + Send>>>`: Returns SSE event stream emitting progress notifications and text deltas.

---

> *Related: [Intent Router](domain_agent_router) · [Runtime Sequences](runtime_sequences)*
