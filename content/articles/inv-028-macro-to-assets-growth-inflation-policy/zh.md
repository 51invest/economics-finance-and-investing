---
lang: zh-CN
title: 宏观到资产：增长、通胀与政策如何定价
slug: macro-to-assets-growth-inflation-policy
summary: >-
  宏观研究不是预测一个 GDP
  数字，而是把增长、通胀、政策利率和风险溢价连成一条资产定价链。实际利率、盈利预期和贴现率各自移动，资产价格就会重新排列；同一份宏观数据，对不同资产的含义并不一样。
---

## 问题

给定一组宏观数据，如何判断它对股票、债券和现金分别意味着什么？常见错误是把“增长好”直接等于“股票涨”，或把“通胀高”直接等于“债券跌”。本文把宏观变量拆成三条通道：盈利、贴现率和风险溢价，再讨论它们在不同资产上的权重[1]。

## 输入

需要 4 类输入：名义增长（或产出缺口）、通胀（CPI 或 PPI）、政策利率与长端收益率、风险溢价或信用利差。数据要标明频率、季调方式和修订历史；宏观数据第一次公布与最终修订可能差很多，不能用修订后的数据假装实时可得[2]。

## 假设

第一，资产价格对预期变化反应，而不是对已经实现的数据反应；第二，增长与通胀的冲击可以分开识别；第三，政策利率的变动会通过收益率曲线和贴现率传导；第四，风险溢价不是常数，会随不确定性和流动性变化。若这些假设不成立，宏观到资产的映射就会失真[3]。

## 步骤

第一步，拆实际利率：\(r \approx i - \pi\)。第二步，判断冲击类型：需求扩张、供给收缩还是政策转向。第三步，把冲击映射到盈利预期：增长利好盈利，但成本上升可能抵消。第四步，映射到贴现率：利率上升压低长久期资产估值。第 5 步，映射到风险溢价：不确定性上升会扩大信用利差和股票风险溢价。第六步，比较各资产的久期与现金流稳定性。

## 结果解读

同样的“利率下降”，对债券是贴现率下降的利多，对银行可能是净息差压缩的利空，对成长股则是久期更长的利多。解读时要问：变化是实际利率还是通胀预期？是水平变化还是曲线形态变化？是暂时冲击还是规则变化？只有把通道拆开，才能判断方向与幅度。

## 失败条件

第一，数据被修订或口径变化；第二，增长与通胀高度共变，无法分离；第三，政策被行政管制或数量工具替代；第四，风险溢价由流动性危机主导；第五，资产现金流对宏观不敏感；第六，市场已经提前定价。出现这些条件时，单变量宏观信号不可靠。

## 复现

用同一组数据分别计算实际利率、盈利增速和信用利差，再把三类资产的历史收益按通道回归；检查符号、滞后和样本外稳定性。复现时要记录数据版本和发布日期，不能只看最终修订值。

## 延伸判读

