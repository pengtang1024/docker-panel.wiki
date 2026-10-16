# 架构设计

本文介绍 Docker Panel v0.2.0 的 Slint 三线程架构、模块分层、消息流与
关键设计决策。仓库中的同名文档位于 `docs/architecture.md`，内容保持同步。

## 1. 技术栈（精确版本）

| 组件 | 精确版本 | Feature / 备注 |
|------|----------|----------------|
| Rust | stable | edition 2021 |
| Slint | **1.14** | `backend-winit` + `renderer-software` + `software-renderer-systemfonts` + `compat-1-2` + `std` |
| slint-build | **1.14** | build-dependency |
| bollard | **0.21** | Docker Engine API 纯 async 客户端 |
| tokio | **1.x** | `rt-multi-thread` + `macros` + `time` + `sync` + `rt`（default-features=false） |
| futures | **0.3** | — |
| futures-util | **0.3** | 提供 `StreamExt`（`.next().await`） |
| 渲染 | — | 纯软件渲染器，**无 Vulkan/GL/WGPU 依赖**，deb 包不依赖 libgl1 |
| 构建优化 | — | `opt-level="z"` + LTO + `codegen-units=1` + `panic="abort"` + strip（发布 profile） |

### 版本关键 API 限制

写代码时必须按下方版本的 API 行为写，禁止假设新版有的功能：

**Slint 1.14 特有限制**（已按这个版本设计 UI，升级后需重新核对）：

| 限制 | 实际行为 | 绕过方式 |
|------|----------|----------|
| TabWidget 没有 `current-tab` property | 无法编程式切 Tab | 改成条件渲染 `if root.show_logs { LogPanel { ... } }` |
| ListView delegate 没有内置 MouseArea | 点 delegate 空白区不触发点击 | delegate 声明 `callback xxx(string);` + app.slint 注入实现 |
| TabWidget 子组件不继承 parent 尺寸 | Tab 容器不传 width/height | 实例化处**硬设** `width: 320px; height: 600px;` |
| `software-renderer-systemfonts` 不打包字体 | 只从系统读字形 | 依赖系统装了 Noto CJK / 文泉驿 等 |
| `invoke_from_event_loop` 主线程安全 | 闭包里**绝不**碰 `Mutex<AppState>` | 只读闭包外 clone 的参数 |

**tokio 1.x 版本关键规则**：

| 规则 | 原因 |
|------|------|
| Runtime 必须是 `rt-multi-thread` | `current_thread` 单线程下后台 Docker 任务可能无法调度 |
| spawn 前必须 clone handle：`let h = rt.handle().clone(); h.spawn(...)` | 闭包里不能持有 `&Runtime` 引用 |
| `mpsc::Receiver<Msg>` 由 consumer 独占，**不进 Mutex** | 阻塞 `recv()` 时不能持锁，否则主线程 Timer / UI 回调全卡死 |

> 更多完整限制清单见仓库内 `AGENTS.md` 的「版本特有 API 限制」小节。

## 2. 线程模型（三线程架构）

```
主线程 (ui.run() 阻塞)          consumer 线程                  tokio runtime (多线程)
┌──────────────────────┐       ┌────────────────────────┐       ┌───────────────────┐
│ Slint Timer 3s ──lock─▶│ recv() 阻塞（锁外）           │       │ spawn 异步任务      │
│ 手动刷新 ───────lock─▶│ drain_messages            │       │ bollard API 调用    │
│ UI 回调 ────────lock─▶│ build_container_rows      │◀──────│ follow_logs 流      │
│                        │ build_image_rows          │       │ inspect_container   │
│                        │ build_detail_data          │       │                     │
│                        │ build_log_lines            │       │                     │
│                        │ drop state ────────────────lock release
│                        │ invoke_from_event_loop     │       │                     │
│                        │   apply_lists / apply_detail       │                     │
│                        │   set_log_lines / set_...  │       │                     │
└──────────────────────┘       └────────────────────────┘       └───────────────────┘
     Mutex<AppState>                 mpsc::Receiver<Msg>          spawn(async { ... })
                                     （consumer 独占，不进 Mutex）
```

### Receiver 不进 Mutex —— 死锁唯一保证

`mpsc::Receiver<Msg>` 由 consumer 线程**独占所有权**，**不**放在 `AppState` 里。
这样 `rx.recv()` 永远不会阻塞主线程拿 state 锁。
如果 Receiver 放进 Mutex，consumer 阻塞 `recv()` 时持有锁 → 主线程任何
`state.lock()`（Timer 回调、UI 回调）全卡死。

### pump_and_apply 两阶段铁律

Phase 1 — **锁内**（微秒级，只做内存操作）：

```rust
let Ok(mut s) = state.lock() else { return };
s.drain_messages(rx, first);           // 逐条 handle_one 更新状态
let cm = build_container_rows(&s);     // 纯读取构造行数据
let im = build_image_rows(&s);
let detail = s.build_detail_data();    // 17 字段 SharedString 元组
let lm: Vec<LogLineRow> = s.logs.iter().map(...).collect();
drop(s);  // ⚠️ 必须在 invoke_from_event_loop 之前释放锁
```

Phase 2 — **锁外**：

