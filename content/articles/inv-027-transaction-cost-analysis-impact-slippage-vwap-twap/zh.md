---
lang: zh-CN
title: "交易成本分析：冲击、滑点与 VWAP/TWAP"
slug: transaction-cost-analysis-impact-slippage-vwap-twap
summary: "交易成本不只是一笔佣金，而是决策价与成交价之间由延迟、价差、冲击和机会成本组成的缺口。"
---

## 定义

**Implementation shortfall** 是组合决策时的“纸面组合”收益与实际组合收益之差，Perold 把它拆成显性佣金、执行价格与决策价格的差、以及未成交部分的机会成本[3]。**滑点**（slippage）是成交价相对基准价的不利变动；**市场冲击**是订单本身消耗流动性造成的价格推移。**VWAP** 是按成交量加权的均价，**TWAP** 是按时间均匀切单的均价；两者都是执行基准，不是投资决策基准。

## 直觉

交易成本像买机票：票面价之外，还有选座、行李、改签和机场交通。下单也是如此，决策价、到达价、成交价和收盘价之间，每一步都可能损耗收益。VWAP 是“按成交量加权的市场平均价”，TWAP 是“按时间平均价”；它们像两种不同口径的“市场基准票价”。用 VWAP 评价大单，等于问“我是否比市场平均买得更好”；用到达价评价，则问“从决定买到真正成交，我付出了多少”。口径不同，结论可能完全相反。

## 机制

订单越大、流动性越薄、越急着成交，冲击越大。价差是立即成交的成本，延迟是等待更好价格时暴露于价格漂移的成本，机会成本是限价单未成交后错过行情。VWAP 把成交价与市场成交量比较，适合评估“是否跟随市场”，但大单自己就是市场成交量的一部分，可能自洽；TWAP 控制时间节奏，却不考虑成交量分布。POV（参与率）按成交量比例切单，能限制冲击，但在流动性骤降时可能完不成。基准选择会改变“成本”的定义，必须先定目标[1][2]。

## 例子与计算

假设决策价 50.00 元，买入 10 万股， arrival price 50.20 元，成交均价 50.50 元，收盘 51.00 元，佣金和税费合计 2,000 元。纸面成本 500 万元，实际成本 505 万元，shortfall 为 5 万元；其中延迟成本 (50.20 − 50.00) × 10 万 = 2 万元，冲击成本 (50.50 − 50.20) × 10 万 = 3 万元，显性费用 0.2 万元，合计 5.2 万元。若只成交 8 万股，剩余 2 万股按收盘价计算机会成本 (51.00 − 50.00) × 2 万 = 2 万元。shortfall 通常以基点表示：5.2 万 / 500 万 ≈ 104bp。以上为教学假设。

## 第二个算例：实现差额拆解

假设决定买入 10,000 股，决策价 100.00 元，下单到达时市场价 100.20 元，期间 VWAP 100.50 元，最终成交均价 100.80 元。实现差额 = (100.80 − 100.00) × 10,000 = 8,000 元，占决策金额 80 个基点。其中延迟成本 = (100.20 − 100.00) × 10,000 = 2,000 元；冲击成本相对到达价 = (100.80 − 100.20) × 10,000 = 6,000 元；相对 VWAP 的差额 = (100.80 − 100.50) × 10,000 = 3,000 元。若只看 VWAP，成本是 30 个基点；若看决策价，成本是 80 个基点。两个数字都对，但回答的问题不同。以上为教学假设，不含佣金、税和机会成本。

## 边界与误区

第一，VWAP 低不等于执行好：如果订单本身推高了成交量，VWAP 会被自己的成交影响。第二，TWAP 不考虑日内流动性，可能在开盘或收盘冲击更大。第三，佣金低不代表总成本低，冲击和机会成本常更大。第四，短期回撤与交易成本要分开，不能把市场下跌都算成滑点。第五，交易成本分析应事前设定基准和 urgency，事后才不能随意换尺子。

