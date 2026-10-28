# SSH MCP Server

<p align="center">
  <img src="https://img.shields.io/badge/Go-1.25-00ADD8.svg" alt="Go 1.25"/>
  <img src="https://img.shields.io/badge/MCP-Protocol-purple.svg" alt="MCP Protocol"/>
  <img src="https://img.shields.io/badge/mcp--go-v0.55.1-blue.svg" alt="mcp-go v0.55.1"/>
  <img src="https://img.shields.io/badge/SSH-Remote-4D4D4D.svg" alt="SSH"/>
  <img src="https://img.shields.io/badge/SFTP-Transfer-2E8B57.svg" alt="SFTP"/>
  <img src="https://img.shields.io/badge/SQLite-Storage-003B57.svg" alt="SQLite"/>
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT License"/>
  <a href="https://github.com/bubua12/ssh-mcp-server/releases"><img src="https://img.shields.io/github/v/release/bubua12/ssh-mcp-server?color=brightgreen&label=Release" alt="Latest Release"/></a>
</p>

通过 SSH 连接远程 Linux 服务器的 MCP Server，为 AI Agent（Claude Code / Claude Desktop / Cursor / Cherry Studio / 自建 Agent 平台）赋予全方位的远程运维与诊断能力。

- **双传输模式**：`stdio`（客户端本地直接拉起子进程）+ `Streamable HTTP`（远程 / K8s / 容器服务化部署）
- **Web 管理后台（`/admin`）**：在浏览器里维护主机、加密凭据、命令安全策略和命令历史，增删改即时生效——**完全免重启，彻底告别手写 YAML 配置文件**
- **凭据全流程强加密托管**：SSH 用户名、密码、私钥、口令采用 AES-256-GCM 强加密持久化；主机只引用凭据，换密码只改一处；页面、API、AI 工具全程不返回任何明文
- **多服务器管理与热同步**：同时管理多台主机，页面改动即时热同步到底层 SSH 连接池，支持连通性测试、健康检查、断线自动重连与默认主机设置
- **智能命令与脚本执行**：单命令 + 多行 Bash 脚本执行，覆盖探活与执行的全链路超时保护；输出完整返回不截断，数据库存储自动截断留痕
- **三层安全策略与人工确认（MCP Elicitation）**：黑名单硬拦截、白名单限制、高危命令向客户端弹出原生确认对话框，必须由用户本人批准方可执行（AI 无法自行批准）
- **故障现场处理记录（Records）**：在命令历史中支持拖拽框选、连选、批量删除，支持一键将历史命令整理归纳为标准排障复盘记录，自动提取快照并导出为 Markdown
- **SSH 端口转发隧道**：动态创建/列出/关闭 Local 与 Remote 端口转发隧道
- **SFTP 文件传输**：上传/下载远程纯文本文件（配置、脚本等），超限保护

---

## 快速下载

