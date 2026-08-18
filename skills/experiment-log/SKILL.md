---
name: experiment-log
description: Use when 用户需要汇总实验数据、生成学术风格图表、或依据实验代码撰写/审阅实验方案，提到「记录实验 / 实验数据 / 画实验图 / 实验图表 / 实验方案 / 数据可视化 / experiment log」等。三个子任务（数据汇总、图表、方案）可分别单独执行。
---

# 实验记录 Experiment Log

三个可独立运行的子任务，进入时先问用户要跑哪个（可单跑、可组合）。

## 三个子任务

- **A 数据汇总** — 原始实验结果 → 表格文档（`实验/实验记录.md`）。
- **B 图表生成** — matplotlib 学术图表（`实验/图表/fig-<n>-<desc>.png|svg`），规范见 `references/chart-style.md`。
- **C 实验方案** — 据实验代码脚本写方案，并诚实指出不合理 / 不完善处。

## 工作流

1. 读 `~/.doctorhelp/settings.json` 确认 vault 路径（`vaultPath`）、科研目录（`researchFolder`）、目标项目；若不存在或未配置，引导用户运行 `/doctorhelp:setup`。
2. 询问用户执行 A / B / C 中的哪一个（可多选），并收集对应输入：
   - A：原始数据文件 / 粘贴的数据；
   - B：要画图的数据（可从 A 的表格来）；
   - C：实验代码脚本路径 / 粘贴的代码。
3. 分别执行，模板见 `references/templates.md`。

## 硬性要求

- 笔记正文中文、术语双标注；文件名一律英文。
- 每份笔记带 frontmatter（`title` / `project` / `tags` / `created` / `updated`）。
- **C 必须诚实**：明确列出当前方案 / 代码里不合理、不完善、无法验证的地方，提示用户修改；不得为好看而掩饰缺陷。
- 图表脚本必须可复现（保存 `.py`），图表文件与脚本同目录，数据从原始记录读入、不手抄数字。
