# 常见问题

> **一句话**：安装能跑起来之后遇到的「怎么不工作」先翻这页——每条第一句就是结论，照着做即可。

**相关页面**：[安装与构建](Install) · [使用指南](Usage) · [架构设计](Architecture) · [首页](Home)

> [!TIP]
> 不知道从哪条看起，先查下面的「症状速查」表；每条答案的第一句就是结论，细节在结论之后。

## 1. 症状速查

| 症状 | 先看这里 |
|------|----------|
| 顶栏 ○ 未连接 / `permission denied … docker.sock` | §2：把当前用户加入 `docker` 组 |
| 顶栏 ○ 未连接，但 `docker ps` 正常 | §2：确认服务与 `DOCKER_HOST` 路径 |
| 列表长时间不更新 | §3：`/events` 断流会自行重连并补刷 |
| 顶栏出现琥珀色小圆点 | §3：采样过期提示，不弹窗、不打断 |
| 自动更新检查失败 | §4：三级回退与静默策略 |
| 更新提示「清单与校验文件不一致」 | §4：fail closed 拒绝安装，属预期 |
| 第二个实例没有到前台 | §5：Wayland 下只是尽力而为 |
| 日志断流后发现中间少一段 | §6：`json-file` 驱动才补齐，单次上限 2000 行 |
| 中文显示成方块 / 豆腐块 | §7：装系统 CJK 字体 |
| 截图全黑 | §7：走 `agkit shot` |
| 折叠分组后数字变小 | §8：计数口径是可见容器集合 |
| CPU / 内存微条很短 | §8：docker stats 绝对口径 |
| 镜像行 ▶ 没反应 / 网络卷删不掉 | §8：只读能力边界 |
| `image is being used` 删不掉镜像 | §9：先删引用它的容器 |
| 编译找不到 slint / bollard / fontconfig | §10：依赖与版本 |

## 2. 连接与权限

### 启动后顶栏 ○ 未连接，提示 permission denied … docker.sock

当前用户没有 Docker socket 的访问权限。把用户加入 `docker` 组并**重新登录**（或重启）：

```bash
sudo usermod -aG docker $USER
# 注销重新登录
docker ps   # 不再需要 sudo 即生效
```

临时方案：`sudo ./docker-panel`（不推荐长期使用）。

### 如何连接远程 / 非默认位置的 Docker？

只支持本机 `unix://` socket——`tcp://`、`http://`、`ssh://` 不会被读取（设置后仍连本机 `/var/run/docker.sock`）。Docker 客户端是 `OnceLock` 单例 + clone 共享连接池；自定义本机 socket 或先用 SSH 转发远端 socket 再指向它：

```bash
DOCKER_HOST=unix:///run/user/1000/docker.sock ./docker-panel
ssh -NL /tmp/docker-remote.sock:/var/run/docker.sock user@host
DOCKER_HOST=unix:///tmp/docker-remote.sock ./docker-panel
```

### Docker 连接状态一直是 ○ 怎么办？

按「服务在跑 → 命令行能连 → 路径存在 → 事件订阅在补」四步排查：

1. `systemctl status docker` 确认服务在跑；2. `docker ps` 命令行验证；3. 用了 `DOCKER_HOST` 时确认是 `unix://` 路径且文件存在；
4. 列表靠 Docker `/events` 事件订阅驱动：dockerd 后起 / 中途重启时，`event_watch` 在连接建立那一刻自动补一次全量刷新，状态角标自动变 ●。

## 3. 列表刷新与实时数据

### 列表会因为没有周期轮询而不更新吗？

不会，而且是刻意的。列表即时性的唯一来源是 `event_watch::spawn` 常驻订阅 Docker `/events`（只筛 container / image / network / volume）：

- 噪声走**黑名单**（只忽略 `health_status` / `exec_*` / `attach` / `detach`），未知动作宁可多刷一次也不漏刷
- 400ms 合并窗口让批量启停只刷一轮；`refresh()` 带 in-flight 去重
- **断流会自行恢复**：按 1s→2s→4s→8s→16s→30s 退避重连、永不放弃，且**连接建立即补一次全量刷新**（首次连接成功 / 断流后重连成功 / 连续失败后成功三条路径各一次），补齐断流窗口内丢失的事件
- 操作完成（启停 / 拉取 / 删除…）也由 `/events` 统一刷一轮，立即生效；只有 prune 保留一次兜底刷新

