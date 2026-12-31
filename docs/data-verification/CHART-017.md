# CHART-017 美国全国与 20 城房价指数 数据核验

- 数据来源：FRED 序列 CSUSHPINSA（原发布方经 FRED 引用，取数 2026-12-29）（https://fred.stlouisfed.org/series/CSUSHPINSA）
- 快照：`data/snapshots/2026-12-31/us-house-prices-national-20city.json`，整理自 2026-12-29 cleared 天文台快照中的真实序列（无新抓取、无合成、无插值）。
- 期间：1987-01 至 2026-10；观测数：478；序列数：2。
- 单位与口径：S&P CoreLogic Case-Shiller 全国与 20 城房价指数（月度，季调，指数口径以来源为准）；20 城指数起始较晚，缺失月份不补值。
- 许可：FRED 引用条款；原始序列版权归各自发布方，非商业展示并署名。
- AI-only 复核日期：2026-12-31（humanSignoff 保持 pending，无人工签字）。
