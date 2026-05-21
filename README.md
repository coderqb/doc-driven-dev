# Doc-Driven Dev

一个面向文档驱动 AI 辅助编程的跨工具通用 Skill。

它的目标不是把 AI 变成死板规则执行器，而是把项目文档变成 AI 的长期记忆来源：让 AI 在真正理解项目背景、团队偏好、历史决策和关键边界之后，再去设计、编码、审查和解释。

## 为什么做这个 Skill

很多 AI 编程工具的问题不是“不会写代码”，而是：

- 不理解项目背景，回答像通用模板
- 容易忘记团队偏好、模块边界和历史决策
- 写完代码后不知道该补哪些文档
- 在大项目里不知道该优先读什么

`doc-driven-dev` 解决的不是单次生成，而是 **让 AI 更像一个真正理解项目的工程伙伴**。

## 核心理念

- `readme-docs/` 是项目长期记忆来源
- 文档优先用于增强理解，而不是压制发挥
- 只有少量高风险内容属于硬边界
- 其余内容更多是偏好、背景、历史决策和参考
- 所有编码任务都先理解、再计划、再实现、再反思

## 文档模型

这个 Skill 默认把项目文档分成四层：

1. `硬边界`：安全、兼容性、数据一致性、关键业务约束
2. `强偏好`：团队常用架构、命名、目录与工作方式
3. `项目记忆`：模块背景、历史决策、踩坑经验、设计原因
4. `参考示例`：推荐实现、已有模式、可借鉴写法

这套模型的重点不是“限制 AI”，而是“让 AI 记住项目”。

## 仓库主入口

- `SKILL.md`：统一核心 Skill 定义
- `extensions/README.md`：不同工具的薄扩展层
- `templates/readme-docs/`：最小文档协议模板
- `examples/README.md`：示例项目、演示任务与标准回答
- `eval/README.md`：效果评测方法
- `SKILL-REGISTRY.md`：Skill 的登记/发布描述
- `PUBLISHING.md`：发布与分发说明

## 工具兼容策略

这个仓库采用：**一个通用 `SKILL.md` + 一层薄 `extensions/`**。

这意味着：

- 核心 Skill 语义统一维护在 `SKILL.md`
- 不同 AI 编程工具只适配挂载方式
- 项目内容继续由 `readme-docs/` 提供

当前推荐接入方式：

- `Cursor`：`SKILL.md` + `extensions/cursor/.cursorrules`
- `Claude Code`：`SKILL.md`，如需增强可参考 `extensions/claude/hooks.json`
- `Codex`：`SKILL.md` + `extensions/codex/AGENTS.md`
- `Trae`：`SKILL.md` + `extensions/trae/project-rules.md`
- `VS Code Copilot Chat`：`SKILL.md` + `extensions/vscode/copilot.json`

如果某个工具不支持自动发现 Skill，也可以直接把 `SKILL.md` 正文作为系统提示词、项目规则或手动导入内容。

## 快速开始

### 1. 复制最小文档协议

建议目标项目内建立：

```text
readme-docs/
  01_project-info.md
  02_dev-guidelines.md
  03_biz-modules.md
  04_api-spec.md
  05_data-model.md
  06_decision-notes.md
  10_change-log.md
```

最低建议先补齐：

- `readme-docs/01_project-info.md`
- `readme-docs/02_dev-guidelines.md`

模板见：`templates/readme-docs/01_project-info.md:1`、`templates/readme-docs/02_dev-guidelines.md:1`

### 2. 把 Skill 挂到工具里

- 通用入口：`SKILL.md`
- 工具扩展：`extensions/README.md`

### 3. 直接开始提问

推荐用法：

- “按当前项目风格实现用户登录接口”
- “请先结合文档判断这个需求现阶段是否适合做”
- “检查这段代码是否贴合项目习惯，并指出风险”
- “我是新人，请基于文档告诉我怎么开始这个项目”

## 演示方式

如果你想快速演示这套 Skill 的效果：

1. 先看 `examples/readme-docs/01_project-info.md:1`
2. 再看 `examples/readme-docs/02_dev-guidelines.md:1`
3. 再看 `examples/readme-docs/06_decision-notes.md:1`
4. 然后运行 `examples/README.md:1` 里的演示顺序

推荐先试这 4 个任务：

- `examples/tasks/01_feature-task-status-update.md:1`
- `examples/tasks/02_design-comment-markdown.md:1`
- `examples/tasks/03_review-task-query.md:1`
- `examples/tasks/04_onboarding-new-engineer.md:1`

对照标准回答样例：

- `examples/responses/01_feature-task-status-update.md:1`
- `examples/responses/02_design-comment-markdown.md:1`
- `examples/responses/03_review-task-query.md:1`
- `examples/responses/04_onboarding-new-engineer.md:1`

## 这个 Skill 的理想气质

它更像：

- 项目记忆增强器
- 团队指南解释器
- 历史决策检索器
- 编码前思考伙伴

而不是：

- 死板规则检查器
- 只会复述规范的审核器
- 遇到文档缺口就停止工作的流程机器人

## 标准输出结构

建议这个 Skill 尽量按以下结构输出：

1. 任务理解
2. 已读取文档
3. 关键背景与偏好
4. 实施计划
5. 代码或方案
6. 边界检查与反思
7. 文档同步建议
8. 风险与待确认项

## 如何评估效果

如果你希望系统化判断这个 Skill 是否真的有效：

- 评测入口：`eval/README.md:1`
- 打分标准：`eval/rubric.md:1`
- 测试用例：`eval/test-cases.md:1`
- 人工验收：`eval/manual-checklist.md:1`
- 评分模板：`eval/scorecard-template.md:1`

重点不是看它“会不会说术语”，而是看它是否：

- 真的先读文档
- 真的理解项目语境
- 真的区分边界、偏好和工程判断
- 真的能在项目节奏内提出合理建议

## 发布与分发

如果你希望把这个仓库当成一个可发布 Skill 进行维护：

- Skill 登记描述：`SKILL-REGISTRY.md:1`
- 发布说明：`PUBLISHING.md:1`

## 当前范围边界

这一版故意不做以下复杂能力：

- 自动连接 Git / Jira / 数据库
- 自动提交文档变更
- 自动推导完整变更影响分析
- 自动沉淀跨会话长期记忆

当前版本只专注于把“文档驱动的项目记忆增强”这条主链路做扎实。

## 后续方向

当这版在真实项目中跑顺之后，下一步值得继续增强：

1. 文档记忆分层与权重建模
2. 历史决策与变更影响分析
3. MCP 集成
4. 更自动化的工具触发与文档同步链路
