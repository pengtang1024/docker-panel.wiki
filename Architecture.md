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
│ UI 回调（搜索/排序/    │       │ recv_timeout(≤100ms) 循环 │       │ 3s 刷新 interval    │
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

### 定时刷新走 tokio interval（不是 Slint Timer）

软件渲染器 + MCP 模式下 Slint Timer 不触发（连 debug eprintln 都没有），定时任务全部改为 tokio interval：

- **3s 列表刷新**（`consumer::spawn_refresh_interval`）：每 tick 锁内 `s.refresh()` 并发刷新容器 / 镜像 / 网络 / 卷，结果走 `tx.send(Msg::*)`；`refresh()` 带 in-flight 去重，上一轮未完成则跳过本轮。
- **6s stats 采样**（`bootstrap::spawn_stats_interval`）：join_all 拉所有 running 容器 stats，首帧跳过——双采样 CPU% 算法需要前一帧；整轮打包成一条 `StatsBatch` 消息。
- **30s 卷占用**（`bootstrap::spawn_volume_size_interval`）：`/system/df` 遍历卷目录，低频单独跑。
- 所有列表 / 统计 / inspect 调用都经 `docker::with_timeout`（10s），防止守护进程无响应时后台任务无限挂起。
- UI 回调与 interval tick 本身**不**碰 Slint Model——只发任务 / 改 state，consumer 统一调用 `invoke_from_event_loop` 更新 UI。

### Receiver 不进 Mutex —— 死锁唯一保证

`mpsc::Receiver<Msg>` 由 consumer 线程**独占所有权**，**不**放在 `AppState` 里。
这样 `rx.recv_timeout(≤100ms)` 永远不会阻塞主线程拿 state 锁。
如果 Receiver 放进 Mutex，consumer 阻塞 `recv()` 时持有锁 → 主线程任何
`state.lock()`（UI 回调、interval tick）全卡死。

### 分批 drain + 120ms 节流（consumer.rs）

日志洪峰下，旧实现「每条 Msg 一次 invoke + 重建全部列表」会把 UI 线程压死，也会因长时间持锁饿死点击回调。当前实现分三层防护：

```rust
// Phase 1 — 锁外等待，锁内分批消费
// 有 pending 时只睡到 120ms 节流窗口结束（最多 100ms，保证 shutdown 可观测）
let wait = poll_timeout(pending.has_ui_changes(), last_apply.elapsed());
let first = rx.recv_timeout(wait)?;
loop {
    let res = {
        let Ok(mut s) = state.lock() else { return };
        s.drain_messages(&rx, first.take(), MAX_DRAIN_BATCH) // 单批 ≤2048
    };
    pending.merge(res);                            // 多批合并成一个 DrainResult
    if pending.shutdown { return; }
    if !pending.has_more || last_apply.elapsed() >= UI_MIN_INTERVAL { break; }
}

// Phase 2 — 每 120ms 最多应用一次 UI
if pending.has_ui_changes() && last_apply.elapsed() >= UI_MIN_INTERVAL {
    apply_ui(&state, &ui, &mut pending);
}
```

```rust
// apply_ui：锁内只 build 真正变化的区域 → drop lock → 锁外 invoke
let res = std::mem::take(pending);
let Ok(mut s) = state.lock() else { return };
if res.refresh_now { s.refresh(); }
// 每类列表独立标记：一条 stats 只重建容器行，不连带重建镜像/网络/卷
let container_ledger = res.containers_changed.then(|| ui_rows::build_container_ledger(&s));
let image_rows = res.images_changed.then(|| ui_rows::build_image_rows(&s));
let network_rows = res.networks_changed.then(|| ui_rows::build_network_rows(&s));
let volume_rows = res.volumes_changed.then(|| ui_rows::build_volume_rows(&s));
let drawer = res.drawer_changed.then(|| detail_fmt::build_drawer_data(&s));
// 日志行模型同步：模型是窗口的镜像，能追加就追加（可见行不重排 → 不卡）
let log_sync = res.logs_changed.then(|| {
    let epoch = s.log_epoch.load(Ordering::Acquire);
    let action = match s.log_sync_plan() {
        LogSyncPlan::Append { from } => LogModelSync::Append(rows_of(&s.logs[from..])),
        LogSyncPlan::Reset => LogModelSync::Reset(rows_of(&s.logs)),
    };
    s.commit_log_sync();
    (action, s.log_epoch.clone(), epoch)
});
drop(s);  // ⚠️ 必须在 invoke_from_event_loop 之前释放

invoke_from_event_loop(move || {
    // render::containers(rows) 走 thread_local 缓存模型，只 set 变化的列表
    ui_apply::apply_drawer(&ui, &drawer);
    // 构建增量后 UI 线程可能已 Clear/切容器：epoch 变了就丢弃旧行
    if let Some((action, epoch_ref, epoch)) = log_sync {
        if epoch_ref.load(Ordering::Acquire) == epoch {
            ui.set_log_rows(render::logs_sync(action));
        }
    }
}).ok();
```

