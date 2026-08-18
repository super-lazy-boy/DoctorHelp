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

## 首次使用

先跑一次配置，自动探测你的 Obsidian vault 并写入配置：

```
/doctorhelp:setup
```

## 使用

安装后 skill 带命名空间，斜杠调用：

- `/doctorhelp:setup` — 配置 vault（首次必做）
- `/doctorhelp:paper-collect` — 收集论文
- `/doctorhelp:experiment-log` — 实验记录
- `/doctorhelp:memory-manage` — 科研记忆管理

## 配置

`/doctorhelp:setup` 引导选择输出目录——**既可选 Obsidian 库（自动探测 `obsidian.json`），也可选任意自定义文件夹**，写入 `~/.doctorhelp/settings.json`。也可手动编辑该文件：

```json
{
  "vaultPath": "E:/你的输出目录",
  "vaultType": "obsidian",
  "researchFolder": "research",
  "language": "zh-CN",
  "charts": { "format": ["png", "svg"], "dpi": 300, "font": "SimHei" }
}
```

- `vaultPath`：科研产物输出目录（Obsidian 库或任意文件夹，建议正斜杠）。
- `vaultType`：`obsidian`（Obsidian 库）或 `custom`（自定义文件夹）。
- `researchFolder`：输出目录内科研产物的顶层目录名。
- `charts`：图表输出格式、DPI、中文字体。

仓库内的 `config/settings.example.json` 只是模板示例，不会被读取。

## 目录结构

```
skills/
  setup/               # 首次配置（自动探测 vault）
  paper-collect/       # 论文收集
  experiment-log/      # 实验记录
  memory-manage/       # 科研记忆管理
```

每个 skill 的细节见各自 `SKILL.md` 与 `references/`。

## 约定

- 文件名一律英文；笔记正文一律中文（术语「中文 + English」双标注）。
- 每份笔记带 frontmatter（`title` / `project` / `tags` / `created` / `updated`）。
- 诚实原则：检索不到、图表/方案有缺陷时如实说明，不编造。

## License

MIT
