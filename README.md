### Shiyang Zhang (张世洋)

**Systems & Backend Engineer** — 专注于 **Linux C++ 高并发网络编程、分布式 RPC 治理、内核沙箱隔离** 与高效开发者工具构建。

主导设计与实现了自研 **Pulse 微服务基础设施套件**（`PulseNet` → `PulseRPC & PulseConfig` → `PulseLive` / `PulseOJ`），覆盖从底层 epoll Reactor 网络引擎、强类型分布式 RPC 与热配置中心，到高并发直播弹幕与单路媒体中继引擎、以及基于 `seccomp-BPF` 沙箱的分布式在线判题集群全链路。

---

### Open Source Contributions

| 项目 | 角色 / 状态 | 核心贡献 |
| :--- | :---: | :--- |
| **[dragonflydb/dragonfly](https://github.com/dragonflydb/dragonfly)**<br>*(26k+ Stars · C++20 In-Memory DB)* | [![Merged](https://img.shields.io/badge/PR%20%239035-Merged-8957e5?style=flat-square)](https://github.com/dragonflydb/dragonfly/pull/9035)<br>**Contributor** | 修复 `BZPOPMIN`/`BZPOPMAX`/`BZMPOP` 阻塞超时解析中 `NaN`/`Inf` 及超大浮点导致的 C++ `float-cast-overflow` 未定义行为（UB），统一迁移至 `CmdArgParser` + `NotNan` + `WithinTimeoutLimit` 并补齐单测（[PR #9035](https://github.com/dragonflydb/dragonfly/pull/9035)，项目创始人 `romange` 亲自合入） |
| **[ossrs/srs](https://github.com/ossrs/srs)**<br>*(26k+ Stars · C++ Realtime Media Server)* | [![Merged](https://img.shields.io/badge/PR%20%234856-Merged-8957e5?style=flat-square)](https://github.com/ossrs/srs/pull/4856)<br>**Contributor** | 修复 `SrsHlsStream::serve_exists_session` 中互斥 `else if` 死代码导致真实 fMP4 `.m3u8` 播放列表里 `init.mp4` 丢失 `?hls_ctx` 会话上下文参数的 Bug，并补齐组合回归单测（[PR #4856](https://github.com/ossrs/srs/pull/4856)，项目创始人 `winlinvip` 亲自合入） |

---

### Pulse Stack Architecture

```text
┌─────────────────────────────┐      ┌──────────────────────────────────┐      ┌─────────────────────────────────┐
│          PulseNet           │      │      PulseRPC & PulseConfig      │      │      PulseLive  /  PulseOJ      │
│  C++11 Reactor Engine       │ ───► │  Typed RPC & Service Governance  │ ───► │  Live Danmaku Relay · Judge     │
│  epoll · SO_REUSEPORT · Log │      │  Registry · LB · Pub/Sub · WebUI │      │  WS Batch · MSE · seccomp-BPF   │
└─────────────────────────────┘      └──────────────────────────────────┘      └─────────────────────────────────┘
```

---

### Flagship Projects

| 项目 | 定位 | 核心架构与实测指标 | 状态与入口 |
| :--- | :--- | :--- | :---: |
| **[PulseNet](https://github.com/zhang-shiyang/PulseNet)** | 零依赖 C++11 高并发 Reactor 网络引擎 | 双模式接入（主从 Reactor / `SO_REUSEPORT` 多核分片 + 绑核）、`readv` 分散读、`EMFILE` 防护、高水位背压 + **发送缓冲硬上限熔断 / Buffer 自动缩容**、毫秒级 `TimerQueue`、优雅排干停机、无锁 Prometheus Metrics、4MB 双缓冲异步日志<br>**实测**：64B RTT **9.27 万 QPS** · Pipeline **78.6 万 QPS** · 异步日志 **1,035 万条/s（9.1x）** · **ASan/UBSan/TSan 三套 CI 全绿** · 8 套测试零 fd 泄漏 | [![CI](https://github.com/zhang-shiyang/PulseNet/actions/workflows/ci.yml/badge.svg)](https://github.com/zhang-shiyang/PulseNet/actions/workflows/ci.yml)<br>[架构](https://github.com/zhang-shiyang/PulseNet/blob/main/docs/architecture.md) · [压测](https://github.com/zhang-shiyang/PulseNet/blob/main/docs/benchmark.md) · [复盘](https://github.com/zhang-shiyang/PulseNet/blob/main/docs/bugfix-log.md) |
| **[PulseRPC & PulseConfig](https://github.com/zhang-shiyang/PulseRPC)** | C++11 分布式 RPC 框架与配置中心 | `PulseNet` / `Muduo` 双传输后端无缝切换、C++11 强类型模板 RPC、LV 帧安全校验、毫秒超时与断连零泄漏、IO/业务线程池解耦、多策略负载均衡（RR / Random / 一致性哈希）+ 故障转移、**节点级三态熔断器（Closed/Open/Half-Open）+ 协议级心跳探活**、Pub/Sub 热推送，内置带 Web 控制台的 `PulseConfig`<br>**实测**：**17,592 QPS / P99 1.48ms**（同口径领先原生 Muduo **+4.4%**）· 熔断/心跳/配置中心全链路测试全绿 | [![CI](https://github.com/zhang-shiyang/PulseRPC/actions/workflows/ci.yml/badge.svg)](https://github.com/zhang-shiyang/PulseRPC/actions/workflows/ci.yml)<br>[架构](https://github.com/zhang-shiyang/PulseRPC/blob/main/docs/architecture.md) · [压测](https://github.com/zhang-shiyang/PulseRPC/blob/main/docs/benchmark.md) · [复盘](https://github.com/zhang-shiyang/PulseRPC/blob/main/docs/bugfix-log.md) |
| **[PulseLive](https://github.com/zhang-shiyang/PulseLive)** | 分布式高并发直播弹幕与媒体中继引擎 | 100% 原生基于 `PulseNet` 手写零依赖 HTTP/1.1 + RFC 6455 WebSocket 网关（`SO_REUSEPORT` 多核接入、`TimerWheel` 心跳、`HighWaterMark` 慢消费者背压 + 8MB 硬熔断、严格掩码与 UTF-8 截断安全防护），50ms 时间窗批量合并扇出（Batch Fan-Out）、服务端单路二进制媒体中继（主播 O(1) 上行 + 迟到观众初始化头缓存 + 观众端 MSE 播放），`PulseRPC` 按 `room_id` 一致性哈希分片 + 故障转移与 `PulseConfig` 免重启热限流/全员禁言，前后台鉴权分离（`/` 与 `/studio`）<br>**实测**：128 并发 WS 扇出从 **2.67 万 → 12.74 万 msg/s（+4.77×）** · 系统调用 **-96%** · 0 丢包 · **7 套全链路与安全回归 + ASan CI 全绿** | [![CI](https://github.com/zhang-shiyang/PulseLive/actions/workflows/ci.yml/badge.svg)](https://github.com/zhang-shiyang/PulseLive/actions/workflows/ci.yml)<br>[架构](https://github.com/zhang-shiyang/PulseLive#architecture) · [实测](https://github.com/zhang-shiyang/PulseLive#verified-results-wsl2-ubuntu-2204-release-build) · [主页](https://github.com/zhang-shiyang/PulseLive) |
| **[PulseOJ](https://github.com/zhang-shiyang/PulseOJ)** | 分布式在线判题系统 | 基于 `PulseNet` + `PulseRPC` + `PulseConfig` 构建，支持判题节点动态扩缩容与故障自动转移、`seccomp-BPF` + `setrlimit` 内核级沙箱隔离、异步判题队列与提交历史、配置中心免重启热运维（维护开关/超时阈值毫秒级下发） | [![CI](https://github.com/zhang-shiyang/PulseOJ/actions/workflows/ci.yml/badge.svg)](https://github.com/zhang-shiyang/PulseOJ/actions/workflows/ci.yml)<br>[项目主页](https://github.com/zhang-shiyang/PulseOJ) |
| **[DroidSky](https://github.com/zhang-shiyang/DroidSky)** | 开源 Android 后台语音控屏 AI Agent | `Kotlin + Jetpack Compose` 原生单机架构，内置 `Silero VAD + SenseVoice (int8)` 离线中文语音引擎、无障碍控件树 + `Set-of-Mark` 红框视觉标注与自动降级、Android 13+ 原生 IME 直写（`flagInputMethodEditor`）、首步合并语境纠错与三态语音锁 / `windowGeneration` 防误点护栏<br>**实测**：离线模型冷启动 **1.9s** · 合并首步省 **1~1.5s** · Android 16 真机端到端验证 | [![Release](https://img.shields.io/github/v/release/zhang-shiyang/DroidSky?style=flat-square&label=v)](https://github.com/zhang-shiyang/DroidSky/releases/latest)<br>[架构](https://github.com/zhang-shiyang/DroidSky#%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84) · [复盘](https://github.com/zhang-shiyang/DroidSky#%E7%9C%9F%E6%9C%BA%E6%BC%94%E8%BF%9B%E4%B8%8E%E5%85%B3%E9%94%AE%E9%97%AE%E9%A2%98%E5%A4%8D%E7%9B%98) · [APK](https://github.com/zhang-shiyang/DroidSky/releases/latest) |
| **[GitHub Radar](https://github.com/zhang-shiyang/github-radar)** | 本地优先 GitHub 热门项目雷达 | `Next.js 16 + TypeScript + node:sqlite`（WAL 模式）零外部数据库架构，SSR 首屏直出、每日首次打开后台增量同步（近 7/30 天趋势 + 8 领域高星库）、双通道自动中文摘要与降级自愈、Token `401` 自动免鉴权降级与 Windows 系统代理自动桥接（`NODE_USE_ENV_PROXY`），提供每日趋势雷达与全站高速探索双视图及桌面静默一键启动<br>**实测**：本地总库 **515 个项目**（精选趋势 **119 个**、中文简介 **505 条零降级**）· 本地多词检索 **~14ms** · `build` / `tsc` / `eslint` 全绿 | [![Next.js 16](https://img.shields.io/badge/Next.js%2016-Local--First-0EA5E9?style=flat-square&logo=nextdotjs&logoColor=white)](https://github.com/zhang-shiyang/github-radar)<br>[特性](https://github.com/zhang-shiyang/github-radar#%E6%A0%B8%E5%BF%83%E7%89%B9%E6%80%A7) · [快速开始](https://github.com/zhang-shiyang/github-radar#%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B) · [主页](https://github.com/zhang-shiyang/github-radar) |
| **[WorldPulse](https://github.com/zhang-shiyang/world-pulse)** | 本地优先全球科技每日 AI 情报站 | `Python + FastAPI + SQLite` 单进程本地架构，`httpx` 异步并发抓取 4 板块 20 路全球科技 RSS/Atom 与正文提取、Windows 系统代理自动桥接（`winreg`）、按来源配额均衡采样、`SSE` 流式 3 分钟简报与 `asyncio.Semaphore(8)` 8 路后台中文预精编（卡片秒开零等待）<br>**实测**：**20 路全球一手信源**实时同步 **222 条**并预精编 **72 篇**中文精读 · `pytest` 端到端全绿 | [![FastAPI](https://img.shields.io/badge/FastAPI-Local--First-009688?style=flat-square&logo=fastapi&logoColor=white)](https://github.com/zhang-shiyang/world-pulse)<br>[特性](https://github.com/zhang-shiyang/world-pulse#%E6%A0%B8%E5%BF%83%E7%89%B9%E6%80%A7) · [快速开始](https://github.com/zhang-shiyang/world-pulse#%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B) · [主页](https://github.com/zhang-shiyang/world-pulse) |
| **[JobRadar](https://github.com/zhang-shiyang/job-radar)** | 本地优先国内全网求职雷达 | `Next.js 15 + TypeScript + node:sqlite`（WAL 模式）零外部数据库架构，15 源并发采集适配器（大厂官网 JSON API / 飞书招聘协议 / 国家 24365 平台 / GitHub 校招库）与单源故障隔离、`first_seen_at`/`last_seen_at` 增量生命周期与自动下架沉底、按企业聚合视图、学历自动解析与碎片 JD 导入<br>**实测**：**15/15 活源全通** · 单次同步 **1,620 岗 / 488 家企业**（含 **375 家**中小企、**1,579 岗**本科可投）· 本地端到端零错验收 | [![Local-First](https://img.shields.io/badge/Local--First-15%20Sources-2563EB?style=flat-square)](https://github.com/zhang-shiyang/job-radar)<br>[特性](https://github.com/zhang-shiyang/job-radar#%E6%A0%B8%E5%BF%83%E7%89%B9%E6%80%A7) · [结构](https://github.com/zhang-shiyang/job-radar#%E9%A1%B9%E7%9B%AE%E7%BB%93%E6%9E%84) · [主页](https://github.com/zhang-shiyang/job-radar) |
| **[OmniTutor](https://github.com/zhang-shiyang/omni-tutor)** | AI 全能私人名师学习工作台 | `Python + FastAPI + SQLite` 单进程架构，借鉴 Stanford STORM 多视角自动规划检索词并聚合 Wikipedia / DuckDuckGo / Tavily 正文去噪，`SSE` 流式生成 7 段式费曼讲义与 `Mermaid` 可视化图解，内置苏格拉底追问、费曼检验批改、学习路径地图拆解与一键 Markdown 导出<br>**实测**：兼容 DeepSeek / OpenAI / Ollama 等接口 · `pytest` **4/4** 端到端全绿 | [![FastAPI](https://img.shields.io/badge/FastAPI-AI%20Tutor-4F46E5?style=flat-square&logo=fastapi&logoColor=white)](https://github.com/zhang-shiyang/omni-tutor)<br>[架构](https://github.com/zhang-shiyang/omni-tutor#%E6%9E%B6%E6%9E%84%E4%B8%80%E8%A7%88) · [快速开始](https://github.com/zhang-shiyang/omni-tutor#%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B) · [主页](https://github.com/zhang-shiyang/omni-tutor) |
| **[DevDock](https://github.com/zhang-shiyang/dev-dock)** | 原生 Rust 开发者一键启动台 | `Rust + Tauri v2 (WebView2)` 单可执行文件原生桌面应用，零 Python 运行时与本地 HTTP 端口依赖；Win32 `CreateMutexW` + `FindWindowW` 严格单实例唤起、原生可执行程序任务栏单图标合并；支持进程树 + 本地端口双模启停、TCP 端口就绪探测自动开页与 400 行环形实时日志抽屉<br>**实测**：Release 单文件仅 **6.1 MB**（LTO + strip）· 毫秒级冷启动 · `cargo test` **3/3** 全绿（含真实子进程启停与日志捕获） | [![Rust](https://img.shields.io/badge/Rust-Tauri%20v2-DEA584?style=flat-square&logo=rust&logoColor=black)](https://github.com/zhang-shiyang/dev-dock)<br>[架构](https://github.com/zhang-shiyang/dev-dock#architecture) · [编译](https://github.com/zhang-shiyang/dev-dock#build-from-source) · [主页](https://github.com/zhang-shiyang/dev-dock) |
| **[LaunchCraft](https://github.com/zhang-shiyang/launch-craft)** | 开源项目全渠道推广工坊 | Python + FastAPI + SQLite 本地优先架构，解析真实代码仓库与压测文档，一键生成 7 大国内外主流渠道物料（掘金/知乎长文 + Mermaid、V2EX、小红书 3:4 轮播 PNG 卡片、X Thread、Show HN、Reddit、60s 视频脚本）与合规发布追踪看板<br>**实测**：支持本地目录/GitHub 链接解析 · 4 套小红书卡片主题一键导出 1080×1440 PNG · 完整 pytest 自动化测试覆盖 | [![FastAPI](https://img.shields.io/badge/FastAPI-7%20Channels-7C3AED?style=flat-square&logo=fastapi&logoColor=white)](https://github.com/zhang-shiyang/launch-craft)<br>[特性](https://github.com/zhang-shiyang/launch-craft#%E6%A0%B8%E5%BF%83%E7%89%B9%E6%80%A7) · [快速开始](https://github.com/zhang-shiyang/launch-craft#%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B) · [主页](https://github.com/zhang-shiyang/launch-craft) |
| **[AI-Studio](https://github.com/zhang-shiyang/ai-studio)** | 黑盒 ComfyUI 极简创作台 | FastAPI + WebSocket + ComfyUI 黑盒封装架构，将复杂节点工作流抽象为一键套餐（Z-Image Turbo 4K 超分、WAI-Illustrious、LTX-Video、Wan 2.2 TI2V、短剧分镜与 F5-TTS 配音），内置 syncio.Lock 单卡显存队列锁、引擎自动静默拉起与实时采样进度条<br>**实测**：8GB 显存单卡防 OOM 排队调度 · 支持参考图自动切换图生视频与端到端实时进度推送 | [![ComfyUI](https://img.shields.io/badge/ComfyUI-Black--Box%20UI-2563EB?style=flat-square)](https://github.com/zhang-shiyang/ai-studio)<br>[特性](https://github.com/zhang-shiyang/ai-studio#%E6%A0%B8%E5%BF%83%E7%89%B9%E6%80%A7) · [启动](https://github.com/zhang-shiyang/ai-studio#%E5%90%AF%E5%8A%A8%E6%96%B9%E5%BC%8F) · [主页](https://github.com/zhang-shiyang/ai-studio) |

---

### Core Stack

![C++](https://img.shields.io/badge/C++-11%2F17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-Tauri%20v2%20%7C%20Win32-000000?style=flat-square&logo=rust&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-epoll%20%7C%20seccomp--BPF-FCC624?style=flat-square&logo=linux&logoColor=black)
![CMake](https://img.shields.io/badge/CMake-Build%20%26%20CI-064F8C?style=flat-square&logo=cmake&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-Next.js-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-24%20%7C%20node%3Asqlite-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Local--First-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?style=flat-square&logo=redis&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Android%20%7C%20Compose-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Python](https://img.shields.io/badge/Python-FastAPI%20%7C%20AsyncIO-3776AB?style=flat-square&logo=python&logoColor=white)
![On-Device AI](https://img.shields.io/badge/AI%20Agent-ONNX%20%7C%20Vision-0EA5E9?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

### Contact

[![Email](https://img.shields.io/badge/Outlook-zhangshiyang2005%40outlook.com-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white)](mailto:zhangshiyang2005@outlook.com)
[![Gmail](https://img.shields.io/badge/Gmail-zhangshiyang797%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:zhangshiyang797@gmail.com)
