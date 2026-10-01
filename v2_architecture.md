---
iso_doc_type: "Description"
iso_viewpoint: "ArchitectureDescription"
type: "architecture"
title: "V2 Architecture: Conversational Memory & Intent Routing"
description: "Architectural overview of multi-turn conversational memory, intent router classification, and streaming optimizations."
tags: ["v2_architecture", "conversational_memory", "intent_router"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# V2 Architecture: Conversational Memory & Intent Routing

The V2 architecture introduces two major enhancements to the multi-agent pipeline:
1. **Multi-Turn Context Window**: Preserves historical messages while pruning expired tokens to maintain responsive latencies.
2. **Dynamic Intent Routing**: Skips heavy RAG search queries when users engage in small talk, greetings, or follow-ups resolved by memory.

```mermaid
graph TD
    REQ["Incoming User Query"] --> ROUTER{"Intent Router"}
    ROUTER -->|"Direct Chat / Small Talk"| DIRECT["Direct Response Agent"]
    ROUTER -->|"Knowledge Query"| RAG["Multi-Search RAG Agents"]
    
    DIRECT --> STREAM["SSE Token Stream"]
    RAG --> SYNTH["QA Synthesis Agent"] --> STREAM
```

---

> *Related: [Intent Router](domain_agent_router) · [Runtime Sequences](runtime_sequences)*
