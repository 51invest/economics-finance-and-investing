# CHART-004 工业生产与铜：数据核验

核验日期：2026-12-29（R59 刷新；初次核验 2026-11-01）。

## 来源

- **工业生产**：Board of Governors of the Federal Reserve System, G.17 Industrial Production and Capacity Utilization
  - 发布页：<https://www.federalreserve.gov/releases/g17/current/default.htm>
  - 文件：FRB_g17_xml.zip（SDMX，`IP_MAJOR_INDUSTRY_GROUPS` 数据集，`SERIES_CODE=B50001`、`SA`、月度、单位 `Index:_2017_100`）
  - 许可：美国政府作品，公共领域，17 U.S.C. §105；证据 <https://www.copyright.gov/title17/92chap1.html>
  - 理事会发布页未对自有统计附加额外复用条件；`website-linking-policies.htm` 只提示外部链接站点可能受版权保护。理事会对背书的免责声明仍然适用，本记录不构成法律意见。
- **铜价**：World Bank Commodity Price Data (The Pink Sheet), Monthly Prices 工作表的 `Copper` 列
  - 页面：<https://www.worldbank.org/en/research/commodity-markets>
  - 文件：CMO-Historical-Data-Monthly.xlsx，更新日期 2026-10-02
  - 许可：CC BY 4.0；署名 World Bank Commodity Price Data (The Pink Sheet)

## 序列与变换

| 序列 ID | 定义 | 单位 | 频率 |
| --- | --- | --- | --- |
| US_INDUSTRIAL_PRODUCTION | G.17 工业生产总指数（季调） | 指数（2017 = 100） | 月度 |
| COPPER_MONTHLY | 铜月度名义价格，来源原值 | 美元/公吨 | 月度 |
| IP_INDEX | 工业生产 ÷ 2024-01 值 × 100 | 指数（2024-01 = 100） | 月度，本站计算 |
| COPPER_INDEX | 铜价 ÷ 2024-01 值 × 100 | 指数（2024-01 = 100） | 月度，本站计算 |

两条指数列按派生指标登记在 `docs/dataset-candidates.json`（`kind: derived-series`，记录输入 ID、公式、参数、软件版本与处理顺序）。2026-11-02 迁移：本列原记为 `COMMODITY_INDEX`，与 CHART-008 的白银指数共用同一 ID 却含义不同，已改为本图输入专属的 `COPPER_INDEX`；数值、原始文件摘要与取得时间未变。

工业生产在来源已做季节调整，铜价不做调整；两者都取来源月度原值，不插值。指数化是为了把量级相差两个数量级的两条序列放进同一面板比较，指数为本站算术。

## 快照

- 快照：`data/snapshots/2026-10-30/ip_copper.json`
- 观察期：2024-01 至 2026-09
- 观测数：33 个月（按月份取交集，只接受来源 `OBS_STATUS=A` 的观测）
- 缺失值：0
- 工业生产指数范围：99.2223–103.9506（2017 = 100）
- 铜价范围：8,305–14,474 美元/公吨
- 重基指数范围：99.59–173.57
- 原始文件：Federal Reserve G.17 zip + World Bank xlsx，快照保存字节数与 SHA-256 摘要
- 校验：月份唯一且升序、共同样本完整、数值范围合理、原始摘要匹配

## 验证图

![CHART-004 工业生产与铜预览](CHART-004.svg)

内部预览只把两条序列各自指数化后画在同一面板，用于验证链路与单位。同期共动不等于因果，也不足以支持"工业需求驱动铜价"这类结论；图表仍为 `planned`。

## 校验命令

```powershell
npm run data:ip
npm run check:data
```

## 尚未完成

- 工业生产与铜价的关系、滞后结构与解释需要研究复核；
- 理事会正在退役 Data Download Program，下载接口可能变化，需要后续复核接口可用性；
- 未发布到正式站点；
- 其余 3 条候选序列（截至 2026-11-01）仍待许可与定义核验。


## R59 数据刷新（2026-12-29）

- 新快照：`data/snapshots/2026-12-29/ip_copper.json`（snapshotId 2026-12-29）。
- 观察期：2024-01 至 2026-11；观测数：35；缺失值：0；全序列数值范围 99.14 至 14508.00。
- 本轮已重新从原始/官方源抓取并重算、重绘预览 SVG、运行 `verify-data`（errors 0）；旧快照保留在 `data/snapshots/2026-10-30/` 或 `2026-11-04/` 作为历史证据。上方“尚未完成”等早期说明为初次核验时的历史文本，不代表当前状态。
