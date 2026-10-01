## 🏠 Navigation

- [Home](Home)
- [Master Index](index)
- [Glossary](GLOSSARY)

## 📊 Architecture (ISO 42010)

- [ISO 42010 Overview](iso_42010_overview)
- [System Context](system_context)
- [Component Structure](component_structure)
- [Runtime Sequences](runtime_sequences)
- [Data Models](data_models)
- [V2 Architecture](v2_architecture)
- [ADR 001: AST Engine](adr_001_ast_engine)

## 🔒 Security & Operations

- [Security View](security_view)
- [Deployment View](deployment_view)
- [Developer Guide](developer_guide)

## 📈 Quality & Specs

- [ISO 25010 Quality](iso_25010_quality)
- [API Contracts](api_contracts)
- [SRS Requirements](srs_requirements)

## 📦 Code Modules (1:1 Mirror)

### Application Layer
- [mod.rs](application_mod)
- [dtos.rs](application_dtos)

### Domain Layer
- [mod.rs](domain_mod)
- **Agent**
  - [mod.rs](domain_agent_mod)
  - [team.rs](domain_agent_team)
  - [router.rs](domain_agent_router)

### Infrastructure Layer
- [mod.rs](infrastructure_mod)
- [telemetry.rs](infrastructure_telemetry)
- **Tools**
  - [mod.rs](infrastructure_tools_mod)
  - [jira.rs](infrastructure_tools_jira)
  - [confluence.rs](infrastructure_tools_confluence)
  - [r2r.rs](infrastructure_tools_r2r)
  - [search.rs](infrastructure_tools_search)

### Interface Layer
- [mod.rs](interface_mod)
- **HTTP**
  - [mod.rs](interface_http_mod)
  - [routes.rs](interface_http_routes)
  - [handlers.rs](interface_http_handlers)
  - [middleware.rs](interface_http_middleware)
  - [validation.rs](interface_http_validation)

### Binary & Root Entries
- [lib.rs](lib)
- [main.rs](main)
- [mock_services.rs](bin_mock_services)
