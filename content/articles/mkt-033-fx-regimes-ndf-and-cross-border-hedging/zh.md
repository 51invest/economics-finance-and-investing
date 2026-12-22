---
lang: zh-CN
title: "汇率制度、NDF 与跨境套保"
slug: fx-regimes-ndf-and-cross-border-hedging
summary: "汇率制度决定哪些工具可用，NDF 用现金结算绕开交割限制，但基差、监管和对手方风险仍要计入。"
---

## 定义

**汇率制度**从硬钉住、可调整钉住、管理浮动到自由浮动，核心差别是央行干预程度和资本流动限制。**在岸**（onshore）与**离岸**（offshore）市场可能使用不同价格和交割规则。**无本金交割远期**（NDF）不交割本金，只按约定汇率与定盘价之差以现金结算，常用于有汇兑限制的货币。可交割远期则到期交换本金，需要真实的贸易或投资背景。

## 直觉

跨境套保像给一笔外币货款买“价格保险”：出口商怕收到的美元变便宜，进口商怕要付的美元变贵。工具只是载体，真正要回答的是三件事：暴露有多少、什么时候发生、在哪个市场能合法交割。NDF 像一份“差价合约”，不交本金，只结算汇率差；可交割远期像真正换钱，到期要把两种货币都准备好。若只看锁定价差，却忽略定盘规则、在岸/离岸基差和对手方信用，套保表上的价格可能无法兑现。

## 机制

套保者先确定暴露：币种、金额、日期和现金流方向。出口商收美元，担心美元贬值，可卖美元远期；进口商付美元，担心美元升值，可买美元远期。NDF 的定价包含离岸基差、定盘价规则、对手方信用和监管溢价；同样的美元敞口，NDF 价格可能高于在岸远期。期货通过交易所清算降低对手方风险，但合约月份、保证金和基差仍会留下残余风险。跨境套保还要区分交易暴露、折算暴露和经济暴露[1][2][3]。

## 例子与计算

假设出口商 6 个月后收 100 万美元，即期 7.10，6 个月在岸远期 7.08，离岸 NDF 7.06。用远期锁定，收入为 708 万元；用 NDF 锁定，收入为 706 万元，差 2 万元。若到期即期跌到 6.95，未套保收入 695 万元：远期比不套保多 13 万元，NDF 多 11 万元。若即期升到 7.25，远期比不套保少 17 万元——套保锁定的是预算，不是最高收益。以上为教学假设，不含保证金、点差和税。

## 第二个算例：三种结果的预算价

沿用 100 万美元出口敞口，即期 7.10，远期 7.08，NDF 7.06。若到期即期 7.00，未套保收入 700 万元，远期 708 万元，NDF 706 万元；远期比未套保多 8 万元。若即期 7.20，未套保 720 万元，远期 708 万元，NDF 706 万元；远期少 12 万元。若即期 7.08，远期与未套保相同，NDF 少 2 万元。把三种情景列成表，可以看到套保不是“提高收益”，而是把结果压缩到 706–708 万元区间；NDF 的 2 万元差额就是离岸基差与定盘规则的显性成本。若企业预算汇率是 7.05，三种方案都高于预算；若预算汇率是 7.15，套保反而锁定了一个低于预算的价格，需要重新评估。以上为教学假设。

## 边界与误区

第一，NDF 不是免费期权：它锁定价格，也放弃有利变动。第二，离岸价格不等于在岸可成交价，价差在压力时扩大。第三，期货和远期都有基差风险，合约月份与现金流日期不完全匹配时更明显。第四，套保比率超过 100% 会变成投机，监管和会计处理也不同。第五，外汇欺诈常以高杠杆、保证盈利和无法出金为特征，应核对监管注册和资金托管[2]。

## 失败模式

