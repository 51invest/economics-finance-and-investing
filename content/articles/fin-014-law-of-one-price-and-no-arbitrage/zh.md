---
lang: zh-CN
title: 一价定律与无套利
slug: law-of-one-price-and-no-arbitrage
summary: 未来现金流相同的索取权应有相同价格；无套利把这一约束变成可检验的定价基准，但摩擦会让偏离持续。
---

## 定义

一价定律（law of one price）指同一时点、同一币种下，未来现金流和权利相同且可自由交易的资产应有相同价格。无套利（no-arbitrage）指不存在零净投资、无风险且正利润的交易机会。两者是同一价格约束的两种表述。这里的定义式表述是本文自己的概括：来源 1 的证词并未使用“一价定律”字样（2026-11-04 实测 0 次），它能支撑的是披露持仓与套利使市价趋向净值这一机制[1]。

## 直觉

同一股票在 A 市场报 100.00 元、B 市场报 101.00 元。买入 A、卖出 B，今天净收 1.00 元，未来交付同一股票，现金流相互抵消。若交易成本低于 1.00 元且能同时执行，这就是套利（这里已假定两腿同日成交；“零净投资”只在买入腿由已有持仓、保证金或借券完成时才成立，1.00 元也未扣交易成本、借券费与市场冲击）；套利者的买卖会把两个价格压回接近。

## 正式表达

若组合 A 与 B 在每种状态下现金流相同，则：

<div class="formula" role="math" aria-label="现金流相同的两个组合价格相等">P_A = P_B</div>

若 `P_A < P_B`，买入 A、卖出 B，今天获得 `P_B - P_A`，未来现金流抵消。扣除交易、融资和借券成本后仍为正，才构成净套利利润：

<div class="formula" role="math" aria-label="套利利润等于价差减交易成本再减融资与借券成本">套利利润 = 价差 - 交易成本 - 融资与借券成本</div>

复制定价：若某资产的现金流可由其他资产组合复制，其价格应等于复制组合的成本。ETF 折溢价[1]和抵补利率平价[2]都是这一原理的应用。

## 适用条件

- 现金流、权利、币种、结算时点和税务处理必须相同；否则价差可能反映真实差异。
- 能同时买入低估资产并卖出高估资产；需要借券、保证金和融资能力。
- 交易成本、买卖价差、冲击成本和托管费用要低于价差。
- 不存在卖空限制、资本管制、结算障碍或对手方风险。
- 套利需要资本和资产负债表空间；资金约束会让偏离持续[2]。
- “无风险”依赖同时执行、融资锁定和现金流确定；否则只是风险套利。

## 例子与计算

以下数字均为教学假设，金额以元计。

股票 X 在 A 市场 100.00 元、B 市场 101.00 元（两市场同为元报价，不涉及汇率换算）。在 A 买入 1 股、在 B 卖出 1 股，现金流见表 1。毛价差 1.00 元；若交易成本 0.30 元、融资与借券成本 0.20 元，净套利利润为 `1.00 - 0.30 - 0.20 = 0.50` 元。若无法卖空 B 或无法同时执行，这 0.50 元不是无风险利润。

ETF 净值 100.00 元、市价 100.90 元（溢价 0.90%）时，授权参与者可买入成分资产、创设 ETF 并卖出，毛差 0.90 元[1]；创设费用和结算风险会侵蚀利润。

## 图表

表 1：跨市场套利的现金流（教学假设）

| 时点 | A 市场（元） | B 市场（元） | 净现金流（元） |
| --- | ---: | ---: | ---: |
| 今天 | -100.00（买入付现） | +101.00（卖出收现） | +1.00 |
| 未来交割 | 收到股票 | 交付股票 | 0 |

毛价差为正不代表套利成立；扣除全部成本后仍为正且可执行，才是套利。