## 失败模式

第一种失败是选错基准：用 VWAP 评价一个急于建仓的策略，会低估延迟成本；用决策价评价被动配置，会把市场整体上涨算成执行损失。第二种失败是样本太小：单日、单笔的成本噪声很大，不能从一个 10,000 股订单推断全年能力。第三种失败是“游戏基准”：交易员可以把订单拆到收盘附近，让 VWAP 好看，但实际冲击和机会成本更高。第四种失败是忽略机会成本：未成交的订单没有价格损失，却可能错过整个行情，这部分不在成交均价里。第五种失败是只看显性佣金，不看买卖价差、市场冲击、税费和借券成本。

## 三问自检

第一，评价基准是什么：决策价、到达价、VWAP 还是收盘价，分别回答什么问题？第二，成本拆成了哪几段：延迟、冲击、机会、显性费用，各占多少？第三，样本是否足够、是否经过风格和市场环境调整？三问决定你看到的是“执行能力”，还是“行情送的礼物”。

## 相邻概念与反例

VWAP、TWAP 和实现差额容易混用。VWAP 按成交量加权，适合评价按成交量参与市场的订单；TWAP 按时间加权，适合评价均匀执行的订单；实现差额以决策价为起点，适合评价从决定到成交的全部损耗。三者的基准不同，不能直接比较。反例是“VWAP 好看就是执行好”：交易员可以把订单集中在成交量大的时段，让成交价接近 VWAP，但延迟和机会成本可能更高；如果订单没有全部成交，VWAP 只统计成交部分，未成交的机会成本被隐藏。另一个反例是“佣金低就是成本低”：佣金只是显性费用，买卖价差、市场冲击、税费和借券成本可能更大。比较多笔执行，应统一基准、拆解成本并做样本外检验。

## 适用边界

本文的交易成本框架适用于有可识别决策价、可记录成交明细、且市场冲击可估计的订单。若订单由多个账户拆分、决策价未留痕，或成交发生在流动性断裂时，VWAP/TWAP 和实现差额都会失真。它不适用于把佣金当作全部成本，也不适用于用单笔执行评价交易员。使用时先统一基准和成本口径，再按订单大小、波动率和市场深度分层比较；小单的成本结论不能外推到大单。

最后，若同一订单跨越多个交易日或含暗池成交，决策价与成交价的对应关系会变弱；应把跨日价格漂移单列为延迟成本，并在不同波动率区间分别比较，单日样本不足以支持长期执行政策。

若只有券商回执而缺交易所时间戳，延迟成本只能估为下限；跨市场执行要统一交易时区和汇率，不同流动性时段的成交也不宜直接平均，否则单笔结论会被样本结构放大。

并保留可复算的中间记录与脚本。

## 关联

- 继续读：交易执行、市场冲击与执行成本分析（INV-085）。
- INV-022 交易执行与滑点：本文的相邻主文，先读它再读本补篇。
- INV-019 仓位与再平衡：本文的相邻主文，先读它再读本补篇。
- INV-021 绩效评价与归因：本文的相邻主文，先读它再读本补篇。
- MKT-005 指数与投资基准：本文的相邻主文，先读它再读本补篇。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料说明

本文用 U.S. Securities and Exchange Commission、U.S. Securities and Exchange Commission、The Journal of Portfolio Management 核对定义、制度或统计口径；具体条款、数字与日期以来源原文为准[1][2][3]。

## 研究问题

交易成本分析要回答的不是“成交价好不好”，而是“相对于一个可复现的基准，执行多花了多少”。基准可以是到达价、VWAP、TWAP 或收盘价；基准不同，结论不能直接比较。

## 输入

需要订单到达时间、方向、数量、成交明细、盘口快照、基准价格、佣金、税费、借券费和机会成本。缺失盘口或成交明细时，只能做近似，不能冒充完整 implementation shortfall。

## 假设

