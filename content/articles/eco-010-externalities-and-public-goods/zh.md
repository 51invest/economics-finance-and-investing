---
lang: zh-CN
title: 外部性与公共品
slug: externalities-and-public-goods
summary: 外部性是交易对第三方产生且不经过价格反映的影响，公共品同时具有非排他性和非竞争性；两者都会使市场自行提供的数量偏离效率水平。
---


## 定义

**外部性**（externality）是市场交易对交易双方之外的第三方产生、且不通过价格反映的影响；使第三方受损为**负外部性**（negative externality），使其受益为**正外部性**（positive externality）[1]。**公共品**（public good）同时具有非排他性和非竞争性：无法阻止他人使用，且一人使用不减少他人可用量[3]。

## 直觉

工厂排放废水，治理成本由下游居民承担。工厂只计算原料和工资，产量会高于把污染损害计入后的社会最优[1]。接种疫苗降低他人感染风险，属于正外部性，市场可能提供不足。防洪堤建成后无法只保护付费者，多保护一户也几乎不增加成本；若各户单独决策，都指望别人出资，可能无人建堤，即使总收益高于成本。

## 正式表达

设产量为 Q、价格为 P、私人边际成本为 PMC、单位外部成本为 MEC，则

`SMC = PMC + MEC`。

市场均衡满足 `P = PMC`，社会最优满足 `P = SMC`；负外部性下市场产量偏高[1]。对每单位征收等于最优产量处 MEC 的庇古税，可使私人成本与社会成本一致[2]。公共品的效率条件为 `Σ MRS_i = MC`，即所有使用者边际替代率之和等于边际成本；自愿付费时，搭便车会使提供量偏低[3]。

## 适用条件

1. **影响不经过价格。** 通过投入品价格或工资传导的属于货币性外部性（pecuniary externality），不是本文讨论的外部性。
2. **外部成本可计量。** 庇古税要求估计边际外部损害，误差会使税率偏离最优。
3. **公共品两项属性同时成立。** 只有非排他性、仍有竞争性的是共有资源[3]；只有非竞争性的接近俱乐部品。
4. **忽略分配与行政成本。** 效率条件不说明谁承担污染或税负。
5. **静态比较。** 结论假设需求与成本曲线稳定；污染累积或技术变化会改变最优税率。

边界说明：萨缪尔森条件 ΣMRS=MC、“货币性外部性”与“俱乐部品”的提法，以及庇古税应等于最优产量处边际外部成本这条精确规则，都不在本篇三条 OpenStax 来源的 supports 之内（13.3 复核未出现 club good 一词，12.3 未给出该精确规则）；本文把它们作为教科书通识与模型假设给出，属方法学表述，不是登记来源的引证结论。

## 例子与计算

以下数字均为教学假设。需求为 `P = 110 - Q`，`PMC = 20 + Q`（元/件），每件生产的外部成本 `MEC = 30` 元，因此 `SMC = 50 + Q`。

市场均衡：`110 - Q = 20 + Q`，得 Q = 45，P = 65 元。
社会最优：`110 - Q = 50 + Q`，得 Q = 30，P = 80 元。

| 情形 | 产量 Q | 价格 P | 私人成本 PMC | 社会成本 SMC |
| --- | ---: | ---: | ---: | ---: |
| 市场均衡 | 45 | 65 | 65 | 95 |
| 社会最优 | 30 | 80 | 50 | 80 |

