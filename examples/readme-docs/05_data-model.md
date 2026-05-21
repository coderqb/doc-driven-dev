---
title: 数据模型
scope: data
priority: recommended
owner: product-engineering
last_verified_at: 2024-06-01
---

# 数据模型

## `Workspace`

- 用途：表示一个独立团队空间
- 主键：`id`
- 关键字段：`name`、`slug`
- 字段语义：`slug` 用于可读地址和工作区识别
- 状态枚举：无
- 关联关系：`Workspace -> Project`、`Workspace -> Member`
- 历史演进说明：最早只做了用户级数据，后续补工作区后统一改成多租户模型
- 易误用字段提醒：不要用 `slug` 代替内部主键做数据库关联

## `Project`

- 用途：工作区下的项目容器
- 主键：`id`
- 关键字段：`workspaceId`、`name`、`key`
- 字段语义：`key` 用于生成任务编码前缀
- 状态枚举：无
- 关联关系：`Project -> Task`
- 历史演进说明：项目模型保持轻量，复杂配置暂时不下沉到这里
- 易误用字段提醒：`key` 要求在工作区内唯一，不要求全局唯一

## `Task`

- 用途：表示待处理事项
- 主键：`id`
- 关键字段：`workspaceId`、`projectId`、`title`、`status`、`priority`、`assigneeId`
- 字段语义：`status` 表示当前阶段，`priority` 只表达处理优先级，不表达 SLA
- 状态枚举：`todo`、`in_progress`、`done`
- 关联关系：`Task -> Comment`、`Task -> Activity`
- 历史演进说明：当前先不支持子任务，避免把列表和状态机复杂化
- 易误用字段提醒：不要把“是否完成”单独再做一个布尔字段

## `Comment`

- 用途：记录围绕任务的协作讨论
- 主键：`id`
- 关键字段：`taskId`、`authorId`、`content`
- 字段语义：当前 `content` 为纯文本，后续再考虑富文本
- 状态枚举：无
- 关联关系：`Comment -> Task`
- 历史演进说明：评论先服务沟通闭环，不承担文档编辑器职责
- 易误用字段提醒：不要在第一版就引入复杂的 block 结构

## `Activity`

- 用途：记录关键行为事件
- 主键：`id`
- 关键字段：`workspaceId`、`taskId`、`actorId`、`type`、`payload`
- 字段语义：`payload` 只存渲染当前事件所需的最小信息
- 状态枚举：`task_created`、`task_status_changed`、`task_assignee_changed`
- 关联关系：`Activity -> Task`
- 历史演进说明：选择结构化 activity，是为了后续既能渲染，也能做审计
- 易误用字段提醒：不要把整个 task 快照都塞进 payload

## 兼容性约束

- `workspaceId` 相关字段不能省略，否则会破坏数据隔离
- `Task.status` 的新增枚举需要先确认看板、筛选和 activity 展示是否兼容
- `Activity.type` 变更前要检查前端渲染分支
- 哪些地方可以先用工程判断，但后续要补文档：新筛选字段、新列表排序策略、新 activity 展示文案
