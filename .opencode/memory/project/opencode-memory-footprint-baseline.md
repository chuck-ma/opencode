---
description: OpenCode 单进程及多进程内存占用归因基线数据。当需要判断内存是否异常、定位膨胀来源、或向上游提 issue 时读。
---

# OpenCode Memory Footprint Baseline

> 测量时间：2026-04-20，opencode 版本为当时 latest，macOS ARM64，24GB RAM

## 核心结论

1. **RSS 不可信**，macOS 上必须用 `footprint -p <pid>` 看真实占用，用 `vmmap -summary <pid>` 拆分结构
2. **单进程空基线 324 MB**（空目录 + 空 session），这是 Go + Bun + WebKit runtime 的地板价
3. **项目体量几乎不影响内存**（大项目 fresh session 只比空目录多 +18 MB）
4. **长对话历史是单进程膨胀主因**（+157 MB，占单进程的 1/3），主要在 WebKit/JS 堆
5. **多进程线性放大**是总量第一大头（4 进程独占合计 ~2.1 GB）

## 归因矩阵

| 因素 | 贡献量 | 占比（单进程） | 确信度 |
|------|--------|---------------|--------|
| 二进制/runtime 基线 | 324 MB | — | 高 |
| **SQLite mmap（8GB 主 DB）** | **134-260 MB** | — | **高** |
| session 历史累积 | +157 MB | — | 高 |
| 项目体量 | +18 MB | — | 高 |
| 多进程重复装载（4 进程 vs 1 进程） | +1750 MB | — | 中 |

## 关键数据点

### 指标对比（4 进程快照）

| 指标 | 合计 | 说明 |
|------|------|------|
| RSS | 4413 MB | 虚报，包含共享只读页 |
| Footprint | 2537 MB | 较准，但仍含可回收页 |
| 真实独占（dirty + 1 份共享 __TEXT） | 2092 MB | 最准 |

### 内存结构拆分（单进程）

- `__TEXT`（代码段）：~422 MB 虚拟 / ~235 MB 驻留，dirty=0，多进程共享同一份物理内存
- `IOAccelerator`（SQLite mmap）：每进程 134-260 MB dirty，随 DB 大小增长
- `MALLOC`（Go/native 堆）：DefaultMallocZone ALLOCATED 仅 20-23 MB，不是大头
- WebKit malloc：主要膨胀来源，reclaimable 部分高（4 进程合计 ~1.2 GB 可回收但未回收）

### SQLite DB 大小（关键发现）

- 主 DB：`~/.local/share/opencode/opencode.db` = **8.5 GB**
- role DB：stock-analyst 136MB、linghu 198MB
- 4 个 heartbeat 进程都打开同一个 8.5GB 主 DB
- Bun 的 SQLite 默认 mmap 整个 DB，导致 IOAccelerator 区域膨胀

## 可控优化方向

1. **SQLite mmap patch** ✅ 已验证（分支 `chuck/mmap-size-zero-experiment`）
   - `PRAGMA mmap_size = 0`，IOAccelerator dirty 从 122MB 降到 0，单进程 footprint 减 350MB
   - 上游 PR #22428 未合并，我们 fork 可先用
2. **compaction** — 对长 session 主动 compact，减少后续 turn 的历史加载（待验证）
3. **DB 瘦身** — 主 DB 8.5GB，归档/清理老 session，VACUUM 压缩（待执行）
4. **监控用 footprint 不用 RSS** — 避免被虚高数字误导

## 上游已知问题

| Issue | 说明 |
|-------|------|
| #20695 | Memory Megathread，官方集中修 |
| #22429 / PR #22428 | SQLite mmap（OPEN 未合并） |
| #18136 | prompt loop 每步全量加载历史 |
| #22198 | SSE CLOSE_WAIT 泄露 |

## 上游问题（我们改不了）

- 单进程 324 MB runtime floor
- WebKit/Bun/JS heap 保留策略不积极释放
- prompt loop 全量加载历史（#18136）

## 证据

- 原始采样数据：`.opencode/plans/20260420-memory-footprint-diagnosis/raw-samples/`
- 归因报告：`.opencode/plans/20260420-memory-footprint-diagnosis/report.md`
