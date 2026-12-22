---
lang: zh-CN
title: 汇率制度与开放经济
slug: exchange-rate-regimes
summary: 汇率制度决定名义汇率由市场、规则还是官方干预确定；固定与浮动的取舍，核心是汇率稳定与货币政策独立性。
---

## 定义

**汇率制度**（exchange-rate regime）是一国货币当局对汇率确定、调整和干预的制度安排。名义汇率 E 是单位外币折合的本币数量，即以一种货币表示的另一种货币的价格[1]；实际汇率 q 调整两国物价，衡量本国商品竞争力。

## 直觉

同一商品在本国卖 100 元、外国卖 10 外币。若 E = 7.20 元/外币，外国商品折合 72 元，比本国便宜，进口有吸引力。固定汇率像钉住价格，名义稳定却常需干预；浮动汇率随供求移动，能吸收冲击，也可能大起大落。

这一节讲的是方向，后文的指数口径讲的是可算的量：直觉上“本币更值钱”或“本币不值钱”对应的是名义汇率 E 的移动[1]，而实际汇率还要把两国价格水平一起折进来，所以下文的表按 q = E × P* ÷ P 逐项算。这样分开之后，“本币贬值”这句话在不同层上可以是三件不同的事：E 上升、q 是否上升取决于 P 与 P* 的相对变化、贸易量是否变化又取决于弹性与合同货币（这一层拆解属本文表述，本篇不给新数字，也不在这里主张任何经验结论）。读后文的表时先确认在哪一层上读。

## 正式表达

`q = E × P* / P`，其中 E 以本币单位/外币单位计（下文示例为元/外币单位），P* 为外国价格指数，P 为本国价格指数，指数无币种；q 与 E 同单位。q 上升表示本国商品相对便宜，即实际贬值；反之升值。名义汇率升值指 E 下降，贬值指 E 上升[1]。名义有效汇率是双边汇率按贸易权重的几何平均，实际有效汇率再用相对消费者物价调整，用作国际竞争力指标[3]。

制度谱系：

- **浮动。** 市场决定，央行可干预但不承诺固定水平；货币政策较独立，汇率波动较大[2]。
- **软钉住。** 市场为主，央行干预以防大幅波动；货币政策受约束[2]。
- **硬钉住。** 法定固定平价或货币局；利率被迫跟随锚货币，独立货币政策基本消失[2]。共同货币是另一类安排，经济效果类似硬钉住，但属于货币主权合并[2]。按 IMF 的十类口径，硬钉住包括“无独立法定货币”与货币局：前者指使用他国货币作为唯一法定货币或参加共同货币区，后者指以立法承诺按固定汇率兑换锚货币并限制发行[4]。

## 适用条件

1. **三元取舍。** 固定汇率、资本自由流动与独立货币政策不能同时实现；硬钉住下货币政策服从汇率[2]。
2. **储备与信誉。** 捍卫平价需要储备、管制或紧缩；预期可能引发投机攻击。
3. **名义与实际。** 名义贬值未必带来实际贬值；进口涨价可能推高通胀。
4. **浮动不等于零干预。** 央行仍可能平滑波动和管理储备。
5. **数据口径。** 官方、市场与平行汇率，期间平均与期末，双边与有效汇率不可混用。

边界说明：q = E × P*/P 的定义式、"三元取舍"中的资本流动项、J 曲线与需求弹性的关系、投机攻击的机制，以及平行汇率的口径，均不在本篇登记来源的 supports 之内；本文把它们作为教科书通识与模型假设给出，属方法学表述，不是登记来源的引证结论。

## 例子与计算

设 E = 7.20 元/外币、P = 100、P* = 100（P、P* 为价格指数，示例期初均为 100，无币种），则 `q = 7.20 × 100 / 100 = 7.20` 元/外币。若本国物价上涨 5%，P = 105、E 不变，`q = 7.20 × 100 / 105 ≈ 6.857` 元/外币（表中记作 6.86），q 下降 `1 - 100 / 105 ≈ 4.8%`，即实际升值。要恢复 q = 7.20 元/外币，E 需升至 7.56 元/外币，即名义贬值 `(7.56 - 7.20) / 7.20 = 5%`。硬钉住 7.20 元/外币时，当局不能调整 E，竞争力只能靠成本下降。以上为假设。

| 情形 | E（元/外币） | P（指数） | P*（指数） | q（元/外币） |
| --- | ---: | ---: | ---: | ---: |
| 初始 | 7.20 | 100 | 100 | 7.20 |
| 本国物价 +5% | 7.20 | 105 | 100 | 6.86 |
| 本币贬值 5% | 7.56 | 105 | 100 | 7.20 |