假设订单方向、基准时点和费用口径一致；不把事后价格当成执行时的信息；不把未成交部分当成零成本。若基准含未来信息，分析会系统性高估或低估执行质量。

## 步骤

先固定基准和费用口径，再把总差额拆成延迟、冲击、择时和费用；随后按订单、规模、波动率和流动性分组，最后用同一口径复算。

## 结果解读

用基点或每万股成本表达，并同时给出绝对金额和占 ADV 的比例。成本低不等于执行好：如果为了低冲击放慢成交，机会成本可能更高。

## 失败条件

样本太少、基准不可复现、订单方向混在一起、未成交部分被忽略、费用只算佣金、用不同日期比较，都会让结论失效。

## 复现与验证

保留订单时间戳、成交明细、基准计算脚本和费用表；用另一段样本重跑，检查排序和分组结论是否稳定。

## 图解

下面四张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">交易成本分析：冲击、滑点与 VWAP/TWAP：机制链</title>
    <desc id="fig-batch-chain-desc">交易成本分析：冲击、滑点与 VWAP/TWAP 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">交易成本分析：冲击、滑点与 VWAP/TWAP：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">交易成本不只是一笔佣</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金，而是决策价与成交…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交易成本不只是一笔</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">佣金，而是决策价与</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成交价之间由延迟、</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价差、冲击和机会成</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本组成的缺口。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：Implementatio</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">n shortfall…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：Implementat</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ion shortfall</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是组合决策时的“纸</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">面组合”收益与实际</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">组合收益之差，Pero…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设决策价 50.00</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">元，买入 10 万股…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设决策价 50.00</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元，买入 10 万股，</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">arrival price</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">50.20 元，成交均价</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 50.50 元，收盘…</text>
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
  <figcaption>图 1：交易成本分析：冲击、滑点与 VWAP/TWAP的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">交易成本分析：冲击、滑点与 VWAP/TWAP：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">交易成本分析：冲击、滑点与 VWAP/TWAP：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，VWAP 低不等于执行好：如果订</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单本身推高了成交量，VWAP</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">会被自己的成交影响。第二，TWAP</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">不考虑日内流动性，可能在开盘或收…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，VWAP 低不等于执行好：如果订</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单本身推高了成交量，VWAP</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">会被自己的成交影响。第二，TWAP</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">不考虑日内流动性，可能在开盘或收…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 2：交易成本分析：冲击、滑点与 VWAP/TWAP的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">交易成本分析：冲击、滑点与 VWAP/TWAP：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">交易成本分析：冲击、滑点与 VWAP/TWAP：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交易成本不只是一笔佣金，</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">而是决策价与成交价之间由…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，VWAP 低不等于执行</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">好：如果订单本身推高了成…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，VWAP 低不等于执行好：如果订单本</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">身推高了成交量，VWAP…</text>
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
  <figcaption>图 3：交易成本分析：冲击、滑点与 VWAP/TWAP的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-027-transaction-cost-analysis-impact-slippage-vwap-twap-example-title fig-027-transaction-cost-analysis-impact-slippage-vwap-twap-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-027-transaction-cost-analysis-impact-slippage-vwap-twap-example-title">算例三行卡：实现差额：延迟、冲击与总成本</title>
    <desc id="fig-027-transaction-cost-analysis-impact-slippage-vwap-twap-example-desc">读图路径：三行分别给出关键数字、单位和算例条件；不是市场数据。</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算例三行卡</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单位为文中标注；样本为本文教学假设</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">延迟成本</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">2,000 元</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">(100.20 − 100.00) × 1 万股</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">冲击成本</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">6,000 元</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">(100.80 − 100.20) × 1 万股</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">实现差额</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">8,000 元</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">合计 80 个基点</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">只看数量关系，不构成预测或投资建议</text>
  </svg>
  <figcaption>图 4：交易成本不是一个数，延迟和冲击要分开看。单位为文中标注；样本为本文教学假设，不是市场或统计数据；只用于展示数量关系。</figcaption>
