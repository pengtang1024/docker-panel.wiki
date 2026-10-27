# 安装与构建

## 1. 前提：Docker 已运行

Docker Panel 本身不携带 Docker，需要系统里已经有 Docker 守护进程：

```bash
docker version          # 能正常打印版本即可
systemctl status docker # Linux 上确认服务 active
```

默认通过本机 unix socket `/var/run/docker.sock` 连接；`DOCKER_HOST=unix://...`
可指定其它本机 socket 路径（当前不读取 tcp / ssh 远程地址），见 [[FAQ|常见问题]]。

## 2. 安装 deb 包（Debian / Ubuntu）

从[仓库 Release 页面](https://github.com/pengtang1024/docker-panel/releases)
下载最新版本，例如 `docker-panel_0.4.2_amd64.deb`，然后：

```bash
sudo dpkg -i docker-panel_0.4.2_amd64.deb
```

安装后应用菜单里会出现 **Docker Panel**，点击启动。

> 使用 Slint 纯软件渲染器，deb 包**不需要 `libgl1`**、Vulkan 或 OpenGL 等 GPU 依赖；
> 运行时只读取系统字体（fontconfig）。

### Docker socket 权限

如果启动后顶栏 Docker 连接角标显示 **○ 未连接**，且底部状态栏提示
`permission denied while trying to connect to the Docker daemon socket`，
把当前用户加入 `docker` 组并**重新登录**（或重启）：

```bash
sudo usermod -aG docker $USER
```

验证：新开一个终端执行 `docker ps` 不再需要 sudo 即可。

### 应用内自动更新

deb 安装的版本可直接在应用内更新：顶栏「盒子」图标 → 检查更新 → 立即更新，
授权 `pkexec` 后会调用 `dpkg -i` 安装新包；裸二进制版本则在安装目录可写时自替换。

- 需要系统 `curl`（Linux / macOS / Windows 10+ 自带）
- deb 自动安装需要 `pkexec`（polkit 授权框）；无 polkit 的环境请手动下载 deb
- 更新包只做 SHA-256 校验，没有代码签名

## 3. 从源码构建

需要 Rust stable（edition 2021）。Debian / Ubuntu 上先装常见构建依赖（缺什么补什么）：

```bash
sudo apt install build-essential pkg-config \
  libfontconfig1-dev libxkbcommon-dev libx11-dev libwayland-dev
```

然后：

```bash
git clone https://github.com/pengtang1024/docker-panel.git
cd docker-panel

cargo run                          # 调试运行
cargo build --release --locked     # 发布构建（体积最小化 profile）
./target/release/docker-panel      # 启动
```

发布 profile 已开启 `opt-level="z"` + LTO + `codegen-units=1` + `panic="abort"` + strip，
当前二进制约 **13MB**。

### 代码检查

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test
cargo check --all-targets
```

### 手工安装到系统

```bash
sudo install -m 755 target/release/docker-panel /usr/local/bin/docker-panel
sudo install -Dm 644 packaging/docker-panel.svg /usr/share/icons/hicolor/scalable/apps/docker-panel.svg
sudo install -Dm 644 packaging/docker-panel.desktop /usr/share/applications/docker-panel.desktop
update-desktop-database /usr/share/applications 2>/dev/null || true
```

## 4. Wayland / X11

两者都支持。Wayland 下程序会显式设置 `xdg_app_id = docker-panel`，以便
GNOME Shell 正确匹配 `.desktop` 文件并显示应用图标；X11 下由 winit 用 `argv[0]`
生成 `WM_CLASS`（class 段为 `docker-panel`）。

## 5. Windows / macOS

代码跨平台，但主要在 Linux 上验证：

- **macOS**：启动 Docker Desktop 后 `cargo run` 即可，bollard 会自动找到 Docker Desktop 的 socket。
- **Windows**：需要 Docker Desktop；在 PowerShell 里 `cargo run --release`。
  Slint 软件渲染器同样可用，无 GPU 依赖。

## 6. 卸载与配置

```bash
sudo dpkg -r docker-panel       # deb 安装
# 或删除手工放置的二进制、desktop、图标文件
```

Docker Panel 不常驻后台、不注册系统服务，卸载后只剩一个界面状态文件：

```
~/.config/docker-panel/config.json
```

（尊重 `XDG_CONFIG_HOME`）。里面只记主题 / 视图 / 筛选 / 排序 / 搜索词 /
日志跟随 / 台账收起分组，删不删都行。
