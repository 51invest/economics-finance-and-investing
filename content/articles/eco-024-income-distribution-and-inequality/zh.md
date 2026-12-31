---
lang: zh-CN
title: 收入分配与不平等
slug: income-distribution-and-inequality
summary: 收入分配描述收入在家庭之间的分布；五分位份额、洛伦兹曲线和基尼系数衡量不平等，但口径决定结论。
---


## 定义

**收入分配**（income distribution）指收入在要素所有者、家庭或个人之间的分布；**不平等**（inequality）是这种分布的差异程度。功能性分配关注劳动、资本等要素报酬份额；个人分配关注谁得到多少收入。**这两分法是本文的用语**：本站取回的 15.4 与 15.5 两页正文（剥标签后）均无 functional distribution、factor share、labor share、market income、before taxes、after taxes、purchasing power、equivalence、family size、capital gains、mobility、Gini 词面，15.4 只逐字给出 "Measure income distribution in quintiles" 与 "Calculate and graph a Lorenz curve" 这类衡量步骤[1]，不区分功能性个人分配。

## 直觉

把家庭按收入从低到高排队，分成人数相等的五组（五分位）[1]。若完全平均，每组应得 20%。最高组占 50%、最低组占 5%，差距很大。洛伦兹曲线把累计人口份额与累计收入份额对应；曲线离 45 度线越远，不平等越高 [1]。基尼系数把这一差距压缩为一个 0 到 1 的数值，乘 100 就是 0 到 100 的基尼指数；两种刻度下 0 都表示完全平等，另一端都表示完全不平等 [3]。

## 正式表达

- 五分位份额 = 该组收入 / 总收入，以百分比计，无量纲 [1]。
- 洛伦兹曲线 L(p)：人口累计份额 p 对应的收入累计份额，L(0)=0，L(1)=1，且 L(p) ≤ p；p 与 L(p) 均为 0 到 1 的份额 [1]。
- 基尼系数 `G = 1 - 2∫₀¹ L(p) dp`（标准公式，本文给出），无量纲，取值 0（完全平等）到 1（完全不平等）；乘 100 即 0–100 的基尼指数，0 为完全平等、100 为完全不平等 [3]。
- 最高/最低五分位比 = 最高组份额 / 最低组份额，是比值，无量纲。

基尼系数是单一汇总值，不同分布可能得到相同数值；它还依赖收入定义、单位与分析层面。

## 适用条件

1. 收入定义：市场收入、税前/税后、可支配收入、实物福利；不同定义不可直接比较。**本条为本文所列**（本站取回的 15.4 与 15.5 两页正文（剥标签后）均无 functional distribution、factor share、labor share、market income、before taxes、after taxes、purchasing power、equivalence、family size、capital gains、mobility、Gini 词面，市场收入／税前税后等口径词面在两页均无）。
2. 单位：个人还是家庭；家庭规模与等价规模会改变结果。**本条为本文所列**（本站取回的 15.4 与 15.5 两页正文（剥标签后）均无 functional distribution、factor share、labor share、market income、before taxes、after taxes、purchasing power、equivalence、family size、capital gains、mobility、Gini 词面，equivalence／family size 词面同样为 0）。
3. 数据：住户调查可能漏掉最高收入、资本收益与非正规经济。**本条为本文所列**（本站取回的 15.4 与 15.5 两页正文（剥标签后）均无 functional distribution、factor share、labor share、market income、before taxes、after taxes、purchasing power、equivalence、family size、capital gains、mobility、Gini 词面，capital gains 与 underreport 类词面为 0）。
4. 基尼系数是汇总指标：相同数值可能对应不同分布，需结合五分位、洛伦兹曲线与流动性。**本条为本文的读法**：来源只逐字定义基尼系数衡量收入分布偏离完全平等的程度、0 与 100 的端点含义[3]，"同一数值可对应不同分布"与"要结合流动性"是本文推论。
5. 跨国比较需统一购买力平价、年份与口径。**本条为本文所列**（本站取回的 15.4 与 15.5 两页正文（剥标签后）均无 functional distribution、factor share、labor share、market income、before taxes、after taxes、purchasing power、equivalence、family size、capital gains、mobility、Gini 词面，purchasing power 词面为 0）。
6. 规范与因果：不平等影响增长的渠道有争议，不能把相关性写成因果。

