---
lang: zh-CN
title: 2020 年 4 月 WTI 负价格：交割、库容与保证金
slug: wti-negative-price-april-2020-delivery-storage-margin
summary: >-
  5 月合约在到期前一天从 17.73 美元跌到 −37.63
  美元。把库容、交割规则和保证金机制放在同一张时间表上，才能理解负价格不是“油不要钱”，而是持仓无法交割。
---


## 背景与时间线

2020 年初，全球原油已经供过于求；新冠疫情导致需求骤降，美国炼厂开工率和航空燃料需求大幅下降。库欣（Cushing）是美国 WTI 期货的交割地，原油不断流入，可用库容快速下降。4 月 20 日是 5 月合约的最后一个交易日，5 月合约在当天到期，买方若不平仓就必须接受实物交割[4]。

4 月 20 日开盘时，5 月合约价格约为每桶 17.73 美元；到收盘结算，价格跌到每桶 −37.63 美元，盘中最低触及 −40.32 美元。5 月与 6 月合约的价差从上一交易日的 −6.76 美元扩大到 −58.06 美元。第二天，5 月合约在到期时最终结算为每桶 10.01 美元，说明负价格是到期前的局部现象，不是原油的长期价值[4]。

同一天，持有 5 月合约的多头面临两个选择：平仓，或接受实物交割并找到库容。库容不足时，平仓成为唯一可行动作；当所有人都要在同一时间平仓，买盘消失，价格可以跌破零。负价格意味着卖方愿意付钱让买方接货，因为接货后的仓储和处置成本更高。

## 可获得的信息与主体

主要主体包括：NYMEX 的 WTI 期货合约、CME 清算所、持有 5 月合约多头的交易商、库欣的储油设施所有者、以及为客户处理保证金和交易的经纪商。CME 在 4 月 20 日允许负价格交易，此前已向监管机构预告；这使价格可以在负区间发现，而不是被规则强行停在零[4]。

多头的决策不是“看多还是看空”，而是“能否在到期前找到库容”。若没有库容，持仓不再是资产，而是负债：每桶需要支付仓储、运输和处置费用。空头知道多头无法交割，便可以在到期前把价格压到负值；这不是操纵，而是交割约束的定价。

经纪商的决策同样关键。若交易系统不能显示或接受负价格，客户无法下负价限价单，也无法正确计算保证金；系统会把“价格为负”当成错误。技术准备不足会把市场风险变成操作风险，进而放大损失。

## 结果与数字链

关键数字：开盘 17.73 美元/桶，结算 −37.63 美元/桶，盘中最低 −40.32 美元/桶；5—6 月价差从 −6.76 扩大到 −58.06 美元/桶；到期最终结算 10.01 美元/桶；合约到期日为 4 月 21 日[4]。

把这些数字放进一条链：库存上升 → 库容下降 → 多头无法交割 → 平仓集中 → 买盘消失 → 价格跌破零 → 保证金和系统压力上升。价格跌幅约 55 美元/桶，而价差扩大约 51 美元/桶，说明近月合约的相对弱势是核心，不是全球原油均价。

负价格不是“每桶油倒贴 37.63 美元”的普遍价格，而是特定交割地、特定合约、特定到期日的结算价。把 5 月合约的价格当成现货价格，会得出“原油价值为负”的错误结论；正确的读法是“在库欣交割的 5 月期货，在到期前的边际持仓价值为负”。

## 机制

第一层是库容约束。WTI 是实物交割合约，交割地库欣的库容有限；当库存接近满库，新增持仓无法找到去处。第二层是到期约束。期货必须在到期前平仓或交割，时间越近，选择越少。第三层是保证金约束。价格波动上升时，保证金要求提高，持仓者被迫减仓，进一步压低价格[4]。

