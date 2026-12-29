# CHART-007 汇率与美欧利率差：数据核验

核验日期：2026-12-29（R59 刷新；初次核验 2026-10-30）。

## 替代原因

P04 的首选四图包含 CHART-006 原油与库存。当前环境没有配置 EIA API 密钥，未取得官方 WTI 或库存快照，因此记录阻塞并用 CHART-007 作为第四张验证图。没有使用非官方油价或合成库存替代。

## 来源

- **EUR/USD**：European Central Bank, EUR/USD daily reference rate
  - Series key：`EXR.D.USD.EUR.SP00.A`
  - 定义：每欧元多少美元；本快照取月度平均
  - 许可：ECB 统计使用条款；需要署名
- **EFFR**：Federal Reserve Bank of New York, Effective federal funds rate
  - 定义：有效联邦基金利率，年化百分比；本快照取月度平均
  - 许可：NY Fed 市场数据；需要署名
- **存款便利利率**：ECB Data Portal, Deposit facility, level
  - 定义：存款便利利率，年化百分比；取每月最后一个可得日的利率状态
  - 许可：ECB 统计使用条款；需要署名

## 快照

- 快照：`data/snapshots/2026-10-30/eurusd-rate-differential.json`
- 观察期：2024-01 至 2026-09
- 观测数：33 个月，0 缺失
- EUR/USD 范围：1.0354–1.1824 美元/欧元
- 利差范围：1.249–2.330 个百分点
- 原始文件：ECB EUR/USD CSV、ECB DFR CSV、NY Fed EFFR JSON，快照保存字节数与 SHA-256 摘要
- 利差定义为月度平均 EFFR 减月末 DFR；EFFR 是市场利率，DFR 是政策工具利率，差值不是无风险套利利差
- 利差列 ID 为 `RATE_DIFFERENTIAL`，与三条输入序列一同按派生指标登记在 `docs/dataset-candidates.json`（输入 ID、公式、参数、软件版本、处理顺序与许可依据）；`check:data` 每月重算该列并与快照值比对

## 验证图

![CHART-007 汇率与美欧利率差预览](CHART-007.svg)

使用上下两个面板，分别显示汇率和利差，避免把美元/欧元与百分点放在同一纵轴。图表仍为 `planned`，经济解释和研究复核尚未完成。

## 校验命令

```powershell
npm run data:fx
npm run check:data
```

## 尚未完成

- 汇率与利差的关系、方向、领先滞后和因果解释需要研究复核；
- 未发布到正式站点；
- 其余 3 条候选序列（截至 2026-11-01）仍待许可与定义核验；
- CHART-001/005/007/011 的图表设计、研究结论和正式发布仍未完成。


## R59 数据刷新（2026-12-29）

- 新快照：`data/snapshots/2026-12-29/eurusd-rate-differential.json`（snapshotId 2026-12-29）。
- 观察期：2024-01 至 2026-10；观测数：34；缺失值：0；全序列数值范围 1.04 至 5.33。
- 本轮已重新从原始/官方源抓取并重算、重绘预览 SVG、运行 `verify-data`（errors 0）；旧快照保留在 `data/snapshots/2026-10-30/` 或 `2026-11-04/` 作为历史证据。上方“尚未完成”等早期说明为初次核验时的历史文本，不代表当前状态。
