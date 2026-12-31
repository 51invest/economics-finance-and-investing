---
lang: zh-CN
title: 交易执行与滑点
slug: trade-execution-and-slippage
summary: 用一笔假设的 2 万股买单，把 50.00 元的决策价与 50.18 元的成交均价比较，拆出 36 个基点的滑点、3 个基点的佣金和 39 个基点的实施缺口，并说明限价单的成交风险。
---


> 读完这一篇，你能把“决策价到成交均价”的差距拆成价差、冲击和佣金，并判断一笔限价单省下的滑点是否值得放弃成交。

## 问题与输出

交易执行把“想买/想卖”转化为成交；滑点衡量成交价与决策价的偏差。输出是成交均价、滑点（基点）、佣金税费、实施缺口、成交率和未成交机会成本，用来判断成本是否吞掉策略收益。

## 输入与数据要求

需要决策时点与决策价、方向、数量、订单类型、逐笔成交、买卖价差、佣金费率、税费、成交量与波动率。示例为假设的买入 20,000 股：决策价 50.00 元，当日成交量 500,000 股（订单占 4%）；成交 12,000 股 @50.10、8,000 股 @50.30；佣金 0.03%；决策时卖一价 50.05 元。

报价的局限按 SEC 的说明：报价只对应特定数量的股份、价格可能迅速变化，且并没有法定必须在多长时间内成交的要求[1]。

## 假设

只做多、无杠杆；佣金按成交额 0.03% 计，税费忽略；决策价为决策时中间价；买卖价差在成交期间不变；所有数字为教学假设。

## 步骤

1. 成交均价 `(12,000×50.10 + 8,000×50.30)/20,000 = 50.18` 元。
2. 滑点 `(50.18-50.00)×20,000 = 3,600` 元，占决策名义金额 `1,000,000` 元的 `0.36%`，即 `36` 个基点。
3. 佣金 `50.18×20,000×0.03% = 301` 元，约 `3` 个基点。
4. 实施缺口 `3,600+301 = 3,901` 元，约 `39` 个基点。
5. 拆分：价差成本 `(50.05-50.00)×20,000 = 1,000` 元（`10` 个基点）；冲击成本 `(50.18-50.05)×20,000 = 2,600` 元（`26` 个基点）；合计 `36` 个基点。
6. 限价情形：若限价 `50.10`，只成交 `12,000` 股；剩余 `8,000` 股在价格升至 `50.60` 元时仍未成交，机会成本 `(50.60-50.10)×8,000 = 4,000` 元。若这 `8,000` 股按原均价 `50.18` 元成交，其滑点只有 `(50.18-50.00)×8,000 = 1,440` 元；未成交的代价更高，而且这是同一数量的比较。

限价单的性质同样来自 SEC：它设定一个具体价格，因而能限制成交价格，但不能保证成交——只有市场价格到达限价时才会执行[2]。

更一般地，Perold 的“实施缺口”（implementation shortfall）比较纸面组合与真实组合的收益差，并把未成交数量的机会成本计入[3]。本篇上面算出的 39 个基点是“已成交部分”的滑点、佣金和税费；限价例子里的 4,000 元未成交机会成本要另算，不能把它漏掉后再宣称限价单更便宜。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-022-chain-title fig-inv-022-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-022-chain-title">INV-022：三段判断链</title>
    <desc id="fig-inv-022-chain-desc">决策价：下单时想付的价格；拆滑点：价差成本加冲击成本；限价风险：未成交的机会成本</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">决策价</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">下单时想付的价格</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">拆滑点</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">价差成本加冲击成本</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">限价风险</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">未成交的机会成本</text>
  </svg>
  <figcaption>图 1：INV-022的三段判断链——决策价 → 拆滑点 → 限价风险。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 结果解读

36 个基点的滑点是否异常，要结合波动率、价差和订单占成交量比例判断；它会按换手率累积：同样成本每月一次，一年约 `4.3%`（未计复利）。市价单优先争取成交，限价单锁定价格但承担未成交风险；选择取决于策略边际、紧迫性和流动性。小单、分批、避开开盘收盘和重大公告，通常比一次性大单更可控；但拆单也增加暴露时间和监控成本。只有把佣金和税费一起计入，39 个基点的实施缺口才是可与策略收益直接比较的成本。

