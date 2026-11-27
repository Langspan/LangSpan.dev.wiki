Start with:

```sh
langspan mcp --state-dir /path/to/state
```

Tool naming and behavior:
- [Tool list](https://github.com/Langspan/LangSpan.dev/blob/main/src/tool_names.rs)
- [Adapter](https://github.com/Langspan/LangSpan.dev/blob/main/src/mcp.rs)
- [MCP usage](https://github.com/Langspan/LangSpan.dev/blob/main/docs/usage/mcp.md)

With `--tools hooked` and host `claude-code` or `codex`, admit/register tools are hidden while hooks are actively reporting.
