---
lang: zh-CN
title: 信息不对称、信号与机制设计
slug: information-asymmetry-signaling-and-mechanism-design
summary: 当一方知道得更多，价格和合同会扭曲；信号、筛选和激励机制试图用可验证的成本把信息显出来。
---


## 定义

本文讨论的对象英文常写作（information asymmetry）。

**信息不对称**是交易一方比另一方掌握更多相关信息。**逆向选择**发生在交易前：高风险者更愿意购买保险或出售劣质资产，低风险者退出，价格被推高。**道德风险**发生在交易后：一方改变行为，因为成本由另一方承担。**信号**是高质量方主动显示信息的行动，**筛选**是信息少的一方设计合同让不同类型自我选择。**机制设计**是设计规则、支付和约束，使参与者的激励与目标一致。

## 直觉

信息不对称像买二手车：卖家知道车况，买家只知道大概。买家愿意按“平均车况”出价，好车卖家觉得价格太低退出，市场上只剩问题车，平均质量进一步下降，价格再降——这就是逆向选择。信号是“用有成本的行为证明自己”：学历、保修、抵押品和品牌都是信号，因为低质量者难以模仿。机制设计则是设计规则，让参与者有激励说真话或按约定行动，比如拍卖、保险免赔额和绩效合同。

## 机制

保险市场用免赔额、共保和健康问卷筛选风险；信贷用抵押、担保和信用记录；劳动市场用学历、试用期和推荐；二手市场用保修、检测和声誉。信号要可信，必须让高质量方发送成本低于低质量方，例如真实业绩记录比口头承诺更难伪造。拍卖用保留价、增价/密封和赢者付费规则处理信息与策略；反垄断和披露规则则降低合谋与误导的空间[1][2][3]。

## 例子与计算

假设保险公司预期 100 人中有 20 人年赔付 5,000 元、80 人赔付 1,000 元，平均赔付 1,800 元。若统一保费 1,800 元，低风险者觉得太贵而退出，剩下高风险者平均赔付 5,000 元，保费必须升到 5,000 元，低风险者进一步退出，形成螺旋。若设置 2,000 元免赔额，低风险者自付比例低、保费下降，高风险者仍愿意投保，池子更稳定。若免赔额过高，低收入者可能完全不买，逆向选择反而加剧。以上为教学假设，不含管理费用。

## 第二个算例：保险池的逆向选择

假设 100 人投保，20 人高风险、预期年赔付 10,000 元，80 人低风险、预期年赔付 2,000 元。若保险公司不知道风险类型，按平均赔付定价：预期赔付 =(20 × 10,000 + 80 × 2,000)/100 = 3,600 元，加上运营成本 500 元，保费 4,100 元。低风险者认为保费高于自己的 2,000 元预期损失，可能退出；若 60 个低风险者退出，剩下 20 个高风险和 20 个低风险，平均赔付 =(20 × 10,000 + 20 × 2,000)/40 = 6,000 元，保费升至 6,500 元。低风险者继续退出，免赔额、体检、团体保险和强制参保可以缓解，但都有成本。以上为教学假设。

## 正式表达

信息不对称下的期望价值可以写成 `V = p_H × V_H + (1 − p_H) × V_L`，其中 `p_H` 是买方判断“高质量”的概率，`V_H` 与 `V_L` 分别是高质量和低质量状态的价值。信号要可信，必须满足分离条件：高质量方的信号成本 `C_H` 足够低，低质量方模仿的成本 `C_L` 足够高，即 `C_H < S < C_L`。

## 边界与误区

第一，信息不对称不等于欺诈；很多交易靠合同和声誉正常进行。第二，信号有成本不等于可信，成本可能由第三方补贴或可伪造。第三，强制披露和标准化能降低信息差，但也可能增加合规成本。第四，道德风险不能只靠提高免赔额解决，过度自付会让真正需要保障的人退出。第五，机制设计在真实市场受有限理性、策略行为和监管约束，不能假设参与者完全理性。

## 失败模式

第一种失败是忽略信号成本：如果证书、保修或抵押品很容易伪造，信号就不再可信；信号必须对低质量者更贵。第二种失败是把逆向选择与道德风险混为一谈：逆向选择发生在交易前（谁进来），道德风险发生在交易后（行为改变），保险免赔额对两者作用不同。第三种失败是假设机制设计者在真空中行动：现实中有监管、竞争、政治和参与者策略，最优机制可能不可实施。第四种失败是忽略市场力量：平台可以用数据、品牌和搜索排序缓解信息不对称，也可能利用信息不对称。第五种失败是把“信息透明”当成万能：即使信息完全，参与者仍可能因理解能力、时间和信任差异而做出不同选择。

## 三问自检

第一，谁掌握信息、谁承担后果：信息优势方是否有激励隐藏或改变行为？第二，信号是否可信：它是否有成本、是否可验证、低质量者模仿的成本有多高？第三，机制是否可实施：规则是否考虑监管、竞争、参与者的策略和退出选项？三问之外，还要问“谁被排除在外”：无法参保、无法认证或无法承担信号成本的人，可能被市场忽略。

