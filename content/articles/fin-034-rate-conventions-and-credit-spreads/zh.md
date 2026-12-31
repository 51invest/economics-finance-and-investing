---
lang: zh-CN
title: 利率口径与利差：同一笔资金价格的不同标签
slug: rate-conventions-and-credit-spreads
summary: >-
  同一个 5%
  可能是名义利率、实际利率、票面利率、到期收益率或年化百分比，差别不只是小数点。把通胀、复利频率、信用和流动性溢价拆开，才能比较两笔资金到底谁更贵。
---


## 定义

**名义利率**（nominal interest rate）是合同或报价上写的利率，未扣除通胀；**实际利率**是扣除通胀后能增加购买力的利率；**有效年利率**（effective annual rate, EAR）把一年内的复利次数折算成可比口径。**信用溢价**补偿违约风险，**流动性溢价**补偿难以及时卖出或融资的资产[1]。

本文不比较“哪个利率最真实”，而是把利率拆成可核对的三层：购买力层（名义与实际）、时间层（期限与复利）、风险层（信用与流动性）。只有三层都对齐，两个利率才有可比性。

## 直觉

利率像商品的价签：名义利率是标签上的数字，实际利率是去掉包装后的净含量，有效年利率是把不同包装规格折算成每公斤价格。一个 5% 的标签，在 2% 通胀、12 次复利和 3% 信用溢价下，可能对应完全不同的真实负担。

复利频率是“利息多久滚一次”。一年滚一次，5% 就是 5%；每月滚一次，年末会比 5% 多一点点；滚得越频繁，有效年利率越高。差别在短期不明显，在长期和 large 金额上会变成真金白银[2]。

## 正式表达

费雪方程把名义利率 \(i\)、实际利率 \(r\) 和通胀率 \(\pi\) 连起来：

$$
(1+i)=(1+r)(1+\pi)
$$

近似式为 \(i \approx r+\pi\)；通胀较高时，近似会高估实际利率。有效年利率为：

$$
EAR=\left(1+\frac{i}{m}\right)^m-1
$$

\(m\) 是一年内的复利次数。若报价是单利，则 \(EAR=i\)。

| 口径 | 含义 | 常见误读 |
|---|---|---|
| 名义利率 | 合同标价 | 直接当作真实收益 |
| 实际利率 | 扣除通胀后的购买力 | 忽略通胀与税收 |
| 有效年利率 | 统一复利频率 | 与名义利率混用 |
| 信用溢价 | 违约风险补偿 | 当作无风险收益 |

## 适用条件

- 比较两个利率时，先统一期限、复利频率、计息基础和税务口径。
- 费雪方程假设通胀是唯一改变购买力的因素；税收、费用和违约会再改变结果。
- 有效年利率适合比较同一货币、同一期限的产品；跨币种还要考虑汇率和资本管制。
- 信用溢价只有在违约概率和回收率可估计时才能定价；流动性溢价则取决于市场深度和融资安排。
- 基准利率必须与资产的期限和现金流匹配，不能用隔夜利率给三十年负债定价。

## 例子与计算

名义利率 5.0%，通胀 2.0%。精确实际利率为 \((1.05/1.02)-1=2.94\%\)；近似式为 \(5.0\%-2.0\%=3.0\%\)，高估约 0.06 个百分点。若利息按 12 次复利，有效年利率为 \((1+5.0\%/12)^{12}-1=5.12\%\)。

| 项目 | 数值 | 说明 |
|---|---|---|
| 名义利率 | 5.0% | 合同标价 |
| 通胀率 | 2.0% | 购买力变化 |
| 精确实际利率 | 2.94% | 费雪方程 |
| 有效年利率 | 5.12% | 月复利 |

若对 4.0% 的税后利息再扣 20% 税，税后名义利率为 4.0%，税后实际利率为 \((1.04/1.02)-1=1.96\%\)。税收和通胀一起吃掉购买力，单看名义利率会高估收益。

## 延伸判读

