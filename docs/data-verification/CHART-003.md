# CHART-003 失业与通胀：数据核验

核验日期：2026-12-29（R59 刷新；初次核验 2026-11-04）。本文件记录数据来源、口径、质量检查与未决项；图表仍为 `planned`，未发布。

## 来源

- **失业率**：U.S. Bureau of Labor Statistics, Employment Situation，经 Federal Reserve Bank of St. Louis (FRED) 序列 `UNRATE` 取得
  - 数据端点：<https://fred.stlouisfed.org/graph/fredgraph.csv?id=UNRATE>（本轮 HTTP 200，14,211 字节，945 条月度观测 1948-01 至 2026-09）
  - 序列页：<https://fred.stlouisfed.org/series/UNRATE>（页面标注 Source: U.S. Bureau of Labor Statistics；Release: Employment Situation；Units: Percent, Seasonally Adjusted；Frequency: Monthly）
  - 许可：FRED legal 页面逐字条款 —— "These series may be under copyright or in the public domain and may be used without permission, provided you do not engage in any prohibited use."，并要求 "When using, please cite the data source and acknowledge that you obtained the data from FRED"
  - 署名：**Source: BLS via FRED**
- **CPI 年度同比**：Bank for International Settlements 汇编的美国消费者物价年率（BIS long consumer price flow）
  - 快照：`data/snapshots/2026-10-30/us-inflation-policy-rate.json`
  - 原件：`data/raw/bis/long-cpi.csv`
  - 许可：BIS statistics terms of permitted use（引用 BIS 为来源、不得暗示背书、非商业附加收费），详见 `docs/data-verification/CHART-002.md`

## 序列与变换

| 序列 ID | 定义 | 单位 | 频率 | 变换 |
| --- | --- | --- | --- | --- |
| US_UNEMPLOYMENT | 失业人数占劳动力百分比（16 岁及以上、居住于 50 州或哥伦比亚特区、非机构人口），季调 | percent, seasonally adjusted | 月度 | 无（来源月度值直接用，不插值、不平均） |
| US_CPI | BIS 汇编的美国 CPI 年度同比百分数（指数基期 2010 = 100） | percent, year on year | 月度 | 无（同上） |

两条序列按月份取**共同样本**。BIS 流与 BLS／FRED 序列在 **2025-10 同时无值**（两条来源在该月都没有给出数值；成因未在本环境的来源页说明中核对，此处不作推断），该月整期剔除且不插值：窗口 2024-01 至 2026-09 名义上 33 个月，实际配对 **32 个月**。

配对快照：`data/snapshots/2026-11-04/unemployment-inflation.json`
失业率单序列快照：`data/snapshots/2026-11-04/us-unemployment.json`
失业率原始件：`data/raw/fred/unrate.csv`（14,211 字节，sha256 `621ff6fadf50910c…`，全值见快照 `rawFiles`）

## 质量检查（由 `npm run check:data` 逐月复核）

- 观测数 32，缺失标记 1（`missingMonths: ["2025-10"]`），区间 2024-01 至 2026-09。
- 失业率区间 3.7% 至 4.5%；CPI 同比区间 2.3113% 至 4.2487%。
- 配对月份等于两条序列月份集合的交集，且与各自快照逐月一致（搬运数值，未重算）。
- 原始件字节数与 sha256 与快照登记一致。

## 布局裁定

`stacked-panels-different-measure`，`unitGroups: 2`：失业率是**水平比率**，CPI 是**同比变化率**，两者都写作百分数但不是同一量度，因此拆成上下两个共享横轴的面板、各自保留单一纵轴，不做双轴、也不同轴比较高低。规则文字沿用站内既定裁定（不同单位不共用纵轴、不做双轴；同单位不同口径须标注差异；docs/07-production-contracts.md）。2025-10 的缺口在图中以断点与标注呈现，不画成连续线。预览图 `docs/data-verification/CHART-003.svg` 由 `scripts/render-chart-003.mjs` 生成（4 条路径＝两条序列各被缺口切成两段）。

## 解释边界与未决项

- 32 个月的配对样本不足以支持"通胀上升导致失业率下降／上升"式的菲利普斯曲线因果解读；页面文字只能写共动观察。
- 失业率与 CPI 的**发布时点不同**（就业状况与 CPI 各有发布日期），本图按参考期月份对齐，不表现"当时可得"信息；若用于实时性讨论需另做时滞标注。
- 布局裁定由 `ai-assisted` 作出，图形视觉与无障碍仍需 AI 研究复核；AI 研究复核与记录未完成，因此 `status` 保持 `planned`，图表不进入发布产物。
- 本环境的 BLS 官网（www.bls.gov、api.bls.gov）返回 403，未能直接核对来源端原始发布；来源链为 BLS 经 FRED 取得，此点必须在页面来源区保留。


## R59 数据刷新（2026-12-29）

- 新快照：`data/snapshots/2026-12-29/unemployment-inflation.json`（snapshotId 2026-12-29）。
- 观察期：2024-01 至 2026-09；观测数：32；缺失值：0；全序列数值范围 2.31 至 4.50。
- 本轮已重新从原始/官方源抓取并重算、重绘预览 SVG、运行 `verify-data`（errors 0）；旧快照保留在 `data/snapshots/2026-10-30/` 或 `2026-11-04/` 作为历史证据。上方“尚未完成”等早期说明为初次核验时的历史文本，不代表当前状态。