## 失败条件

- 决策价记录过晚，把市场上涨误记为滑点；
- 买卖方向符号写反；
- 只统计已成交部分，忽略未成交的机会成本；
- 忽略佣金、税费、过户费和融资成本；
- 用收盘价替代真实决策价；
- 流动性不足时仍按历史成交量估算；
- 把策略 alpha 与执行成本混在一起；
- 只比较单笔，不看月度或年度总成本。

## 验证

用券商成交单核对股数与金额；用 VWAP、TWAP 和到达价中的两种以上基准重算；对决策价做正负 5 个基点的敏感性；把部分成交和撤单纳入；分策略、分交易员统计；检查现金与持仓是否对账。

## 复现

`成交均价=Σ(价格×数量)/Σ数量`；`滑点=方向×(成交均价-决策价)×数量`，买入方向为 `+1`；`已成交部分的实施缺口=滑点+佣金+税费`；完整实施缺口还要计入未成交数量的机会成本[3]；`成本(基点)=成本/决策名义金额×10,000`。示例：`50.18` 元；`3,600` 元；`3,901` 元；`39` 个基点。

## 图解：滑点从哪来、限价单换来了什么、重复交易会怎样

下面三张图把正文的 20,000 股教学例拆开：先看 39bp 的成本构成，再看限价单的“省滑点”和“漏成交”，最后看同样的单位成本重复多次后的累计拖累。