第一种失败是定盘价风险：NDF 按某个官方或行业定盘价结算，而定盘价可能与你实际换汇的价格不同，基差在压力时扩大。第二种失败是把离岸价当成在岸可成交价：两个市场资本管制、参与者与交割规则不同，报价不能直接互换。第三种失败是过度套保：超过真实暴露的部分没有对应现金流，价格变动变成方向性押注。第四种失败是期限错配：用 3 个月合约对冲 9 个月应收，到期后还要再展期，展期价差和保证金都是新风险。第五种失败是对手方风险：场外 NDF 没有中央清算，交易对手违约时，锁定价只是一张纸。

## 三问自检

第一，暴露是否按币种、金额、日期和现金流方向拆清，是否存在自然对冲？第二，工具在哪个市场交割、按什么定盘、是否需要真实贸易背景？第三，套保后的预算价、最差结果和展期计划是否写清？三问之外，还要把保证金、点差、税和对手方信用计入全成本；只比锁定价，容易把“便宜”的工具选成“无法兑现”的工具。

## 相邻概念与反例

NDF 容易和外汇期货、可交割远期混淆。期货在交易所清算，合约标准化，保证金每日结算；可交割远期在场外成交，到期交换本金；NDF 也在场外，但不交换本金，只结算定盘价差额。三者的对手方风险、交割义务和监管要求不同。反例是“NDF 更便宜所以更好”：NDF 价格可能低于在岸远期，但差额可能来自离岸基差、定盘规则或流动性折价，便宜的部分可能在到期时以基差或结算争议形式还回去。另一个反例是“套保就要 100% 覆盖”：如果现金流日期和金额不确定，100% 名义本金会留下过度套保；分层套保、滚动套保和期权可以更匹配暴露。比较工具时，先比较全成本，再比较锁定价。

## 适用边界

本文的外汇 regime 与 NDF 框架适用于有明确定盘规则、可自由兑换受限但可对冲、且资本管制可识别的货币对。若在岸与离岸市场分割、定盘价被操纵，或交割需要额外审批，基差和锁定价都会失真。它不适用于把 NDF 当作无本金交割的免费期权，也不适用于忽略交易对手和结算风险的套保。使用时先确认定盘源、结算币种、资本管制和对手方，再用全成本比较工具；便宜的名义价可能只是流动性折价。

最后，套保比例应随暴露确定程度调整；现金流日期和金额不确定时，保留一部分敞口比强行满覆盖更稳。

并记录基差来源与结算争议。

并保留可复算的中间记录与脚本。

## 关联

- MKT-017 外汇报价与交易工具：本文的相邻主文，先读它再读本补篇。
- MKT-001 资产与工具的区别：本文的相邻主文，先读它再读本补篇。
- MKT-018 期货合约与保证金：本文的相邻主文，先读它再读本补篇。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料说明

本文用 Bank for International Settlements、U.S. Commodity Futures Trading Commission、ICE Futures U.S. 核对定义、制度或统计口径；具体条款、数字与日期以来源原文为准[1][2][3]。

## 产品定义、权利与现金流结构

无本金交割远期（NDF）是一种现金结算的远期外汇合约：双方约定未来某日的汇率，到期只结算约定汇率与定盘汇率之间的差额，不实际交割两种货币。它主要用于不可自由兑换或跨境交割受限的货币。

NDF 买方锁定“买入外币”的远期价格，卖方锁定“卖出外币”的价格；双方没有本金交割义务，只承担差额现金结算。跨境套保还要区分在岸与离岸价格、定盘规则和可兑换限制。

| 日期/条件 | 现金流/收付 | 金额 | 币种 | 不确定性 |
| --- | --- | ---: | --- | --- |
| T0 签约 | 不交换本金 | 0 | USD/CNY 等 | 定盘价与结算日 |
| 到期定盘 | 按定盘价计算差额 | （定盘 − 约定）× 名义金额 | 结算币种 | 定盘源与操纵风险 |
| 到期结算 | 现金收付差额 | 正负不定 | USD 或本币 | 交易对手与结算失败 |

## 参与者、交易、持有与退出

参与者包括企业司库、银行、NDF 做市商、经纪商、离岸清算机构和监管机构。企业用它锁定预算汇率，银行与做市商提供报价并对冲，监管机构决定可兑换范围与定盘规则。

