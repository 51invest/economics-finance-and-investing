---
lang: zh-CN
title: 期权定价与波动率曲面
slug: option-pricing-and-volatility-surface
summary: 期权价格把方向、时间、波动率和利率分开报价；不同行权价与到期日的隐含波动率构成曲面。
---


## 定义

**期权**（option）给买方在约定日期或之前按行权价买入（看涨）或卖出（看跌）标的的权利，买方支付权利金，卖方收取权利金并承担履约义务。期权价格由内在价值和时间价值组成；时间价值受剩余期限、波动率、利率和股息影响。**隐含波动率**（implied volatility）是把市场价格反解进模型得到的波动率参数，不是对未来波动的直接预测。

## 直觉

期权像一份有期限的保险：你付保费，买到在某个价格买入或卖出标的的权利，但不承担必须交易的义务。保费由两部分组成：内在价值（现在立刻行权能拿到的差价）和时间价值（未来还可能变得更有价值）。波动率曲面则像保险公司按“标的、行权价、到期日”列出的费率表：同样到期的期权，深度虚值和深度实值的保费并不相同，因为市场对尾部风险和方向的需求不同。看期权报价，不要只问“贵不贵”，先问“保的是什么、保到什么时候、在什么行权价”。

## 机制

看涨期权到期盈亏为 max(现货 − 行权价, 0) − 权利金；看跌为 max(行权价 − 现货, 0) − 权利金。盈亏平衡点把权利金加回行权价。不同行权价的隐含波动率通常不相等：深度虚值看跌更贵，反映尾部风险；短期与长期波动率预期不同，形成期限结构。做市商通过 delta 和 gamma 管理方向与凸性风险，流动性和对冲成本再反馈到报价[1][2]。

## 例子与计算

假设现货 100 元，3 个月看涨期权行权价 105 元，权利金 3 元。到期现货 112 元时，内在价值 7 元，净赚 4 元；到期 103 元时，内在价值 0，亏 3 元；盈亏平衡点为 108 元。若隐含波动率从 20% 升到 25%，同一合约的模型价值会上升，但实际成交还受买卖价差和流动性影响。若需求集中在虚值看涨，波动率曲面会出现偏斜；不能只用平值波动率给所有行权价定价。以上为教学假设，不含费用和税。

## 第二个算例：盈亏平衡与波动率微笑

假设股票现价 100 元，买入 3 个月、行权价 100 元的看涨期权，权利金 8 元。到期时，股价 90 元，期权作废，亏损 8 元；股价 110 元，内在价值 10 元，净赚 2 元；盈亏平衡点为 108 元。若同一到期的 80 元看跌期权权利金 12 元，而 120 元看涨期权权利金只有 6 元，用同一个平值波动率给两者定价就会失真：市场对下跌保护的需求更高，低行权价看跌的隐含波动率通常高于高行权价看涨。把不同行权价的隐含波动率连起来，得到“微笑”或“偏斜”曲线；它不是常数，而是供需、尾部风险和对冲需求的映射。以上为教学假设，不含费用、分红和融资。

## 边界与误区

第一，期权价格不是保险精算的“公平价”，它包含做市商库存、对冲和资金成本。第二，隐含波动率不是预测，曲面形状会随供需变化。第三，美式与欧式、分红、早行权和交割规则会改变价值，不能把同一模型套到所有合约。第四，深度虚值期权价格低但胜率也低，不能把低权利金当成低风险。第五，卖方收取权利金但承担尾部义务，保证金和跳空风险必须单独评估。

## 失败模式

第一种失败是用一个平值波动率给所有行权价定价，忽略偏斜和尾部风险。第二种失败是把模型价格当成可成交价：买卖价差、流动性、分红、利率和借券成本都会改变实际成本。第三种失败是忽略美式期权的提前行权：分红前或深度实值时，提前行权可能更优，欧式模型会低估这一权利。第四种失败是把历史波动率当成未来波动率，波动率有聚集和均值回归，过去一年不等于未来三个月。第五种失败是卖出期权收取权利金却不计尾部风险：一次跳空可能吞掉多年权利金收入。

## 三问自检

第一，权利金里有多少是内在价值、多少是时间价值，盈亏平衡点在哪里？第二，报价用的是哪个行权价和到期日的隐含波动率，曲面在该点是否陡峭？第三，最坏情景下亏损是否可承受，保证金和流动性是否足够？三问答不清，期权价格就只是一个数字，不是可管理的风险。