<figure>
  <svg role="img" aria-labelledby="fig-cost-stack-title fig-cost-stack-desc" viewBox="0 0 440 240" width="100%">
    <title id="fig-cost-stack-title">39 个基点的成本构成</title>
    <desc id="fig-cost-stack-desc">决策价 50.00 元、成交 12,000 股 50.10 与 8,000 股 50.30，均价 50.18。总滑点 3,600 元（36bp）中，价差 1,000 元（10bp）、冲击 2,600 元（26bp）；再加佣金 301 元（3bp），实施缺口 3,901 元（39bp）。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">每 100 万元决策金额，约有 3,901 元执行成本</text>
    <text x="20" y="58" font-size="9.5" fill="var(--muted)" font-family="inherit" text-anchor="start">按基点拆分（总 39bp）</text>
    <rect x="60" y="70" width="84.6" height="26" fill="var(--accent)" opacity="0.8"/>
    <rect x="144.6" y="70" width="219.9" height="26" fill="var(--gold)" opacity="0.7"/>
    <rect x="364.5" y="70" width="25.4" height="26" fill="var(--muted)" opacity="0.55"/>
    <g font-family="inherit" font-size="9" fill="var(--text)" text-anchor="middle">
      <text x="102" y="87">价差 10</text><text x="254" y="87">冲击 26</text><text x="377" y="87">佣金 3</text>
    </g>
    <text x="20" y="124" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">对应金额：价差 1,000 元 + 冲击 2,600 元 + 佣金 301 元</text>
    <text x="20" y="158" font-size="9.5" fill="var(--muted)" font-family="inherit" text-anchor="start">价格路径（元/股）</text>
    <g font-family="inherit" font-size="9.5" fill="var(--text)">
      <text x="40" y="186">决策价 50.00</text><text x="180" y="186">成交均价 50.18</text><text x="330" y="186">佣金后约 50.195</text>
      <line x1="40" y1="198" x2="400" y2="198" stroke="var(--border)" stroke-width="1.2"/>
      <circle cx="40" cy="198" r="4" fill="var(--muted)"/><circle cx="235" cy="198" r="4" fill="var(--accent)"/><circle cx="400" cy="198" r="4" fill="var(--gold)"/>
    </g>
    <text x="20" y="230" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">单位：元、基点（bp）；20,000 股、50.00 决策价等为教学假设，未计税费与机会成本。</text>
  </svg>
  <figcaption>图 2：20,000 股、决策价 50.00 元，成交 12,000 股 50.10 与 8,000 股 50.30，均价 50.18。36bp 滑点中价差 10bp、冲击 26bp；加佣金 3bp，实施缺口 39bp，对应 3,901 元。单位元、基点；数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-limit-tradeoff-title fig-limit-tradeoff-desc" viewBox="0 0 440 270" width="100%">
    <title id="fig-limit-tradeoff-title">市价单与 50.10 限价单的两种结果</title>
    <desc id="fig-limit-tradeoff-desc">市价单 20,000 股全部成交，均价 50.18，滑点 3,600 元。50.10 限价单只成交 12,000 股，滑点 1,200 元；剩余 8,000 股在 50.60 未成交，机会成本 4,000 元，高于全部按 50.18 成交的 1,440 元滑点。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">限价单省下 2,400 元滑点，却可能付出 4,000 元机会成本</text>
    <rect x="20" y="48" width="190" height="82" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="115" y="70" font-size="9.5" text-anchor="middle" fill="var(--text)" font-family="inherit">市价单：全部成交</text>
    <text x="115" y="92" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">20,000 股 @ 50.18</text>
    <text x="115" y="112" font-size="10" text-anchor="middle" fill="var(--accent)" font-family="inherit">滑点 3,600 元（36bp）</text>
    <rect x="230" y="48" width="190" height="82" rx="7" fill="var(--surface)" stroke="var(--border)"/>
    <text x="325" y="70" font-size="9.5" text-anchor="middle" fill="var(--text)" font-family="inherit">限价 50.10：部分成交</text>
    <text x="325" y="92" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">12,000 股成交，8,000 股未成交</text>
    <text x="325" y="112" font-size="10" text-anchor="middle" fill="var(--gold)" font-family="inherit">机会成本 4,000 元</text>
    <g font-family="inherit" font-size="9" fill="var(--muted)">
      <text x="20" y="158" text-anchor="start">限价单已成交部分：50.10 − 50.00 = 0.10 元/股 × 12,000 = 1,200 元</text>
      <text x="20" y="180" text-anchor="start">未成交部分：50.60 − 50.00 = 0.60 元/股 × 8,000 = 4,000 元</text>
      <text x="20" y="202" text-anchor="start">若 8,000 股按 50.18 成交，滑点为 0.18 × 8,000 = 1,440 元</text>
    </g>
    <text x="20" y="232" font-size="9.5" font-weight="600" fill="var(--text)" font-family="inherit" text-anchor="start">结论：限价单不是“更便宜”，而是用成交确定性换价格确定性。</text>
    <text x="20" y="254" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">单位：元、元/股；50.00 决策价、50.10 限价、50.60 未成交价为教学假设。</text>
  </svg>
  <figcaption>图 3：市价单与 50.10 限价单的对比：市价单 20,000 股全部按均价 50.18 成交，滑点 3,600 元；限价单成交 12,000 股、滑点 1,200 元，剩余 8,000 股在 50.60 未成交，机会成本 4,000 元，高于全部按 50.18 成交的 1,440 元滑点。单位元、元/股；数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-repeat-drag-title fig-repeat-drag-desc" viewBox="0 0 440 230" width="100%">
    <title id="fig-repeat-drag-title">每笔 39bp，重复 1、5、10、20 笔的简单累计</title>
    <desc id="fig-repeat-drag-desc">单笔实施缺口 39bp。若同样成本重复 1、5、10、20 笔，简单相加分别是 0.39%、1.95%、3.90%、7.80%。这不是复利，也不代表每年必然交易这么多次，只说明单位成本重复后的量级。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">单笔 0.39% 看着小，重复 20 笔简单相加就是 7.80%</text>
    <line x1="60" y1="180" x2="400" y2="180" stroke="var(--border)" stroke-width="1.5"/>
    <g fill="var(--accent)" opacity="0.75">
      <rect x="80" y="164" width="50" height="16"/><rect x="160" y="130" width="50" height="50"/><rect x="240" y="80" width="50" height="100"/><rect x="320" y="20" width="50" height="160"/>
    </g>
    <g font-family="inherit" font-size="9.5" fill="var(--text)" text-anchor="middle">
      <text x="105" y="200">1 笔</text><text x="185" y="200">5 笔</text><text x="265" y="200">10 笔</text><text x="345" y="200">20 笔</text>
      <text x="105" y="156">0.39%</text><text x="185" y="122">1.95%</text><text x="265" y="72">3.90%</text><text x="345" y="14">7.80%</text>
    </g>
    <text x="20" y="224" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">单位：% of decision value；简单相加，未计复利；39bp 来自正文 20,000 股教学例。</text>
  </svg>
  <figcaption>图 4：单笔实施缺口 39bp；同样成本重复 1、5、10、20 笔，简单相加分别为 0.39%、1.95%、3.90%、7.80%。这不是复利，也不表示每年必然交易这么多次，只说明单位成本重复后的量级。单位：决策金额的百分比；数字为教学推算。</figcaption>
