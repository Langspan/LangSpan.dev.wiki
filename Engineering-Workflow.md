## Required checks

| Type | Command |
| --- | --- |
| Build | `cargo build --workspace --release --locked` |
| Tests | `cargo nextest run --workspace --locked` + `cargo test --doc --workspace --locked` |
| Lint | `cargo clippy --workspace --all-targets --locked -- -D warnings` |
| Full gate | `sh scripts/check.sh` |

Refs: [docs/engineering.md](https://github.com/Langspan/LangSpan.dev/blob/main/docs/engineering.md), [docs/engineering-standard.md](https://github.com/Langspan/LangSpan.dev/blob/main/docs/engineering-standard.md).