### 为什么不做定时兜底轮询？

因为它只会掩盖根因，还白烧 CPU。曾有 3s 轮询，每分钟白烧 dockerd **≈3.3s CPU**，而且它只会把「`/events` 漏刷 / 过滤写错 / 代理不支持长连接」这类**真 bug** 藏成「最多慢 N 秒」。现在断流直接 `eprintln!("[events] stream error")` 现形，空闲时零请求（实测空闲稳态 CPU 240s 仅 0.12%）。

### 列表刷新太慢，能调快吗？

没有周期可等——四类列表由 `/events` 事件即时刷新，stats 每 6s、卷 / 容器磁盘占用每 30s 一轮。发现列表真的不更新时，按事件订阅方向排查（服务是否在跑、`/events` 是否断流），而不是等周期；手动刷新随时可用 Ctrl+R / 顶栏刷新按钮。

### 顶栏琥珀色小圆点是什么？

它是采样过期提示，不是故障弹窗。stats（6s）与 `/system/df`（30s）采样失败是常态，`StaleTracker` 只在**连续 N 轮无样本**后跃迁：stats 连续 3 轮（≈18s）、磁盘连续 2 轮（≈60s），恢复一轮即清零；只在跃迁时上报一次，顶栏小圆点 +「实时数据可能已过期」/「磁盘数据可能已过期」/「实时与磁盘数据可能已过期」，**不弹窗、不打断操作**，恢复后自动消失。

## 4. 自动更新

### 更新的三级回退怎么工作？

任一级「可解析且结构合法」即停，静默换级：

| 级 | 来源 | 说明 |
|----|------|------|
| 1 | `releases/latest/download/version.json` | 发布即生效、零 API 配额 |
| 2 | `cdn.jsdelivr.net/gh/pengtang1024/docker-panel@master/version.json` | 发布流水线在 Release 成功后提交到 `master`；最长 12h 陈旧 |
| 3 | `api.github.com/repos/pengtang1024/docker-panel/releases/latest` | 现役兜底，信息最全，60/h 未认证配额（同出口 IP 共享） |

只有「请求失败 / 404 / JSON 非法 / `schema` 不认识 / `channel ≠ stable` / `version_code` 与 `version` 不符」才进下一级。清单命中且确有新版本时额外 best-effort 拉一次 API 补更新说明（失败不影响安装）。

### 自动更新检查失败怎么办？

自动检查静默（`eprintln` 留痕），手动检查会在更新弹窗显示错误文案。三级全失败时才走到这一步；前两级不吃 API 配额，所以共享出口 IP 把 60/h 配额用尽（`403 remaining 0`）时主路径仍可用。

### 更新包无代码签名，安全吗？

**现状只有 HTTPS + 同一 Release 的 `checksums.txt`（SHA-256），没有代码签名**，上游 Release 被篡改无法防御。清单本身也不能当信任根，因此按三条收紧：①清单**只当版本号广播**（`version` 只用于比较，**资产 URL 由版本号派生** `releases/download/{version}/{name}`，刻意不提供 `download_url`，篡改也改不掉下载地址）；②完整性**只认** Release 的 `checksums.txt`（`src/update/install.rs` 期望值仍只来自它）；③清单里的 `name` / `size` / `sha256` 只做一致性断言。CI 顺序保证同源：先生成 `checksums.txt`，`version.json` 的 `sha256` 从它抽取，再随资产上传，最后才提交 `master` 供 jsDelivr 读。

### 清单与 checksums.txt 冲突会怎样？

**fail closed：拒绝安装**。两者 `sha256` 不一致、或清单未声明该资产时，安装阶段直接报校验失败并提示「更新清单与校验文件不一致，已拒绝安装」，不会继续下载 / 安装 / 重启。这是唯一的安全边界——不能让 CDN 上的清单绕过 Release 的校验文件；自动检查路径不受影响（只提示有新版本）。

### 设置页三个开关分别控制什么？

三个开关默认开启并持久化到 `config.json`，可在设置页（顶栏齿轮）或更新弹窗逐项关闭：**启动时检查**（启动 10s 后检查一次，之后每 6h 醒来判断是否满 24h 节流）、**自动下载并安装**（下载 + SHA-256 校验 + 安装）、**安装后自动重启**（成功后 3s 倒计时提示，随后自动重启到新版本，整个过程约 5 秒）。

