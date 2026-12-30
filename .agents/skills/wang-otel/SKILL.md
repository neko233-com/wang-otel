---
name: wang-otel
description: "Build OTLP JSON metrics/traces and bounded HTTP export descriptors."
---

<!-- wang-library-agent-skill:v1 -->
# wang-otel

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-otel`, manifest version `0.1.0`, entry `src/Lib.wang`.
- Source revision: `a0b40744b1becc780b24b69fb6823cb44b1494a8` (reviewed source, not a release tag).
- Catalog source evidence: `4cc0d61ee8d0d4ed36aa3526a57a5bcda2480e8c` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Otel = { git = "https://github.com/neko233-com/wang-otel", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Otel;`. Do not silently update an existing lock.

## Choose the API

`CounterJson`, `HistogramJson`, `SpanJson`, `BuildHttpPost`, `ExportMetrics`, `ParseTraceparent`

- Validate trace/span IDs and context, construct metrics/traces payload, use local synthetic collector fixture and check export result.

## Boundaries

- No authenticated production collector, HTTPS/full OTLP transport or delivery guarantee from local mock alone.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Otel.test.wang`.
- Example from repo root: `wang test tests/Otel.test.wang --strict -j 1` and `wang test tests/Otel.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

- Current exact canonical source strict19f CWANG=0 ownership clean and VM 11/11 actual synthetic on Mac. Historical prior platform receipts remain separate.