宏观数据进入资产价格前，要先分清“实际利率变化”与“通胀预期变化”。名义利率上升可能来自实际利率上升，也可能来自通胀预期上升；前者压制所有长久期资产，后者对股票和债券的影响不同。再分盈利与风险溢价：增长超预期利好盈利，但若成本上升，利润率可能不升；不确定性上升会扩大信用利差和股权风险溢价。把三条通道分开，才知道同一组数据为什么让不同资产反向而动。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-028-1-title fig-inv-028-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-028-1-title">宏观到资产的传导链</title>
    <desc id="fig-inv-028-1-desc">增长冲击 盈利，通胀冲击 贴现率，风险溢价 估值。名义利率 5%、通胀 3% 时实际利率约 2%；若通胀 1%，实际利率约 4%。单位：百分比，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">r≈i-π；5%-3%=2%</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">增长冲击</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">盈利</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">收入</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">预期</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">通胀冲击</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">贴现率</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">实际利率</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">政策</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">风险溢价</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">估值</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">不确定性</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">利差</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">同一数据走三条不同的通道</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">名义利率 5%、通胀 3% 时实际利率约 2%；若通胀 1%，实际利率约 4%</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 1：增长冲击 盈利，通胀冲击 贴现率，风险溢价 估值。名义利率 5%、通胀 3% 时实际利率约 2%；若通胀 1%，实际利率约 4%。单位：百分比，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-028-2-title fig-inv-028-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-028-2-title">实际利率与预期收益算例</title>
    <desc id="fig-inv-028-2-desc">实际利率与预期收益算例。实际利率：无风险 5%，通胀 3%，结果 2%；股票预期：Risk-free 2%，Inflation 4% 溢价，Result 6.8%。无风险 2%、beta 1.2、股权风险溢价 4% 时，CAPM 预期收益约 6.8%。单位：百分比，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">r=5%-3%=2%；E[R]=2%+1.2×4%=6.8%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">实际利率</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">无风险</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">5%</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">通胀</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">3%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">股票预期</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">无风险</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2%</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">通胀</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">4% 溢价</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.8%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">无风险 2%、beta 1.2、股权风险溢价 4% 时，CAPM 预期收益约 6.8%</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 2：实际利率与预期收益算例。实际利率：无风险 5%，通胀 3%，结果 2%；股票预期：Risk-free 2%，Inflation 4% 溢价，Result 6.8%。无风险 2%、beta 1.2、股权风险溢价 4% 时，CAPM 预期收益约 6.8%。单位：百分比，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-028-3-title fig-inv-028-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-028-3-title">股票与债券对利率的敏感度对比</title>
    <desc id="fig-inv-028-3-desc">股票与债券对利率的敏感度对比。股票：久期 长，现金流 增长，通胀 可转嫁；债券：久期 固定，现金流 票息，通胀 购买力受损。股票现金流可随通胀调整，债券票息固定；两者对实际利率的敏感度不同。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">股票</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">久期</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">长</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">现金流</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">增长</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">通胀</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">可转嫁</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">债券</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">久期</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">固定</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">现金流</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">票息</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">通胀</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">购买力受损</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">股票现金流可随通胀调整，债券票息固定；两者对实际利率的敏感度不同</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：股票与债券对利率的敏感度对比。股票：久期 长，现金流 增长，通胀 可转嫁；债券：久期 固定，现金流 票息，通胀 购买力受损。股票现金流可随通胀调整，债券票息固定；两者对实际利率的敏感度不同。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-028-4-title fig-inv-028-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-028-4-title">宏观到资产分析适用的 6 个条件</title>
    <desc id="fig-inv-028-4-desc">宏观到资产分析适用的 6 个条件。数据口径一致；冲击可分离；政策可传导；风险溢价可测；市场未定价；资产现金流敏感。6 项缺一，宏观信号就可能变成噪声；是否可用取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对数据、冲击与定价</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">数据口径一致</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">频率与季调</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">冲击可分离</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">增长/通胀</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">政策可传导</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">利率到贴现率</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">风险溢价可测</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">利差与波动</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">市场未定价</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">预期差</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">资产现金流敏感</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">盈利弹性</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，宏观信号就可能变成噪声；是否可用取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：宏观到资产分析适用的 6 个条件。数据口径一致；冲击可分离；政策可传导；风险溢价可测；市场未定价；资产现金流敏感。6 项缺一，宏观信号就可能变成噪声；是否可用取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="snap-inv-028-us-inflation-policy-5-zh-t snap-inv-028-us-inflation-policy-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="snap-inv-028-us-inflation-policy-5-zh-t">美国通胀与有效联邦基金利率：月度走势（2024—2026）</title>
<desc id="snap-inv-028-us-inflation-policy-5-zh-d">美国 CPI 月度同比与有效联邦基金利率月度均值按共同月份对齐，缺值月份已剔除。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,174.3 54.3,171.1 66.5,154.0 78.8,160.3 91.0,165.0 103.3,180.6 115.5,184.6 127.8,203.8 140.1,208.5 152.3,200.3 164.6,192.3 176.8,185.0 189.1,179.1 201.4,188.5 213.6,211.1 225.9,215.3 238.1,213.0 250.4,196.5 262.6,194.6 274.9,183.5 287.2,178.5 299.4,193.0 311.7,196.1 323.9,211.4 336.2,209.9 348.5,165.6 360.7,136.5 373.0,113.5 385.2,151.2 397.5,160.0 409.7,158.3 422.0,140.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,56.7 54.3,56.7 66.5,56.7 78.8,56.7 91.0,56.7 103.3,56.7 115.5,56.7 127.8,56.7 140.1,67.2 152.3,83.0 164.6,92.6 176.8,101.1 189.1,109.2 201.4,109.2 213.6,109.2 225.9,109.2 238.1,109.2 250.4,109.2 262.6,109.2 274.9,109.2 287.2,114.7 299.4,133.1 311.7,140.7 323.9,145.5 336.2,145.5 348.5,145.5 360.7,145.5 373.0,146.1 385.2,146.3 397.5,146.1 409.7,146.0 422.0,139.8"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">5.6 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">2.1 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2024-01</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026-09</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">美国 CPI 同比</text>
<text x="158" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">有效联邦基金利率</text>
</svg>
  <figcaption>图 5：美国通胀与有效联邦基金利率：月度走势（2024—2026）。单位：%；样本：2024-01 至 2026-09 剔除缺值月份后的 32 个月度观测；数据来源：BIS 长期 CPI 统计与纽约联储 EFFR，见来源[12][13]；可复算数据表：data/snapshots/2026-10-30/us-inflation-policy-rate.json。</figcaption>