### 开发构建点「立即更新」会怎样？

只展示原因和「打开下载页」，不会半途安装。安装方式判定：dpkg 管理（`dpkg-query` 命中）走 `pkexec dpkg -i`（需桌面 polkit 授权代理）、裸二进制在安装目录可写时走原子替换；开发构建 / 非 Linux / 无匹配资产 / 目录不可写 / 无 polkit 都归入「只提示」这一路。

## 5. 单实例

### 第二个实例为什么不会自动置顶？

窗口前置只是尽力而为，是否真正置顶由 compositor / WM 决定，GNOME Wayland 下拿不到激活 token。同一用户只允许一个 GUI 实例：互斥对象是 `$XDG_RUNTIME_DIR/docker-panel-<user>.sock`，第二个实例提示 `already running` 后以非 0 退出（不初始化 Slint、不连 Docker），并通过同一 socket 给已有实例发一次前置请求（`show()` + `set_minimized(false)` + `request_redraw()`）。

GNOME Wayland 下 token 由焦点客户端创建并转交，终端启动的第二个进程拿不到 `XDG_ACTIVATION_TOKEN`；winit 的 `focus_window()` 在 Wayland 是空函数、`set_minimized()` 被忽略，`request_user_attention` 与 GTK `present()` 实测均无效，桌面文件无 `DBusActivatable`。因此**窗口不会自动到前台**，需从面板坞 / 任务栏切换。`--version` / `-V` / `--help` 在拿锁之前处理；SIGKILL / `panic=abort` 留下的陈旧 socket 下次启动自动清理。

## 6. 日志

### 日志洪峰抽样是什么意思？

抽样只影响显示，不丢游标。日志通道是无界队列，UI 侧跟不上时积压会无限涨（RSS 与显示延迟双失控）。生产者每批投递 `+n`、consumer 应用后 `-n`（`AppState.log_backlog`），积压超过 `LOG_BACKLOG_HIGH`（2 万行）时按 `积压 / 阈值` 步长**反馈式**抽样投递 UI，封顶 1/64。工具条提示「日志洪峰：已按比例抽样显示，省略 N 行」并每 2s 刷新一次，退出抽样发空串清除（**仅单流**，多流共享 epoch 会互相覆盖）。抽样**只影响显示**——时间戳游标在抽样判定之前更新，仍指向本流最后一行，断流补读不会退回去重放；回放段本就有 2000 行上界，不抽样。实测本机 7.6 万 / 127 万行/s 下积压均未触及阈值，该阀仅作安全阀，不是 CPU 优化点。

### 断流期间的日志会补回来吗？

会（`json-file` 驱动）。跟随流一律带 `timestamps` 建立游标；断裂（`Eof` / `Error` / `Idle`）后重连带 `since(游标秒)` + 纳秒级 `ts > cursor` 过滤，Docker 按秒级 `since` 重放、客户端过滤重叠段 → 补回且**不重复**。边界：**单次回放上限 2000 行**（与日志窗口上限对齐）；**仅 `json-file` 驱动生效**（journald / none / 探测失败仍按 `tail=0` 旧行为，窗口内不补回）；**首次建流与 Clear 永不带 `since`**（不会历史复活）；时钟回拨安全阀（连续 2 次重连全被过滤且 `attempt ≥ 2` 时丢弃游标退回 `tail=0`）；分组合并日志的 N 条流**每流独立游标**，互不覆盖。

### 日志面板的四态状态提示分别是什么？

四条文案，只有「已恢复连接」必须先出现过「正在重连」：

| 提示 | 触发时机 |
|------|----------|
| 「日志流中断，正在重连…」 | 首次进入可恢复重连（每条流只提示一次，不刷屏） |
| 「日志流已恢复连接」 | 重连后收到首行日志 / Idle 结局 / 探针由「不可达」跃迁为「可达」；三者均要求此前提示过「正在重连」 |
| 「日志流已停止」 | 非取消的结束（容器停止 / 被删除 / 致命错误） |
| 「日志洪峰：已按比例抽样显示，省略 N 行」 | 通道积压超阈值期间每 2s 刷新，退出抽样清除（仅单流） |

文案唯一定义处是 `src/log_status.rs`（i18n key，禁止内联字面量）；切换资源或 Clear 会清掉残留提示。

### 日志最多保留多少行？

