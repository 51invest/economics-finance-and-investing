---
lang: zh-CN
title: 竞争与垄断
slug: competition-and-monopoly
summary: 完全竞争厂商接受市场价格，按价格等于边际成本生产；垄断者面对向下倾斜的需求曲线，按边际收益等于边际成本限制产量并抬高价格。
---


## 定义

**完全竞争**（perfect competition）是许多卖者销售同质产品、自由进入退出、信息充分的市场结构；单个厂商只能接受市价，是价格接受者[1]。**垄断**（monopoly）是一个市场由一家厂商生产全部产出、几乎没有竞争的结构，教材称其拥有很大的市场势力并可在需求曲线约束下自主定价[4]；它面对向下倾斜的需求曲线，按边际收益等于边际成本定产[2]，而法律、技术或市场层面的进入壁垒阻碍潜在竞争者[5]。本文用"没有接近替代品"概括同一结构，这是该结构的通俗说法，不是教材定义的组成部分[4]。

## 直觉

竞争市场中的农户按市价卖出任意数量，多卖一单位不会压低价格，所以边际收益等于价格[1]。垄断者只有一家，要多卖就必须降价，且降价适用于所有已售单位，因此边际收益低于价格。垄断者不能随意定价，需求曲线限制了价格；它通过限制产量把价格维持在边际成本之上。

## 正式表达

完全竞争厂商：`P = MR`，选择使 `P = MC` 的产量；短期价格高于平均可变成本就继续生产，长期经济利润趋于零[1]。

垄断者：需求为 `P = 100 - Q`，总收益 `TR = 100Q - Q²`，边际收益 `MR = 100 - 2Q`，边际成本固定为 `MC = 20`（产量以件计，价格与成本以元/件计）。利润最大化条件为 `MR = MC`[2]：
`100 - 2Q = 20`，得 `Q = 40`，价格由需求曲线给出 `P = 60`。假设无固定成本，利润为 `(60 - 20) × 40 = 1600` 元。

若按完全竞争定价，`P = MC = 20`，产量为 `Q = 80`。消费者剩余为 `0.5 × (100 - 20) × 80 = 3200` 元；垄断下消费者剩余为 `0.5 × (100 - 60) × 40 = 800` 元，无谓损失是需求曲线与边际成本之间未生产单位的三角面积，`0.5 × (60 - 20) × (80 - 40) = 800` 元（由该教学模型算出）。

## 适用条件

1. **四个竞争条件。** 卖者众多、产品同质、自由进入退出、信息充分；现实中很少完全满足，它是对照基准[1]。
2. **垄断需要进入壁垒。** 教材按壁垒把垄断分成五类：规模经济形成的自然垄断、控制一种稀缺实物资源、法定垄断、专利／商标／版权（知识产权保护）与威慑潜在竞争者[5]。本文另列网络效应：它不在上述五类之内，是本文按平台与数字市场补的一项，须另找来源才能作为事实陈述。
3. **单一价格，无价格歧视。** 若垄断者能对不同顾客收取不同价格，产量、价格和福利都会改变。
4. **静态模型。** 技术、需求和成本给定，模型不衡量创新与动态效率。
5. **结构不等于行为。** 现实市场多为寡头或垄断竞争；《谢尔曼法》禁止的是"every contract, combination, or conspiracy in restraint of trade"（限制贸易的合同、联合或共谋）与"monopolization, attempted monopolization, or conspiracy or combination to monopolize"（垄断化、企图垄断、图谋或联合垄断），哪些做法违法留给法院按个案事实认定[3]。该页正文不出现 structure 一词，也未称垄断结构本身违法。

## 例子与计算

沿用 `P = 100 - Q`、`MC = 20` 的教学假设：

| 结果 | 产量 | 价格 | 消费者剩余 | 利润 | 总剩余 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 完全竞争 | 80 | 20 | 3200 | 0 | 3200 |
| 垄断 | 40 | 60 | 800 | 1600 | 2400 |

