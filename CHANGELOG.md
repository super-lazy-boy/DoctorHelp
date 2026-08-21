# Changelog

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 与[语义化版本](https://semver.org/lang/zh-CN/)（SemVer）。

## [0.1.1] - 2026-08-21

### 新增

- `setup` skill：自动探测 Obsidian vault（读 `obsidian.json`），也可手动指定 Obsidian 库或**自定义文件夹**（`vaultType` 区分 `obsidian` / `custom`）。
- 用户级配置 `~/.doctorhelp/settings.json`（不再依赖插件仓库内配置文件；插件更新不丢失）。
- experiment-log「先自己看，再问」：自动定位并读取数据文件、推断结构、只在模糊处向用户确认（见 `references/data-handling.md`）。

### 变更

- 三个功能 skill 的读配置改为 `~/.doctorhelp/settings.json`；未配置时引导运行 `/doctorhelp:setup`。

## [0.1.0] - 2026-08-17

### 新增

- 初始版本：论文收集（paper-collect）、实验记录（experiment-log）、科研记忆管理（memory-manage）。
- 笔记生成约定：文件名英文、正文中文、frontmatter 含 `title` / `project` / `tags` / `created` / `updated`。
- 学术图表规范（matplotlib，见 `references/chart-style.md`）。
