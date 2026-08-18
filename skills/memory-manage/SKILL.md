---
name: memory-manage
description: Use when 用户需要管理科研项目记忆——新建或选择科研项目、记录 / 梳理项目进度、维护项目记忆文档——提到「科研记忆 / 项目记忆 / 项目进度 / 记一下进度 / 打开项目记忆」等，常见于进入新对话开始工作时。
---

# 科研记忆管理 Memory Manage

维护每个科研项目唯一的一份 `project-memory.md`，集中记录该项目全部进度与记忆。

## 工作流

1. **读配置** — 读 `~/.doctorhelp/settings.json`，确认 vault 路径（`vaultPath`）与 `researchFolder`；若不存在或未配置，引导用户运行 `/doctorhelp:setup`。
2. **选择或新建项目** — 扫描 `research/` 下的项目目录，列出已有项目让用户选择；没有或用户要新建时，让用户输入项目英文名（slug），创建 `research/<项目slug>/` 与 `project-memory.md`。
3. **读取现状** — 读该项目的 `project-memory.md`。
4. **整理（重写而非堆积）** — 按 `references/memory-template.md` 的结构，把「当前进度」等部分**整体重写**成最新一致状态，而不是在旧内容上追加。
5. **记日志** — 在「更新日志」顶部追加**一句话**，概括本次更新内容。

## 硬性要求

- **一个项目只有一份记忆文档**，全部记忆集中于此。
- **重写不堆积**：每次更新都重构「当前进度」为最新完整视图；历史只留在「更新日志」的一句话条目里。
- 文件名英文、正文中文、frontmatter 带 `project` / `tags` / `created` / `updated`；更新后刷新 `updated` 日期。

详见 `references/memory-template.md`（记忆文档模板）。
