# CHART-013 美国 M1 与 M2 货币供应 数据核验

- 数据来源：FRED 序列 M1SL（原发布方经 FRED，取数 2026-12-29）（https://fred.stlouisfed.org/series/M1SL）
- 快照：`data/snapshots/2026-12-31/us-m1-m2-money-supply.json`，整理自 2026-12-29 cleared 天文台快照中的真实序列（无新抓取、无合成、无插值）。
- 期间：1959-01 至 2026-11；观测数：815；序列数：2。
- 单位与口径：美国 M1 与 M2 货币供应量（月度，季调，十亿美元），两条真实 FRED 序列按同一月份对齐，缺失月份不插值。
- 许可：FRED 引用条款；原始序列版权归各自发布方，非商业展示并署名。
- AI-only 复核日期：2026-12-31（humanSignoff 保持 pending，无人工签字）。