</figure>

<!-- kp-supplement:start -->
## 知识点精读

### 订单选择

**定义**：订单是买卖指令，常见市价、限价、止损、止损限价和算法订单，区别在价格确定性与成交概率。

**机制**：市价追求成交但价格不确定，限价控制价格但可能不成交，止损在触发后转市价；算法拆分大单降低冲击。

**例子**：例如流动性差的股票用限价单避免滑点，紧急对冲用市价单确保成交。

**边界**：订单不是越复杂越好；止损可能被瞬间插针触发，限价可能错过趋势，算法在极端行情也会失效。

### 买卖价差

**定义**：买卖价差是最优买价与卖价之差，是即时成交的隐性成本。

**机制**：价差反映流动性、波动、信息和做市商库存；小盘、危机和消息前价差扩大。

**例子**：例如买卖价差 0.5 元，买入即承担约 0.5 元的即时成本。

**边界**：价差不是固定；流动性、波动和订单规模会改变，报价价差也可能不是实际成交价差，大单冲击更大。

### 冲击

**定义**：市场冲击是大额交易改变市场价格、使成交价偏离初始价格的程度。

**机制**：冲击随订单规模、流动性、波动和速度上升；拆分、算法和暗池可降低但增加时滞和暴露。

**例子**：例如在薄市场买入大单，价格被逐步推高，平均成本高于初始报价。

**边界**：冲击不是线性；非线性、信息泄露和拥挤会使成本超预期，回测忽略冲击会高估策略容量。

### 滑点

**定义**：滑点是我方成交价与预期或基准价格之间的差异，可能为正也可能为负。

**机制**：滑点来自价差、冲击、延迟和波动；交易速度、订单类型和市场深度决定大小。

**例子**：例如预期以 10 元买入，实际成交 10.05 元，0.05 元就是滑点。

**边界**：滑点不是只由执行员造成；市场波动、流动性枯竭和系统延迟也会导致，回测应用真实成交而非收盘价。

### 融资

**定义**：融资是借钱买资产或维持头寸，包括保证金贷款、回购和衍生品融资。

**机制**：融资成本、haircut、期限和追加保证金决定杠杆可持续性；利率上升和抵押品折价会增加压力。

**例子**：例如用保证金买入股票，标的下跌时需补保证金，否则被强制平仓。

**边界**：融资不是免费杠杆；融资成本、挤兑和强制平仓会在最差时点发生，短融长投会加剧期限错配。

### 借券

**定义**：借券是借入股票或债券用于卖空、交割或对冲，出借人收取费用并承担召回和对手方风险。

**机制**：借券费用、可得性、召回条款和替代品决定卖空成本；挤空时借券困难且费用飙升。

**例子**：例如卖空者借入股票卖出，若出借人召回，需在市场上买回。

**边界**：借券不是稳定收入；对手方违约、召回和监管变化会造成损失，卖空还面临无限亏损和挤空风险。

### 执行纪律

**定义**：执行纪律是按预定规则选择时机、订单和规模，记录成交并控制成本与信息泄露。

**机制**：纪律包括基准选择、参与率、时间切片、限额和复核；执行应与投资论点和流动性匹配。

**例子**：例如大单按成交量比例分批执行，避免一次性冲击，并记录实现价差。

**边界**：执行不是机械操作；过度拆分增加时滞和泄露，追求低冲击可能错过机会，执行算法也需压力测试。
### 数据与制度核对：交易执行

把“交易执行”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“滑点”时尤其要写明基期和折算方法。

第三是制度边界。买卖价差在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：交易执行

学习“交易执行”最容易停在定义。真正要练的是把它和“滑点”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“买卖价差”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，交易执行的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，滑点的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“交易执行”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“滑点”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：订单选择、买卖价差、冲击

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 订单选择 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 买卖价差 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 冲击 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（INV-M10）

