# 模板：产品与品种

适用：股票、债券、基金、ETF、贵金属、商品、期货、期权、外汇、互换、保险和数字资产产品。先讲权利与现金流，再讲交易与风险。

配图：至少 3 张解释图、3 种角色；先填 `content/templates/figure-brief.md`，图元见 `docs/16-figure-system.md`。

## 正文结构

1. 产品定义：法律结构、发行人或交易对手、标的资产。
2. 权利与义务：买方、卖方、持有人分别拥有什么。
3. 现金流：时间、金额、条件、币种和不确定性。
4. 参与者与场所：发行、交易、清算、托管和做市。
5. 交易、持有与退出：申购赎回、到期、行权、展期、转让和流动性。
6. 成本：费用、价差、税、融资、保证金和机会成本。
7. 风险：市场、信用、流动性、对手方、杠杆、条款和监管。
8. 条款与文件：以正式发行文件为准；地区差异单独说明。
9. 比较与边界：与相近产品的结构差异，不凭名称归类。
10. 练习与来源。

## 双语骨架

```markdown
---
lang: en
title: Product name
slug: product-slug
summary: One-sentence English summary.
---

## What the product is

## Rights, obligations and cash flows

| Date or condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | --- | --- | --- |

## Participants and venues

## Trading, holding and exit

## Costs

## Risks

## Terms and documents

## Comparison and boundaries

## Exercises

## Sources
```

中文文件使用相同 `slug`，所有现金流、日期、费用和风险条件必须与英文一致。产品名称保留官方名称和地区。

## 检查清单

- [ ] 先说明权利与现金流，不先讲价格走势。
- [ ] 区分发行市场、交易市场和衍生合约。
- [ ] 费用与税按司法辖区和日期标注。
- [ ] 杠杆、保证金、到期、赎回和对手方风险写明。
- [ ] 产品结构以正式文件为依据，未核实处标 `unknown`。
- [ ] 不把一种产品冒充另一种，不用演示行情代替条款。

## 可读样页片段

> 债券持有人向发行人提供资金，并按发行文件收取票息与本金；持有人不拥有发行人的剩余所有权。票息、到期日、赎回条款、担保和清偿顺序都来自发行文件，而不是二级市场价格。
>
> 黄金期货赋予在约定日期按约定价格交割的权利与义务；黄金 ETF 持有的是基金份额，二者法律结构、保证金、展期和对手方风险不同，不能只因名称都含“黄金”就视为同一产品。
