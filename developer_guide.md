---
iso_doc_type: "Procedure"
iso_viewpoint: "DeploymentView"
type: "operations"
title: "Developer Onboarding & Local Execution Guide"
description: "Step-by-step developer guide for building, running tests, linting, and running mock services locally."
tags: ["developer_guide", "onboarding", "cargo", "testing"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# Developer Onboarding & Local Execution Guide

## 1. Prerequisites

- **Rust**: 1.80+ (stable toolchain)
- **Docker & Docker Compose**: For local LiteLLM, Kafka, and R2R dependencies.

---

## 2. Common Development Commands

```bash
# 1. Run local mock services (Jira, Confluence, LiteLLM stubs)
cargo run --bin mock_services

# 2. Start microservice in development mode
cargo run --bin fastapi-autogen-team

# 3. Execute full unit and integration test suite
cargo test --workspace

# 4. Check formatting and clippy lints
cargo fmt --all -- --check
cargo clippy --workspace -- -D warnings
```

---

> *Related: [Deployment View](deployment_view) · [API Contracts](api_contracts)*