面板窗口最多 **2000 行**，超出后分块丢弃最旧的一段（保留 1000 行），UI 行模型用 `LogSyncPlan::Append`（能追加就只 `extend`，可见行不重排）/ `Reset`（窗口裁剪过前段才整表替换）同步。「复制日志」复制的是窗口内容，不是容器全部历史日志；分组合并日志的多个成员共享这一个窗口。

### 清空日志后历史会复活吗？

不会。清空会用 `tail=0` 重启当前流，只接续之后的新日志；重新选中容器才会重新加载最近 200 行。

### 容器停止后日志为什么不再自动重连？

按设计结束：探针 `probe_container` 判定容器 `Stopped` / `Gone` 即结束流并提示「日志流已停止」，需手动切到日志 Tab（或重新选中容器）才重新建流。静默容器 180s 无输出走 Idle 保活分支，静默重连、不计失败预算也不打扰用户，「已恢复连接」提示最迟约 180s（要等到 Idle 结局）。

## 7. 显示与主题

### 界面中文显示成方块（豆腐块）怎么办？

装系统 CJK 字体并重启。Slint software renderer 从**系统字体**读取字形，不自动扫描目录：`sudo apt install fonts-noto-cjk`（Debian/Ubuntu）、`sudo dnf install google-noto-sans-cjk-fonts`（Fedora）、`sudo pacman -S noto-fonts-cjk`（Arch）。可用 `fc-list :lang=zh | head -20` 检查已有字体。

### Wayland 下能用吗？

能，且会显式设置 `xdg_app_id = docker-panel`，Dock 能正确匹配图标。

### 界面怎么截图验收？

统一走 `agkit shot`——Wayland 下 scrot / gnome-screenshot / maim 全黑屏：

```bash
cargo build --release
./target/release/docker-panel &
agkit shot --app docker-panel -o /tmp/dp.png
```

### 主题「跟随系统」没变化？

多半是检测不到系统偏好，手动切即可。自动主题通过 `gsettings`（GNOME）或 GTK `settings.ini` 检测暗色偏好（`dconf watch` 事件驱动 + 5s 兜底）；非 GNOME 桌面或检测不到时直接在顶栏 / 设置页切「浅色 / 深色」。Material 3 滚动条跟随应用主题而非系统主题。

## 8. 界面行为

### 为什么折叠 Compose 分组后，概览带和筛选 chips 的数字变小了？

计数口径是**可见容器集合**（实际渲染成行的那些容器）。折叠后这些容器不再显示，概览带 / chips / 台账行数三者同步变小，保证「数字 = 行数」。

### 为什么 CPU / 内存微条那么短？

微条用 **docker stats 口径**：CPU = 相对**单核**的百分比 / 100（1.0 = 占满一核），内存 = `mem_usage / mem_limit`，不是「当前视图最大值归一」；2% 的 CPU 就是很短的条，数字才精确，极小非零比例有约 1px 可见下限（只在成员层做）。

### 折叠分组后汇总数字为什么不变？

分组带汇总描述「这个组占了多少」，**与是否展开无关**：CPU / 内存只累加运行中成员，磁盘累加全部成员（累计值），分组带条长 = 组内成员条之和。

### 镜像行的 ▶（Run）按钮为什么没反应？

▶ 当前只回显状态提示，**尚未接入真正的 `docker run`**；需要启动容器请用 Docker CLI / Compose（Docker Panel 定位是看状态、日志、启停删、拉取、清理，不是容器创建工具）。

### 为什么网络 / 卷不能删除？

网络 / 卷是只读列表（点行看详情、无行内删除入口），可用 Cleanup 弹窗清理**未使用**的网络 / 匿名卷，删除指定网络 / 卷请用 Docker CLI。

### 删除容器 / 镜像有二次确认吗？

没有，行内「···」菜单和批量栏的删除都**立即执行**。容器删除带 `force=true`，不可恢复。

> [!WARNING]
> 批量删除前请确认选择范围；当前只有容器视图支持多选批量。

## 9. 清理与操作

### 删不掉镜像，提示 image is being used

该镜像正被某个容器（含已停止的）引用，先删除或重建相关容器。只想清悬空镜像层用 Cleanup 的「悬空镜像」；要连带删带 Tag 的未使用镜像需自己执行 `docker image prune -a`（弹窗不提供，避免误删）。

### Cleanup 的四个选项有什么区别？

四个选项各对应一条 Docker prune 命令，可任意组合：

