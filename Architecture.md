# 架构设计

> **一句话**：给要改代码或排障的人看的「一次 UI 刷新到底经过哪几个线程」——读完能判断问题落在主线程、consumer 还是 tokio runtime。

**相关页面**：[使用指南](Usage) · [安装与构建](Install) · [常见问题](FAQ) · [首页](Home)

> [!NOTE]
> 本页与仓库 develop 分支同步，版本声明见 [首页](Home)。仓库：[GitHub](https://github.com/pengtang1024/docker-panel) · [Gitee](https://gitee.com/pengtang1024/docker-panel)；Wiki 入口：[GitHub Wiki](https://github.com/pengtang1024/docker-panel/wiki) · [Gitee Wiki](https://gitee.com/pengtang1024/docker-panel/wikis)。

Docker Panel 采用 **Slint 原生 GUI + 纯软件渲染器 + 三线程消息架构**。列表即时性由 **Docker `/events` 事件订阅驱动**（`event_watch::spawn`），**没有定时兜底轮询**。本页描述代码现状；内部细节以 §1 下钻表里的权威源为准。

## 目录

| # | 章节 | 你会在这里找到 |
|:--:|------|----------------|
| 1 | [权威源索引（in-tree 文档）](#1-权威源索引in-tree-文档) | 线程 / UI / 列表 / bollard / 更新清单的权威源 |
| 2 | [技术栈](#2-技术栈精确版本) | 精确版本与版本特有的 API 约束 |
| 3 | [线程模型](#3-线程模型三线程事件驱动) | 三线程各自职责与消息走向 |
| 4 | [事件驱动](#4-事件驱动列表即时性的唯一来源) | 列表即时性的唯一来源与断流退避 |
| 5 | [consumer 两阶段泵](#5-consumer-两阶段泵--状态写入纪律) | 锁内 drain / 锁外 invoke 的铁律 |
| 6 | [AppState 拆分](#6-appstate-按职责拆分) | 状态子模块与关键结构 |
| 7 | [消息流](#7-消息流msg-变体) | `Msg` 各变体的触发源与 UI 行为 |
| 8 | [自动更新](#8-自动更新静态清单三级回退) | 静态清单三级回退与 fail closed |
| 9 | [日志架构](#9-日志架构) | 断流补齐、洪峰抽样、四态提示 |
| 10 | [Slint UI 分层](#10-slint-ui-分层与依赖方向摘要) | 依赖方向与关键列宽约束 |
| 11 | [Rust 模块分层](#11-rust-模块分层与依赖方向摘要) | 四层依赖方向与线程纪律 |
| 12 | [设计取舍](#12-设计取舍为什么这样设计) | 「为什么这样设计」的决定与理由 |
| 13 | [数据流](#13-数据流双向fenced-text) | 正向 / 反向两条链路的 ASCII 图 |
| 14 | [Docker 接入约定](#14-docker-接入约定) | 连接、超时、bollard 0.21 坑条 |

## 1. 权威源索引（in-tree 文档）

| 主题 | 权威源（GitHub） | 镜像（Gitee） |
|------|------------------|----------------|
| 架构总纲 / 模块地图 | [architecture.md](https://github.com/pengtang1024/docker-panel/blob/develop/docs/architecture.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/docs/architecture.md) |
| 线程 / 消息 / 回调 | [线程模型](https://github.com/pengtang1024/docker-panel/blob/develop/docs/arch/threading.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/docs/arch/threading.md) |
| Slint 交互 | [ui-interaction.md](https://github.com/pengtang1024/docker-panel/blob/develop/docs/arch/ui-interaction.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/docs/arch/ui-interaction.md) |
| 列表布局 / 列宽契约 | [list-layout.md](https://github.com/pengtang1024/docker-panel/blob/develop/docs/arch/list-layout.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/docs/arch/list-layout.md) |
| Docker / bollard 坑 | [docker-bollard.md](https://github.com/pengtang1024/docker-panel/blob/develop/docs/arch/docker-bollard.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/docs/arch/docker-bollard.md) |
| 更新清单与 CDN 分发 | [update-manifest.md](https://github.com/pengtang1024/docker-panel/blob/develop/docs/arch/update-manifest.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/docs/arch/update-manifest.md) |

## 2. 技术栈（精确版本）

| 组件 | 精确版本 | Feature / 备注 |
|------|----------|----------------|
| Rust | stable（MSRV **1.99**） | edition 2021；`rust-toolchain.toml` 固定 stable 通道（rustfmt / clippy），`Cargo.toml` 声明 `rust-version = "1.99"`，CI 固定 `1.99.1` |
| Slint | **1.18.1** | `backend-winit` + `renderer-software` + `software-renderer-systemfonts` + `compat-1-18` + `std`；strict 模式（无 compat-1-2）已验证编译通过 |
| slint-build | **1.18.1** | build-dependency；`compile_with_config` + `with_bundled_translations("translations")` |
| Slint Material Components | **1.1.0** | 项目内 `material-1.1.0/`（MIT）；只用到 ScrollView / ListView + MaterialPalette 色板，未使用 Modal / Dialog |
| bollard | **0.21** | Docker Engine API 纯 async 客户端；版本特有类型坑见 docker-bollard.md（唯一权威源） |
| tokio | **1.x** | `rt-multi-thread` + `macros` + `time` + `sync` + `rt`（`default-features=false`）；必须多线程 runtime，spawn 前 `handle().clone()` |
| futures / futures-util | **0.3** | futures-util 提供 `StreamExt`（`.next().await`），需显式引入 |
| serde_json | **1.x** | bollard 内部序列化 / GitHub release JSON 解析 |
| anyhow | **1.x** | 错误上下文 |
| sha2 | **0.10** | 自动更新包 SHA-256 校验；HTTP 走系统 `curl`，**不引入 TLS crate** |
| arboard | **3.x** | 剪贴板；Wayland 走 data-control 协议 |
| 渲染 | — | 纯软件渲染器，无 Vulkan / GL / WGPU 依赖，deb 包不依赖 `libgl1` |
| 构建优化 | — | `opt-level="z"` + LTO + `codegen-units=1` + `panic="abort"` + strip（二进制约 13MB） |

## 3. 线程模型（三线程，事件驱动）

```text
① 数据来源（tokio runtime，多线程）
   docker /events 订阅 · 6s stats · 30s /system/df
   主题监听 · bollard API 调用 · follow_logs 流
        │ 所有结果统一 tx.send(Msg)，不直接碰 Slint Model
        ▼
② 汇聚（consumer 线程，独占 mpsc::Receiver<Msg>，不进 Mutex）
   recv_timeout(≤100ms) 循环 → 分批 drain（≤2048 条/批）
   pending.merge 聚合 → 120ms / 250ms 节流 apply
   只重建变化区域 → drop lock
        │ 锁外 invoke_from_event_loop，闭包只读 clone 的参数
        ▼
③ 渲染（主线程，ui.run() 阻塞）
   UI 回调：搜索 / 排序 / 操作 / 快捷键 → 回调里 tx.send(Msg)
   窗口关闭 → shutdown = true → consumer ≤100ms break
   Mutex<AppState> 由两侧共享，锁内绝不做慢操作
```

### 定时任务只剩三项（tokio interval，不是 Slint Timer）

软件渲染器 + MCP 模式下 Slint Timer 不触发，定时任务全部走 tokio interval：

| 周期 | 任务 | 说明 |
|------|------|------|
| 6s | 所有运行中容器 stats（`bootstrap::spawn_stats_interval`） | join_all 整轮打包成一条 `StatsBatch`，CPU% 用双采样差值，首帧用 `precpu_stats` 兜底 |
| 30s | 磁盘占用 `bootstrap::spawn_disk_usage_interval` | `/system/df?type=volume` 与 `?type=container` 并行采样 |
| — | 主题监听 | `dconf watch` 事件驱动 + 5s gsettings 兜底；阻塞读放独立 reader 线程 |

**列表刷新没有任何定时任务**：它是 `event_watch::spawn` 常驻订阅 Docker `/events` 的结果。

## 4. 事件驱动：列表即时性的唯一来源

`event_watch::spawn` 常驻消费 Docker `/events`（只筛 `container` / `image` / `network` / `volume`）：

| 机制 | 行为 |
|------|------|
| 噪声黑名单 | 只忽略 `health_status` / `exec_*` / `attach` / `detach`；未知动作宁可多刷一次也不漏刷（不用白名单） |
| 400ms 合并窗口 | 突发启停 / compose up 只触发一次 `refresh()` |
| 断流退避重连 | 1s → 2s → 4s → 8s → 16s → 30s（封顶），永不放弃；断流会 `eprintln!("[events] stream error")` 直接现形 |
| 连接建立补全量刷新 | 建流前先 `ping` 判定连接，`ConnState` 只在 `connected: false → true` 跃迁时刷新（首次连接成功 / 断流后重连成功 / 连续失败后成功三条路径各一次），连续失败期间不重复刷新；断流窗口内的事件永久丢失，dockerd 后起时列表必须自己恢复 |
| refresh() in-flight 去重 | 刷新期间来的请求只置 `refresh_dirty`，本轮结束补跑一次（不丢事件触发的刷新），不会在慢 Docker 下叠加 4 个 list 请求 |

**操作消息不自带刷新**：容器启停 / 重启 / 删除、镜像删除 / 拉取、网络 / 卷增删都实测有 `/events`（`container/start|stop|kill|die|destroy`、`network/connect|disconnect|create|destroy`、`volume/create|destroy`、`image/tag|untag|pull`）；`ActionDone` / `PullDone` 只写状态文本；只有 prune（`CleanupDone`）保留 `refresh_now` 兜底。

### 明确不设定时兜底轮询（及其理由）

**禁止**再加「定时兜底轮询」：曾用 3s（一轮 = 2 × `/containers/json` + `/images/json` + `/networks` + `/volumes`，`size=1` 容器列表 ≈70ms + 镜像列表 ≈96ms，**每分钟白烧 dockerd ≈3.3s CPU**），15s 兜底也一并删除。兜底只会把「`/events` 漏刷 / 过滤写错 / 代理不支持长连接」这类**真 bug** 表现成「最多慢 N 秒」，把根因藏起来；现在断流直接报错现形，空闲时零请求（实测空闲稳态 CPU 60s 0.21% / 240s 0.12%）。

## 5. consumer 两阶段泵 + 状态写入纪律

- **Receiver 不进 Mutex**：`mpsc::Receiver<Msg>` 由 consumer 线程独占所有权，不放进 `AppState`，`recv_timeout(≤100ms)` 永不阻塞主线程拿 state 锁
- **两阶段铁律**：① 锁内分批 drain（单批 `MAX_DRAIN_BATCH = 2048`）、`pending.merge` 聚合成 `DrainResult`、只 build 真正变化的区域 → drop 锁；② 锁外 `invoke_from_event_loop` 写 Slint Model，闭包绝不碰 `Mutex<AppState>`
- **节流**：常规 UI 每 `UI_MIN_INTERVAL = 120ms` 应用一次；纯日志批用 250ms 窗口（判定在 `consumer/throttle.rs`）；`has_ui_changes()` 为假时不 apply
- **变化区域独立标记**：`containers_changed / images_changed / networks_changed / volumes_changed / drawer_changed / logs_changed`；纯日志消息不重算列表 / 抽屉
- **日志行模型只追加不重建**（`ui_state/log_sync.rs`）：模型是日志窗口的镜像，用「全局行流位置」对齐——起点相同 → `LogSyncPlan::Append`（只 `extend`，可见行不重排）；窗口裁剪过前段 / 换流 → `LogSyncPlan::Reset`。窗口 `LOG_ROWS_MAX = 2000` 分块裁剪保留 `LOG_ROWS_KEEP = 1000`
- **状态单一写入方**：`sort_field` / `sort_desc` / `filter` / `view` 等由 UI 回调独占写入；consumer 只刷数据、不回写。`rows_epoch`（per-list 位掩码）防「锁内建行、锁外应用期间条件被改」的竞态
- **优雅退出**：窗口关闭 → `shutdown = true` → consumer ≤100ms break → join；主题监控线程 200ms 内退出；退出前配置落盘

## 6. AppState 按职责拆分

AppState 拆成一组子模块，避免单文件超 300 行：

| 模块 | 职责 |
|------|------|
| `ui_state/log.rs` | `LogState`：日志面板 14 字段（滚动窗口 + 跟随流账本） |
| `ui_state/update.rs` | `UpdateState`：检查结果 / 进度 / 双向 busy 标志 |
| `ui_state/follow_state.rs` | 日志跟随状态机：单容器 / 分组合并日志建流、Clear、幂等判定 |
| `ui_state/log_sync.rs` | 日志窗口裁剪 + UI 行模型同步账 `LogSyncPlan` |
| `ui_state/config_io.rs` | AppState ↔ `config.json` 字段搬运（越界值回落默认） |
| `ui_state/refresh.rs` / `rows_epoch.rs` | 刷新去重 / 超时、行模型代际位掩码 |

其它关键结构：

- **`DrainResult` 位掩码 + 声明宏单一声明源**（`ui_update/drain.rs`）：声明宏一次生成 `UiFlag` 位掩码枚举、`DrainResult` 字段、`has_ui_changes` / `logs_only` / `merge` 与 4 条一致性测试；新增标志只加一行，读取方用 `is_set(UiFlag::X)`
- **`ResourceSort` 三视图独立排序**：`{ field, desc }`（列下标 + 方向）在 Rust → Slint 间**打包成一个 int**（低 3 位 = 列下标 `SORT_FIELD_MASK`、第 3 位 = 降序 `SORT_DESC_BIT`）；Slint 1.18 不支持 `%` 与 `&`，解包统一走 `ui/list-area.slint` 的 `SortCodec`（`field_of` = `Math.mod(v, 8)`、`desc_of` = `v >= 8`），越界值在 `from_config` 回落默认
- **Docker 客户端 OnceLock 单例**（`docker/mod.rs`）：`Docker` 实为 `Arc<Transport>`，`connect()` 进程级单例 + 廉价 clone 共享连接池；新增调用点一律 `crate::docker::connect()`，禁止调用点自建
- **`StaleTracker`**（`src/stale.rs`）：stats 连续 `STATS_STALE_ROUNDS = 3`（≈18s）、`/system/df` 连续 `DISK_STALE_ROUNDS = 2`（≈60s）无样本才判过期，恢复一轮即清零，只在跃迁时发一次 `StatsStale` / `DiskStale`

## 7. 消息流（Msg 变体）

| 变体 | 触发源 | UI 行为 |
|------|--------|---------|
| `Containers(Result<Vec>)` | `/events` / 手动刷新 / 操作完成 | 替换容器列表（保留旧 stats） |
| `Images(Result<Vec>)` | `/events` / 操作完成 | 替换镜像列表 + 后台补查层数 |
| `Networks(Result<Vec>)` / `Volumes(Result<Vec>)` | `/events` / 手动刷新 / 操作完成 | 替换对应列表 |
| `DockerVersion(Result<String>)` | 启动时独立任务查询 `/version` | 底栏版本文案 `v{版本}`；取不到写占位符 `—`，不伪造 |
| `StatsBatch(Vec<(String, Snapshot)>)` | 6s tokio interval + 首屏补采一轮 | 写 `stats_prev` 双采样缓冲 → 容器行 CPU% / 内存 / 网络同帧更新 |
| `StatsStale(bool)` / `DiskStale(bool)` | `StaleTracker` 跃迁 | 顶栏小圆点 + 文案（不弹窗、不打断） |
| `VolumeSizes(HashMap)` / `ContainerSizes` | 30s `/system/df` | 更新卷 / 容器磁盘占用列 |
| `PullProgress(String)` / `PullDone(Result)` | pull_image 进度 / 结束 | 弹窗进度文本；关弹窗，列表交给 `image/pull` 事件 |
| `ActionDone(desc, Result)` | 启停 / 重启 / 删除 | 状态文本；列表交给 `/events`（不再 `refresh_now`） |
| `CleanupDone(Result)` | cleanup prune 完成 | 状态文本 + `refresh_now` 兜底 |
| `ContainerDetail(Result)` / `ImageDetail(Result)` | `inspect_container` / `inspect_image` | 替换抽屉详情 |
| `ImageLayers(Vec<(String, usize)>)` | 层数回填 | 更新 `image_layers` 缓存 |
| `LogBatch(u64, Vec<String>)` | `follow_logs` Stream | `(stream_epoch, 行列表)`；不匹配当前流则丢弃 → 推入日志窗口 → 追加 UI 行模型 |
| `LogStreamEnded(u64)` | 日志流结束（单个 stream） | 仅当前 epoch 且**全部** stream 退出时才清 `follow_*`；分组合并日志一条结束不代表整组结束 |
| `LogStreamStatus(u64, String)` | follow_runtime 判定 / 洪峰抽样 | 写日志面板工具栏状态位（重连中 / 已恢复 / 已停止 / 洪峰抽样），不占底栏 |
| `UpdateCheckDone(bool, bool, Result<UpdateInfo, String>)` | `update::spawn_check`（启动 / 手动） | `(manual, auto_installing, result)`；写 `update_info` 并决定顶栏徽标 |
| `UpdateProgress(i32, String)` | 下载 / 安装任务 | 弹窗进度条 + 状态文案（1% 节流） |
| `UpdateDone(Result<String, String>, bool)` | 安装任务 | 结果文案 + 是否需要重启；成功标记 `update_restart_needed`、徽标转琥珀色 |

所有 Docker 结果都走 `tx.send(Msg)`，不直接碰 Slint Model。容器 / 镜像 / 网络 / 卷四类列表的刷新来源是 `/events`、手动刷新（Ctrl+R / 刷新按钮 / 首屏加载）、操作完成（仅 prune 保留兜底）；不再有周期轮询来源。

## 8. 自动更新：静态清单三级回退

`update::spawn_scheduler` 启动 10s 后检查一次，之后每 6h 醒来判断是否满 24h。`spawn_check` / `spawn_install` 内系统 `curl`、`pkexec`、文件 IO 全部放 `tokio::task::spawn_blocking`；检查与安装共用 `update_busy` 互斥；进度按 1% 节流发 `Msg`。

### 三级回退链

| 级 | 来源 | 说明 |
|----|------|------|
| 1 | `releases/latest/download/version.json` | 发布即生效、零 API 配额；不存在时也先走一次 302→404，靠 `curl -f` 判存在 |
| 2 | `cdn.jsdelivr.net/gh/pengtang1024/docker-panel@master/version.json` | 发布流水线在 Release 成功后把清单提交到 `master`（`[skip ci]`、覆盖式重建、push 冲突最多重试 3 次）；最长 12h 陈旧 |
| 3 | `api.github.com/repos/pengtang1024/docker-panel/releases/latest` | 现役兜底，信息最全（notes / assets / size），60/h 未认证配额 |

上一级「可解析且结构合法」即停；只有请求失败 / 404 / JSON 非法 / `schema` 不认识 / `channel ≠ stable` / `version_code` 不符才进下一级。清单命中且确有新版本时，**额外 best-effort 拉一次 API 补更新说明**（失败不影响安装）。

### 安全边界（fail closed）

- 清单**只当版本号广播**：`version` 只用于比较；**刻意不提供 `download_url`，资产 URL 由版本号派生**（`releases/download/{version}/{name}`，本仓库 tag 无 `v` 前缀）
- 完整性**只认** Release 的 `checksums.txt`（SHA-256）；清单里的 `name` / `size` / `sha256` 只做一致性断言，**清单与 `checksums.txt` 冲突即拒绝安装（fail closed）**
- CI 生成顺序：`checksums.txt` → `version.json`（`sha256` 从 checksums 抽取）→ 随资产上传 → 提交 `master`；清单不能先于资产出现在任何可访问位置
- 现状：只有 HTTPS + `checksums.txt`，**无代码签名**；上游 Release 被篡改无法防御

### 安装方式判定

`src/update/install.rs` 环境探测：dpkg 管理（`dpkg-query` 命中）走 `pkexec dpkg -i`；裸二进制安装目录可写走同目录临时文件 + `rename` 原子替换；开发构建 / 非 Linux / 无匹配资产 / 无 polkit 只提示并打开下载页，不做半途安装。设置页三个开关：启动时检查 / 自动下载并安装 / 安装后自动重启（默认开启，持久化到 `config.json`）。

## 9. 日志架构

### 断流补齐（游标纪律）

- 仅 **`json-file` 日志驱动**生效：驱动探测在建流时做一次，该流所有连接一律 `timestamps(true)` 建立游标；其它驱动 / 探测失败退回旧行为（`tail=0`）
- 断裂后重连带 `since(游标秒)` + 纳秒级 `ts > cursor` 过滤（`docker/log_ts.rs` 解析 RFC3339Nano、剥前缀、回放缓冲），断流窗口内的行补回且**不重复**
- **首次建流与 Clear 永不带 `since`**（否则历史复活 / 清空失效）
- 正常段每行只切首个空格剥前缀（不解析），每批只对最后一行做一次完整解析推游标；回放段才逐行解析过滤
- **游标每流独立**（分组合并日志 N 条流各记各的，禁止放 `AppState` 全局）；bollard 0.21 的 `since` 是 Unix 秒 i32（`clamp` 防溢出）
- 单次回放上限 `REPLAY_MAX = 2000`（与日志窗口上限对齐）；时钟回拨安全阀：连续 2 次重连收到的行全被过滤且 `attempt ≥ 2` → 丢弃游标退回 `tail=0`
- 剥前缀顺序固定「切首个空格 → trim → 加 `[容器名]`」，面板与「复制日志」逐字一致

### 洪峰抽样

- 通道是无界队列，积压（`AppState.log_backlog`，生产者 `+n` / consumer 应用后 `-n`）超过 `LOG_BACKLOG_HIGH`（2 万行）→ 按 `积压 / 阈值` 步长抽样投递 UI，封顶 `LOG_SAMPLE_MAX`（1/64）→ **反馈式收敛**
- 抽样**只影响显示**：`last_token` 在抽样判定之前更新，游标仍指向本流最后一行（补读不会退回去重放）；回放段不抽样
- 工具条文案走 `log_status::NOTICE_SAMPLED`（每 2s 刷新，退出抽样发空串清除，**仅单流**——多流共享 epoch 会互相覆盖）

### 日志窗口与四态状态提示

- 窗口 2000 行分块裁剪（保留 1000 行）；UI 行模型 `LogSyncPlan::Append` / `Reset` 对齐；「复制日志」复制窗口内容
- 四态文案唯一定义处 `src/log_status.rs`（**4 条 i18n key**：重连中 / 已恢复 / 已停止 / 洪峰抽样）：「日志流中断，正在重连…」/「日志流已恢复连接」/「日志流已停止」/「日志洪峰：已按比例抽样显示，省略 N 行」
- 日志流重连退避 1s→2s→4s→8s→10s，连续失败预算 `MAX_RETRY_ATTEMPTS = 8` 耗尽转 30s 低频保活；Idle（180s 无日志）走 KeepAlive 静默重连、不计失败预算；容器存活一律由 `probe_container` 判定
- 分组合并日志：每个运行中成员一条流、多流共享取消信号与 `stream_epoch`、`follow_targets` 保存 `(id, 前缀)`、`LogStreamEnded` 只在全部流退出后清状态、`clear_log_buffer` 重建全部成员流；单流提示在多流时不发

## 10. Slint UI 分层与依赖方向（摘要）

`app.slint` 是唯一组装入口；41 个 `.slint` 文件按职责拆成「主题令牌 / 显示态 global / 组装层 / 视图区（台账、表格、抽屉、弹窗）/ 原子组件库」五层，依赖方向**自下而上**：下层只暴露 global 与 struct，上层实例化并注入 callback。子文件之间**不互相 import 组件**（保持无环 DAG），只 import 跨文件 global（`app-actions` / `update-state` / `ui-state` / `ledger-cols`）；delegate 只声明 `callback`，由组装层把 `AppActions` 注入。关键约束：列宽由父级统一计算后显式下发、行与分组带共用同一套列契约、TouchArea 声明在布局之前、排序基线自然升序。完整 41 文件清单、Slint 1.18 已验证限制与坑条见 [architecture.md](https://github.com/pengtang1024/docker-panel/blob/develop/docs/architecture.md) / [Gitee 镜像](https://gitee.com/pengtang1024/docker-panel/blob/develop/docs/architecture.md)。

## 11. Rust 模块分层与依赖方向（摘要）

`src/` 按「入口（main / cli / single_instance）→ 状态（ui_state 子模块 / models）→ 消息管道（consumer / ui_update / ui_apply / render）→ 领域（docker / follow_runtime / update / ui_rows / callbacks）」四层组织，依赖方向**单向向下**：领域层产出 `Msg`，管道层聚合 / 应用，入口层组装线程与 Slint。所有文件正文（去头部与注释）≤ 300 行，超限按职责拆分；锁内绝不 await / `invoke_from_event_loop` / 长迭代，`PoisonError` 不静默吞，所有 spawn 走 `state.rt`（锁内 clone handle → drop → spawn）。逐文件职责表见 [architecture.md](https://github.com/pengtang1024/docker-panel/blob/develop/docs/architecture.md) / [Gitee 镜像](https://gitee.com/pengtang1024/docker-panel/blob/develop/docs/architecture.md)。

## 12. 设计取舍（为什么这样设计）

| 决定 | 为什么 |
|------|--------|
| Receiver 独占、不进 Mutex | `rx.recv_timeout()` 在锁外阻塞，永远不占用 `Mutex<AppState>`，主线程 UI 回调随时能拿到 state 锁——这是整个三线程模型**不死锁的唯一保证**（threading.md:186）；把 Receiver 放进 Mutex 会在 consumer 等消息时把 UI 线程全卡住 |
| 两阶段铁律：锁内 drain → 锁外 invoke | 锁内只做分片 drain（≤2048）+ 构建变化区域，drop lock 后锁外 `invoke_from_event_loop`，闭包只读 clone 的参数、绝不碰 state；否则 invoke 回调再取 state 锁会与 consumer 持锁形成嵌套死锁，或把慢操作留在临界区拖垮响应 |
| 禁止定时兜底轮询 | 3s 轮询每分钟白烧 dockerd ≈3.3s CPU，且只会把「`/events` 漏刷 / 过滤写错 / 代理不支持长连接」这些真 bug 藏成「最多慢 N 秒」；现在断流 `eprintln!("[events] stream error")` 直接现形、空闲零请求（threading.md:104-105；见 AGENTS #32 / #34），逼着修根因而不是加缓冲 |
| 动作过滤用黑名单而非白名单 | 只忽略 `health_status` / `exec_*` / `attach` / `detach`，未知动作宁可多刷一次也不漏刷；白名单一旦漏列新动作就会静默丢事件，黑名单的失败方向是「多一次无害刷新」 |
| 日志行模型只追加不重建 | 能 Append 就只 `extend`，可见行不重排 → 不卡；只有窗口裁剪过前段才 Reset 整表替换。裁剪分块（2000 → 保留 1000）而不是逐行丢最旧行，避免 ListView 每次把可见行标脏重排（旧卡顿主因） |
| 微条用 docker stats 绝对口径 | CPU = 相对单核百分比 / 100、内存 = 用量 / 上限；若用「视图内最大值归一」，分组带（成员之和）与容器行（个体）量纲不同，父子关系失真、成员条还被压掉一半分辨率；最小可见补偿 `MIN_BAR_RATIO = 0.02` 只在成员层做，保证组条 = 成员条之和 |
| 自动更新清单只当版本号广播 | 资产 URL 由版本号派生、完整性只认 Release 的 `checksums.txt`、清单与校验文件冲突 fail closed；CDN 上的清单不可信，绝不能让它绕过 Release 的校验文件指定下载地址（update-manifest.md） |
| 单文件 ≤ 300 行、Slint 子文件不互相 import | Rust 侧避免巨型文件承担多职责；Slint 跨文件 global 可见性有兼容坑，子文件互相 import 会形成环并触发 delegate 拿不到 `AppActions` 的问题，改由组装层注入 callback |

## 13. 数据流（双向，fenced text）

```text
正向：用户操作 → Slint Model
  ① 用户在 UI 点按钮 / 快捷键（ui/app.slint 组装层）
        │  callback
        ▼
  ② AppActions 回调 → tx.send(Msg)
     （ui/app-actions.slint · callbacks_*.rs）
        │  mpsc
        ▼
  ③ consumer 锁内分批 drain（≤2048/批）
     （src/consumer.rs · ui_update/drain.rs）
        │  pending.merge → DrainResult（只 build 变化区域）
        ▼  drop lock
  ④ invoke_from_event_loop（src/consumer.rs · 主线程）
     （闭包只读 clone 的参数，绝不碰 state）
        │
        ▼
  ⑤ Slint Model 更新 / render 差量同步
     （src/ui_apply.rs · src/render.rs）

反向：Docker 世界变化 → 同一条管道
  Docker /events 事件流（守护进程）
        │
        ▼
  event_watch：黑名单 + 400ms 合并（src/event_watch.rs）
        │  refresh()（in-flight 去重）
        ▼
  bollard API 调用（with_timeout 10s，src/docker/*）
        │  tx.send(Msg)
        ▼
  回到 ③ 的同一条 drain / invoke 管道
        │
        ▼
  列表 / 抽屉 / 底栏 / 日志行模型刷新（src/ui_apply.rs）

旁路口：6s stats / 30s df / 首屏 / 主题监听 / 更新调度
        └─ 各自发 Msg → consumer 同一条管道（不做定时列表轮询）
```

## 14. Docker 接入约定

| 约定 | 实现 |
|------|------|
| 连接 | `docker::connect()`（OnceLock 单例），只识别 `DOCKER_HOST` 中的 `unix://` 路径（tcp / ssh 不生效），默认 `/var/run/docker.sock` |
| 可重试调用 | 列表 / stats / inspect / 磁盘占用统一走 `docker::with_timeout`（10s）；删除容器 `force=true`；错误统一转 `Result<T, String>` 上抛 |
| CPU% | 非流式 stats 自带 `precpu_stats`，本地无上一帧时兜底 → 首帧即真实值；`stats_prev` 随容器删除 `retain` 回收 |
| 日志跟随 | `.follow(true)`，`tail(200)` 或 `tail(0)`；+ `timestamps`（json-file），每 1024 行或距首行 60ms 投一批 |
| 日志结局 | Eof / Cancelled / Idle（180s）/ Error；`probe_container` 判定 `Running` / `Stopped` / `Gone` / `Unreachable`，每条流独立存活标志 |
| 清理 | `cleanup(stopped, dangling, unused_net, unused_vol)` 与四复选框一一对应；卷 prune 不加 `all` 过滤器，保持 Docker 默认匿名卷口径 |
| 卷 / 容器大小 | bollard 0.21 未建模 `/system/df` 的 `Volumes` 键，由 `raw_http` 裸 HTTP + chunked 解码读取 |

### bollard 0.21 易踩坑

| 项目 | 实际类型 / 行为 |
|------|-----------------|
| `LogOutput` / `ContainerStateStatusEnum` | `StdOut { message: Bytes }` 是 struct 变体不是 tuple；状态枚举无 Default，需 `as_ref().map(...).unwrap_or_default()` |
| `NetworkSettings.ports` / `PortBinding.host_port` | `Option<HashMap<String, Option<Vec<PortBinding>>>>`；`host_port` 是 `Option<String>` 不是 `u16` |
| `LogsOptionsBuilder.tail` / `since` | `tail` 收 `&str` 不是 `String`；`since` 是 Unix 秒 **i32**（`clamp` 防溢出） |
| `StatsOptionsBuilder` | 路径是 `bollard::query_parameters::*` |
| `list_networks` / `list_volumes` | 前者不用泛型参数；后者需 `None::<ListVolumesOptions>` |
| `prune_volumes` | 参数是 `Option<impl Into<PruneVolumesOptions>>`，传 `build()` 值不传 builder |
| `Network` 结构 / `docker.stats()` | 没有 `containers` 映射（关联容器数由容器列表反推）；stats 返回 Stream 不是 future |
| `/system/df` 卷占用 | bollard 反序列化拿不到 `Volumes` 键，需裸 HTTP |

---

| ◀ 上一页 | 文档地图 | 下一页 ▶ |
|----------|----------|----------|
| [使用指南](Usage) | [首页](Home) | [常见问题](FAQ) |
