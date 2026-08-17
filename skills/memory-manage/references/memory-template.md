# 项目记忆文档模板

文件：`research/<项目slug>/project-memory.md`

## frontmatter

```yaml
---
title: <项目名>
project: <项目slug>
tags: [research, project-memory]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
---
```

## 正文结构

```markdown
# <项目名> · 项目记忆

## 项目概览
- 研究目的：…
- 关键词：…
- 关键结论 / 决策：…

## 当前进度
（**每次更新都整体重写本部分**，反映最新一致状态，而非在旧内容上追加）

## 待办 / 下一步
（按优先级列出）

## 更新日志
（**顶部追加一句话**概括每次更新，倒序；不展开、不重复进度内容）
- <YYYY-MM-DD> 一句话…
- <YYYY-MM-DD> 一句话…
```

## 规则

- 一个项目只有这一份记忆文档，全部记忆集中于此。
- 「当前进度」重写不堆积；历史只在「更新日志」的一句话条目。
- 更新后同步刷新 frontmatter 的 `updated` 日期。
