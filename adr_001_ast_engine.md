---
iso_doc_type: "Policy"
iso_viewpoint: "ArchitectureDecision"
type: "architecture"
title: "ADR 001: Local Deterministic AST Engine Selection"
description: "Architectural Decision Record governing local AST extraction over remote LLM hallucination for documentation."
tags: ["adr", "iso42010", "ast", "pyreverse", "cargo_modules"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# ADR 001: Local Deterministic AST Engine Selection

## Status: Accepted

## Context
Codebase documentation must maintain 100% synchronization with implementation. Extracting class diagrams, struct fields, and relationships via LLMs introduces hallucination risk.

## Decision
All UML class diagrams, inheritance hierarchies, and data contracts must be derived deterministically via local AST engines (`cargo-modules`, Graphify AST, tree-sitter) before being documented in OKF Markdown.

## Consequences
- **Positive**: Zero hallucination of struct signatures and relationships.
- **Positive**: Fast, deterministic documentation updates during CI/CD.
- **Negative**: Requires local language toolchain available in development container.

---

> *Related: [Component Structure](component_structure)*