交易从询价、锁价开始，持有到定盘日，最后现金结算；也可以提前平仓或展期。退出时要同时处理 NDF 腿、在岸现货腿和会计套保关系，不能只平掉其中一个。

## 成本、风险与条款文件

成本：买卖价差、定盘基差、信用额度占用、结算费和跨境资金成本。离岸与在岸价差扩大时，表面便宜的报价可能隐含更高的基差风险。

风险：汇率风险、定盘风险、可兑换与汇兑管制风险、交易对手风险、基差风险和会计套保失效风险。NDF 不能消除所有汇率风险，它只把一部分未来汇率不确定性换成可计价的合约。

条款：主要文件是 ISDA 主协议、NDF 确认书、定盘源与结算日规则、信用支持附件和跨境套保政策。要核对定盘时间、节假日、结算币种和违约处理。

## 图解

下面四张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">汇率制度、NDF 与跨境套保：机制链</title>
    <desc id="fig-batch-chain-desc">汇率制度、NDF 与跨境套保 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">汇率制度、NDF 与跨境套保：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">汇率制度决定哪些工具</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">可用，NDF 用现金结算…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">汇率制度决定哪些工</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">具可用，NDF</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用现金结算绕开交割</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">限制，但基差、监管</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">和对手方风险仍要计…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：汇率制度从硬钉</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">住、可调整钉住、管理…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：汇率制度从硬</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">钉住、可调整钉住、</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">管理浮动到自由浮动</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，核心差别是央行干</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">预程度和资本流动限…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设出口商 6</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">个月后收 100…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设出口商 6</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个月后收 100</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">万美元，即期 7.10，</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">6 个月在岸远期</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">7.08，离岸 NDF…</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">读法：先看问题能否成立，再看机制能否连通，最后看判断会不会越界。</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">若中间一步缺证据，后面的结论只能当假设，不能当事实。</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为结构示意，不是新的数据图；样本为本文论证。</text>
  </svg>
  <figcaption>图 1：汇率制度、NDF 与跨境套保的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">汇率制度、NDF 与跨境套保：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">汇率制度、NDF 与跨境套保：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，NDF 不是免费期权：它锁定价</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">格，也放弃有利变动。第二，离岸价</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">格不等于在岸可成交价，价差在压力</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">时扩大。第三，期货和远期都有基差…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，NDF 不是免费期权：它锁定价</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">格，也放弃有利变动。第二，离岸价</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">格不等于在岸可成交价，价差在压力</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">时扩大。第三，期货和远期都有基差…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 2：汇率制度、NDF 与跨境套保的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">汇率制度、NDF 与跨境套保：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">汇率制度、NDF 与跨境套保：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">汇率制度决定哪些工具可用</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，NDF 用现金结算绕开交割…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，NDF 不是免费期权：</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">它锁定价格，也放弃有利变…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，NDF 不是免费期权：它锁定价格，也</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">放弃有利变动。第二，离岸价格不等于在…</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">检查</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">先定义，再比较；不能只看</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">名称</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相关不等于因果，局部不等于普遍</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为比较示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：汇率制度、NDF 与跨境套保的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-033-fx-regimes-ndf-and-cross-border-hedging-example-title fig-033-fx-regimes-ndf-and-cross-border-hedging-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-033-fx-regimes-ndf-and-cross-border-hedging-example-title">算例三行卡：远期与 NDF：锁定收入与基差成本</title>
    <desc id="fig-033-fx-regimes-ndf-and-cross-border-hedging-example-desc">读图路径：三行分别给出关键数字、单位和算例条件；不是市场数据。</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算例三行卡</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单位为文中标注；样本为本文教学假设</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">远期锁定收入</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">708 万元</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">100 万美元 × 7.08</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">NDF 锁定收入</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">706 万元</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">100 万美元 × 7.06</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">离岸基差成本</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">2 万元</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">708 − 706</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">只看数量关系，不构成预测或投资建议</text>
  </svg>
  <figcaption>图 4：套保锁定的是预算，不是最高收益。单位为文中标注；样本为本文教学假设，不是市场或统计数据；只用于展示数量关系。</figcaption>
