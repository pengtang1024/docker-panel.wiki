# 架构设计

本文介绍 Docker Panel 的 Slint 三线程架构、模块分层、消息流与
关键设计决策。仓库中的同名文档位于 `docs/architecture.md`，内容保持同步。

## 1. 技术栈（精确版本）

| 组件 | 精确版本 | Feature / 备注 |
|------|----------|----------------|
| Rust | stable | edition 2021 |
| Slint | **1.18.1** | `backend-winit` + `renderer-software` + `software-renderer-systemfonts` + `compat-1-18` + `std`；strict 模式已验证编译通过 |
| slint-build | **1.18.1** | build-dependency；`compile_with_config` + `with_bundled_translations("translations")` |
| bollard | **0.21** | Docker Engine API 纯 async 客户端 |
| tokio | **1.x** | `rt-multi-thread` + `macros` + `time` + `sync` + `rt`（default-features=false） |
| futures | **0.3** | — |
| futures-util | **0.3** | 提供 `StreamExt`（`.next().await`） |
| 渲染 | — | 纯软件渲染器，**无 Vulkan/GL/WGPU 依赖**，deb 包不依赖 libgl1 |
| 构建优化 | — | `opt-level="z"` + LTO + `codegen-units=1` + `panic="abort"` + strip（发布 profile） |

### 版本关键 API 限制

写代码时必须按下方版本的 API 行为写，禁止假设新版有的功能：

**Slint 1.18 已验证限制**（升级后需重新核对）：

| 限制 | 实际行为 | 绕过方式 |
|------|----------|----------|
| TabWidget 没有 `current-tab` property | 无法编程式切 Tab | 改成条件渲染或自绘 TabBar |
| ListView delegate 没有内置 MouseArea | 点 delegate 空白区不触发点击 | delegate 声明 `callback xxx(string);` + app.slint 注入实现 |
| delegate 不能直接 import AppActions global | 跨文件 global 可见性有坑 | 只声明 callback 属性，组装层注入实现 |
| TabWidget 子组件不继承 parent 尺寸 | Tab 容器不传 width/height | 实例化处**硬设**尺寸 |
| `software-renderer-systemfonts` 不打包字体 | 只从系统读字形 | 依赖系统装了 Noto CJK / 文泉驿 等 |
| `invoke_from_event_loop` 主线程安全 | 闭包里**绝不**碰 `Mutex<AppState>` | 只读闭包外 clone 的参数 |
| FocusScope 聚焦方法名是 `focus()` | 没有 `force-focus` | — |
| 无焦点元素时完全不派发按键 | 全局快捷键失效 | 根级 FocusScope 包裹全部 UI + 启动焦点引导 |
| 条件渲染移除焦点元素后焦点悬空 | 弹层关闭后按键无人处理 | 关闭处主动调 `global-shortcuts.focus()` 归还 |
| `select_bundled_translation` 必须在首个组件创建后调用 | 之前调用恒报 `NoTranslationsBundled` | 放在 `MainWindow::new()` 之后 |

**tokio 1.x 版本关键规则**：

| 规则 | 原因 |
|------|------|
| Runtime 必须是 `rt-multi-thread` | `current_thread` 单线程下后台 Docker 任务可能无法调度 |
| spawn 前必须 clone handle：`let h = rt.handle().clone(); h.spawn(...)` | 闭包里不能持有 `&Runtime` 引用 |
| `mpsc::Receiver<Msg>` 由 consumer 独占，**不进 Mutex** | 阻塞 `recv()` 时不能持锁，否则主线程 UI 回调全卡死 |

> 更多完整限制清单见仓库内 `AGENTS.md`。

## 2. 线程模型（三线程架构）

```
主线程 (ui.run() 阻塞)          consumer 线程                  tokio runtime (多线程)
┌──────────────────────┐       ┌────────────────────────┐       ┌───────────────────┐
│ UI 回调（搜索/排序/    │       │ recv_timeout(200ms) 循环 │       │ 3s 刷新 interval    │
│  操作/快捷键）──lock─▶│ drain_messages            │       │ 6s stats interval   │
│ 窗口关闭 → shutdown   │ build_*_rows ×4           │       │ spawn 异步任务      │
│   flag                │ detail_fmt::build_detail  │◀──────│ bollard API 调用    │
│                        │ drop(s) ──────────────────lock rel│ tx.send(Msg)        │
│                        │ invoke_from_event_loop     │       │ follow_logs 流      │
│                        │   apply_lists / apply_detail       │                     │
└──────────────────────┘       └────────────────────────┘       └───────────────────┘
     Mutex<AppState>                 mpsc::Receiver<Msg>          spawn(async { ... })
   + shutdown: AtomicBool            （consumer 独占，不进 Mutex）
```