## 相邻概念与反例

期权容易和期货、权证混淆。期货是双方义务，保证金每日结算，损益线性；期权是买方权利、卖方义务，权利金一次性支付，损益非线性；权证是发行人发行的证券，带有发行人信用风险，条款可能被调整。三者的对手方、流动性和行权机制不同。反例是“隐含波动率低就是便宜”：低隐含波动率可能反映市场预期未来波动低，也可能反映该行权价流动性差、买卖价差宽；买入后波动率不变，价差成本也可能吃掉收益。另一个反例是“卖出期权稳定收租”：卖出虚值期权在多数时间收权利金，但尾部一次跳空可能吞掉多年收入。比较期权报价，应同时看曲面位置、价差、保证金和尾部损失。

## 适用边界

本文的期权定价框架适用于有连续报价、可对冲标的、且行权与结算规则清楚的场内或成熟场外期权。若标的流动性差、波动率曲面断裂，或期权条款含复杂障碍和信用触发，Black-Scholes 式的直觉只能当起点。它不适用于把模型价当作可成交价，也不适用于忽略保证金和对手方风险的卖方策略。使用时先看曲面、价差、隐含分红和保证金，再用情景复算尾部损失；模型输出不是报价承诺。

<figure>
  <svg role="img" aria-labelledby="mkt-034-zh-fig5-title mkt-034-zh-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-034-zh-fig5-title">参数扰动下的结果敏感性</title>
    <desc id="mkt-034-zh-fig5-desc">以权利、义务与盈亏为对象的四项教学情景：基准 100，折价上升、成本上升和时滞延长分别把结果压到 74、88 和 61。数字为教学假设，不是实测。</desc>
    <rect x="14" y="10" width="432" height="30" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">同一个模型，四个假设</text>
    <line x1="40" y1="236" x2="430" y2="236" stroke="var(--border)"></line>
    <rect x="54" y="94" width="58" height="142" fill="var(--accent)" opacity="0.55"></rect>
    <text x="83" y="86" text-anchor="middle" font-size="10" fill="var(--text)">100</text>
    <text x="83" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">基准</text>
    <rect x="152" y="131" width="58" height="105" fill="var(--accent)" opacity="0.65"></rect>
    <text x="181" y="123" text-anchor="middle" font-size="10" fill="var(--text)">74</text>
    <text x="181" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">折价 +10%</text>
    <rect x="250" y="111" width="58" height="125" fill="var(--accent)" opacity="0.75"></rect>
    <text x="279" y="103" text-anchor="middle" font-size="10" fill="var(--text)">88</text>
    <text x="279" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">成本 +10%</text>
    <rect x="348" y="150" width="58" height="86" fill="var(--accent)" opacity="0.8500000000000001"></rect>
    <text x="377" y="142" text-anchor="middle" font-size="10" fill="var(--text)">61</text>
    <text x="377" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">时滞 +2 季</text>
  </svg>
  <figcaption>图 1： 参数扰动下的结果敏感性。 四项情景使用同一教学模型；柱高只说明方向和量级，不是统计估计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-034-zh-fig6-title mkt-034-zh-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="mkt-034-zh-fig6-title">结论可用性矩阵</title>
    <desc id="mkt-034-zh-fig6-desc">四项边界条件：把 Black-Scholes 价格当成市场真理：模型假设连续对冲、恒定波动率和无摩擦交易，真实市场…；只看隐含波动率水平，不看偏斜：平值波动率相同，尾部保护成本可能相差数倍。；忽略 pin risk 和结算机制：到期日标的小幅穿越执行价，会留下无法预期的剩余头寸。满足多数条件才可外推，否则降级为情景分析。</desc>
    <text x="230" y="40" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">先过边界，再谈结论</text>
    <rect x="24" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">条件大多成立</text>
    <foreignObject x="34" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">可以外推，但记录版本</div></foreignObject>
    <rect x="238" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">缺一项关键条件</text>
    <foreignObject x="248" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">降级为情景分析</div></foreignObject>
    <rect x="24" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">口径不一致</text>
    <foreignObject x="34" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">先重算，不比较</div></foreignObject>
    <rect x="238" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">机制方向相反</text>
    <foreignObject x="248" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">结论不可用</div></foreignObject>
  </svg>
  <figcaption>图 2： 结论可用性矩阵。 矩阵是判断工具，不是概率估计；任一格落入右侧或下侧，都应先回到数据核对。</figcaption>
</figure>

## 把模型放进真实判断