同一笔资金的“利率”至少有三种口径：名义利率、实际利率和有效年利率。名义 5%、通胀 3% 时，实际利率约 2%；按月复利使有效年利率约 5.12%；再加信用和流动性溢价，借款人支付的可能远高于基准。比较报价时，要统一计息频率、费用和风险口径；只看票面利率，会把复利和费用藏起来。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fin-034-1-title fig-fin-034-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-034-1-title">名义利率到实际利率的传导链</title>
    <desc id="fig-fin-034-1-desc">名义报价 5.0% 5.0%，通胀 2.0% 2.0%，实际 2.94% 2.94%。月复利有效年利率 5.12%；税收再扣 20% 后，税后实际利率降到 1.96%。单位：百分比，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">(1+i)=(1+r)(1+π)；i=5.0%；π=2.0%</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">名义报价 5.0%</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">5.0%</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">合同标价</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">未扣通胀</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">通胀 2.0%</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">2.0%</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">购买力变化</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">价格水平</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">实际 2.94%</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">2.94%</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">精确费雪</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">近似 3.0%</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">复利频率再把 5.0% 抬到 5.12%</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">月复利有效年利率 5.12%；税收再扣 20% 后，税后实际利率降到 1.96%</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 1：名义报价 5.0%，通胀 2.0%，实际 2.94%。月复利有效年利率 5.12%；税收再扣 20% 后，税后实际利率降到 1.96%。单位：百分比，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-034-2-title fig-fin-034-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-034-2-title">5.0% 名义利率的三种读法</title>
    <desc id="fig-fin-034-2-desc">5.0% 名义利率的三种读法。税前口径：名义利率 5.0%，精确实际 2.94%，有效年利率 5.12%；税后口径：After-tax nominal 4.0%，After-tax real 1.96%，Tax rate 20%。同一笔 5.0% 报价，税前实际 2.94%、税后实际 1.96%；差别来自通胀与税收。单位：百分比，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">实际 2.94%；EAR 5.12%；税后实际 1.96%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">税前口径</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">名义利率</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">5.0%</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">精确实际</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2.94%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">有效年利率</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">5.12%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">税后口径</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">税后名义</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">4.0%</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">税后实际</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1.96%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">税率</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">20%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">同一笔 5.0% 报价，税前实际 2.94%、税后实际 1.96%；差别来自通胀与税收</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 2：5.0% 名义利率的三种读法。税前口径：名义利率 5.0%，精确实际 2.94%，有效年利率 5.12%；税后口径：After-tax nominal 4.0%，After-tax real 1.96%，Tax rate 20%。同一笔 5.0% 报价，税前实际 2.94%、税后实际 1.96%；差别来自通胀与税收。单位：百分比，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-034-3-title fig-fin-034-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-034-3-title">单利与复利的有效年利率对比</title>
    <desc id="fig-fin-034-3-desc">单利与复利的有效年利率对比。单利口径：报价利率 6.0%，年内计息 1，有效年利率 6.0%；月复利口径：报价利率 6.0%，年内计息 12，有效年利率 6.17%。6.0% 月复利的有效年利率为 6.17%；复利次数越多，实际负担越高于标价。单位：百分比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">单利口径</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">报价利率</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.0%</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">年内计息</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">有效年利率</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.0%</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">月复利口径</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">报价利率</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.0%</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">年内计息</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">12</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">有效年利率</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.17%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">6.0% 月复利的有效年利率为 6.17%；复利次数越多，实际负担越高于标价</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：单利与复利的有效年利率对比。单利口径：报价利率 6.0%，年内计息 1，有效年利率 6.0%；月复利口径：报价利率 6.0%，年内计息 12，有效年利率 6.17%。6.0% 月复利的有效年利率为 6.17%；复利次数越多，实际负担越高于标价。单位：百分比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-034-4-title fig-fin-034-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-034-4-title">比较利率前必须对齐的6 个条件</title>
    <desc id="fig-fin-034-4-desc">比较利率前必须对齐的6 个条件。期限一致；复利频率一致；计息基础一致；税务口径一致；信用风险可估；流动性可估。任何一项不一致，利率差就可能只是口径差；是否可直接比较取决于这6 项。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">6 项都对上，两个利率才可以比</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">期限一致</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">隔夜不能比三十年</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">复利频率一致</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">年、季、月要折算</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">计息基础一致</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">实际/360 与实际/365</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">税务口径一致</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">税前与税后不能混</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">信用风险可估</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">违约概率与回收率</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">流动性可估</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">市场深度与融资折扣</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">任何一项不一致，利率差就可能只是口径差；是否可直接比较取决于这6 项</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：比较利率前必须对齐的6 个条件。期限一致；复利频率一致；计息基础一致；税务口径一致；信用风险可估；流动性可估。任何一项不一致，利率差就可能只是口径差；是否可直接比较取决于这6 项。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-034-rate-spread-5-zh-t wbf-fin-034-rate-spread-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-034-rate-spread-5-zh-t">存贷利差：五国（1993—2024）</title>
