# 架构设计

Docker Panel 采用 **Slint 原生 GUI + 纯软件渲染器 + 三线程消息架构**。
本文描述当前代码状态（v0.6.0），与仓库中的 `docs/architecture.md` 保持一致；
更细的线程 / 交互 / Docker 坑条分别见仓库 `docs/arch/` 下的主题文档。

## 1. 技术栈（精确版本）

| 组件 | 精确版本 | Feature / 备注 |
|------|----------|----------------|
| Rust | stable | edition 2021 |
| Slint | **1.18.1** | `backend-winit` + `renderer-software` + `software-renderer-systemfonts` + `compat-1-18` + `std` |
| slint-build | **1.18.1** | `compile_with_config` + `with_bundled_translations("translations")` |
| bollard | **0.21** | Docker Engine API 纯 async 客户端 |
| tokio | **1.x** | `rt-multi-thread` + `macros` + `time` + `sync` + `rt`（`default-features=false`） |
| futures | **0.3** | 并发组合 |
| futures-util | **0.3** | 提供 `StreamExt`（`.next().await`） |
| serde_json | **1.x** | bollard 内部序列化 |
| anyhow | **1.x** | 错误上下文 |
| sha2 | **0.10** | 自动更新包 SHA-256 校验；HTTP 走系统 `curl`，不引入 TLS crate |
| arboard | **3.x** | 剪贴板；Wayland 走 data-control 协议，无需外部 `wl-copy` |
| 渲染 | — | 纯软件渲染器，无 Vulkan / GL / WGPU 依赖，deb 包不依赖 `libgl1` |
| 构建优化 | — | `opt-level="z"` + LTO + `codegen-units=1` + `panic="abort"` + strip |

## 2. 线程模型

```
主线程 (ui.run() 阻塞)          consumer 线程                  tokio runtime (多线程)
┌──────────────────────┐       ┌────────────────────────┐       ┌───────────────────┐
│ UI 回调（搜索/排序/    │       │ recv_timeout(≤100ms) 循环 │       │ 3s 列表刷新 interval │
│  操作/快捷键）──lock─▶│ 分批 drain（≤2048 条/批） │       │ 6s stats interval   │
│ 窗口关闭 → shutdown   │ pending.merge 聚合        │       │ 30s 卷占用 interval │
│   flag                │ 120ms 节流 apply          │◀──────│ bollard API 调用    │
│                        │ 只重建变化区域 → drop lock│       │ tx.send(Msg)        │
│                        │ invoke_from_event_loop     │       │ follow_logs 流      │
│                        │   render 缓存 + apply_drawer│      │ inspect_container   │
└──────────────────────┘       └────────────────────────┘       └───────────────────┘
     Mutex<AppState>                 mpsc::Receiver<Msg>          spawn(async { ... })
   + shutdown: AtomicBool            （consumer 独占，不进 Mutex）
```

### Receiver 不进 Mutex

`mpsc::Receiver<Msg>` 由 consumer 线程**独占所有权**，不放进 `AppState`。
这样 `rx.recv_timeout(≤100ms)` 永远不会阻塞主线程拿 state 锁；
如果 Receiver 放进 Mutex，consumer 阻塞 `recv()` 时持锁 → 所有 UI 回调 / interval tick 全部卡死。

### 两阶段泵

1. **锁内 drain**：单批最多 `MAX_DRAIN_BATCH = 2048` 条，多批合并成 `DrainResult`；
2. **锁外 apply**：最多每 `UI_MIN_INTERVAL = 120ms` 应用一次 UI；
   锁内只构建本批**真正变化**的区域（容器台账 / 镜像 / 网络 / 卷 / 抽屉 / 日志），
   drop 锁后再 `invoke_from_event_loop`，闭包绝不碰 `Mutex<AppState>`。

日志洪峰下只追加日志行模型，不重算四类列表与抽屉；日志窗口超过 2000 行时分块裁剪、
保留最近 1000 行，UI 行模型能追加就不整表重建（避免逐行错位与重排卡顿）。

### 定时任务（tokio interval，不是 Slint Timer）

软件渲染器 + MCP 模式下 Slint Timer 不触发，所有定时任务走 tokio interval：