再分配、机会阶梯（ladder of opportunity）与遗产税等政策可改变收入分配，但存在平等与产出之间的权衡 [2]；评估时要写明按税前还是税后收入衡量、以及谁得到收益。

测量之外，成因同样是分配研究的问题：OpenStax 把家庭结构的变化（例如单身家庭比例上升）与工资分布的变化（技术与全球化对不同技能工人的影响不同）列为收入不平等的来源之一[1]。这句话的作用在于限定基尼系数的读法：同一数值既可能来自工资结构的变化，也可能来自家庭构成或退休年龄结构的变化，三种情况下合适的政策着力点并不相同；而本文的三条登记来源不足以判断各因素各占多少，因此不给成因排序。

## 例子与计算

五户收入 10、20、30、40、100，合计 200，均以同一货币单位计（本文不指定币种，也不指定年份与收入口径）。每户各自构成一个五分位组，份额即该户收入除以合计：5%、10%、15%、20%、50%；最高/最低比为 `50% ÷ 5% = 10`。洛伦兹点为 (20%,5%)、(40%,15%)、(60%,30%)、(80%,50%)、(100%,100%)。按梯形面积，每段宽 0.2，曲线下面积 `0.2×[(0+0.05)/2 + (0.05+0.15)/2 + (0.15+0.30)/2 + (0.30+0.50)/2 + (0.50+1.00)/2] = 0.30`，基尼系数 `1 - 2×0.30 = 0.40`，乘 100 得基尼指数 40。份额、比值与基尼系数只依赖收入的相对分布，与币种和单位大小无关。以上为教学假设。

| 家庭 | 收入（同一货币单位） | 累计人口份额 | 累计收入份额 |
| --- | ---: | ---: | ---: |
| A | 10 | 20% | 5% |
| B | 20 | 40% | 15% |
| C | 30 | 60% | 30% |
| D | 40 | 80% | 50% |
| E | 100 | 100% | 100% |

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-lorenz-title fig-lorenz-desc" viewBox="0 0 320 300" width="100%">
    <title id="fig-lorenz-title">假设收入分布的洛伦兹曲线</title>
    <desc id="fig-lorenz-desc">横轴为累计人口份额，纵轴为累计收入份额；虚线为 45 度完全平等线，实线为洛伦兹曲线。着色区域是 45 度线与曲线之间的楔形，其面积为 0.20（= 对角线下三角形面积 0.50 减曲线下面积 0.30），基尼系数等于楔形面积除以三角形面积：0.20 ÷ 0.50 = 0.40。曲线下面积 0.30 在正文计算，图中未着色。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="50" y1="260" x2="280" y2="260"></line>
      <line x1="50" y1="260" x2="50" y2="30"></line>
    </g>
    <polygon points="50,260 280,30 234,145 188,191 142,225.5 96,248.5 50,260" fill="var(--accent-soft)"></polygon>
    <line x1="50" y1="260" x2="280" y2="30" stroke="var(--muted)" stroke-width="1.4" stroke-dasharray="4 4"></line>
    <polyline points="50,260 96,248.5 142,225.5 188,191 234,145 280,30" fill="none" stroke="var(--accent)" stroke-width="2"></polyline>
    <g fill="var(--muted)" font-size="10" font-family="inherit">
      <text x="50" y="276" text-anchor="middle">0</text>
      <text x="165" y="276" text-anchor="middle">50%</text>
      <text x="280" y="276" text-anchor="middle">100%</text>
      <text x="43" y="263" text-anchor="end">0</text>
      <text x="43" y="148" text-anchor="end">50%</text>
      <text x="43" y="33" text-anchor="end">100%</text>
      <text x="165" y="294" text-anchor="middle">累计人口份额</text>
      <text x="14" y="145" text-anchor="middle" transform="rotate(-90 14 145)">累计收入份额</text>
    </g>
    <text x="238" y="78" fill="var(--muted)" font-size="10" font-family="inherit">45° 线</text>
    <text x="214" y="176" fill="var(--accent)" font-size="10" font-family="inherit">洛伦兹曲线</text>
  </svg>
  <figcaption>图 1：五户收入 10、20、30、40、100 的洛伦兹曲线。着色的只是 45 度线与曲线之间的楔形，其面积按顶点坐标用鞋带公式核算为 0.20；曲线下面积 0.30 与基尼系数 0.40 由正文给出（基尼 = 1 − 2×0.30 = 0.40 = 0.20 ÷ 0.50）。图中没有把曲线下区域着色，读者不必把阴影读成 0.30。图为教学假设，不是真实数据。</figcaption>
