## Component model

```mermaid
flowchart LR
  Hosts --> Hooks
  CLI --> Daemon
  MCP --> Daemon
  Hooks --> Daemon
  Daemon --> Core
  Core --> Store
  Daemon --> Graph
```

LangSpan is one Rust codebase: pure coordination logic in `langspan-core`, adapters in `src/`, event persistence in SQLite, and source indexing in `langspan-graph`.

Refs: [docs/architecture.md](https://github.com/Langspan/LangSpan.dev/blob/main/docs/architecture.md), [docs/security/threat-model.md](https://github.com/Langspan/LangSpan.dev/blob/main/docs/security/threat-model.md).
