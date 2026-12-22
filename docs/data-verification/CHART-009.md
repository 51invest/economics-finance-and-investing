# CHART-009 黄金白银相对变化：数据核验

核验日期：2026-11-01。

## 来源

- **黄金与白银**：World Bank Commodity Markets, World Bank Commodity Price Data (The Pink Sheet), Monthly Prices 工作表的 `Gold` 与 `Silver` 两列
  - 页面：<https://www.worldbank.org/en/research/commodity-markets>
  - 文件：CMO-Historical-Data-Monthly.xlsx，更新日期 2026-10-02
  - 许可：CC BY 4.0；署名 World Bank Commodity Price Data (The Pink Sheet)
  - 许可证据：<https://www.worldbank.org/en/about/legal/terms-of-use-for-datasets>

两条序列来自同一份来源文件的同一张月度表，因此口径一致、可直接相除，不需要跨来源对齐。

## 序列与变换

| 序列 ID | 定义 | 单位 | 频率 |
| --- | --- | --- | --- |
| GOLD_MONTHLY | 黄金月度名义价格，来源原值 | 美元/金衡盎司 | 月度 |
| SILVER_MONTHLY | 白银月度名义价格，来源原值 | 美元/金衡盎司 | 月度 |
| GOLD_INDEX | 当月黄金价 ÷ 2024-01 黄金价 × 100 | 指数（2024-01 = 100） | 月度，本站计算 |
| SILVER_INDEX | 当月白银价 ÷ 2024-01 白银价 × 100 | 指数（2024-01 = 100） | 月度，本站计算 |
| GOLD_SILVER_RATIO | 当月黄金价 ÷ 当月白银价 | 每金衡盎司黄金对应的金衡盎司白银 | 月度，本站计算 |

三条本站计算列按派生指标登记在 `docs/dataset-candidates.json`（输入 ID、公式、参数、软件版本、处理顺序与许可依据）；`check:data` 逐月重算并与快照值比对。金银比为名义价之比，不是通胀调整后的相对价格。

价格使用来源月度原值，不插值、不做季节调整。指数和比率是本站对上述月度观测的算术变换，公开时必须与来源原值同时标注。

## 快照

- 快照：`data/snapshots/2026-10-30/gold-silver.json`
- 观察期：2024-01 至 2026-09
- 观测数：33 个月
- 缺失值：0
- 黄金范围：2,023–5,020 美元/金衡盎司
- 白银范围：22.7–92.1 美元/金衡盎司
- 指数范围：99.13–402.18
- 金银比范围：51.61–100.88
- 原始文件：World Bank xlsx，快照保存字节数与 SHA-256 摘要
- 校验：月份唯一且升序、共同样本完整、数值范围合理、原始摘要匹配

## 验证图

![CHART-009 黄金白银相对变化预览](CHART-009.svg)

内部预览上面板把两种金属各自指数化到同一起点，避免把 22 美元与 2,000 美元放在同一价格轴上；下面板是金银比。它只验证数据链路与单位，不构成"白银跑赢黄金"或任何方向性结论；图表仍为 `planned`。

## 校验命令

```powershell
npm run data:metals
npm run check:data
```

## 尚未完成

- 金银比的水平与变动怎样解释、与美元和实际利率的关系，需要研究复核；
- 图表设计、坐标轴与配色尚未评审，未发布到正式站点；
- 其余 3 条候选序列（截至 2026-11-01）仍待许可与定义核验。