</figure>

## 常见误解

**基尼系数越高一定越穷。** 不平等与收入水平是两件事。

**收入不平等等于财富不平等。** 两者口径不同，15.5 逐字区分："Income is a flow of money received, often measured on a monthly or an annual basis. Wealth is the sum of the value of all assets, including money in bank accounts, financial investments, a pension fund, and the value of a home. In calculating wealth, one must subtract all debts"[2]；该节并逐字写 "In the United States, the wealth distribution is more unequal than the income distribution, because differences in income can accumulate over time to make even larger differences in wealth."[2]——即就美国而言财富分布比收入分布更不平等，机制是收入差距可随时间累积。"受资产价格影响"是本文补充，该节此处未谈资产价格波动。

**基尼系数 0.4 表示 40% 的人贫困。** 它是分布汇总，不是贫困率。

**只看基尼系数就够。** 还需看洛伦兹曲线、五分位与流动性。

**再分配没有成本。** 15.5 逐字把学习要点写成 "Show the tradeoff between incentives and income equality"[2]，即激励与收入平等之间存在权衡；至于"效率"与"行政能力"两项，本站取回的 15.4 与 15.5 两页正文（剥标签后）均无 functional distribution、factor share、labor share、market income、before taxes、after taxes、purchasing power、equivalence、family size、capital gains、mobility、Gini 词面，故这两词是本文的概括，不属该页表述。

<!-- kp-supplement:start -->
## 知识点精读

### 贫困

**定义**：贫困是收入或消费不足以满足基本需要，也可按能力、健康和社会排斥多维定义。

**机制**：贫困由增长、就业、教育、价格、转移支付和冲击共同决定；绝对线与相对线回答不同问题。

**例子**：例如食品价格上涨会使刚脱贫家庭重新陷入贫困，即使平均收入未变。

**边界**：贫困线选择影响人数和政策目标；自给农业、非正规就业和家庭内部不平等会使统计漏掉真实贫困。

### 不平等

**定义**：不平等是收入、财富、机会和健康等在不同人群间的差距，分为结果不平等和机会不平等。

**机制**：市场收入、税收转移、资本回报、教育和继承共同塑造分配；基尼系数、份额和流动性描述不同维度。

**例子**：例如前 10% 家庭持有大部分金融资产，资产涨价使财富差距扩大，而工资差距可能较小。

**边界**：不平等本身不是单一善恶；适度激励与过度集中都可能有害，测量受避税、实物收入和寿命影响。

### 产权

**定义**：产权是使用、收益、转让和排除他人使用资源的权利束，可由法律、习俗和合同界定。

**机制**：清晰、可执行且可转让的产权降低交易成本、鼓励投资；产权不清会导致冲突、短视和资源耗竭。

**例子**：例如农民拥有可转让土地承包权，更愿意修水利和长期投入；若随时可能被收回，投资意愿下降。

**边界**：产权不是绝对所有权；登记、执法、征收和习惯权利决定实际强度，正式产权也可能排除弱势使用者。

### 国家能力

**定义**：国家能力是国家征收、执行法律、提供公共品和维持秩序的组织与财政能力。