## 延伸判读

汇率制度选择不是“固定好还是浮动好”，而是“冲击从哪里来、 reserves 和资本管制能否承受”。固定汇率降低贸易计价不确定性，却把货币政策绑在锚货币上；浮动汇率保留货币政策空间，却让企业和家庭承担汇率风险。实际汇率还受通胀、生产率和贸易条件影响；名义汇率稳定不代表竞争力稳定。判断制度，要看冲击类型、外汇储备、外债币种和金融体系韧性。


## 图表

<figure>
  <svg role="img" aria-labelledby="fig-regime-title fig-regime-desc" viewBox="0 0 460 190" width="100%">
    <title id="fig-regime-title">汇率制度谱系</title>
    <desc id="fig-regime-desc">从左到右为浮动、软钉住、硬钉住；左侧更灵活、货币政策更独立，右侧更稳定、货币政策受约束。</desc>
    <defs>
      <marker id="regime-arrow" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
        <path d="M0,0 L6,3 L0,6 Z" fill="var(--muted)"></path>
      </marker>
    </defs>
    <g fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="80" y="28">汇率更灵活</text>
      <text x="80" y="43">货币政策更独立</text>
      <text x="380" y="28">汇率更稳定</text>
      <text x="380" y="43">货币政策受约束</text>
    </g>
    <g fill="var(--surface)" stroke="var(--border)" stroke-width="1.2">
      <rect x="20" y="66" width="120" height="66" rx="6"></rect>
      <rect x="170" y="66" width="120" height="66" rx="6"></rect>
      <rect x="320" y="66" width="120" height="66" rx="6"></rect>
    </g>
    <g fill="none" stroke="var(--muted)" stroke-width="1.6" marker-end="url(#regime-arrow)">
      <line x1="142" y1="99" x2="166" y2="99"></line>
      <line x1="292" y1="99" x2="316" y2="99"></line>
    </g>
    <g fill="var(--text)" font-size="13" font-family="inherit" text-anchor="middle">
      <text x="80" y="92" font-weight="600">浮动</text>
      <text x="80" y="114" fill="var(--muted)" font-size="11">市场决定</text>
      <text x="230" y="92" font-weight="600">软钉住</text>
      <text x="230" y="114" fill="var(--muted)" font-size="11">央行干预</text>
      <text x="380" y="92" font-weight="600">硬钉住</text>
      <text x="380" y="114" fill="var(--muted)" font-size="11">固定平价</text>
      <text x="230" y="166" fill="var(--muted)" font-size="11">教学示意，不对应官方分类</text>
    </g>
  </svg>
  <figcaption>图 1：从左到右，汇率稳定性上升，货币政策独立性下降。图为教学示意，不对应官方分类。</figcaption>
</figure>



## 常见误解

**固定汇率总是更好。** 名义稳定可能牺牲货币政策，实际汇率也可能失调。

**浮动汇率完全不用干预。** 多数央行仍会干预。

**贬值一定改善贸易收支。** 还看 J 曲线、进口含量与需求弹性。

**名义汇率等于实际汇率。** 物价差异会抵消名义变化。

## 决策单：先认制度，再算实际汇率

这张单子先不写结论，先确认三个事实：名义汇率由谁定、资本流动受什么限制、物价与工资由谁调整。硬钉住下 E 不是政策变量，软钉住下 E 可以小幅调整，浮动下 E 是主要吸收渠道；三种制度对应三套不同的证据。

接着算实际汇率 q=E×P*/P。以 E=7.20、P=P*=100 为起点，q=7.20；本国物价涨 5%、E 不变，q≈6.86，实际升值约 4.8%。若出口商只把一半成本传进报价，q 只降到约 7.02，冲击减半。把这三个数写在同一行，后面所有判断都用同一口径。

然后看调整由谁承担。硬钉住不能动 E，只能压工资、提高生产率或靠财政转移；浮动可以让 E 部分吸收物价差，但会带来进口价格和美元债务重估。读新闻时先问：变化发生在 E、P，还是 P*？三者混在一起，会把会计换算当成竞争力变化。

最后写反证：若通胀差持续、E 不动、q 连续下移，同时储备下降或远期点扩大，固定安排的压力在累积；若工资和生产率同步调整、q 回到起点，原判断需要改写。残余风险是贸易品与不可贸易品的相对价格，单看 q 仍看不到。

数据核对至少要看三组：即期与远期汇率、外汇储备、进出口价格。即期不动而远期点扩大，说明市场已经在给未来的调整定价；储备下降而 q 仍高，说明干预在消耗缓冲。把这三组放在同一张表，才能区分“暂时稳定”和“压力累积”。

