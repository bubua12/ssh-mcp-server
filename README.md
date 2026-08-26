# SSH MCP Server

<p align="center">
  <img src="https://img.shields.io/badge/Go-1.25-00ADD8.svg" alt="Go 1.25"/>
  <img src="https://img.shields.io/badge/MCP-Protocol-purple.svg" alt="MCP Protocol"/>
  <img src="https://img.shields.io/badge/mcp--go-v0.55.1-blue.svg" alt="mcp-go v0.55.1"/>
  <img src="https://img.shields.io/badge/SSH-Remote-4D4D4D.svg" alt="SSH"/>
  <img src="https://img.shields.io/badge/SFTP-Transfer-2E8B57.svg" alt="SFTP"/>
  <img src="https://img.shields.io/badge/SQLite-Storage-003B57.svg" alt="SQLite"/>
  <a href="https://github.com/bubua12/ssh-mcp-server/releases"><img src="https://img.shields.io/github/v/release/bubua12/ssh-mcp-server?color=brightgreen&label=Release" alt="Latest Release"/></a>
</p>

通过 SSH 连接远程 Linux 服务器的 MCP Server，为 AI Agent（Claude Code / Claude Desktop / Cursor / VS Code 等）赋予全方位的远程运维与诊断能力。

- **双传输模式**：`stdio`（客户端本地直连拉起）+ `Streamable HTTP`（远程 / K8s / 容器集群部署）
- **多服务器管理**：连接池管理、运行时动态添加、连接健康检查与自动重连
- **命令与脚本执行**：单命令 / 多行 Bash 脚本执行、超时保护、输出自动截断与完整日志存储
- **SFTP 文本文件传输**：远程文件上传、下载与配置查看
- **SQLite 命令审计与历史**：本地持久化留痕、独立 Web 历史查看器（`GET /history`）
- **三层安全策略与人工确认**：黑名单硬拦截、白名单限制、高危命令 MCP Elicitation 客户端人工弹窗确认（AI 无法自行批准）
- **SSH 端口转发隧道**：动态创建/列出/关闭 Local 与 Remote 端口转发隧道

---

## 快速下载

前往 [Releases 页面](../../releases) 获取最新预编译单二进制文件（开箱即用，无需 Go 运行环境）：

| 平台 / 架构 | 二进制文件名 | 说明 |
|------------|-------------|------|
| **macOS (Apple Silicon)** | `ssh-mcp-server-darwin-arm64` / `ssh-mcp-server` | M1/M2/M3/M4/M5 Mac 推荐 |
| **Linux (x86_64 / amd64)** | `ssh-mcp-server-linux` / `ssh-mcp-server-linux-amd64` | Linux 服务器 / 容器 |
| **Windows (x86_64 / amd64)** | `ssh-mcp-server.exe` | Windows 桌面客户端 |

> **macOS 首次运行提示安全拦截？**
> 可在终端执行：`xattr -dr com.apple.quarantine /path/to/ssh-mcp-server` 并赋予执行权限 `chmod +x /path/to/ssh-mcp-server`。

---

## 客户端配置指南

### 1. Claude Code

**方式 A：Stdio 模式（推荐本地直接运行）**

```bash
claude mcp add ssh-mcp /path/to/ssh-mcp-server -- \
  TRANSPORT=stdio \
  SSH_SERVERS_FILE=/path/to/servers.yaml
```

**方式 B：HTTP 模式（连接已在后台或远程运行的服务）**

```bash
claude mcp add ssh-mcp http://localhost:18090/mcp --transport http --header "Authorization: Bearer your-api-key"
```

---

### 2. Claude Desktop (`claude_desktop_config.json`)

**Stdio 模式（推荐）：**

- macOS 路径：`~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows 路径：`%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "ssh-mcp": {
      "command": "/Users/yourname/bin/ssh-mcp-server",
      "env": {
        "TRANSPORT": "stdio",
        "SSH_SERVERS_FILE": "/Users/yourname/.ssh-mcp-server/servers.yaml",
        "API_KEY": "your-web-viewer-key"
      }
    }
  }
}
```

> **提示**：Stdio 模式下，`API_KEY` 用于保护后台自动启动的 Web 查看器（`http://127.0.0.1:8090`），客户端与 stdio 进程通信无需 HTTP Header。

---

### 3. Cursor (`.cursor/mcp.json` 或 Settings → MCP)

```json
{
  "mcpServers": {
    "ssh-mcp": {
      "command": "/path/to/ssh-mcp-server",
      "args": [],
      "env": {
        "TRANSPORT": "stdio",
        "SSH_SERVERS_FILE": "/path/to/servers.yaml"
      }
    }
  }
}
```

---

### 4. HTTP / 容器服务化部署

适合在运维跳板机、Docker 或 Kubernetes 中作为公共 MCP 服务运行：

```bash
# 启动 HTTP 模式
TRANSPORT=http \
API_KEY=my-secure-token \
LISTEN_PORT=18090 \
SSH_SERVERS_FILE=/etc/ssh-mcp/servers.yaml \
./ssh-mcp-server
```