### 定时刷新走 tokio interval（不是 Slint Timer）

软件渲染器 + MCP 模式下 Slint Timer 不触发（连 debug eprintln 都没有），定时任务全部改为 tokio interval：

- **3s 列表刷新**（`consumer::spawn_refresh_interval`）：每 tick 发起容器/镜像列表任务，结果走 `tx.send(Msg::*)`。网络/卷不在 3s 周期内，由操作后刷新与搜索/排序回调即时重建（`ui_apply::refresh_lists_now`）。
- **6s stats 采样**（`bootstrap::spawn_stats_interval`）：join_all 拉所有 running 容器 stats，首帧跳过——双采样 CPU% 算法需要前一帧。
- UI 回调与 interval tick 本身**不**碰 Slint Model——只发任务/改 state，consumer 统一调用 `invoke_from_event_loop` 更新 UI。

### Receiver 不进 Mutex —— 死锁唯一保证

`mpsc::Receiver<Msg>` 由 consumer 线程**独占所有权**，**不**放在 `AppState` 里。
这样 `rx.recv_timeout(200ms)` 永远不会阻塞主线程拿 state 锁。
如果 Receiver 放进 Mutex，consumer 阻塞 `recv()` 时持有锁 → 主线程任何
`state.lock()`（UI 回调、interval tick）全卡死。

### pump_and_apply 两阶段铁律（consumer.rs）

Phase 1 — **锁内**（微秒级，只做内存操作）：

```rust
let Ok(mut s) = state.lock() else { return };
let (need_update, latest_msg) = s.drain_messages(rx, first);
let (cm, im, nm, vm) = (build_container_rows(&s), build_image_rows(&s),
                        build_network_rows(&s), build_volume_rows(&s));
let detail_data = detail_fmt::build_detail_data(&s);         // 18 字段 SharedString 元组
let image_detail_data = detail_fmt::build_image_detail_data(&s);
let log_lines: Vec<LogLineRow> = s.logs.iter().map(...).collect();
// 操作完成立即刷新（ActionDone / PullDone / CleanupDone）→ 锁内 s.refresh()
drop(s);  // ⚠️ 必须在 invoke_from_event_loop 之前释放锁
```

Phase 2 — **锁外**：

```rust
invoke_from_event_loop(move || {
    let Some(ui) = ui_w.upgrade() else { return };
    ui_apply::apply_lists(&ui, cm, im, nm, vm, lm);   // 5 个 ModelRc 一次灌入
    // ... counts / sort_field / status_text / docker_ok / pull_open ...
    ui_apply::apply_detail(&ui, &detail_data);        // None 时无操作
    ui_apply::apply_image_detail(&ui, &image_detail_data);
}).ok();
```

闭包里**绝不碰 state**。

### 优雅退出

`rx.recv_timeout(200ms)` 替代阻塞 `recv()`，每次 timeout 检查 `AppState.shutdown` flag。
窗口关闭 → flag=true → consumer ~250ms 内 break → join → state/runtime 自然 drop。

## 3. 消息流（Msg 变体一览）

| 变体 | 触发源 | UI 行为 |
|------|--------|---------|
| `Containers(Result<Vec>)` | 3s interval / 手动刷新 | 替换容器列表 + 剪失效选择 |
| `Images(Result<Vec>)` | 3s interval / 手动刷新 | 替换镜像列表 + 剪失效选择 |
| `Networks(Result<Vec>)` | 3s interval / 手动刷新 / 操作后刷新 | 替换网络列表（网络视图） |
| `Volumes(Result<Vec>)` | 3s interval / 手动刷新 / 操作后刷新 | 替换卷列表（卷视图） |
| `Stats(String id, ContainerStatsSnapshot)` | 6s stats interval | 写入 `stats_prev` 双采样缓冲 → CPU%/内存/网络列 |
| `PullProgress(String)` | pull_image 进度闭包 | 状态文本更新 |
| `PullDone(Result)` | pull_image 结束 | 关弹窗 + **锁内立即 `s.refresh()`** |
| `ActionDone(desc, Result)` | 启停重启删除操作 | 状态文本 + **锁内立即 `s.refresh()`** |
| `CleanupDone(Result)` | cleanup prune 完成 | 状态文本 + **锁内立即 `s.refresh()`** |
| `ContainerDetail(Result<ContainerDetail>)` | inspect_container | 替换 `AppState.detail`，pump_and_apply 灌入 Drawer 详情 Tab |
| `LogLine(String)` | follow_logs Stream | 推入 `AppState.logs`（环形缓冲 cap=500） |

