---
title: 项目概览
scope: global
priority: required
owner: product-engineering
last_verified_at: 2024-06-01
---

# 项目概览

## 项目目标

- 项目名称：`FlowBoard`
- 产品定位：面向中小团队的任务协作与知识沉淀平台
- 核心问题：团队任务推进、讨论记录和关键决策常常分散在聊天、文档和表格里，导致 AI 和新人都难以理解真实上下文
- 当前阶段目标：先把“任务创建、状态流转、评论协作、项目视图”做稳定，再逐步增加自动化能力

## 主要用户

- 项目经理：创建任务、分配优先级、查看项目进展
- 开发成员：处理任务、补充评论、沉淀实现背景
- 新加入成员：快速理解当前项目状态和历史上下文

## 技术栈

- Web：`Next.js 14` + `TypeScript` + `Tailwind CSS`
- 数据层：`Prisma` + `PostgreSQL`
- 状态与校验：`Zod`
- 测试：`Vitest` + `Testing Library`
- 部署：`Vercel` + `Neon`

## 目录结构

- `src/app/`：路由、页面、Route Handlers
- `src/features/`：按业务拆分的功能模块
- `src/components/`：跨模块复用的 UI 组件
- `src/lib/`：基础能力、工具函数、数据库与鉴权封装
- `prisma/`：数据模型和迁移
- `readme-docs/`：项目长期记忆、指南、历史决策与接口说明

## 核心模块

- `auth`：登录、会话、工作区成员身份判断
- `workspace`：工作区与项目的归属关系
- `task`：任务创建、更新、状态流转、筛选
- `comment`：任务评论与协作记录
- `activity`：重要行为追踪与时间线展示

## 开发入口

- 本地启动：`pnpm install && pnpm dev`
- 数据库初始化：`pnpm prisma migrate dev`
- 测试：`pnpm test`
- 常见环境变量：`DATABASE_URL`、`NEXTAUTH_SECRET`

## 项目气质与默认偏好

- 我们更偏向稳定还是速度：优先可持续迭代的稳定实现，不追求一次性做满
- 我们更偏向保守演进还是主动重构：优先保守演进，只有在收益明显时才重构
- 我们更看重可读性、性能还是交付速度：默认优先可读性和可维护性，其次才是局部性能优化
- AI 在这个项目里应优先贴近什么风格：小步修改、明确意图、少抽象、少魔法、便于后续继续接手