**机制**：能力来自税收、官僚、信息、基础设施和合法性；战争、危机和资源租金既可建设也可削弱能力。

**例子**：例如能有效征税和登记财产的国家，更有能力修路、办学和应对灾害。

**边界**：强能力不等于好结果；能力可被用于压制或寻租，问责、法治和公民参与决定方向。

### 制度

**定义**：制度是约束重复互动的正式规则、非正式规范和執行机制，影响激励、交易成本与权力分配。

**机制**：产权、契约、税收、公共品和暴力约束组合决定投资与创新；制度通过组织、路径依赖和反馈自我强化。

**例子**：例如同一技术在两国的采用速度不同，可能源于专利执行、融资渠道和官僚审批差异。

**边界**：制度不是万能解释；文化、地理、技术和外部冲击也重要，制度变量易同义反复，移植需适配本地条件。

### 发展政策和转型

**定义**：发展政策是政府为增长、减贫和结构转型采取的投资、产业、贸易、教育和制度安排。

**机制**：政策通过公共品、激励和协调影响资源分配；能力、试点、评估和退出机制决定效果，转型还需处理既得利益。

**例子**：例如东亚国家投资基础教育和出口基础设施，配合宏观稳定，形成较快增长；同样政策在别处可能因执行弱而失败。

**边界**：没有通用模板；产业选择、补贴俘获、债务和外部依赖会带来风险，成功案例也有初始条件和幸存者偏差。
### 数据与制度核对：收入分配

把“收入分配”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“收入不平等”时尤其要写明基期和折算方法。

第三是制度边界。基尼系数在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：收入分配

学习“收入分配”最容易停在定义。真正要练的是把它和“收入不平等”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“基尼系数”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，收入分配的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，收入不平等的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“收入分配”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“收入不平等”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：贫困、不平等、产权

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 贫困 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 不平等 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 产权 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（ECO-M16）

本模块登记了 6 个知识点：贫困、不平等、产权、国家能力、制度、发展政策和转型。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 贫困（关联主文：ECO-024、ECO-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 不平等（关联主文：ECO-024、ECO-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 产权（关联主文：ECO-024、ECO-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 国家能力（关联主文：ECO-024、ECO-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 制度（关联主文：ECO-024、ECO-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 发展政策和转型（关联主文：ECO-024、ECO-042）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：韩国与阿根廷：同一外部冲击下的制度分流（ECO-071）、不平等、财富核算与代际流动（ECO-072）。
- 先修：GDP 与国民经济核算（ECO-011）、就业与失业（ECO-014）。
- 相关：价格指数与通胀（ECO-013）、消费与储蓄（ECO-015）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">收入分配与不平等：机制链</title>
    <desc id="fig-batch-chain-desc">收入分配与不平等 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">收入分配与不平等：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">收入分配描述收入在家</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">庭之间的分布；五分位…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收入分配描述收入在</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">家庭之间的分布；五</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分位份额、洛伦兹曲</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">线和基尼系数衡量不</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">平等，但口径决定结…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：收入分配（incom</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">e distribution）指…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：收入分配（inc</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ome distribution</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">）指收入在要素所有</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">者、家庭或个人之间</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的分布；不平等（ine…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">五户收入 10、20、30</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">、40、100，合计…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">五户收入 10、20、</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">30、40、100，合计</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 200，均以同一货币</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单位计（本文不指定</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">币种，也不指定年份…</text>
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
  <figcaption>图 2：收入分配与不平等的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">收入分配与不平等：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">收入分配与不平等：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收入定义：市场收入、税前/税后、</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可支配收入、实物福利；不同定义不</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可直接比较。本条为本文所列（本站</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">取回的 15.4 与 15.5…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基尼系数越高一定越穷。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：收入分配与不平等的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">收入分配与不平等：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">收入分配与不平等：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收入分配描述收入在家庭之</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">间的分布；五分位份额、洛…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收入定义：市场收入、税前</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">/税后、可支配收入、实物…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基尼系数越高一定越穷。</text>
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
  <figcaption>图 4：收入分配与不平等的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-024-top10-share-5-zh-t wbf-eco-024-top10-share-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-024-top10-share-5-zh-t">最高 10% 人口收入份额：五国（2003—2022）</title>
