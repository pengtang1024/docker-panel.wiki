# 使用指南

Docker Panel 的界面布局：**顶栏**（品牌 + 搜索 + Docker 连接状态）+
**左侧 Tab 区**（容器 / 镜像列表）+ **右侧 TabWidget**（详情 / 日志面板）+
**底部状态栏**。

所有破坏性操作（删除容器、删除镜像、清理）都会二次确认。

## 1. 容器 Tab

### 列表

每行显示：运行状态指示灯（🟢 运行中 / ⚪ 已停止）、短 ID、名称、镜像、状态文本。

### 行内操作按钮

| 按钮 | 作用 | 说明 |
|------|------|------|
| ▶ / ⏹ | 启动 / 停止 | 运行中容器显示 ⏹，已停止容器显示 ▶ |
| ⟳ | 重启 | 对运行中容器执行重启 |
| 🗑 | 删除 | 弹出二次确认，`force=true` 强制删除 |
| 📜 | 查看日志 | 切到右侧日志面板，启动 follow_logs 实时流 |

### 搜索

顶栏搜索框**即时过滤**，匹配范围：容器 ID、名称、镜像名、状态文本。
回车或点刷新按钮手动刷新列表（平时 3 秒自动刷新）。

### 工具栏

| 按钮 | 作用 |
|------|------|
| ⏹ 停止全部 | 一键停止所有运行中的容器 |
| ⬇ 拉取镜像 | 打开 Pull 弹窗（见第 3 节） |
| 🧹 清理 | 打开 Cleanup 弹窗（见第 4 节） |

## 2. 右侧 TabWidget

### 详情面板（第一页）

选中容器后自动触发 `inspect`，展示 17 个字段：

| 字段 | 来源 |
|------|------|
| 容器 ID | `Id` |
| 名称 | `Name`（去掉前导 `/`） |
| 状态 | `State.Status`（running / exited / created / …） |
| 镜像 | `Config.Image` |
| 命令 | `Config.Cmd`（数组拼接） |
| 创建时间 | `Created` |
| 运行时长 | 计算得出 |
| 端口映射 | `HostConfig.PortBindings` / `NetworkSettings.Ports` |
| 挂载 | `Mounts` |
| 环境变量 | `Config.Env` |
| 工作目录 | `Config.WorkingDir` |
| 重启次数 | `RestartCount` |
| 网络模式 | `HostConfig.NetworkMode` |
| 资源限制 | `HostConfig.Memory` / `CpuShares` / … |
| 健康检查 | `State.Health` |
| 标签 | `Config.Labels`（键值对） |
| 驱动 | `Driver` |

切换容器会立即重新 inspect，旧数据不保留。

### 日志面板（第二页）

点行内 📜 按钮触发 `follow_logs`：

- 启动时先加载最后 **200 行**（`tail("200")`），随后实时跟随新日志；
- 环形缓冲 500 行，超出自动丢弃最旧行；
- 容器被删除或日志流关闭后停止更新；
- LogLine 会自动区分 StdOut / StdErr。

> 注意：Slint TabWidget 没有编程式切 Tab 的 API，点 📜 后需要手动点
> 右侧「日志」Tab 查看。这是已知限制。

## 3. Pull 弹窗

- 输入镜像规格，例如 `nginx:latest`、`redis:7`、`myregistry:5000/app:v1`；
- Docker API 实时显示分层下载进度；
- 完成后自动关闭弹窗并刷新镜像列表；
- 未指定 tag 时默认 `latest`。

## 4. Cleanup 弹窗

三个复选框可任意组合：

| 选项 | 等价命令 | 说明 |
|------|----------|------|
| 已停止容器 | `docker container prune` | 清理状态为 exited / created 的容器 |
| 悬空镜像 | `docker image prune` | 只清理 `<none>:<none>` |
| 所有未使用镜像 | `docker image prune -a` | **危险**——会删掉所有未被任何容器引用的镜像 |

执行后状态文本汇报清理结果。清理不可恢复。

## 5. 镜像 Tab

- 每行显示：短 ID、名称、tag、关联容器数、大小；
- 搜索框即时过滤（名称 / tag / ID）；
- 行内 🗑 删除按钮：被容器引用的镜像 Docker 会拒绝删除，错误信息会在状态栏显示。

## 6. 顶部与底部

**顶栏**：Docker 连接角标（● 已连接 / ○ 未连接）+ 容器数量。

**底部状态栏**：显示最近一次操作结果（如「已停止容器 xxx」「拉取 nginx:latest 成功」）。
