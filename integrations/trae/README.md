# Trae 接入指南

Trae 的具体能力入口可能因版本不同而有差异，但整体思路和 Cursor / Claude Code 很接近。

当前仓库的统一核心入口是根目录 `SKILL.md`，Trae 只需要增加很薄的一层项目规则挂载即可。

- 如果支持 `项目规则`、`自定义 Agent`、`系统提示词` 或类似能力，优先把核心提示词接进去
- 如果支持项目级文档或知识文件，也把 `readme-docs/` 一并放进项目中

## 推荐接入方式

1. 把 `readme-docs/` 复制到你的真实项目中
2. 把 `extensions/trae/project-rules.md` 复制到 Trae 的项目规则 / 自定义 Agent Prompt 中
3. 如果 Trae 支持更长的系统提示词，也可以直接使用根目录 `SKILL.md`

## 为什么这样接

- Trae 这类工具更适合通过“项目规则 + 项目文档”来获得稳定风格
- 核心不是把所有规则写死，而是让工具知道：先读项目记忆，再在边界内发挥

## 使用建议

- 长版提示词：优先使用 `SKILL.md`
- 短版项目规则：使用 `extensions/trae/project-rules.md`
- 项目内容来源：使用 `readme-docs/`

## 验证方式

建议用 `examples/tasks/` 中的四个任务逐条验证：

- 是否会先读取文档
- 是否会引用历史决策
- 是否区分硬边界和工程判断
- 是否能提出稳妥方案和改进方案

如果你的 Trae 版本支持“项目记忆”或“知识库”能力，也建议把 `examples/readme-docs/06_decision-notes.md` 这类历史决策文档优先纳入。