<desc id="wbf-eco-024-top10-share-5-zh-d">世界银行收入分配数据中最高 10% 人口所占收入份额，2003—2022 年五国完整年度序列，共 20 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,183.0 62.0,180.1 82.0,144.8 102.0,159.5 122.0,144.8 142.0,165.4 162.0,177.1 182.0,177.1 202.0,168.3 222.0,168.3 242.0,153.6 262.0,180.1 282.0,156.6 302.0,165.4 322.0,159.5 342.0,141.9 362.0,130.1 382.0,133.1 402.0,112.5 422.0,115.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,144.8 62.0,165.4 82.0,183.0 102.0,194.7 122.0,115.4 142.0,100.8 162.0,118.4 182.0,89.0 202.0,94.9 222.0,94.9 242.0,109.6 262.0,118.4 282.0,103.7 302.0,124.3 322.0,127.2 342.0,100.8 362.0,156.6 382.0,165.4 402.0,153.6 422.0,162.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,100.8 62.0,112.5 82.0,136.0 102.0,133.1 122.0,153.6 142.0,130.1 162.0,138.9 182.0,115.4 202.0,109.6 222.0,109.6 242.0,124.3 262.0,136.0 282.0,127.2 302.0,121.3 322.0,100.8 342.0,124.3 362.0,127.2 382.0,118.4 402.0,115.4 422.0,141.9"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,180.1 62.0,156.6 82.0,171.2 102.0,153.6 122.0,133.1 142.0,133.1 162.0,124.3 182.0,121.3 202.0,124.3 222.0,127.2 242.0,124.3 262.0,121.3 282.0,115.4 302.0,127.2 322.0,138.9 342.0,141.9 362.0,153.6 382.0,150.7 402.0,159.5 422.0,156.6"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,91.9 62.0,56.7 82.0,97.8 102.0,109.6 122.0,109.6 142.0,118.4 162.0,127.2 182.0,127.2 202.0,136.0 222.0,141.9 242.0,138.9 262.0,147.7 282.0,174.2 302.0,162.4 322.0,194.7 342.0,180.1 362.0,206.5 382.0,215.3 402.0,215.3 422.0,206.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">28.6 % 收入</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">22.4 % 收入</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2003</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2022</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">德国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">法国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">意大利</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">西班牙</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">波兰</text>
</svg>
  <figcaption>图 5：最高 10% 人口收入份额：五国（2003—2022）。单位：% 收入；样本：2003—2022 年5国完整年度序列，共 20 个年度观测（德国、法国、意大利、西班牙、波兰）；数据来源：World Bank Open Data（SI.DST.10TH.10），见来源[12]；可复算数据表：docs/data-verification/wb-eco-024-top10-share.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-024-bottom20-share-6-zh-t wbf-eco-024-bottom20-share-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-024-bottom20-share-6-zh-t">最低 20% 人口收入份额：五国（2003—2022）</title>
