# Docker Panel Wiki

**Docker Panel** 是一款极简 Docker Engine 桌面管理面板：Rust 单二进制、Slint 原生 GUI、**纯软件渲染器**——零 GPU 依赖、零 Electron / Node 运行时，不常驻后台、不注册系统服务、不上传数据。

- 仓库：[GitHub](https://github.com/pengtang1024/docker-panel) · [Gitee](https://gitee.com/pengtang1024/docker-panel)
- Wiki 入口：[GitHub Wiki](https://github.com/pengtang1024/docker-panel/wiki) · [Gitee Wiki](https://gitee.com/pengtang1024/docker-panel/wikis)
- 许可证：自有代码 MIT（Slint 采用 Royalty-free 2.0 许可分支）
- 当前版本：**v0.7.14**（2026-11-15）；两站 Wiki 同一份内容，与仓库 develop 分支同步

## 界面预览

| 容器台账（内联 Compose 树） | 镜像表格列表 |
|:---:|:---:|
| ![容器台账](https://cdn.jsdelivr.net/gh/pengtang1024/docker-panel@develop/assets/screenshots/ledger-expanded.png) | ![镜像列表](https://cdn.jsdelivr.net/gh/pengtang1024/docker-panel@develop/assets/screenshots/images.png) |
| **右侧抽屉（详情 / 日志 / 环境）** | **清理弹窗** |
| ![右侧抽屉](https://cdn.jsdelivr.net/gh/pengtang1024/docker-panel@develop/assets/screenshots/drawer.png) | ![清理弹窗](https://cdn.jsdelivr.net/gh/pengtang1024/docker-panel@develop/assets/screenshots/cleanup.png) |

> 图片统一走 jsDelivr GH CDN，Wiki 仓库不放二进制；截图为 Linux + Wayland + 深色主题，由 `agkit shot --app docker-panel` 按 xdg app_id 定位窗口抓取。**图片未加载时的文字兜底**：左上为容器台账（概览带 4 计数 + CPU TOP4 → 表头 → 30px 密集行 + 内联 Compose 分组带）、右上为镜像表格列表、左下为右侧抽屉的详情 / 日志 / 环境 Tab、右下为 Cleanup 四选项弹窗；仅凭文字即可定位要找的界面。

## 它能做什么

| 能力 | 要点 |
|------|------|
| 统一列表布局 | 容器 / 镜像 / 网络 / 卷四视图全是列表，无侧栏、无卡片网格；容器走密集台账（概览带 4 计数 + CPU TOP4 → 表头 → 30px 虚拟化行），其余三个是精简表格列表 |
| 列与统计口径 | 列起点表头与行逐列对齐；CPU / 内存微条采用 **docker stats 绝对口径**（CPU = 相对单核百分比 / 100，内存 = 用量 / 上限），分组带的条 = 组内成员条之和；表头可点排序，窄窗自动隐磁盘 / 端口列 |
| 台账内联 Compose 树 | 项目带 → 服务带 → 容器行（1~2 级）；分组是分组不是筛选器，排序只决定组内顺序；无 Compose 归属的容器直接排顶层；分组带通栏显示组内 CPU / 内存 / 磁盘之和，收起时数字照旧 |
| 组级操作 | 分组带 3 个按钮与容器行同构，动作作用于组内全部成员（启动 / 重启全组、分组合并日志、停止 / 删除全部）；合并日志行首带 `[容器名]` 前缀 |
| 右侧抽屉 | 容器：详情（inspect 五组）/ 实时日志（滚动窗口 2000 行、四态提示）/ 环境变量；镜像 / 网络 / 卷：单页详情；详情行可复制 |
| 操作与即时性 | 行内启停 / 重启 / 日志 / 更多，容器多选 + 批量栏、Shift+点击勾选；列表即时性**只靠 Docker `/events` 事件订阅**（黑名单过滤 + 400ms 合并 + 断流退避重连 + 连接建立补一次全量刷新），无定时兜底轮询 |
| 自动更新 | 静态清单三级回退（`version.json` → jsDelivr `@master` → `api.github.com`）；清单只当版本号广播，资产 URL 由版本号派生，完整性只认同 Release 的 `checksums.txt`（SHA-256），冲突即拒绝安装 |
| 单实例与过期可见化 | Unix socket 互斥 + 陈旧锁自愈，第二个实例非零退出；stats 连续 3 轮（≈18s）/ 磁盘连续 2 轮（≈60s）无样本才在顶栏亮琥珀色小圆点，只在跃迁时上报、不弹窗 |
| 主题 / 语言 / 配置 | 浅色 / 深色 / 跟随系统三态主题，Material 3 色板跟随应用主题；中英双语跟随系统 locale（zh* → zh_CN）；界面状态持久化到 `$XDG_CONFIG_HOME/docker-panel/config.json`（15 个字段） |

**工程化改进（v0.7.x）**：把状态、消息聚合与行构建按职责拆到独立模块，统一单文件 ≤ 300 行、Slint 子文件不互相 import；用声明宏与位掩码收敛重复判定、用单例共享 Docker 连接池。内部术语（AppState 拆分、`DrainResult` 位掩码、`SortCodec`、`StaleTracker`）不在此展开，详见 [架构设计](Architecture)。

**从 v0.1.x 回归 / 移除**：egui 版功能在 v0.2.0 重写时移除，Compose 分组、多选批量、行尾菜单、实时指标均已回归（形态分别改为台账内联树 / 勾选框 /「···」按钮 / 微条）；折线图、列宽拖拽、独立日志窗口未回归。逐版本对照见下方「版本演进」表与 [架构设计](Architecture)。

## 当前限制

- 无 Docker Compose 导入 / 导出、无定时清理；镜像 / 网络 / 卷不支持多选批量，网络 / 卷无行内删除入口
- 镜像行的 ▶（Run）按钮只回显提示，尚未接入真正的 `docker run`
- 断流窗口日志会补回，但仅 `json-file` 驱动生效且单次最多 2000 行；日志窗口最多保留 2000 行（超出分块裁剪保留 1000）
- 容器停止后不自动重连日志流；`DOCKER_HOST` 仅识别 `unix://` 路径，不支持 tcp / ssh 远程连接
- 自动更新仅 Linux 的 deb / 裸二进制；更新包无代码签名（只有 HTTPS + `checksums.txt`）；deb 自动安装需要桌面 polkit 授权代理
- 单实例窗口前置为尽力而为（GNOME Wayland 下通常不会自动到前台）

完整说明见 [常见问题](FAQ)。

## 快速开始

1. 确认 Docker 已在运行、当前用户能访问 `/var/run/docker.sock`（`docker ps` 不需要 sudo）→ [安装与构建](Install) §1
2. 到 [GitHub Releases](https://github.com/pengtang1024/docker-panel/releases) 或 [Gitee Releases](https://gitee.com/pengtang1024/docker-panel/releases) 下载 `docker-panel_<版本>_amd64.deb` 与同目录的 `checksums.txt` → [安装与构建](Install) §2
3. 校验完整性：`sha256sum -c checksums.txt`，两条都回 `OK` 再安装 → [安装与构建](Install) §2
4. 安装：`sudo dpkg -i docker-panel_<版本>_amd64.deb` → [安装与构建](Install) §2
5. 从应用菜单启动 **Docker Panel**，默认进入容器台账；交互与快捷键见 [使用指南](Usage)
6. 顶栏若显示 **○ 未连接**：`sudo usermod -aG docker $USER` 后**重新登录**，再验证 `docker ps` 是否免 sudo → [安装与构建](Install) §2 / [常见问题](FAQ)

## 文档导航

Wiki 六页（标准 Markdown 相对链接，两站通用）：[首页](Home) · [安装与构建](Install) · [使用指南](Usage) · [架构设计](Architecture) · [常见问题](FAQ) · [侧栏](_Sidebar)。

主仓文档（每份都给 GitHub + Gitee 的 develop 分支 blob 地址）：

| 文档 | GitHub | Gitee | 内容 |
|------|--------|-------|------|
| CONTRIBUTING.md | [GitHub](https://github.com/pengtang1024/docker-panel/blob/develop/CONTRIBUTING.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/CONTRIBUTING.md) | 贡献流程、构建与 UI 截图验收 |
| SECURITY.md | [GitHub](https://github.com/pengtang1024/docker-panel/blob/develop/SECURITY.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/SECURITY.md) | 漏洞报告与披露渠道 |
| SUPPORT.md | [GitHub](https://github.com/pengtang1024/docker-panel/blob/develop/SUPPORT.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/SUPPORT.md) | 求助渠道与提问模板 |
| CODE_OF_CONDUCT.md | [GitHub](https://github.com/pengtang1024/docker-panel/blob/develop/CODE_OF_CONDUCT.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/CODE_OF_CONDUCT.md) | 行为准则与执行分级 |
| docs/configuration.md | [GitHub](https://github.com/pengtang1024/docker-panel/blob/develop/docs/configuration.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/docs/configuration.md) | config.json 15 个字段全表、默认值、取值范围、示例 JSON、删除即重置 |
| docs/troubleshooting.md | [GitHub](https://github.com/pengtang1024/docker-panel/blob/develop/docs/troubleshooting.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/docs/troubleshooting.md) | 按症状查的排障清单 |
| docs/translations.md | [GitHub](https://github.com/pengtang1024/docker-panel/blob/develop/docs/translations.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/docs/translations.md) | gettext 翻译流程与贡献方式 |
| docs/architecture.md | [GitHub](https://github.com/pengtang1024/docker-panel/blob/develop/docs/architecture.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/docs/architecture.md) | 架构总纲与模块地图 |
| CHANGELOG.md | [GitHub](https://github.com/pengtang1024/docker-panel/blob/develop/CHANGELOG.md) | [Gitee](https://gitee.com/pengtang1024/docker-panel/blob/develop/CHANGELOG.md) | 版本变更记录 |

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
