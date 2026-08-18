# 项目开发说明

本仓库是 Claude Code 插件 **DoctorHelp**（科研助手），结构参考 superpowers。

## 目录约定

- `skills/<name>/SKILL.md` — 每个 skill 的入口（frontmatter 含 `name` / `description`）。
- `skills/<name>/references/` — 该 skill 的模板与参考文档（渐进式披露，只深一层）。
- `~/.doctorhelp/settings.json` — 用户级运行期配置（vault 路径等）；仓库内 `config/settings.example.json` 仅为模板。
- `.claude-plugin/` — 插件清单（plugin.json + marketplace.json）。

## 写作约定

- SKILL.md 的 `description` 用「Use when …」触发式写法，只写触发条件，不总结流程。
- 笔记/模板正文用中文，文件名一律用英文。
- 所有生成的笔记必须带 frontmatter（`title` / `project` / `tags` / `created` / `updated`）。

## 诚实原则

本插件面向科研，任何 skill 都不得编造论文、数据、链接、图表结果；不确定就明确说「不确定」。
