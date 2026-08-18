---
name: paper-collect
description: Use when 用户需要检索或收集学术论文、做文献调研、生成文献综述报告或单篇论文笔记，提到「收集论文 / 找文献 / 搜论文 / 文献调研 / literature review / paper search」等，且能提供（或愿意给出）关键词与研究目的。
---

# 论文收集 Paper Collect

围绕用户的研究目的，检索主流期刊与跨领域相关论文，产出「检索报告 + 每篇独立笔记」。

## 输入

- 关键词（可多个）
- 研究目的（一段话）
- 可选：时间范围、数量上限、是否要跨领域相似工作

## 工作流

1. **读配置** — 读 `~/.doctorhelp/settings.json` 拿 vault 路径（`vaultPath`）与科研目录（`researchFolder`）；若不存在或 `vaultPath` 未配置（仍为 `.`），引导用户运行 `/doctorhelp:setup` 完成配置；随后确认（或询问）目标科研项目目录。
2. **检索** — 按 `references/search-apis.md` 的策略：先用公开 API 结构化精确检索，再用内置 WebSearch/WebFetch 补漏、找 GitHub 仓库与全文。
3. **生成检索报告** — 按 `references/templates.md` 的「检索报告」模板，写出目录表 + 关联分析 + 论文间关系 + 每篇一句话论点。
4. **生成单篇笔记** — 按模板为每篇论文各写一份独立笔记，落到 `文献/笔记/` 下。

## 硬性要求

- **目录表必含**：论文链接、GitHub 仓库链接（若有）、作者、期刊/会议名、发表时间。
- **关联分析必做**：每篇论文与研究目的的关联、论文之间的关系（承袭 / 对比 / 互补 / 争议）。
- **诚实**：检索不到就明说；不编造论文、不伪造链接、不虚构 GitHub 仓库；链接写实际拿到的 URL，拿不到就写「无」。
- 笔记正文用中文，专业术语「中文 + English」双标注；文件名一律英文。

## 产物

- `文献/检索报告-<主题>-<YYYY-MM-DD>.md`
- `文献/笔记/<论文slug>.md` × N

详见 `references/templates.md`（模板）与 `references/search-apis.md`（检索源）。