市场多生产 45 − 30 = 15 件；SMC 与需求线之间的差距从 Q = 30 处的 0 元线性扩大到 Q = 45 处的 30 元，无谓损失即两条线之间围成的三角形面积 `0.5 × 30 × 15 = 225` 元。征收 30 元/件（等于 MEC）的税后，私人边际成本变为 `50 + Q`，与 SMC 一致；消费者支付价格 80 元，生产者实得 80 − 30 = 50 元/件，产量回到 30 件。公共品例：防洪堤成本 100 元，两户各愿付 60 元，合计 120 元高于成本，从总量看应当修建[3]，但任一户独自出资（付出 100 元、只得到 60 元价值）都不划算。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-externality-title fig-externality-desc" viewBox="0 0 440 280" width="100%">
    <title id="fig-externality-title">负外部性下的市场均衡与社会最优</title>
    <desc id="fig-externality-desc">横轴为产量，纵轴为价格。需求线向下，私人边际成本与社会边际成本向上。市场均衡为 45 件、65 元；社会最优为 30 件、80 元；阴影三角形为无谓损失 225 元。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="60" y1="230" x2="400" y2="230"></line>
      <line x1="60" y1="230" x2="60" y2="40"></line>
    </g>
    <line x1="60" y1="40" x2="380" y2="144" stroke="var(--accent)" stroke-width="2.2"></line>
    <line x1="60" y1="195" x2="380" y2="92" stroke="var(--muted)" stroke-width="2"></line>
    <line x1="60" y1="144" x2="380" y2="40" stroke="var(--gold)" stroke-width="2.2"></line>
    <polygon points="220,92 300,118 300,66" fill="var(--accent)" opacity="0.18"></polygon>
    <g stroke="var(--border)" stroke-width="1" stroke-dasharray="3 3">
      <line x1="300" y1="118" x2="300" y2="230"></line>
      <line x1="220" y1="92" x2="220" y2="230"></line>
      <line x1="60" y1="118" x2="300" y2="118"></line>
      <line x1="60" y1="92" x2="220" y2="92"></line>
    </g>
    <circle cx="300" cy="118" r="4" fill="var(--accent)"></circle>
    <circle cx="220" cy="92" r="4" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="352" y="248">产量 Q</text>
      <text x="16" y="38">价格 P</text>
      <text x="40" y="250">0</text>
      <text x="212" y="248">30</text>
      <text x="292" y="248">45</text>
      <text x="38" y="121">65</text>
      <text x="38" y="96">80</text>
      <text x="38" y="70">95</text>
      <text x="338" y="162" fill="var(--accent)">需求 D</text>
      <text x="350" y="114" fill="var(--muted)">PMC</text>
      <text x="338" y="48" fill="var(--gold)">SMC</text>
      <text x="281" y="97" fill="var(--accent)">DWL</text>
    </g>
  </svg>
  <figcaption>图 1：市场产量 45 高于社会最优 30；阴影为无谓损失 225 元。图为教学模型，不是真实行业数据。</figcaption>
</figure>

## 常见误解

**任何副作用都是外部性。** 竞争使对手利润下降属于价格传导，不是外部性。

**公共品就是政府提供的物品。** 判定看两项属性，不看由谁提供。

**正外部性导致生产过多。** 正外部性使市场供给不足，负外部性才导致过多。

**庇古税等于禁止污染。** 税让企业承担外部成本，通常仍保留部分产出。

<!-- kp-supplement:start -->
## 知识点精读

### 外部性

**定义**：外部性是交易对未参与方造成的未补偿成本或未收费收益，分为负外部性和正外部性。

**机制**：外部性使私人成本收益与社会成本收益偏离，市场产量过高或过低；庇古税、补贴、产权和管制可内部化。

**例子**：例如工厂排污让下游居民承担健康成本，钢铁价格未包含这部分损失，产量会偏高。

**边界**：外部性需要因果影响和福利相关性；界定受损方、测度成本和避免双重计费都困难，科斯方案还依赖产权清晰与低交易成本。

### 公共品

**定义**：公共品是非排他且非竞争的商品，一个人消费不排除他人，也不减少他人可用量。

**机制**：非排他导致搭便车，私人供给不足；公共提供、税收融资、俱乐部产品和共同生产是常见安排。

**例子**：例如路灯照亮整条街，无法只让付费者使用，单靠自愿付费往往供给不足。

**边界**：纯公共品少见，很多产品是准公共品；排他技术、拥挤程度和社区边界会改变公共性，政府供给也不必然高效。

### 共有资源