| 周期 | 任务 | 说明 |
|------|------|------|
| 3s | 四类列表刷新（`consumer::spawn_refresh_interval`） | `refresh()` 带 in-flight 去重，上一轮未完成则跳过本轮 |
| 6s | 所有运行中容器 stats（`bootstrap::spawn_stats_interval`） | 整轮打包成一条 `StatsBatch`，CPU% 用双采样差值 |
| 30s | 卷磁盘占用（`bootstrap::spawn_volume_size_interval`） | `/system/df` 遍历卷目录，低频单独跑 |

- 首屏由 `spawn_initial_load` 并发拉四类列表；拿到容器后**立刻补采一轮 stats**，
  首帧 CPU% 用 Docker 同帧返回的 `precpu_stats` 兜底 → 启动约 1s 内就有真实数值
- 所有可重试 Docker 调用统一走 `docker::with_timeout`（10s）
- 主题监听用 `dconf watch` 事件驱动 + 5s gsettings 轮询兜底；阻塞读放独立 reader 线程，
  监控线程用 `recv_timeout` 轮询 shutdown，保证窗口关闭时能及时 join

### 状态写入纪律

- `sort_field` / `sort_desc` / `filter` / `view` / 搜索词由 **UI 回调独占写入**；
  consumer 只刷数据，不回写用户操作过的属性（否则旧快照会把箭头/筛选打回旧值）
- `rows_epoch`：排序 / 筛选 / 搜索变更时递增；consumer 应用行模型前比对，
  epoch 变了就丢弃锁内按旧条件构建的行
- `log_epoch` / `stream_epoch`：分别用于日志行模型过期判定与日志流丢弃旧消息

### 优雅退出

窗口关闭 → `shutdown = true` → consumer 在 ≤100ms 内 break → join；
主题监控线程同样在 200ms 内退出；退出前把配置落盘。

## 3. 消息流（Msg 变体）

| 变体 | 触发源 | UI 行为 |
|------|--------|---------|
| `Containers(Result<Vec<ContainerInfo>>)` | 3s interval / 手动刷新 | 替换容器列表（保留旧 stats） |
| `Images(Result<Vec<ImageInfo>>)` | 3s interval / 手动刷新 | 替换镜像列表 + 后台补查层数 |
| `Networks(Result<Vec<NetworkInfo>>)` | 3s interval / 手动刷新 | 替换网络列表 |
| `Volumes(Result<Vec<VolumeInfo>>)` | 3s interval / 手动刷新 | 替换卷列表 |
| `StatsBatch(Vec<(String, ContainerStatsSnapshot)>)` | 6s stats interval / 首屏补采 | 写入双采样缓冲 → 容器行 CPU / 内存 / 网络列同帧更新 |
| `PullProgress(String)` | 拉取进度闭包 | 更新弹窗进度文本 |
| `PullDone(Result<String>)` | 拉取结束 | 关闭弹窗并立即刷新 |
| `ActionDone(desc, Result)` | 启停 / 重启 / 删除 | 底栏状态 + 立即刷新 |
| `CleanupDone(Result)` | cleanup prune 完成 | 底栏状态 + 立即刷新 |
| `ContainerDetail(Result<ContainerDetail>)` | `inspect_container` | 替换抽屉详情 |
| `LogBatch(u64, Vec<String>)` | `follow_logs` 流 | 仅接受当前 `stream_epoch`；推入日志窗口并追加 UI 行模型 |
| `LogStreamEnded(u64)` | 流结束 | 清理当前流的跟随状态，允许重新建流 |
| `LogStreamStatus(u64, String)` | `follow_runtime` 判定 | 写日志面板状态位：重连中 / 已恢复 / 已停止 |
| `ImageDetail(Result<ImageDetail>)` | `inspect_image` | 替换镜像抽屉 |
| `ImageLayers(Vec<(String, usize)>)` | 层数回填 | 更新镜像层数缓存 |
| `VolumeSizes(HashMap<String, u64>)` | 30s `/system/df` | 更新卷大小列 |
| `UpdateCheckDone(bool, bool, Result<UpdateInfo, String>)` | 启动 10s 后 / 6h 轮询（24h 节流）/ 手动 | `(manual, auto_installing, result)`；写 `update_info`、顶栏徽标；手动失败写弹窗，启动失败静默 |
| `UpdateProgress(i32, String)` | 下载 / 安装任务 | 弹窗进度条 + 状态文案（1% 节流） |
| `UpdateDone(Result<String, String>, bool)` | 安装任务结束 | 成功标记 `update_restart_needed`，顶栏徽标转琥珀色 |

