# wang-otel

English | [简体中文](README-CN.md) | [Generated bilingual API reference](docs/API.html)

Wang OpenTelemetry metric and span JSON builders, resource-scoped OTLP/HTTP JSON envelopes, and W3C traceparent handling. Uses the [OTLP JSON protobuf encoding contract](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding) for attributes, integer fields and enum values; not a complete OpenTelemetry SDK or collector.

## Wire contracts and migration

- `AttributesJson` returns sorted `KeyValue` array with `key` and `value.stringValue`, **not** the old map-shaped representation. All 64-bit counts, integer values and nanosecond timestamps use decimal JSON strings so values above JavaScript's safe integer range survive. Status and temporality enums encode integers. Span builders require valid lowercase nonzero hexadecimal trace/span IDs and positive ordered times.
- `CounterJsonAt`, `GaugeJsonAt`, and `HistogramJsonAt` accept explicit wall-clock nanoseconds, recommended for deterministic generation. For cumulative metrics `start=0` omits the unknown start timestamp; otherwise start must not exceed time. Convenience `CounterJson`, `GaugeJson`, `HistogramJson` use host wall-clock millisecond time multiplied by one million, rejecting unavailable/out-of-range time. Histograms are count/sum only; no fabricated bucket distribution.
- Invalid input returns an empty string from builders or `Ok=false` from exports. Attributes: max 128, nonempty keys ≤256 bytes, values ≤4096 bytes. Resource service name: nonempty ≤256 bytes. A batch accepts at most 1024 syntactically valid JSON objects, depth 32, 4096 tokens/object, and about 1 MiB of item data; this is syntactic validation, not full OTLP schema validation. Never concatenate untrusted telemetry into a body or log secrets.
- `ParseTraceparent` parses version 00 and the complete flags byte; `ChildTraceparent` preserves the parsed flags. `FormatTraceparent` creates a new header with the boolean sampling bit only. The status argument to `SpanJson` remains application-style: zero success, nonzero error.
- `ExportJson` combines metrics/spans for offline usage only. `ExportMetrics` and `ExportTraces` send separate envelopes to `/v1/metrics` and `/v1/traces`. Their existing transport is plaintext HTTP on a trusted endpoint, no TLS. HTTP framing and partial-success response decoding are not upgraded by this change. No live collector, upstream dependency or production telemetry was used for these tests.

## Verify and generate docs

```sh
wang test tests/Otel.test.wang --strict -j 1
wang test tests/Otel.test.wang --strict --native -j 1
wang run tests/smoke.wang
wang run tools/GenerateApi.wang
```

Wang 1.0.9 macOS arm64: 11 VM and 11 native tests including real loopback export; the generated HTML contains all 22 public function signatures from source metadata and regenerates deterministically.


2026-12-29: canonical Wang `const` declaration migration. Current Mac arm64
compiler passed strict VM/native targeted suites 11/11 each. This receipt
does not add production transport, TLS or cross-platform guarantees.

Canonical source uses `Otel` code-visible dependency/import alias, exact `src/Lib.wang` entry and unchanged Git distribution identity. Actual CWANG=0 Mac strict retirement19f2689: ownership clean and 11/11 existing synthetic VM tests. No new live endpoint/native/platform/production claim.
