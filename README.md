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
| **[PulseRPC & PulseConfig](https://github.com/zhang-shiyang/PulseRPC)** | C++11 分布式 RPC 框架与配置中心 | `PulseNet` / `Muduo` 双传输后端无缝切换、C++11 强类型模板 RPC、LV 帧安全校验、毫秒超时与断连零泄漏、IO/业务线程池解耦、多策略负载均衡（RR / Random / 一致性哈希）+ 故障转移、Pub/Sub 热推送，内置带 Web 控制台的 `PulseConfig`<br>**实测**：**17,592 QPS / P99 1.48ms**（同口径领先原生 Muduo **+4.4%**） | [![CI](https://github.com/zhang-shiyang/PulseRPC/actions/workflows/ci.yml/badge.svg)](https://github.com/zhang-shiyang/PulseRPC/actions/workflows/ci.yml)<br>[架构](https://github.com/zhang-shiyang/PulseRPC/blob/main/docs/architecture.md) · [压测](https://github.com/zhang-shiyang/PulseRPC/blob/main/docs/benchmark.md) · [复盘](https://github.com/zhang-shiyang/PulseRPC/blob/main/docs/bugfix-log.md) |
| **[PulseOJ](https://github.com/zhang-shiyang/PulseOJ)** | 分布式在线判题系统 | 基于 `PulseNet` + `PulseRPC` + `PulseConfig` 构建，支持判题节点动态扩缩容与故障自动转移、`seccomp-BPF` + `setrlimit` 内核级沙箱隔离、异步判题队列与提交历史、配置中心免重启热运维（维护开关/超时阈值毫秒级下发） | [![CI](https://github.com/zhang-shiyang/PulseOJ/actions/workflows/ci.yml/badge.svg)](https://github.com/zhang-shiyang/PulseOJ/actions/workflows/ci.yml)<br>[项目主页](https://github.com/zhang-shiyang/PulseOJ) |
| **[GitHub Radar](https://github.com/zhang-shiyang/github-radar)** | 本地优先 GitHub 热门项目雷达 | Next.js + TypeScript + SQLite 本地优先架构，支持毫秒级全站检索、趋势聚合与自动中文摘要 | [项目主页](https://github.com/zhang-shiyang/github-radar) |

---

### Core Stack

![C++](https://img.shields.io/badge/C++-11%2F17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-epoll%20%7C%20seccomp--BPF-FCC624?style=flat-square&logo=linux&logoColor=black)
![CMake](https://img.shields.io/badge/CMake-Build%20%26%20CI-064F8C?style=flat-square&logo=cmake&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-Next.js-3178C6?style=flat-square&logo=typescript&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Local--First-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?style=flat-square&logo=redis&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

### Contact

[![Email](https://img.shields.io/badge/Outlook-zhangshiyang2005%40outlook.com-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white)](mailto:zhangshiyang2005@outlook.com)
[![Gmail](https://img.shields.io/badge/Gmail-zhangshiyang797%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:zhangshiyang797@gmail.com)
````直接点右上角复制，全选替换 `zhang-shiyang/README.md` 即可：

````markdown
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
| **[PulseRPC & PulseConfig](https://github.com/zhang-shiyang/PulseRPC)** | C++11 分布式 RPC 框架与配置中心 | `PulseNet` / `Muduo` 双传输后端无缝切换、C++11 强类型模板 RPC、LV 帧安全校验、毫秒超时与断连零泄漏、IO/业务线程池解耦、多策略负载均衡（RR / Random / 一致性哈希）+ 故障转移、Pub/Sub 热推送，内置带 Web 控制台的 `PulseConfig`<br>**实测**：**17,592 QPS / P99 1.48ms**（同口径领先原生 Muduo **+4.4%**） | [![CI](https://github.com/zhang-shiyang/PulseRPC/actions/workflows/ci.yml/badge.svg)](https://github.com/zhang-shiyang/PulseRPC/actions/workflows/ci.yml)<br>[架构](https://github.com/zhang-shiyang/PulseRPC/blob/main/docs/architecture.md) · [压测](https://github.com/zhang-shiyang/PulseRPC/blob/main/docs/benchmark.md) · [复盘](https://github.com/zhang-shiyang/PulseRPC/blob/main/docs/bugfix-log.md) |
| **[PulseOJ](https://github.com/zhang-shiyang/PulseOJ)** | 分布式在线判题系统 | 基于 `PulseNet` + `PulseRPC` + `PulseConfig` 构建，支持判题节点动态扩缩容与故障自动转移、`seccomp-BPF` + `setrlimit` 内核级沙箱隔离、异步判题队列与提交历史、配置中心免重启热运维（维护开关/超时阈值毫秒级下发） | [![CI](https://github.com/zhang-shiyang/PulseOJ/actions/workflows/ci.yml/badge.svg)](https://github.com/zhang-shiyang/PulseOJ/actions/workflows/ci.yml)<br>[项目主页](https://github.com/zhang-shiyang/PulseOJ) |
| **[GitHub Radar](https://github.com/zhang-shiyang/github-radar)** | 本地优先 GitHub 热门项目雷达 | Next.js + TypeScript + SQLite 本地优先架构，支持毫秒级全站检索、趋势聚合与自动中文摘要 | [项目主页](https://github.com/zhang-shiyang/github-radar) |

---

### Core Stack

![C++](https://img.shields.io/badge/C++-11%2F17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-epoll%20%7C%20seccomp--BPF-FCC624?style=flat-square&logo=linux&logoColor=black)
![CMake](https://img.shields.io/badge/CMake-Build%20%26%20CI-064F8C?style=flat-square&logo=cmake&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-Next.js-3178C6?style=flat-square&logo=typescript&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Local--First-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?style=flat-square&logo=redis&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

### Contact

[![Email](https://img.shields.io/badge/Outlook-zhangshiyang2005%40outlook.com-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white)](mailto:zhangshiyang2005@outlook.com)
[![Gmail](https://img.shields.io/badge/Gmail-zhangshiyang797%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:zhangshiyang797@gmail.com)
````
