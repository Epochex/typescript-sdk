---
'@modelcontextprotocol/core': patch
---

Honor `notifications/cancelled` for JSON-RPC request id `0`. The cancel path used a truthiness check, so valid zero-valued ids were ignored and the in-flight handler kept running.
