[English](./README.md) | 简体中文

# GrepBuddy

GrepBuddy（命令 `grepbuddy` / `gb`）是面向终端的编码智能体：在受控沙箱中执行命令，编辑前自动快照、随时回滚，并把 token 成本控制在可预期范围内。

## 核心特性

- **数据属于用户**：配置（TOML）、会话记录、记忆库（Markdown）全部是本机可读的普通文件，集中在 `~/.grepbuddy/`。在 GrepBuddy 里完成的任务，可给其它智能体校验、续写。
- **模型自由切换**：内置常用模型清单，`Tab` 弹窗即可切换；支持 OpenAI Chat Completions 兼容与 Anthropic 协议的私有/自建端点，不绑定单一厂商。
- **终端原生 TUI**：单二进制、零运行时依赖，支持内联（内容融入终端 scrollback）与全屏（应用内滚动）两种形态，自动适配 IDE 集成终端。
- **小巧轻量**：单二进制、无需安装运行时，安装包小、内存占用低，启动几乎无等待。
- **安全的命令执行**：命令在白名单/审批弹窗机制下运行，拿不准的操作先征得同意再执行；工作区写入支持审批档位（once / each / off）。
- **编辑可回滚**：文件编辑前自动快照，改动出问题一键回滚，敢让模型放手改。
- **上下文与成本可控**：自动上下文压缩、会话预算与 token 用量可见，长会话不失控。
- **MCP 工具扩展**：通过 `~/.grepbuddy/mcp.json` 接入 MCP 工具服务器，扩展检索与执行能力。
- **技能 / 命令 / 记忆**：`~/.grepbuddy/` 下的 skills、commands、rules、memory 目录即用户资产，斜杠命令直接调用；项目级记忆与用户级记忆分开管理。
- **会话持久化**：会话自动落盘，重启后可从历史会话恢复，模型 / 思考级别等元数据一并还原。
- **多实例并行工作**：可在多个终端同时启动任意多个 GrepBuddy 实例，并行处理不同任务；每个会话由跨进程文件锁保护，第二个实例打开同一会话时会被明确拒绝，不会互相覆盖数据。
- **升级 / 卸载一条命令**：`gb --update` 自动升级，`gb --uninstall` 干净卸载并清理 PATH；npm 安装则走 npm 生命周期。

> 本仓库仅发布编译产物、安装脚本与发行说明，不包含源代码。

## 安装

### 方式一：npm（推荐）

```bash
npm i -g @grepbuddy/code
```

### 方式二：一键脚本（macOS / Linux，GitHub）

```bash
curl -fsSL https://github.com/grepbuddy/grepbuddy-code/releases/latest/download/install.sh | sh
```

安装器会自动尝试 GitHub 和 Gitee 两个源：主源（GitHub）不可达时，版本查询、压缩包、校验和的每一步下载都会自动改用 Gitee 重试——适合 GitHub 访问不稳定的网络环境。

### 方式三：一键脚本（macOS / Linux，Gitee）

如果 GitHub 本身无法访问，请直接从 Gitee 起步——安装器随后从 Gitee 下载全部内容（必要时仍可回退 GitHub）：

```bash
# v0.7.40 为示例版本，请替换为 Releases 页面中的实际版本
curl -fsSL https://gitee.com/grepbuddy/grepbuddy-code/releases/download/v0.7.40/install.sh | sh
```

Unix 安装器会识别当前平台，下载对应压缩包，并把 `grepbuddy` 与短名 `gb` 装到 `~/.cargo/bin` 或 `~/.local/bin`，同时写入 `PATH`。