**客户端配置（支持 HTTP 传输）：**

```json
{
  "mcpServers": {
    "ssh-mcp": {
      "url": "http://your-server-ip:18090/mcp",
      "headers": {
        "Authorization": "Bearer my-secure-token"
      }
    }
  }
}
```

---

## 配置文件 `servers.yaml`

在同级目录或指定路径创建 `servers.yaml`（参考 [`servers.yaml.example`](./servers.yaml.example)）：

```yaml
default: prod

servers:
  dev:
    host: 192.168.1.100
    port: 22
    user: root
    key_path: ~/.ssh/id_rsa

  prod:
    host: 10.0.0.50
    port: 22
    user: deploy
    key_path: ~/.ssh/deploy_key

# 安全与人工审核策略
security:
  allow_sudo: false

  # 黑名单（高危指令绝对拦截，人工批准也无法执行）
  blacklist_prefixes:
    - "rm -rf /"
    - "dd if=/dev/zero"
    - "mkfs"
    - "shutdown"
    - "reboot"

  # 人工确认规则（命中后向客户端弹出确认对话框，用户批准后方可执行）
  review_timeout: 120
  review_prefixes:
    - "systemctl restart"
    - "systemctl stop"
    - "docker rm"
    - "docker stop"
    - "kill"
```

---

## 工具列表（17 个 Tools）

| 类别 | 工具名 | 功能说明 |
|------|--------|----------|
| **连接管理** | `health_check` | 检查所有已连接服务器的在线状态 |
| | `add_server` | 运行时动态添加新 SSH 连接（支持密码/私钥） |
| | `reconnect_server` | 重新连接指定服务器（无需重新输入凭据） |
| | `list_servers` | 查看所有服务器配置清单与当前状态 |
| | `health_check_detail` | 查看详细连接健康指标（重连次数、最近探活时间） |
| **命令执行** | `exec_command` | 执行单行命令（支持超时、输出截断与安全策略） |
| | `exec_script` | 执行多行复杂 Bash 脚本 |
| **文件传输** | `upload_file` | 上传纯文本内容到远程服务器路径 |
| | `download_file` | 从远程服务器下载纯文本文件内容 |
| **审计历史** | `history_list` | 查询历史执行命令列表（支持按服务器过滤） |
| | `history_get` | 获取指定 ID 命令的完整标准输出与标准错误 |
| | `history_clear` | 清理历史记录 |
| **安全策略** | `security_check` | 模拟演练（Dry-run）检测命令是否会被拦截或审核 |
| **SSH 隧道** | `tunnel_create` | 创建本地（local）或远程（remote）端口转发隧道 |
| | `tunnel_list` | 列出当前所有活跃隧道及端口映射 |
| | `tunnel_close` | 关闭指定端口转发隧道 |
| | `tunnel_close_all` | 一键关闭所有活跃隧道 |

---

## 环境变量一览

| 环境变量 | 默认值 | 作用说明 |
|----------|--------|----------|
| `TRANSPORT` | `http` | 传输方式：`stdio` 或 `http` |
| `LISTEN_PORT` | `18090` | HTTP 模式服务监听端口 |
| `API_KEY` | *(空)* | API 认证 Key。HTTP 模式下保护 `/mcp` 端点；stdio 模式下保护 Web 历史查看器 |
| `SSH_SERVERS_FILE` | `servers.yaml` | 服务器配置文件路径 |
| `SSH_DEFAULT_HOST` | *(空)* | 单机快速模式：默认服务器 IP/域名 |
| `SSH_DEFAULT_USER` | `root` | 单机快速模式：默认用户名 |
| `SSH_DEFAULT_KEY_PATH`| *(空)* | 单机快速模式：默认私钥路径 |
| `REVIEW_MODE` | `elicitation` | 审核行为：`elicitation`（客户端弹窗）/ `allow`（放行留痕）/ `block`（直接拦截） |
| `VIEWER_PORT` | `8090` | stdio 模式下 Web 历史查看器端口 |
| `HISTORY_DIR` | `~/.ssh-mcp-server/history/` | SQLite 数据库存储目录 |

---

## Web 历史查看器与 Landing Page

- 启动 HTTP 服务或 Stdio 模式自带 Web 服务后，浏览器访问 `http://127.0.0.1:8090` 或 `http://127.0.0.1:18090`：
  - **Landing Page (`GET /`)**：包含各 IDE / AI 客户端一键配置参数与内置 MCP Inspector 测试工具。
  - **History Page (`GET /history`)**：可视化搜索、过滤执行记录，支持深色/浅色主题切换。

---

## 常见对话场景示例

- *"帮我检查一下 dev 服务器的磁盘剩余空间和内存占用"*
- *"在 prod 服务器上检查 nginx 服务的运行状态，如果停止了请尝试重启"*
- *"将本地的配置内容上传到远程服务器 `/etc/myapp/config.yaml`"*
- *"帮我把 prod 服务器上的 Redis 6379 端口通过 SSH 本地隧道映射到本机的 16379 端口"*
- *"查询一下今天下午在 prod 服务器上执行过的所有命令历史"*

---

## License

MIT License.
