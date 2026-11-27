## Shared contract surfaces

CLI, hooks, and MCP all map to the same operations.

```mermaid
flowchart LR
  CLI --> Router
  Hooks --> Router
  MCP --> Router
  Router --> Core
```

Refs: [src/main.rs](https://github.com/Langspan/LangSpan.dev/blob/main/src/main.rs), [src/cli/run.rs](https://github.com/Langspan/LangSpan.dev/blob/main/src/cli/run.rs), [docs/usage.md](https://github.com/Langspan/LangSpan.dev/blob/main/docs/usage.md).