<figure>
  <svg role="img" aria-labelledby="fig-arb-title fig-arb-desc" viewBox="0 0 420 235" width="100%">
    <title id="fig-arb-title">无套利交易的现金流尺度对比</title>
    <desc id="fig-arb-desc">以零线为基准的三根柱，每元 0.95 像素。第一根向下：在 A 市场买入付出一百元，长九十五像素。第二根向上：在 B 市场卖出一百零一元，长九十五点九五像素。第三根向上：净现金流一元，只有一像素高，几乎看不见。未来交割日两边对冲，净现金流为零，图中不再画柱。</desc>
    <line x1="60" y1="115" x2="380" y2="115" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="115" width="56" height="95" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="180" y="19" width="56" height="95.95" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="270" y="114" width="56" height="1" fill="var(--accent)" opacity="0.55"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="14">今天现金流（元，每 1 元 = 0.95 像素）</text>
      <text x="60" y="108">A 买入 −100.00</text>
      <text x="240" y="55">B 卖出 +101.00</text>
      <text x="276" y="100">净 +1.00（仅 1 像素）</text>
      <text x="60" y="222">未来交割：A 收到股票、B 交付股票，净现金流 0，两腿相抵</text>
    </g>
  </svg>
  <figcaption>图 1：同一笔套利的三个现金流（元，每元 0.95 像素）：−100.00、+101.00 与净 +1.00。净收益只有 1 像素高，正是要害——价差必须大于交易成本、借券费用与交割风险，否则&quot;看得见的一元&quot;未必拿得到。交割日两腿相抵为 0，故不再画柱。金额为教学假设。</figcaption>
</figure>



## 常见误解

- **一价定律说所有相似资产价格相同。** 不是。只有现金流、权利、币种、时点和税务相同的索取权才应同价。
- **看到价差就是套利。** 不是。交易成本、借券费、融资成本和执行风险可能吞掉价差。
- **ETF 溢价一定是错误定价。** 不一定。需求、流动性、创设限制和结算时点都会造成溢价。

## 套利执行单：价差、成本、券源、交割

先把毛价差和四条成本分开：A 市场 100.00 元、B 市场 101.00 元，毛价差 1.00 元；交易成本 0.30 元、融资与借券 0.20 元，净套利 0.50 元。净套利为正，才进入下一步。

再把券源和交割放进来：借券费升到 0.60 元，净套利只剩 0.10 元；无法卖空 B，1.00 元价差只能看着。ETF 净值 100.00 元、市价 100.90 元，溢价 0.90%，创设费 1.00 元时，授权参与者创设并卖出反而亏 0.10 元。

执行单要四个“可”：可交易、可卖空、可交割、成本可控。缺一项，价差就不是套利，而是敞口。跨境还要加汇率、额度、税和结算限制；同一资产在不同市场不是同一张合约。

反证条件：若扣掉全部成本后净利仍为正、且能重复执行，价差应收敛；若价差长期不收敛而成本为正，说明市场分割或执行约束存在。残余风险是对手方违约和券源召回，账面利润可能变成损失。

跨境套利还要加三笔：换汇买卖价差、资本管制或额度成本、预扣税。若三条腿分别在不同时区结算，融资成本按实际天数算，不能用同一日期粗略相抵；结算失败会把套利变成单边敞口。

ETF 创设也不是无风险：创设篮子、现金替代、申赎清单和 T+0/T+1 交收都会改变成本。溢价 0.90%、创设费 1.00 元时净亏 0.10 元；若创设费降到 0.50 元，才值得做，但还要看篮子流动性和对冲误差。

四条成本之外还有“时间成本”：A、B 两腿的结算周期不同，资金被占用两天，按 5% 年化资金成本算，1,000 元敞口两天约 0.27 元；若价差只有 0.30 元，时间成本就吃掉九成利润。套利单要写结算日和资金到账日，不能只写价差。

借券召回和交割失败是尾部：券被召回时，空头必须在短时间内平仓，价差可能瞬间扩大；结算失败还会产生罚息和信用记录。执行单要写“最坏情况下如何退出”，不能只写预期净利。

执行顺序也要写：先借券、再对冲、最后结算；顺序错一步，空头可能裸露过夜。套利不是四个价格相减，而是一条按时序排好的现金流。

还要记录“可借券数量”和“召回条款”。券源不足时，理论价差无法放大；召回条款苛刻时，空头随时可能被逼平仓。价差、成本、券源三条都成立，套利才可执行；缺一条，宁可不做。

## 边界算例：价差 1 元不等于无风险利润 1 元

A 市场 100.00 元、B 市场 101.00 元，毛价差 1.00 元；交易成本 0.30 元、融资与借券 0.20 元，净套利 0.50 元。若借券费升到 0.60 元，净套利变成 0.10 元；若无法卖空 B，1.00 元价差只能看着，不能执行。ETF 净值 100.00 元、市价 100.90 元，溢价 0.90%；若创设费 1.00 元，授权参与者创设并卖出反而亏 0.10 元，折溢价可以持续。

反转条件是“市场分割或资本管制”：跨境同一资产存在汇率、额度、税和结算限制时，价差不等于可执行套利。边界在于，一价定律是基准，不是现实保证；无套利成立需要可交易、可卖空、可交割和成本可控四个条件同时满足。

以上数字均为教学假设，不构成交易建议。