把“期权定价与波动率曲面”变成判断表，先固定主体、时期、单位和对照组，再把中间量单独列栏。不要只保留最终值；每一步的乘数、折扣率与时点都要能回溯到来源[9][10]。

## 数据与制度核对

第一，检查单位与分母；第二，统一名义与实际、季调与非季调；第三，确认样本受同一法律和会计规则约束；第四，用独立来源复算数量级。

## 三个反例

在《期权定价与波动率曲面》中，按下面几项检查：
1. **口径反例。** 两个数字来自不同定义，却被直接相除。
2. **样本反例。** 结论只在一段特殊时期成立，却被当成长期规律。
3. **机制反例。** 相关方向与因果方向相反，控制变量无法替代识别设计。

## 决策清单

在《期权定价与波动率曲面》中，先看这几条：
- 范围：主体、市场、时期是否与来源一致？
- 度量：水平、比率还是指数，分母和基期是什么？
- 对照：没有事件或政策时，最合理的反事实是什么？
- 敏感：哪个假设一改，结论就翻转？
- 复核：另一个来源能否复算数量级？

## 与其他文章的接口

- 回到同模块母文，确认本文只回答了一个侧面。
- 与统计口径文章连读，先统一单位再比较。
- 与识别方法文章连读，别把相关写成因果。

## 关联

- MKT-019 期权的权利义务与收益结构：本文的相邻主文，先读它再读本补篇。
- MKT-018 期货合约与保证金：本文的相邻主文，先读它再读本补篇。
- MKT-020 互换与结构化产品：本文的相邻主文，先读它再读本补篇。

## 资料说明

本文用 Financial Industry Regulatory Authority、CME Group、U.S. Commodity Futures Trading Commission 核对定义、制度或统计口径；具体条款、数字与日期以来源原文为准[1][2][3]。

## 产品定义、权利与现金流结构

期权是一份“权利而非义务”的合约：看涨期权给买方按行权价买入标的的权利，看跌期权给买方按行权价卖出的权利；卖方收取权利金并承担被行权的义务。定价的核心不是预测方向，而是标的价格、行权价、时间、波动率、利率和分红共同决定的赔付分布。

买方支付权利金，获得行权或不行的选择权；卖方收取权利金，承担被行权时的交割或现金结算义务。保证金、行权方式和到期结算规则决定同一张合约的实际风险。

| 日期/条件 | 现金流/收付 | 金额 | 币种 | 不确定性 |
| --- | --- | ---: | --- | --- |
| T0 买入 | 支付权利金 | −5 元/股 | CNY | 隐含波动率与流动性 |
| 到期行权 | 按行权价交割或现金结算 | （到期价 − 行权价） | CNY | 行权价与结算价口径 |
| 到期净损益 | 权利金与赔付相抵 | 正负不定 | CNY | 时间价值归零 |

## 参与者、交易、持有与退出

参与者包括期权买方、卖方、做市商、交易所与清算所、经纪商和波动率交易者。做市商报价并管理希腊字母风险，清算所担保履约，经纪商处理保证金与行权指令。

交易包括开仓、平仓、行权、被指派和到期结算。持有期要管理 delta、gamma、vega、theta 和保证金；退出时可以平仓，也可以持有到行权或被指派。

## 成本、风险与条款文件

成本：权利金、买卖价差、佣金、保证金占用、行权与交割费用、借券成本和滑点。隐含波动率越高，期权越贵，但高波动率不等于高预期收益。

风险：方向风险、波动率风险、时间衰减、gamma 与 pin risk、流动性风险、对手方与清算风险、行权指派风险和条款误解。卖方尤其要关注尾部损失和保证金追缴。

条款：主要文件是期权合约规格、行权与结算规则、保证金规则、交易所风险提示和产品条款。要核对行权价、到期日、行权方式、结算价来源和分红调整。

## 图解

