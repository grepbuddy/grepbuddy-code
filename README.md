[English](./README.md) | [简体中文](./README.zh-CN.md)

# GrepBuddy

GrepBuddy (commands `grepbuddy` / `gb`) is a terminal-native coding agent: it runs commands inside a controlled sandbox, snapshots files before every edit for one-key rollback, and keeps token costs predictable.

## Key Features

- **Your data belongs to you**: configuration (TOML), session transcripts, and memory files (Markdown) are plain, human-readable files on your machine, all under `~/.grepbuddy/`. Tasks you finish in GrepBuddy can be handed to other agents for verification or continuation.
- **Switch models freely**: a built-in catalog of popular models, switchable via the `Tab` picker; OpenAI Chat Completions-compatible and Anthropic-protocol private/self-hosted endpoints are supported — no single-vendor lock-in.
- **Terminal-native TUI**: a single binary with zero runtime dependencies; inline mode (output flows into the terminal scrollback) and fullscreen mode (in-app scrolling), auto-adapting to IDE integrated terminals.
- **Small footprint, low resource use**: a single self-contained binary with no runtime to install — the download is small, startup is near-instant, and memory usage stays low.
- **Safe command execution**: commands run under a allowlist/approval-prompt mechanism — anything uncertain asks first; workspace writes support approval levels (once / each / off).
- **Rollback-safe edits**: files are snapshotted before every edit, so you can let the model edit boldly and roll back in one step when something goes wrong.
- **Context and cost under control**: automatic context compaction, session budgets, and visible token usage keep long sessions from running away.
- **MCP tool extensions**: connect MCP tool servers via `~/.grepbuddy/mcp.json` to extend retrieval and execution capabilities.
- **Skills / commands / memory**: the skills, commands, rules, and memory directories under `~/.grepbuddy/` are user-owned assets, invoked directly as slash commands; project-level and user-level memory are managed separately.
- **Persistent sessions**: sessions are saved automatically and can be restored after a restart, with model / thinking level and other metadata recovered.
- **Multiple instances side by side**: launch as many GrepBuddy processes as you like in separate terminals to work on different tasks in parallel; every session is guarded by a cross-process file lock, so a second instance trying to open the same session is rejected with a clear error instead of overwriting its history.
- **One-command update / uninstall**: `gb --update` upgrades in place; `gb --uninstall` removes the binary and cleans up PATH; npm installs go through the npm lifecycle.

> This repository publishes compiled artifacts, installers, and release notes only; source code is not included.

## Installation

### Option 1: npm (recommended)

```bash
npm i -g @grepbuddy/code
```

### Option 2: One-line script (macOS / Linux, GitHub)

```bash
curl -fsSL https://github.com/grepbuddy/grepbuddy-code/releases/latest/download/install.sh | sh
```

The installer tries both GitHub and Gitee automatically: if the primary source (GitHub) is unreachable, it retries every download (version lookup, archive, checksum) from Gitee before giving up — useful where GitHub access is unstable.

### Option 3: One-line script (macOS / Linux, Gitee, for mainland China)

When GitHub itself is unreachable, start from Gitee instead — the installer then downloads everything from Gitee (and can still fall back to GitHub):

```bash
# v0.7.40 is an example; replace with the actual version from the Releases page
curl -fsSL https://gitee.com/grepbuddy/grepbuddy-code/releases/download/v0.7.40/install.sh | sh
```

The Unix installer detects the current platform, downloads the matching archive, and installs `grepbuddy` (with the short alias `gb`) into `~/.cargo/bin` or `~/.local/bin`, adding it to your `PATH`.

