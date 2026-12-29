# CHART-006 原油价格与商业原油库存：数据核验

核验日期：2026-12-29（R59 刷新；初次核验 2026-11-04）。

## 来源

- **WTI 月度价**：World Bank Commodity Price Data (The Pink Sheet), Monthly Prices 工作表的 `Crude oil, WTI` 列
  - 文件：<https://thedocs.worldbank.org/en/doc/74e8be41ceb20fa0da750cda2f6b9e4e-0050012026/related/CMO-Historical-Data-Monthly.xlsx>（本环境抓取 2026-11-04，587,760 字节）
  - 许可：CC BY 4.0；证据 <https://www.worldbank.org/en/about/legal/terms-of-use-for-datasets>

- **商业原油库存**：U.S. Energy Information Administration, Weekly Petroleum Status Report，系列 `WCESTUS1`（全美，周三为周末日）
  - 文件：<https://ir.eia.gov/wpsr/psw00.csv>（抓取 2026-11-04，90,498 字节，发布日 2026-11-04，序列 2020-10-30 至 2026-10-30 共 314 行）
  - 许可逐字：“U.S. government publications are in the public domain and are not subject to copyright protection.”
  - 许可证据：<https://www.eia.gov/about/copyrights_reuse.php>（抓取 2026-11-04）

## 阻塞如何解开

2026-11-01 的结论是 EIA 不可得：dnav 系列页返回导航错误页、dnav XLS 为 404、API 需要本环境未配置的密钥。该结论对那三条路径仍然成立。
本轮改用 EIA 站点内的周度发布文件 `https://ir.eia.gov/wpsr/psw00.csv`（HTTP 200，机读 CSV，含 Release_Date、Date、Region、Sourcekey、Value、Suppression_Flag 六列），
因此 `US_COMMERCIAL_CRUDE_STOCKS` 由 candidate 转为 allowed；序列 ID、单位与经济含义未变，变的只是取数路径。

## 序列与变换

| 序列 ID | 定义 | 单位 | 频率 | 类型 |
| --- | --- | --- | --- | --- |
| WTI_MONTHLY | Pink Sheet 月度 WTI 名义价 | USD per barrel | 月度 | 来源原值 |
| US_COMMERCIAL_CRUDE_STOCKS | EIA 周度商业原油库存 | thousand barrels (a stock level, not a flow) | 周度 | 来源原值 |
| CRUDE_STOCKS_MONTH_END | 同一自然月内最后一个周末观测（不平均、不插值） | thousand barrels | 月度 | 本站派生 |

派生列登记在 `docs/dataset-candidates.json`（输入 ID、公式、机读 `formulaSpec`（op `last-in-month`）、参数、处理顺序、软件版本、容差与许可依据）；
`check:data` 逐月按 `snapshot.sourceRows` 中的周度原值重算月末值并与快照比对。

## 快照

- 快照：`data/snapshots/2026-11-04/crude-wti-stocks.json`
- 观察期：2024-01 至 2026-09（33 个月）；窗口内周度原值 143 行随快照保存
- WTI 范围：57.9–99.1 美元/桶；库存月末值范围：406,987–461,636 千桶；库存月度变化区间 −5.85% 至 +5.98%
- 实算相关：水平 0.4064、月度变化 0.4546（n=33）
- 原始文件：CSV 与 XLSX 的字节数与 SHA-256 记入快照 `rawFiles`
- 校验：月份唯一且升序、月末值可由周度原值重算、单位与登记一致、范围合理、原始摘要匹配

## 验证图

![CHART-006 原油价格与商业原油库存预览](CHART-006.svg)

预览为上下分面：上轴美元/桶，下轴千桶，两轴单位不同因此不共轴、不做双轴、不指数化。

## 校验命令

```powershell
npm run data:stocks
npm run check:data
```

## 尚未完成

- 库存与价格关系的经济解释（季节性检修、战略储备投放、炼厂开工率等）未经研究复核，`researchReview.state` 仍为 `issues`；
- 月度月末取值掩盖月内波动，任何累库/去库结论需回到周度原值；
- 图表仍为 `planned`，未发布到正式站点，`/charts/` 保持 noindex；
- 真人研究复核与签字未完成。


## R59 数据刷新（2026-12-29）

- 新快照：`data/snapshots/2026-12-29/crude-wti-stocks.json`（snapshotId 2026-12-29）。
- 观察期：2024-01 至 2026-10；观测数：34；缺失值：0；全序列数值范围 57.90 至 461636.00。
- 本轮已重新从原始/官方源抓取并重算、重绘预览 SVG、运行 `verify-data`（errors 0）；旧快照保留在 `data/snapshots/2026-10-30/` 或 `2026-11-04/` 作为历史证据。上方“尚未完成”等早期说明为初次核验时的历史文本，不代表当前状态。
