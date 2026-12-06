# GrepBuddy

GrepBuddy（命令 `grepbuddy` / `gb`）是面向终端的编码智能体：在受控沙箱中执行命令，编辑前自动快照、随时回滚，并把 token 成本控制在可预期范围内。

> 本仓库仅发布编译产物、安装脚本与发行说明，不包含源代码。

## 安装

### 方式一：npm（推荐）

```bash
npm i -g @grepbuddy/code
```

### 方式二：一键脚本（GitHub）

```bash
curl -fsSL https://github.com/grepbuddy/grepbuddy-code/releases/latest/download/install.sh | sh
```

### 方式三：一键脚本（Gitee）

```bash
# 将 v0.7.12 替换为要安装的版本（见 Releases 页面）
curl -fsSL https://gitee.com/grepbuddy/grepbuddy-code/releases/download/v0.7.12/install.sh | sh
```

安装器会识别当前平台，下载对应压缩包，并把 `grepbuddy` 与短名 `gb` 装到 `~/.cargo/bin` 或 `~/.local/bin`，同时写入 `PATH`。

## 快速开始

```bash
gb --version          # 查看版本
gb                    # 启动交互界面
gb --help             # 查看全部参数
```

首次使用需要配置模型与 API Key，可通过参数传入，也可写入配置文件（默认 `~/.gitdbg/config.toml`）：

```bash
gb --model <model-id> --api-key <your-key>
```

## 常用参数

| 参数 | 说明 |
|---|---|
| `-m, --model <id>` | 指定模型，未指定时使用内置默认 |
| `--api-key <key>` | API Key，未指定时按 provider 从环境变量读取 |
| `--temperature <f>` | 温度参数 |
| `--max-tokens <n>` | 最大输出 token |
| `--thinking <off\|high\|max>` | 思考级别 |
| `--cwd <dir>` | 工作目录（默认当前目录） |
| `--config <path>` | 配置文件路径（默认 `~/.gitdbg/config.toml`） |
| `--mcp-config <path>` | MCP 配置文件路径（默认 `~/.gitdbg/mcp.json`） |
| `--system <text>` | 自定义系统提示词 |
| `--inline` / `--fullscreen` | 强制内联 / 全屏渲染形态 |

## 支持平台

- macOS arm64

其他平台的版本将在后续发布。

## 更新与卸载

```bash
grepbuddy-update                                  # 检查并升级到最新 Release（安装时已内置）
curl -fsSL <install.sh> | sh --uninstall          # 通过安装器卸载
npm uninstall -g @grepbuddy/code                  # 若通过 npm 安装
```

## 发行资产

每个 Release 包含：

- `grepbuddy-<version>-<platform>.tar.gz` — 预编译二进制 + 安装器 + 第三方许可清单
- `install.sh` — 单文件安装器
- `grepbuddy-<version>-<platform>.tar.gz.sha256` — 校验和

校验下载：

```bash
shasum -a 256 -c grepbuddy-<version>-<platform>.tar.gz.sha256
```

第三方依赖的许可证清单见压缩包内的 `THIRD-PARTY-NOTICES.md`。

## 许可证

本软件为专有软件，采用 GrepBuddy 最终用户许可协议（EULA），详见 [LICENSE](./LICENSE)。

- 个人可免费使用，包括用于本人的工作场景。
- 企业统一部署、集中管理、多用户共享及企业功能需商业授权。
- 禁止再分发、贴牌、反向工程及以 SaaS/托管方式对外提供。

商业授权与合作请联系项目主页公布的联系方式。