</figure>

## 练习

1. **概念辨别：** 概念辨别：VWAP 基准主要衡量什么，又看不见什么？
2. **计算或推理：** 计算：决策价 50、成交均价 50.4、买入 10 万股，仅算价格差的总成本是多少？
3. **适用条件：** 适用条件：为什么限价单的“未成交”也要计入 implementation shortfall？
4. 用 100 字说明“交易成本分析：冲击、滑点与 VWAP/TWAP”里的核心指标，必须写出分母和单位。
5. 把“implementation shortfall”与“冲击与滑点”各写成一个可观察变量，并指出二者的时间差。
6. 给“VWAP/TWAP 基准的盲区”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《交易成本分析：冲击、滑点与 VWAP/TWAP》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《交易成本分析：冲击、滑点与 VWAP/TWAP》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《交易成本分析：冲击、滑点与 VWAP/TWAP》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念迁移。** 把《交易成本分析：冲击、滑点与 VWAP/TWAP》中“implementation shortfall”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **来源对比。** 比较来源[1]《Trade Execution》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
12. **来源复核（高阶）。** 在《交易成本分析：冲击、滑点与 VWAP/TWAP》中，核心来源[1]《Trade Execution》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：INV-022 交易执行与滑点：本文的相邻主文，先读它再读本补篇。请结合《交易成本分析：冲击、滑点与 VWAP/TWAP》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 衡量成交价相对市场成交量加权均价的偏离；看不见机会成本、延迟成本和订单自身对 VWAP 的影响。

**2.** (50.4 − 50) × 100,000 = 4 万元。

**3.** 未成交部分没有按计划建立仓位，错过后续价格变动，属于机会成本；只看已成交部分会低估总成本。

**12.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Trade Execution》（https://www.sec.gov/investor/pubs/tradexec.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：INV-022 交易执行与滑点：本文的相邻主文，先读它再读本补篇。结合本文的核心内容：Implementation shortfall 是组合决策时的“纸面组合”收益与实际组合收益之差，Perold 把它拆成显性佣金、执行价格与决策价格的差、以及未成交部分的机会成本[3]。 作答时还应写出边界或反例：第一，VWAP 低不等于执行好：如果订单本身推高了成交量，VWAP 会被自己的成交影响。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-027-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 用于核对“交易成本分析：冲击、滑点与 VWAP/TWAP”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] U.S. Securities and Exchange Commission | 用于核对“交易成本分析：冲击、滑点与 VWAP/TWAP”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] The Journal of Portfolio Management | 用于核对“交易成本分析：冲击、滑点与 VWAP/TWAP”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to total education, CEIB to Albania (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, Switzerland to Burkina Faso (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, AFD and French Embassy to Cameroun (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, AFD to Djibouti (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

<div data-photo="PH-INV-027-02"></div>

## 来源

1. U.S. Securities and Exchange Commission. *Trade Execution*. U.S. Securities and Exchange Commission. U.S. public information; copying and further distribution allowed. <https://www.sec.gov/investor/pubs/tradexec.htm>（访问日期：2026-10-30）
2. U.S. Securities and Exchange Commission. *Limit Orders*. U.S. Securities and Exchange Commission. U.S. public information; copying and further distribution allowed. <https://www.sec.gov/answers/limit.htm>（访问日期：2026-10-30）
3. André F. Perold. *The Implementation Shortfall: Paper vs. Reality*. The Journal of Portfolio Management. Copyrighted journal article; cite and link only, no reproduction. <https://doi.org/10.3905/jpm.1988.409150>（访问日期：2026-11-23）
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *International aid disbursed to total education, CEIB to Albania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_ALB.TOTA.AID.CEIB>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, Switzerland to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_BFA.TOTA.AID.CHE>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, AFD and French Embassy to Cameroun (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_CMR.TOTA.AID.FR>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, AFD to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_DJI.TOTA.AID.AFD>（访问日期：2026-12-19）