三层叠加形成正反馈：价格下跌 → 保证金上升 → 多头平仓 → 买盘减少 → 价格继续下跌。负价格是这一循环的终点，而不是起点。若库容充足，或合约可以现金结算，循环不会以负价格收场。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-mkt-065-1-title fig-mkt-065-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-065-1-title">库容约束到负价格的三层链</title>
    <desc id="fig-mkt-065-1-desc">库存上升 库容下降，多头平仓 买盘消失，价格跌破零 卖方付费。5 月合约开盘 17.73 美元/桶，结算 −37.63 美元/桶；单位：美元/桶，数字来自公开结算。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">库容↓ + 到期临近 + 保证金↑ → 负价格</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">库存上升</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">库容下降</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">接近满库</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">多头平仓</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">买盘消失</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">集中卖出</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">价格跌破零</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">卖方付费</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">−37.63 美元</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">负价格是交割约束的价格</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">5 月合约开盘 17.73 美元/桶，结算 −37.63 美元/桶；单位：美元/桶，数字来自公开结算</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>图 1：库存上升 库容下降，多头平仓 买盘消失，价格跌破零 卖方付费。5 月合约开盘 17.73 美元/桶，结算 −37.63 美元/桶；单位：美元/桶，数字来自公开结算。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-065-2-title fig-mkt-065-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-065-2-title">5 月与 6 月合约价差</title>
    <desc id="fig-mkt-065-2-desc">5 月与 6 月合约价差。4 月 17 日：5 月 约 18 美元，6 月 约 25 美元，价差 −6.76 美元；4 月 20 日：May −37.63 美元，June 约 20 美元，Spread −58.06 美元。价格为示意性收盘口径，单位：美元/桶；价差扩大说明近月合约相对走弱。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">价差 = 5 月 − 6 月；−6.76 → −58.06</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">4 月 17 日</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">5 月</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">约 18 美元</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">6 月</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">约 25 美元</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">价差</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">−6.76 美元</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">4 月 20 日</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">5 月</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">−37.63 美元</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">6 月</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">约 20 美元</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">价差</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">−58.06 美元</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">价格为示意性收盘口径，单位：美元/桶；价差扩大说明近月合约相对走弱</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>图 2：5 月与 6 月合约价差。4 月 17 日：5 月 约 18 美元，6 月 约 25 美元，价差 −6.76 美元；4 月 20 日：May −37.63 美元，June 约 20 美元，Spread −58.06 美元。价格为示意性收盘口径，单位：美元/桶；价差扩大说明近月合约相对走弱。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-065-3-title fig-mkt-065-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-065-3-title">实物交割与现金结算对比</title>
    <desc id="fig-mkt-065-3-desc">实物交割与现金结算对比。实物交割：到期动作 接货或平仓，库容需求 必须找到，负价格 可能出现；现金结算：到期动作 按指数结算，库容需求 不需要，负价格 不以同样方式出现。定性对比；单位：机制类型。交割规则决定负价格能否出现。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">实物交割</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">到期动作</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">接货或平仓</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">库容需求</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">必须找到</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">负价格</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">可能出现</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">现金结算</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">到期动作</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">按指数结算</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">库容需求</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">不需要</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">负价格</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">不以同样方式出现</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">定性对比；单位：机制类型</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">交割规则决定负价格能否出现</text>
  </svg>
  <figcaption>图 3：实物交割与现金结算对比。实物交割：到期动作 接货或平仓，库容需求 必须找到，负价格 可能出现；现金结算：到期动作 按指数结算，库容需求 不需要，负价格 不以同样方式出现。定性对比；单位：机制类型。交割规则决定负价格能否出现。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-065-4-title fig-mkt-065-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-065-4-title">负价格案例的四个边界</title>
    <desc id="fig-mkt-065-4-desc">负价格案例的四个边界。特定合约；特定交割地；库容紧张；规则允许。四项缺一，负价格就不能直接复制到其他合约或商品。单位：条件数。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对合约、库容、到期与规则</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">特定合约</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">5 月 WTI</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">特定交割地</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">库欣</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">库容紧张</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">接近满库</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">规则允许</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">负价格交易</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">四项缺一，负价格就不能直接复制到其他合约或商品</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件数</text>
  </svg>
  <figcaption>图 4：负价格案例的四个边界。特定合约；特定交割地；库容紧张；规则允许。四项缺一，负价格就不能直接复制到其他合约或商品。单位：条件数。 这些条件决定方法是否适用。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-mkt-065-eiastocks-5-zh-t df-mkt-065-eiastocks-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="df-mkt-065-eiastocks-5-zh-t">美国商业原油库存周度水平（2020—2026）</title>