## 相邻概念与反例

信息不对称容易和逆向选择、道德风险、信号混淆。逆向选择发生在交易前，信息劣势方无法区分质量，导致高质量方退出；道德风险发生在交易后，信息优势方改变行为；信号是信息优势方主动披露或抵押，以证明质量。三者常同时出现，但政策工具不同。反例是“提高透明度就能解决所有问题”：如果信息难以验证、参与者缺乏理解能力，或平台有激励操纵排序，披露可能变成形式。另一个反例是“信号越贵越可信”：信号成本高确实能阻止低质量者模仿，但也可能把低能力但高质量的人排除在外；信号设计还要看可验证性和公平性。比较机制，应同时看信息结构、激励、验证成本和参与者的退出选项。

## 适用边界

本文的信息不对称框架适用于参与者类型、行动和结果可观察、且合同与监管可描述的市场。若信息完全不可验证、参与者无法被识别，或交易在关系型网络内完成，标准信号和筛选模型会失效。它不适用于把逆向选择当作所有市场问题的解释，也不适用于忽略公平和隐私的机制设计。使用时先画信息结构、激励和验证成本，再用分离均衡、混同均衡和退出选项检验；机制有效不等于结果公平。

### 决策单：逆向选择与道德风险、信号与筛选、激励机制与拍卖 怎么放进同一张表

这张单子不为《信息不对称、信号与机制设计》复述定义，而是把“逆向选择与道德风险”“信号与筛选”“激励机制与拍卖”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，逆向选择与道德风险的哪一种变化会让激励机制与拍卖改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住逆向选择与道德风险的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和信号与筛选的边界在哪里？“把相关关系当成因果关系”这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写信号与筛选与激励机制与拍卖的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-034｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-034｜最后写反证。若逆向选择与道德风险上升而激励机制与拍卖没有按预期变化，可能是信号与筛选被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-034｜再把制度放回来。逆向选择与道德风险不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-034｜如果只能保留一行，就保留激励机制与拍卖的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-034｜这张单子不是一次性作业。每读到一个新数字，就回到“逆向选择与道德风险”或“激励机制与拍卖”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-034｜存档时把《信息不对称、信号与机制设计》的“逆向选择与道德风险”与“激励机制与拍卖”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-034｜来源怎么用：完整出处见文末来源。这条来自Steven A. Greenlaw; David Shapiro; Daniel MacDonald，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 关联

- ECO-025 博弈与信息：本文的相邻主文，先读它再读本补篇。
- ECO-005 供给需求与均衡：本文的相邻主文，先读它再读本补篇。
- ECO-009 竞争与垄断：本文的相邻主文，先读它再读本补篇。
- ECO-023 比较优势与贸易：本文的相邻主文，先读它再读本补篇。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料说明

本文用 OpenStax、OpenStax、Federal Trade Commission 核对定义、制度或统计口径；具体条款、数字与日期以来源原文为准[1][2][3]。

第一个误区是把“有信号”当成“信号可信”：广告、认证和保修只有在低质量方难以模仿时才分离。第二个误区是忽略信号成本，认为只要披露更多信息就能解决问题；如果披露可以被选择性操纵，信息越多不一定越清楚。第三个误区是把逆向选择与道德风险混为一谈：前者发生在签约前，后者发生在签约后。

## 图解

下面四张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">信息不对称、信号与机制设计：机制链</title>
    <desc id="fig-batch-chain-desc">信息不对称、信号与机制设计 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">信息不对称、信号与机制设计：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">当一方知道得更多，价</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">格和合同会扭曲；信号…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">当一方知道得更多，</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格和合同会扭曲；</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">信号、筛选和激励机</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">制试图用可验证的成</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本把信息显出来。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：信息不对称是交</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">易一方比另一方掌握更…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：信息不对称是</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交易一方比另一方掌</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">握更多相关信息。逆</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">向选择发生在交易前</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">：高风险者更愿意购…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设保险公司预期</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">100 人中有 20…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设保险公司预期</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">100 人中有 20</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">人年赔付 5,000</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元、80 人赔付</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1,000 元，平均赔付…</text>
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
  <figcaption>图 1：信息不对称、信号与机制设计的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">信息不对称、信号与机制设计：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">信息不对称、信号与机制设计：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，信息不对称不等于欺诈；很多</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交易靠合同和声誉正常进行。第二，</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">信号有成本不等于可信，成本可能由</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第三方补贴或可伪造。第三，强制披…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，信息不对称不等于欺诈；很多</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交易靠合同和声誉正常进行。第二，</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">信号有成本不等于可信，成本可能由</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第三方补贴或可伪造。第三，强制披…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 2：信息不对称、信号与机制设计的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">信息不对称、信号与机制设计：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">信息不对称、信号与机制设计：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">当一方知道得更多，价格和</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">合同会扭曲；信号、筛选和…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，信息不对称不等于欺</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">诈；很多交易靠合同和声誉…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，信息不对称不等于欺诈；很多交易</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">靠合同和声誉正常进行。第二，信号有成…</text>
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
  <figcaption>图 3：信息不对称、信号与机制设计的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-034-information-asymmetry-signaling-and-mechanism-design-example-title fig-034-information-asymmetry-signaling-and-mechanism-design-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-034-information-asymmetry-signaling-and-mechanism-design-example-title">算例三行卡：保险池：平均赔付与逆向选择</title>
    <desc id="fig-034-information-asymmetry-signaling-and-mechanism-design-example-desc">读图路径：三行分别给出关键数字、单位和算例条件；不是市场数据。</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算例三行卡</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单位为文中标注；样本为本文教学假设</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">初始平均赔付</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">3,600 元/人</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">20 人高风险、80 人低风险</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">初始保费</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">4,100 元/人</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">平均赔付加 500 元运营成本</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">低风险退出后保费</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">6,500 元/人</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">池子缩到 40 人后的重定价</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">只看数量关系，不构成预测或投资建议</text>
  </svg>
  <figcaption>图 4：低风险者退出会把保费推高。单位为文中标注；样本为本文教学假设，不是市场或统计数据；只用于展示数量关系。</figcaption>
