# 常见问题

## 连接与权限

### 启动后顶栏 ○ 未连接，提示 permission denied … docker.sock

当前用户没有 Docker socket 的访问权限。把用户加入 `docker` 组并**重新登录**（或重启）：

```bash
sudo usermod -aG docker $USER
# 注销重新登录
docker ps   # 不再需要 sudo 即生效
```

临时方案：`sudo ./docker-panel`（不推荐长期使用）。

### 如何连接远程 / 非默认位置的 Docker？

当前版本通过 bollard 的本地连接入口建立连接，**只识别 `DOCKER_HOST` 中的 `unix://` 路径**：

```bash
# 自定义本机 socket 路径
DOCKER_HOST=unix:///run/user/1000/docker.sock ./docker-panel
```

`tcp://`、`http://`、`ssh://` 目前不会被读取（设置后仍会连接本机 `/var/run/docker.sock`）。
需要管理远程 Docker 时，可先用 SSH 把远端 socket 转发到本机，再指向转发后的 socket：

```bash
ssh -NL /tmp/docker-remote.sock:/var/run/docker.sock user@host
DOCKER_HOST=unix:///tmp/docker-remote.sock ./docker-panel
```

### Docker 连接状态一直是 ○ 怎么办？

1. 确认 Docker 服务在运行：`systemctl status docker`
2. 命令行验证：`docker ps` 是否正常
3. 如果用了 `DOCKER_HOST`，确认它是 `unix://` 路径且文件存在
4. 程序每 3 秒会自动重试列表请求，恢复后状态角标自动变 ●

## 显示与主题

### 界面中文显示成方块 / 豆腐块

Slint software renderer 从**系统字体**读取字形，不会自动扫描特定目录。
需要确认系统里装了中文字体：

```bash
# 检查系统有哪些 CJK 字体
fc-list :lang=zh | head -20

# Debian / Ubuntu 安装
sudo apt install fonts-noto-cjk

# Fedora
sudo dnf install google-noto-sans-cjk-fonts

# Arch
sudo pacman -S noto-fonts-cjk
```

装完重启 Docker Panel。

### Wayland 下能用吗？

可以。Slint backend-winit 在 Linux 上原生支持 Wayland 和 X11。
Wayland 下程序会显式设置 `xdg_app_id = docker-panel`，任务栏 / Dock 能正确匹配图标。
若个别合成器下窗口异常，可尝试强制 X11 兼容：

```bash
WINIT_X11_SCALE_FACTOR=1 ./docker-panel
```

### 主题选「跟随系统」但没有变化？

自动模式通过 `gsettings`（GNOME）或 GTK `settings.ini` 检测暗色偏好，并每 5 秒轮询一次。
非 GNOME 桌面或检测不到时，直接在顶栏切到「浅色 / 深色」即可。
Material 3 滚动条也会跟随应用主题，而不是系统主题。

## 界面行为

### 为什么折叠一个 Compose 分组后，概览带和筛选 chips 的数字变小了？

因为计数口径是**可见容器集合**——实际渲染成行的那些容器。
折叠分组后这些容器不再显示，概览带 / chips / 台账行数三者同步变小，保证「数字 = 行数」。

### 为什么 CPU / 内存微条那么短？和数字对不上？

微条使用 **docker stats 口径**，不是「当前视图最大值归一」：

- CPU：相对**单核**的百分比 / 100（1.0 = 占满一核）
- 内存：`mem_usage / mem_limit`（1.0 = 占满配额）

所以 2% 的 CPU 就是很短的条，旁边的数字才是精确值。大于 0 但极小的比例有约 1px
的可见下限，避免完全看不见；分组带的条长 = 组内成员条之和。

### 为什么折叠分组后分组带的资源汇总不变？

汇总描述的是「这个组占了多少」，与是否展开无关。CPU / 内存只累加运行中成员，
磁盘累加全部成员（可写层占用是累计值）。

### 镜像行的 ▶（Run）按钮为什么没反应？

当前版本该按钮只回显状态提示，**尚未接入真正的 `docker run`**。
需要启动容器请使用 Docker CLI / Compose；Docker Panel 的定位是日常管理（看状态、日志、
启停删、拉取、清理），不是容器创建工具。

### 为什么网络 / 卷不能删除？

当前网络 / 卷是只读列表：点行查看详情，没有行内删除入口。
可以清理**未使用**的网络 / 匿名卷用顶栏 Cleanup 弹窗；删除指定网络 / 卷请用 Docker CLI。

### 删除容器 / 镜像有二次确认吗？

没有。行内「···」菜单和批量栏的删除都是**立即执行**，容器删除带 `force=true`，不可恢复。
批量删除前请确认选择范围。

### v0.2.0 / v0.4.0 之后界面为什么和旧版完全不一样？

- **v0.2.0**：从 egui 完全重写为 Slint + 纯软件渲染器，定位收敛为极简日常管理。
- **v0.3.0**：三态主题、顶栏 + 筛选栏 + 底栏、右侧抽屉三 Tab、拉取 / 清理弹窗。
- **v0.4.0**：撤掉左侧 Compose 导航栏与卡片网格，四个视图全部列表化；
  Compose 改为台账内联树（项目带 → 服务带 → 容器行），不再是范围筛选器。

v0.1.x 的折线图、列宽拖拽 / 自定义列、独立日志窗口仍未回归。
逐项状态见 [[Home|首页]] 的「从 v0.1.x 回归 / 移除的功能」表。

## 日志

### 日志面板顶部「日志流中断，正在重连…」是什么意思？

