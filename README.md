### Shiyang Zhang (张世洋)

**Systems & Backend Engineer** — 专注于 **Linux C++ 高并发网络编程、分布式 RPC 治理、内核沙箱隔离** 与高效开发者工具构建。

主导设计与实现了自研 **Pulse 微服务基础设施套件**（`PulseNet` → `PulseRPC & PulseConfig` → `PulseOJ`），覆盖从底层 epoll Reactor 网络引擎、强类型分布式 RPC 与配置中心，到基于 `seccomp-BPF` 沙箱的分布式在线判题集群全链路。

---

### Pulse Stack Architecture

```text
┌─────────────────────────────┐      ┌──────────────────────────────────┐      ┌─────────────────────────────┐
│          PulseNet           │      │      PulseRPC & PulseConfig      │      │           PulseOJ           │
│  C++11 Reactor Engine       │ ───► │  Typed RPC & Service Governance  │ ───► │  Distributed Judge Cluster  │
│  epoll · SO_REUSEPORT · Log │      │  Registry · LB · Pub/Sub · WebUI │      │  seccomp-BPF · Async Queue  │
└─────────────────────────────┘      └──────────────────────────────────┘      └─────────────────────────────┘
```

---

### Flagship Projects

| 项目 | 定位 | 核心架构与实测指标 | 状态与入口 |
| :--- | :--- | :--- | :---: |
| **[PulseNet](https://github.com/zhang-shiyang/PulseNet)** | 零依赖 C++11 高并发 Reactor 网络引擎 | 双模式接入（主从 Reactor / `SO_REUSEPORT` 多核分片 + 绑核）、`readv` 分散读、`EMFILE` 防护、高水位背压、毫秒级 `TimerQueue`、优雅排干停机、无锁 Prometheus Metrics、4MB 双缓冲异步日志<br>**实测**：64B RTT **9.27 万 QPS** · Pipeline **78.6 万 QPS** · 异步日志 **1,035 万条/s（9.1x）** · 8 套测试零 fd 泄漏 | [![CI](https://github.com/zhang-shiyang/PulseNet/actions/workflows/ci.yml/badge.svg)](https://github.com/zhang-shiyang/PulseNet/actions/workflows/ci.yml)<br>[架构](https://github.com/zhang-shiyang/PulseNet/blob/main/docs/architecture.md) · [压测](https://github.com/zhang-shiyang/PulseNet/blob/main/docs/benchmark.md) · [复盘](https://github.com/zhang-shiyang/PulseNet/blob/main/docs/bugfix-log.md) |
| **[PulseRPC & PulseConfig](https://github.com/zhang-shiyang/PulseRPC)** | C++11 分布式 RPC 框架与配置中心 | `PulseNet` / `Muduo` 双传输后端无缝切换、C++11 强类型模板 RPC、LV 帧安全校验、毫秒超时与断连零泄漏、IO