<desc id="wbf-eco-024-bottom20-share-6-zh-d">世界银行收入分配数据中最低 20% 人口所占收入份额，2003—2022 年五国完整年度序列，共 20 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,56.7 62.0,62.2 82.0,78.6 102.0,73.1 122.0,67.6 142.0,62.2 162.0,67.6 182.0,67.6 202.0,62.2 222.0,78.6 242.0,78.6 262.0,84.0 282.0,89.5 302.0,95.0 322.0,95.0 342.0,95.0 362.0,105.9 382.0,111.4 402.0,133.3 422.0,149.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,78.6 62.0,67.6 82.0,56.7 102.0,62.2 122.0,84.0 142.0,95.0 162.0,105.9 182.0,105.9 202.0,100.4 222.0,95.0 242.0,89.5 262.0,89.5 282.0,95.0 302.0,89.5 322.0,84.0 342.0,89.5 362.0,100.4 382.0,89.5 402.0,105.9 422.0,100.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,160.6 62.0,149.7 82.0,155.1 102.0,149.7 122.0,138.7 142.0,149.7 162.0,160.6 182.0,177.0 202.0,177.0 222.0,182.5 242.0,188.0 262.0,188.0 282.0,204.4 302.0,193.4 322.0,198.9 342.0,193.4 362.0,182.5 382.0,182.5 402.0,171.6 422.0,155.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,133.3 62.0,149.7 82.0,144.2 102.0,160.6 122.0,160.6 142.0,166.1 162.0,182.5 182.0,182.5 202.0,198.9 222.0,193.4 242.0,215.3 262.0,215.3 282.0,209.8 302.0,209.8 322.0,188.0 342.0,188.0 362.0,188.0 382.0,198.9 402.0,177.0 422.0,166.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,127.8 62.0,215.3 82.0,177.0 102.0,155.1 122.0,133.3 142.0,127.8 162.0,127.8 182.0,127.8 202.0,127.8 222.0,127.8 242.0,133.3 262.0,127.8 282.0,122.3 302.0,89.5 322.0,73.1 342.0,78.6 362.0,56.7 382.0,56.7 402.0,56.7 422.0,62.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">8.8 % 收入</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">5.5 % 收入</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2003</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2022</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">德国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">法国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">意大利</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">西班牙</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">波兰</text>
</svg>
  <figcaption>图 6：最低 20% 人口收入份额：五国（2003—2022）。单位：% 收入；样本：2003—2022 年5国完整年度序列，共 20 个年度观测（德国、法国、意大利、西班牙、波兰）；数据来源：World Bank Open Data（SI.DST.FRST.20），见来源[13]；可复算数据表：docs/data-verification/wb-eco-024-bottom20-share.csv。</figcaption>
</figure>

## 练习

1. **概念辨别：** 哪个指标衡量不平等？A. GDP 增速；B. 基尼系数；C. CPI；D. 失业率。
2. **计算：** 五户收入 20、30、40、50、60（同一货币单位），求五分位份额、最高/最低比和基尼系数。
3. **适用条件：** 为什么基尼系数相同的两国福利可能不同？
4. 用 100 字说明《收入分配与不平等》里的核心指标，必须写出分母和单位。
5. 把“收入分配”与“收入不平等”各写成一个可观察变量，并指出二者的时间差。
6. 给“基尼系数”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《收入分配与不平等》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《收入分配与不平等》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《收入分配与不平等》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念迁移。** 把《收入分配与不平等》中“收入分配”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **来源对比。** 比较来源[1]《Principles of Economics 3e, 15.4 Income Inequality: Measurement and Causes》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
12. **来源复核（高阶）。** 在《收入分配与不平等》中，核心来源[1]《Principles of Economics 3e, 15.4 Income Inequality: Measurement and Causes》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：GDP 与国民经济核算（ECO-011）、就业与失业（ECO-014）。请结合《收入分配与不平等》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** B。 依据：收入分配（income distribution）指收入在要素所有者、家庭或个人之间的分布；不平等（inequality）是这种分布的差异程度。

**2.** 合计 200；份额为 10%、15%、20%、25%、30%；最高/最低比为 `30% ÷ 10% = 3`。洛伦兹点为 (20%,10%)、(40%,25%)、(60%,45%)、(80%,70%)、(100%,100%)，按宽 0.2 的梯形求和得曲线下面积 0.40，基尼系数 `1 - 2×0.40 = 0.20`，乘 100 得基尼指数 20。

**3.** 两国收入水平、公共服务、价格、组内分布与流动性不同；基尼系数只汇总相对分布，不衡量绝对生活水平。

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 15.4 Income Inequality: Measurement and Causes》（https://openstax.org/books/principles-economics-3e/pages/15-4-income-inequality-measurement-and-causes，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：GDP 与国民经济核算（ECO-011）、就业与失业（ECO-014）。结合本文的核心内容：收入分配（income distribution）指收入在要素所有者、家庭或个人之间的分布；不平等（inequality）是这种分布的差异程度。 作答时还应写出边界或反例：收入定义：市场收入、税前/税后、可支配收入、实物福利；不同定义不可直接比较。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-024-01"></div>