如果只看名义汇率，容易把通胀差当成出口竞争力下降；如果只看 q，又容易把贸易品价格变化当成汇率变化。复核时分别记录 E、P、P* 的来源和基期，再写一句“哪个变量变了”，避免把会计恒等式当成因果。

复核时把“名义汇率稳定”和“实际汇率稳定”分开写。若 E 不变而 q 连续下移，稳定只是表象；若 E 小幅下调、q 回到起点，调整已经发生但被名义数字掩盖。两种“稳定”对应的政策空间完全不同。

## 边界算例：名义汇率不变，实际汇率仍会升值

初始 E=7.20 元/外币、P=P*=100，q=7.20。本国物价上涨 5%，E 不变，q=7.20×100÷105≈6.86，实际升值约 4.8%；要恢复 q=7.20，E 需升到 7.56，名义贬值 5%。若出口商的成本只传递一半，出口报价只上升 2.5%，q 只降到约 7.02，实际升值约 2.5%，同样的物价冲击对竞争力的影响减半。

反转条件是“汇率制度允许调整”：硬钉住下 E 不能动，调整只能靠工资、生产率和财政；浮动或管理浮动下，E 可以部分吸收物价差。边界在于，名义汇率稳定不等于实际汇率稳定；用名义汇率判断出口竞争力，会漏掉通胀、单位劳动成本和贸易品价格的相对变化。

以上数字均为教学假设，汇率只作算术示例。

实际汇率还要看贸易品与不可贸易品的相对价格。名义汇率调整只改变换算关系，若工资、租金和公共服务价格同步上升，内部实际汇率会抵消部分外部调整。分析竞争力时，应把单位劳动成本、生产率和通胀差一起纳入。

## 关联

- 先修：国际收支（ECO-021）。
- 相关：货币政策传导（ECO-019）、名义值与实际值（ECO-012）、比较优势与贸易（ECO-023）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">汇率制度与开放经济：机制链</title>
    <desc id="fig-batch-chain-desc">汇率制度与开放经济 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">汇率制度与开放经济：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">汇率制度决定名义汇率</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">由市场、规则还是官方…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">汇率制度决定名义汇</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">率由市场、规则还是</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">官方干预确定；固定</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与浮动的取舍，核心</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是汇率稳定与货币政…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：汇率制度（excha</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">nge-rate regime）是…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：汇率制度（exc</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hange-rate</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">regime）是一国货币</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">当局对汇率确定、调</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">整和干预的制度安排…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">设 E = 7.20</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">元/外币、P =…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">设 E = 7.20</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元/外币、P =</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">100、P* =</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">100（P、P*</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">为价格指数，示例期…</text>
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
  <figcaption>图 2：汇率制度与开放经济的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">汇率制度与开放经济：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">汇率制度与开放经济：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">三元取舍。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">固定汇率总是更好。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：汇率制度与开放经济的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">汇率制度与开放经济：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">汇率制度与开放经济：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">汇率制度决定名义汇率由市</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">场、规则还是官方干预确定…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">三元取舍。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">固定汇率总是更好。</text>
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
  <figcaption>图 4：汇率制度与开放经济的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-eco-022-title p7-eco-022-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-eco-022-title">实际汇率 q 的四个算例</title>
    <desc id="p7-eco-022-desc">E=7.20、物价上涨 5%、传导一半与恢复 q 的对比，数字为教学假设。</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">元/外币</text>
    <line x1="180.0" y1="44" x2="180.0" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">初始 q</text>
      <rect x="180.0" y="60" width="200.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="388.0" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">7.2</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">物价+5%</text>
      <rect x="180.0" y="114" width="190.6" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="378.6" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">6.86</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">传导一半</text>
      <rect x="180.0" y="168" width="195.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="383.0" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">7.02</text>
    </g>
    <g>
      <text x="18" y="238" fill="var(--text)" font-size="11.5" font-family="inherit">恢复 q</text>
      <rect x="180.0" y="222" width="210.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="238" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">7.56</text>
    </g>
    <text x="180.0" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>图 5：实际汇率 q 的四个算例。E=7.20、物价上涨 5%、传导一半与恢复 q；教学算例，不是官方统计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-022-reer-6-zh-t wbf-eco-022-reer-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-022-reer-6-zh-t">实际有效汇率指数（2010=100）：五国（1990—2021）</title>