**统一套路**：所有 Docker 结果都走 `tx.send(Msg)`——不直接碰 Slint Model，
统一由 consumer pump 更新。锁内**绝不**做耗时操作（await / invoke_from_event_loop）。

## 4. Slint UI 模块

31 个 `.slint` 文件按职责拆分，app.slint 是唯一组装入口，子文件间**不互相 import**。

```
docker-panel/
├── app.slint              MainWindow：根级 global-shortcuts FocusScope（快捷键）+ 布局组装 + M3 色板接线
├── app-actions.slint      AppActions global：UI → Rust 的唯一回调入口
├── theme.slint            浅/深双主题 22 语义色令牌 + 字号/间距，theme_mode 三态
├── material-theme.slint   M3 色板映射：Theme.* → MaterialScheme（@material 组件跟随应用主题）
├── models.slint           ContainerRow / ImageRow / NetworkRow / VolumeRow / DetailPair / LogRow / LedgerSummary
├── top-bar.slint          TopBar：logo + 连接状态 + 搜索框(Ctrl+K) + 主题/刷新/清理/拉取按钮
├── sub-bar.slint          SubBar：筛选 chips + 排序 + 4 视图 tabs
├── cards.slint            资源列表区：容器视图走台账，镜像/网络/卷走卡片网格
├── ledger.slint           容器台账区：列宽统一计算 + 表头（可点击排序）+ @material ListView 虚拟化行
├── ledger-row.slint       台账行 delegate（30px）：状态轨 / 勾选框 / 微条 / 行内操作
├── ledger-band.slint      台账概览带：4 个计数 + CPU 占用 TOP4
├── ledger-cols.slint      台账列宽契约 global（表头与行共用同一组列宽）
├── card-image.slint       镜像卡片（运行/删除）
├── card-netvol.slint      网络/卷卡片（共用布局）
├── skel.slint             骨架屏占位
├── foot-bar.slint         底部 8 项资源概览
├── batch-bar.slint        批量操作浮动栏（选中容器才显示）
├── drawer.slint           右侧抽屉：详情/日志/环境 三 Tab（滚动容器用 @material ScrollView+ListView）
├── drawer-detail-row.slint 详情/环境行（kv / 代码盒 / 挂载 chip）
├── drawer-log-row.slint   日志行 delegate（虚拟化 ListView 的一行 = 一条日志）
├── dialogs.slint          PullDialog + CleanupDialog 弹窗（继承 DialogShell）
├── menu-layers.slint      排序菜单 + 卡片「···」菜单
└── components-*.slint     原子组件库按职能拆分：interact / nav / form / chip / align / state / empty / feedback / dialog
```

**delegates 不 import AppActions global**——只声明 `callback` 属性，由 app.slint
注入实现，绕开跨文件 global 兼容性坑。

**台账列宽必须由父级统一计算后显式下发**——Slint `HorizontalLayout` 先给每个子项
「首选宽度」（`Text` = 文本自然宽度），再把剩余空间按 `horizontal-stretch` 分；
弹性列若直接写 `horizontal-stretch: 1`，文本一长列就被撑宽，CPU / 内存列起点逐行漂移，
表格失去扫读价值。`LedgerArea` 算好 `name_w` / `image_w` 后显式下发给表头与行。

**TabWidget 内容必须显式 width/height**——Slint Tab 容器不传 parent 尺寸。

## 5. Rust 模块

