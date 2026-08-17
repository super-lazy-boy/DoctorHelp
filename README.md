# DoctorHelp（科研助手）

Claude Code 科研流程 skill 插件：论文收集、实验记录、科研记忆管理。

## 三个功能

| Skill | 作用 |
|-------|------|
| `paper-collect` | 检索论文，生成检索报告 + 单篇论文笔记 |
| `experiment-log` | 数据汇总 / matplotlib 学术图表 / 实验方案 |
| `memory-manage` | 科研项目记忆的创建与维护 |

## 安装

```
/plugin marketplace add super-lazy-boy/DoctorHelp
/plugin install doctorhelp@doctorhelp-dev
```

安装后按提示执行 `/reload-plugins` 激活。

## 使用

安装后 skill 带命名空间，斜杠调用：

- `/doctorhelp:paper-collect` — 收集论文
- `/doctorhelp:experiment-log` — 实验记录
- `/doctorhelp:memory-manage` — 科研记忆管理

## 配置

编辑 `config/settings.json`：

```json
{
  "vaultPath": ".",
  "researchFolder": "research",
  "language": "zh-CN",
  "charts": { "format": ["png", "svg"], "dpi": 300, "font": "SimHei" }
}
```

- `vaultPath`：Obsidian 库根路径，默认当前项目（`.`）；改成你的 vault 绝对路径即可。
- `researchFolder`：vault 内科研产物的顶层目录名。
- `charts`：图表输出格式、DPI、中文字体。

## 目录结构

```
skills/
  paper-collect/        # 论文收集
  experiment-log/       # 实验记录
  memory-manage/        # 科研记忆管理
```

每个 skill 的细节见各自 `SKILL.md` 与 `references/`。

## 约定

- 文件名一律英文；笔记正文一律中文（术语「中文 + English」双标注）。
- 每份笔记带 frontmatter（`title` / `project` / `tags` / `created` / `updated`）。
- 诚实原则：检索不到、图表/方案有缺陷时如实说明，不编造。

## License

MIT