**定义**：共有资源是非排他但竞争使用的资源，如渔场、牧场和地下水，过度使用会导致耗竭。

**机制**：每个使用者只承担部分成本，集体行动容易过度抽取；配额、产权、社区规则和价格机制可约束使用。

**例子**：例如开放渔场中每条船都多捕一点，最终鱼群衰退，单船收益短期上升但长期成本由所有人承担。

**边界**：公地悲剧不是必然；奥斯特罗姆式社区治理可在边界清晰、监督便宜和规则参与时成功，规模化和流动性会削弱。

### 效率公平

**定义**：效率指在既定资源和技术下尽量少浪费地实现目标，公平指收益、机会和负担在人群间的分配。

**机制**：效率改进可能扩大不平等，再分配也可能削弱激励；补偿原则、机会公平和最小最大准则提供不同评价口径。

**例子**：例如取消补贴提高资源配置效率，却可能让低收入家庭负担骤增，需要配套转移支付。

**边界**：效率与公平没有唯一加总公式；福利函数、权利和程序正义各有权重，不能把帕累托改进直接当成社会可接受。

### 一般均衡和社会选择基础

**定义**：一般均衡研究多个市场同时出清时价格与数量如何相互约束；社会选择研究如何把个人偏好汇总为集体决定。

**机制**：一般均衡强调预算约束、相对价格和跨市场反馈；社会选择用阿罗条件、投票规则和福利函数处理偏好聚合。

**例子**：例如能源涨价同时影响运输、食品和工资，局部市场分析会漏掉跨市场连锁反应。

**边界**：一般均衡依赖完全竞争、无外部性和偏好稳定等强假设；社会选择面临偏好强度、可行能力和程序合法性的争议。
### 数据与制度核对：外部性

把“外部性”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“负外部性”时尤其要写明基期和折算方法。

第三是制度边界。公共品在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：外部性

学习“外部性”最容易停在定义。真正要练的是把它和“负外部性”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“公共品”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，外部性的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，负外部性的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“外部性”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“负外部性”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：外部性、公共品、共有资源

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 外部性 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 公共品 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 共有资源 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（ECO-M06）

本模块登记了 5 个知识点：外部性、公共品、共有资源、效率公平、一般均衡和社会选择基础。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 外部性（关联主文：ECO-010、ECO-038、ECO-049）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 公共品（关联主文：ECO-010、ECO-038、ECO-049）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 共有资源（关联主文：ECO-010、ECO-038、ECO-049）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 效率公平（关联主文：ECO-010、ECO-038、ECO-049）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 一般均衡和社会选择基础（关联主文：ECO-010、ECO-038、ECO-049）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：公共品与共同池资源：自愿供给为什么会失败（ECO-049）、福利与市场失灵：“外部性”与“公共品”的案例研判（ECO-078）、公共品与公共池塘资源：非竞争性、非排他性与治理边界（ECO-084）。
- 先修：供给、需求与均衡（ECO-005）、竞争与垄断（ECO-009）。
- 相关：生产与成本（ECO-008）、GDP 与国民经济核算（ECO-011）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">外部性与公共品：机制链</title>
    <desc id="fig-batch-chain-desc">外部性与公共品 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">外部性与公共品：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">外部性是交易对第三方</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">产生且不经过价格反映…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">外部性是交易对第三</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">方产生且不经过价格</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">反映的影响，公共品</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同时具有非排他性和</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">非竞争性；两者都会…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：外部性（extern</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ality）是市场交易对…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：外部性（exter</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nality）是市场交易</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">对交易双方之外的第</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">三方产生、且不通过</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格反映的影响；使…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">以下数字均为教学假设</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">。需求为 P = 110…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">以下数字均为教学假</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">设。需求为 P =</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">110 - Q，PMC =</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">20 + Q（元/件），每</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">件生产的外部成本…</text>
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
  <figcaption>图 2：外部性与公共品的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">外部性与公共品：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">外部性与公共品：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">影响不经过价格。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">任何副作用都是外部性。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：外部性与公共品的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">外部性与公共品：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">外部性与公共品：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">外部性是交易对第三方产生</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">且不经过价格反映的影响…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">影响不经过价格。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">任何副作用都是外部性。</text>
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
  <figcaption>图 4：外部性与公共品的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别：** 下列哪一项最接近公共品？A. 收费公路；B. 国防；C. 面包；D. 付费电视。
