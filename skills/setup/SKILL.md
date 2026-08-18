---
name: setup
description: Use when 用户需要配置 DoctorHelp 插件——设置或更改输出目录（Obsidian 库或任意自定义文件夹）、首次使用插件前初始化，或提到「配置 / 设置 vault / 设置输出目录 / 初始化 / setup / 换个库 / 我的库在哪」等。
---

# 配置 DoctorHelp Setup

一次性引导用户完成配置：选定科研产物的输出目录（可以是 Obsidian 库，也可以是任意文件夹），写入用户级配置 `~/.doctorhelp/settings.json`。

## 流程

1. **读现状** — 读 `~/.doctorhelp/settings.json`（Windows 即 `%USERPROFILE%\.doctorhelp\settings.json`）。若已配置，先展示当前 `vaultPath` 与 `vaultType`，问用户是否更改。
2. **选择输出目录来源**（三选一，让用户明确选）：
   - **A 自动探测 Obsidian 库**：读 Obsidian 配置文件，列出该用户所有库：
     - Windows：`%APPDATA%\obsidian\obsidian.json`
     - macOS：`~/Library/Application Support/obsidian/obsidian.json`
     - Linux：`~/.config/obsidian/obsidian.json`
     结构为 `{"vaults": {"<id>": {"path": "...", "open": true/false, ...}, ...}}`，`open: true` 表示当前打开的库。用户选一个 → `vaultType: "obsidian"`。
   - **B 手动指定 Obsidian 库**：用户输入路径，校验目录内存在 `.obsidian/` → `vaultType: "obsidian"`。
   - **C 不用 Obsidian，自定义文件夹**：用户输入任意文件夹路径，不要求是 Obsidian 库 → `vaultType: "custom"`。
3. **校验** — 按来源对应校验：
   - A / B（Obsidian）：路径存在、是目录、含 `.obsidian/`。
   - C（自定义）：路径存在且是目录；不存在则询问用户是否新建（`mkdir -p`）。
   校验失败则提示并让用户重试。
4. **写入** — 把 `vaultPath`（正斜杠，如 `E:/很多知识`）与 `vaultType` 写进 `~/.doctorhelp/settings.json`，其余字段保留默认。

## 硬性要求

- 不编造、不猜测路径，只写用户确认过的路径。
- 路径统一正斜杠写入，避免 Windows 反斜杠转义问题。
- 无论 Obsidian 库还是自定义文件夹，产物都落到 `<vaultPath>/research/` 下（笔记 frontmatter 是纯 YAML，普通文件夹同样可用）。
- 完成后展示最终配置。