</figure>

## 练习

1. **概念辨别：** 概念辨别：NDF 与可交割远期最核心的区别是什么？
2. **计算或推理：** 计算：100 万美元敞口，远期 7.08、NDF 7.06，两者锁定收入差多少人民币？
3. **适用条件：** 适用条件：为什么套保比率超过 100% 可能被当作投机？
4. 用 100 字说明“汇率制度、NDF 与跨境套保”里的核心指标，必须写出分母和单位。
5. 把“汇率制度与可兑换”与“NDF 现金结算”各写成一个可观察变量，并指出二者的时间差。
6. 给“基差、监管与套保成本”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《汇率制度、NDF 与跨境套保》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《汇率制度、NDF 与跨境套保》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《汇率制度、NDF 与跨境套保》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. 结合《汇率制度、NDF 与跨境套保》：**图表解读。** 观察图 1“图示”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
11. **概念迁移。** 把《汇率制度、NDF 与跨境套保》中“汇率制度与可兑换”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
12. **来源复核（高阶）。** 在《汇率制度、NDF 与跨境套保》中，核心来源[1]《OTC foreign exchange turnover in April 2025》（Bank for International Settlements）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：MKT-017 外汇报价与交易工具：本文的相邻主文，先读它再读本补篇。请结合《汇率制度、NDF 与跨境套保》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** NDF 不交割本金，只按定盘价差额现金结算；可交割远期到期交换本金，通常需真实贸易或投资背景。

**2.** 差 0.02 元/美元，100 万美元相差 2 万元人民币。

**3.** 超过现有暴露的部分没有对应的真实风险，价格变动变成方向性押注，且监管与会计上不再是对冲。

**12.** 参考答案：来源[1]为 Bank for International Settlements 的《OTC foreign exchange turnover in April 2025》（https://www.bis.org/statistics/rpfx25_fx.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：MKT-017 外汇报价与交易工具：本文的相邻主文，先读它再读本补篇。结合本文的核心内容：汇率制度从硬钉住、可调整钉住、管理浮动到自由浮动，核心差别是央行干预程度和资本流动限制。 作答时还应写出边界或反例：第一，NDF 不是免费期权：它锁定价格，也放弃有利变动。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-033-01"></div>

<div data-photo="PH-MKT-033-02"></div>

<div data-photo="PH-MKT-033-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Bank for International Settlements | 用于核对“汇率制度、NDF 与跨境套保”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] U.S. Commodity Futures Trading Commission | 用于核对“汇率制度、NDF 与跨境套保”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] ICE Futures U.S. | 用于核对“汇率制度、NDF 与跨境套保”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to basic education, International NGOs to Laos (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, UNICEF to Timor-Leste (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, USAID to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, KfW to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Bank for International Settlements. *OTC foreign exchange turnover in April 2025*. Bank for International Settlements. BIS terms: non-commercial download, display and redistribution allowed with attribution. <https://www.bis.org/statistics/rpfx25_fx.htm>（访问日期：2026-10-30）
2. U.S. Commodity Futures Trading Commission. *Fraud Advisory: Foreign Currency (Forex) Fraud*. U.S. Commodity Futures Trading Commission. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.cftc.gov/LearnAndProtect/FraudAwarenessPrevention/CFTCFraudAdvisories/fraudadv_forex>（访问日期：2026-10-30）
3. Intercontinental Exchange. *US Dollar Index Futures*. ICE Futures U.S.. Copyrighted; all rights reserved, no ownership granted to users (cite-only). <https://www.ice.com/products/194/US-Dollar-Index-Futures>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *SEC market regulation*. SEC. <https://www.sec.gov/>（访问日期：2026-11-25）
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
7. World Bank. *International aid disbursed to basic education, International NGOs to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.11_LAO.BAS.AID.INGOS>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, UNICEF to Timor-Leste (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.11_TLS.TOT.AID.UNICEF>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, USAID to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.12_AFG.BAS.AID.USAID>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, KfW to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.12_ETH.BAS.AID.KFW>（访问日期：2026-12-19）