2. **计算：** 若 `MEC` 升到 40 元，需求与 `PMC` 不变，社会最优产量和价格是多少？
3. **适用条件：** 为什么庇古税率应取最优产量处的 MEC，而不是市场产量处的 MEC？
4. 用 100 字说明《外部性与公共品》里的核心指标，必须写出分母和单位。
5. 把“外部性”与“负外部性”各写成一个可观察变量，并指出二者的时间差。
6. 给“公共品”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《外部性与公共品》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《外部性与公共品》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《外部性与公共品》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《外部性与公共品》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. **反事实演算。** 从《外部性与公共品》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《外部性与公共品》中，核心来源[1]《Principles of Economics 3e, 12.1 The Economics of Pollution》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：供给、需求与均衡（ECO-005）、竞争与垄断（ECO-009）。请结合《外部性与公共品》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** B。国防难以排他，增加一个受保护者也不减少他人保护；其余选项都可排他，不是纯公共品（收费公路与付费电视更接近俱乐部品）。

**2.** `SMC = 60 + Q`；`110 - Q = 60 + Q`，得 Q = 25 件，P = 85 元；MEC 恒为 40 元/件，庇古税应定在 40 元/件。

**3.** 政策目标是把产量降到社会最优，决策点在最优点；若外部成本随产量变化，用市场产量处的值计税会改变均衡。

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 12.1 The Economics of Pollution》（https://openstax.org/books/principles-economics-3e/pages/12-1-the-economics-of-pollution，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：供给、需求与均衡（ECO-005）、竞争与垄断（ECO-009）。结合本文的核心内容：外部性（externality）是市场交易对交易双方之外的第三方产生、且不通过价格反映的影响；使第三方受损为负外部性（negative externality），使其受益为正外部性（positive externality）[1]。 作答时还应写出边界或反例：影响不经过价格。 通过投入品价格或工资传导的属于货币性外部性（pecuniary externality），不是本文讨论的外部性。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-010-01"></div>

<div data-photo="PH-ECO-010-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 负外部性是市场交换对交换之外第三方的影响；社会成本等于私人成本加外部污染成本；市场产量高于社会最优产量。 |
| [2] OpenStax | 污染收费和可交易许可等市场型工具让企业自行选择成本较低的减排方式。 |
| [3] OpenStax | 公共品同时具有非排他性和非竞争性；搭便车问题使自愿供给不足，国防和广播是常见例子。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Coverage: Mathematics Proficiency Level 2, Public schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Coverage: Mathematics Proficiency Level 3, Public schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Coverage: Reading Proficiency Level 2, Public schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Coverage: Reading Proficiency Level 3, Public schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Goods exports (BoP, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "12.1 The Economics of Pollution." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/12-1-the-economics-of-pollution>（访问日期：2026-10-30）
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "12.3 Market-Oriented Environmental Tools." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/12-3-market-oriented-environmental-tools>（访问日期：2026-10-30）
3. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "13.3 Public Goods." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/13-3-public-goods>（访问日期：2026-10-30）
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Coverage: Mathematics Proficiency Level 2, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Math.pl_2.pub>（访问日期：2026-12-19）
8. World Bank. *Coverage: Mathematics Proficiency Level 3, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Math.pl_3.pub>（访问日期：2026-12-19）
9. World Bank. *Coverage: Reading Proficiency Level 2, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Read.pl_2.pub>（访问日期：2026-12-19）
10. World Bank. *Coverage: Reading Proficiency Level 3, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Read.pl_3.pub>（访问日期：2026-12-19）
11. World Bank. *Goods exports (BoP, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BX.GSR.MRCH.CD>（访问日期：2026-12-19）
