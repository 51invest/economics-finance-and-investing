# CHART-005 黄金与实际利率：数据核验

核验日期：2026-12-29（R59 刷新；初次核验 2026-10-30）。

## 来源

- **黄金**：World Bank Commodity Markets, World Bank Commodity Price Data (The Pink Sheet), Monthly Prices, Gold
  - 页面：<https://www.worldbank.org/en/research/commodity-markets>
  - 文件：CMO-Historical-Data-Monthly.xlsx，更新日期 2026-10-02
  - 许可：CC BY 4.0；署名 World Bank Commodity Price Data (The Pink Sheet)
- **实际利率**：U.S. Department of the Treasury, Daily Treasury Real Yield Curve Rates, 10 Yr
  - 页面：<https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_real_yield_curve&field_tdr_date_value=2026>
  - 许可：美国政府作品，公共领域；17 U.S.C. §105

## 序列与变换

| 序列 ID | 定义 | 单位 | 频率 |
| --- | --- | --- | --- |
| GOLD_MONTHLY | 黄金月度名义价格，世界银行 Pink Sheet | 美元/金衡盎司 | 月度 |
| US_REAL_YIELD_10Y | 10 年期固定到期实际国债平价收益率 | 年化百分比 | 日度 → 月度平均 |

实际利率的月度值是该月所有可用交易日的算术平均；少于 10 个日度观测的月份被排除。黄金使用来源月度值，不插值。两条序列按月份取共同样本。

## 快照

- 快照：`data/snapshots/2026-10-30/gold-real-yield.json`
- 观察期：2024-01 至 2026-09
- 观测数：33 个月
- 缺失值：0
- 黄金范围：2,023–5,020 美元/金衡盎司
- 实际利率范围：1.616%–2.638%
- 原始文件：World Bank xlsx + 3 个 Treasury CSV，快照保存字节数与 SHA-256 摘要
- 校验：月份唯一且升序、共同样本完整、数值范围合理、原始摘要匹配

## 验证图

![CHART-005 黄金与实际利率预览](CHART-005.svg)

内部预览使用上下两个面板，避免把美元价格和百分比放在同一双轴上。它只验证数据链路和单位，不构成“实际利率导致金价”的因果结论；图表仍为 `planned`。

## 校验命令

```powershell
npm run data:gold
npm run check:data
```

## 尚未完成

- 黄金与实际利率的经济解释、相关/因果区分和图表设计需要研究复核；
- 尚未发布到正式站点；
- 其余 3 条候选序列（截至 2026-11-01）和 CHART-003、CHART-006 尚未完成同等核验。


## R59 数据刷新（2026-12-29）

- 新快照：`data/snapshots/2026-12-29/gold-real-yield.json`（snapshotId 2026-12-29）。
- 观察期：2024-01 至 2026-11；观测数：35；缺失值：0；全序列数值范围 1.62 至 5020.00。
- 本轮已重新从原始/官方源抓取并重算、重绘预览 SVG、运行 `verify-data`（errors 0）；旧快照保留在 `data/snapshots/2026-10-30/` 或 `2026-11-04/` 作为历史证据。上方“尚未完成”等早期说明为初次核验时的历史文本，不代表当前状态。
