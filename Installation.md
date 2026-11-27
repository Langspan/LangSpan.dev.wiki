## Release install

```sh
curl -fsSL https://github.com/Langspan/LangSpan.dev/releases/latest/download/install.sh | sh
```

## Source build

```sh
git clone https://github.com/Langspan/LangSpan.dev.git
cd LangSpan.dev
cargo build --workspace --release --locked
```

Then run `langspan setup`.

Ref: [docs/install.md](https://github.com/Langspan/LangSpan.dev/blob/main/docs/install.md).
