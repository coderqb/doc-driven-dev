# Integrations

这个目录用于补充说明如何把当前这套“记忆引导型文档驱动 Skill”接入不同 AI 编程工具。

它现在更适合作为：

- 历史说明
- 迁移说明
- 延伸解释

而不是仓库的统一主入口。

当前仓库的统一主入口已经切换为：

- 根目录 `SKILL.md`
- 工具扩展目录 `extensions/`

## 当前支持策略

- `Cursor` / `Claude Code`：优先使用 `SKILL.md`
- `Codex`：优先使用 `SKILL.md` + `extensions/codex/AGENTS.md`
- `Trae`：优先使用 `SKILL.md` + `extensions/trae/project-rules.md`

## 统一原则

不同工具的接入方式不同，但建议保持这三个东西一致：

1. 项目内始终存在 `readme-docs/`，作为长期记忆来源
2. 核心 Skill 始终统一维护在 `SKILL.md`
3. 工具侧只保留薄扩展层，用于挂载或补充自动化能力
4. 输出结构尽量一致：任务理解、已读取文档、关键背景与偏好、实施计划、代码或方案、边界检查与反思、文档同步建议、风险与待确认项

## 目录说明

- `integrations/codex/`：面向 Codex CLI 的补充说明
- `integrations/trae/`：面向 Trae 的补充说明

如果你只是想直接使用这个 Skill，请优先从以下文件开始：

- `SKILL.md`
- `extensions/README.md`
- `SKILL-REGISTRY.md`