Docker 日志流是长连接，网络抖动或守护进程重启都会把它掐断。Docker Panel 会自动
指数退避重连（1s → 2s → 4s → 8s → 10s），恢复后提示「日志流已恢复连接」。
连续失败 8 次后转 30 秒低频保活，不会静默放弃跟随；容器已停止 / 已删除时提示
「日志流已停止」，需要重新选中容器才会重新建流。

### 为什么断流期间的日志没有补回来？

异常断流后以 `tail=0` 从当前时刻接续，断流窗口内产生的日志不会回放。
要补齐需要 Docker 日志带 timestamps + `since` 游标，目前未实现。

### 日志最多保留多少行？

面板窗口最多 2000 行，超出后分块丢弃最旧的一段（保留 1000 行）。
「复制日志」复制的是窗口内容，不是容器的全部历史日志。

### 清空日志后历史为什么没有重新出现？

清空会用 `tail=0` 重启当前流，只接续之后的新日志。重新选中容器才会重新加载最近 200 行。

### 详情面板为什么是空的？

详情面板只在选中某个容器后才会加载数据。点容器台账行触发 inspect，
数据会出现在右侧第一个 Tab（详情）里。如果仍然为空，检查 Docker 连接是否正常。

### 刷新太慢，能改吗？

容器 / 镜像 / 网络 / 卷每 3 秒自动刷新；卷大小每 30 秒采样一次。
可随时点顶栏刷新按钮手动触发；启停 / 拉取 / 清理等操作完成后会立即刷新，不等周期。

## 清理与操作

### 删不掉镜像，提示 image is being used

该镜像正被某个容器（包括已停止的容器）引用。先删除或重建相关容器。
如果只是想清掉悬空镜像层，用 Cleanup 弹窗的「悬空镜像」选项；
要连带删掉带 Tag 的未使用镜像，目前需要自己在命令行执行
`docker image prune -a`（弹窗不提供这个选项，避免误删）。

### Cleanup 的四个选项有什么区别？

| 选项 | 等价命令 | 说明 |
|------|----------|------|
| 已停止的容器 | `docker container prune` | 只清 exited / created 状态的容器 |
| 悬空镜像 | `docker image prune` | 只清 `<none>:<none>` 的 dangling 镜像 |
| 未使用的网络 | `docker network prune` | 清未被任何容器引用的自定义网络（内置网络不动） |
| 未使用的卷 | `docker volume prune` | 清未被引用的**匿名**卷（Docker 默认口径，不含具名卷） |

四个选项可任意组合；弹窗数量按当前已加载列表估算，实际删除数量以 Docker 返回为准。
清理不可恢复——「已停止的容器」删掉后容器内数据也一并没了。

## 构建

### 编译报错：找不到 slint / bollard 指定版本

确认能访问 crates.io，或配置国内 cargo 镜像（如 `rsproxy.cn`）后
`cargo build`。版本以仓库根目录 `Cargo.toml` 为准。

### 构建报错：找不到 fontconfig / freetype

GitHub runner 与部分最小化 Linux 环境不预装开发包。Debian / Ubuntu 安装：

```bash
sudo apt install build-essential pkg-config \
  libfontconfig1-dev libxkbcommon-dev libx11-dev libwayland-dev
```

### 构建出来怎么那么大？

发布构建 profile 已做极限压缩（`opt-level="z"` + LTO + strip），
当前二进制约 **13MB**。debug 构建会大很多，用 `cargo build --release` 获取发布版本。

### Windows / macOS 上想自己编译

安装 Rust（Windows 用 msvc 工具链）+ Docker Desktop，然后
`cargo build --release`。Slint 软件渲染器跨平台可用，无 GPU 依赖。

### 需要安装 libgl1 吗？

**不需要。** 项目使用 Slint 纯软件渲染器（`renderer-software` +
`software-renderer-systemfonts`），不依赖 GPU / OpenGL / Vulkan；
deb 包的 `Depends` 里没有 `libgl1`。

## 其他

### Docker Panel 会写配置文件吗？

会，但只有一个很小的文件：`~/.config/docker-panel/config.json`（尊重 `XDG_CONFIG_HOME`）。
里面只存界面状态——主题、当前视图、筛选、排序、搜索词、日志跟随、台账收起分组、
三个资源列表各自的排序，用于下次启动恢复。删掉它就回到默认设置。

除此之外不写任何东西：不常驻后台、不注册服务、不上传任何数据。

### 为什么叫 Docker Panel？

**Docker** + **Panel**——一个只做 Docker Engine 日常管理的极简面板工具，
保持单二进制、零守护进程、零账号体系。

### 支持容器 / 镜像的创建编辑吗？

不支持，也不在规划内。Docker Panel 定位是**轻量日常管理**
（看状态、看日志、启停删、拉取、清理）；`docker run`、compose 编辑、
网络 / 卷 / 插件管理请继续使用 Docker CLI / compose 文件。

### 当前已知限制有哪些？

- 无 Docker Compose 导入 / 导出、无定时清理
- 镜像 / 网络 / 卷不支持多选批量；网络 / 卷无行内删除入口
- 镜像行的 ▶（Run）按钮尚未接入真正的 `docker run`
- 断流窗口的日志不补回；日志窗口最多 2000 行
- 容器停止后不自动重连日志流，需要重新切到日志 Tab
- 静默容器的「已恢复连接」提示最迟约 180 秒（走 Idle 保活分支）
- `DOCKER_HOST` 仅识别 `unix://` 路径，不支持 tcp / ssh 远程连接

### 功能还会扩展吗？

会，但核心定位不变——保持单二进制、纯软件渲染、零依赖、零守护进程。
每次改动都会写进仓库的 [CHANGELOG](https://github.com/pengtang1024/docker-panel/blob/develop/CHANGELOG.md)。
