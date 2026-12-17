### Hi, I'm Shiyang Zhang (张世洋) 👋

C++ / Linux 后端开发者，专注于**高并发网络编程、RPC 框架与服务端系统工程**。  
平时喜欢通过手写底层轮子与工程化重构来打磨对操作系统、网络 IO 与并发编程的理解。

---

### Tech Stack

![C++](https://img.shields.io/badge/C++-11%2F17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-epoll%20%7C%20POSIX-FCC624?style=flat-square&logo=linux&logoColor=black)
![CMake](https://img.shields.io/badge/CMake-Build-064F8C?style=flat-square&logo=cmake&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?style=flat-square&logo=redis&logoColor=white)
![Git](https://img.shields.io/badge/Git-Workflow-F05032?style=flat-square&logo=git&logoColor=white)

---

### Featured Projects

| 项目 | 定位 | 核心技术与亮点 | 文档 |
| :--- | :--- | :--- | :---: |
| **[PulseNet](https://github.com/zhang-shiyang/backend-projects/tree/master/pulsenet)** | C++11 高并发 Reactor 网络引擎 | 主从 Reactor / `SO_REUSEPORT` 多核分片 + 绑核、`readv` 分散读、`EMFILE` 防忙等、高水位背压、毫秒定时、优雅排干、无锁 Prometheus Metrics、4MB 双缓冲异步日志（9.27 万 RTT QPS / 78.6 万 Pipeline QPS / 1,035 万条/s 异步日志） | [架构](https://github.com/zhang-shiyang/backend-projects/blob/master/pulsenet/docs/architecture.md)<br>[Bug复盘](https://github.com/zhang-shiyang/backend-projects/blob/master/pulsenet/docs/bugfix-log.md)<br>[压测](https://github.com/zhang-shiyang/backend-projects/blob/master/pulsenet/docs/benchmark.md) |
| **[PulseRPC & PulseConfig](https://github.com/zhang-shiyang/backend-projects/tree/master/pulserpc)** | C++11 分布式 RPC 框架与配置中心 | `PulseNet` / `Muduo` 双网络后端无缝切换、C++11 强类型模板 RPC、LV 帧防畸形包、毫秒超时与断连零泄漏清理、I/O 与业务线程池解耦、多策略负载均衡（轮询/随机/一致性哈希）+ 智能故障转移、Pub/Sub 热推送，落地带 Web 控制台的 `PulseConfig`（17,592 QPS / P99 1.48ms，领先 Muduo +4.4%） | [架构](https://github.com/zhang-shiyang/backend-projects/blob/master/pulserpc/docs/architecture.md)<br>[Bug复盘](https://github.com/zhang-shiyang/backend-projects/blob/master/pulserpc/docs/bugfix-log.md)<br>[压测](https://github.com/zhang-shiyang/backend-projects/blob/master/pulserpc/docs/benchmark.md) |
| **[GitHub Radar](https://github.com/zhang-shiyang/github-radar)** | 本地优先 GitHub 热门项目雷达 | Next.js + TypeScript + SQLite，毫秒级全站检索与自动中文摘要，本地优先架构 | [仓库主页](https://github.com/zhang-shiyang/github-radar) |
| **[oj](https://github.com/zhang-shiyang/backend-projects/tree/master/oj)** | 负载均衡式在线判题系统 | MVC 分层、多机负载均衡调度、子进程编译运行与 CPU/内存资源隔离 | [项目目录](https://github.com/zhang-shiyang/backend-projects/blob/master/%E7%9B%AE%E5%BD%95.md) |

---

### GitHub Overview

<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=zhang-shiyang&show_icons=true&theme=transparent&hide_border=true" height="150" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=zhang-shiyang&layout=compact&theme=transparent&hide_border=true" height="150" />
</p>

---

### Contact

[![Gmail](https://img.shields.io/badge/Gmail-zhangshiyang797%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:zhangshiyang797@gmail.com)
[![Outlook](https://img.shields.io/badge/Outlook-zhangshiyang2005%40outlook.com-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white)](mailto:zhangshiyang2005@outlook.com)
