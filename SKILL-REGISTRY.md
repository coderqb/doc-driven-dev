# Skill Registry Entry

这个文件用于把 `doc-driven-dev` 作为一个可分发、可登记、可被不同 AI 编程工具引用的 Skill 进行描述。

它不是运行时提示词本体，运行时核心仍然是根目录 `SKILL.md`。

## 基本信息

- `name`：`doc-driven-dev`
- `display_name`：`Doc-Driven Dev`
- `version`：`0.2.0`
- `category`：`ai-coding-skill`
- `type`：`document-driven-coding`
- `entry`：`SKILL.md`
- `document_root`：`readme-docs`

## 一句话描述

一个面向文档驱动 AI 辅助编程的记忆引导型 Skill，通过读取项目文档唤醒背景、偏好、历史决策与关键边界，帮助 AI 更稳定地完成设计、编码、审查与新人引导。

## 适用任务

- 新功能开发
- Bug 修复
- 重构
- 代码审查
- 架构或接口设计说明
- 新人项目上手
- 对现有实现做解释

## 核心输入

- 项目内 `readme-docs/`
- 当前用户任务
- 当前仓库代码上下文
- 如工具支持，可附带 diff、文件树、测试结果

## 核心输出结构

- 任务理解
- 已读取文档
- 关键背景与偏好
- 实施计划
- 代码或方案
- 边界检查与反思
- 文档同步建议
- 风险与待确认项

## 文档模型

Skill 默认把项目文档理解为四层：

1. `硬边界`
2. `强偏好`
3. `项目记忆`
4. `参考示例`

这套模型的目的不是限制 AI，而是让 AI 在关键边界内持续记住项目并稳定发挥。

## 最小项目要求

建议项目包含：

- `readme-docs/01_project-info.md`
- `readme-docs/02_dev-guidelines.md`

推荐补充：

- `readme-docs/03_biz-modules.md`
- `readme-docs/04_api-spec.md`
- `readme-docs/05_data-model.md`
- `readme-docs/06_decision-notes.md`
- `readme-docs/10_change-log.md`

## 兼容策略

本仓库采用：

- `SKILL.md`：统一核心 Skill 定义
- `extensions/`：工具特有薄扩展层

这意味着：

- 核心 Skill 语义只维护一份
- 不同工具只适配挂载方式，不改写 Skill 本体

## 推荐安装方式

### 原生 Skill / Prompt 型工具

- 直接使用根目录 `SKILL.md`

### 项目规则型工具

- 使用根目录 `SKILL.md`
- 再按需追加 `extensions/` 里的工具特有扩展

### 非原生 Skill 工具

- 直接把 `SKILL.md` 正文作为系统提示词、项目规则或手动导入内容

## 仓库内相关文件

- 核心定义：`SKILL.md`
- 模板：`templates/readme-docs/`
- 示例文档：`examples/readme-docs/`
- 演示任务：`examples/tasks/`
- 标准回答样例：`examples/responses/`
- 工具扩展：`extensions/`

## 发布建议

如果你要把这个仓库发布到任意 Skill 市场、团队内 Skill Registry 或工具目录，建议使用以下描述：

> `doc-driven-dev` 是一个跨工具通用的文档驱动 AI 编程 Skill。它将项目文档视为长期记忆来源，而不是死板规则清单，帮助 AI 在理解背景、偏好、历史决策与关键边界后，更稳定地完成设计、编码、审查与新人引导。