前往 [Releases 页面](https://github.com/bubua12/ssh-mcp-server/releases) 获取各平台最新预编译单二进制可执行文件（开箱即用，无需安装 Go 运行环境）：

| 平台 / 架构 | 二进制文件名 | 说明 |
|---|---|---|
| **macOS (Apple Silicon)** | `ssh-mcp-server-darwin-arm64` / `ssh-mcp-server` | M1 / M2 / M3 / M4 / M5 Mac 推荐 |
| **macOS (Intel)** | `ssh-mcp-server-darwin-amd64` | Intel Mac 推荐 |
| **Linux (x86_64 / amd64)** | `ssh-mcp-server-linux` / `ssh-mcp-server-linux-amd64` | Linux 服务器 / 容器环境 |
| **Windows (x86_64 / amd64)** | `ssh-mcp-server.exe` / `ssh-mcp-server-windows-amd64.exe` | Windows 桌面客户端 |

> **macOS 首次运行提示已损坏或安全拦截？**
> 可在终端执行：`xattr -dr com.apple.quarantine /path/to/ssh-mcp-server` 并赋予执行权限 `chmod +x /path/to/ssh-mcp-server`。

---

## 快速配置与接入

### 1. Claude Code

**方式 A：Stdio 模式（推荐本地直接拉起）**

```bash
claude mcp add ssh-mcp /path/to/ssh-mcp-server -- \
  TRANSPORT=stdio \
  DATA_DIR=~/.ssh-mcp-server/data
```

启动后用浏览器打开 **`http://127.0.0.1:8090/admin`** 添加凭据和主机即可！

**方式 B：HTTP 模式（连接已在后台或远程运行的服务）**

```bash
claude mcp add ssh-mcp http://localhost:18090/mcp --transport http --header "Authorization: Bearer your-api-key"
```

---

### 2. Claude Desktop (`claude_desktop_config.json`)

配置文件路径：
- macOS：`~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows：`%APPDATA%\Claude\claude_desktop_config.json`

**Stdio 模式配置：**

```json
{
  "mcpServers": {
    "ssh-mcp-server": {
      "command": "/path/to/ssh-mcp-server",
      "env": {
        "TRANSPORT": "stdio",
        "DATA_DIR": "/path/to/data",
        "API_KEY": "your-web-key"
      }
    }
  }
}
```

> **提示**：
> - stdio 模式通过标准输入/输出流通信，客户端无需也不能配置 HTTP 请求头；
> - `API_KEY` 仅用于保护后台自动启动的 Web 管理后台（`http://127.0.0.1:8090/admin`），访问时先输入该 Key 登录。

---

### 3. Cursor (`.cursor/mcp.json` 或 Settings → MCP)

```json
{
  "mcpServers": {
    "ssh-mcp-server": {
      "command": "/path/to/ssh-mcp-server",
      "args": [],
      "env": {
        "TRANSPORT": "stdio",
        "DATA_DIR": "/path/to/data"
      }
    }
  }
}
```

---

### 4. Cherry Studio

- **协议**：`stdio`
- **命令**：填写可执行文件绝对路径（如 `/Users/xxx/bin/ssh-mcp-server` 或 `D:\tools\ssh-mcp-server.exe`）
- **环境变量**：
  - `TRANSPORT` = `stdio`
  - `DATA_DIR` = 数据持久化目录绝对路径

---

### 5. HTTP / 容器服务化部署

适合部署在运维跳板机、Docker 容器或 Kubernetes 集群中供多人或 Agent 平台使用：

**Docker 单命令启动：**

```bash
docker run -d \
  --name ssh-mcp-server \
  --restart always \
  -p 18090:18090 \
  -v /opt/ssh-mcp/data:/app/data \
  -e TRANSPORT=http \
  -e LISTEN_PORT=18090 \
  -e VIEWER_BIND=0.0.0.0 \
  -e API_KEY=my-secure-token-123456 \
  registry.cn-hangzhou.aliyuncs.com/bubua12/ssh-mcp-server:v2.0.0
```

> ⚠️ **重要**：`/app/data` 必须挂载持久卷（存储 SQLite 管理库与主密钥）；`VIEWER_BIND=0.0.0.0` 时务必设置 `API_KEY`，未设置时管理后台会自动降级为只读保护。

**客户端 HTTP 配置：**

```json
{
  "mcpServers": {
    "ssh-mcp-server": {
      "url": "http://your-server-ip:18090/mcp",
      "headers": {
        "Authorization": "Bearer my-secure-token-123456"
      }
    }
  }
}
```

---

## Web 管理后台（`/admin`）

服务启动后，浏览器打开 **`http://127.0.0.1:18090/admin`**（stdio 模式默认 **`http://127.0.0.1:8090/admin`**）。配置了 `API_KEY` 时先在 `/login` 登录。

| 页面 | 核心功能 |
|---|---|
| **概览** | 主机在线概览（前 5 台快照）、最近失败命令、加密/登录认证/命令安全策略运行状态 |
| **主机** | 添加、编辑、停用、删除主机；测试连接、重连、设为默认主机；每台主机直接关联一条托管凭据；长列表自动分页 |
| **凭据** | 新建、编辑、删除凭据；支持 **SSH 密码认证** 与 **SSH 私钥认证**（PEM / OpenSSH + 可选 Passphrase）；被引用的凭据受删除保护 |
| **安全策略** | 可视化维护全局黑名单、白名单、人工确认规则及 sudo 细粒度控制，保存即时生效，无需重启 |
| **命令历史** | 审计 AI Agent 执行的每条命令，支持按服务器、客户端、时间范围及关键词搜索，支持拖拽框选、反选与批量物理删除 |
| **处理记录** | 将现场故障处理命令一键整理成标准化 Markdown 记录，自动生成操作说明初稿，快照固化持久保存，支持导出与复盘 |

### 快速开始三步法：
1. **录入凭据**：点击「新建凭据」，输入名称、用户名，选择「密码」或「私钥」并填入密钥/密码；
2. **添加主机**：点击「添加主机」，输入主机名称（**即 AI 工具中的 `server` 参数**）、IP/域名、SSH 端口，选择对应凭据并「测试连接」，保存；
3. **开始对话**：第一台主机自动成为默认主机，直接向 AI 发送指令即可！

---

## 凭据加密与主密钥

- **强加密存储**：SSH 用户名、密码、私钥、口令各自采用 AES-256-GCM 加密后落库 `admin.db`（SQLite，权限 0600），库内零明文。
- **内存即用即弃**：连接池仅保存现场取密函数，拨号时按需解密，使用完毕立即销毁，明文不驻留内存，绝不上报日志。
- **全链路保密**：管理页面、REST API 与所有 AI 工具接口绝不回传密码或私钥明文。
- **主密钥机制**：加密使用的 32 字节主密钥不存库，优先级为：`MASTER_KEY` 环境变量 > `MASTER_KEY_FILE` > 首次启动在 `<DATA_DIR>/master.key` 自动生成。

---

## 工具列表（15 个 Tools）

### 1. 连接管理（4 个）
- `health_check`：健康检查，列出所有已连接服务器的状态。
- `reconnect_server`：使用已存凭据重新连接指定服务器（断线自动恢复）。
- `list_servers`：列出所有已配置的服务器清单及当前连接状态。
- `health_check_detail`：查看详细健康指标（重连次数、最后探活时间）。

### 2. 命令执行（2 个）
- `exec_command`：在指定服务器执行单行命令（支持超时控制、全量输出、安全策略拦截）。
- `exec_script`：在指定服务器执行多行 Bash 脚本，适合复杂自动化编排。

### 3. 文件操作（2 个）
- `upload_file`：上传纯文本内容到远程服务器文件路径（配置、脚本等）。
- `download_file`：从远程服务器下载纯文本文件（单文件上限 100MB，超限报错拦截，防止刷爆上下文）。

### 4. 审计与历史（2 个）
- `history_list`：查询历史执行命令列表（支持按服务器过滤）。
- `history_get`：根据 ID 获取某条记录的详细信息与完整终端输出。

### 5. 命令安全策略（1 个）
- `security_check`：模拟演练（Dry-run）检测命令是否会被安全策略拦截或触发审核。

### 6. SSH 隧道管理（4 个）
- `tunnel_create`：创建 SSH 端口转发隧道（支持 Local 本地映射与 Remote 远程暴露）。
- `tunnel_list`：列出当前所有活跃隧道及端口映射状态。
- `tunnel_close`：关闭指定的端口转发隧道。
- `tunnel_close_all`：一键关闭所有活跃隧道。

### 7. 原生人工确认（MCP Elicitation）
命中安全策略 review 规则的命令会通过 MCP Elicitation 直接向客户端弹出原生交互确认框，由**用户本人手动点击批准或拒绝**，AI 无法自行批准。

`REVIEW_MODE` 支持三种行为：
- `elicitation`（默认）：向客户端弹出确认对话框，用户批准后方可执行。
- `allow`：不发起弹窗直接放行留痕（记录 `auto_allow`，适用于上层已有审批流程的 Agent 平台）。
- `block`：视同黑名单直接拦截拒绝。

---

## 环境变量一览表

### 网络与传输
| 环境变量 | 默认值 | 说明 |
|---|---|---|
| `TRANSPORT` | `http` | 传输协议：`stdio`（客户端子进程）或 `http`（Streamable HTTP 远程服务） |
| `LISTEN_PORT` | `18090` | HTTP 模式服务监听端口 |
| `VIEWER_BIND` | `127.0.0.1` | HTTP 监听地址。监听 `0.0.0.0` 时供局域网/公网访问，**务必设置 `API_KEY`** |
| `VIEWER_PORT` | `8090` | 仅 stdio 模式下后台自动启动的 Web 管理后台端口 |
| `API_KEY` | *(空)* | API 访问凭据。HTTP 模式保护 `/mcp` 与 `/admin`；stdio 模式保护后台 Web 登录 |
| `WEB_SESSION_TTL` | `24h` | Web 登录 Cookie 会话有效期 |

### 存储与主密钥
| 环境变量 | 默认值 | 说明 |
|---|---|---|
| `DATA_DIR` | `~/.ssh-mcp-server/data/` | 管理库 `admin.db` 与自动生成的 `master.key` 存放目录（容器务必持久化） |
| `MASTER_KEY` | *(空)* | 32 字节主密钥（Hex / Base64 或任意口令），生产环境推荐用 K8s Secret 注入 |
| `MASTER_KEY_FILE` | *(空)* | 存放主密钥的文件路径 |

### 命令历史与生命周期
| 环境变量 | 默认值 | 说明 |
|---|---|---|
| `HISTORY_DIR` | `~/.ssh-mcp-server/history/` | 命令历史 SQLite 数据库存储目录（`history.db`） |
| `HISTORY_CLEANUP` | `true` | 是否启用历史自动清理；设为 `false` 则永久留痕 |
| `HISTORY_RETAIN_DAYS` | `30` | 历史记录按时间保留天数 |
| `HISTORY_MAX_RECORDS` | `0` | 历史总条数封顶限制（`0` 表示不限制） |
| `HISTORY_CLEANUP_INTERVAL` | `24h` | 后台定时清理周期 |

### 安全策略与健康探活
| 环境变量 | 默认值 | 说明 |
|---|---|---|
| `REVIEW_MODE` | `elicitation` | 审核命令处理方式：`elicitation`（弹窗确认）/ `allow`（放行留痕）/ `block`（直接拦截） |
| `HEALTH_CHECK_ENABLED` | `true` | 是否启用连接健康探活与自动重连 |
| `HEALTH_CHECK_INTERVAL` | `60` | 健康检查探活周期（秒） |
| `HEALTH_CHECK_MAX_RETRIES` | `5` | 连续重连失败上限；达到后暂停后台重试以保护网络 |

---

## 典型对话场景

- *"帮我检查一下 prod-web 主机的磁盘使用率与内存占用情况"* （未传 server 时默认使用设定的默认主机）
- *"在 dev-api 主机上查看 nginx 服务的运行状态，如果退出了请重新启动"*
- *"将本地的配置文件内容写入到 prod-db 主机的 `/etc/mysql/my.cnf`"*
- *"通过 SSH 本地隧道将内网 10.0.0.50 主机的 Redis 6379 端口映射到本地的 16379"*
- *"检索今天在所有主机上执行过的所有失败命令，帮我分析排查原因"*
- *"把刚才这 5 步重启和排查步骤整理成一份故障现场处理记录"*

---

## License

[MIT License](LICENSE)