<desc id="wbf-fin-034-rate-spread-5-zh-d">世界银行存贷利差（贷款利率减存款利率），1993—2024 年五国完整年度序列，共 32 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,174.0 54.3,174.0 66.5,167.5 78.8,158.4 91.0,156.2 103.3,158.4 115.5,152.4 127.8,152.4 140.1,152.4 152.3,154.1 164.6,154.1 176.8,154.1 189.1,154.1 201.4,152.4 213.6,154.1 225.9,155.7 238.1,155.7 250.4,155.7 262.6,155.7 274.9,156.0 287.2,156.0 299.4,156.9 311.7,156.9 323.9,156.9 336.2,156.9 348.5,156.9 360.7,156.9 373.0,156.9 385.2,156.9 397.5,156.9 409.7,156.9 422.0,156.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,137.8 54.3,142.7 66.5,161.2 78.8,162.2 91.0,163.2 103.3,215.3 115.5,162.5 127.8,138.4 140.1,155.6 152.3,153.4 164.6,136.0 176.8,128.0 189.1,138.3 201.4,146.6 213.6,138.8 225.9,143.4 238.1,142.7 250.4,136.7 262.6,141.2 274.9,139.0 287.2,141.7 299.4,150.9 311.7,148.1 323.9,145.7 336.2,146.7 348.5,147.6 360.7,152.0 373.0,149.8 385.2,142.5 397.5,142.2 409.7,148.3 422.0,153.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,164.8 54.3,148.4 66.5,56.7 78.8,114.3 91.0,139.4 103.3,108.8 115.5,101.4 127.8,122.1 140.1,134.7 152.3,147.3 164.6,150.4 176.8,145.6 189.1,136.7 201.4,148.8 213.6,147.9 225.9,140.1 238.1,143.7 250.4,149.6 262.6,150.3 274.9,152.4 287.2,156.4 299.4,157.7 311.7,156.9 323.9,153.2 336.2,146.2 348.5,145.4 360.7,144.6 373.0,144.8 385.2,148.6 397.5,140.4 409.7,133.2 422.0,134.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,156.0 54.3,150.8 66.5,157.2 78.8,156.9 91.0,156.9 103.3,152.3 115.5,147.4 127.8,148.2 140.1,151.5 152.3,154.1 164.6,154.6 176.8,155.8 189.1,156.3 201.4,154.0 213.6,154.6 225.9,156.3 238.1,156.0 250.4,159.0 262.6,162.0 274.9,163.2 287.2,163.9 299.4,164.8 311.7,165.4 323.9,165.0 336.2,163.9 348.5,163.3 360.7,162.6 373.0,162.1 385.2,162.7 397.5,162.3 409.7,158.0 422.0,158.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,123.7 54.3,129.8 66.5,133.9 78.8,133.4 91.0,110.4 103.3,125.7 115.5,129.2 127.8,116.7 140.1,125.0 152.3,125.5 164.6,135.1 176.8,141.2 189.1,129.6 201.4,131.3 213.6,134.2 225.9,154.4 238.1,137.9 250.4,107.8 262.6,112.2 274.9,123.8 287.2,121.5 299.4,130.8 311.7,127.9 323.9,117.9 336.2,126.1 348.5,130.9 360.7,135.2 373.0,120.2 385.2,130.4 397.5,135.9 409.7,137.1 422.0,146.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">21.7 百分点</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-9 百分点</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1993</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">印度尼西亚</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">墨西哥</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">马来西亚</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">尼日利亚</text>
</svg>
  <figcaption>图 5：存贷利差：五国（1993—2024）。单位：百分点；样本：1993—2024 年5国完整年度序列，共 32 个年度观测（中国、印度尼西亚、墨西哥、马来西亚、尼日利亚）；数据来源：World Bank Open Data（FR.INR.LNDP），见来源[12]；可复算数据表：docs/data-verification/wb-fin-034-rate-spread.csv。</figcaption>