<desc id="df-mkt-065-eiastocks-5-zh-d">美国能源信息署周度原油库存序列，2020-10-30 至 2026-10-30，共 314 个周度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,86.9 43.2,80.0 44.4,78.8 45.6,80.0 46.9,81.1 48.1,56.7 49.3,61.7 50.5,62.6 51.7,72.4 52.9,85.2 54.1,90.5 55.4,83.5 56.6,99.4 57.8,101.0 59.0,111.7 60.2,123.3 61.4,121.3 62.6,86.6 63.9,64.4 65.1,60.6 66.3,57.5 67.5,58.9 68.7,64.6 69.9,74.1 71.1,73.1 72.4,73.0 73.6,85.8 74.8,86.5 76.0,84.4 77.2,87.0 78.4,95.2 79.6,103.6 80.8,115.4 82.1,127.7 83.3,138.5 84.5,149.5 85.7,162.2 86.9,158.8 88.1,165.4 89.3,159.5 90.6,160.2 91.8,165.4 93.0,170.2 94.2,181.8 95.4,184.2 96.6,194.5 97.8,200.1 99.1,192.8 100.3,189.0 101.5,179.2 102.7,179.9 103.9,173.0 105.1,167.8 106.3,166.2 107.6,169.5 108.8,167.9 110.0,169.4 111.2,169.7 112.4,177.1 113.6,184.7 114.8,190.4 116.1,193.9 117.3,201.2 118.5,200.4 119.7,196.5 120.9,198.2 122.1,205.9 123.3,204.1 124.6,196.8 125.8,201.0 127.0,204.0 128.2,197.0 129.4,201.0 130.6,206.6 131.8,202.7 133.1,187.6 134.3,200.5 135.5,199.4 136.7,197.3 137.9,183.6 139.1,189.1 140.3,190.7 141.6,198.9 142.8,195.6 144.0,192.5 145.2,193.1 146.4,197.5 147.6,184.3 148.8,179.1 150.1,179.8 151.3,187.1 152.5,179.9 153.7,171.1 154.9,182.5 156.1,187.7 157.3,193.1 158.5,178.9 159.8,174.9 161.0,173.1 162.2,173.5 163.4,175.6 164.6,159.8 165.8,162.5 167.0,158.4 168.3,163.4 169.5,157.1 170.7,165.7 171.9,171.7 173.1,191.9 174.3,200.2 175.5,183.8 176.8,193.3 178.0,192.1 179.2,189.4 180.4,158.9 181.6,145.4 182.8,144.6 184.0,137.9 185.3,134.0 186.5,107.8 187.7,95.6 188.9,93.7 190.1,96.4 191.3,93.9 192.5,92.1 193.8,104.2 195.0,110.2 196.2,109.2 197.4,116.6 198.6,124.7 199.8,126.7 201.0,122.0 202.3,113.9 203.5,133.9 204.7,126.7 205.9,127.4 207.1,114.7 208.3,120.9 209.5,136.3 210.8,138.7 212.0,129.2 213.2,130.3 214.4,131.3 215.6,158.7 216.8,149.3 218.0,158.8 219.3,168.7 220.5,185.7 221.7,195.8 222.9,189.5 224.1,192.9 225.3,196.4 226.5,200.0 227.8,183.6 229.0,190.8 230.2,188.6 231.4,187.4 232.6,165.1 233.8,159.3 235.0,145.3 236.2,142.8 237.5,150.2 238.7,157.0 239.9,152.7 241.1,163.8 242.3,172.6 243.5,170.5 244.7,174.5 246.0,189.3 247.2,187.3 248.4,178.5 249.6,159.2 250.8,153.5 252.0,146.8 253.2,144.6 254.5,147.0 255.7,150.2 256.9,145.1 258.1,139.9 259.3,130.6 260.5,126.2 261.7,136.4 263.0,124.7 264.2,126.9 265.4,130.9 266.6,128.0 267.8,134.7 269.0,132.7 270.2,126.7 271.5,130.8 272.7,125.0 273.9,144.6 275.1,150.1 276.3,157.9 277.5,163.9 278.7,169.5 280.0,175.4 281.2,173.3 282.4,180.7 283.6,182.1 284.8,193.1 286.0,191.8 287.2,194.4 288.5,201.6 289.7,195.4 290.9,186.0 292.1,189.5 293.3,180.7 294.5,181.6 295.7,178.1 297.0,174.8 298.2,173.9 299.4,176.8 300.6,185.0 301.8,187.3 303.0,188.8 304.2,195.6 305.5,197.5 306.7,199.0 307.9,202.2 309.1,203.8 310.3,198.3 311.5,184.3 312.7,177.8 313.9,170.3 315.2,174.1 316.4,168.3 317.6,166.0 318.8,163.2 320.0,168.5 321.2,158.6 322.4,154.5 323.7,153.7 324.9,153.3 326.1,157.6 327.3,160.9 328.5,155.3 329.7,153.2 330.9,157.7 332.2,164.6 333.4,170.5 334.6,188.9 335.8,198.3 337.0,192.1 338.2,180.7 339.4,186.9 340.7,192.0 341.9,179.7 343.1,184.5 344.3,179.7 345.5,189.3 346.7,193.2 347.9,189.3 349.2,183.0 350.4,197.9 351.6,198.8 352.8,196.0 354.0,190.0 355.2,184.3 356.4,185.9 357.7,196.9 358.9,188.5 360.1,178.2 361.3,183.7 362.5,179.3 363.7,178.4 364.9,181.3 366.2,183.3 367.4,182.7 368.6,185.8 369.8,191.9 371.0,186.5 372.2,180.7 373.4,184.4 374.7,189.9 375.9,176.2 377.1,190.7 378.3,165.0 379.5,159.4 380.7,153.3 381.9,143.4 383.2,132.3 384.4,123.5 385.6,118.6 386.8,120.0 388.0,116.9 389.2,127.0 390.4,130.7 391.6,137.6 392.9,150.2 394.1,155.6 395.3,168.4 396.5,180.0 397.7,193.3 398.9,203.1 400.1,209.1 401.4,204.3 402.6,207.0 403.8,203.8 405.0,215.3 406.2,211.3 407.4,183.3 408.6,176.3 409.9,176.1 411.1,183.3 412.3,183.9 413.5,184.9 414.7,180.1 415.9,178.7 417.1,183.8 418.4,197.5 419.6,202.4 420.8,205.5 422.0,206.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">511129 千桶</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">396610 千桶</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2020</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
</svg>
  <figcaption>图 5：美国商业原油库存周度水平。单位：千桶；样本：2020-10-30 至 2026-10-30 的 314 个周度观测；数据来源：U.S. Energy Information Administration, Weekly Petroleum Status Report，见来源[7]；可复算数据表：data/raw/eia-wpsr-psw00-20261104.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="psw-mkt-065-wti-monthly-6-zh-t psw-mkt-065-wti-monthly-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="psw-mkt-065-wti-monthly-6-zh-t">WTI 原油月度名义价格（2020—2026）</title>