所有 Docker 结果都走 `tx.send(Msg)`，不直接碰 Slint Model。

### 自动更新任务

`update::spawn_scheduler` 启动 10s 后检查一次，之后每 6h 醒来判断是否满 24h。
`spawn_check` / `spawn_install` 内的系统 `curl`、`pkexec`、文件 IO 全部放
`tokio::task::spawn_blocking`；进度按 1% 节流发 `Msg::UpdateProgress`；检查与安装共用
`AppState.update_busy` 互斥。下载后必须核对 Release `checksums.txt` 的 SHA-256，
安装前判定 dpkg 管理 / 目录可写 / pkexec 可用；开发构建与非 Linux 只提示不安装。

## 4. Slint UI 模块（38 个文件）

`app.slint` 是唯一组装入口，子文件之间**不互相 import**（保持无环 DAG）。

```
ui/
├── app.slint                MainWindow：布局组装 + 根级 FocusScope 快捷键 + M3 色板接线
├── app-actions.slint        AppActions global：UI → Rust 的唯一回调入口
├── main-area.slint          主列表工作区：SubBar + BatchBar + ListArea
├── theme.slint              三态主题设计令牌（auto / light / dark）
├── material-theme.slint     Theme.* → MaterialScheme（M3 组件跟随应用主题）
├── models.slint             行 / 详情 / 日志 / 概览带结构体
├── top-bar.slint            顶栏：连接状态 + 搜索 + 主题 / 刷新 / 清理 / 更新 / 拉取
├── sub-bar.slint            筛选 chips + 排序菜单 + 多选 + 四视图 tabs
├── list-area.slint          列表宿主：容器台账 / 三个表格列表 / 空态 / 骨架屏
├── ledger.slint             台账：列宽计算 + 表头 + 虚拟化混合行
├── ledger-row.slint         30px 容器行 delegate
├── ledger-tree-row.slint    28px 项目带 / 服务带 delegate（通栏，与台账行共用列结构）
├── ledger-band.slint        概览带：4 计数 + CPU TOP4
├── ledger-cols.slint        台账列宽契约 global
├── image-list.slint         镜像表格列表
├── network-list.slint       网络表格列表
├── volume-list.slint        卷表格列表
├── components-list.slint    表格共用：ListCols 列宽契约 + 表头单元格
├── skel.slint               骨架屏
├── foot-bar.slint           底栏 8 项概览
├── batch-bar.slint          批量操作浮动栏
├── drawer.slint             右侧抽屉：详情 / 日志 / 环境
├── drawer-detail-row.slint  详情 / 环境行（kv / 代码盒 / 挂载）
├── drawer-log-row.slint     日志行 delegate（虚拟化）
├── dialogs.slint            PullDialog + CleanupDialog（继承 DialogShell）
├── update-dialog.slint      自动更新弹窗：版本对比 / 说明 / 进度 / 开关 / 安装与重启
├── update-state.slint       自动更新 UI 状态 global（顶栏 / 弹窗 / Rust 共享）
├── menu-layers.slint        排序菜单 + 行「···」菜单浮层
└── components-*.slint       原子组件库（其余 9 个）：interact / nav / form / chip / align /
                             state / empty / feedback / dialog
```

关键 UI 约束：

- **列宽由父级统一计算后显式下发**：`LedgerArea` / 各表格列表算好弹性列宽，
  表头与行共用同一组值；否则长文本会把列撑宽，CPU / 内存列起点逐行漂移
- **台账行与分组带必须镜像同一套列结构**：`ledger-tree-row.slint` 与 `ledger-row.slint`
  共用 `LedgerCols` 和同一组 `name_w` / `image_w` / `show_disk` / `show_ports`