</figure>

## 常见误解

**“5% 就是 5%。”** 名义、实际、有效年利率和票面利率是四个不同口径；不复利频率的 5% 不能直接比较[2]。

**“实际利率等于名义利率减通胀。”** 这是近似式；通胀越高、利率越高，误差越大。精确式要用 \((1+i)/(1+\pi)-1\)。

**“信用溢价就是多赚的钱。”** 信用溢价先要覆盖违约损失；如果违约概率被低估，溢价会把本金一起吃掉[3]。

### 决策单：名义利率、实际利率与通胀、复利频率与有效年利率、信用溢价与流动性溢价 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《利率口径与利差：同一笔资金价格的不同标签》时先问：现金流发生在哪一天，谁承担哪一段风险，“名义利率、实际利率与通胀”和“复利频率与有效年利率”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写名义利率、实际利率与通胀：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？““5% 就是 5%。””往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写复利频率与有效年利率与信用溢价与流动性溢价的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-034｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-034｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-034｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-034｜如果只能保留一行，就保留信用溢价与流动性溢价的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-034｜这张单子不是一次性作业。每读到一个新数字，就回到“名义利率、实际利率与通胀”或“信用溢价与流动性溢价”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-034｜存档时把《利率口径与利差：同一笔资金价格的不同标签》的“名义利率、实际利率与通胀”与“信用溢价与流动性溢价”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-034｜来源怎么用：完整出处见文末来源。这条来自Julie Dahlquist; Rainford Knight，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 边界算例：5% 的名义利率在不同口径下不是同一个价格

名义利率 5%、通胀 2%，费雪实际利率约 2.94%；税率 20%、费用 1% 后，净名义约 3.0%，实际约 1.03÷1.02−1=0.98%。按月复利时有效年利率约 5.12%；若信用溢价 3%，到期收益率要再加 3 个百分点，但预期损失和回收率会改变实际收益。

反转条件是“通胀或费用口径改变”：若通胀升到 4%，同样的 5% 实际只剩约 0.96%；若费用按资产规模而非收益收取，低收益环境下拖累更大。边界在于，名义、实际、票面、到期收益率和年化百分比是不同标签；比较两笔资金价格，先统一期限、复利频率、计息基础、税费和信用假设。

以上数字均为教学假设，不是报价。

## 关联