垄断把产量从 80 件限制到 40 件，价格从 20 元提高到 60 元。第 40 至 80 件对买者的价值不低于 20 元/件的边际成本，却未被生产，形成 800 元无谓损失。以上均为教学假设，不是真实数据。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-monopoly-title fig-monopoly-desc" viewBox="0 0 440 280" width="100%">
    <title id="fig-monopoly-title">完全竞争与垄断的产量和价格</title>
    <desc id="fig-monopoly-desc">横轴为产量，纵轴为价格。需求从 100 降到 0，边际收益以两倍斜率下降，边际成本为 20。垄断产量 40、价格 60；竞争产量 80、价格 20。阴影为无谓损失。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="60" y1="230" x2="410" y2="230"></line>
      <line x1="60" y1="230" x2="60" y2="45"></line>
    </g>
    <polygon points="196,122 196,194 332,194" fill="var(--gold)" opacity="0.25"></polygon>
    <line x1="60" y1="50" x2="400" y2="230" stroke="var(--accent)" stroke-width="2.5"></line>
    <line x1="60" y1="50" x2="230" y2="230" stroke="var(--gold)" stroke-width="2" stroke-dasharray="5 4"></line>
    <line x1="60" y1="194" x2="400" y2="194" stroke="var(--text)" stroke-width="2"></line>
    <circle cx="196" cy="122" r="4" fill="var(--accent)"></circle>
    <circle cx="332" cy="194" r="4" fill="var(--text)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="40" y="54">100</text>
      <text x="46" y="126">60</text>
      <text x="46" y="198">20</text>
      <text x="190" y="244">40</text>
      <text x="326" y="244">80</text>
      <text x="392" y="244">100</text>
      <text x="380" y="264">产量 Q</text>
      <text x="26" y="38">价格 P</text>
      <text x="290" y="86" fill="var(--accent)">需求 P = 100 - Q</text>
      <text x="150" y="216" fill="var(--gold)">MR = 100 - 2Q</text>
      <text x="338" y="188">MC = 20</text>
      <text x="204" y="116" fill="var(--accent)">垄断 40，60</text>
      <text x="305" y="212">竞争 80，20</text>
      <text x="230" y="178" fill="var(--gold)">无谓损失 800</text>
    </g>
  </svg>
  <figcaption>图 1：同一需求与成本下，垄断产量低于竞争、价格高于竞争。阴影三角形是未生产单位的需求价值与边际成本之差。图为教学模型，不是真实行业数据。</figcaption>
</figure>

## 常见误解

**垄断者可以随意定价。** 需求限制了销量与价格的组合；定价越高，愿意购买的人越少。

**完全竞争意味着没有利润。** 长期经济利润趋于零，但会计利润可以为正；资源的机会成本已经计入。

**垄断价格等于边际成本。** 垄断者按 `MR = MC` 选择产量，价格从需求曲线读出，通常高于边际成本[2]。

**垄断结构一定违法。** 专利、自然垄断与竞争政策的处理不同；反垄断法以一般性措辞禁止违法的并购与商业行为，由法院逐案认定，而"per se"当然违法只适用于竞争者之间固定价格、划分市场与操纵投标的安排[3]。

<!-- kp-supplement:start -->
## 知识点精读

### 完全竞争

**定义**：完全竞争是许多小买者和小卖者交易同质产品、自由进入退出且信息充分的市场结构，单个参与者无法影响价格。

**机制**：价格等于边际成本，长期经济利润为零；供给曲线由边际成本加总而成，需求冲击主要调整数量。

**例子**：例如农产品批发市场里大量农户卖同规格小麦，单个农户只能接受市场价格。

**边界**：完全竞争是基准而非现实描述；产品差异、品牌、固定成本、信息不对称和进入壁垒都会使其失效。

### 垄断

**定义**：垄断是一个卖者控制某产品供给、且缺乏相近替代品和有效进入威胁的市场结构。

**机制**：垄断者按边际收益等于边际成本定价，价格高于边际成本，产生无谓损失；价格歧视可进一步抽取消费者剩余。

**例子**：例如某城市只有一家供水公司，管线资产使其可对居民收取高于边际成本的水价。

**边界**：自然垄断、专利和牌照都可形成垄断，但替代品、潜在进入和管制会约束定价；把高市场份额直接等同垄断并不充分。

### 垄断竞争

**定义**：垄断竞争是许多企业出售有差异的产品、可自由进入退出，但每个企业面对向下倾斜的需求曲线。

**机制**：产品差异带来短期定价权，进入又使长期经济利润趋零；企业常在价格、品质和品牌之间竞争。