<desc id="psw-mkt-065-wti-monthly-6-zh-d">WTI 原油月度名义价格（2020—2026），世界银行 Pink Sheet 月度名义美元价格序列。</desc>
<line x1="48" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="48" y1="44" x2="48" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="48.0,149.0 52.7,160.3 57.4,193.6 62.0,215.3 66.7,195.7 71.4,180.1 76.0,176.0 80.7,173.4 85.4,178.0 90.1,178.1 94.8,175.5 99.4,165.8 104.1,157.7 108.8,146.4 113.5,141.1 118.1,142.2 122.8,136.6 127.5,126.5 132.2,124.8 136.8,132.5 141.5,126.2 146.2,110.5 150.9,113.9 155.5,126.4 160.2,107.6 164.9,93.7 169.6,66.6 174.2,77.4 178.9,64.8 183.6,56.7 188.3,80.5 192.9,93.9 197.6,106.3 202.3,100.8 206.9,104.9 211.6,118.3 216.3,115.7 221.0,117.8 225.7,123.3 230.3,113.6 235.0,126.2 239.7,128.5 244.3,118.5 249.0,110.4 253.7,97.1 258.4,103.6 263.0,116.8 267.7,125.4 272.4,122.5 277.1,118.0 281.8,111.8 286.4,105.2 291.1,114.6 295.8,114.4 300.5,111.8 305.1,119.7 309.8,129.5 314.5,126.2 319.1,129.3 323.8,129.1 328.5,120.6 333.2,126.7 337.9,132.4 342.5,140.0 347.2,143.4 351.9,132.8 356.6,133.0 361.2,138.3 365.9,139.0 370.6,144.7 375.3,145.6 379.9,148.4 384.6,144.5 389.3,137.5 393.9,94.5 398.6,82.6 403.3,81.8 408.0,109.6 412.6,113.6 417.3,108.3 422.0,85.3"/>
<text x="48" y="34" font-size="9" fill="var(--muted)" font-family="inherit">122.4 美元/桶</text>
<text x="48" y="242" font-size="9" fill="var(--muted)" font-family="inherit">8.7 美元/桶</text>
<text x="48" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2020</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
<text x="54" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">WTI 原油月度价格</text>
</svg>
  <figcaption>图 6：WTI 原油月度名义价格（2020—2026）。单位：美元/桶；样本：2020-01 至 2026-09 的 81 个月度名义美元价格观测；数据来源：World Bank Commodity Price Data（The Pink Sheet），见来源[13]；可复算数据表：docs/data-verification/wb-commodity-prices-2000-2026.csv。</figcaption>