### Option 4: Windows (PowerShell one-liner)

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://github.com/grepbuddy/grepbuddy-code/releases/latest/download/install.ps1 | iex"
```

The same auto-fallback applies on Windows: if the primary host fails, the installer retries the other one automatically.

Pinned version (Gitee, for mainland China):

```powershell
# v0.7.40 is an example; replace with the actual version from the Releases page
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://gitee.com/grepbuddy/grepbuddy-code/releases/download/v0.7.40/install.ps1 | iex"
```

You can also download `grepbuddy-<version>-windows-x86_64.zip` and double-click `install.cmd` for an offline install.

The Windows installer defaults to `%LOCALAPPDATA%\grepbuddy\bin` and adds it to the current user's `PATH` (no administrator rights or Git Bash required); it supports `-Prefix D:\bin`, `-NoPath`, and `-Uninstall`, and `-Prefix .` installs into the current directory.

## Quick Start

```bash
gb --version          # show version
gb                    # start the interactive UI
gb --help             # show all options
```

First use requires configuring a model and API key. On first launch, GrepBuddy creates the config directory and `config.toml` under `~/.grepbuddy/`, pre-filled with all built-in model entries (`id`, `name`; `api_key` empty). Just fill in `api_key` for the model you want to use; `name` is free to edit:

```toml
# ~/.grepbuddy/config.toml
[[models]]
id = "deepseek-v4-flash"
name = "DeepSeek"
api_key = "sk-..."
```

- Leave unconfigured models with `api_key = ""` — no need to delete them.
- Press Tab in the UI to open the model picker; selecting a model without a key prompts you to paste one and writes it to the config automatically.
- You can also switch at the top level of `~/.grepbuddy/config.toml`: `model = "<model-id>"`.

### Private / self-hosted models

Models beyond the built-in catalog or private endpoints are supported (OpenAI Chat Completions compatible; for the Anthropic protocol set `api = "anthropic-messages"`). Append a `[[models]]` entry to `~/.grepbuddy/config.toml`:

```toml
[[models]]
id = "my-private-model"            # the model field in the request body
name = "My Private Model"          # display name, optional (defaults to id)
base_url = "http://192.168.1.10:8000/v1/"
api_key = "sk-..."                 # plaintext key (recommended); or use api_key_env to point to an env var
# api_key_env = "MY_API_KEY"       # either api_key or api_key_env; api_key wins
context_window = 128000            # optional, defaults to 128K
```

- For unauthenticated local services (e.g. Ollama / vLLM), a placeholder works: `api_key = "dummy"`.
- To route a built-in model through a private gateway, add an entry with the same `id` to override the built-in endpoint; the remaining specs (context window, etc.) are inherited from the built-in catalog.
- Restart, or select it in the model picker, to start using it.

## Usage

After `gb` starts, describe your task in the input box and press `Enter` to submit; while a task is running, `Enter` inserts a newline instead of submitting. `Ctrl+G` (default `Alt+G` on Windows) closes the topmost popup / clears the selection / cancels the current task; `Ctrl+D` exits.

### Configure a Model and API Key

1. Press `Tab` to focus the model name in the status bar (`Tab` cycles model → thinking level → input box; `Shift+Tab` cycles backwards and lands on the thinking level first), then press `Enter` to open the model picker.
2. Pick a model with `↑` / `↓`, or type to filter. With an empty filter, press `e` to edit that model's API key.
3. Selecting a model without a key opens a key prompt: paste the key and press `Enter` — it is written to `~/.grepbuddy/config.toml` and the model switches automatically.

You can also set `api_key` directly on the matching `[[models]]` entry in `~/.grepbuddy/config.toml`.

### Set the Thinking Level

Thinking levels are `off` / `low` / `high` / `max` / `auto`:

- In the UI: press `Shift+Tab` to focus the `thinking:` value in the status bar, then press `Enter` to cycle levels (applies immediately and is written back to the config).
- In the config file: set `thinking = "high"` at the top level of `~/.grepbuddy/config.toml`.

### Built-in Commands

Type `/` to open command completion (`↑` / `↓` to select, `Tab` to complete, `Enter` to run):

| Command | Description |
|---|---|
| `/help` | Show help and shortcuts |
| `/new-session` | Start a new session (no inherited context; the old session remains available via `/sessions`) |
| `/sessions` | Switch to a previous session (replays its conversation) |
| `/model [model-id]` | Switch model; without an argument opens the picker, with an argument switches directly |
| `/screen [inline\|fullscreen]` | Switch rendering mode (inline ↔ fullscreen) |
| `/open <Class\|method>` | Jump to a file by symbol (e.g. `/open HotelSupplierEnum`) |
| `/skills` | List loaded skills and run the selected one |
| `/goal <goal> [/r turns]` | Set a long-running goal and auto-advance; `/goal stop` stops it |
| `/user_memory` | Show user memory (file paths + sections) |
| `/project_memory` | Show project memory (file paths + sections) |
| `/update` | Check for and upgrade to the latest release |

Beyond built-ins, each `<project>/.grepbuddy/commands/*.md` (or `~/.grepbuddy/commands/*.md`) file name becomes a command invoked as `/<name>`; `~/.grepbuddy/skills/<name>/SKILL.md` (or project-level `.grepbuddy/skills/`) is invoked the same way and can also be auto-selected by the model based on its description.

## Common Options

| Option | Description |
|---|---|
| `--max-tokens <n>` | Max output tokens |
| `--cwd <dir>` | Working directory (defaults to the current directory) |
| `--inline` / `--fullscreen` | Force inline / fullscreen rendering mode |
| `--update` | Check for and upgrade to the latest release, then exit |
| `--uninstall` | Uninstall (npm installs are told to use npm uninstall) |

Model, API key, MCP config, and other runtime settings are configured in `~/.grepbuddy/config.toml`.

## Supported Platforms

- macOS arm64 / x64 (macOS 11 Big Sur or later)
- Linux x64 / arm64 (glibc ≥ 2.17, i.e. CentOS 7 / Ubuntu 16.04 or later; subject to the build machine's glibc — see the release docs)
- Windows x64 (Windows 10 1809+ / Server 2019+; installer requires PowerShell 5.1+)

Other platforms (e.g. Windows ARM64, musl statically linked Linux) will follow in future releases.

## Update & Uninstall

```bash
gb --update                                       # check for and install the latest release
gb --uninstall                                    # remove the binary and clean up PATH
npm uninstall -g @grepbuddy/code                  # if installed via npm
```

## Release Assets

Each release includes:

- `grepbuddy-<version>-<platform>.tar.gz` — prebuilt binary + installer + third-party license notices (macOS / Linux)
- `grepbuddy-<version>-windows-x86_64.zip` — offline installer package (`grepbuddy.exe` + `install.ps1` + `install.cmd`)
- `install.sh` — single-file Unix installer
- `install.ps1` / `install.cmd` — single-file Windows installers (PowerShell one-liner / double-click install)
- `*.sha256` — checksums for the corresponding archives

Verify a download:

```bash
shasum -a 256 -c grepbuddy-<version>-<platform>.tar.gz.sha256
```

```powershell
Get-FileHash .\grepbuddy-<version>-windows-x86_64.zip -Algorithm SHA256
# Compare with the value in grepbuddy-<version>-windows-x86_64.zip.sha256
```

Third-party license notices are in `THIRD-PARTY-NOTICES.md` inside the archives.

## License

This is proprietary software licensed under the GrepBuddy End User License Agreement (EULA); see [LICENSE](./LICENSE).

- Free for personal use, including for your own work.
- Enterprise-wide deployment, centralized management, multi-user sharing, and enterprise features require a commercial license.
- Redistribution, rebranding, reverse engineering, and offering it as a SaaS/hosted service are prohibited.

For commercial licensing and partnerships, contact us via the channels listed on the project homepage.