| 选项 | 等价命令 | 说明 |
|------|----------|------|
| 已停止的容器 | `docker container prune` | 只清 exited / created 状态的容器 |
| 悬空镜像 | `docker image prune` | 只清 `<none>:<none>` 的 dangling 镜像 |
| 未使用的网络 | `docker network prune` | 清未被任何容器引用的自定义网络（内置网络不动） |
| 未使用的卷 | `docker volume prune` | 清未被引用的**匿名**卷（Docker 默认口径，不含具名卷） |

四个选项可任意组合；数量按当前已加载列表估算，实际以 Docker 返回为准；清理不可恢复（「已停止的容器」删掉后容器内数据也一并没了）。prune 完成保留一次兜底刷新（事件支持按守护进程版本而异）。

## 10. 构建

### 编译报错：找不到 slint / bollard 指定版本 / fontconfig

先确认能访问 crates.io（或配置国内 cargo 镜像如 `rsproxy.cn`）再 `cargo build`，版本以 `Cargo.toml` 为准（Slint 1.18.1 / bollard 0.21 / tokio 1.x / MSRV 1.99）。GitHub runner 与最小化 Linux 环境还需补 `sudo apt install build-essential pkg-config libfontconfig1-dev libxkbcommon-dev libwayland-dev`。

### 构建出来的二进制为什么这么大？

发布 profile 已做极限压缩（`opt-level="z"` + LTO + `codegen-units=1` + `panic="abort"` + strip），当前二进制约 **13MB**；debug 大很多，用 `cargo build --release`。

### 运行需要 libgl1 吗？

**不需要**。纯软件渲染器（`renderer-software` + `software-renderer-systemfonts`），不依赖 GPU / OpenGL / Vulkan。

### Windows / macOS 能编译吗？

能。安装 Rust（Windows 用 msvc）+ Docker Desktop 后 `cargo build --release` 即可，无 GPU 依赖。

## 11. 其他

### Docker Panel 会写配置文件吗？

会，但只有一个很小的 `~/.config/docker-panel/config.json`（尊重 `XDG_CONFIG_HOME`）：只存主题、当前视图、筛选、排序、搜索词、日志跟随、台账收起分组、三个资源列表各自的排序、三个自动更新开关，用于下次启动恢复；删掉就回默认。除此之外不写任何东西：不常驻后台、不注册服务、不上传任何数据。

### 为什么叫 Docker Panel？

**Docker** + **Panel**——只做 Docker Engine 日常管理的极简面板，保持单二进制、零守护进程、零账号体系。

### 支持容器 / 镜像的创建编辑吗？

**不支持，也不在规划内**：`docker run`、compose 编辑、网络 / 卷 / 插件管理请继续用 Docker CLI / compose 文件。

### 当前已知限制有哪些？

十条边界，动手前先扫一遍：

- 无 Docker Compose 导入 / 导出、无定时清理
- 镜像 / 网络 / 卷不支持多选批量；网络 / 卷无行内删除入口
- 镜像行的 ▶（Run）按钮尚未接入真正的 `docker run`
- 断流窗口的日志会补回，但单次最多 2000 行且**仅 `json-file` 驱动**；日志窗口最多 2000 行
- 容器停止后不自动重连日志流；静默容器的「已恢复连接」提示最迟约 180s
- `DOCKER_HOST` 仅识别 `unix://` 路径，不支持 tcp / ssh 远程连接
- 自动更新仅支持 Linux 的 deb / 裸二进制安装；开发构建与其它平台只提示并打开下载页
- 更新包没有代码签名，只依赖 HTTPS + `checksums.txt`（SHA-256）校验
- 自动安装 deb 需要桌面 polkit 授权代理；无 polkit 的环境只能手动下载 deb
- 单实例窗口前置只是尽力而为（GNOME Wayland 下不会自动到前台）

### 功能还会扩展吗？

会，但核心定位不变——单二进制、纯软件渲染、零依赖、零守护进程。每次改动都会写进仓库 [CHANGELOG（GitHub）](https://github.com/pengtang1024/docker-panel/blob/develop/CHANGELOG.md) / [CHANGELOG（Gitee）](https://gitee.com/pengtang1024/docker-panel/blob/develop/CHANGELOG.md)。

---

| ◀ 上一页 | 文档地图 | 下一页 ▶ |
|----------|----------|----------|
| [架构设计](Architecture) | [首页](Home) | [安装与构建](Install) |