- **TouchArea 声明在布局之前**：Slint 按声明顺序命中，后声明的兄弟先拿事件；
  整行热区若在按钮之后会让按钮失效
- **delegate 不 import AppActions**：只声明 `callback`，由组装层注入实现
- M3 的 `Palette.color-scheme` 与 `MaterialPalette.schemes` 经组件属性中转赋值，
  不能在全局直接写赋值语句；主题切换时重新灌色板

### Slint 1.18 已验证限制（摘要）

| 限制 | 应对 |
|------|------|
| TabWidget 没有 `current-tab` | 自绘 TabBar 或条件渲染 |
| ListView delegate 没有内置点击 | delegate 内声明 MouseArea / callback |
| delegate 不能直接 import AppActions | 只声明 callback，组装层注入 |
| `software-renderer-systemfonts` 不打包字体 | 依赖系统 CJK 字体 |
| `invoke_from_event_loop` 闭包不能碰 state | 只读闭包外 clone 的参数 |
| 无焦点元素时不派发按键 | 根级 FocusScope + 启动焦点引导 |
| 条件渲染移除焦点元素后焦点悬空 | 关闭弹层时主动 `focus()` 归还 |
| `select_bundled_translation` 必须在首个组件创建后调用 | 放在 `MainWindow::new()` 之后 |
| 禁止 `!expr` 前缀否定 | 写 `x == false` |
| 布局循环绑定在 1.18 编译期报错 | 父容器给硬高度，或去掉子元素 `height: parent.height` |

## 5. Rust 模块

```
src/
├── main.rs                 组装入口：i18n → AppState → MainWindow → 启动后台 → ui.run() → 优雅退出
├── slint_gen.rs            include_modules!() 唯一展开点
├── i18n.rs                 locale 检测 + t()/trf()/trfp() + slint_language()
├── config.rs               config.json 原子读写
├── theme.rs                gsettings / GTK settings.ini 暗色检测
├── consumer.rs             consumer 线程 + 3s 刷新 interval + 120ms 节流
├── bootstrap.rs            6s stats / 30s 卷占用 / 首屏加载 / 主题监听
├── models.rs               Msg / ContainerInfo / ImageInfo / ContainerDetail / ResourceSort 等
│   └── update.rs           自动更新类型：UpdateInfo / InstallPlan / UnsupportedReason
├── batch.rs                容器多选状态
├── ui_state.rs             AppState + 刷新去重 / 超时 + 日志流状态 + cleanup_counts + persist
│   ├── log_sync.rs         日志窗口裁剪 + UI 行模型同步账（Append / Reset）
│   └── config_io.rs        AppState ↔ config.json 字段搬运
├── follow_runtime.rs       日志流运行时：建流 / 退避重连 / 探针 / 保活
├── log_status.rs           三条日志流状态文案的唯一定义处
├── render.rs               CachedModel 差量同步 + 日志行 Append / Reset
├── ui_update.rs            DrainResult + 有上限 drain + Msg 聚合
│   └── update.rs           自动更新消息 → AppState / DrainResult
├── ui_apply.rs             抽屉 / 列表灌入 + 日志清理 + 状态栏 toast
├── detail_fmt/             抽屉格式化：mod / container / image / netvol
├── ui_rows/                行构建：containers / ledger / compose_tree / group_totals /
│                           images / netvol
├── callbacks.rs            回调绑定中枢 + restore_config + 启动焦点引导
├── callbacks_container.rs  容器启停 / 重启 / 删除 / 日志 / inspect / 批量
├── callbacks_drawer.rs     抽屉 Tab / 日志跟随 / 复制 / 清空
├── callbacks_image.rs      镜像选中 / 删除
├── callbacks_netvol.rs     网络 / 卷选中 / 删除回调
├── callbacks_compose.rs    内联树展开 / 收起（compose_collapsed 唯一写入方）
├── callbacks_sort.rs       三个资源列表的表头排序（各自独立 + 持久化）
├── callbacks_update.rs     自动更新：检查 / 安装 / 下载页 / 重启 / 两个开关
├── update/                 自动更新运行时
│   ├── mod.rs              调度 + 任务编排 + UI 快照
│   ├── github.rs           GitHub Releases API（系统 curl + JSON）
│   ├── version.rs          版本比较 / 资产选择 / checksums（纯逻辑 + 单测）
│   ├── install.rs          环境探测 / deb（pkexec）与裸二进制替换
│   └── install/download.rs 缓存目录 / curl 下载 / SHA-256
└── docker/
    ├── mod.rs              connect() + with_timeout(10s) + 重导出
    ├── containers.rs       list / start / stop / restart / remove
    ├── images.rs           list / pull / remove
    ├── logs.rs             follow_logs：批次投递 + 空闲超时 + 取消
    ├── log_types.rs        结束原因 / 错误分类 / 退避常量（纯类型）
    ├── stats.rs            fetch_stats + compute_cpu_delta
    ├── netvol.rs           list_networks / list_volumes / volume_sizes
    ├── raw_http.rs         Unix socket 裸 HTTP + chunked 解码（读 bollard 未建模的 Volumes 键）
    ├── image_details.rs    inspect_image
    ├── container_detail.rs inspect_container + probe_container
    └── system.rs           cleanup prune（四开关）
```