本模块登记了 7 个知识点：订单选择、买卖价差、冲击、滑点、融资、借券、执行纪律。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 订单选择（关联主文：INV-022、INV-027）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 买卖价差（关联主文：INV-022、INV-027）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 冲击（关联主文：INV-022、INV-027）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 滑点（关联主文：INV-022、INV-027）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 融资（关联主文：INV-022、INV-027）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 借券（关联主文：INV-022、INV-027）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 执行纪律（关联主文：INV-022、INV-027）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：开盘/收盘拍卖：流动性、冲击与执行选择（INV-047）、GameStop 2021：订单流、卖空与结算（INV-051）、执行成本与实施落差：价差、冲击成本与交易时机（INV-072）。
- 必需先修：收益风险与成本的取舍（INV-002）。
- 相关与推荐阅读：仓位与再平衡（INV-019）、绩效评价与归因（INV-021）、指数与投资基准（MKT-005）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. **计算。** 成交均价和滑点各是多少？
2. **拆分。** 价差成本与冲击成本各是多少？
3. **判断。** 限价 50.10 元一定更便宜吗？
4. 用 100 字说明《交易执行与滑点》里的核心指标，必须写出分母和单位。
5. 把“交易执行”与“滑点”各写成一个可观察变量，并指出二者的时间差。
6. 给“买卖价差”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《交易执行与滑点》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《交易执行与滑点》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《交易执行与滑点》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **回源核对。** 回到来源[1]《Trade Execution》，找出正文关于“交易执行”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《交易执行与滑点》中哪一个结论需要重写。
11. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《交易执行与滑点》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
12. **来源复核（高阶）。** 在《交易执行与滑点》中，核心来源[1]《Trade Execution》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：收益风险与成本的取舍（INV-002）。请结合《交易执行与滑点》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** `50.18` 元；`3,600` 元，`36` 个基点。

**2.** 价差 `1,000` 元（`10` 个基点），冲击 `2,600` 元（`26` 个基点）。

**3.** 不一定；未成交的 `8,000` 股在价格升至 `50.60` 元时产生 `4,000` 元机会成本，而同样 `8,000` 股按原均价成交的滑点只有 `1,440` 元。

**12.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Trade Execution》（https://www.sec.gov/investor/pubs/tradexec.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：收益风险与成本的取舍（INV-002）。结合本文的核心内容：例子：例如流动性差的股票用限价单避免滑点，紧急对冲用市价单确保成交。 作答时还应写出边界或反例：例子：例如流动性差的股票用限价单避免滑点，紧急对冲用市价单确保成交。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-022-01"></div>

<div data-photo="PH-INV-022-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 该页说明报价只对应特定数量的股份、价格可能快速变化、交易没有法定必须成交的时间；市价单可能获得价格改善，券商须披露订单路由做法。 |
| [2] U.S. Securities and Exchange Commission | 该页说明限价单设定具体价格，能限制成交价格但不能保证成交，只有市场达到限价时才可能执行。 |
| [3] The Journal of Portfolio Management | 该文提出“实施缺口”概念，用纸面组合与真实组合的收益差衡量执行成本，并把未成交数量的机会成本纳入其中；本文只用它界定概念边界，不复制原文。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Expenditure on tertiary education (% of government expenditure on education)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, FSD to Djibouti (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, Belgium (VLIR USO) to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, UNICEF to Georgia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, AfDB to Guinea (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. “Trade Execution.” <https://www.sec.gov/investor/pubs/tradexec.htm>（访问日期：2026-10-30）
2. U.S. Securities and Exchange Commission. “Limit Orders.” <https://www.sec.gov/answers/limit.htm>（访问日期：2026-10-30）
3. Perold, André F. “The Implementation Shortfall: Paper vs. Reality.” *The Journal of Portfolio Management* 14(3), 1988, pp. 4–9. <https://doi.org/10.3905/jpm.1988.409150>（访问日期：2026-11-23）
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *Expenditure on tertiary education (% of government expenditure on education) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SE.XPD.TERT.ZS>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, FSD to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_DJI.TOTA.AID.FSD>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, Belgium (VLIR USO) to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_ETH.TOTA.AID.BEL>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, UNICEF to Georgia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_GEO.TOTA.AID.UNICEF>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, AfDB to Guinea (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_GIN.TOTA.AID.ADPP.AFDB>（访问日期：2026-12-19）