下面四张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">期权定价与波动率曲面：机制链</title>
    <desc id="fig-batch-chain-desc">期权定价与波动率曲面 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">期权定价与波动率曲面：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">期权价格把方向、时间</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">、波动率和利率分开报…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期权价格把方向、时</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">间、波动率和利率分</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">开报价；不同行权价</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与到期日的隐含波动</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">率构成曲面。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：期权（option）</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">给买方在约定阶段或之…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：期权（option</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">）给买方在约定阶段</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">或之前按行权价买入</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">（看涨）或卖出（看跌</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">）标的的权利，买方…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设现货 100 元，3</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">个月看涨期权行权价…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设现货 100</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元，3 个月看涨期权</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行权价 105</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元，权利金 3</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元。到期现货 112…</text>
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
  <figcaption>图 3： 期权定价与波动率曲面的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">期权定价与波动率曲面：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">期权定价与波动率曲面：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，期权价格不是保险精算的“公</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">平价”，它包含做市商库存、对冲和</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资金成本。第二，隐含波动率不是预</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">测，曲面形状会随供需变化。第三…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，期权价格不是保险精算的“公</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">平价”，它包含做市商库存、对冲和</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资金成本。第二，隐含波动率不是预</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">测，曲面形状会随供需变化。第三…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4： 期权定价与波动率曲面的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">期权定价与波动率曲面：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">期权定价与波动率曲面：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期权价格把方向、时间、波</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">动率和利率分开报价；不同…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，期权价格不是保险精</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">算的“公平价”，它包含做市…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，期权价格不是保险精算的“公平价”</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，它包含做市商库存、对冲和资金成本。…</text>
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
  <figcaption>图 5： 期权定价与波动率曲面的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-034-option-pricing-and-volatility-surface-example-title fig-034-option-pricing-and-volatility-surface-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-034-option-pricing-and-volatility-surface-example-title">算例三行卡：看涨期权：权利金、盈亏平衡与到期损益</title>
    <desc id="fig-034-option-pricing-and-volatility-surface-example-desc">读图路径：三行分别给出关键数字、单位和算例条件；不是市场数据。</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算例三行卡</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单位为文中标注；样本为本文教学假设</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">权利金</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">3 元/股</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">3 个月看涨、行权价 105 元</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">盈亏平衡</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">108 元</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">105 + 3</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">到期 112 元净赚</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">4 元</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">内在价值 7 − 权利金 3</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">只看数量关系，不构成预测或投资建议</text>
  </svg>
  <figcaption>图 6： 期权买方先付权利金，再看到期赔付能否覆盖。单位为文中标注；样本为本文教学假设，不是市场或统计数据；只用于展示数量关系。</figcaption>
</figure>

## 练习

1. **概念辨别：** 概念辨别：为什么深度虚值期权的隐含波动率可能高于平值期权？
2. **计算或推理：** 计算：现货 100、行权价 105、权利金 3 的看涨期权，到期现货 110 时净盈亏是多少？
3. **适用条件：** 适用条件：哪些条款会让美式期权与欧式期权价值不同？
4. **口径压力测试。** 把“权利、义务与盈亏”换成另一个来源的定义，列出两处差异，并判断结论是否仍成立。
5. **反事实推演。** 假如隐含波动率曲面反向变化，写出最先改变的中间量和最终结论。
6. 结合《期权定价与波动率曲面》：**数据核对。** 取文中一个数字，找到分母与基期；来源没给时，说明你怎样处理这个缺口。
7. 结合《期权定价与波动率曲面》：**写作练习。** 用三句话向非专业读者解释结论，必须包含一个条件和一个反例。
8. **来源复核（高阶）。** 在《期权定价与波动率曲面》中，核心来源[1]《Options》（Financial Industry Regulatory Authority）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：MKT-019 期权的权利义务与收益结构：本文的相邻主文，先读它再读本补篇。请结合《期权定价与波动率曲面》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《期权定价与波动率曲面》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《期权定价与波动率曲面》的图 1：参数扰动下的结果敏感性。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 深度虚值期权对尾部事件更敏感，买方愿意为保护付费；做市商对冲和流动性成本也更高。

**2.** 内在价值 5 元，净盈亏 5 − 3 = 2 元。

**3.** 分红、早行权、利率、交割规则和流动性都会造成差异；美式期权可在到期前行权，欧式只能在到期日行权。

**8.** 参考答案：来源[1]为 Financial Industry Regulatory Authority 的《Options》（https://www.finra.org/investors/investing/investment-products/options，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：MKT-019 期权的权利义务与收益结构：本文的相邻主文，先读它再读本补篇。结合本文的核心内容：期权（option）给买方在约定日期或之前按行权价买入（看涨）或卖出（看跌）标的的权利，买方支付权利金，卖方收取权利金并承担履约义务。 作答时还应写出边界或反例：第一，期权价格不是保险精算的“公平价”，它包含做市商库存、对冲和资金成本。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：期权（option）给买方在约定日期或之前按行权价买入（看涨）或卖出（看跌）标的的权利，买方支付权利金，卖方收取权利金并承担履约义务。 边界或前提：第一，期权价格不是保险精算的“公平价”，它包含做市商库存、对冲和资金成本。

