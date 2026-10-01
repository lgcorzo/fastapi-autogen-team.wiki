---
iso_doc_type: "Specification"
iso_viewpoint: "ComponentView"
type: "module"
title: "lib.rs — Crate Root & Module Exports"
source_path: "src/lib.rs"
description: "Root module exporting domain, application, infrastructure, and interface subsystems."
tags: ["rust", "crate_root", "lib"]
timestamp: "2026-10-01T14:00:00Z"
generated: "agent:okf-professional-documenter"
verified: "true"
last_verified_commit: "297ec09"
---

# `src/lib.rs` — Crate Root

> **Source**: `src/lib.rs`  
> **Layer**: Workspace Entrypoint

---

## Module Hierarchy

```mermaid
graph TB
    LIB["src/lib.rs"]
    LIB --> APP["application/"]
    LIB --> DOM["domain/"]
    LIB --> INF["infrastructure/"]
    LIB --> INT["interface/"]

    style LIB fill:#9C27B0,stroke:#6A1B9A,color:#fff
```

---

> *Related: [Architecture Overview](iso_42010_overview)*