</figure>

## 反事实与替代解释

反事实一：如果库欣库容充足，多头可以接货并储存，负价格不会出现；价格最多跌到仓储成本的现值。反事实二：如果 5 月合约是现金结算而非实物交割，到期时按现货指数结算，持仓者不必找库容，负价格也不会以同样方式出现。

反事实三：如果 CME 没有提前允许负价格，价格会在零附近被规则截断，但多头仍无法平仓，可能通过场外协议或违约处理，风险不会消失，只会转移到清算和监管环节。反事实四：如果经纪商系统提前支持负价格和负值保证金，客户可以更早下单，损失分布会不同。

## 局限与边界

这个案例能证明：当期货合约要求实物交割、交割地库容紧张、到期日临近且持仓集中时，价格可以跌破零；负价格是交割约束的价格，不是商品内在价值为负。它也证明交易系统、保证金和清算规则会把价格波动放大或缓冲。

它不能证明：所有原油期货都会出现负价格；负价格意味着石油没有价值；其他商品可以无条件套用；也不能把 4 月 20 日的结算价当成 2020 年全年的现货价格。不同交割地、不同合约、不同结算规则会得到不同结果。

## 复现清单

复现时先确认合约代码、到期日和交割地；再查库容、库存和价差；然后列交易规则（是否允许负价格、保证金如何计算）；最后列经纪商系统限制。四个信息缺一，负价格就会被误读为“市场失灵”或“阴谋”，而不是交割约束下的定价结果[4]。

来源对照：制度与机制背景见[1][2][3]，案例事实见[4]。

### 决策单：期货交割与库容、保证金与流动性、负价格与基差 怎么放进同一张表

这张交易单先写“谁付钱、付给谁、什么时候付”。读《2020 年 4 月 WTI 负价格：交割、库容与保证金》时，把“期货交割与库容”“保证金与流动性”“负价格与基差”分别放进价格、成本和合约三栏。这是案例文，先分清事实、作者解释和反事实。

先写期货交割与库容的报价口径：元/吨、元/桶、百分比还是基点？含税还是不含税，现货还是期货，哪一个交割月？“把相关关系当成因果关系”往往来自报价单位和合约单位不一致；先换算成同一单位，再比较价差。

接着写保证金与流动性与负价格与基差的关系：原料、运费、加工费、保证金和基差谁先动，最后改变哪一项现金流。链条上每一环都要写时间和地点，不能只写“成本上升”。

MKT-065｜然后把正文交易算例放回同一张表：先抄下报价单位、合约单位、手续费、保证金和交割成本，换算成同一单位后复算一次，再改一个参数看价差是否翻转。纸面价差不等于可执行利润；若交割品级、仓库或时间窗口不匹配，价差再大也可能做不了。

MKT-065｜最后写反证：若基差走阔、交割品级不符、保证金上调或库容不足，期货交割与库容的优势是否消失？把“不做的条件”写清楚，比只写方向判断更有用。

