---
iso_doc_type: "Description"
iso_viewpoint: "ArchitectureDescription"
type: "architecture"
title: "Master Documentation Index — ISO Architecture Description"
description: "Master index of the fastapi-autogen-team documentation under ISO/IEC/IEEE 42010 and 15289 standards."
tags: ["iso42010", "iso15289", "index", "architecture_description"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# Master Documentation Index — fastapi-autogen-team

> **Standards Compliance**: [ISO/IEC/IEEE 42010:2022](https://www.iso.org/standard/74428.html) (Architecture Descriptions) & [ISO/IEC/IEEE 15289:2019](https://www.iso.org/standard/72242.html) (Life Cycle Information Items).

---

## Navigation & Entry Points

- [Home](Home) · [Glossary](GLOSSARY) · [Sidebar](_Sidebar)

---

## 1. Architecture Viewpoints (ISO 42010)

| Viewpoint | Document | Description |
|:---|:---|:---|
| **ArchitectureDescription** | [ISO 42010 Overview](iso_42010_overview) | Viewpoint index, stakeholders, and architectural concerns |
| **ContextView** | [System Context](system_context) | External boundaries, LiteLLM, Jira, Confluence, R2R |
| **ComponentView** | [Component Structure](component_structure) | DDD layer hierarchy and Rig tool abstractions |
| **SequenceView** | [Runtime Sequences](runtime_sequences) | End-to-end multi-agent pipeline and SSE token streaming |
| **ComponentView** | [Data Models](data_models) | OpenAI Chat Completion request and response DTO schemas |
| **ArchitectureDescription** | [V2 Architecture](v2_architecture) | Multi-turn memory and intent-based routing |
| **ArchitectureDecision** | [ADR 001: AST Engine](adr_001_ast_engine) | Decision record on local deterministic AST extraction |

---

## 2. Security & Governance (ISO 42010 SecurityView)

| Topic | Document | Description |
|:---|:---|:---|
| **SecurityView** | [Security Architecture](security_view) | Trust boundaries, JWT authentication, Vault secret injection |

---

## 3. Operations & Deployment (ISO 42010 DeploymentView & Procedures)

| Topic | Document | Description |
|:---|:---|:---|
| **DeploymentView** | [Deployment View](deployment_view) | Kubernetes manifests, containerization, and Prometheus scraping |
| **Procedure** | [Developer Guide](developer_guide) | Local build instructions, testing commands, and mock services |

---

## 4. Software Quality & Requirements (ISO 25010 & ISO 15289)

| Topic | Document | Description |
|:---|:---|:---|
| **QualityView** | [ISO 25010 Quality Evaluation](iso_25010_quality) | Functional suitability, performance, reliability evaluation |
| **Specification** | [API Contracts](api_contracts) | OpenAI-compatible Chat Completion endpoint contract |
| **Specification** | [SRS Requirements](srs_requirements) | Functional and non-functional requirements specification |

---

## 5. Module Architecture & Codebase Mirror (ISO 42010 ComponentView)

### Application Layer (`modules/application/`)
- [mod.md](application_mod) — Application layer root
- [dtos.md](application_dtos) — Data Transfer Objects (`Input`, `Output`, `Message`)

### Domain Layer (`modules/domain/`)
- [mod.md](domain_mod) — Domain layer root
- [agent/mod.md](domain_agent_mod) — Agent subsystem root
- [agent/team.md](domain_agent_team) — `AgentTeam` multi-agent pipeline coordinator
- [agent/router.md](domain_agent_router) — `IntentRouter` user query classifier

### Infrastructure Layer (`modules/infrastructure/`)
- [mod.md](infrastructure_mod) — Infrastructure layer root
- [telemetry.md](infrastructure_telemetry) — Prometheus metrics & OpenTelemetry
- [tools/mod.md](infrastructure_tools_mod) — Enterprise search tools registry
- [tools/jira.md](infrastructure_tools_jira) — Jira Cloud API adapter
- [tools/confluence.md](infrastructure_tools_confluence) — Confluence wiki adapter
- [tools/r2r.md](infrastructure_tools_r2r) — R2R GraphRAG vector adapter
- [tools/search.md](infrastructure_tools_search) — Search engine coordinator

### Interface Layer (`modules/interface/`)
- [mod.md](interface_mod) — Interface layer root
- [http/mod.md](interface_http_mod) — HTTP presentation subsystem root
- [http/routes.md](interface_http_routes) — Axum route mappings
- [http/handlers.md](interface_http_handlers) — Request controllers
- [http/middleware.md](interface_http_middleware) — Tracing & latency middleware
- [http/validation.md](interface_http_validation) — Payload validation rules

### Binary & Root Entries
- [lib.md](lib) — Crate library exports
- [main.md](main) — Server main binary
- [bin/mock_services.md](bin_mock_services) — Local mock services simulator
