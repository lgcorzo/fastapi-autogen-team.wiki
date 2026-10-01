---
iso_doc_type: "Procedure"
iso_viewpoint: "DeploymentView"
type: "operations"
title: "ISO 42010 Deployment View: Kubernetes Topology & Container Specifications"
description: "Deployment View outlining Docker build topology, Kubernetes Deployment/Service manifests, and monitoring integration."
tags: ["iso42010", "deployment_view", "kubernetes", "docker"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# ISO 42010 Deployment View: Kubernetes Topology & Operations

## 1. Kubernetes Deployment Architecture

```mermaid
graph TB
    INGRESS["Ingress (Traefik)"] --> SVC["Service: autogen-team-svc (Port 8000)"]
    SVC --> POD1["Pod: autogen-team-1"]
    SVC --> POD2["Pod: autogen-team-2"]

    subgraph "Pod Environment"
        POD1 --> METRICS["/metrics endpoint"]
        POD1 --> HEALTH["/health endpoint"]
    end

    PROMETHEUS["Prometheus Server"] -->|Scrapes :8000/metrics| METRICS
```

---

## 2. Operational Environment Variables

| Variable | Description | Default |
|:---|:---|:---|
| `PORT` | HTTP Server listen port | `8000` |
| `LITELLM_BASE_URL` | LiteLLM gateway endpoint | `http://litellm:4000/v1` |
| `LITELLM_API_KEY` | API key for LiteLLM gateway | Required |
| `JIRA_URL` | Jira instance base URL | `https://jira.internal` |
| `CONFLUENCE_URL` | Confluence space base URL | `https://confluence.internal` |
| `R2R_URL` | R2R GraphRAG service endpoint | `http://r2r:8000` |

---

> *Related: [Developer Guide](developer_guide) · [Security View](security_view)*
