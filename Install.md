# 安装与构建

> 本页对应仓库当前版本，版本号见 [首页](Home)。仓库：[GitHub](https://github.com/pengtang1024/docker-panel) · [Gitee](https://gitee.com/pengtang1024/docker-panel)；Wiki 入口：[GitHub Wiki](https://github.com/pengtang1024/docker-panel/wiki) · [Gitee Wiki](https://gitee.com/pengtang1024/docker-panel/wikis)。

## 0. 平台范围（先读）

**Linux 是当前唯一验证与支持的平台**，Debian / Ubuntu 的 amd64 deb 是**唯一官方发行物**。源码是可移植的 Rust + Slint 纯软件渲染程序，理论上可交叉编译到 macOS / Windows，但这两平台**未验证**；自动更新、deb 安装、`pkexec` 授权、Wayland `xdg app_id` 全链路**仅 Linux**。请勿把「源码可移植」当成「其它平台已获支持」——本页不提供任何未经验证平台的安装 / 运行步骤。

## 1. 前提：Docker 已运行

Docker Panel 本身不携带 Docker，需要系统里已经有 Docker 守护进程：

```bash
docker version          # 能正常打印版本即可
systemctl status docker # Linux 上确认服务 active
```

默认通过本机 unix socket `/var/run/docker.sock` 连接；`DOCKER_HOST=unix://...` 可指定其它本机 socket 路径（当前只识别 `unix://`，不读取 tcp / ssh 远程地址），见 [常见问题](FAQ)。

## 2. 安装 deb 包（Debian / Ubuntu amd64）

从 [GitHub Releases](https://github.com/pengtang1024/docker-panel/releases)
或 [Gitee Releases](https://gitee.com/pengtang1024/docker-panel/releases)
下载最新版本，文件名形如 `docker-panel_<版本>_amd64.deb`，然后：

```bash
sudo dpkg -i docker-panel_<版本>_amd64.deb
```

安装后应用菜单里会出现 **Docker Panel**，点击启动。

> `<版本>` 请替换成实际版本号（如 `0.7.14`）。**0.4.3 之前的版本（含 0.4.2 及更早）因第三方许可文件与 Slint 署名缺失，Release 与 tag 已全部下架，不再提供下载**；历史变更记录仍保留在 CHANGELOG 中。

> 使用 Slint 纯软件渲染器，deb 包**不需要 `libgl1`**、Vulkan 或 OpenGL 等 GPU 依赖；运行时只读取系统字体（fontconfig）。

### 2.1 Release 资产清单

每个 Release 的资产名格式固定（0.7.14 实测，两站一致）：

| 资产 | 说明 |
|------|------|
| `docker-panel_<版本>_amd64.deb` | Debian / Ubuntu amd64 官方安装包 |
| `docker-panel` | 裸二进制（不含桌面入口 / 图标） |
| `version.json` | 更新发现用静态清单（只广播版本号） |
| `checksums.txt` | SHA-256 校验清单 |
| `LICENSING.md` / `THIRD-PARTY-NOTICES.md` | 许可与第三方通知 |

**Gitee Release 与 GitHub Release 资产名一致**（23 个版本已镜像），下载慢时可换站点（见 [常见问题](FAQ)）。

### 2.2 验证下载完整性（务必做）

从同一 Release 下载 `checksums.txt`，把 deb 与它放在**同一个目录**后执行：

```bash
sha256sum -c checksums.txt
```

`checksums.txt` 每行格式为 `<64 位 hex>  <文件名>`（两个空格分隔），0.7.14 实际含两条：

```text
6d505826459a45e32395915126f4fd99d14c67e0f99af983e49eb87a9c8002b5  docker-panel_0.7.14_amd64.deb
a734c36c565be6dcf6a2da79dec2acd7a047a5c2ef11e2afc2118c56dac03584  docker-panel
```

两条都回 `OK` 再安装；只下载了 deb 时可单独核对 deb 那一行（`sha256sum docker-panel_<版本>_amd64.deb` 与该行比对）。

> **如实告知：更新包没有代码签名。** 上面的校验只保证「HTTPS 下载的文件与同一 Release 的 `checksums.txt` 一致」，无法防御上游 Release 本身被篡改；应用内自动更新的完整性也只认这份 `checksums.txt`。详见 [常见问题](FAQ)。

### 2.3 Docker socket 权限

如果启动后顶栏 Docker 连接角标显示 **○ 未连接**，且底部状态栏提示
`permission denied while trying to connect to the Docker daemon socket`，
把当前用户加入 `docker` 组并**重新登录**（或重启）：

```bash
sudo usermod -aG docker $USER
```

验证：新开一个终端执行 `docker ps` 不再需要 sudo 即可。

### 2.4 应用内自动更新

**deb 安装的版本可直接在应用内更新**，无需再手动下载 deb：顶栏「盒子」图标 → 检查更新 → 立即更新，授权 `pkexec` 后调用 `dpkg -i` 安装新包；裸二进制版本则在安装目录可写时原子自替换。

- 更新发现走**静态清单三级回退**（`releases/latest/download/version.json` → jsDelivr `@master` → `api.github.com`），清单只广播版本号，完整性只认同一 Release 的 `checksums.txt`（SHA-256），清单与校验文件冲突即拒绝安装
- 设置页三个开关：启动时检查 / 自动下载并安装 / 安装后自动重启（默认开启，持久化到 `config.json`）
- 需要系统 `curl`；deb 自动安装需要 `pkexec`（桌面 polkit 授权代理）
- 更新包只做 SHA-256 校验，**没有代码签名**；开发构建 / 非 Linux / 无桌面 polkit 的环境只提示并引导到下载页
- 自动更新点了没反应 / 授权框不弹的处理见 [常见问题](FAQ)

## 3. 源码构建与手工安装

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

### 3.1 手工安装到系统

```bash
sudo install -m 755 target/release/docker-panel /usr/local/bin/docker-panel
sudo install -Dm 644 packaging/docker-panel.svg /usr/share/icons/hicolor/scalable/apps/docker-panel.svg
sudo install -Dm 644 packaging/docker-panel.desktop /usr/share/applications/docker-panel.desktop
update-desktop-database /usr/share/applications 2>/dev/null || true
```

对应的**卸载命令**（手工安装专用；deb 安装走 §6 的 `dpkg -r`）：

```bash
sudo rm -f /usr/local/bin/docker-panel \
  /usr/share/applications/docker-panel.desktop \
  /usr/share/icons/hicolor/scalable/apps/docker-panel.svg
update-desktop-database /usr/share/applications 2>/dev/null || true
# 可选：删除界面状态文件（删掉即回默认，见 docs/configuration.md）
rm -f "${XDG_CONFIG_HOME:-$HOME/.config}/docker-panel/config.json"
```

> 贡献者向的构建 / 代码检查 / UI 截图验收流程见主仓 [CONTRIBUTING.md（GitHub）](https://github.com/pengtang1024/docker-panel/blob/develop/CONTRIBUTING.md) / [（Gitee）](https://gitee.com/pengtang1024/docker-panel/blob/develop/CONTRIBUTING.md)，此处不重复。

## 4. Wayland 显示

程序在 Wayland 下显式设置 `xdg_app_id = docker-panel`，让 GNOME Shell 把窗口匹配到 `docker-panel.desktop`，**Dock 能正确识别应用图标**而不是「未识别程序」。窗口截图排障见 [常见问题](FAQ)；开发者做 UI 验收的截图流程见上节链接的 CONTRIBUTING.md。

## 5. 其它 Linux 发行版（源码构建 + 手工安装）

**官方目前只产 amd64 deb**；Fedora / RHEL、Arch、openSUSE 请走 §3 的源码构建 + §3.1 手工安装。等价系统依赖如下（**包名为等价映射，按发行版实际仓库调整，非实测**）：

| 发行版 | 等价依赖安装命令 |
|--------|------------------|
| Debian / Ubuntu | `apt install build-essential pkg-config libfontconfig1-dev libxkbcommon-dev libwayland-dev` |
| Fedora / RHEL | `dnf install gcc make pkgconf-pkg-config fontconfig-devel libxkbcommon-devel wayland-devel` |
| Arch | `pacman -S base-devel pkgconf fontconfig libxkbcommon wayland` |

**暂不提供** rpm / AUR / AppImage / Flatpak / snap 包；这些发行版用户需用 §3.1 的手工安装与卸载命令自行维护二进制、desktop 与图标。源码理论上可交叉编译到 macOS / Windows，但两平台未验证，自动更新与 deb 安装仅 Linux（见 §0）。

## 6. 卸载与配置

deb 安装：

```bash
sudo dpkg -r docker-panel
```

手工安装：见 §3.1 的卸载命令（删除二进制 / desktop / 图标 + `update-desktop-database`）。

Docker Panel 不常驻后台、不注册系统服务，卸载后只剩一个界面状态文件：

```text
$XDG_CONFIG_HOME/docker-panel/config.json   # 未设置 XDG_CONFIG_HOME 时为 ~/.config/docker-panel/config.json
```

里面只记主题 / 视图 / 筛选 / 排序 / 搜索词 / 日志跟随 / 台账收起分组 / 三个资源列表各自的排序 / 三个自动更新开关等 15 个字段，删不删都行。**15 个字段的全表、默认值、取值范围、示例 JSON、删除即重置**见主仓 [docs/configuration.md（GitHub）](https://github.com/pengtang1024/docker-panel/blob/develop/docs/configuration.md) / [（Gitee）](https://gitee.com/pengtang1024/docker-panel/blob/develop/docs/configuration.md)。

## 7. 单实例

同一用户只允许一个 GUI 实例：再次启动会提示已有实例运行并以非 0 退出，同时向已有实例发一次前置请求。窗口前置只是**尽力而为**，GNOME Wayland 下窗口通常不会自动到前台，需从面板坞 / 任务栏切换。`--version` / `-V` / `--help` 在拿单实例锁之前处理，详见 [使用指南](Usage) 与 [常见问题](FAQ)。