</figure>

### 决策单：增长与通胀的分解、实际利率与贴现率、跨资产传导与风险溢价 怎么放进同一张表

这张组合单先写约束，不写观点。读《宏观到资产：增长、通胀与政策如何定价》时先问：组合的负债、期限、税基和可交易范围是什么？“增长与通胀的分解”和“实际利率与贴现率”在哪个账户、哪一段期限里比较？这是方法文，先把输入、步骤和失败条件写全。

先写增长与通胀的分解的口径：总收益还是价格收益、税前还是税后、本币还是外币？“把相关关系当成因果关系”多半是把不同账户、不同期限的收益放在一张表上；先统一币种、费用和再平衡频率，再谈优劣。

接着写实际利率与贴现率与跨资产传导与风险溢价的关系：风险预算、相关性、流动性和交易成本各改变多少，最后落到组合的哪一项？若某一环只是假设，就在表里标出来，不要把它写成已实现的事实。

INV-028｜然后把正文组合算例放回同一张表：先抄下币种、费用、再平衡频率和原始数值，按同一口径复算一次，再改一个参数看结果是否翻转。若结果只在某个假设下成立，就把这个假设写在表头；换了假设就翻转的结论，只能作为情景，不能作为配置依据。

INV-028｜最后写反证：若相关性上升、流动性变差、税后收益被费用吃掉，增长与通胀的分解的优势是否还在？把翻转条件写进组合单，才知道什么时候应该减仓、换仓或什么都不做。

INV-028｜再把负债和期限放进来。长期负债配短久期资产、浮动负债配固定收益，都会让“平均收益”在某个时点失效；组合单要写现金流到期表，不能只写预期收益和波动率。

INV-028｜如果只能保留一行，就保留跨资产传导与风险溢价的再平衡规则：什么信号触发、多久检查一次、交易成本上限是多少。其余解释可以压缩，这一行不能省；它决定这套配置能不能被持续执行。

INV-028｜这张单子不是一次性作业。每读到一个新数字，就回到“增长与通胀的分解”或“跨资产传导与风险溢价”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

INV-028｜存档时把《宏观到资产：增长、通胀与政策如何定价》的“增长与通胀的分解”与“跨资产传导与风险溢价”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

INV-028｜来源怎么用：完整出处见文末来源。这条来自Board of Governors of the Federal Reserve System，只支撑方法或口径，不构成投资建议。引用时把作者、标题、年份和访问日期写全，别把历史示例当成未来收益。

## 边界算例：增长 4%、通胀 3%、政策利率 2%，实际利率为负

设名义政策利率 2%、通胀 3%，实际利率约 -1%；若增长 4%、盈利预期随之上调 5%，但贴现率因风险溢价上升 1 个百分点，资产价格可能一涨一跌。若通胀升到 5%、政策利率升到 4%，实际利率仍 -1%，但名义贴现率更高，长久期资产估值压力更大；若增长降到 1%，盈利预期下调 3%，分子分母同时恶化。

反转条件是“冲击是供给还是需求”：需求扩张提升盈利，供给收缩压低盈利并推高通胀，同样“增长+通胀”组合对资产含义相反。边界在于，宏观到资产不是单变量映射；实际利率、盈利预期和风险溢价三条链要分别走，再合并。

以上数字均为教学假设，不是宏观预测。

## 关联