### 方式四：Windows（PowerShell 一键安装）

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://github.com/grepbuddy/grepbuddy-code/releases/latest/download/install.ps1 | iex"
```

Windows 同样支持自动回退：主源下载失败时，安装器自动改用另一个源重试。

固定版本（Gitee）：

```powershell
# v0.7.40 为示例版本，请替换为 Releases 页面中的实际版本
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://gitee.com/grepbuddy/grepbuddy-code/releases/download/v0.7.40/install.ps1 | iex"
```

也可下载 `grepbuddy-<version>-windows-x86_64.zip`，解压后双击 `install.cmd` 离线安装。

Windows 安装器默认装到 `%LOCALAPPDATA%\grepbuddy\bin`，自动写入当前用户 `PATH`（无需管理员权限、无需 Git Bash）；支持 `-Prefix D:\bin`、`-NoPath`、`-Uninstall`，安装后可用 `-Prefix .` 装到当前目录。

## 快速开始

```bash
gb --version          # 查看版本
gb                    # 启动交互界面
gb --help             # 查看全部参数
```

首次使用需要配置模型与 API Key。首次启动会在 `~/.grepbuddy/` 下生成配置目录与 `config.toml`，其中已预填全部内置模型条目（`id`、`name`，`api_key` 默认为空）。只需在要用的模型条目中填入 `api_key` 即可生效，`name` 可自由修改：

```toml
# ~/.grepbuddy/config.toml
[[models]]
id = "deepseek-v4-flash"
name = "DeepSeek"
api_key = "sk-..."
```

- 未配置的模型保持 `api_key = ""` 即可，不需要删除。
- 交互界面按 Tab 打开模型选择弹窗；选中未配置 key 的模型会提示粘贴 key，并自动写入配置。
- 也可以在 `~/.grepbuddy/config.toml` 顶层临时切换：`model = "<model-id>"`。

### 使用私有 / 自建模型

支持接入内置清单之外的模型或私有端点（OpenAI Chat Completions 兼容；Anthropic 协议需设 `api = "anthropic-messages"`）。在 `~/.grepbuddy/config.toml` 追加一条 `[[models]]`：

```toml
[[models]]
id = "my-private-model"            # 请求体中的 model 字段
name = "私有模型"                   # 显示名，可省略（缺省同 id）
base_url = "http://192.168.1.10:8000/v1/"
api_key = "sk-..."                 # 明文密钥（推荐）；也可改用 api_key_env 指定环境变量
# api_key_env = "MY_API_KEY"       # 与 api_key 二选一，api_key 优先
context_window = 128000            # 可选，缺省 128K
```

- 无认证的本地服务（如 Ollama / vLLM）可填占位值：`api_key = "dummy"`。
- 用私有网关转发内置模型时，可写同 `id` 条目覆盖内置端点，其余规格（上下文窗口等）自动继承内置表。
- 保存后重启或在模型选择弹窗中选中即可使用。

## 使用

启动 `gb` 后进入交互界面，在输入框描述任务后按 `Enter` 提交；任务运行期间 `Enter` 只换行（不提交）。`Ctrl+G`（Windows 默认 `Alt+G`）依次关闭浮层 / 清除选区 / 中止当前任务；`Ctrl+D` 退出。

### 配置模型与 API Key

1. 按 `Tab` 把焦点切到状态栏的模型名（Tab 循环 模型 → 思考级别 → 输入框，`Shift+Tab` 反向且直接落在思考级别），按 `Enter` 打开模型选择弹窗。
2. 用 `↑` / `↓` 选择模型，或直接输入关键字筛选；筛选框为空时按 `e` 可编辑当前模型的 API Key。
3. 选中未配置 key 的模型会弹出密钥输入框，粘贴 key 后回车，自动写入 `~/.grepbuddy/config.toml` 并切换到该模型。

也可以直接编辑 `~/.grepbuddy/config.toml` 里对应 `[[models]]` 条目的 `api_key`。

### 设置思考水平

思考级别支持 `off` / `low` / `high` / `max` / `auto`：

- 交互界面：按 `Shift+Tab` 把焦点切到状态栏的 `thinking: 值`，按 `Enter` 循环切换（立即生效并写回配置）。
- 配置文件：在 `~/.grepbuddy/config.toml` 顶层设置 `thinking = "high"`。

### 内部命令

输入 `/` 弹出命令补全浮层（`↑` / `↓` 选择，`Tab` 补全，`Enter` 执行）：

| 命令 | 说明 |
|---|---|
| `/help` | 显示帮助与快捷键 |
| `/new-session` | 开启新会话（不继承当前上下文；旧会话仍可用 `/sessions` 切回） |
| `/sessions` | 切换历史会话（选中后回填该会话对话） |
| `/model [模型id]` | 切换模型；不带参数弹出选择浮层，带参数直接切换 |
| `/screen [inline\|fullscreen]` | 切换交互形态（内联 ↔ 全屏） |
| `/open <类名\|方法名>` | 按符号跳转到文件（如 `/open HotelSupplierEnum`） |
| `/skills` | 查看已加载的 skill 并执行选中项 |
| `/goal <目标> [/r 回合数]` | 设置长期目标并自动推进；`/goal stop` 停止 |
| `/user_memory` | 查看用户记忆（文件路径 + 分区条目） |
| `/project_memory` | 查看项目记忆（文件路径 + 分区条目） |
| `/update` | 检查并升级到最新版本 |

除内置命令外，`<项目根>/.grepbuddy/commands/*.md`（或 `~/.grepbuddy/commands/*.md`）的文件名即命令名，用 `/<名字>` 调用；`~/.grepbuddy/skills/<名字>/SKILL.md`（或项目级 `.grepbuddy/skills/`）同样用 `/<名字>` 调用，也可由模型按描述自动选用。

## 常用参数

| 参数 | 说明 |
|---|---|
| `--max-tokens <n>` | 最大输出 token |
| `--cwd <dir>` | 工作目录（默认当前目录） |
| `--inline` / `--fullscreen` | 强制内联 / 全屏渲染形态 |
| `--update` | 检查并升级到最新版本后退出 |
| `--uninstall` | 卸载当前安装（npm 安装会提示使用 npm 卸载） |

模型、API Key、MCP 配置等运行配置统一在 `~/.grepbuddy/config.toml` 中设置。

## 支持平台

- macOS arm64 / x64（最低 macOS 11 Big Sur）
- Linux x64 / arm64（glibc ≥ 2.17，即 CentOS 7 / Ubuntu 16.04 及以上；实际以构建机的 glibc 为准，见发版文档）
- Windows x64（Windows 10 1809+ / Server 2019+；安装器需 PowerShell 5.1+）

其他平台（如 Windows ARM64、musl 静态链接 Linux）将在后续发布。

## 更新与卸载

```bash
gb --update                                       # 检查并升级到最新 Release
gb --uninstall                                    # 卸载二进制并清理 PATH
npm uninstall -g @grepbuddy/code                  # 若通过 npm 安装
```

## 发行资产

每个 Release 包含：

- `grepbuddy-<version>-<platform>.tar.gz` — 预编译二进制 + 安装器 + 第三方许可清单（macOS / Linux）
- `grepbuddy-<version>-windows-x86_64.zip` — 离线安装包（`grepbuddy.exe` + `install.ps1` + `install.cmd`）
- `install.sh` — Unix 单文件安装器
- `install.ps1` / `install.cmd` — Windows 单文件安装器（PowerShell 一键安装 / 双击安装）
- `*.sha256` — 对应压缩包校验和

校验下载：

```bash
shasum -a 256 -c grepbuddy-<version>-<platform>.tar.gz.sha256
```

```powershell
Get-FileHash .\grepbuddy-<version>-windows-x86_64.zip -Algorithm SHA256
# 与 grepbuddy-<version>-windows-x86_64.zip.sha256 中的值对比
```

第三方依赖的许可证清单见压缩包内的 `THIRD-PARTY-NOTICES.md`。

## 许可证

本软件为专有软件，采用 GrepBuddy 最终用户许可协议（EULA），详见 [LICENSE](./LICENSE)。

- 个人可免费使用，包括用于本人的工作场景。
- 企业统一部署、集中管理、多用户共享及企业功能需商业授权。
- 禁止再分发、贴牌、反向工程及以 SaaS/托管方式对外提供。


