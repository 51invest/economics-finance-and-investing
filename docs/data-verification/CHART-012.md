# CHART-012 玉米与能源价格：数据核验

核验日期：2026-12-29（R59 刷新；初次核验 2026-11-01）。

## 来源

- **玉米与 WTI**：World Bank Commodity Markets, World Bank Commodity Price Data (The Pink Sheet), Monthly Prices 工作表的 `Maize` 与 `Crude oil, WTI` 两列
  - 页面：<https://www.worldbank.org/en/research/commodity-markets>
  - 文件：CMO-Historical-Data-Monthly.xlsx，更新日期 2026-10-02
  - 许可：CC BY 4.0；署名 World Bank Commodity Price Data (The Pink Sheet)
  - 许可证据：<https://www.worldbank.org/en/about/legal/terms-of-use-for-datasets>

两条序列来自同一张月度表，口径与时间戳一致，可直接比较。

## 来源替代说明

原选题 `WTI_SPOT` 计划使用 EIA 日度 WTI 现货价。2026-11-01 复核：EIA API 需要本环境未配置的密钥，历史下载入口返回 404 或导航错误页（周度与月度系列代码均失败），因此把 `WTI_SPOT` 改记为 `WTI_MONTHLY`（世界银行月度 WTI，CC BY 4.0）。频率由日度降为月度，图表含义随之改变，不再声称能反映日度波动或库存周度冲击。

## 序列与变换

| 序列 ID | 定义 | 单位 | 频率 |
| --- | --- | --- | --- |
| CORN_MONTHLY | 玉米月度名义价格，来源原值 | 美元/公吨 | 月度 |
| WTI_MONTHLY | WTI 原油月度名义价格，来源原值 | 美元/桶 | 月度 |
| CORN_INDEX | 玉米价 ÷ 2024-01 玉米价 × 100 | 指数（2024-01 = 100） | 月度，本站计算 |
| WTI_INDEX | WTI 价 ÷ 2024-01 WTI 价 × 100 | 指数（2024-01 = 100） | 月度，本站计算 |

两条指数列按派生指标登记在 `docs/dataset-candidates.json`（输入 ID、公式、参数、软件版本、处理顺序与许可依据）；`check:data` 逐月重算并与快照值比对。

价格取来源月度原值，不插值、不做季节调整。指数化是为了把每桶与每公吨两种量纲放进同一面板，指数为本站算术。

## 快照

- 快照：`data/snapshots/2026-10-30/corn-wti.json`
- 观察期：2024-01 至 2026-09
- 观测数：33 个月
- 缺失值：0
- 玉米范围：170.3–239.6 美元/公吨
- WTI 范围：57.9–99.1 美元/桶
- 重基指数范围：78.35–134.10
- 原始文件：World Bank xlsx，快照保存字节数与 SHA-256 摘要
- 校验：月份唯一且升序、共同样本完整、数值范围合理、原始摘要匹配

## 验证图

![CHART-012 玉米与能源价格预览](CHART-012.svg)

内部预览只把两条序列各自指数化后同轴比较，用于验证链路与单位。生物燃料、化肥与运输成本等传导渠道尚未评审，不能由本图得出"油价推动粮价"的结论；图表仍为 `planned`。

## 校验命令

```powershell
npm run data:energy
npm run check:data
```

## 尚未完成

- 玉米与能源价格的传导机制、滞后与弹性需要研究复核；
- EIA 日度 WTI 仍不可得（本站只取到世界银行月度价）；周度商业原油库存已于 2026-11-04 经 `https://ir.eia.gov/wpsr/psw00.csv` 取到并获准，CHART-006 不再阻塞（见 CHART-006.md）；
- 未发布到正式站点；
- 其余 3 条候选序列（截至 2026-11-01）仍待许可与定义核验。


## R59 数据刷新（2026-12-29）

- 新快照：`data/snapshots/2026-12-29/corn-wti.json`（snapshotId 2026-12-29）。
- 观察期：2024-01 至 2026-11；观测数：35；缺失值：0；全序列数值范围 57.90 至 239.60。
- 本轮已重新从原始/官方源抓取并重算、重绘预览 SVG、运行 `verify-data`（errors 0）；旧快照保留在 `data/snapshots/2026-10-30/` 或 `2026-11-04/` 作为历史证据。上方“尚未完成”等早期说明为初次核验时的历史文本，不代表当前状态。