</figure>

## 练习

1. **概念辨别：** 概念辨别：逆向选择和道德风险分别发生在交易前还是交易后？
2. **计算或推理：** 计算：20 人赔付 5,000、80 人赔付 1,000，平均赔付是多少？
3. **适用条件：** 适用条件：为什么信号必须对高质量方成本更低才可信？
4. 用 100 字说明“信息不对称、信号与机制设计”里的核心指标，必须写出分母和单位。
5. 把“逆向选择与道德风险”与“信号与筛选”各写成一个可观察变量，并指出二者的时间差。
6. 给“激励机制与拍卖”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《信息不对称、信号与机制设计》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《信息不对称、信号与机制设计》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《信息不对称、信号与机制设计》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念迁移。** 把《信息不对称、信号与机制设计》中“逆向选择与道德风险”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“逆向选择与道德风险”相关来源是否真的支持原句，一项查反事实是否可证伪。
12. **来源复核（高阶）。** 在《信息不对称、信号与机制设计》中，核心来源[1]《Principles of Economics 3e, 16.2 Insurance and Imperfect Information》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：ECO-025 博弈与信息：本文的相邻主文，先读它再读本补篇。请结合《信息不对称、信号与机制设计》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 逆向选择在交易前，高风险者更愿进入；道德风险在交易后，行为因成本转嫁而改变。

**2.** (20×5,000 + 80×1,000)/100 = 1,800 元。

**3.** 若低质量方也能以同样低成本发送信号，信号无法区分类型；只有当高质量方发送成本更低时，信号才有信息含量。

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 16.2 Insurance and Imperfect Information》（https://openstax.org/books/principles-economics-3e/pages/16-2-insurance-and-imperfect-information，访问日期 2026-11-21），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：ECO-025 博弈与信息：本文的相邻主文，先读它再读本补篇。结合本文的核心内容：本文讨论的对象英文常写作（information asymmetry）。 作答时还应写出边界或反例：第一，信息不对称不等于欺诈；很多交易靠合同和声誉正常进行。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-034-01"></div>

<div data-photo="PH-ECO-034-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 用于核对“信息不对称、信号与机制设计”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] OpenStax | 用于核对“信息不对称、信号与机制设计”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] Federal Trade Commission | 用于核对“信息不对称、信号与机制设计”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Industrial design applications, nonresident, by count”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Industrial design applications, resident, by count”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Poverty Headcount ($2.50 a day)-Rural”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Middle Class ($10-50 a day) Headcount-Rural”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Employees-Bottom 40 Percent (%), Male”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 16.2 Insurance and Imperfect Information*. OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/16-2-insurance-and-imperfect-information>（访问日期：2026-11-21）
2. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 10.2 Oligopoly*. OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/10-2-oligopoly>（访问日期：2026-11-21）
3. Federal Trade Commission. *The Antitrust Laws*. Federal Trade Commission. U.S. Government work: public domain, not subject to copyright restrictions (17 U.S.C. 105); attribution requested. <https://www.ftc.gov/advice-guidance/competition-guidance/guide-antitrust-laws/antitrust-laws>（访问日期：2026-11-03）
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Industrial design applications, nonresident, by count — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IP.IDS.NRCT>（访问日期：2026-12-19）
8. World Bank. *Industrial design applications, resident, by count — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IP.IDS.RSCT>（访问日期：2026-12-19）
9. World Bank. *Poverty Headcount ($2.50 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.HCount.2.5usd>（访问日期：2026-12-19）
10. World Bank. *Middle Class ($10-50 a day) Headcount-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.HCount.Mid10to50>（访问日期：2026-12-19）
11. World Bank. *Employees-Bottom 40 Percent (%), Male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1.Employee.B40>（访问日期：2026-12-19）
