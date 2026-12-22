# 数据目录

本目录保存正式图表的数据来源快照。当前包含 CHART-001 美国国债期限结构、CHART-002 美国通胀与政策利率、CHART-004 工业生产与铜、CHART-005 黄金与实际利率、CHART-007 汇率与美欧利率差、CHART-008 白银与工业活动、CHART-009 黄金白银相对变化、CHART-010 主要经济体通胀比较、CHART-011 欧元区通胀与利率与 CHART-012 玉米与能源价格。

## 结构

```text
data/
  raw/treasury-yield-curve/2024.csv
  raw/treasury-yield-curve/2025.csv
  raw/treasury-yield-curve/2026.csv
  raw/treasury-real-yield/2024.csv
  raw/treasury-real-yield/2025.csv
  raw/treasury-real-yield/2026.csv
  raw/worldbank/CMO-Historical-Data-Monthly.xlsx
  raw/fed-g17/FRB_g17_xml.zip
  raw/fed-h10/
  raw/ecb/hicp.csv
  raw/ecb/dfr.csv
  raw/ecb/eurusd.csv
  raw/nyfed/effr.json
  raw/bis/long-cpi.csv
  raw/bis/cbpol-jp.csv
  raw/ons/cpi-detailed-reference-tables.xlsx
  snapshots/2026-10-30/treasury-yield-curve.json
  snapshots/2026-10-30/us-inflation-policy-rate.json
  snapshots/2026-10-30/major-economies-cpi.json
  snapshots/2026-10-30/gold-real-yield.json
  snapshots/2026-10-30/gold-silver.json
  snapshots/2026-10-30/ip_copper.json
  snapshots/2026-10-30/ip_silver.json
  snapshots/2026-10-30/corn-wti.json
  snapshots/2026-10-30/euro-area-inflation-policy-rate.json
  snapshots/2026-10-30/eurusd-rate-differential.json
```

- `raw/` 保存从 U.S. Department of the Treasury 下载的原始 CSV；
- `snapshots/` 保存规范化后的观测、来源、单位、许可、原始文件摘要和校验结果；
- 快照中的每个观察值都是来源发布值，没有插值、季节调整或前向填充。

## 来源与许可

Treasury 收益率、Federal Reserve G.17 与 H.10 属于美国政府作品，按 17 U.S.C. §105 记录为公共领域。World Bank Commodity Price Data (The Pink Sheet) 使用 CC BY 4.0；ECB 与 NY Fed 统计需要署名；ONS 英国 CPI 按 Open Government Licence v3.0 记录；BIS 统计按其"使用不受限制，但须署名 BIS、不得暗示背书、用于商业产品时不得向用户额外收费"的条款记录，证据见 <https://data.bis.org/help/legal#terms-of-permitted-use-of-bis-statistics>；本站为非商业免费网站，不就该数据向用户收费，与该条款一致。记录都在快照的 `license` 字段和[数据集登记](../docs/dataset-candidates.json)中。该记录不是法律意见，也不表示来源机构为本项目背书。

## 命令

```powershell
npm run data:fetch      # 下载 2024 至当前年的 Treasury CSV
npm run data:snapshot   # 解析并生成快照
npm run data:chart      # 生成 CHART-001 静态预览
npm run data:gold       # 下载实际收益率与 World Bank 黄金，生成 CHART-005 快照和预览
npm run data:metals     # 下载 Pink Sheet，生成 CHART-009 黄金白银快照和预览
npm run data:ip         # 下载 Fed G.17，生成 CHART-004 铜与 CHART-008 白银快照和预览
npm run data:energy     # 生成 CHART-012 玉米与 WTI 快照和预览
npm run data:ecb        # 下载 ECB HICP 与存款便利利率，生成 CHART-011 快照和预览
npm run data:fx         # 下载 ECB 汇率与 NY Fed EFFR，生成 CHART-007 快照和预览
npm run data:us-inflation # 下载 BIS 美国 CPI 与 NY Fed EFFR，生成 CHART-002 快照和预览
npm run data:cpi        # 下载 BIS 与 ONS，生成 CHART-010 快照和预览（复用 data:ecb 已下载的 hicp.csv）
npm run check:data      # 校验十张快照、摘要、许可与图表引用
npm run data:update     # 依次执行下载、快照、预览和校验
```

## 发布边界

快照只证明数据可取得、定义与许可已记录；CHART-001、CHART-002、CHART-004、CHART-005、CHART-007、CHART-008、CHART-009、CHART-010、CHART-011 与 CHART-012 仍为 `planned`，图表设计、经济解释和研究复核尚未完成。当前不把真实数据发布到站点，也不把快照当作投资建议。

`data/raw` 现在约 17 MB（Fed G.17 zip 8.3 MB、ECB 3.2 MB、ONS 明细表 xlsx 2.1 MB、Fed H.10 zip 2.0 MB、Pink Sheet xlsx 0.6 MB 等）。公开仓不提交这些原始文件：数据仓只在 CI 里按 `npm run data:*` 现场下载并生成快照，提交快照与许可记录即可；七个部署仓只收 `dist/<site>` 产物，不含 `data/`、`scripts/` 或测试报告。
