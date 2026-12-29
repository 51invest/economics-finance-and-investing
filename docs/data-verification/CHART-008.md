# CHART-008 白银与工业活动：数据核验

核验日期：2026-12-29（R59 刷新；初次核验 2026-11-01）。

## 来源

- **工业生产**：Board of Governors of the Federal Reserve System, G.17 Industrial Production and Capacity Utilization
  - 发布页：<https://www.federalreserve.gov/releases/g17/current/default.htm>
  - 文件：FRB_g17_xml.zip（SDMX，`IP_MAJOR_INDUSTRY_GROUPS` 数据集，`SERIES_CODE=B50001`、`SA`、月度、单位 `Index:_2017_100`）
  - 许可：美国政府作品，公共领域，17 U.S.C. §105；证据 <https://www.copyright.gov/title17/92chap1.html>
- **白银**：World Bank Commodity Price Data (The Pink Sheet), Monthly Prices 工作表的 `Silver` 列
  - 页面：<https://www.worldbank.org/en/research/commodity-markets>
  - 文件：CMO-Historical-Data-Monthly.xlsx，更新日期 2026-10-02
  - 许可：CC BY 4.0；署名 World Bank Commodity Price Data (The Pink Sheet)

## 序列与变换

| 序列 ID | 定义 | 单位 | 频率 |
| --- | --- | --- | --- |
| US_INDUSTRIAL_PRODUCTION | G.17 工业生产总指数（季调） | 指数（2017 = 100） | 月度 |
| SILVER_MONTHLY | 白银月度名义价格，来源原值 | 美元/金衡盎司 | 月度 |
| IP_INDEX | 工业生产 ÷ 2024-01 值 × 100 | 指数（2024-01 = 100） | 月度，本站计算 |
| SILVER_INDEX | 白银价 ÷ 2024-01 值 × 100 | 指数（2024-01 = 100） | 月度，本站计算 |

两条指数列按派生指标登记在 `docs/dataset-candidates.json`（`kind: derived-series`，记录输入 ID、公式、参数、软件版本与处理顺序）。2026-11-02 迁移：本列原记为 `COMMODITY_INDEX`，与 CHART-004 的铜指数共用同一 ID 却含义不同，已改为本图输入专属的 `SILVER_INDEX`；数值、原始文件摘要与取得时间未变。

白银的工业用途占比高，但本图只做同期共动检查，不能据此推断"工业活动决定银价"。工业生产在来源已做季节调整，白银价格不做调整。

## 快照

- 快照：`data/snapshots/2026-10-30/ip_silver.json`
- 观察期：2024-01 至 2026-09
- 观测数：33 个月（按月份取交集，只接受来源 `OBS_STATUS=A` 的观测）
- 缺失值：0
- 工业生产指数范围：99.2223–103.9506（2017 = 100）
- 白银范围：22.7–92.1 美元/金衡盎司
- 重基指数范围：99.13–402.18
- 原始文件：Federal Reserve G.17 zip + World Bank xlsx，快照保存字节数与 SHA-256 摘要
- 校验：月份唯一且升序、共同样本完整、数值范围合理、原始摘要匹配

## 验证图

![CHART-008 白银与工业活动预览](CHART-008.svg)

内部预览把两条序列各自指数化到同一起点后同轴比较，只验证数据链路与单位；图表仍为 `planned`。

## 校验命令

```powershell
npm run data:ip
npm run check:data
```

## 尚未完成

- 白银工业需求占比与价格关系的解释需要研究复核，不能用单图给出因果结论；
- 未发布到正式站点；
- 其余 3 条候选序列（截至 2026-11-01）仍待许可与定义核验。


## R59 数据刷新（2026-12-29）

- 新快照：`data/snapshots/2026-12-29/ip_silver.json`（snapshotId 2026-12-29）。
- 观察期：2024-01 至 2026-11；观测数：35；缺失值：0；全序列数值范围 22.70 至 402.18。
- 本轮已重新从原始/官方源抓取并重算、重绘预览 SVG、运行 `verify-data`（errors 0）；旧快照保留在 `data/snapshots/2026-10-30/` 或 `2026-11-04/` 作为历史证据。上方“尚未完成”等早期说明为初次核验时的历史文本，不代表当前状态。
