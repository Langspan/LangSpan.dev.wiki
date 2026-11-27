LangSpan runs one daemon-backed coordination model consumed by hooks, CLI, and MCP.

```mermaid
flowchart LR
  Host[Host Hooks] --> CLI[CLI or Hook Adapter]
  CLI --> Daemon[Daemon]
  MCP[MCP Client] --> Adapter[MCP Adapter]
  Adapter --> Daemon
  Daemon --> Core[langspan-core]
  Daemon --> Graph[langspan-graph]
  Daemon --> Store[SQLite Store]
```

- [Daemon](https://github.com/Langspan/LangSpan.dev/blob/main/src/daemon.rs)
- [Protocol](https://github.com/Langspan/LangSpan.dev/blob/main/src/protocol.rs)
- [MCP](https://github.com/Langspan/LangSpan.dev/blob/main/src/mcp.rs)