**例子**：例如街区多家咖啡店各有风格，单店可略高于邻店定价，但新店进入会压缩超额利润。

**边界**：差异必须被消费者感知且有替代性；若差异只是标签、搜索成本低，定价权很快消失。

### 寡头

**定义**：寡头是少数几家大企业主导市场、彼此行动会显著影响对方结果的市场结构。

**机制**：企业按策略互动定价，可能串谋、价格战或跟随领导价格；产量和价格取决于反应函数与进入威胁。

**例子**：例如两家航空公司控制一条航线，一家降价会迅速被另一家跟随，最终可能形成价格战或默契。

**边界**：寡头模型对信息、报复速度和产品同质性高度敏感；高集中度不等于必然串谋，竞争法还要看行为证据。

### 平台

**定义**：平台是连接两组或多组用户、通过匹配和规则创造价值的经济组织，核心产品是交易与互动环境。

**机制**：平台常用补贴一边、收费另一边的方式启动网络；定价取决于交叉网络外部性、用户弹性和多归属成本。

**例子**：例如应用商店向开发者收佣金、向用户免费开放，以吸引两端并维持应用生态。

**边界**：平台不是普通中介；多归属、排他协议、数据优势和自我优待会改变竞争，监管需区分市场定义与生态边界。

### 网络效应

**定义**：网络效应是一个用户加入使其他用户价值上升的现象，分为直接同侧效应和跨侧间接效应。

**机制**：网络效应可带来赢家通吃和进入壁垒，但也可能因拥塞、噪声和多归属而递减；临界规模决定能否启动。

**例子**：例如通讯软件的用户越多，新用户越愿意加入；但广告过多会降低体验，削弱同侧价值。

**边界**：网络效应不是无限递增；负网络效应、用户异质性和转换成本共同决定均衡，规模大也不等于社会福利高。
### 数据与制度核对：完全竞争

把“完全竞争”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“垄断”时尤其要写明基期和折算方法。

第三是制度边界。边际收益在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：完全竞争

学习“完全竞争”最容易停在定义。真正要练的是把它和“垄断”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“边际收益”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，完全竞争的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，垄断的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“完全竞争”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“垄断”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：完全竞争

1. 用一句话说明“完全竞争”的分子、分母和单位，再说明它与“垄断”不是同一个指标。
2. 给出一个“边际收益”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->


### 知识点逐项互查（ECO-M04）

本模块登记了 6 个知识点：完全竞争、垄断、垄断竞争、寡头、平台、网络效应。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 完全竞争（关联主文：ECO-009、ECO-036）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 垄断（关联主文：ECO-009、ECO-036）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 垄断竞争（关联主文：ECO-009、ECO-036）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 寡头（关联主文：ECO-009、ECO-036）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 平台（关联主文：ECO-009、ECO-036）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 网络效应（关联主文：ECO-009、ECO-036）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：并购审查的集中度账：HHI、CR4 与补救措施（ECO-061）、平台并购与排他行为：一次反垄断审查的集中度账（ECO-068）、数字平台、网络效应与市场支配力（ECO-102）。
- 先修：生产与成本（ECO-008）。
- 相关：供给需求与均衡（ECO-005）、需求弹性（ECO-006）、效用与预算约束（ECO-007）。
- 背景入口：[6][7] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">竞争与垄断：机制链</title>
    <desc id="fig-batch-chain-desc">竞争与垄断 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">竞争与垄断：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">完全竞争厂商接受市场</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">价格，按价格等于边际…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">完全竞争厂商接受市</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">场价格，按价格等于</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">边际成本生产；垄断</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">者面对向下倾斜的需</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">求曲线，按边际收益…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：完全竞争（perfe</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ct competition）是…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：完全竞争（per</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">fect competition</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">）是许多卖者销售同</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">质产品、自由进入退</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">出、信息充分的市场…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">沿用 P = 100 -</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Q、MC = 20…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">沿用 P = 100 -</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Q、MC = 20</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的教学假设： |</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">结果 | 产量 |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格 | 消费者剩余…</text>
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
  <figcaption>图 2：竞争与垄断的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">竞争与垄断：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">竞争与垄断：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">四个竞争条件。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">垄断者可以随意定价。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：竞争与垄断的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">竞争与垄断：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">竞争与垄断：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">完全竞争厂商接受市场价格</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，按价格等于边际成本生产…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">四个竞争前提。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">垄断者可以随意定价。</text>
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
  <figcaption>图 4：竞争与垄断的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别：** 下列哪一项是进入壁垒？A. 专利保护；B. 卖者众多；C. 产品同质；D. 自由进入。
