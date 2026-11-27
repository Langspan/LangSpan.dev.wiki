Edit admission is request-based and idempotent: hooks/clients send typed commands, daemon evaluates conflicts and staleness, then returns outcomes and records events.

```mermaid
sequenceDiagram
  participant H as Hook
  participant D as Daemon
  participant C as Core
  H->>D: Admit request
  D->>C: Decide
  C-->>D: Admitted or Refused
  D-->>H: Outcome
```

- [Admission model](https://github.com/Langspan/LangSpan.dev/blob/main/crates/langspan-core/src/admission.rs)