文件正文（去头部与注释）≤ 300 行，超限按职责拆分。

## 6. Docker 接入约定

- 连接：`Docker::connect_with_local_defaults()`；只识别 `DOCKER_HOST` 中的 `unix://` 路径（tcp / ssh 不生效），默认 `/var/run/docker.sock`
- 错误统一转 `Result<T, String>` 上抛，UI 层展示本地化文本
- 删除容器 `force=true`；删除镜像 `force=true`，被引用时 Docker 拒绝
- 刷新去重：`refresh_inflight` 防止慢 Docker 下 3s 任务无界叠加
- CPU%：非流式 stats 自带 `precpu_stats`，本地没有上一帧时用它兜底 → 首帧即真实值
- 日志：`.follow(true).tail(200|0)`；每 1024 行或距首行 60ms 投一批，避免逐行惊群
- 日志结局：正常结束 / 取消 / Idle（180s 无输出）/ 错误；探针判定容器
  Running / Stopped / Gone / Unreachable，每条流有独立存活标志
- 重连：1s → 2s → 4s → 8s → 10s；8 次失败后转 30s 保活，永不静默放弃
- 清理：`cleanup(stopped, dangling, unused_net, unused_vol)` 与弹窗四个复选框一一对应；
  未使用卷不加 `all` 过滤器，保持 Docker 默认的匿名卷口径
- 卷大小：bollard 0.21 只建模了废弃的 `VolumeUsage` 键，守护进程返回 `Volumes` →
  由 `raw_http` 直接请求 `/system/df?type=volume` 并解码

### bollard 0.21 易踩坑

| 项目 | 实际类型 / 行为 |
|------|-----------------|
| `LogOutput` | `LogOutput::StdOut { message: Bytes }`，struct 变体不是 tuple |
| `ContainerStateStatusEnum` | 没有 Default，需 `as_ref().map(...).unwrap_or_default()` |
| `NetworkSettings.ports` | `Option<HashMap<String, Option<Vec<PortBinding>>>>` |
| `PortBinding.host_port` | `Option<String>`，不是 `u16` |
| `LogsOptionsBuilder.tail` | 收 `&str`，不是 `String` |
| `StatsOptionsBuilder` | 路径是 `bollard::query_parameters::*` |
| `list_networks` | 不用泛型参数 |
| `list_volumes` | 需要 type annotation：`None::<ListVolumesOptions>` |
| `prune_volumes` | 参数是泛型 `Option<impl Into<PruneVolumesOptions>>`；传 builder 的具体 `build()` 值，不能传 builder 本身 |
| `Network` 结构 | 没有 `containers` 映射，关联容器数由容器列表反推 |
| `ContainerStatsResponse.networks` | `Option<HashMap<...>>`，`rx_bytes/tx_bytes` 是 `u64` |
| `docker.stats()` | 返回 Stream，不是 future |
| `/system/df` 卷占用 | bollard 反序列化拿不到 `Volumes` 键，需裸 HTTP |
