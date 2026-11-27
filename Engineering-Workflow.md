Minimum contributor baseline:

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo nextest run --workspace --locked
cargo test --doc --workspace --locked
```

Policy and standards:
- [Engineering](https://github.com/Langspan/LangSpan.dev/blob/main/docs/engineering.md)
- [Process](https://github.com/Langspan/LangSpan.dev/blob/main/docs/development-process.md)
- [Standard](https://github.com/Langspan/LangSpan.dev/blob/main/docs/engineering-standard.md)
