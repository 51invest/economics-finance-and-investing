# CHART-010 主要经济体通胀比较：数据核验

核验日期：2026-11-01（首次）；2026-11-05 延长窗口并更换英国序列来源。

## 序列与来源

| 序列 ID | 指标 | 出版方 | 单位 | 频率 |
| --- | --- | --- | --- | --- |
| US_CPI | 美国 CPI 年度同比 | BIS 汇编（原始编制方美国劳工统计） | percent, year on year | 月度 |
| JP_CPI | 日本 CPI 年度同比 | BIS 汇编 | percent, year on year | 月度 |
| CN_CPI | 中国 CPI 年度同比 | BIS 汇编 | percent, year on year | 月度 |
| UK_CPI | 英国 CPI 年度同比 | BIS 汇编（2026-11-05 起；原为 ONS 直接发布） | percent, year on year | 月度 |
| EA_HICP | 欧元区 HICP 年度变化率 | ECB / Eurostat | percent (annual rate of change) | 月度 |

端点：BIS `https://stats.bis.org/api/v1/data/WS_LONG_CPI/M.US+JP+CN+GB.628+771?startPeriod=2015-01&format=csv`；ECB `https://data-api.ecb.europa.eu/service/data/ICP/M.U2.N.000000.4.ANR?format=csvdata`；ONS `consumerpriceinflationdetailedreferencetables.xlsx`（仅作交叉核对，不再用于绘图）。

## 窗口为什么是 2015-01 至 2025-12

- 原快照只有 2024-01 至 2025-12 共 23 个月，复核意见明确写着“不足以支撑‘谁更持久’的排序结论”。
- 延长受两个边界约束：BIS 长序列在本仓抓取范围内自 2015-01 起可用；欧元区 ICP 序列止于 2025-12。
- 英国为何改取 BIS 汇编值：ONS 现行发布文件的 Table 1 只带最近 37 个月（本文件实测 2023-09 至 2026 年），无法覆盖 2015 起的窗口；与其在同一序列里混用两个出版方，整条改用 BIS 汇编值，使美国/日本/中国/英国四条同属一个家族。
- 交叉核对（快照 `ukSourceCrossCheck`）：28 个重叠月份（2023-09 至 2025-12），最大绝对差 0.0864 个百分点，平均绝对差 0.0413 个百分点；绘图取 BIS 值，ONS 值不参与绘图。
- 欧元区为何没有 2026 年数据：ECB 在该数据集 2025-11 观测的 `OBS_COM` 字段原文说明，自 2026-02-04 起欧元区 HICP 按 Eurostat 方法论改版，ECB 同日停用现有 ICP 数据集并替换为新的 HICP 数据集。逐字文本随快照 `revisionNotes` 保存；这不是抓取失败，也不是本站截断。

## 缺失与非实际观测

- 剔除月份：2025-10（BIS 美国 CPI 该月 OBS_STATUS 为 M，无值；整月剔除，不插值）。
- 非实际观测（快照 `nonActualObservations`）：ECB: 2025-06: OBS_STATUS E, 2025-10: OBS_STATUS E。
- 观测数：131 个月；单位一致性：五条均为每年百分数，可共用纵轴（口径差异在图注、单位区与来源区保留）。

## 数值范围

| 序列 | 最小 | 最大 |
| --- | --- | --- |
| US_CPI | -0.199517 | 9.059758 |
| JP_CPI | -1.117318 | 4.352679 |
| CN_CPI | -0.802499 | 5.620142 |
| EA_HICP | -0.6 | 10.6 |
| UK_CPI | -0.1998 | 11.091549 |

## 快照

- 快照：`data/snapshots/2026-11-04/major-economies-cpi.json`（生成脚本 `scripts/build-major-economies-cpi-snapshot.py`）
- 抓取日期（快照 `sourceRetrievedAt`）：BIS 2026-11-05、ECB 2026-11-04、ONS 2026-11-04
- 原始文件的字节数与 SHA-256 记入快照 `rawFiles`，由 `check:data` 校验

## 验证图

![CHART-010 主要经济体通胀比较预览](CHART-010.svg)

纵轴刻度与横轴标签由数据范围与窗口动态生成（不再硬编码 −1%…5% 与 2024/2025 标签）。

## 校验命令

```powershell
npm run data:cpi
npm run check:data
```


## 改版口径的官方出处（2026-11-05 取证）

出处：Eurostat HICP 参考元数据 <https://ec.europa.eu/eurostat/cache/metadata/en/prc_hicp_esms.htm>（本仓缓存 docs/data-evidence/hicp-prc-hicp-esms-htm-.html，236,082 字节，抓取 2026-11-05；页面自述 Metadata last certified / last posted / last update 均为 **4 February 2026**）。

逐字引用：

- **§3.2**：“As established in EU regulation 2024/3159, starting with the publication of the January 2026 data, a revised classification (ECOICOP version 2), identical to the United Nations 2018 classification down to the 5 digit level, is applied for the full series.”
- **§3.4**：“From 2026, the base year 2025=100 together with a new the classification ECOICOP version 2 comes into force.”
- **§3.9**：“From 2026, the HICP index reference period is 2025=100, as set in EU regulation 2025/1182. Indices are available in the ECOICOP version 2 datasets in the common index reference periods 2025=100 and 2015=100.”
- **§15.2**：“Potential breaks in the HICP data for January 2026 are possible as a result of the classification changes and the applied methodological change for the series compilation.”
- **§15.3**：“The HICP datasets to be used are now those compiled under the ECOICOP version 2 classification and the dataset ECOICOP1 is archived and frozen.”

法源：Regulation (EU) 2016/792（HICP 与房价指数的现行框架，并见 2024/3159 与 2025/1182）。

对本图的含义：
1. 两画的是**年度变化率**，比率不随指数基期（改为 2025=100）改变，因此基期改版不构成本图的口径断裂；
2. 分类改用 ECOICOP version 2 且适用于全序列，官方明示 2026 年 1 月**可能出现断点**；
3. 本仓旧 ICP 流止于 2025-12，无法用同一条序列跨 2026-01 检验断点，因此只能引用官方“可能出现”的表述，不得由本站数据宣称有无断点；
4. 新旧两版在 2015-01 至 2025-12 重叠 132 个月的最大绝对差 0.1 个百分点、平均 0.0045 个百分点（快照 eaMethodologyComparison），差异集中在分类改类影响较大的月份。

仍需真人判断：改版前后欧元区水平能否直接连续比较，以及与各国 CPI 的可比性表述（见 `docs/chart-register.json` 的 CHART-010 researchReview 待办）。

## 尚未完成

- 2026 年起欧元区 HICP 新数据集的接入（端点、系列键、许可与口径差异说明）需由 Eurostat／ECB 官方页面确定，不能沿用已停用的 ICP 键；
- “谁更持久”的排序结论仍需真人研究复核，`researchReview.state` 保持 `issues`；
- 图表仍为 `planned`、`/charts/` 保持 noindex，未发布到正式站点。


## R59 数据刷新（2026-12-29）

- 新快照：`data/snapshots/2026-12-29/major-economies-cpi.json`（snapshotId 2026-12-29）。
- 观察期：2015-01 至 2026-11；观测数：141；缺失值：2；全序列数值范围 -1.12 至 11.09。
- 本轮已重新从原始/官方源抓取并重算、重绘预览 SVG、运行 `verify-data`（errors 0）；旧快照保留在 `data/snapshots/2026-10-30/` 或 `2026-11-04/` 作为历史证据。上方“尚未完成”等早期说明为初次核验时的历史文本，不代表当前状态。
