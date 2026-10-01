---
iso_doc_type: "Description"
iso_viewpoint: "ComponentView"
type: "module"
title: "fastapi-autogen-team — Professional Wiki"
description: "Enterprise documentation hub for fastapi-autogen-team microservice under ISO 42010 and 15289 standards."
tags: ["iso42010", "okf", "home"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# fastapi-autogen-team — Professional Wiki

Welcome to the **fastapi-autogen-team** enterprise architecture wiki. This service implements a high-performance Rust multi-agent pipeline providing streaming OpenAI-compatible Chat Completions integrated with enterprise knowledge stores (**Jira**, **Confluence**, and **R2R GraphRAG**).

---

## 🏠 Quick Navigation

| Section | Description |
|:---|:---|
| [🏗️ ISO 42010 Overview](iso_42010_overview) | Architecture Description map, viewpoints, and stakeholders |
| [🌐 System Context](system_context) | C4 Context diagram, system boundaries, and integrations |
| [⚙️ Component Structure](component_structure) | DDD layer hierarchy and Rig tool abstractions |
| [🔄 Runtime Sequences](runtime_sequences) | Multi-agent execution sequence and SSE token streaming |
| [🔒 Security View](security_view) | Zero-trust trust boundaries, JWT auth, and Vault secrets |
| [🚀 Deployment View](deployment_view) | Kubernetes topology and Prometheus monitoring |
| [📖 Developer Guide](developer_guide) | Local setup, testing commands, and mock services |
| [✅ Quality Evaluation](iso_25010_quality) | ISO 25010 product quality evaluation |
| [📑 API Contracts](api_contracts) | Chat Completions endpoint specification |
| [📚 Glossary](GLOSSARY) | Ubiquitous language and domain terminology |
| [📑 Master Index](index) | Comprehensive index of all documentation pages |

---

## 📊 Architecture at a Glance

```mermaid
graph TD
    CLIENT["OpenAI Client / WebUI"] -->|"POST /agent/api/v1beta/chat/completions"| ROUTE["interface::http::routes"]
    ROUTE --> HANDLER["interface::http::handlers"]
    HANDLER --> TEAM["domain::agent::team::AgentTeam"]
    
    TEAM --> ROUTER["domain::agent::router::IntentRouter"]
    ROUTER -->|"Direct Chat"| QA["Direct QA Streaming"]
    ROUTER -->|"Knowledge Query"| TOOLS["infrastructure::tools (Jira, Confluence, R2R)"]
    
    TOOLS --> QA
    QA -->|"Server-Sent Events"| CLIENT
```

---

> *Related: [Component Structure](component_structure) · [Master Index](index)*