MKT-065｜再把合约规则放进来。合约乘数、最小变动、涨跌停、交割单位和最后交易日都会改变盈亏；同一品种不同月份的流动性和基差也不同，不能把主力合约的价格直接套到远月。

MKT-065｜如果只能保留一行，就保留负价格与基差的执行条件：在哪一个价格、哪一个合约、扣除哪些费用后仍然为正。其余解释可以压缩，这一行不能省；它决定这张单子是交易计划，还是行情评论。

MKT-065｜这张单子不是一次性作业。每读到一个新数字，就回到“期货交割与库容”或“负价格与基差”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

MKT-065｜存档时把《2020 年 4 月 WTI 负价格：交割、库容与保证金》的“期货交割与库容”与“负价格与基差”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

MKT-065｜来源怎么用：完整出处见文末来源。这条来自U.S. Commodity Futures Trading Commission，只支撑合约规则或成本口径，不构成交易建议。引用时把作者、标题、年份和访问日期写全，别把教学报价当成实时行情。

## 关联

- 与 **MKT-031 基差、展期与交割** 的关系：母文给出模块总框架；本文把「库容、交割规则和保证金如何把价格推到负值」单独拆开，落到可计算的例子和适用条件上。
- 与 **MKT-018 期货合约与保证金** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「库容、交割规则和保证金如何把价格推到负值」。
- 与 **MKT-013 原油与成品油** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「库容、交割规则和保证金如何把价格推到负值」。

## 练习

1. 时间线题：列出 4 月 20 日开盘、盘中低点、结算和次日到期结算四个价格。
2. 价差题：5—6 月价差从 −6.76 到 −58.06，变化多少美元/桶？
3. 交割题：为什么 WTI 多头在到期前必须找到库容或平仓？
4. 负价格题：负价格对卖方和买方分别意味着什么？
5. 保证金题：价格下跌为何会触发保证金上升和进一步平仓？
6. 反事实题：若合约是现金结算，负价格还会出现吗？
7. 边界题：为什么不能把 5 月合约结算价当成全年现货价？
8. 数据阅读题：从 CFTC 报告中找出开盘价、结算价和盘中低点。
9. 系统题：经纪商系统不支持负价格会造成什么操作风险？
10. 决策题：若你是 4 月 20 日的多头，会在什么价格平仓？写出触发条件。
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“期货交割与库容”。
12. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“期货交割与库容”的常见误读，用一个反例或数量级估算说明它为什么不成立。
13. **来源复核（高阶）。** 在《2020 年 4 月 WTI 负价格：交割、库容与保证金》中，核心来源[1]《Basics of Futures Trading》（U.S. Commodity Futures Trading Commissi…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：与 MKT-031 基差、展期与交割 的关系：母文给出模块总框架；本文把「库容、交割规则和保证金如何把价格推到负值」单独拆开，落到可计算的例子和适用条件上。请结合《2020 年 4 月 WTI 负价格：交割、库容与保证金》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 U.S. Commodity Futures Trading Commission 的《Basics of Futures Trading》（https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：与 MKT-031 基差、展期与交割 的关系：母文给出模块总框架；本文把「库容、交割规则和保证金如何把价格推到负值」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：5 月合约在到期前一天从 17.73 美元跌到 −37.63 美元。 作答时还应写出边界或反例：5 月合约在到期前一天从 17.73 美元跌到 −37.63 美元。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 决策复盘

从交易台视角看，4 月 20 日的问题不是“油价会跌到哪里”，而是“持仓能不能在到期前找到库容”。多头若在开盘时平仓，损失可控；若等到下午，买盘消失，平仓价格可能远低于开盘。空头若知道多头无法交割，可以把价格压到负值，因为卖方愿意付费让买方接货。这里没有“恶意”，只有交割约束下的博弈。

从清算所视角看，负价格要求系统能处理负值保证金、负值权益和负值限价单。若系统仍假设价格大于零，客户无法正确下单，保证金计算会出错，清算所的风险敞口会被低估。技术准备不是后台细节，而是市场基础设施的一部分。

