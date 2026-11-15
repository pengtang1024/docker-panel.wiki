# 架构设计

Docker Panel 采用 **Slint 原生 GUI + 纯软件渲染器 + 三线程消息架构**。
本文描述当前代码状态（**v0.7.14**，2026-11-15），与仓库 `docs/architecture.md`、`docs/arch/threading.md` 保持一致；
更细的线程 / 交互 / Docker / 更新清单分别见仓库 `docs/arch/` 下的主题文档。仓库：[GitHub](https://github.com/pengtang1024/docker-panel) · [Gitee](https://gitee.com/pengtang1024/docker-panel)。

列表即时性由 **Docker `/events` 事件订阅驱动**（`event_watch::spawn`），**没有定时兜底轮询**。

## 1. 技术栈（精确版本）

| 组件 | 精确版本 | Feature / 备注 |
|------|----------|----------------|
| Rust | stable（MSRV **1.99**） | edition 2021；`rust-toolchain.toml` 固定 stable 通道（rustfmt / clippy），`Cargo.toml` 声明 `rust-version = "1.99"`，CI 固定 `1.99.1` |
| Slint | **1.18.1** | `backend-winit` + `renderer-software` + `software-renderer-systemfonts` + `compat-1-18` + `std`；strict 模式（无 compat-1-2）已验证编译通过 |
| slint-build | **1.18.1** | build-dependency；`compile_with_config` + `with_bundled_translations("translations")` |
| Slint Material Components | **1.1.0** | 项目内 `material-1.1.0/`（MIT）；只用到 ScrollView / ListView + MaterialPalette 色板，未使用 Modal / Dialog |
| bollard | **0.21** | Docker Engine API 纯 async 客户端；版本特有类型坑见 `docs/arch/docker-bollard.md`（唯一权威源） |
| tokio | **1.x** | `rt-multi-thread` + `macros` + `time` + `sync` + `rt`（`default-features=false`）；必须多线程 runtime，spawn 前 `handle().clone()` |
| futures / futures-util | **0.3** | futures-util 提供 `StreamExt`（`.next().await`），需显式引入 |
| serde_json | **1.x** | bollard 内部序列化 / GitHub release JSON 解析 |
| anyhow | **1.x** | 错误上下文 |
| sha2 | **0.10** | 自动更新包 SHA-256 校验；HTTP 走系统 `curl`，**不引入 TLS crate** |
| arboard | **3.x** | 剪贴板；Wayland 走 data-control 协议 |
| 渲染 | — | 纯软件渲染器，无 Vulkan / GL / WGPU 依赖，deb 包不依赖 `libgl1` |
| 构建优化 | — | `opt-level="z"` + LTO + `codegen-units=1` + `panic="abort"` + strip |

## 2. 线程模型（三线程，事件驱动）

```
主线程 (ui.run() 阻塞)          consumer 线程                  tokio runtime (多线程)
┌──────────────────────┐       ┌────────────────────────┐       ┌──────────────────────┐
│ UI 回调（搜索/排序/    │       │ recv_timeout(≤100ms) 循环 │       │ docker /events 订阅   │
│  操作/快捷键）──lock─▶│ 分批 drain（≤2048 条/批） │       │ 6s stats interval    │
│ 窗口关闭 → shutdown   │ pending.merge 聚合        │       │ 30s /system/df       │
│   flag                │ 120ms/250ms 节流 apply   │◀──────│ 主题监听              │
│                        │ 只重建变化区域 → drop lock│       │ bollard API 调用      │
│                        │ invoke_from_event_loop    │       │ tx.send(Msg)         │
│                        │   render 缓存 + apply_drawer│     │ follow_logs 流       │
└──────────────────────┘       └────────────────────────┘       └──────────────────────┘
     Mutex<AppState>                 mpsc::Receiver<Msg>          spawn(async { ... })
   + shutdown: AtomicBool           （consumer 独占，不进 Mutex）
```

### 定时任务只剩三项（tokio interval，不是 Slint Timer）

软件渲染器 + MCP 模式下 Slint Timer 不触发，定时任务全部走 tokio interval：

| 周期 | 任务 | 说明 |
|------|------|------|
| 6s | 所有运行中容器 stats（`bootstrap::spawn_stats_interval`） | join_all 整轮打包成一条 `StatsBatch`，CPU% 用双采样差值，首帧用 `precpu_stats` 兜底 |
| 30s | 磁盘占用 `bootstrap::spawn_disk_usage_interval` | `/system/df?type=volume` 与 `?type=container` 并行采样 |
| — | 主题监听 | `dconf watch` 事件驱动 + 5s gsettings 兜底；阻塞读放独立 reader 线程 |

**列表刷新没有任何定时任务**：它是 `event_watch::spawn` 常驻订阅 Docker `/events` 的结果。

## 3. 事件驱动：列表即时性的唯一来源

`event_watch::spawn` 常驻消费 Docker `/events`（只筛 `container` / `image` / `network` / `volume`）：

- **噪声黑名单**：只忽略 `health_status` / `exec_*` / `attach` / `detach`；未知动作宁可多刷一次也不漏刷（不用白名单）
- **400ms 合并窗口**：突发启停 / compose up 只触发一次 `refresh()`
- **断流退避重连**：1s → 2s → 4s → 8s → 16s → 30s（封顶），永不放弃；断流会 `eprintln!("[events] stream error")` 直接现形
- **连接建立即补一次全量刷新**：建流前先 `ping` 判定连接，`ConnState` 只在 `connected: false → true` 跃迁时刷新（首次连接成功 / 断流后重连成功 / 连续失败后成功三条路径各一次），连续失败期间不重复刷新。断流窗口内的事件永久丢失，dockerd 后起时列表必须自己恢复，不需要用户手动刷新
- **refresh() in-flight 去重**：刷新期间来的请求只置 `refresh_dirty`，本轮结束补跑一次（不丢事件触发的刷新），不会在慢 Docker 下叠加 4 个 list 请求
- **操作消息不再自带刷新**：容器启停 / 重启 / 删除、镜像删除 / 拉取、网络 / 卷增删都实测有 `/events`（`container/start|stop|kill|die|destroy`、`network/connect|disconnect|create|destroy`、`volume/create|destroy`、`image/tag|untag|pull`）；`ActionDone` / `PullDone` 只写状态文本，由事件统一刷一轮；只有 prune（`CleanupDone`）保留 `refresh_now` 兜底

### 明确不设定时兜底轮询（及其理由）

**禁止**再加「定时兜底轮询」：曾用 3s（一轮 = 2 × `/containers/json` + `/images/json` + `/networks` + `/volumes`，`size=1` 容器列表 ≈70ms + 镜像列表 ≈96ms，**每分钟白烧 dockerd ≈3.3s CPU**），15s 兜底也一并删除。兜底只会把「`/events` 漏刷 / 过滤写错 / 代理不支持长连接」这类**真 bug** 表现成「最多慢 N 秒」，把根因藏起来；现在断流直接报错现形，空闲时零请求（实测空闲稳态 CPU 60s 0.21% / 240s 0.12%）。

## 4. consumer 两阶段泵 + 状态写入纪律

- **Receiver 不进 Mutex**：`mpsc::Receiver<Msg>` 由 consumer 线程独占所有权，不放进 `AppState`，`recv_timeout(≤100ms)` 永不阻塞主线程拿 state 锁
- **两阶段铁律**：① 锁内分批 drain（单批 `MAX_DRAIN_BATCH = 2048`）、`pending.merge` 聚合成 `DrainResult`、只 build 真正变化的区域 → drop 锁；② 锁外 `invoke_from_event_loop` 写 Slint Model，闭包绝不碰 `Mutex<AppState>`
- **节流**：常规 UI 每 `UI_MIN_INTERVAL = 120ms` 应用一次；纯日志批用 250ms 窗口（判定在 `consumer/throttle.rs`）；`has_ui_changes()` 为假时不 apply
- **变化区域独立标记**：`containers_changed / images_changed / networks_changed / volumes_changed / drawer_changed / logs_changed`；纯日志消息不重算列表 / 抽屉
- **日志行模型只追加不重建**（`ui_state/log_sync.rs`）：模型是日志窗口的镜像，用「全局行流位置」对齐——起点相同 → `LogSyncPlan::Append`（只 `extend`，可见行不重排）；窗口裁剪过前段 / 换流 → `LogSyncPlan::Reset`。窗口 `LOG_ROWS_MAX = 2000` 分块裁剪保留 `LOG_ROWS_KEEP = 1000`
- **状态单一写入方**：`sort_field` / `sort_desc` / `filter` / `view` 等由 UI 回调独占写入；consumer 只刷数据、不回写。`rows_epoch`（per-list 位掩码）防「锁内建行、锁外应用期间条件被改」的竞态
- **优雅退出**：窗口关闭 → `shutdown = true` → consumer ≤100ms break → join；主题监控线程 200ms 内退出；退出前配置落盘

## 5. AppState 按职责拆分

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

## 6. 消息流（Msg 变体）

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

所有 Docker 结果都走 `tx.send(Msg)`，不直接碰 Slint Model。

**消息变体表来源**：容器 / 镜像 / 网络 / 卷四类列表的刷新来源是 `/events`、手动刷新（Ctrl+R / 刷新按钮 / 首屏加载）、操作完成（仅 prune 保留兜底）；不再有周期轮询来源。

## 7. 自动更新：静态清单三级回退

`update::spawn_scheduler` 启动 10s 后检查一次，之后每 6h 醒来判断是否满 24h。
`spawn_check` / `spawn_install` 内系统 `curl`、`pkexec`、文件 IO 全部放 `tokio::task::spawn_blocking`；
检查与安装共用 `update_busy` 互斥；进度按 1% 节流发 `Msg`。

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

`src/update/install.rs` 环境探测：dpkg 管理（`dpkg-query` 命中）走 `pkexec dpkg -i`；
裸二进制安装目录可写走同目录临时文件 + `rename` 原子替换；
开发构建 / 非 Linux / 无匹配资产 / 无 polkit 只提示并打开下载页，不做半途安装。
设置页三个开关：启动时检查 / 自动下载并安装 / 安装后自动重启（默认开启，持久化到 `config.json`）。

## 8. 日志架构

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
- 四态文案唯一定义处 `src/log_status.rs`（i18n key）：「日志流中断，正在重连…」/「日志流已恢复连接」/「日志流已停止」/「日志洪峰：已按比例抽样显示，省略 N 行」
- 日志流重连退避 1s→2s→4s→8s→10s，连续失败预算 `MAX_RETRY_ATTEMPTS = 8` 耗尽转 30s 低频保活；Idle（180s 无日志）走 KeepAlive 静默重连、不计失败预算；容器存活一律由 `probe_container` 判定
- 分组合并日志：每个运行中成员一条流、多流共享取消信号与 `stream_epoch`、`follow_targets` 保存 `(id, 前缀)`、`LogStreamEnded` 只在全部流退出后清状态、`clear_log_buffer` 重建全部成员流；单流提示在多流时不发

## 9. Slint UI 模块（41 个 .slint 文件）

`app.slint` 是唯一组装入口，子文件之间**不互相 import 组件**（保持无环 DAG），
只允许 import 跨文件 global（`app-actions` / `update-state` / `ui-state` / `ledger-cols`）。

```
ui/
├── app.slint                MainWindow：根级 FocusScope 快捷键 + 布局组装 + M3 色板接线 + xdg app_id
├── overlays.slint           窗口级浮层：排序/卡片/分组菜单 + 拉取/清理/更新/设置弹窗 + TipLayer（最上层）
├── app-actions.slint        AppActions global：UI → Rust 的唯一回调入口
├── theme.slint              三态主题设计令牌（auto / light / dark，31 个颜色令牌）
├── material-theme.slint     Theme.* → MaterialScheme（M3 色板映射，53 角色全覆盖）
├── models.slint             行 / 详情 / 日志 / 概览带 struct
├── ui-state.slint           显示态 global（连接/采样状态 + 计数 + 行模型 + 资源排序，Rust 单写入方）
├── main-area.slint          主列表工作区：SubBar + BatchBar + ListArea（含 SortCodec）
├── top-bar.slint            顶栏：连接状态 + 过期小圆点 + 搜索 + 主题/设置/刷新/清理/更新/拉取
├── sub-bar.slint            筛选 chips + 排序 + 多选 + 四视图 tabs（仅容器视图）
├── list-area.slint          列表宿主：容器台账 / 三个表格列表 / 空态 / 骨架屏
├── ledger.slint             台账：列宽统一计算 + 表头（可点排序）+ 虚拟化混合行
├── ledger-row.slint         30px 容器行 delegate
├── ledger-tree-row.slint    28px 项目带 / 服务带 delegate（通栏，与行共用列结构）
├── ledger-band.slint        概览带：4 计数 + CPU TOP4
├── ledger-cols.slint        台账列宽契约 global
├── {image,network,volume}-list.slint   三个资源表格列表（inherits TableShell）
├── components-list.slint    表格共用：ListCols 列宽契约 + ListHeadCell + TableShell
├── skel.slint               骨架屏
├── foot-bar.slint           底栏 9 项概览（含镜像大小）
├── batch-bar.slint          批量操作浮动栏
├── drawer.slint             右侧抽屉：详情 / 日志 / 环境（log_only 模式承载分组合并日志）
├── drawer-detail-row.slint  详情 / 环境行
├── drawer-log-row.slint     日志行 delegate（固定 20px）
├── dialogs.slint            PullDialog + CleanupDialog（继承 DialogShell）
├── update-dialog.slint      自动更新弹窗：版本对比 / 说明 / 进度 / 开关 / 重启
├── update-state.slint       自动更新 UI 状态 global
├── settings-dialog.slint    设置弹窗：外观三选 + 自动更新三开关
├── menu-layers.slint        浮动菜单层
├── components-dialog.slint  DialogShell 基类（手搓 inherits Rectangle）
└── components-*.slint       原子组件库（9 个）：interact / nav / form / chip / align /
                             state / empty / feedback / dialog
```

关键 UI 约束：

- **列宽由父级统一计算后显式下发**：`LedgerArea` / 各表格列表算好弹性列宽，表头与行共用同一组值；否则长文本撑宽列、CPU / 内存列起点逐行漂移
- **台账行与分组带镜像同一套列结构**：共用 `LedgerCols` 和同一组 `name_w` / `image_w` / `show_disk` / `show_ports`
- **TouchArea 声明在布局之前**：Slint 按声明顺序命中，后声明的兄弟先拿事件
- **delegate 不 import AppActions**：只声明 `callback`，由组装层注入实现
- **排序基线一律自然升序**，`sort_desc` 只负责反向；排序键与列显示值同源（磁盘列用 `size_rw`）；分组带资源汇总 = 成员之和（CPU / 内存只算运行中、磁盘算全部），微条用 docker stats 绝对口径，父子可加
- M3 色板经组件属性中转赋值（`<=>` 绑定不会被赋值打断）；主题切换实时跟随

### Slint 1.18 已验证限制（摘要）

| 限制 | 应对 |
|------|------|
| TabWidget 无 `current-tab` / ListView delegate 无内置点击 | 自绘 TabBar / 条件渲染；delegate 声明 `callback` 由组装层注入（不 import AppActions） |
| `software-renderer-systemfonts` 不打包字体 | 依赖系统 CJK 字体（Noto CJK / 文泉驿） |
| `invoke_from_event_loop` 闭包不能碰 state | 只读闭包外 clone 的参数 |
| 无焦点元素时不派发按键 / 条件渲染移除焦点元素后焦点悬空 | 根级 FocusScope + 启动焦点引导（300ms boot_tick）；关闭弹层主动 `focus()` 归还 |
| `select_bundled_translation` 必须在首个组件创建后调用 | 放在 `MainWindow::new()` 之后 |
| 禁止 `!expr` 前缀否定 / 1.18 编译期检测布局循环与两向绑定循环 | 写 `x == false`；父容器给硬高度、检查 `<=>` 链路 |
| FocusScope 聚焦方法名是 `focus()` / DialogShell 必须 `inherits Rectangle` | 没有 `force-focus`；未继承 Material Modal |

## 10. Rust 模块地图

```
src/
├── main.rs                 组装：CLI 参数 → 单实例锁 → i18n → AppState → MainWindow → ui.run()
├── cli.rs                   --version / -V / --help 纯函数解析（拿锁前处理）
├── single_instance.rs       单实例锁：Unix socket 互斥 + raise IPC + 陈旧锁自愈 + Drop 释放
├── slint_gen.rs             include_modules!() 唯一展开点
├── i18n.rs / config.rs / theme.rs   locale / 配置持久化 / 系统主题检测
├── consumer.rs              consumer 线程（分批 drain + 节流；consumer/throttle.rs 窗口判定）
├── event_watch.rs           Docker /events 订阅：黑名单过滤 + 400ms 合并 + 断流退避重连 + 连通跃迁补刷
├── bootstrap.rs             6s stats / 30s /system/df / 首屏加载 / /version 查询 / 主题监听
├── stale.rs                 StaleTracker：连续 N 轮无样本 → 边沿触发
├── models.rs (+models/update.rs)   Msg / ContainerInfo / ResourceSort / UpdateInfo 等纯数据
├── batch.rs                 容器多选状态
├── ui_state.rs (+log/update/follow_state/log_sync/config_io/refresh/rows_epoch)  AppState 按职责拆分
├── follow_runtime.rs        日志流运行时：建流 / 退避重连 / 探针判定 / 保活降级
├── log_status.rs            日志流四态提示文案唯一定义处
├── render.rs                CachedModel 差量同步 + 日志行 Append/Reset
├── ui_update.rs (+drain/df/log/update.rs)  DrainResult 位掩码 + 声明宏 + Msg 聚合
├── ui_apply.rs              抽屉 / 列表灌入 + clear_log_panel / clear_log_status / status_toast
├── detail_fmt/              抽屉格式化：container / image / netvol
├── ui_rows/                 行构建：containers / ledger / compose_tree / group_totals / images / netvol / sort
├── callbacks{,_container,_drawer,_image,_netvol,_compose,_sort,_update,_settings}.rs
├── update/                  mod（调度+编排）/discover（三级回退）/manifest（清单纯逻辑）/
│                            github（curl 兜底）/version（纯逻辑）/markdown（说明清洗）/install（探测+安装）
└── docker/                  mod（connect OnceLock 单例 + with_timeout 10s）/containers/images/
                             logs/log_batch/log_ts/log_types/stats/netvol/raw_http/
                             image_details/container_detail/system
```

所有文件正文（去头部与注释）≤ 300 行，超限按职责拆分。
锁纪律：锁内绝不 await / `invoke_from_event_loop` / 长迭代；`PoisonError` 不静默吞；所有 spawn 走 `state.rt`（锁内 clone handle → drop → spawn）。

## 11. Docker 接入约定

- 连接：`docker::connect()`（OnceLock 单例），只识别 `DOCKER_HOST` 中的 `unix://` 路径（tcp / ssh 不生效），默认 `/var/run/docker.sock`
- 可重试调用（列表 / stats / inspect / 磁盘占用）统一走 `docker::with_timeout`（10s）；删除容器 `force=true`；错误统一转 `Result<T, String>` 上抛
- CPU%：非流式 stats 自带 `precpu_stats`，本地无上一帧时兜底 → 首帧即真实值；`stats_prev` 随容器删除 `retain` 回收
- 日志 `.follow(true).tail(200|0)` + `timestamps`（json-file）；每 1024 行或距首行 60ms 投一批
- 日志结局：Eof / Cancelled / Idle（180s）/ Error；`probe_container` 判定 `Running` / `Stopped` / `Gone` / `Unreachable`，每条流独立存活标志
- 清理 `cleanup(stopped, dangling, unused_net, unused_vol)` 与四复选框一一对应；卷 prune 不加 `all` 过滤器，保持 Docker 默认匿名卷口径
- 卷 / 容器大小：bollard 0.21 未建模 `/system/df` 的 `Volumes` 键，由 `raw_http` 裸 HTTP + chunked 解码读取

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