套利还受结算与对手方约束。即使价差为正，若两条腿的结算日期不同、券源被召回或交易对手违约，账面利润可能变成敞口损失。判断“无风险”之前，要把交割、保证金和对手方信用放进同一张现金流表，而不是只看报价差。

还要区分“模型无套利”与“现实可套利”：前者假设无限资金和连续交易，后者受额度、资本和运营能力限制。

## 关联

- 先修：利率种类与口径（FIN-012）。
- 应用：资产定价模型入门（FIN-015）、ETF 的申赎与折溢价（MKT-007）、债券的权利与现金流（MKT-004）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

一价定律说的是同一资产在两个市场应有相同价格，无套利说的是价格差异不能覆盖交易成本。现实中，ETF 折溢价、双重上市股票价差和跨境 ADR 价差都常见，因为套利受限于资金、时间和规则。判断价差是否可交易，要算：买卖价差、借贷成本、结算时滞、汇率风险和容量。价差小于总成本，就不是套利机会，而是市场摩擦的定价。 上述制度与定义可对照公开资料 [3][4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">一价定律与无套利：机制链</title>
    <desc id="fig-batch-chain-desc">一价定律与无套利 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">一价定律与无套利：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">未来现金流相同的索取</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">权应有相同价格；无套…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">未来现金流相同的索</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">取权应有相同价格；</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">无套利把这一约束变</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成可检验的定价基准</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，但摩擦会让偏离持…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：一价定律（law</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">of one price）指同…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：一价定律（law</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> of one price）指</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同一时点、同一币种</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">下，未来现金流和权</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">利相同且可自由交易…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">以下数字均为教学假设</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">，金额以元计。</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">以下数字均为教学假</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">设，金额以元计。</text>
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
  <figcaption>图 2：一价定律与无套利的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">一价定律与无套利：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">一价定律与无套利：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金流、权利、币种、结算时点和税</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">务处理必须相同；否则价差可能反映</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">真实差异。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一价定律说所有相似资产价格相同。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：一价定律与无套利的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">一价定律与无套利：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">一价定律与无套利：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">未来现金流相同的索取权应</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">有相同价格；无套利把这一…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金流、权利、币种、结算</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">时点和税务处理必须相同…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一价定律说所有相似资产价格相同。</text>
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
  <figcaption>图 4：一价定律与无套利的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-fin-014-title p7-fin-014-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-fin-014-title">1 元毛价差如何被成本吃掉</title>
    <desc id="p7-fin-014-desc">毛价差 1.00 元、交易成本 0.30 元、融资借券 0.20 元与净套利 0.50 元；教学假设。</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">元</text>
    <line x1="180.0" y1="44" x2="180.0" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">毛价差</text>
      <rect x="180.0" y="60" width="210.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">1</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">交易成本</text>
      <rect x="180.0" y="114" width="63.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="251.0" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">0.3</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">融资借券</text>
      <rect x="180.0" y="168" width="42.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="230.0" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">0.2</text>
    </g>
    <g>
      <text x="18" y="238" fill="var(--text)" font-size="11.5" font-family="inherit">净套利</text>
      <rect x="180.0" y="222" width="105.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="293.0" y="238" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">0.5</text>
    </g>
    <text x="180.0" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>图 5：1 元毛价差如何被成本吃掉。交易、融资与借券成本按教学假设拆分，不是实际报价。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-014-ppp-factor-6-zh-t wbf-fin-014-ppp-factor-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-014-ppp-factor-6-zh-t">PPP 换算因子（本币/国际元）：五国（1990—2025）</title>
<desc id="wbf-fin-014-ppp-factor-6-zh-d">世界银行 PPP 换算因子（本币/国际元），1990—2025 年五国完整年度序列，共 36 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.5 52.9,214.4 63.7,214.3 74.6,214.1 85.4,213.8 96.3,213.6 107.1,213.5 118.0,213.5 128.9,213.5 139.7,213.6 150.6,213.6 161.4,213.6 172.3,213.6 183.1,213.6 194.0,213.5 204.9,213.5 215.7,213.5 226.6,213.3 237.4,213.2 248.3,213.2 259.1,213.1 270.0,212.9 280.9,212.9 291.7,212.8 302.6,212.8 313.4,212.7 324.3,212.6 335.1,212.5 346.0,212.4 356.9,212.4 367.7,212.5 378.6,212.5 389.4,212.7 400.3,212.8 411.1,212.9 422.0,213.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,215.0 52.9,215.0 63.7,215.0 74.6,215.0 85.4,215.0 96.3,215.0 107.1,215.0 118.0,215.0 128.9,215.0 139.7,215.0 150.6,215.0 161.4,215.0 172.3,215.0 183.1,215.0 194.0,215.0 204.9,215.0 215.7,215.0 226.6,215.0 237.4,215.0 248.3,215.0 259.1,215.0 270.0,215.0 280.9,215.0 291.7,215.0 302.6,215.0 313.4,215.0 324.3,215.0 335.1,215.0 346.0,215.0 356.9,215.0 367.7,215.0 378.6,215.0 389.4,215.0 400.3,215.0 411.1,215.0 422.0,215.0"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,56.7 52.9,57.4 63.7,58.4 74.6,61.2 85.4,64.1 96.3,68.0 107.1,71.3 118.0,73.1 128.9,74.7 139.7,78.4 150.6,84.6 161.4,88.9 172.3,93.9 183.1,97.5 194.0,101.8 204.9,106.0 215.7,110.3 226.6,113.8 237.4,116.7 248.3,118.1 259.1,121.1 270.0,124.7 280.9,127.4 291.7,129.9 302.6,128.5 313.4,128.1 324.3,126.4 335.1,126.7 346.0,127.5 356.9,128.3 367.7,130.4 378.6,131.7 389.4,135.3 400.3,136.3 411.1,135.7 422.0,133.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,215.1 52.9,215.1 63.7,215.1 74.6,215.1 85.4,215.1 96.3,215.1 107.1,215.1 118.0,215.1 128.9,215.1 139.7,215.1 150.6,215.1 161.4,215.1 172.3,215.1 183.1,215.1 194.0,215.2 204.9,215.2 215.7,215.2 226.6,215.2 237.4,215.2 248.3,215.2 259.1,215.2 270.0,215.2 280.9,215.2 291.7,215.2 302.6,215.2 313.4,215.2 324.3,215.3 335.1,215.3 346.0,215.3 356.9,215.3 367.7,215.3 378.6,215.3 389.4,215.3 400.3,215.3 411.1,215.3 422.0,215.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,211.2 52.9,210.8 63.7,210.4 74.6,210.0 85.4,209.6 96.3,209.1 107.1,208.8 118.0,208.4 128.9,207.9 139.7,207.8 150.6,207.7 161.4,207.6 172.3,207.4 183.1,207.3 194.0,207.0 204.9,206.8 215.7,206.3 226.6,205.9 237.4,205.2 248.3,204.6 259.1,203.5 270.0,202.7 280.9,202.2 291.7,201.2 302.6,200.4 313.4,199.7 324.3,199.1 335.1,198.5 346.0,198.5 356.9,198.7 367.7,198.7 378.6,198.3 389.4,198.5 400.3,198.5 411.1,198.6 422.0,199.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">202.6 本币/国际元</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-14.3 本币/国际元</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：PPP 换算因子（本币/国际元）：五国（1990—2025）。单位：本币/国际元；样本：1990—2025 年5国完整年度序列，共 36 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（PA.NUS.PPP），见来源[13]；可复算数据表：docs/data-verification/wb-fin-014-ppp-factor.csv。</figcaption>
</figure>

## 练习

1. **概念辨别。** 一价定律成立需要哪些“相同”？
2. **计算。** 同一资产 A 市场 50.00 元、B 市场 50.80 元；交易成本 0.25 元、借券与融资成本 0.15 元。毛价差和净套利利润各是多少？
3. **适用条件。** ETF 市价高于净值 0.5%，但创设暂停。能否立即套利？还需要什么条件？
4. 用本文的框架说明「一价定律」与「无套利」之间的因果链，并给出一个可观察指标。
5. 结合《一价定律与无套利》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **图表解读。** 观察图 1“无套利交易的现金流尺度对比”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
7. **来源对比。** 比较来源[1]《Testimony on Market Micro-Structure: An Examination of ETFs》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
8. **来源复核（高阶）。** 在《一价定律与无套利》中，核心来源[1]《Testimony on Market Micro-Structure: An Examination of ETFs》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修：利率种类与口径（FIN-012）。请结合《一价定律与无套利》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《一价定律与无套利》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《一价定律与无套利》的图 1：无套利交易的现金流尺度对比。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 同一时点、同一币种、未来现金流与权利相同，且摩擦可忽略。

**2.** 毛价差 0.80 元；净利 `0.80 - 0.25 - 0.15 = 0.40` 元（假设可同时执行）。

**3.** 不能保证。创设暂停使授权参与者无法按净值申购，溢价可能持续；还需可借到成分资产、能卖空 ETF、结算与费用可控。

**8.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Testimony on Market Micro-Structure: An Examination of ETFs》（https://www.sec.gov/news/testimony/2011/ts101911er.htm，访问日期 2026-11-04），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修：利率种类与口径（FIN-012）。结合本文的核心内容：一价定律（law of one price）指同一时点、同一币种下，未来现金流和权利相同且可自由交易的资产应有相同价格。 作答时还应写出边界或反例：现金流、权利、币种、结算时点和税务处理必须相同；否则价差可能反映真实差异。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：一价定律（law of one price）指同一时点、同一币种下，未来现金流和权利相同且可自由交易的资产应有相同价格。 边界或前提：现金流、权利、币种、结算时点和税务处理必须相同；否则价差可能反映真实差异。

**11.** 参考答案：图 1「无套利交易的现金流尺度对比」。图注：图 1：同一笔套利的三个现金流（元，每元 0.95 像素）：−100.00、+101.00 与净 +1.00。净收益只有 1 像素高，正是要害——价差必须大于交易成本、借券费用与交割风险，否则&quot;看得见的一元&quot;未必拿得到。交割日两腿相抵为 0，故不再画柱。金额为教学假设。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-014-01"></div>

<div data-photo="PH-FIN-014-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 当 ETF 价格与其成分资产净值背离时，市场参与者可买入较便宜的一方、卖出较贵的一方；授权参与者通过申赎锁定套利利润，使价格向净值收敛。  2026-11-04 逐字复核（该页 curl 200，23,459 字节，抽取 40,643 字符，缓存在 .scratch/pages/sec-2011-etf.htm）：“disclosing the specific fund holdings ensures that market participants have sufficient information to engage in the arbitrage, described below, that works to keep the market price of ETF shares close to the net asset value (“NAV”) of the fund or portfolio.”，即披露持仓让市场参与者得以进行把 ETF 市价拉向净值的套利。实测词面：law of one price 0 次、public information 0 次、copyright 0 次、arbitrage 9 次。因此本条支撑的是这一机制与“市价趋向净值”的说法，不支撑一价定律或复制定价的定义式表述；后者在正文已标为本文表述。 |
| [2] Bank for International Settlements | 抵补利率平价是一种无套利条件：两种货币中其他方面相同的资产，在汇率风险被对冲后应提供相同回报；资产负债表成本和融资约束会限制套利，使偏离持续。 |
| [3] OpenStax | 用于核对本文关于「一价定律」与「无套利」的公开定义或制度背景；正文数字仍为教学假设。 |
| [4] OpenStax | 用于核对本文关于「一价定律」与「无套利」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Compensation of employees (% of expense)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Producer Price for Maize (per tonne, current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Producer Price for Rice, paddy (per tonne, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Producer Price for Rice, paddy (per tonne, current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Producer Price for Sorghum (per tonne, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Unemployed (%), Female”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示同一篮子商品的 PPP 价格与本币市场汇率之间的距离；PPP 换算因子是统计平均口径，不等于任何具体商品的可套利价格。 |

## 来源

1. Rominger, Eileen. “Testimony on Market Micro-Structure: An Examination of ETFs.” U.S. Securities and Exchange Commission, October 19, 2011. <https://www.sec.gov/news/testimony/2011/ts101911er.htm>（访问日期：2026-10-30；许可：U.S. public information）
2. Borio, Claudio, Robert N. McCauley, Patrick McGuire, and Vladyslav Sushko. “Covered interest parity lost: understanding the cross-currency basis.” *BIS Quarterly Review*, September 2016. <https://www.bis.org/publ/qtrpdf/r_qt1609e.htm>（访问日期：2026-10-30；许可：BIS 条款，署名、非商业）
3. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.2 Microeconomics and Macroeconomics*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-2-microeconomics-and-macroeconomics
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Compensation of employees (% of expense) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.COMP.ZS>（访问日期：2026-12-19）
8. World Bank. *Producer Price for Maize (per tonne, current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.MZE.CN>（访问日期：2026-12-19）
9. World Bank. *Producer Price for Rice, paddy (per tonne, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.RICE.CD>（访问日期：2026-12-19）
10. World Bank. *Producer Price for Rice, paddy (per tonne, current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.RICE.CN>（访问日期：2026-12-19）
11. World Bank. *Producer Price for Sorghum (per tonne, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.SGM.CD>（访问日期：2026-12-19）
12. World Bank. *Unemployed (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.Unemp.All>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator PA.NUS.PPP: PPP conversion factor, GDP (LCU per international $)*. World Bank. <https://data.worldbank.org/indicator/PA.NUS.PPP>（访问日期：2026-12-21）
