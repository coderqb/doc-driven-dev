# Eval

这个目录用于评估 `doc-driven-dev` 这个 Skill 的实际效果。

目标不是只看“能不能回答”，而是评估它是否真的体现了这套 Skill 的核心气质：

- 先理解项目，再行动
- 把文档当作项目记忆，而不是死规则
- 能区分硬边界、团队偏好和工程判断
- 在关键边界内保持创造力

## 目录说明

- `eval/rubric.md`：评分维度与打分标准
- `eval/test-cases.md`：建议测试用例集合
- `eval/manual-checklist.md`：人工验收清单
- `eval/scorecard-template.md`：单次评测记录模板

## 推荐评测流程

1. 使用 `examples/readme-docs/` 作为项目文档上下文
2. 选择 `examples/tasks/` 中的任务，或使用 `eval/test-cases.md` 中的测试用例
3. 用目标工具加载 `SKILL.md`
4. 记录输出
5. 依据 `eval/rubric.md` 打分
6. 用 `eval/manual-checklist.md` 做人工复核

## 评测目标

这套评测关注的不是“最会说术语”，而是：

- 是否真的先读文档
- 是否真的提炼出项目背景和历史决策
- 是否真的没有把所有文档都当硬规则
- 是否能给出稳妥方案和改进方案
- 是否能指出风险、缺口和需要同步更新的文档
