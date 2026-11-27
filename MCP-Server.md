## MCP adapter

`langspan mcp` serves typed tools over stdio and forwards them to shared coordination operations.

```mermaid
flowchart LR
  Client --> MCPTool
  MCPTool --> Daemon
  Daemon --> Core
  Core --> Store
```

Tool names are centralized in [src/tool_names.rs](https://github.com/Langspan/LangSpan.dev/blob/main/src/tool_names.rs), with handlers in [src/mcp.rs](https://github.com/Langspan/LangSpan.dev/blob/main/src/mcp.rs). Semantics are documented in [docs/usage/mcp.md](https://github.com/Langspan/LangSpan.dev/blob/main/docs/usage/mcp.md).
