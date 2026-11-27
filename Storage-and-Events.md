State is event-first and persisted locally. Current views are derived from stored events plus receipts.

| Area | Summary |
| --- | --- |
| Event log | Ordered coordination activity |
| Receipts | Retry identity and mutation safety |
| Derived state | Rebuilt from validated records |
| Retention | Optional bounded compaction |

- [Store](https://github.com/Langspan/LangSpan.dev/blob/main/src/store.rs)
- [Retention](https://github.com/Langspan/LangSpan.dev/blob/main/src/store/retention.rs)
