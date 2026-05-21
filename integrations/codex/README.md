# Codex 接入指南

这套 Skill 接入 `Codex CLI` 的推荐方式，是把统一核心 Skill 放在仓库根目录 `SKILL.md`，再用少量项目级约定增强 Codex 的执行稳定性。

对 Codex 来说，当前仓库的推荐入口是：

- 根目录 `SKILL.md`
- 工具扩展 `extensions/codex/AGENTS.md`
- 项目内 `readme-docs/`

## 推荐接入方式

1. 把 `readme-docs/` 复制到你的真实项目中
2. 按需把 `extensions/codex/AGENTS.md` 复制到真实项目根目录并重命名为 `AGENTS.md`
3. 根据项目实际情况补充 `readme-docs/`
4. 之后让 Codex 在每次任务中优先读取这些文档

## 为什么 Codex 适合这种方案

- Codex CLI 天然支持项目内约定和目录级说明
- `AGENTS.md` 很适合承载“工作方式”而不是死板规则
- `readme-docs/` 很适合承载项目记忆、历史决策和团队偏好

## 这套接入的关键点

- `SKILL.md` 是统一核心 Skill 定义
- `AGENTS.md` 只负责告诉 Codex“怎么更稳定地执行 SKILL.md”
- `readme-docs/` 才是项目具体内容来源
- 少量高风险边界放进文档硬边界里，其余内容更多作为背景、偏好和指南

## 建议验证方式

复制完成后，直接用 `examples/tasks/` 里的任务在真实工具里测试：

- `examples/tasks/01_feature-task-status-update.md`
- `examples/tasks/02_design-comment-markdown.md`
- `examples/tasks/03_review-task-query.md`
- `examples/tasks/04_onboarding-new-engineer.md`