关键点：

- **单批上限**：`MAX_DRAIN_BATCH = 2048`，避免日志洪峰时无界 `try_recv` 长时间占锁。
- **UI 节流**：`UI_MIN_INTERVAL = 120ms`（约 8 次/秒）；有待更新时 `poll_timeout` 只睡到窗口结束（≤100ms，兼顾 shutdown），把最坏 UI 应用延迟从约 200ms 收敛到约 120ms。
- **变化区域**：`DrainResult` 按列表分别标记 `containers_changed / images_changed / networks_changed / volumes_changed / drawer_changed / logs_changed`；纯日志消息不会重算容器 / 镜像 / 网络 / 卷 / 抽屉。
- **日志缓冲**：`LogBatch(epoch, lines)` 整批推入 `AppState.logs`，超上限时**分块**裁剪（`LOG_ROWS_MAX = 2000` → 保留 `LOG_ROWS_KEEP = 1000`）；UI 侧日志行模型只追加不重建。
- **两阶段铁律**：锁内只 build，`invoke_from_event_loop` 闭包绝不碰 `Mutex<AppState>`；`log_epoch` 用共享 `Arc<AtomicU64>`，闭包只读原子判断行模型是否已过期。
- **行模型过期判定（`rows_epoch`）**：行是在锁内按**当时**的排序 / 筛选 / 搜索条件建的，锁外才写 UI；期间用户改了条件，这批行落地就会让列表顺序与排序箭头打架。排序 / 筛选 / 搜索变更时回调递增 `AppState::rows_epoch`，consumer 锁内快照、锁外比对，epoch 变了就丢弃这批旧行。
- **consumer 不回写用户操作过的状态**：`sort_field` / `sort_desc` / `filter` / `view` 等由 UI 回调独占写入，consumer 只刷数据（锁内取快照、锁外写 UI），避免把用户刚改的状态打回旧值。

### 优雅退出

`rx.recv_timeout(≤100ms)` 替代阻塞 `recv()`，每次 timeout 检查 `AppState.shutdown` flag。
窗口关闭 → flag=true → consumer ~100ms 内 break → join → state/runtime 自然 drop。
主题监听的 dconf 阻塞读放在独立 reader 线程，监控线程用 `recv_timeout(200ms)` 轮询 shutdown，避免 join 时永久阻塞。

## 3. 消息流（Msg 变体一览）

