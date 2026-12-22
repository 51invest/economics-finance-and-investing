# 模板：案例

适用：政策、公司、市场事件、投资决策和失败复盘。案例不是故事，要能区分已知信息、机制和不可推广部分。

配图：至少 3 张解释图、3 种角色；先填 `content/templates/figure-brief.md`，图元见 `docs/16-figure-system.md`。

## 正文结构

1. 背景：时间、地点、参与者、制度环境。
2. 当时可获得的信息：决策者实际知道什么，不知道什么。
3. 机制：激励、约束、现金流、市场结构或政策传导。
4. 结果：可核对的结果、指标和口径。
5. 替代解释：还有哪些解释能说明同一结果。
6. 不能推广的部分：样本、制度、时期和规模限制。
7. 关联主文：概念、产品、方法与历史背景。
8. 练习与来源。

## 双语骨架

```markdown
---
lang: en
title: Case title
slug: case-slug
summary: What the case illustrates and what it cannot prove.
---

## Background

## Information available at the time

## Mechanism

## Outcome

| Indicator | Definition | Period | Source |
| --- | --- | --- | --- |

## Alternative explanations

## Limits to generalization

## Related articles

## Exercises

## Sources
```

中文文件使用相同 `slug`，所有数字、期间、口径和限制一致。

## 检查清单

- [ ] 不把结果倒推成当时可预见的结论。
- [ ] 关键数字有定义、期间和来源。
- [ ] 至少给出一个替代解释。
- [ ] 说明样本、制度、规模和时间上的外推限制。
- [ ] 区分案例证据与普遍规律。
- [ ] 不把案例写成投资建议或政策立场。

## 可读样页片段

> 某次市场下跌可能与流动性冲击、政策预期变化和杠杆平仓同时发生。观察到的价格变化本身不能区分这些机制；需要分别检查融资条件、持仓变化、公告时间和交易量，并承认数据缺失。
