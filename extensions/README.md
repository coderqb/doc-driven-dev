# Extensions

这个目录用于放置不同 AI 编程工具的薄扩展层。

## 原则

- `SKILL.md` 是通用核心版本
- `extensions/` 只放工具特有增强
- 工具扩展不应改写核心 Skill 语义
- 如果某个工具不支持自动发现，也可以直接使用 `SKILL.md` 的主体内容

## 目录说明

- `extensions/cursor/.cursorrules`：Cursor 的全局补充规则
- `extensions/claude/hooks.json`：Claude 风格的增强配置示例
- `extensions/codex/AGENTS.md`：Codex 项目级工作约定模板
- `extensions/trae/project-rules.md`：Trae 的项目规则模板
- `extensions/vscode/copilot.json`：VS Code Copilot Chat 的示例配置
