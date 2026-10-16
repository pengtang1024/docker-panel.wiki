# 常见问题

## 连接与权限

### 启动后顶栏 ○ 未连接，提示 permission denied … docker.sock

当前用户没有 Docker socket 的访问权限。把用户加入 `docker` 组并
**重新登录**（或重启）：

```bash
sudo usermod -aG docker $USER
# 注销重新登录
docker ps   # 不再需要 sudo 即生效
```

临时方案：`sudo ./docker-panel`（不推荐长期使用）。

### 如何连接远程 / 非默认位置的 Docker？

Docker Panel 尊重 `DOCKER_HOST` 环境变量，启动前设置即可：

```bash
# TCP（请确保网络可信，Docker daemon 默认不开放 TCP）
DOCKER_HOST=tcp://192.168.1.10:2375 ./docker-panel

# SSH（需要本机已配置好免密或 ssh-agent）
DOCKER_HOST=ssh://user@host ./docker-panel

# 自定义 socket 路径
DOCKER_HOST=unix:///run/user/1000/docker.sock ./docker-panel
```

### Docker 连接状态一直是 ○ 怎么办？

1. 确认 Docker 服务在运行：`systemctl status docker`
2. 命令行验证：`docker ps` 是否正常
3. 如果用了 `DOCKER_HOST`，检查地址、凭据与网络
4. 程序每 3 秒会自动重试列表请求，恢复后状态角标自动变 ●

## 显示问题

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
若个别合成器下窗口异常，可尝试强制 X11 兼容：

```bash
WINIT_X11_SCALE_FACTOR=1 ./docker-panel
```

### v0.2.0 和 v0.1.x 的界面完全不一样？

是的。v0.2.0 从 egui **完全重写**为 Slint，渲染器从 GPU 软件渲染，
定位也从功能丰富的"Docker Desktop 替代品"收敛为极简"日常管理基础版"。

被移除的功能：资源监控折线图、Compose 分组、行排序、列宽拖拽、
多选批量、右键菜单、双击独立日志窗口等。

## 操作类

### 删不掉镜像，提示 image is being used

该镜像正被某个容器（包括已停止的容器）引用。先删除或重建相关容器，
或者用 Cleanup 弹窗的「所有未使用镜像」选项批量处理。

### Cleanup 的三个选项有什么区别？

| 选项 | 安全度 | 说明 |
|------|--------|------|
| 已停止容器 | ✅ 安全 | 只清 exited / created 状态的容器 |
| 悬空镜像 | ✅ 安全 | 只清 `<none>:<none>` 的 dangling 镜像 |
| 所有未使用镜像 | ⚠️ 危险 | 清所有未被任何容器引用的镜像（含带 Tag 的） |

### 详情面板为什么是空的？

详情面板只在选中某个容器后才会加载数据。点容器行触发 inspect，
数据会出现在右侧第一页 Tab 中。如果仍然为空，检查 Docker 连接是否正常。

### 日志面板为什么不自动切 Tab？

Slint 1.14 TabWidget 没有暴露 `current-tab` property，程序没法编程式切换。
点 📜 按钮后需要手动点右侧「日志」Tab。这是已知限制。

### 刷新太慢，能改吗？

容器列表 3 秒自动刷新。如需更频繁可随时点顶栏刷新按钮手动触发。
镜像列表没有独立刷新周期，跟容器列表同步。

## 构建问题

### 编译报错：找不到 slint / bollard 指定版本

确认能访问 crates.io，或配置国内 cargo 镜像（如 `rsproxy.cn`）后
`cargo build`。版本以仓库根目录 Cargo.toml 为准。

### 构建出来怎么那么大？

发布构建 profile 已经做了极限压缩（`opt-level="z"` + LTO + strip），
当前二进制约 **13MB**。如果 debug 构建会大很多，用
`cargo build --release` 获取发布版本。

### Windows / macOS 上想自己编译

安装 Rust（Windows 用 msvc 工具链）+ Docker Desktop，然后
`cargo build --release`。Slint 软件渲染器跨平台可用，无 GPU 依赖。

### 需要安装 libgl1 吗？

**不需要。** v0.2.0 切换到 Slint 纯软件渲染器（`renderer-software` +
`software-renderer-systemfonts`），完全不依赖 GPU 或图形库。deb 包
的 `Depends` 里已经移除了 `libgl1`。

## 其他

### Docker Panel 会写配置文件吗？

不会。当前版本不持久化任何配置，也不常驻后台。关闭即退出，无残留。

### 为什么叫 Docker Panel？

**Docker** + **Panel**——一个只做 Docker 日常管理的极简面板工具，
保持单二进制、零守护进程、零账号体系。

### 支持容器 / 镜像的创建编辑吗？

不支持，也不在规划内。Docker Panel 定位是**轻量日常管理**
（看状态、看日志、启停删、拉取、清理）；`docker run`、compose 编辑、
网络 / 卷 / 插件管理请继续使用 Docker CLI / compose 文件。

### 功能还会扩展吗？

v0.2.0 是"极简基础版"。后续可能的方向：容器健康状态标注、
多行支持、compose 文件快捷打开等。但核心定位不变——保持单二进制、
纯软件渲染、零依赖。
