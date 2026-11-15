# 安装与构建

> 当前版本 **v0.7.13**（2026-11-15）。仓库：[GitHub](https://github.com/pengtang1024/docker-panel) · [Gitee](https://gitee.com/pengtang1024/docker-panel)。

## 1. 前提：Docker 已运行

Docker Panel 本身不携带 Docker，需要系统里已经有 Docker 守护进程：

```bash
docker version          # 能正常打印版本即可
systemctl status docker # Linux 上确认服务 active
```

默认通过本机 unix socket `/var/run/docker.sock` 连接；`DOCKER_HOST=unix://...`
可指定其它本机 socket 路径（当前只识别 `unix://`，不读取 tcp / ssh 远程地址），见 [[FAQ|常见问题]]。

## 2. 安装 deb 包（Debian / Ubuntu）

从 [GitHub Releases](https://github.com/pengtang1024/docker-panel/releases)
或 [Gitee Releases](https://gitee.com/pengtang1024/docker-panel/releases)
下载最新版本，文件名形如 `docker-panel_<版本>_amd64.deb`，然后：

```bash
sudo dpkg -i docker-panel_<版本>_amd64.deb
```

安装后应用菜单里会出现 **Docker Panel**，点击启动。

> `<版本>` 请替换成实际版本号（如 `0.7.13`）。**0.4.3 之前的版本（含 0.4.2 及更早）因第三方许可文件与 Slint 署名缺失，Release 与 tag 已全部下架，不再提供下载**；历史变更记录仍保留在 CHANGELOG 中。

> 使用 Slint 纯软件渲染器，deb 包**不需要 `libgl1`**、Vulkan 或 OpenGL 等 GPU 依赖；运行时只读取系统字体（fontconfig）。

### Docker socket 权限

如果启动后顶栏 Docker 连接角标显示 **○ 未连接**，且底部状态栏提示
`permission denied while trying to connect to the Docker daemon socket`，
把当前用户加入 `docker` 组并**重新登录**（或重启）：

```bash
sudo usermod -aG docker $USER
```

验证：新开一个终端执行 `docker ps` 不再需要 sudo 即可。

### 应用内自动更新

**deb 安装的版本可直接在应用内更新**，无需再手动下载 deb：顶栏「盒子」图标 → 检查更新 → 立即更新，授权 `pkexec` 后调用 `dpkg -i` 安装新包；裸二进制版本则在安装目录可写时原子自替换。

- 更新发现走**静态清单三级回退**（`releases/latest/download/version.json` → jsDelivr `@master` → `api.github.com`），清单只广播版本号，完整性只认同一 Release 的 `checksums.txt`（SHA-256），清单与校验文件冲突即拒绝安装
- 设置页三个开关：启动时检查 / 自动下载并安装 / 安装后自动重启（默认开启，持久化到 `config.json`）
- 需要系统 `curl`（Linux / macOS / Windows 10+ 自带）；deb 自动安装需要 `pkexec`（桌面 polkit 授权代理）
- 更新包只做 SHA-256 校验，**没有代码签名**；开发构建 / 非 Linux / 无桌面 polkit 的环境只提示并引导到下载页

## 3. 从源码构建

需要 Rust stable（edition 2021，MSRV 1.99；`rust-toolchain.toml` 固定 stable 通道）。Debian / Ubuntu 上先装常见构建依赖：

```bash
sudo apt install build-essential pkg-config \
  libfontconfig1-dev libxkbcommon-dev libwayland-dev
```

然后：

```bash
git clone https://github.com/pengtang1024/docker-panel.git
cd docker-panel

cargo run                          # 调试运行
cargo build --release --locked     # 发布构建（体积最小化 profile）
./target/release/docker-panel      # 启动
```

> Gitee 镜像：`git clone https://gitee.com/pengtang1024/docker-panel.git`

发布 profile 已开启 `opt-level="z"` + LTO + `codegen-units=1` + `panic="abort"` + strip，
当前二进制约 **13MB**。

### 代码检查

```bash
cargo fmt --all -- --check && cargo clippy --all-targets --all-features -- -D warnings
cargo test && cargo check --all-targets
```

### 手工安装到系统

```bash
sudo install -m 755 target/release/docker-panel /usr/local/bin/docker-panel
sudo install -Dm 644 packaging/docker-panel.svg /usr/share/icons/hicolor/scalable/apps/docker-panel.svg
sudo install -Dm 644 packaging/docker-panel.desktop /usr/share/applications/docker-panel.desktop
update-desktop-database /usr/share/applications 2>/dev/null || true
```

## 4. Wayland 显示与截图验收

程序在 Wayland 下显式设置 `xdg_app_id = docker-panel`，让 GNOME Shell 把窗口匹配到
`docker-panel.desktop`，面板坞（Dock）显示正确的应用图标而不是「未识别程序」。

**UI 验收统一走 `agkit shot`**（Wayland 下 scrot / gnome-screenshot / maim 全部黑屏）：

```bash
cargo build --release
./target/release/docker-panel &
agkit shot --app docker-panel -o /tmp/dp.png   # 按 xdg app_id 定位窗口
agkit shot --list-apps                          # 查看已记录的固定区域
```

`--app` 定位不到时才退回 `--region WxH+X+Y`（坐标基准是整个虚拟桌面）。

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
日志跟随 / 台账收起分组 / 三个资源列表各自的排序 / 三个自动更新开关，删不删都行。

## 7. 单实例

同一用户只允许一个 GUI 实例：再次启动会提示已有实例运行并以非 0 退出，
同时向已有实例发一次前置请求。窗口前置只是**尽力而为**，GNOME Wayland 下窗口通常不会自动到前台，
需从面板坞 / 任务栏切换。详见 [[FAQ|常见问题]]。