<desc id="wbf-eco-022-reer-6-zh-d">世界银行实际有效汇率指数（2010=100），1990—2021 年五国完整年度序列，共 32 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,154.5 54.3,157.0 66.5,161.3 78.8,156.3 91.0,157.3 103.3,163.0 115.5,158.0 127.8,149.5 140.1,136.3 152.3,138.3 164.6,131.8 176.8,120.5 189.1,121.0 201.4,134.2 213.6,143.6 225.9,146.2 238.1,147.7 250.4,156.1 262.6,163.5 274.9,156.4 287.2,164.3 299.4,172.6 311.7,168.7 323.9,168.3 336.2,165.6 348.5,147.7 360.7,139.9 373.0,140.2 385.2,142.1 397.5,136.8 409.7,134.1 422.0,138.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,151.2 54.3,154.3 66.5,146.0 78.8,138.8 91.0,137.5 103.3,128.8 115.5,136.1 127.8,147.2 140.1,146.9 152.3,152.7 164.6,164.8 176.8,164.7 189.1,162.9 201.4,154.0 213.6,151.5 225.9,155.6 238.1,157.2 250.4,154.6 262.6,154.4 274.9,153.5 287.2,164.3 299.4,166.1 311.7,172.2 323.9,168.3 336.2,167.2 348.5,176.8 360.7,174.1 373.0,172.7 385.2,169.1 397.5,171.7 409.7,170.3 422.0,168.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,168.7 54.3,157.7 66.5,152.5 78.8,122.0 91.0,108.8 103.3,105.2 115.5,141.4 127.8,152.6 140.1,152.6 152.3,132.7 164.6,121.7 176.8,144.6 189.1,157.3 201.4,155.8 213.6,154.1 225.9,165.2 238.1,180.9 250.4,193.5 262.6,183.3 274.9,165.0 287.2,164.3 299.4,162.4 311.7,164.5 323.9,198.3 336.2,206.7 348.5,215.3 360.7,199.4 373.0,205.7 385.2,206.8 397.5,203.3 409.7,202.2 422.0,213.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,109.6 54.3,96.1 66.5,111.7 78.8,111.8 91.0,103.7 103.3,76.2 115.5,56.7 127.8,86.4 140.1,167.8 152.3,165.5 164.6,156.4 176.8,166.8 189.1,156.8 201.4,159.1 213.6,152.2 225.9,119.2 238.1,104.0 250.4,102.2 262.6,150.7 274.9,178.3 287.2,164.3 299.4,168.5 311.7,155.7 323.9,132.5 336.2,106.6 348.5,94.1 360.7,99.0 373.0,92.3 385.2,75.8 397.5,84.8 409.7,102.5 422.0,99.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,163.3 54.3,183.7 66.5,190.0 78.8,180.9 91.0,213.4 103.3,199.9 115.5,187.0 127.8,175.9 140.1,167.6 152.3,176.5 164.6,176.3 176.8,169.6 189.1,173.3 201.4,183.6 213.6,187.9 225.9,189.4 238.1,187.2 250.4,182.1 262.6,169.2 274.9,162.4 287.2,164.3 299.4,159.8 311.7,150.0 323.9,140.4 336.2,134.8 348.5,115.5 360.7,125.8 373.0,131.8 385.2,129.2 397.5,130.7 409.7,126.6 422.0,120.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">172.0 指数（2010=100）</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">61.8 指数（2010=100）</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2021</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">美国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">德国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">韩国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">中国</text>
</svg>
  <figcaption>图 6：实际有效汇率指数（2010=100）：五国（1990—2021）。单位：指数（2010=100）；样本：1990—2021 年5国完整年度序列，共 32 个年度观测（美国、德国、日本、韩国、中国）；数据来源：World Bank Open Data（PX.REX.REER），见来源[8]；可复算数据表：docs/data-verification/wb-eco-022-reer.csv。</figcaption>
</figure>



## 练习

1. **概念辨别：** 哪种制度最限制独立货币政策？A. 自由浮动；B. 软钉住；C. 硬钉住；D. 浮动加通胀目标。
2. **计算：** 若 E = 6.90 元/外币、P = 100、P* = 100（价格指数，示例期初为 100），P 升至 110，q 变为多少？要恢复原 q，E 应为多少？
3. **适用条件：** 锚货币加息时，硬钉住经济体为何可能陷入衰退？
4. 用本文的框架说明「汇率制度」与「固定汇率」之间的因果链，并给出一个可观察指标。
5. 结合《汇率制度与开放经济》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **图表解读。** 观察图 1“汇率制度谱系”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
7. **概念迁移。** 把《汇率制度与开放经济》中“汇率制度”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
8. **来源复核（高阶）。** 在《汇率制度与开放经济》中，核心来源[1]《Principles of Economics 3e, 29.1 How the Foreign Exchange Market Works》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修：国际收支（ECO-021）。请结合《汇率制度与开放经济》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《汇率制度与开放经济》的核心概念，并写出一个前提条件或适用边界。
11. **条件判断。** 《汇率制度与开放经济》「适用条件」第 1 条是：三元取舍。 固定汇率、资本自由流动与独立货币政策不能同时实现；硬钉住下货币政策服从汇率[2]。 请说明它为什么必要，并举出一个不满足它时的反例或后果。