2. **计算：** 若需求为 `P = 120 - Q`、`MR = 120 - 2Q`、`MC = 20` 元/件（价格均以元/件计），垄断产量、价格与利润各是多少？完全竞争产量与价格呢？
3. **适用条件：** 为什么上述垄断结果被称为无效率？
4. **来源复核（高阶）。** 在《竞争与垄断》中，核心来源[1]《Principles of Economics 3e, 8.1 Perfect Competition and Why It Matters》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：先修：生产与成本（ECO-008）。请结合《竞争与垄断》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《竞争与垄断》的「完全竞争」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《竞争与垄断》对「完全竞争」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《竞争与垄断》的「垄断」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《竞争与垄断》对「垄断」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《竞争与垄断》的「垄断竞争」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《竞争与垄断》对「垄断竞争」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** A。专利限制其他厂商进入；其余三项是完全竞争的特征。

**2.** 垄断：`120 - 2Q = 20`，Q=50 件，P=70 元，利润（假设无固定成本）`(70-20)×50=2500` 元。完全竞争：`120-Q=20`，Q=100 件，P=20 元。

**3.** 垄断产量 40 时价格 60 高于边际成本 20，第 40 至 80 件的买方价值不低于成本却未生产，总剩余比竞争少 800 元。

**4.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 8.1 Perfect Competition and Why It Matters》（https://openstax.org/books/principles-economics-3e/pages/8-1-perfect-competition-and-why-it-matters，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：先修：生产与成本（ECO-008）。结合本文的核心内容：完全竞争（perfect competition）是许多卖者销售同质产品、自由进入退出、信息充分的市场结构；单个厂商只能接受市价，是价格接受者[1]。 作答时还应写出边界或反例：四个竞争条件。 卖者众多、产品同质、自由进入退出、信息充分；现实中很少完全满足，它是对照基准[1]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：完全竞争是许多小买者和小卖者交易同质产品、自由进入退出且信息充分的市场结构，单个参与者无法影响价格。 机制：价格等于边际成本，长期经济利润为零；供给曲线由边际成本加总而成，需求冲击主要调整数量。

**7.** 参考答案：边界：完全竞争是基准而非现实描述；产品差异、品牌、固定成本、信息不对称和进入壁垒都会使其失效。 例子：例如农产品批发市场里大量农户卖同规格小麦，单个农户只能接受市场价格。

**8.** 参考答案：定义：垄断是一个卖者控制某产品供给、且缺乏相近替代品和有效进入威胁的市场结构。 机制：垄断者按边际收益等于边际成本定价，价格高于边际成本，产生无谓损失；价格歧视可进一步抽取消费者剩余。

**9.** 参考答案：边界：自然垄断、专利和牌照都可形成垄断，但替代品、潜在进入和管制会约束定价；把高市场份额直接等同垄断并不充分。 例子：例如某城市只有一家供水公司，管线资产使其可对居民收取高于边际成本的水价。

**10.** 参考答案：定义：垄断竞争是许多企业出售有差异的产品、可自由进入退出，但每个企业面对向下倾斜的需求曲线。 机制：产品差异带来短期定价权，进入又使长期经济利润趋零；企业常在价格、品质和品牌之间竞争。

**11.** 参考答案：边界：差异必须被消费者感知且有替代性；若差异只是标签、搜索成本低，定价权很快消失。 例子：例如街区多家咖啡店各有风格，单店可略高于邻店定价，但新店进入会压缩超额利润。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-009-01"></div>

