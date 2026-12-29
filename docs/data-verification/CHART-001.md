# CHART-001 美国期限结构：数据核验

核验日期：2026-12-29（R59 刷新；初次核验 2026-10-30）。

## 来源

- 机构：U.S. Department of the Treasury
- 数据集：Daily Treasury Par Yield Curve Rates
- 页面：<https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve&field_tdr_date_value=2026>
- 原始 CSV：2024、2025、2026 三年，保存在 `data/raw/treasury-yield-curve/`
- 许可：美国政府作品，按 17 U.S.C. §105 记录为公共领域；证据见 <https://www.copyright.gov/title17/92chap1.html>

## 序列与定义

| 序列 ID | 字段 | 定义 | 单位 | 频率 |
| --- | --- | --- | --- | --- |
| US_TREASURY_3M | 3 Mo | 3 个月期固定到期国债平价收益率 | 年化百分比 | 日度 |
| US_TREASURY_2Y | 2 Yr | 2 年期固定到期国债平价收益率 | 年化百分比 | 日度 |
| US_TREASURY_10Y | 10 Yr | 10 年期固定到期国债平价收益率 | 年化百分比 | 日度 |

这些是平价收益率曲线利率，不是债券价格、票息或通胀调整收益率；不适用季节调整。数据只在交易日发布，缺失的日历日期不是零值。

## 快照

- 快照：`data/snapshots/2026-10-30/treasury-yield-curve.json`
- 观察期：2024-01-02 至 2026-10-29
- 观测数：707
- 缺失值：0
- 数值范围：3.38% 至 5.52%
- 原始文件：3 个 CSV，快照保存字节数与 SHA-256 摘要
- 校验：日期唯一且升序；三年数据无重复；超过 10 天的间隔为 0；所有值在合理范围内

## 验证图

![CHART-001 期限结构预览](CHART-001.svg)

这是一个内部静态预览，用于验证 CSV、快照、单位、日期和绘图链路；它不是已发布图表，经济解释和图表设计仍需复核。

## 校验命令

```powershell
npm run check:data
```

校验脚本检查快照字段、观察值、原始文件摘要、数据集许可、来源字段和 CHART-001 引用。它不判断曲线形状的经济含义，也不完成图表设计或研究复核。

## 尚未完成

- CHART-001 仍为 `planned`，没有发布真实图表；
- 曲线形态、期限溢价、倒挂解释和图表设计需要研究复核；
- 另外 21 条候选序列和其余三张验证图尚未完成同等核验；
- 数据快照尚未接入正式站点或生产构建。


## R59 数据刷新（2026-12-29）

- 新快照：`data/snapshots/2026-12-29/treasury-yield-curve.json`（snapshotId 2026-12-29）。
- 观察期：2024-01-02 至 2026-12-28；观测数：746；缺失值：0；全序列数值范围 3.38 至 5.52。
- 本轮已重新从原始/官方源抓取并重算、重绘预览 SVG、运行 `verify-data`（errors 0）；旧快照保留在 `data/snapshots/2026-10-30/` 或 `2026-11-04/` 作为历史证据。上方“尚未完成”等早期说明为初次核验时的历史文本，不代表当前状态。