| 变体 | 触发源 | UI 行为 |
|------|--------|---------|
| `Containers(Result<Vec<ContainerInfo>>)` | 3s interval / 手动刷新 | 替换容器列表（保留旧 stats） |
| `Images(Result<Vec<ImageInfo>>)` | 3s interval / 手动刷新 | 替换镜像列表 + 后台补查层数 |
| `Networks(Result<Vec<NetworkInfo>>)` | 3s interval / 手动刷新 | 替换网络列表（网络视图） |
| `Volumes(Result<Vec<VolumeInfo>>)` | 3s interval / 手动刷新 | 替换卷列表（卷视图） |
| `StatsBatch(Vec<(String, ContainerStatsSnapshot)>)` | 6s stats interval | 写入 `stats_prev` 双采样缓冲 → CPU% / 内存列（整轮打包成一条消息，数值同帧更新） |
| `PullProgress(String)` | `pull_image` 进度回调闭包 | 状态文本更新 |
| `PullDone(Result<String>)` | pull_image 结束 | 关弹窗 + 标记立即刷新 |
| `ActionDone(desc, Result)` | 启停重启删除操作 | 状态文本 + 标记立即刷新 |
| `CleanupDone(Result)` | cleanup prune 完成 | 状态文本 + 标记立即刷新 |
| `ContainerDetail(Result<ContainerDetail>)` | `inspect_container` → 详情面板 | 替换 `AppState.detail` → Drawer 详情 Tab |
| `LogBatch(u64, Vec<String>)` | `follow_logs` Stream | `(stream_epoch, 行列表)`；不匹配当前流则丢弃 → 推入 `AppState.logs`（窗口 ≤2000 行）→ 追加到 UI 行模型 |
| `LogStreamEnded(u64)` | follow_logs 任务结束 | 仅当前 stream_epoch 时清空 `follow_id` 并释放 cancel sender，允许下次重新建流 |
| `LogStreamStatus(u64, String)` | follow_runtime 判定结局 | 仅当前 stream_epoch 时写入 `log_status`（日志面板工具栏状态位）；文案见 `src/log_status.rs`（重连中 / 已恢复 / 已停止） |
| `ImageDetail(Result<ImageDetail>)` | `inspect_image` → 镜像详情 | 替换 `AppState.image_detail` → 镜像抽屉 |
| `ImageLayers(Vec<(String, usize)>)` | 镜像层数批量回填 | 更新 `image_layers` 缓存 |
| `VolumeSizes(HashMap<String, u64>)` | 30s `/system/df` | 更新卷磁盘占用列 |

### 消息处理流水线

```
                     tokio spawn
  ┌──────────┐    refresh()     ┌──────────────┐    tx.send()    ┌───────────┐
  │ 主线程    │────────────────▶│ 后台 async    │──────────────▶│ Receiver  │
  │ UI 回调   │  /UI 操作/inspect│ bollard API   │                 │ (consumer)│
  │ /interval │                  │ follow_logs   │◀──Stream──────│           │
  └──────────┘                  └──────────────┘                 └─────┬─────┘
                                                                       │
                   ┌─────────────────────────────────────────────────┘
                   ▼
         ┌──────────────────────────┐
         │ lock state               │
         │ drain_messages ≤2048/批   │  逐条更新 containers / images / networks / volumes / detail / logs
         │ 分块裁剪 logs 到 ≤2000 行  │  （ui_update.rs，每条只做 O(1) 状态更新）
         │ drop lock                │
         └────────────┬─────────────┘
                      │ pending.merge（最多每 120ms 一次；无变化不 apply）
                      ▼
         ┌──────────────────────────┐
         │ lock state               │
         │ 只 build 变化区域          │  containers_changed → ui_rows::build_container_ledger
         │ drop lock                │  drawer_changed → detail_fmt::build_drawer_data
         └────────────┬─────────────┘  logs_changed → log_sync_plan() → Append / Reset
                      │ invoke_from_event_loop
                      ▼
         ┌──────────────────────────────────────────────────┐
         │ 主线程（闭包在 Slint 事件队列里执行）                 │
         │                                                    │
         │  render::containers(rows) 等 thread_local 缓存同步  │
         │    └ ui.set_container_rows / set_image_rows / ...  │
         │  epoch 匹配才 ui.set_log_rows(render::logs_sync(..)) │
         │  ui_apply::apply_drawer(&ui, drawer)               │
         │  ui.set_total_* / set_running_containers / ...     │
         └──────────────────────────────────────────────────┘
```

**统一套路**：所有 Docker 结果都走 `tx.send(Msg)`——不直接碰 Slint Model，
统一由 consumer pump 更新。锁内**绝不**做耗时操作（await / invoke_from_event_loop）。

## 4. Slint UI 模块

33 个 `.slint` 文件按职责拆分，app.slint 是唯一组装入口，子文件间**不互相 import**。

