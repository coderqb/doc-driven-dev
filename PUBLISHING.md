# Publishing Guide

这个仓库的发布目标不是“某个工具专用插件”，而是一个跨工具可复用的 Skill。

## 发布原则

- 对外主入口始终是根目录 `SKILL.md`
- 项目文档协议始终围绕 `readme-docs/`
- 工具差异只放在 `extensions/`
- 演示和评估材料放在 `examples/`

## 推荐发布内容

发布时建议明确包含：

- `SKILL.md`
- `README.md`
- `SKILL-REGISTRY.md`
- `templates/readme-docs/`
- `extensions/`
- `examples/`

## 推荐发布文案

### 简短版

`doc-driven-dev` 是一个面向文档驱动 AI 辅助编程的跨工具通用 Skill。

### 标准版

`doc-driven-dev` 将项目文档视为长期记忆来源，而不是死板规则清单。它帮助 AI 在读取项目背景、团队偏好、历史决策和关键边界后，更稳定地完成设计、编码、审查与新人引导。

## 发布检查清单

- 根目录 `SKILL.md` 是否是当前最新版本
- `README.md` 是否说明了使用方式和工具扩展方式
- `templates/readme-docs/` 是否完整
- `examples/` 是否能展示核心效果
- `extensions/` 是否与当前主入口保持一致

## 版本更新建议

- 核心行为变化：更新 `SKILL.md` 与 `SKILL-REGISTRY.md`
- 工具挂载变化：更新 `extensions/`
- 示例变化：更新 `examples/`
- 项目说明变化：更新 `README.md`