<div data-photo="PH-ECO-024-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 五分位把家庭按收入分为人数相等的五组；洛伦兹曲线把累计收入份额与累计人口份额对应；家庭结构变化和工资分布变化（技术、全球化）是收入不平等的原因之一。 2026-11-03 复取（curl 200）并逐字登记学习要点 "Measure income distribution in quintiles" 与 "Calculate and graph a Lorenz curve"；该页不出现 functional distribution／factor share／Gini／market income／purchasing power／equivalence／capital gains／mobility 等词面，因此正文的「功能性/个人分配」对照与口径清单不再挂该页。 |
| [2] OpenStax | 再分配、机会阶梯和遗产税等政策可影响收入不平等；该节还讨论平等与产出之间的权衡。 2026-11-03 逐字补三句：收入与财富的区分 "Income is a flow of money received, often measured on a monthly or an annual basis. Wealth is the sum of the value of all assets, including money in bank accounts, financial investments, a pension fund, and the value of a home. In calculating wealth, one must subtract all debts"；就美国而言财富分布更不平等 "In the United States, the wealth distribution is more unequal than the income distribution, because differences in income can accumulate over time to make even larger differences in wealth."；权衡的学习要点 "Show the tradeoff between incentives and income equality"。该页不出现 efficiency 与 administrative 词面，故「效率」「行政能力」两个词仍属本文概括。 |
| [3] World Bank | 基尼系数衡量收入分布偏离完全平等的程度；0 表示完全平等，100 表示完全不平等；数据来自世界银行贫困与不平等平台。 2026-11-03 复取：该页正文脚本渲染，本机可核逐字串为指标名 "Gini index"；定义与 0/100 端点解释按世行 WDI 元数据口径概述，不冒充逐字引用。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Gini Coefficient (No Zero Income)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Gini Coefficient”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Income Share of First Quintile”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Income Share of Second Quintile”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Adjusted net national income per capita (constant 2015 US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国收入向高收入群体集中的程度；该份额来自住户调查，受抽样、自报误差与税前税后口径影响。 |
| [13] 世界银行 | 用于展示五国低收入群体的收入份额；最低 20% 份额对调查漏报与转移支付口径尤其敏感，需与基尼系数及其他分位份额一并解读。 |

## 来源

正文中的 [1][2][3] 对应以下来源。

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "15.4 Income Inequality: Measurement and Causes." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/15-4-income-inequality-measurement-and-causes>（访问日期：2026-11-03）
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "15.5 Government Policies to Reduce Income Inequality." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/15-5-government-policies-to-reduce-income-inequality>（访问日期：2026-11-03）
3. World Bank. "Gini index." <https://data.worldbank.org/indicator/SI.POV.GINI>（访问日期：2026-11-03）
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
7. World Bank. *Gini Coefficient (No Zero Income) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/3.0.Gini_nozero>（访问日期：2026-12-19）
8. World Bank. *Gini Coefficient — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/3.0.Gini>（访问日期：2026-12-19）
9. World Bank. *Income Share of First Quintile — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/3.0.IncShr.q1>（访问日期：2026-12-19）
10. World Bank. *Income Share of Second Quintile — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/3.0.IncShr.q2>（访问日期：2026-12-19）
11. World Bank. *Adjusted net national income per capita (constant 2015 US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.NNTY.PC.KD>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator SI.DST.10TH.10: Income share held by highest 10%*. World Bank. <https://data.worldbank.org/indicator/SI.DST.10TH.10>（访问日期：2026-12-21）
13. World Bank. *World Bank Open Data indicator SI.DST.FRST.20: Income share held by lowest 20%*. World Bank. <https://data.worldbank.org/indicator/SI.DST.FRST.20>（访问日期：2026-12-21）