```
docker-panel/
├── app.slint              MainWindow：根级 global-shortcuts FocusScope（快捷键）+ 布局组装 + M3 色板接线
├── app-actions.slint      AppActions global：UI → Rust 的唯一回调入口
├── main-area.slint        主列表工作区：Compose 侧栏树 + SubBar + BatchBar + CardsArea（从 app.slint 拆出）
├── theme.slint            浅/深双主题 22 语义色令牌 + 字号/间距，theme_mode 三态
├── material-theme.slint   M3 色板映射：Theme.* → MaterialScheme（@material 组件跟随应用主题）
├── models.slint           ContainerRow / ImageRow / NetworkRow / VolumeRow / ComposeNode / DetailPair / LogRow / LedgerSummary
├── top-bar.slint          TopBar：logo + 连接状态 + 搜索框(Ctrl+K) + 主题/刷新/清理/拉取按钮
├── sub-bar.slint          SubBar：状态筛选 chips + 排序 + 4 视图 tabs
├── compose-tree.slint     Compose 侧栏树：项目 → 服务两级 + 全部容器 / 独立容器（@material ListView）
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

**侧栏树一行两个热区**——展开箭头与标签各有一个 TouchArea，箭头必须声明在标签**之前**
（Slint 按声明顺序命中，后声明的兄弟节点先拿事件）；树用 @material `ListView` 而非
`ScrollView + VerticalLayout`（Flickable 的非布局子元素高度默认吃到 100% 视口高，
多行会被等比压扁、永不溢出）。侧栏只在容器视图实例化，条件渲染移除焦点元素后要
主动 `global-shortcuts.focus()` 归还焦点。

## 5. Rust 模块

```
src/
├── main.rs              组装入口：i18n → AppState → MainWindow → consumer/bootstrap 启动 → ui.run() → 优雅退出
├── slint_gen.rs         slint::include_modules!() 集中入口（只在这里展开一次）
├── i18n.rs              locale 检测（zh*→zh_CN）+ Rust 侧 t() / trf() / trfp() + slint_language()
├── config.rs            AppConfig 持久化（~/.config/docker-panel/config.json，原子写）
├── theme.rs             主题解析（auto/light/dark → 跟随 dconf / GTK）
├── consumer.rs          consumer 线程：分批 drain + 120ms 节流 apply + 3s 刷新 interval
├── bootstrap.rs         首屏加载 / 6s stats 采样 / 30s 卷占用 / 主题监听
├── models.rs            Msg / ContainerInfo / ImageInfo / ContainerDetail / ImageDetail 等
├── batch.rs             BatchState 多选状态
├── compose_scope.rs     Compose 侧栏树状态：ComposeScope（全部/项目/服务/独立容器）+ ComposeState（范围 + 展开集合）
├── ui_state.rs          AppState + drain_messages + rows_epoch + 日志流状态字段
│   ├── log_sync.rs      日志窗口裁剪 + UI 行模型同步账（LogSyncPlan: Append / Reset）
│   └── config_io.rs     AppState ↔ config.json 读写（字段搬运，越界值回落默认）
├── follow_runtime.rs    日志流运行时：建流 / 退避重连 / 探针判定 / 保活降级
├── log_status.rs        日志流提示文案唯一定义处（重连中 / 已恢复 / 已停止）
├── render.rs            CachedModel 差量同步（thread_local 缓存）+ 日志行 Append/Reset
├── ui_update.rs         DrainResult（按列表分别标记变化区域）+ 有上限 drain
├── ui_apply.rs          抽屉/列表灌入 + clear_log_panel / clear_log_status / status_toast
├── detail_fmt/
│   ├── mod.rs           详情格式化公共件（format_bytes / kv / kbox / head）
│   ├── container.rs     容器详情（概览 / 资源 / 时间 / 网络 / 配置 5 组）+ 环境变量行
│   ├── image.rs         镜像详情（概览 + 配置）
│   └── netvol.rs        网络 / 卷详情
├── ui_rows/
│   ├── mod.rs           行构建入口（容器台账 / 镜像 / 网络 / 卷 / Compose 侧栏树）
│   ├── containers.rs    台账行构建（筛选 / 排序 / 归一化比例 / compose 范围过滤 / scoped_counts）
│   ├── ledger.rs        概览带（4 计数 + CPU TOP4）+ 台账行入口
│   ├── compose_tree.rs  Compose 侧栏树节点构建（扁平可见列表）
│   ├── images.rs        镜像行 / 卡片
│   └── netvol.rs        网络 / 卷行 / 卡片
├── callbacks.rs         回调绑定中枢 + restore_config（含启动焦点引导）
├── callbacks_container.rs   容器启停 / 重启 / 删除 / inspect / 日志入口
├── callbacks_drawer.rs       抽屉 Tab 切换
├── callbacks_image.rs       镜像删除
├── callbacks_netvol.rs      网络 / 卷删除
├── callbacks_compose.rs     Compose 侧栏树回调（选中范围 / 展开收起；compose 状态的唯一写入方）
└── docker/
    ├── mod.rs           connect() + pub use 重导出
    ├── containers.rs    list / start / stop / restart / remove
    ├── images.rs        list / pull（含进度闭包）/ remove
    ├── logs.rs          follow_logs（Stream → tx.send(LogBatch)）
    ├── log_types.rs     日志流结果类型（LogStreamOutcome / LogStreamEnd）
    ├── container_detail.rs inspect_container → ContainerDetail
    ├── image_details.rs inspect_image → ImageDetail
    ├── stats.rs        fetch_stats + compute_cpu_delta（双采样 CPU%）
    ├── netvol.rs       list_networks / list_volumes
    └── system.rs       cleanup prune（四开关）