<div data-photo="PH-ECO-009-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 完全竞争市场有许多厂商、同质产品、自由进入退出；厂商是价格接受者，价格等于边际收益，长期经济利润趋于零。 |
| [2] OpenStax | 垄断者面对向下倾斜的需求曲线，按边际收益等于边际成本选择产量，再从需求曲线读出价格；原文逐字为 "a profit-maximizing monopoly should follow the rule of producing up to the quantity where marginal revenue is equal to marginal cost"。本节不讨论无谓损失（2026-11-03 读页核对：该页只给出 MR=MC 与价格高于边际成本的比较，福利损失在别的小节）。 |
| [3] Federal Trade Commission | 美国联邦反垄断三法的范围与目的（2026-11-03 渲染页面逐字取证）：《谢尔曼法》The Sherman Act outlaws "every contract, combination, or conspiracy in restraint of trade," and any "monopolization, attempted monopolization, or conspiracy or combination to monopolize."；The antitrust laws proscribe unlawful mergers and business practices in general terms, leaving courts to decide which ones are illegal based on the facts of each case.；the antitrust laws have had the same basic objective: to protect the process of competition for the benefit of consumers；These include plain arrangements among competing individuals or businesses to fix prices, divide markets, or rig bids. These acts are "per se" violations of the Sherman Act。该页正文不出现 structure 一词，也没有把垄断结构本身列为违法的表述。 |
| [4] OpenStax | 垄断的定义：整章开篇逐字写明"monopoly is a market with no competition at all, and firms have a great deal of market power."并补"Since a monopoly faces no significant competition, it can charge any price it wishes, subject to the demand curve."。因此"一家厂商生产全部产出、拥有市场势力、在需求曲线约束下定价"是本来源的原文结论；"没有接近替代品"在该页只出现在新药例子里（"no close substitutes for that drug may exist"），不是定义的组成部分。 |
| [5] OpenStax | 进入壁垒的定义与分类：逐字"Barriers to entry are the legal, technological, or market forces that discourage or prevent potential competitors from entering a market."；"There are five types of monopoly, based on the types of barriers to entry they exploit."，表 9.1 五行标签逐字为 "Natural monopoly"、"Control of a physical resource"、"Legal monopoly"、"Patent, trademark, and copyright"、"Intimidating potential competitors"。其中自然垄断的原文是"Economies of scale can combine with the size of the market to limit competition."，实物资源控制的原文是"Another type of monopoly occurs when a company has control of a scarce physical resource."，法定垄断的原文是"For some products, the government erects barriers to entry by prohibiting or limiting competition."。该页不出现 network effect／网络效应字样，全页唯一 "network" 指 DeBeers 的分销网络。 |
| [6] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] World Bank | 世界银行世界发展指标（WDI）“Access to electricity, urban (% of urban population)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Tree Cover Loss (hectares)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Primary Forest Loss”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Methane (CH4) emissions from Power Industry (Energy) (Mt CO2e)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Nitrous oxide (N2O) emissions from Power Industry (Energy) (Mt CO2e)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“Unemployed-Bottom 40 Percent (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “8.1 Perfect Competition and Why It Matters.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/8-1-perfect-competition-and-why-it-matters>（访问日期：2026-10-30）
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “9.2 How a Profit-Maximizing Monopoly Chooses Output and Price.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/9-2-how-a-profit-maximizing-monopoly-chooses-output-and-price>（访问日期：2026-10-30）
3. Federal Trade Commission. “The Antitrust Laws.” 美国联邦政府作品，属公有领域、不受著作权限制（17 U.S.C. 105），使用与转载建议注明出处。 <https://www.ftc.gov/advice-guidance/competition-guidance/guide-antitrust-laws/antitrust-laws>（访问日期：2026-11-03）
4. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “9 Introduction to a Monopoly.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/9-introduction-to-a-monopoly>（访问日期：2026-11-03）
5. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “9.1 How Monopolies Form: Barriers to Entry.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/9-1-how-monopolies-form-barriers-to-entry>（访问日期：2026-11-03）
6. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
7. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
8. World Bank. *Access to electricity, urban (% of urban population) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.ACCS.UR.ZS>（访问日期：2026-12-19）
9. World Bank. *Tree Cover Loss (hectares) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.FRLS.HA>（访问日期：2026-12-19）
10. World Bank. *Primary Forest Loss — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.PFLS.HA>（访问日期：2026-12-19）
11. World Bank. *Methane (CH4) emissions from Power Industry (Energy) (Mt CO2e) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.CH4.PI.MT.CE.AR5>（访问日期：2026-12-19）
12. World Bank. *Nitrous oxide (N2O) emissions from Power Industry (Energy) (Mt CO2e) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.N2O.PI.MT.CE.AR5>（访问日期：2026-12-19）
13. World Bank. *Unemployed-Bottom 40 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Unemp.B40>（访问日期：2026-12-19）