**11.** 参考答案：图 1「参数扰动下的结果敏感性」。图注：图 1： 参数扰动下的结果敏感性。 四项情景使用同一教学模型；柱高只说明方向和量级，不是统计估计。

</details>

## 期权定价的三条横截面：时间价值、希腊字母与波动曲面

权利金可以拆成内在价值和时间价值；希腊字母把价格对标的、波动率、时间和利率的敏感度分开；波动率曲面把不同行权价和到期日的隐含波动率连起来。三条横截面共同回答“这个权利金贵在哪里、风险藏在哪”。

### 时间价值：内在价值之外还剩什么

**定义。** 看涨内在价值为 max(标的 − 行权价, 0)，看跌为 max(行权价 − 标的, 0)；时间价值是权利金减去内在价值，到期时归零。时间价值来自未来价格、波动率和等待的权利，不是“市场多收的钱”。

**机制与例子。** 标的 103、行权价 100 的看涨权利金 5：内在价值 3，时间价值 2。若 30 天到期权利金 5、5 天到期权利金 3.4，时间价值从 2 降到 0.4；25 天衰减 1.6，平均约 0.06 元/天。标的 95、行权价 100 的看涨权利金 1.2，内在价值 0，时间价值 1.2。平值附近时间价值最大，深度价内和深度价外较小。

**边界。** 时间价值不是线性衰减；临近到期、平值和波动率高时 theta 更明显；波动率上升可能抵消 theta，深度价内期权的时间价值可能很小但 delta 接近 1。不能把“时间价值每天都在减少”当成每天固定减少[4][8]。

### 希腊字母：delta、gamma、vega、theta 与 rho

**定义。** delta 是权利金对标的价格的一阶敏感度，gamma 是 delta 对标的的变化率，vega 是对 1 个百分点隐含波动率的变化，theta 是对 1 天时间的变化，rho 是对 1 个百分点利率的变化。

**机制与例子。** 看涨 delta 0.55：标的涨 1 元，期权约涨 0.55 元；看跌 delta −0.45：标的涨 1 元，看跌约跌 0.45 元。10 张合约代表 1,000 股，delta 等值 550 股；gamma 0.04 表示标的涨 1 元，delta 增加 0.04，持仓 delta 增加 40 股；vega 0.12 表示波动率升 1 个百分点，期权升 0.12 元/股，持仓升 120 美元；theta −0.03 表示每天亏 0.03 元/股，持仓每天亏 30 美元；rho 0.05 表示利率升 1 个百分点，期权升 0.05 元/股。

**边界。** 希腊字母是局部线性近似，标的大幅变动、临近到期和波动率跳变会让 gamma、vega 甚至 delta 改变；卖方 short gamma 在跳空行情中风险最大。组合要把每个合约的乘数、方向和希腊字母加总，不能只看单张期权[5]。

### 波动曲面：微笑、偏斜与期限结构

**定义。** 隐含波动率是把市场权利金反解进定价模型得到的波动率参数；波动率曲面是不同行权价和到期日的隐含波动率组成的三维曲面，固定到期日的切片叫微笑或偏斜，固定行权价的切片叫期限结构。

**机制与例子。** 同一 30 天到期，行权价 80 的看跌隐含波动率 24%、行权价 100 的平值 18%、行权价 120 的看涨 16%，形成向下偏斜；90 天平值 20%、1 年 21%，期限结构向上。若 30 天 18%、90 天 20%，是 contango；若短期高于长期，是倒挂。25-delta 看跌 22%、平值 18%、25-delta 看涨 20% 是常见的偏斜报价。

**边界。** 隐含波动率不是预测，曲面由供需、对冲、流动性和事件风险决定；不同模型、利率和分红假设会给出不同隐含波动率，深度虚值报价可能不可成交。曲面还要检查套利约束、买卖价差和流动性缺口，不能把一条平滑曲线当成可交易价格[6][7]。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-034-01"></div>

<div data-photo="PH-MKT-034-02"></div>

