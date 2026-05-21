---
title: 接口规范
scope: api
priority: recommended
owner: product-engineering
last_verified_at: 2024-06-01
---

# 接口规范

## 通用约定

- 接口前缀：`/api`
- 鉴权方式：基于登录态，服务端从 session 中解析当前用户和工作区
- 成功响应：`{ success: true, data }`
- 失败响应：`{ success: false, error: { code, message } }`
- 默认风格偏好：对内管理接口可以更务实，但字段语义要稳定

## 创建任务

- 路径：`/api/tasks`
- 方法：`POST`
- 描述：在当前工作区下创建任务
- 请求参数：`title`、`description?`、`projectId`、`priority?`、`assigneeId?`
- 响应字段：`id`、`title`、`status`、`projectId`、`assigneeId`、`createdAt`
- 错误码：`INVALID_INPUT`、`UNAUTHORIZED`、`PROJECT_NOT_FOUND`
- 兼容性注意事项：`priority` 缺省时默认 `medium`，不要要求旧客户端必须传
- 历史设计原因：创建接口保持轻量，复杂的标签、子任务后续再增量加入

## 更新任务状态

- 路径：`/api/tasks/:taskId/status`
- 方法：`PATCH`
- 描述：更新任务状态并记录 activity
- 请求参数：`status`、`reason?`
- 响应字段：`id`、`status`、`updatedAt`
- 错误码：`INVALID_STATUS`、`TASK_NOT_FOUND`、`UNAUTHORIZED`
- 兼容性注意事项：状态字段目前只允许 `todo`、`in_progress`、`done`
- 历史设计原因：单独拆状态更新接口，是为了把状态流转和普通字段更新分开，减少副作用

## 获取任务列表

- 路径：`/api/tasks`
- 方法：`GET`
- 描述：按当前工作区和查询条件返回任务列表
- 请求参数：`projectId?`、`status?`、`assigneeId?`、`keyword?`
- 响应字段：任务摘要数组
- 错误码：`UNAUTHORIZED`
- 兼容性注意事项：筛选条件为空时返回默认列表，不报错
- 历史设计原因：列表接口优先服务项目看板，不在第一版承担复杂报表能力
