# CHART-011 欧元区通胀与利率：数据核验

核验日期：2026-12-29（R59 刷新；初次核验 2026-10-30）。

本图欧元区通胀列于 2026-11-05 改用 ECB 新的 HICP 数据集（序列键 HICP.M.U2.N.000000.4D0.ANR）。旧的 ICP 数据集依 ECB 原文自 2026-02-04 停用并被 HICP 数据集替代；窗口由 2024-01 至 2025-12 延长到 2024-01 至 2026-09，且只取 OBS_STATUS 为 A 的观测。新旧两版在 2015-01 至 2025-12 的 132 个重叠月上最大绝对差 0.1 个百分点、平均 0.0045 个百分点。

## 替代原因

P04 的首选四图包含 CHART-002 美国通胀与政策利率。2026-10-30 复核时访问 BLS 公共 API、API v2 和 download.bls.gov 均返回 HTTP 403，无法取得官方 CPI 快照，因此按数据规范记录阻塞，并选择同源、可核验的 CHART-011 作为替代验证图。2026-11-01 CHART-002 改用 BIS 编制的美国 CPI 长序列建立快照（见 [CHART-002.md](CHART-002.md) 的口径差异说明），本图作为欧元区选题的验证仍然成立。

## 来源

- **HICP**：European Central Bank Data Portal, HICP overall index, annual rate of change, euro area (changing composition)
  - Series key：`HICP.M.U2.N.000000.4D0.ANR`
  - 定义：HICP 总体指数年度变化率，百分比；未季调、未工作日调整；来源机构为 Eurostat
  - 许可：ECB 统计使用条款；需要署名；来源 European Central Bank
- **存款便利利率**：ECB Data Portal, Deposit facility, date of changes, level
  - Series key：`FM.D.U2.EUR.4F.KR.DFR.LEV`
  - 定义：欧央行存款便利利率，年化百分比；取每月最后一个可得日的利率状态
  - 许可：ECB 统计使用条款；需要署名

## 快照

- 快照：`data/snapshots/2026-11-04/euro-area-inflation-policy-rate.json`
- 共同观察期：2024-01 至 2025-12
- 观测数：24 个月，0 缺失
- HICP 范围：1.7%–2.8%
- 存款便利利率范围：2.0%–4.0%
- 原始文件：2 个 ECB CSV，快照保存字节数与 SHA-256 摘要
- 注意：该 HICP 序列在当前数据源中截至 2025-12；图表是历史验证样张，不声称展示 2026 年最新通胀。

## 验证图

![CHART-011 欧元区通胀与利率预览](CHART-011.svg)

两条序列都以百分比表示，因此使用同一纵轴；没有把不同单位强行放在双轴上。图表仍为 `planned`，经济解释和研究复核尚未完成。

## 校验命令

```powershell
npm run data:ecb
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

仍需真人判断：改版前后欧元区水平能否直接连续比较，以及与各国 CPI 的可比性表述（见 `docs/chart-register.json` 的 CHART-011 researchReview 待办）。

## 尚未完成

- CHART-011 的图表设计、通胀与政策利率关系解释、领先滞后和因果区分需要研究复核；
- 正式站点未发布该图；
- 第 4 张验证图（优先 CHART-006，若 EIA 访问受阻则记录并选替代）仍待完成；
- 其余 3 条候选序列（截至 2026-11-01）的许可与定义仍待核验。


## R59 数据刷新（2026-12-29）

- 新快照：`data/snapshots/2026-12-29/euro-area-inflation-policy-rate.json`（snapshotId 2026-12-29）。
- 观察期：2024-01 至 2026-11；观测数：35；缺失值：0；全序列数值范围 1.70 至 4.00。
- 本轮已重新从原始/官方源抓取并重算、重绘预览 SVG、运行 `verify-data`（errors 0）；旧快照保留在 `data/snapshots/2026-10-30/` 或 `2026-11-04/` 作为历史证据。上方“尚未完成”等早期说明为初次核验时的历史文本，不代表当前状态。
