# CHART-002 美国通胀与政策利率：数据核验

核验日期：2026-12-29（R59 刷新；初次核验 2026-11-01）。

## 来源

- **美国 CPI 同比**：Bank for International Settlements, Consumer prices statistics（长序列），数据流 `WS_LONG_CPI`，系列键 `M.US.771`
  - 接口：<https://stats.bis.org/api/v1/data/WS_LONG_CPI/M.US+JP+CN.628+771?startPeriod=2023-01&format=csv>
  - 主题页：<https://data.bis.org/topics/CPI>
  - 许可：BIS 统计使用许可条款，要求署名 BIS、不得暗示背书、用于商业产品时不得向用户额外收费
  - 许可证据：<https://data.bis.org/help/legal#terms-of-permitted-use-of-bis-statistics>
- **有效联邦基金利率**：Federal Reserve Bank of New York, EFFR
  - 接口：<https://markets.newyorkfed.org/api/rates/unsecured/effr/search.json>
  - 许可：纽约联储市场数据条款，要求署名

## 来源替代说明

原选题使用 BLS 官方 CPI。2026-10-30 与 2026-11-01 两次复核中 `www.bls.gov` 与 `api.bls.gov` 在本环境返回 HTTP 403，`fred.stlouisfed.org` 无法建立连接，OECD 与 ILOSTAT 接口需要未配置的应用密钥。因此美国 CPI 序列改记为 BIS 编制的国别消费者价格指数长序列。

口径差异必须保留在说明里：BIS 序列是重基到 2010 = 100 的指数同比变化，不是 BLS CPI-U 的原始指数水平或季节调整口径；BIS 由各国统计机构报送数据编制，数值与 BLS 直接发布值可能存在舍入与基期差异。

## 缺值

BIS 序列在 2025-10 返回 `OBS_STATUS = M` 且无值，快照按共同样本规则剔除该月，面板为 32 个月。验证图在该处断开，不插值、不沿用前值。

## 序列与变换

| 序列 ID | 定义 | 单位 | 频率 |
| --- | --- | --- | --- |
| US_CPI | BIS 编制的美国 CPI 同比变化，来源原值 | 百分比（同比） | 月度 |
| US_EFFECTIVE_FED_FUNDS | 有效联邦基金利率，来源日度原值 | 百分比（年化） | 日度，本站取月度算术平均 |

利率的月度均值是本站算术，来源原值为日度 EFFR；政策目标区间不在本图表达范围内。

## 快照

- 快照：`data/snapshots/2026-10-30/us-inflation-policy-rate.json`
- 观察期：2024-01 至 2026-09
- 观测数：32 个月（缺 2025-10）
- 美国 CPI 范围：2.3113–4.2487%
- EFFR 月度均值范围：3.6252–5.33%
- 原始文件：`data/raw/bis/long-cpi.csv`、`data/raw/nyfed/effr.json`，快照保存字节数与 SHA-256 摘要
- 校验：月份唯一且升序、数值范围合理、原始摘要匹配、登记与许可字段齐备

## 验证图

![CHART-002 美国通胀与政策利率预览](CHART-002.svg)

内部预览只把两条百分比序列放进同一面板，用于验证链路与单位。通胀与政策利率的传导、时滞与泰勒式规则解释尚未做研究复核，不能由本图得出"利率跟随通胀调整"的因果结论；图表仍为 `planned`。

## 校验命令

```powershell
npm run data:us-inflation
npm run check:data
```

## 尚未完成

- 图表设计、经济解释与政策利率口径需要研究复核；
- BLS 原序列仍不可得，若后续环境可访问，应回到 BLS 口径并记录差异；
- 未发布到正式站点。


## R59 数据刷新（2026-12-29）

- 新快照：`data/snapshots/2026-12-29/us-inflation-policy-rate.json`（snapshotId 2026-12-29）。
- 观察期：2024-01 至 2026-11；观测数：33；缺失值：2；全序列数值范围 2.31 至 5.33。
- 本轮已重新从原始/官方源抓取并重算、重绘预览 SVG、运行 `verify-data`（errors 0）；旧快照保留在 `data/snapshots/2026-10-30/` 或 `2026-11-04/` 作为历史证据。上方“尚未完成”等早期说明为初次核验时的历史文本，不代表当前状态。
