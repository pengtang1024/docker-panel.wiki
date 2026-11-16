# 安装与构建

> **一句话**：给要在一台 Linux 机器上把 Docker Panel 装起来的人看——先确认平台与 Docker 前提，再选 deb 或源码两条路之一，装完知道怎么卸干净。

**前置知识**：一台能跑 Docker 的 Linux（官方只验证 Debian / Ubuntu amd64）｜**相关页面**：[首页](Home)｜[使用指南](Usage)｜[常见问题](FAQ)

**仓库**：[GitHub](https://github.com/pengtang1024/docker-panel)｜[Gitee](https://gitee.com/pengtang1024/docker-panel)　**Wiki**：[GitHub Wiki](https://github.com/pengtang1024/docker-panel/wiki)｜[Gitee Wiki](https://gitee.com/pengtang1024/docker-panel/wikis)　**版本**：v0.7.17，与 `develop` 分支同步

| # | 章节 | 什么时候读 |
|:--:|------|------------|
| 1 | 平台范围 | 动手前先确认你的系统在支持范围内 |
| 2 | 前提：Docker 已运行 | 确认守护进程与连接方式 |
| 3 | 安装 deb 包 | 绝大多数人走这条：下载 → 校验 → `dpkg -i` |
| 4 | 源码构建与手工安装 | 想自己编译，或发行版没有 deb |
| 5 | Wayland 显示 | Dock 图标显示成「未识别程序」时 |
| 6 | 其它 Linux 发行版 | Fedora / Arch / openSUSE 的等价依赖 |
| 7 | 卸载与配置 | 卸载、以及那个唯一残留的配置文件 |
| 8 | 单实例 | 第二次启动被拒绝、窗口不前置 |

## 1. 平台范围（先读）

**Linux 是当前唯一验证与支持的平台**，Debian / Ubuntu 的 amd64 deb 是**唯一官方发行物**。

源码是可移植的 Rust + Slint 纯软件渲染程序，理论上可交叉编译到 macOS / Windows，但这两平台**未验证**；自动更新、deb 安装、`pkexec` 授权、Wayland `xdg app_id` 全链路**仅 Linux**。请勿把「源码可移植」当成「其它平台已获支持」——本页不提供任何未经验证平台的安装 / 运行步骤。

## 2. 前提：Docker 已运行

**Docker Panel 本身不携带 Docker**，系统里必须已经有 Docker 守护进程在跑。

```bash
docker version          # 能正常打印版本即可
systemctl status docker # Linux 上确认服务 active
```

默认通过本机 unix socket `/var/run/docker.sock` 连接；`DOCKER_HOST=unix://...` 可指定其它本机 socket 路径（当前只识别 `unix://`，不读取 tcp / ssh 远程地址），见 [常见问题](FAQ)。

## 3. 安装 deb 包（Debian / Ubuntu amd64）

**一条 `dpkg -i` 就能装完**：从 Release 下载 deb 与 `checksums.txt`，先校验再安装。

从 [GitHub Releases](https://github.com/pengtang1024/docker-panel/releases) 或 [Gitee Releases](https://gitee.com/pengtang1024/docker-panel/releases) 下载最新版本，文件名形如 `docker-panel_<版本>_amd64.deb`，然后：

```bash
sudo dpkg -i docker-panel_<版本>_amd64.deb
```

安装后应用菜单里会出现 **Docker Panel**，点击启动。

> [!NOTE]
> `<版本>` 请替换成实际版本号（如 `0.7.17`）。**0.4.3 之前的版本（含 0.4.2 及更早）因第三方许可文件与 Slint 署名缺失，Release 与 tag 已全部下架，不再提供下载**；历史变更记录仍保留在 CHANGELOG 中。

> [!TIP]
> 用的是 Slint 纯软件渲染器，所以**不用装 GPU 驱动**：deb 包不需要 `libgl1`、Vulkan 或 OpenGL，运行时只读取系统字体（fontconfig）。

### Release 资产清单

**每个 Release 的资产名格式固定**（0.7.17 实测，两站一致）：

| 资产 | 说明 |
|------|------|
| `docker-panel_<版本>_amd64.deb` | Debian / Ubuntu amd64 官方安装包 |
| `docker-panel` | 裸二进制（不含桌面入口 / 图标） |
| `version.json` | 更新发现用静态清单（只广播版本号） |
| `checksums.txt` | SHA-256 校验清单 |
| `LICENSING.md` / `THIRD-PARTY-NOTICES.md` | 许可与第三方通知 |

**两个平台的 Release 资产名、校验和完全一致**（每个版本都在两侧发布），下载慢时可换站点（见 [常见问题](FAQ)）。

> **历史版本（0.4.3 – 0.7.14）目前只在 Gitee 侧可取**：GitHub 侧这些 Release 与 tag 因 immutable releases 的 tag 记录限制已不可重建，恢复前请用 [Gitee Releases](https://gitee.com/pengtang1024/docker-panel/releases)，资产名与 `checksums.txt` 与 GitHub 一致。0.7.15 与 0.7.17 起 GitHub 侧正常（0.7.16 只有 tag、没有 Release，请直接用 0.7.17）。

### 验证下载完整性（务必做）

**从同一 Release 下载 `checksums.txt`，把 deb 与它放在同一个目录**后执行：

```bash
sha256sum -c checksums.txt
```

`checksums.txt` 每行格式为 `<64 位 hex>  <文件名>`（两个空格分隔），0.7.17 实际含两条：

```text
c4c02a33d23ed29a5f39603174071607a32ef017f1bd41c642fe91bfd6c10a14  docker-panel_0.7.17_amd64.deb
239ba08eb121a8f036a8cbf824a699d9bb6c11865682b406e2a30320dd3c717e  docker-panel
```

两条都回 `OK` 再安装；只下载了 deb 时可单独核对 deb 那一行（`sha256sum docker-panel_<版本>_amd64.deb` 与该行比对）。

> [!IMPORTANT]
> **如实告知：更新包没有代码签名。** 上面的校验只保证「HTTPS 下载的文件与同一 Release 的 `checksums.txt` 一致」，无法防御上游 Release 本身被篡改；应用内自动更新的完整性也只认这份 `checksums.txt`。详见 [常见问题](FAQ)。

### Docker socket 权限

**启动后顶栏显示「○ 未连接」、且底部状态栏提示 `permission denied while trying to connect to the Docker daemon socket` 时，是当前用户没有 socket 权限**——把用户加入 `docker` 组并**重新登录**（或重启）：

```bash
sudo usermod -aG docker $USER
```

验证：新开一个终端执行 `docker ps` 不再需要 sudo 即可。

### 应用内自动更新

**deb 安装的版本可直接在应用内更新**，无需再手动下载 deb：顶栏「盒子」图标 → 检查更新 → 立即更新，授权 `pkexec` 后调用 `dpkg -i` 安装新包；裸二进制版本则在安装目录可写时原子自替换。

| 关注点 | 说明 |
|--------|------|
| 更新发现 | **静态清单三级回退**（`releases/latest/download/version.json` → jsDelivr `@master` → `api.github.com`）；清单只广播版本号，完整性只认同一 Release 的 `checksums.txt`（SHA-256），清单与校验文件冲突即拒绝安装 |
| 设置页开关 | 三个开关：启动时检查 / 自动下载并安装 / 安装后自动重启（默认开启，持久化到 `config.json`） |
| 环境依赖 | 需要系统 `curl`；deb 自动安装需要 `pkexec`（桌面 polkit 授权代理） |
| 完整性边界 | 更新包只做 SHA-256 校验，**没有代码签名**；开发构建 / 非 Linux / 无桌面 polkit 的环境只提示并引导到下载页 |
| 点了没反应 | 见 [常见问题](FAQ)：授权框不弹多半是缺桌面 polkit 授权代理 |

## 4. 源码构建与手工安装

**需要 Rust stable（edition 2021，MSRV 1.99；`rust-toolchain.toml` 固定 stable 通道）**，并先装常见构建依赖。Debian / Ubuntu 上：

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

Gitee 站点：`git clone https://gitee.com/pengtang1024/docker-panel.git`。

发布 profile 已开启 `opt-level="z"` + LTO + `codegen-units=1` + `panic="abort"` + strip，当前二进制约 **13MB**。

### 手工安装到系统

**编译产物不会自己进 PATH**，需要手动把二进制、图标、desktop 入口装到系统目录：

```bash
sudo install -m 755 target/release/docker-panel /usr/local/bin/docker-panel
sudo install -Dm 644 packaging/docker-panel.svg /usr/share/icons/hicolor/scalable/apps/docker-panel.svg
sudo install -Dm 644 packaging/docker-panel.desktop /usr/share/applications/docker-panel.desktop
update-desktop-database /usr/share/applications 2>/dev/null || true
```

对应的**卸载命令**（手工安装专用；deb 安装走 §7 的 `dpkg -r`）：

```bash
sudo rm -f /usr/local/bin/docker-panel \
  /usr/share/applications/docker-panel.desktop \
  /usr/share/icons/hicolor/scalable/apps/docker-panel.svg
update-desktop-database /usr/share/applications 2>/dev/null || true
# 可选：删除界面状态文件（删掉即回默认，见 docs/configuration.md）
rm -f "${XDG_CONFIG_HOME:-$HOME/.config}/docker-panel/config.json"
```

贡献者向的构建 / 代码检查 / UI 截图验收流程见主仓 [CONTRIBUTING.md（GitHub）](https://github.com/pengtang1024/docker-panel/blob/develop/CONTRIBUTING.md) / [（Gitee）](https://gitee.com/pengtang1024/docker-panel/blob/develop/CONTRIBUTING.md)，此处不重复。

## 5. Wayland 显示

**程序在 Wayland 下显式设置 `xdg_app_id = docker-panel`**，让 GNOME Shell 把窗口匹配到 `docker-panel.desktop`，**Dock 因此能正确识别应用图标**，而不是显示成「未识别程序」。

窗口截图排障见 [常见问题](FAQ)；开发者做 UI 验收的截图流程见上节链接的 CONTRIBUTING.md。

## 6. 其它 Linux 发行版（源码构建 + 手工安装）

**官方目前只产 amd64 deb**；Fedora / RHEL、Arch、openSUSE 请走 §4 的源码构建 + §4.1 手工安装。等价系统依赖如下（**包名为等价映射，按发行版实际仓库调整，非实测**）：

| 发行版 | 等价依赖安装命令 |
|--------|------------------|
| Debian / Ubuntu | `apt install build-essential pkg-config libfontconfig1-dev libxkbcommon-dev libwayland-dev` |
| Fedora / RHEL | `dnf install gcc make pkgconf-pkg-config fontconfig-devel libxkbcommon-devel wayland-devel` |
| Arch | `pacman -S base-devel pkgconf fontconfig libxkbcommon wayland` |

**暂不提供** rpm / AUR / AppImage / Flatpak / snap 包；这些发行版用户需用 §4.1 的手工安装与卸载命令自行维护二进制、desktop 与图标。源码理论上可交叉编译到 macOS / Windows，但两平台未验证，自动更新与 deb 安装仅 Linux（见 §1）。

## 7. 卸载与配置

**卸载只删程序本体**——Docker Panel 不常驻后台、不注册系统服务，卸载后只剩一个界面状态文件。

| 安装方式 | 卸载做法 |
|----------|----------|
| deb（§3） | `sudo dpkg -r docker-panel` |
| 手工（§4.1） | 执行 §4.1 的卸载命令（删除二进制 / desktop / 图标 + `update-desktop-database`） |

```text
$XDG_CONFIG_HOME/docker-panel/config.json   # 未设置 XDG_CONFIG_HOME 时为 ~/.config/docker-panel/config.json
```

里面只记主题 / 视图 / 筛选 / 排序 / 搜索词 / 日志跟随 / 台账收起分组 / 三个资源列表各自的排序 / 三个自动更新开关等 15 个字段，删不删都行。**15 个字段的全表、默认值、取值范围、示例 JSON、删除即重置**见主仓 [docs/configuration.md（GitHub）](https://github.com/pengtang1024/docker-panel/blob/develop/docs/configuration.md) / [（Gitee）](https://gitee.com/pengtang1024/docker-panel/blob/develop/docs/configuration.md)。

## 8. 单实例

**同一用户只允许一个 GUI 实例**：再次启动会提示已有实例运行并以非 0 退出，同时向已有实例发一次前置请求。

窗口前置只是**尽力而为**，GNOME Wayland 下窗口通常不会自动到前台，需从面板坞 / 任务栏切换。`--version` / `-V` / `--help` 在拿单实例锁之前处理，详见 [使用指南](Usage) 与 [常见问题](FAQ)。

---

| ◀ 上一页 | 文档地图 | 下一页 ▶ |
|----------|----------|----------|
| [首页](Home) | [文档地图](_Sidebar) | [使用指南](Usage) |