- 与 **INV-006 宏观情景分析** 的关系：母文给出模块总框架；本文把「增长、通胀与政策利率如何分别进入资产价格」单独拆开，落到可计算的例子和适用条件上。
- 与 **INV-007 行业竞争与商业模式** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「增长、通胀与政策利率如何分别进入资产价格」。
- 与 **INV-025 投资策略** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「增长、通胀与政策利率如何分别进入资产价格」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 利率题：名义利率 5%、通胀 3%，实际利率是多少？若通胀降到 1%，实际利率如何变化？
2. 通道题：增长超预期但通胀也超预期，对股票和债券分别可能有什么影响？请分通道写。
3. 条件题：列出宏观到资产分析失效的三项条件，并说明每项如何改变结论。
4. 用本文的框架说明「增长与通胀的分解」与「实际利率与贴现率」之间的因果链，并给出一个可观察指标。
5. 结合《宏观到资产：增长、通胀与政策如何定价》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. 结合《宏观到资产：增长、通胀与政策如何定价》：列出至少三项适用边界，并说明其中哪一项最容易被忽略。
7. 结合《宏观到资产：增长、通胀与政策如何定价》：构造一个反例，使本文的结论不成立；写清反例需要的条件。
8. 结合《宏观到资产：增长、通胀与政策如何定价》：如果只能保留一项检查，你会保留哪一项？说明它如何防止最严重的误判。
9. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《宏观到资产：增长、通胀与政策如何定价》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
10. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“增长与通胀的分解”。
11. **来源复核（高阶）。** 在《宏观到资产：增长、通胀与政策如何定价》中，核心来源[1]《2026 Stress Test Scenarios》（Board of Governors of the Federal Reser…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：与 INV-006 宏观情景分析 的关系：母文给出模块总框架；本文把「增长、通胀与政策利率如何分别进入资产价格」单独拆开，落到可计算的例子和适用条件上。请结合《宏观到资产：增长、通胀与政策如何定价》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 Board of Governors of the Federal Reserve System 的《2026 Stress Test Scenarios》（https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：与 INV-006 宏观情景分析 的关系：母文给出模块总框架；本文把「增长、通胀与政策利率如何分别进入资产价格」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：宏观研究不是预测一个 GDP 数字，而是把增长、通胀、政策利率和风险溢价连成一条资产定价链。 作答时还应写出边界或反例：设名义政策利率 2%、通胀 3%，实际利率约 -1%；若增长 4%、盈利预期随之上调 5%，但贴现率因风险溢价上升 1 个百分点，资产价格可能一涨一跌。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-028-01"></div>

<div data-photo="PH-INV-028-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | 用于核对本文关于「宏观到资产的传导」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] International Monetary Fund | 用于核对本文关于「宏观到资产的传导」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] OpenStax | 用于核对本文关于「宏观到资产的传导」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] OpenStax | 用于核对本文关于「增长与通胀的分解」与「实际利率与贴现率」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Expense (% of GDP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Manufacturing, value added (annual % growth)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Services, value added (annual % growth)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Adjusted net national income (annual % growth)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“GDP growth (annual %)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] Bank for International Settlements | 用于核对美国 CPI 月度同比的口径与月份；图中与政策利率并列展示，正文不将其写成预测。 |
| [13] Federal Reserve Bank of New York | 用于核对有效联邦基金利率月度均值；它是市场成交利率，不是联邦基金目标区间。 |

## 来源

1. Board of Governors of the Federal Reserve System, *2026 Stress Test Scenarios*, Board of Governors of the Federal Reserve System. https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm
2. International Monetary Fund, *World Economic Outlook (WEO) Database: Assumptions and Data Conventions*, International Monetary Fund. https://www.imf.org/en/Publications/WEO/weo-database/assumptions-and-data-conventions
3. OpenStax, *Principles of Finance 2e, 18.5 Forecasting Cash Flow and Assessing the Value of Growth*, OpenStax. https://openstax.org/books/principles-finance-2e/pages/18-5-forecasting-cash-flow-and-assessing-the-value-of-growth
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/>（访问日期：2026-11-25）
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
7. World Bank. *Expense (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.TOTL.GD.ZS>（访问日期：2026-12-19）
8. World Bank. *Manufacturing, value added (annual % growth) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NV.IND.MANF.KD.ZG>（访问日期：2026-12-19）
9. World Bank. *Services, value added (annual % growth) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NV.SRV.TOTL.KD.ZG>（访问日期：2026-12-19）
10. World Bank. *Adjusted net national income (annual % growth) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.NNTY.KD.ZG>（访问日期：2026-12-19）
11. World Bank. *GDP growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.MKTP.KD.ZG>（访问日期：2026-12-19）
12. Bank for International Settlements. *Consumer price indices (CPIs) — BIS statistics*. Bank for International Settlements. <https://www.bis.org/statistics/cpi.htm>（访问日期：2026-10-30）
13. Federal Reserve Bank of New York. *Effective federal funds rate (EFFR)*. Federal Reserve Bank of New York. <https://markets.newyorkfed.org/api/rates/unsecured/effr/search.json>（访问日期：2026-10-30）