<details>
<summary>参考答案</summary>

**1.** C。硬钉住要求利率跟随锚货币，独立货币政策基本消失。

**2.** `q = 6.90 × 100 / 110 ≈ 6.27` 元/外币；`E = 6.90 × 110 / 100 = 7.59` 元/外币（此时 `q = 7.59 × 100 / 110 = 6.90`，回到原值）。

**3.** 为维持平价须跟随加息，内需收缩且不能独立宽松；若市场怀疑平价，储备流失会加剧压力。

**8.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 29.1 How the Foreign Exchange Market Works》（https://openstax.org/books/principles-economics-3e/pages/29-1-how-the-foreign-exchange-market-works，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修：国际收支（ECO-021）。结合本文的核心内容：汇率制度（exchange-rate regime）是一国货币当局对汇率确定、调整和干预的制度安排。 作答时还应写出边界或反例：三元取舍。 固定汇率、资本自由流动与独立货币政策不能同时实现；硬钉住下货币政策服从汇率[2]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：汇率制度（exchange-rate regime）是一国货币当局对汇率确定、调整和干预的制度安排。 边界或前提：三元取舍。 固定汇率、资本自由流动与独立货币政策不能同时实现；硬钉住下货币政策服从汇率[2]。

**11.** 参考答案：三元取舍。 固定汇率、资本自由流动与独立货币政策不能同时实现；硬钉住下货币政策服从汇率[2]。 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-022-01"></div>

<div data-photo="PH-ECO-022-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 外汇市场是用一种货币购买另一种货币的市场；汇率是以另一种货币单位表示的一种货币价格；升值指一单位本币可换更多外币，贬值指换更少。 |
| [2] OpenStax | 浮动汇率由市场决定；软钉住允许市场决定但央行干预以防止大幅波动；硬钉住固定汇率；共同货币合并货币主权；硬钉住下国内货币政策只服务于维持汇率。 |
| [3] Bank for International Settlements | 名义有效汇率是双边汇率按贸易权重的几何平均；实际有效汇率再用相对消费者价格调整，用作国际竞争力指标。 |
| [4] International Monetary Fund | IMF 2009 年修订分类把汇率安排分为硬钉住、软钉住、浮动与其余管理四组十类；硬钉住包括“无独立法定货币”和货币局，前者指另一国货币作为唯一法定货币（可发行辅币）或参加共同货币区，后者指以立法承诺按固定汇率兑换锚货币并限制发行。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Claims on other sectors of the domestic economy (% of GDP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Real effective exchange rate index (2010 = 100)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, Open Society Foundations to Tajikistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, Open Society Foundations to Tajikistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Fixed telephone subscriptions”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Fixed broadband subscriptions”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

正文中的 [1][2][3] 对应以下来源。

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "29.1 How the Foreign Exchange Market Works." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/29-1-how-the-foreign-exchange-market-works>（访问日期：2026-10-30）
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "29.4 Exchange Rate Policies." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/29-4-exchange-rate-policies>（访问日期：2026-10-30）
3. Bank for International Settlements. "Effective exchange rates." <https://data.bis.org/topics/EER>（访问日期：2026-10-30）
4. Habermeier, Karl, Annamaria Kokenyne, Romain Veyrune, and Harald Anderson. "Revised System for the Classification of Exchange Rate Arrangements." IMF Working Paper 09/211, 2009. <https://www.imf.org/external/pubs/ft/wp/2009/wp09211.pdf>（访问日期：2026-11-21）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Claims on other sectors of the domestic economy (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FS.AST.DOMO.GD.ZS>（访问日期：2026-12-19）
8. World Bank. *Real effective exchange rate index (2010 = 100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/PX.REX.REER>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, Open Society Foundations to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_TJK.TOTA.AID.OPENS>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, Open Society Foundations to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_TJK.BAS.AID.OPENS>（访问日期：2026-12-19）
11. World Bank. *Fixed telephone subscriptions — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IT.MLT.MAIN>（访问日期：2026-12-19）
12. World Bank. *Fixed broadband subscriptions — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IT.NET.BBND>（访问日期：2026-12-19）
