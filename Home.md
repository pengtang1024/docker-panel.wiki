# Docker Panel Wiki

**Docker Panel** 是一款极简 Docker Engine 桌面管理面板。
Rust 单二进制、Slint 原生 GUI、**纯软件渲染器**——零 GPU 依赖、零 Electron / Node 运行时。

- 仓库地址：[GitHub](https://github.com/pengtang1024/docker-panel) · [Gitee](https://gitee.com/pengtang1024/docker-panel)
- 许可证：自有代码 MIT（Slint 采用 Royalty-free 2.0 许可分支）
- 当前版本：**v0.7.14**（2026-11-15 发布）

## 界面预览

| 容器台账（内联 Compose 树） | 镜像表格列表 |
|:---:|:---:|
| ![容器台账](https://cdn.jsdelivr.net/gh/pengtang1024/docker-panel@develop/assets/screenshots/ledger-expanded.png) | ![镜像列表](https://cdn.jsdelivr.net/gh/pengtang1024/docker-panel@develop/assets/screenshots/images.png) |
| **右侧抽屉（详情 / 日志 / 环境）** | **清理弹窗** |
| ![右侧抽屉](https://cdn.jsdelivr.net/gh/pengtang1024/docker-panel@develop/assets/screenshots/drawer.png) | ![清理弹窗](https://cdn.jsdelivr.net/gh/pengtang1024/docker-panel@develop/assets/screenshots/cleanup.png) |

> 截图来自 Linux + Wayland + 深色主题，统一用 `agkit shot --app docker-panel` 抓取窗口（Wayland 下 scrot / gnome-screenshot / maim 全黑屏，UI 验收一律不走它们）。

## 它能做什么

### 统一列表布局（无侧栏）

- 四个视图（容器 / 镜像 / 网络 / 卷）**全部是列表**：没有左侧栏，没有卡片网格
- 容器视图是**密集台账**：概览带（总数 / 运行中 / 已停止 / 需关注 + CPU 占用 TOP4）→ 表头 → 30px 虚拟化台账行
- 台账列：状态点、容器名、CPU（微条 + %）、内存（微条 + 容量）、磁盘、镜像、端口、行内操作
- 列起点严格固定（表头与每一行逐列同 x 同宽）；CPU / 内存微条采用 **docker stats 口径**（CPU = 相对单核百分比 / 100，内存 = 用量 / 上限），分组带的条 = 组内成员条之和
- 表头可点击排序（容器名 / CPU / 内存 / 磁盘），排序菜单另支持按状态排序；窄窗自动隐去磁盘 / 端口列
- 「需关注」= 死亡 / 暂停 / 重启中 / 正在移除 / 异常退出（退出码 ≠ 0），行首琥珀色状态轨标记
- 镜像 / 网络 / 卷是**表格列表**（精简列 + 表头可点排序）
- 三个资源列表的排序**各自独立**（切视图回来保留）并持久化；`ResourceSort` 三视图独立排序打包成 int，Slint 侧由 `SortCodec` 解包
- 状态 chips / 排序菜单 / 多选按钮**只在容器视图出现**

### 台账内联 Compose 树

- Compose 层级直接长在台账内部：**项目带 → 服务带 → 容器行**（1~2 级，只有多容器服务才出现服务带）
- 点箭头或点分组名 = 展开 / 收起（分组是**分组不是筛选器**）：排序字段只决定**组内**顺序，组间按组名稳定排
- 没有 Compose 归属的容器**直接在顶层**（不另设「独立容器」分组）；计数口径 = **可见容器集合**
- 分组带通栏、显示该组的资源汇总（CPU / 内存 / 磁盘之和，与容器行同 x），收起时数字照旧
- 分组带带 3 个与容器行同构的按钮（主操作 / 日志 / 更多），动作作用于**组内全部成员**；日志 = 组内运行中容器的**分组合并日志**（行首 `[容器名]` 前缀，抽屉进入「只展示日志」模式）
- 收起状态持久化，启动自动恢复；新分组默认展开

### 右侧抽屉（详情 / 日志 / 环境）

- 点击容器台账行 → inspect 详情（概览 / 资源 / 时间 / 网络 / 配置）+ 实时日志流（虚拟化列表，滚动窗口 2000 行）+ 环境变量 Tab
- 点击镜像 / 网络 / 卷行 → 对应资源详情（单页，无 Tab）
- 详情行右侧有复制按钮；日志支持暂停跟随 / 复制 / 清空，并在面板内提示四态状态

### 操作与即时性（事件驱动）

- 台账行内按钮：启停（▶/⏹）、重启（⟳）、日志（📜）、更多（···）；容器多选 + 批量操作浮动栏；Shift+点击行可快速勾选
- 顶栏：拉取镜像 / 清理未使用资源 / 检查更新 / 设置 / 主题 / 手动刷新
- **列表即时性靠 Docker `/events` 事件订阅**（`event_watch::spawn` 常驻），不再有周期轮询；操作完成与搜索 / 筛选 / 排序变化都事件驱动 / 回调即时生效
- 全局快捷键：Ctrl+K 聚焦搜索、`/` 聚焦搜索、Ctrl+R 手动刷新、Ctrl+1~4 切换视图、Esc 关闭抽屉 / 弹窗 / 退出多选

### 自动更新（静态清单三级回退）

- 检查顺序：`releases/latest/download/version.json` → jsDelivr `@master/version.json` → `api.github.com/.../releases/latest`，任一级可解析即停，静默换级
- 清单**只当版本号广播**；资产 URL 由版本号派生；完整性**只认** Release 的 `checksums.txt`（SHA-256）；清单与 `checksums.txt` 冲突即 fail closed 拒绝安装
- 清单命中且确有新版本时，best-effort 再拉一次 API 补更新说明（失败不影响安装）
- 设置页三个开关（启动时检查 / 自动下载并安装 / 安装后自动重启）持久化，默认开启；安装成功后可 3s 倒计时自动重启
- 安装方式判定：dpkg 管理走 `pkexec dpkg -i`、裸二进制目录可写走原子替换、开发构建 / 非 Linux 只提示

### 单实例与数据过期可见化

- **单实例锁**：Unix socket 互斥 + raise IPC；第二个实例提示后以非 0 退出（不初始化 Slint / 不连 Docker），陈旧锁自动清理。`--version` / `-V` / `--help` 在拿锁之前处理
- 窗口前置只是**尽力而为**：GNOME Wayland 下合成器基本都会拒绝后台进程的激活请求，窗口不会自动到前台（需从面板坞 / 任务栏切换）
- **数据过期可见化**：stats 连续 3 轮（≈18s）/ `/system/df` 连续 2 轮（≈60s）拿不到样本时，顶栏连接状态旁显示琥珀色小圆点 + 文案，恢复后自动消失；只在跃迁时上报、不弹窗打断（`StaleTracker`）

### 工程化改进（v0.7.x）

- **AppState 按职责拆分**：`LogState`（日志面板 14 字段）/ `UpdateState`（更新状态）/ `follow_state`（跟随状态机）/ `log_sync`（窗口裁剪 + 行模型同步账）/ `config_io`（配置读写）各自独立
- **`DrainResult` 位掩码 + 声明宏单一声明源**：`UiFlag` 与三份判定清单由声明宏一次生成，新增标志只加一行
- **`ResourceSort` 三视图独立排序打包成 int**：低 3 位列下标 + 第 3 位降序标记，Slint 侧 `SortCodec` 解包（不支持 `%` / `&`）
- **Docker 客户端 OnceLock 单例**：`connect()` 进程级单例 + 廉价 clone 共享 hyper 连接池，禁止调用点自建
- **`StaleTracker`**：只在连续多轮无样本的边沿上报，不重复触发 UI 应用（详见 [架构设计](Architecture)）

### 主题、本地化与配置持久化

- 浅色 / 深色 / 跟随系统 三态主题；Material 3 组件（`ScrollView` / `ListView`）色板由项目令牌映射，跟随应用主题而非系统主题
- 中英双语，跟随系统 locale（zh* → zh_CN）；界面状态持久化到 `~/.config/docker-panel/config.json`
- 连接状态：顶栏 Docker 连接角标（● 已连接 / ○ 未连接）；底部栏 9 项资源概览（含镜像大小）+ 最近操作结果

## 当前限制

- 无 Docker Compose 导入 / 导出、无定时清理
- 镜像 / 网络 / 卷不支持多选批量；网络 / 卷当前没有行内删除入口
- 镜像行的 ▶（Run）按钮只回显提示，尚未接入真正的 `docker run`
- 断流窗口的日志会补回，但单次最多 2000 行且**仅 `json-file` 日志驱动**；日志窗口最多保留 2000 行
- 容器停止后不自动重连日志流，需要重新切到日志 Tab
- `DOCKER_HOST` 仅识别 `unix://` 路径，不支持 tcp / ssh 远程连接
- 自动更新仅支持 Linux deb / 裸二进制；开发构建与其它平台只提示新版本并打开下载页
- 更新包没有代码签名，只依赖 HTTPS + 同一 Release 的 `checksums.txt`（SHA-256）
- 自动安装 deb 需要桌面 polkit 授权代理；无 polkit 的环境只能手动下载 deb
- 单实例窗口前置为尽力而为（见上）

完整说明见 [常见问题](FAQ)。

## 快速开始

1. 按 [安装与构建](Install) 准备好 Docker 权限并装好 Docker Panel；
2. 启动后默认显示容器台账视图，Docker 连接成功自动加载；
3. 不熟悉交互的话，看一眼 [使用指南](Usage)。

## 文档导航

- [安装与构建](Install) —— deb 包、源码构建、Docker 权限、应用内自动更新
- [使用指南](Usage) —— 台账、内联 Compose 树、资源列表、右侧抽屉、弹窗、快捷键、设置
- [架构设计](Architecture) —— 事件驱动三线程模型、消息流、模块地图、自动更新清单
- [常见问题](FAQ) —— socket 权限、事件订阅、日志断流补齐、更新回退、构建报错等

## 版本演进

> 版本号格式与仓库 CHANGELOG / tag 一致（不带 `v` 前缀）。
> 0.4.3 之前（含 0.4.2 及更早）的版本因第三方许可文件与 Slint 署名缺失，Release 与 tag 已下架，历史记录保留但不再提供下载。

| 版本 | 关键变化（按 CHANGELOG 实际条目归纳） |
|------|----------|
| 0.2.0 | 从 egui **完全重写**为 Slint + 纯软件渲染器，定位收敛为极简日常管理 |
| 0.3.0 | UI 全面重构：三态主题、顶栏 + 筛选栏 + 底栏、右侧抽屉三 Tab、拉取 / 清理弹窗、i18n、日志流自愈与虚拟化 |
| 0.3.x | 日志自愈与行批投递、stats 整轮打包、模块拆分、Release 更新日志回填、Wayland app_id |
| 0.4.0 | **统一列表布局**：撤掉左侧 Compose 导航栏与卡片网格，四视图全部列表化；Compose 改为台账内联树；分组带显示资源汇总 |
| 0.4.1 | 首帧 CPU / 内存用 `precpu_stats` 兜底；底栏 CPU / 内存 / 磁盘汇总恢复；磁盘排序改用 `size_rw` |
| 0.4.2 | 微条改为 docker stats 绝对口径，分组带条长 = 成员条之和（父子关系自洽） |
| 0.4.3 / 0.4.4 | 许可证合规（DEP-5 / 第三方通知 / 许可证门禁）；下架 0.1.0–0.4.2 旧版 Release 与 tag |
| 0.5.0 | Compose 分组带组级操作（启动 / 重启 / 停止 / 删除整组）与分组合并日志 |
| 0.6.0 | **应用内自动更新**：Releases 检查 / 下载 / SHA-256 校验 / deb 与裸二进制安装 / 重启；HTTP 走系统 `curl`，不引入 TLS crate |
| 0.6.1 | deb 桌面入口 `Exec` 改绝对路径，规避 GNOME Shell 缓存刷新不可靠 |
| 0.6.2 | 修「立即重启」失败（剥 `/proc/self/exe` 的 `(deleted)` 后缀）；主按钮 hover 撞色；更新说明长链接排版 |
| 0.6.3 | 新增 `update::markdown`：Release 说明 Markdown/HTML → 纯文本 |
| 0.6.4 | 修更新说明首字符被 Material ScrollView 裁半截 |
| 0.7.0 | **设置页**（外观三选 + 自动更新三开关）；**安装后自动重启**（默认开，3s 倒计时） |
| 0.7.1 | 共享 Docker 客户端（`OnceLock` 单例 + clone 复用连接池）；`stats_prev` 随容器删除回收；StatsBatch 应用 O(批量+容器数) |
| 0.7.2 | 底栏新增「镜像大小」（全部镜像占用之和）；磁盘列口径 tooltip |
| 0.7.3 | 修 compose 下单容器「删除」失效（误路由到卷删除）；台账行 hover 高亮闪烁 |
| 0.7.4 / 0.7.5 / 0.7.6 | 菜单 / 全站 hover 着色层统一到 M3 state layer（`Theme.ink`）；菜单开启时行高亮保持 |
| 0.7.7 | 修列表最后几行「···」菜单被窗口裁掉（几何收敛 + 上方翻转） |
| 0.7.8 | 工具链固定（MSRV 1.99 / `rust-toolchain.toml` / CI 1.99.1）；底栏显示真实 Docker 版本；**日志断流窗口内的行不再丢失** |
| 0.7.9 | 日志面板刷新节流放宽 250ms、日志行固定 20px；**日志洪峰按积压抽样**；修首屏被磁盘采样白占 UI 窗口 |
| 0.7.10 | 命令行参数 `--version` / `-V` / `--help`（纯函数解析，拿锁之前处理） |
| 0.7.11 | **单实例保障**（Unix socket 互斥 + raise IPC + 陈旧锁自愈） |
| 0.7.12 | **数据过期可见化**；`DrainResult` 位掩码 + 声明宏单一声明源；dockerd 后起 / 重启后列表自愈（连接建立即补一次全量刷新）；网络 / 卷失败不再静默 |
| 0.7.13 | **更新发现改静态清单三级回退**（清单只广播版本号、完整性只认 `checksums.txt`、冲突 fail closed）；修打开详情抽屉后磁盘列整列消失 |
| 0.7.14 | jsDelivr 第二级备源真正可用（发布流水线把 `version.json` 提交到 `master`）；文档与注释统一「事件驱动刷新」口径；README 平台范围收敛为 Linux；Wiki 同步规范扩为 GitHub + Gitee 双站点镜像 |

## 从 v0.1.x 回归 / 移除的功能

v0.1.x egui 版的部分功能在 v0.2.0 重写时移除，其后部分已回归：

| 功能 | 状态 |
|------|------|
| Compose 项目分组 | ✅ 已回归（v0.4.0 起是台账内联树，不再是左侧栏范围筛选） |
| 多选批量操作 | ✅ 已回归（容器台账勾选框 / Shift+点击 + 批量栏） |
| 右键菜单 | ✅ 已回归（改为行尾「···」按钮菜单） |
| 资源实时指标 | ✅ 已回归（台账 CPU% / 内存 / 磁盘列 + 微条，非折线图） |
| 折线图 | ❌ 未回归 |
| 列宽拖拽、自定义显示列 | ❌ 未回归（台账列宽固定，表头可点击排序） |
| 双击日志窗口、独立日志窗口 | ❌ 未回归（改为右侧抽屉内嵌） |