```
src/
├── main.rs              组装入口：i18n → AppState → MainWindow → consumer/bootstrap 启动 → ui.run() → 优雅退出
├── slint_gen.rs         slint::include_modules!() 集中入口
├── i18n.rs              locale 检测（zh*→zh_CN）+ Rust 侧 t() + slint_language()
├── config.rs            AppConfig 持久化（directories + 手写 JSON 原子写）
├── consumer.rs          consumer 线程：recv_timeout Msg 泵 pump_and_apply + 3s 刷新 interval
├── bootstrap.rs         6s stats 采样 interval + 首屏四列表加载 + inspect 首容器
├── models.rs            Msg(+Stats/Networks/Volumes) / ContainerInfo / ImageInfo / ContainerDetail 等
├── batch.rs             BatchState 多选状态
├── ui_state.rs          AppState + drain_messages + persist
├── detail_fmt.rs        详情/镜像详情 → SharedString 元组格式化（format_bytes）
├── ui_rows/              行构建：containers（容器台账行）/ ledger（概览带 + 台账入口）/ images / netvol（网络/卷）
├── ui_update.rs         derive_update(Msg → UiUpdate)
├── ui_apply.rs          apply_detail / apply_lists / refresh_lists_now
├── callbacks.rs         回调绑定中枢 + restore_config（含启动焦点引导）
├── callbacks_container.rs   AppActions container_* 回调
├── callbacks_image.rs       AppActions image_remove 回调
└── docker/
    ├── mod.rs           connect() + pub use 重导出
    ├── containers.rs    list / start / stop / restart / remove
    ├── images.rs        list / pull（含进度闭包）/ remove
    ├── logs.rs          inspect_container + follow_logs（Stream → tx.send）
    ├── stats.rs         fetch_stats + compute_cpu_delta（双采样 CPU%）
    ├── netvol.rs        list_networks / list_volumes
    ├── image_details.rs inspect_image → ImageDetail
    └── system.rs        cleanup prune
```

**代码规范：所有文件 ≤ 300 行，超过必须按职责拆分。**

## 6. Docker 接入约定

- 连接：`Docker::connect_with_local_defaults()`，自动读 `DOCKER_HOST`，默认 `/var/run/docker.sock`
- 错误统一转 `Result<T, String>` 上抛，UI 层展示本地化文本
- 删除容器 `force=true`；删除镜像 `force=true`，被引用时 Docker 拒绝
- `inspect_container` → `ContainerDetail`，18 个字段（含 Labels）
- `inspect_image` → `ImageDetail`，14 个字段
- `follow_logs`：`.follow(true).tail("200")` 返回 Stream，逐行 `tx.send(Msg::LogLine(line))`
- stats：`docker.stats()` 返回 Stream，`.next().await` 取第一帧；双采样 CPU% 用 `compute_cpu_delta`
- 清理：stopped → `prune_containers` / dangling → `prune_images(true)` / unused → `prune_images(-a)`

### bollard 0.21 易踩坑速查

| 项目 | 实际类型 | 备注 |
|------|----------|------|
| `LogOutput` | `LogOutput::StdOut { message: Bytes }` | struct 变体，不是 tuple |
| `ContainerStateStatusEnum` | 没有 Default | `.as_ref().map(\|e\| e.to_string()).unwrap_or_default()` |
| `NetworkSettings.ports` | `Option<HashMap<String, Option<Vec<PortBinding>>>>` | 双层 Option |
| `PortBinding.host_port` | `Option<String>` | 不是 u16 |
| `LogsOptionsBuilder.tail` | 收 `&str` | 不是 `String` |
| `StatsOptionsBuilder` 路径 | `bollard::query_parameters::StatsOptionsBuilder` | 不是 `bollard::stats::*` |
| `list_networks` | 不用泛型参数 | `Some(ListNetworksOptionsBuilder::default().build())` |
| `list_volumes` | 需要 type annotation | `list_volumes(None::<ListVolumesOptions>)` |
| `Network` struct 字段 | 没有 `containers` 映射 | driver/scope/name/id 都是 `Option<String>` |
| `ContainerStatsResponse.networks` | `Option<HashMap<String, ContainerNetworkStats>>` | `rx_bytes/tx_bytes` 是 **u64**（不是 Option） |
| `docker.stats()` | 返回 Stream（不是 future） | `.next().await` 取第一帧 |
| 依赖 | `futures-util = "0.3"` | 提供 `StreamExt` / `join_all` |