```

**代码规范：单文件正文（去头部与注释）≤ 300 行，超过必须按职责拆分。**

## 6. Docker 接入约定

- 连接：`Docker::connect_with_local_defaults()`，自动读 `DOCKER_HOST`，默认 `/var/run/docker.sock`
- 错误统一转 `Result<T, String>` 上抛，UI 层展示本地化文本
- 删除容器 `force=true`；删除镜像 `force=true`，被引用时 Docker 拒绝
- `inspect_container` → `ContainerDetail`，抽屉按「概览 / 资源 / 时间 / 网络 / 配置」5 组渲染
- `inspect_image` → `ImageDetail`（概览 + 配置两组）
- `follow_logs`：`.follow(true).tail(tail_lines)` 返回 Stream，**整批** `tx.send(Msg::LogBatch(epoch, lines))`（满 1024 行或距首行 60ms 投一批；逐行 send 在洪峰下会形成惊群）；默认 tail=200，Clear / 续流用 0
- 日志流结局由 `follow_runtime` 判定：正常结束 / 取消 / Idle（180s 无输出）/ 致命错误；重连按指数退避（1s→2s→4s→8s→10s），连续失败 8 次后转 30s 低频保活，**不静默放弃**
- 容器是否还活着一律由探针 `probe_container` 判定（Running / Stopped / Gone / Unreachable），每条流的存活标志独立
- stats：`docker.stats()` 返回 Stream，`.next().await` 取第一帧；双采样 CPU% 用 `compute_cpu_delta`，整轮打包成一条 `StatsBatch`
- 可重试调用统一 `docker::with_timeout`（10s）：列表 / stats / inspect / 卷占用；`refresh_inflight` 防止 3s 刷新叠加
- 清理：`cleanup(stopped, dangling, unused_net, unused_vol)` 四个开关与清理弹窗的四个复选框一一对应，可任意组合：`stopped→prune_containers` / `dangling→prune_images(dangling=true)` / `unused_net→prune_networks` / `unused_vol→prune_volumes`（不加 `all` 过滤器，Docker 默认只 prune 匿名卷，与弹窗回填的「匿名卷」计数同口径）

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
| `prune_volumes` | 参数是 `Option<impl Into<PruneVolumesOptions>>`（泛型） | `None` 无法推断类型；用 `PruneVolumesOptionsBuilder::new().build()` 得到具体值再传 `Some(options)`。**注意** builder 不实现 `Into`，不能直接传 builder 本身 |
| `Network` struct 字段 | 没有 `containers` 映射 | driver/scope/name/id 都是 `Option<String>` |
| `ContainerStatsResponse.networks` | `Option<HashMap<String, ContainerNetworkStats>>` | `rx_bytes/tx_bytes` 是 **u64**（不是 Option） |
| `docker.stats()` | 返回 Stream（不是 future） | `.next().await` 取第一帧 |
| 依赖 | `futures-util = "0.3"` | 提供 `StreamExt` / `join_all` |