从监管视角看，允许负价格是让价格发现真实约束，而不是制造负价格。若规则禁止负价格，价格会在零附近截断，但多头仍无法平仓，风险会转到场外协议、违约和清算。监管的选择不是“要不要负价格”，而是“让价格发现，还是让风险隐藏”。

## 复核记录

事实层：对照 CFTC 报告，确认开盘、结算、盘中低点、价差和次日结算。数字层：区分结算价、盘中价和现货价，不把单一合约价格当成全球油价。机制层：确认库容、到期和保证金三层约束。反事实层：分别改变库容、结算方式和交易规则，保持其他条件不变。边界层：明确案例只适用于特定合约和交割地，不外推到所有商品。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-065-01"></div>

<div data-photo="PH-MKT-065-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Commodity Futures Trading Commission | 用于核对“基差、展期与交割”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] CME Group | 用于核对“基差、展期与交割”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] CME Group | 用于核对“基差、展期与交割”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] CFTC | 核对 2020 年 4 月 20 日 5 月 WTI 合约开盘 17.73 美元、结算 −37.63 美元、盘中低点 −40.32 美元、5—6 月价差 −58.06 美元，以及 4 月 21 日到期结算 10.01 美元。 |
| [5] Financial Stability Board | 用于核对与“期货交割与库容”相关的制度背景、概念口径或延伸证据；正文中的教学推演与来源事实分开标注。 |
| [6] CME Group | 用于核对与“期货交割与库容”相关的制度背景、概念口径或延伸证据；正文中的教学推演与来源事实分开标注。 |
| [7] U.S. Energy Information Administration | 用于核对美国商业原油库存的周度公开数据序列与更新口径；正文中的教学推演与来源事实分开标注。 |
| [8] World Bank | 世界银行世界发展指标（WDI）“External balance on goods and services (% of GDP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, Japan to Zambia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, India to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to basic education, JICA to Burkina Faso (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“International aid disbursed to basic education, FSD to Côte d'Ivoire (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank Commodity Price Data（The Pink Sheet） | 用于核对 WTI 原油月度名义美元价格；负价格事件是 2020-04-20 的 5 月合约结算价，月度均价不能反映该单日极值。 |

## 来源

1. U.S. Commodity Futures Trading Commission, *Basics of Futures Trading*, U.S. Commodity Futures Trading Commission. https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm
2. CME Group, *Learn about Basis: Grains*, CME Group. https://www.cmegroup.com/education/courses/introduction-to-grains-and-oilseeds/learn-about-basis-grains.html
3. CME Group, *了解保证金相关要求 (Understanding Margin Requirements)*, CME Group. https://www.cmegroup.cn/education/4934.htm
4. Commodity Futures Trading Commission (CFTC), *Interim Staff Report: Trading in NYMEX WTI Crude Oil Futures Contract Leading up to, on, and around April 20, 2020*, CFTC. https://www.cftc.gov/PressRoom/PressReleases/8315-20
5. Financial Stability Board. *Holistic Review of the March Market Turmoil*. Financial Stability Board. <https://www.fsb.org/2020/11/holistic-review-of-the-march-market-turmoil/>（访问日期：2026-11-25）
6. CME Group. *Mark-to-Market*. CME Group. <https://www.cmegroup.com/education/courses/introduction-to-futures/mark-to-market.html>（访问日期：2026-11-21）
7. U.S. Energy Information Administration. *Weekly Petroleum Status Report*. U.S. Energy Information Administration. <https://www.eia.gov/petroleum/supply/weekly/>（访问日期：2026-12-19）
8. World Bank. *External balance on goods and services (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NE.RSB.GNFS.ZS>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, Japan to Zambia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.4_ZMB.BAS.AID.JPN>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, India to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.5_AFG.BAS.AID.IND>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, JICA to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.5_BFA.BAS.AID.JICA>（访问日期：2026-12-19）
12. World Bank. *International aid disbursed to basic education, FSD to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.5_CIV.BAS.AID.FSD>（访问日期：2026-12-19）
13. World Bank. *World Bank Commodity Price Data (The Pink Sheet), monthly prices in nominal US dollars*. World Bank. <https://www.worldbank.org/en/research/commodity-markets>（访问日期：2026-12-21）
