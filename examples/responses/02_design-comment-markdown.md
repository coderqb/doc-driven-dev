# 标准回答样例 02：评估评论 Markdown 支持

## 任务理解

你不是要我直接实现 Markdown，而是希望我先结合项目当前阶段和历史决策，判断“给评论支持 Markdown”是不是此时最合适的方向。

## 已读取文档

- `examples/readme-docs/01_project-info.md`
- `examples/readme-docs/02_dev-guidelines.md`
- `examples/readme-docs/03_biz-modules.md`
- `examples/readme-docs/05_data-model.md`
- `examples/readme-docs/06_decision-notes.md`

## 关键背景与偏好

- 评论模块当前目标是“让任务讨论沉淀下来”，不是做富文本文档系统
- 历史决策明确写了“评论先保持纯文本”，原因是当前阶段要避免编辑器、序列化和渲染复杂度
- 团队偏好是先做可持续迭代的稳定实现，不为未来假设过早设计

## 实施计划

- 先判断 Markdown 是否解决当前最痛的问题
- 如果只是想支持基础换行、列表和代码片段，可以先考虑轻量输入约定
- 如果确实要推进 Markdown，先限定能力边界，再决定是否进入实现

## 代码或方案

- 稳妥方案：维持纯文本存储，但在展示层支持非常有限的轻量格式约定，例如代码块和换行增强，不引入完整 Markdown 编辑器链路
- 更激进方案：支持受限 Markdown 子集，只开放少量元素，如标题、列表、代码块，并明确不支持复杂嵌套与富媒体

## 边界检查与反思

- 延续了什么：尊重了“评论先服务沟通闭环”的项目定位
- 边界是否安全：只要不把评论演进成复杂编辑器，就不会明显冲击当前节奏
- 哪些是工程判断：如果你的真实需求是“大家经常贴命令和代码片段”，那受限 Markdown 可能是一个值得提前尝试的折中点
- 待确认项：当前用户最强需求到底是格式化阅读，还是评论内容本身还不够多

## 文档同步建议

- 如果决定推进受限 Markdown，建议更新 `examples/readme-docs/03_biz-modules.md`
- 建议在 `examples/readme-docs/06_decision-notes.md` 追加一条“为什么现在允许受限 Markdown”的新决策说明

## 风险与待确认项

- 最大风险是把一个轻量协作功能过早做成编辑器系统
- 如果后续真的走 Markdown，需要先确认存储格式和渲染安全边界