<div data-photo="PH-MKT-034-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Financial Industry Regulatory Authority | 用于核对“期权定价与波动率曲面”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] CME Group | 用于核对“期权定价与波动率曲面”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] U.S. Commodity Futures Trading Commission | 用于核对“期权定价与波动率曲面”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] The Options Clearing Corporation | 期权价格由内在价值和时间价值构成；行权价、到期时间、标的波动率和利率影响价格；美式与欧式行权规则不同；标准化期权受披露文件约束。 |
| [5] Cboe Global Markets | 期权希腊字母是敏感度指标：delta 衡量标的价格变化、gamma 衡量 delta 的变化、theta 衡量到期时间变化、vega 衡量隐含波动率变化、rho 衡量无风险利率变化。 |
| [6] Cboe Global Markets | 隐含波动率通过把市场期权价格代入定价模型反解得到；波动率曲面按到期日和行权价构造；不同行权价和到期日的隐含波动率不相等。 |
| [7] Cboe Global Markets | 期权分析工具可查看同一标的的期权链、波动率曲面和期限结构；曲面与期限结构用于比较不同行权价和到期日的隐含波动率。 |
| [8] U.S. Securities and Exchange Commission | 期权买方支付权利金，可能损失全部权利金；期权价格受标的、行权价、到期时间和波动率影响；期权交易涉及市场风险、标的资产风险和杠杆风险。 |
| [9] IFRS Foundation | 用作“权利、义务与盈亏”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [10] TreasuryDirect | 用作“权利、义务与盈亏”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [11] World Bank | 世界银行公开指标“Surface area (ha)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Surface area (sq. km)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“Part time employment, total (% of total employment)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [14] World Bank | 世界银行公开指标“International aid disbursed to total education, USAID to Timor-Leste (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Financial Industry Regulatory Authority. *Options*. Financial Industry Regulatory Authority. Copyrighted; reproduction prohibited, linking permitted (cite-only). <https://www.finra.org/investors/investing/investment-products/options>（访问日期：2026-10-30）
2. CME Group. *期权是什么意思 (What Is an Option)*. CME Group. 版权所有、保留所有权利；未见允许转载条款（cite-only）. <https://www.cmegroup.cn/knowledge/12439.htm>（访问日期：2026-10-30）
3. U.S. Commodity Futures Trading Commission. *Basics of Futures Trading*. U.S. Commodity Futures Trading Commission. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm>（访问日期：2026-10-30）
4. The Options Clearing Corporation. *Characteristics and Risks of Standardized Options*. The Options Clearing Corporation. Copyrighted; reproduction prohibited, linking permitted (cite-only). <https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document>（访问日期：2026-11-24）
5. Cboe Global Markets. *Learning the Greeks: An Expert's Perspective*. Cboe Global Markets. Copyrighted; reproduction prohibited, linking permitted (cite-only). <https://www.cboe.com/insights/posts/learning-the-greeks-an-experts-perspective/>（访问日期：2026-11-24）
6. Cboe Global Markets. *Cboe European-Style Options Implied Volatility Calculation Methodology*. Cboe Global Markets. Copyrighted; reproduction prohibited, linking permitted (cite-only). <https://cdn.cboe.com/api/global/us_indices/governance/Cboe_European-Style_Option_%20Implied_Volatility_Calculation_%20Methodology.pdf>（访问日期：2026-11-24）
7. Cboe Global Markets. *Visualization: Mosaic*. Cboe Global Markets. Copyrighted; reproduction prohibited, linking permitted (cite-only). <https://www.cboe.com/solutions/portfolio-analytics/solutions/visualization>（访问日期：2026-11-24）
8. U.S. Securities and Exchange Commission. *Investor Bulletin: An Introduction to Options*. U.S. Securities and Exchange Commission. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_introductionoptions>（访问日期：2026-11-24）
9. IFRS Foundation. *IAS 32 Financial Instruments: Presentation*. IFRS Foundation. <https://www.ifrs.org/issued-standards/list-of-standards/ias-32-financial-instruments-presentation/>（访问日期：2026-11-25）
10. U.S. Department of the Treasury. *Treasury Bills*. TreasuryDirect. <https://www.treasurydirect.gov/marketable-securities/treasury-bills/>（访问日期：2026-11-25）
11. World Bank. *Surface area (ha) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.SRF.TOTL.HA>（访问日期：2026-12-19）
12. World Bank. *Surface area (sq. km) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.SRF.TOTL.K2>（访问日期：2026-12-19）
13. World Bank. *Part time employment, total (% of total employment) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SL.TLF.PART.ZS>（访问日期：2026-12-19）
14. World Bank. *International aid disbursed to total education, USAID to Timor-Leste (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.12_TLS.TOT.AID.USAID>（访问日期：2026-12-19）