```rust
invoke_from_event_loop(move || {
    let Some(ui) = ui_w.upgrade() else { return };
    ui_apply::apply_lists(&ui, cm, im, lm);       // 三个 ModelRc 一次性 set
    ui_apply::apply_detail(&ui, &detail);          // None 时无操作
    ui.set_container_count(...);
    ui.set_docker_ok(...);
    // ... status_text / pull_open / pull_busy ...
}).ok();
```

闭包里**绝不碰 state**。

## 3. 消息流（Msg 变体一览）

| 变体 | 触发源 | UI 行为 |
|------|--------|---------|
| `Containers(Result<Vec>)` | Timer 刷新 / 手动刷新 | 替换容器列表 + 剪除失效选择 |
| `Images(Result<Vec>)` | Timer 刷新 / 手动刷新 | 替换镜像列表 + 剪除失效选择 |
| `PullProgress(String)` | pull_image 进度闭包 | 状态文本更新 |
| `PullDone(Result)` | pull_image 结束 | 关弹窗 + 刷新镜像列表 |
| `ActionDone(desc, Result)` | 启停重启删除操作 | 状态文本展示 |
| `CleanupDone(Result)` | cleanup prune 完成 | 状态文本展示 |
| `ContainerDetail(Result<ContainerDetail>)` | inspect_container | 替换 `AppState.detail`，灌入 DetailPanel |
| `LogLine(String)` | follow_logs Stream | 推入 `AppState.logs`（环形缓冲 cap=500） |

**统一套路**：所有 Docker 结果都走 `tx.send(Msg)`——不直接碰 Slint Model，
统一由 consumer pump 更新。锁内**绝不**做耗时操作（await / invoke_from_event_loop）。

## 4. Slint UI 模块

8 个 `.slint` 文件，app.slint 是唯一组装入口，子文件间**不互相 import**。

```
                               app.slint（组装层 + 布局）
                          ╱ ╲   ╱ ╲   ╱ ╲   ╱ ╲   ╱ ╲
                         ╱   ╲ ╱   ╲ ╱   ╲ ╱   ╲ ╱   ╲
            models.slint  delegates.slint  headers.slint  panes.slint  dialogs.slint
            (数据桥)       (行视图+cb注入)  (表头列宽对齐)   (横向strip)   (弹窗)
                 │              │              │
                 └──────┬───────┴──────────────┘
                        ▼
              右侧 TabWidget
           ┌──────────┴──────────┐
           ▼                     ▼
     detail-panel.slint    log-panel.slint
     (17 字段 in-out)       (ListView 滚动)
```

**delegates 不 import AppActions global**——只声明 `callback` 属性，由 app.slint 的
ListView 循环注入实现，绕开跨文件 global 兼容性坑。

**TabWidget 内容必须显式 width/height**——Slint Tab 容器不传 parent 尺寸。

## 5. Rust 模块

```
src/
├── main.rs              桥接中枢：consumer 线程 + 定时刷新 + pump_and_apply
├── slint_gen.rs         slint::include_modules!() 集中入口（仅 7 行）
├── models.rs            Msg / ContainerInfo / ImageInfo / ContainerDetail
├── ui_state.rs          AppState + drain_messages + handle_one + build_detail_data
├── ui_update.rs         derive_update(Msg → UiUpdate) + UiUpdate 结构体
├── ui_apply.rs          apply_detail / apply_lists — 把 set_d_xxx 和 set_xxx 抽离
├── callbacks.rs         顶栏按钮 + PullDialog + CleanupDialog 回调绑定
├── callbacks_container.rs   AppActions container_* 回调（toggle/restart/remove/logs）
├── callbacks_image.rs       AppActions image_remove 回调
└── docker/
    ├── mod.rs           connect() + pub use 重导出
    ├── containers.rs    list / start / stop / restart / remove
    ├── images.rs        list / pull（含进度闭包）/ remove
    ├── logs.rs          inspect_container + follow_logs（Stream → tx.send）
    └── system.rs        cleanup prune
```

**代码规范：所有文件 ≤ 300 行。**

## 6. Docker 接入约定

- 连接：`Docker::connect_with_local_defaults()`，自动读 `DOCKER_HOST`，默认 `/var/run/docker.sock`
- 错误统一转中文 `String` 上抛，UI 层展示
- 删除容器 `force=true`；删除镜像 `force=true`，被引用时 Docker 拒绝
- `inspect_container` → `ContainerDetail`，17 个字段
- `follow_logs`：`.follow(true).tail("200")` 返回 Stream，逐行 `tx.send(Msg::LogLine(line))`
- 清理：stopped → `prune_containers` / dangling → `prune_images(true)` / unused → `prune_images(-a)`

### bollard 0.21 易踩坑速查

| 项目 | 实际类型 | 备注 |
|------|----------|------|
| `LogOutput` | `LogOutput::StdOut { message: Bytes }` | struct 变体，不是 tuple |
| `ContainerStateStatusEnum` | 没有 Default | 需手动 `.to_string()` |
| `NetworkSettings.ports` | `Option<HashMap<..., Option<Vec<PortBinding>>>>` | 双层 Option |
| `PortBinding.host_port` | `Option<String>` | 不是 u16 |
| `LogsOptionsBuilder.tail` | 收 `&str` | 不是 `String` |
