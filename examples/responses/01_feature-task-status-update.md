# 标准回答样例 01：新增任务状态更新能力

## 任务理解

你希望在 FlowBoard 中新增“更新任务状态”的能力，并且希望它延续当前项目风格，不做过度设计，同时保留状态变化的可追踪性。

## 已读取文档

- `examples/readme-docs/01_project-info.md`
- `examples/readme-docs/02_dev-guidelines.md`
- `examples/readme-docs/04_api-spec.md`
- `examples/readme-docs/05_data-model.md`
- `examples/readme-docs/06_decision-notes.md`

## 关键背景与偏好

- 这是一个多工作区协作产品，任何任务相关查询都需要带上 `workspaceId`
- `task` 是核心模块，状态变化不仅是字段更新，还承担协作追踪含义
- 项目已有偏好是“关键动作单独接口”，而不是把所有变化塞进通用更新接口
- 状态变化后需要补一条 `activity`，否则后续难以理解“为什么任务变了”

## 实施计划

- 延续现有设计，使用独立接口 `PATCH /api/tasks/:taskId/status`
- 在服务端先解析当前用户和工作区，再校验任务归属
- 用 `Zod` 校验 `status` 和可选的 `reason`
- 更新 `task.status` 后追加 `activity` 记录
- 返回轻量结果，保持与当前 API 风格一致

## 代码或方案

- 稳妥方案：严格按现有文档实现独立状态更新接口，并把 `activity` 写入放进同一业务动作内
- 更进一步的方案：在不增加抽象层的前提下，把“状态更新 + activity 写入”封装成一个明确的业务函数，方便后续复用

## 边界检查与反思

- 延续了什么：延续了一体化 Next.js 风格、关键动作单独接口模式、多工作区隔离要求
- 边界是否安全：只要查询和写入都显式携带 `workspaceId`，并限制状态枚举在 `todo / in_progress / done`，边界是安全的
- 哪些是工程判断：如果当前代码量不大，我会先不额外引入 service/repository 分层，只抽一个清晰的业务函数
- 待确认项：`reason` 是否需要作为 activity 的必填补充信息，目前文档允许可选

## 文档同步建议

- 如果最终落地，建议更新 `examples/readme-docs/10_change-log.md`
- 如果你决定让 `reason` 在某些状态切换中变成必填，建议同步更新 `examples/readme-docs/04_api-spec.md`

## 风险与待确认项

- 最大风险不是接口写法，而是遗漏 `workspaceId` 过滤
- 第二个风险是只更新状态不记录 activity
- 如果后续要加入更多状态枚举，需要先确认前端看板和 activity 展示是否兼容
