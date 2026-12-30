# wang-otel

[English](README.md) | 简体中文 | [自动生成双语 API](docs/API.html)

Wang 实现的 OpenTelemetry 指标、链路 JSON 构建器、按资源分组的 OTLP/HTTP 封装与 W3C traceparent 处理。字段编码遵循 [OTLP JSON protobuf 编码约定](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding)，并非完整 OpenTelemetry SDK 或 Collector。

## 约定与迁移

- `AttributesJson` 返回排序后的 `key` / `value.stringValue` 键值数组，不再返回旧版映射对象。64 位计数、整数及纳秒时间戳使用十进制 JSON 字符串，避免超过 JavaScript 安全整数范围时失真；状态和时序枚举使用整数。Span 要求合法非零小写十六进制 ID、正数且顺序正确的时间。
- `CounterJsonAt`、`GaugeJsonAt`、`HistogramJsonAt` 接收显式墙钟纳秒时间，适合确定性生成。累积指标 `start=0` 表示未知起始时间，正数时起点不能超过终点。简写版本通过宿主毫秒时钟乘一百万取得纳秒，无法读取或超界时拒绝。直方图仅 count/sum，不伪造分桶数据。
- 输入非法时构建器返回空串；导出返回 `Ok=false`。属性最多 128 项，键非空且最多 256 字节，值最多 4096 字节。服务名非空且最多 256 字节。每批最多 1024 个合法 JSON 对象，深度 32，每对象 4096 token，约 1 MiB 项目字节；仅做语法校验而非完整 OTLP Schema 校验。禁止拼接不可信数据或输出敏感信息。
- `ParseTraceparent` 解析版本 00 与完整八位标志，`ChildTraceparent` 保留标志。`FormatTraceparent` 新建头只根据布尔采样位。`SpanJson` 的 status 参数仍是业务状态：零为成功，非零为失败。
- `ExportJson` 为离线组合封装；`ExportMetrics`、`ExportTraces` 分别发送到 `/v1/metrics` 与 `/v1/traces`。现有传输为可信端点明文 HTTP，不支持 TLS；本次不改变 HTTP framing 或部分成功响应解析。验证仅使用回环测试，不连接真实监控服务。

## 验证与文档生成

```sh
wang test tests/Otel.test.wang --strict -j 1
wang test tests/Otel.test.wang --strict --native -j 1
wang run tests/smoke.wang
wang run tools/GenerateApi.wang
```

Wang 1.0.9 macOS arm64 实测 VM 11 项、Native 11 项全过，包含真实回环导出。双语 HTML 从源代码注释及 22 个公开函数签名自动生成，重复生成结果一致。


2026-12-29：旧声明迁移到 `const`；当前 Mac arm64 编译器严格 VM/native 各 11/11。

Canonical source uses `Otel` code-visible dependency/import alias, exact `src/Lib.wang` entry and unchanged Git distribution identity. Actual CWANG=0 Mac strict retirement19f2689: ownership clean and 11/11 existing synthetic VM tests. No new live endpoint/native/platform/production claim.