- 继续读：收益率曲线的三种信息：预期、风险与流动性（FIN-043）、利率与资金价格：“名义实际”与“期限”的案例研判（FIN-065）、收益率曲线与期限溢价：预期假说、分割市场与倒挂含义（FIN-073）。
- 与 **FIN-012 利率种类与口径** 的关系：母文给出模块总框架；本文把「同一个利率数字在不同口径下如何变化」单独拆开，落到可计算的例子和适用条件上。
- 与 **FIN-025 金融导论** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「同一个利率数字在不同口径下如何变化」。
- 与 **FIN-030 金融稳定** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「同一个利率数字在不同口径下如何变化」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 口径题：名义利率 4.0%、通胀 3.0%。用精确式和近似式分别计算实际利率，并说明误差方向。
2. 复利题：名义利率 6.0%，分别按年、季、月复利。三种有效年利率各是多少？
3. 利差题：同期限国债收益率 3.0%，某企业债 6.5%。若预期违约损失为 2.0%，剩余部分能全部解释为流动性溢价吗？请说明还缺哪些信息。
4. 用本文的框架说明「名义利率、实际利率与通胀」与「复利频率与有效年利率」之间的因果链，并给出一个可观察指标。
5. 结合《利率口径与利差：同一笔资金价格的不同标签》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. 结合《利率口径与利差：同一笔资金价格的不同标签》：列出至少三项适用边界，并说明其中哪一项最容易被忽略。
7. 结合《利率口径与利差：同一笔资金价格的不同标签》：构造一个反例，使本文的结论不成立；写清反例需要的条件。
8. 结合《利率口径与利差：同一笔资金价格的不同标签》：如果只能保留一项检查，你会保留哪一项？说明它如何防止最严重的误判。
9. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“名义利率、实际利率与通胀”。
10. **反事实演算。** 从《利率口径与利差：同一笔资金价格的不同标签》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
11. **来源复核（高阶）。** 在《利率口径与利差：同一笔资金价格的不同标签》中，核心来源[1]《Principles of Finance 2e, 3.4 Interest Rates》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：与 FIN-012 利率种类与口径 的关系：母文给出模块总框架；本文把「同一个利率数字在不同口径下如何变化」单独拆开，落到可计算的例子和适用条件上。请结合《利率口径与利差：同一笔资金价格的不同标签》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 3.4 Interest Rates》（https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：与 FIN-012 利率种类与口径 的关系：母文给出模块总框架；本文把「同一个利率数字在不同口径下如何变化」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：名义利率（nominal interest rate）是合同或报价上写的利率，未扣除通胀；实际利率是扣除通胀后能增加购买力的利率；有效年利率（effective annual rate, EAR）把一年内的复利次数折算成可比口径。 作答时还应写出边界或反例：比较两个利率时，先统一期限、复利频率、计息基础和税务口径。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-034-01"></div>

<div data-photo="PH-FIN-034-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 用于核对本文关于「利率口径与利差」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] OpenStax | 用于核对本文关于「利率口径与利差」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] Board of Governors of the Federal Reserve System | 用于核对本文关于「利率口径与利差」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] OpenStax | 用于核对本文关于「名义利率、实际利率与通胀」与「复利频率与有效年利率」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Broad money growth (annual %)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Producer Price for Sorghum (per tonne, current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Producer Price for Wheat (per tonne, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Producer Price for Wheat (per tonne, current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Wholesale price index (2010 = 100)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国银行存贷利差的长期水平；利差综合反映信用风险、期限错配、准备金成本与市场势力，不能单独读成银行利润。 |

## 来源

1. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 3.4 Interest Rates*, OpenStax. https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates
2. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 8.4 Stated versus Effective Rates*, OpenStax. https://openstax.org/books/principles-finance-2e/pages/8-4-stated-versus-effective-rates
3. Board of Governors of the Federal Reserve System, *H.15 Selected Interest Rates*, Board of Governors of the Federal Reserve System. https://www.federalreserve.gov/releases/h15/default.htm
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Broad money growth (annual %) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FM.LBL.BMNY.ZG>（访问日期：2026-12-19）
8. World Bank. *Producer Price for Sorghum (per tonne, current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.SGM.CN>（访问日期：2026-12-19）
9. World Bank. *Producer Price for Wheat (per tonne, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.WHT.CD>（访问日期：2026-12-19）
10. World Bank. *Producer Price for Wheat (per tonne, current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.WHT.CN>（访问日期：2026-12-19）
11. World Bank. *Wholesale price index (2010 = 100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/FP.WPI.TOTL>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator FR.INR.LNDP: Interest rate spread (lending rate minus deposit rate, %)*. World Bank. <https://data.worldbank.org/indicator/FR.INR.LNDP>（访问日期：2026-12-21）
