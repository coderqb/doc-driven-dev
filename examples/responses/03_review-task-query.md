# 标准回答样例 03：审查任务列表查询实现思路

## 任务理解

你现在需要的不是完整代码，而是先确认任务列表查询这件事在当前项目里有哪些容易忽略的边界、偏好和历史经验。

## 已读取文档

- `examples/readme-docs/01_project-info.md`
- `examples/readme-docs/03_biz-modules.md`
- `examples/readme-docs/04_api-spec.md`
- `examples/readme-docs/05_data-model.md`
- `examples/readme-docs/06_decision-notes.md`

## 关键背景与偏好

- 任务列表首先服务项目看板，不是报表系统
- 多工作区隔离是最优先边界，`workspaceId` 应该成为第一层过滤条件
- 当前推荐简单筛选参数，不提前做复杂查询 DSL
- `Task.status` 和 `assigneeId` 都是已有明确语义字段，应直接沿用

## 实施计划

- 先确定接口参数与文档保持一致：`projectId`、`status`、`assigneeId`、`keyword`
- 查询构建顺序优先 `workspaceId`，再叠加业务筛选条件
- 关键字搜索先做简单标题/描述匹配，不提前扩展成复杂搜索系统
- 先保证可读性和正确性，再考虑后续抽象

## 代码或方案

- 建议项 1：把筛选条件组装写得直白一些，避免第一次就抽象成通用 filter builder
- 建议项 2：如果后续出现第二个类似列表，再考虑抽共享查询函数
- 建议项 3：把“默认无筛选时返回什么”写清楚，避免前后端理解不一致

## 边界检查与反思

- 延续了什么：延续了列表优先服务看板的产品定位
- 边界是否安全：只要所有读取都从工作区归属起步，风险可控
- 哪些是工程判断：`keyword` 第一版建议只匹配有限字段，避免引入搜索抽象
- 待确认项：是否需要默认排序规则，以及是否返回分页结构

## 文档同步建议

- 如果决定增加默认排序或分页，建议同步更新 `examples/readme-docs/04_api-spec.md`
- 如果筛选逻辑引入新的行为约定，建议补到 `examples/readme-docs/06_decision-notes.md`

## 风险与待确认项

- 容易漏掉的不是参数本身，而是关联查询里的 `workspaceId`
- 容易过度设计的不是接口，而是查询抽象
