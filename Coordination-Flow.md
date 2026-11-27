## Overlap handling

```mermaid
sequenceDiagram
  participant A as SessionA
  participant B as SessionB
  participant D as Daemon
  participant C as Core
  A->>D: admit
  D->>C: decide
  C-->>D: lease
  B->>D: admit
  D->>C: decide
  C-->>D: refusal
  A->>D: complete
```

Admission is cooperative and lease-based. Refusals return bounded conflict context; retries are request-id based.

Refs: [admission.rs](https://github.com/Langspan/LangSpan.dev/blob/main/crates/langspan-core/src/admission.rs), [core state machine](https://github.com/Langspan/LangSpan.dev/blob/main/crates/langspan-core/src/lib.rs).
