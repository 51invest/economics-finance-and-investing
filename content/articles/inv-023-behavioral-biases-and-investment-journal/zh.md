---
lang: zh-CN
title: 行为偏差与投资日志
slug: behavioral-biases-and-investment-journal
summary: 用 30 笔假设决策的投资日志，示范如何记录事前理由、失效条件和偏差标签，并用遵守率、持有期差和结果差复盘，而不是用盈亏评价决策质量。
---


## 问题与输出

行为偏差是系统性的判断或偏好错误；投资日志把决策发生时的信息、理由和预期固定下来，供事后核对。输出是一份可检索的记录、偏差标签和过程指标（遵守率、持有期差、违规占比），不是心理诊断，也不保证收益。

## 输入与数据要求

需要交易流水、决策时点、价格、仓位、事前理由、预期收益与期限、失效条件、信心评分、信息来源、情绪状态和规则检查。示例为假设的 12 个月、30 笔已平仓决策：21 笔符合事先规则（遵守率 70%），9 笔超出单仓上限或临时加仓；盈利持仓平均持有 21 天，亏损持仓平均 56 天；守规交易平均收益 `+1.8%`，违规交易 `-4.2%`。

## 假设

理由由投资者自报，可能不完整；记录行为本身会改变决策；样本只用于演示统计口径；不假设偏差可以被消除；所有数字为教学假设。本文用到的偏差标签中，处置效应与损失厌恶由所列来源支持；交易前清单里的锚定、确认、从众与错失恐惧只是常用标签，本文未逐条附来源。

## 步骤

1. 交易前记录：日期、标的、方向、数量、决策价、理由、预期收益与期限、失效条件、信心 1–5，以及偏差清单（锚定、确认、损失厌恶、从众、错失恐惧）。
2. 交易前做规则检查：单仓上限、行业上限、现金缓冲、冷却期；不通过则写明例外理由。
3. 成交后补记成交价、滑点与费用。
4. 平仓后按固定间隔复盘：结果、过程是否遵守规则、当时可知道的信息、偏差标签；把“运气好但过程差”和“过程好但结果差”分开。
5. 汇总：遵守率 `21/30 = 70%`；持有期差 `56-21 = 35` 天；结果差 `1.8%-(-4.2%) = 6.0` 个百分点；违规占比 `9/30 = 30%`。
6. 把高频偏差转成规则：例如对“新闻驱动”加 24 小时冷却期，对亏损加仓要求书面失效条件。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-023-chain-title fig-inv-023-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-023-chain-title">INV-023：三段判断链</title>
    <desc id="fig-inv-023-chain-desc">交易前：理由、失效条件、信心；定期复盘：过程与结果分开；转成规则：高频偏差变约束</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">交易前</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">理由、失效条件、信心</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">定期复盘</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">过程与结果分开</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">转成规则</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">高频偏差变约束</text>
  </svg>
  <figcaption>图 1：INV-023的三段判断链——交易前 → 定期复盘 → 转成规则。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 结果解读

35 天的持有期差符合处置效应的方向：赢家过早卖出、输家持有过久；6.0 个百分点的结果差只是描述，不是因果，因为违规交易可能集中在高波动标的。日志的价值在于留下“当时怎么想”，减少事后偏差，即知道结果会让人高估事件事前的可预测性；该定义与研究脉络见历史类比与事后偏差主文（HIS-002），此处不重复展开。日志不能证明某条规则有效，除非样本足够、规则事先固定并做样本外检验。

该诺贝尔讲座区分规范模型与描述模型，并说明前景理论中的损失厌恶、参照点依赖与框架效应[2]。

## 失败条件

- 事后补写理由，按结果改写记忆；
- 字段过多，无法坚持；
- 只记盈亏，不记理由和失效条件；
- 把成功归因于能力，把失败归因于运气；
- 用 30 笔样本证明偏差或规则有效；
- 日志含账户敏感信息却未妥善保管；
- 只记录交易，不安排固定复盘；
- 复盘时改变评价标准。

## 验证

用券商流水核对日期、价格和数量；让第二人按同一编码表抽查 10 条；比较日志与年初规则；每季度重算遵守率和持有期差；把决策质量与结果分开评分；对规则做前瞻性小规模测试。

## 复现

`遵守率=守规笔数/总笔数`；`持有期差=亏损平均持有天数-盈利平均持有天数`；`结果差=守规平均收益-违规平均收益`。示例：`21/30=70%`；`56-21=35` 天；`1.8%-(-4.2%)=6.0` 个百分点。

<!-- kp-supplement:start -->
## 知识点精读

### 过度自信

**定义**：过度自信是高估自己判断准确度、知识或控制力的倾向，表现为过度交易、集中持仓和低估风险。

**机制**：过度自信来自成功归因、信息过载和性别文化等因素；在投资中会提高成本、降低分散和忽视反面证据。

**例子**：例如投资者连续几次盈利后加大杠杆、集中一只股票，低估回撤概率。

**边界**：自信不是能力；过度自信难以自察，成功可能是运气，市场反馈滞后，纠正需要外部流程和记录而非意志。

### 损失厌恶

**定义**：损失厌恶是同等金额的损失带来的痛苦大于收益带来的快乐，导致不愿止损、过早止盈和风险偏好反转。

**机制**：损失厌恶受参照点、框架和情绪影响；在投资中会持有亏损资产、追逐回本和回避合理风险。

**例子**：例如股票跌破买入价后拒绝卖出，期待回本，反而扩大损失。

**边界**：损失厌恶不是简单胆小；它会造成处置效应和风险决策扭曲，参照点可以改变，过度止损也会卖在低点。

### 羊群

**定义**：羊群是从众跟随大多数人的投资行为，源于社会证明、信息不对称、职业压力和害怕错过。

**机制**：羊群推动资金流、放大趋势和泡沫，也在危机中加速抛售；机构和个人都可能从众。

**例子**：例如社交媒体热议某资产，投资者因 FOMO 集中买入，价格短期偏离。

**边界**：羊群不是总是错误；群体可提供信息，但同质化和回音室会隐藏风险，跟随者常在最拥挤时进入。

### 叙事

**定义**：叙事是用故事、因果和身份解释价格和市场，影响预期、注意力和资金流。

**机制**：叙事通过简化复杂信息、提供社会认同和情感共鸣传播；强叙事可长期偏离基本面。

**例子**：例如“这次不同”或“新经济”故事让投资者忽略盈利和估值。

**边界**：叙事不是证据；故事可选择数据、忽略反例并自我强化，破裂时价格剧烈反转，叙事也会被政策或现实打断。

### 清单

**定义**：清单是把关键步骤、风险和问题固定成可重复检查的列表，减少遗漏和情绪干扰。

**机制**：投资清单可覆盖论点、估值、风险、流动性、利益冲突和退出；简洁、可执行和定期更新是关键。

**例子**：例如买入前检查：现金流是否支持、最坏情景、仓位、退出条件。

**边界**：清单不是万能；过长会形式化，项目过时会漏新风险，打勾也可能替代思考，需培训和复盘。

### 日志和复盘

**定义**：日志记录投资理由、假设、情绪和结果，复盘比较预期与实际并提炼可改进的规则。

**机制**：日志应包含决策时点、信息、仓位和退出条件；复盘区分过程质量与结果，避免后见之明。

**例子**：例如记录“买入因现金流改善”，三个月后复盘现金流是否符合，而非只看涨跌。

**边界**：日志不是形式；选择性记录、结果导向和防御性归因会破坏学习，复盘也需要诚实和外部反馈。
### 数据与制度核对：行为偏差

把“行为偏差”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“处置效应”时尤其要写明基期和折算方法。

第三是制度边界。过度自信在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：行为偏差

学习“行为偏差”最容易停在定义。真正要练的是把它和“处置效应”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“过度自信”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，行为偏差的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，处置效应的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“行为偏差”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“处置效应”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：过度自信、损失厌恶、羊群

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 过度自信 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 损失厌恶 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 羊群 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（INV-M14）

本模块登记了 6 个知识点：过度自信、损失厌恶、羊群、叙事、清单、日志和复盘。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 过度自信（关联主文：INV-023、INV-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 损失厌恶（关联主文：INV-023、INV-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 羊群（关联主文：INV-023、INV-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 叙事（关联主文：INV-023、INV-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 清单（关联主文：INV-023、INV-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 日志和复盘（关联主文：INV-023、INV-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：投资日志的实证：记录、复盘与决策改进（INV-048）、损失厌恶与处置效应：为什么会卖盈持亏（INV-076）、行为事前验尸与投资日志：把偏差写进流程（INV-087）。
- 必需先修：写一份投资目标与约束（INV-001）。
- 相关与推荐阅读：写一份投资目标与约束（INV-001）、实际收益与购买力（INV-003）、绩效评价与归因（INV-021）、历史类比与事后偏差（HIS-002）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">行为偏差与投资日志：机制链</title>
    <desc id="fig-batch-chain-desc">行为偏差与投资日志 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">行为偏差与投资日志：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用 30 笔假设决策的</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">投资日志，示范如何记…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用 30 笔假设决策</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的投资日志，示范如</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">何记录事前理由、失</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">效前提和偏差标签，</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">并用遵守率、持有期…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：行为偏差</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">是系统性的判断或偏好…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：行为偏</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">差是系统性的判断或</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">偏好错误；投资日志</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把决策发生时的信息</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、理由和预期固定下…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">需要交易流水、决策时</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">点、价格、仓位、事前…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">需要交易流水、决策</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">时点、价格、仓位、</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">事前理由、预期收益</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与期限、失效前提、</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">信心评分、信息来源…</text>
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
  <figcaption>图 2：行为偏差与投资日志的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">行为偏差与投资日志：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">行为偏差与投资日志：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">事后补写理由，按结果改写记忆；</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">字段过多，无法坚持；</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">只记盈亏，不记理由和失效条件；</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把成功归因于能力，把失败归因于运…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：写一份投资目标与约束（I</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">NV-001）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：行为偏差与投资日志的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">行为偏差与投资日志：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">行为偏差与投资日志：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用 30 笔假设决策的投资</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">日志，示范如何记录事前理…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">事后补写理由，按结果改写</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">记忆； 字段过多，无法坚持…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：写一份投资目标与约束（INV-0</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">01）。</text>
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
  <figcaption>图 4：行为偏差与投资日志的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **计算。** 遵守率和违规占比各是多少？
2. **解释。** 35 天持有期差可能反映什么偏差？
3. **判断。** 能否用 6.0 个百分点结果差证明守规带来更高收益？
4. 用 100 字说明《行为偏差与投资日志》里的核心指标，必须写出分母和单位。
5. 把“行为偏差”与“处置效应”各写成一个可观察变量，并指出二者的时间差。
6. 给“过度自信”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《行为偏差与投资日志》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《行为偏差与投资日志》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《行为偏差与投资日志》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《行为偏差与投资日志》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. **反事实演算。** 从《行为偏差与投资日志》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《行为偏差与投资日志》中，核心来源[1]《The Behavior of Individual Investors》（Handbook of the Economics of Finance, E…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：写一份投资目标与约束（INV-001）。请结合《行为偏差与投资日志》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** `70%` 与 `30%`。

**2.** 处置效应：过早卖出赢家、过久持有输家；也可能来自标的风险差异 [1]。

**3.** 不能；样本小、非随机，且未控制标的与市场环境。

**12.** 参考答案：来源[1]为 Handbook of the Economics of Finance, Elsevier 的《The Behavior of Individual Investors》（https://faculty.haas.berkeley.edu/odean/papers%20current%20versions/behavior%20of%20individual%20investors.pdf，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：写一份投资目标与约束（INV-001）。结合本文的核心内容：例子：例如投资者连续几次盈利后加大杠杆、集中一只股票，低估回撤概率。 作答时还应写出边界或反例：例子：例如投资者连续几次盈利后加大杠杆、集中一只股票，低估回撤概率。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[3][4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-023-01"></div>

<div data-photo="PH-INV-023-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Handbook of the Economics of Finance, Elsevier | 该章综述指出过度自信与过度交易相关、交易成本会侵蚀净收益，并记录处置效应（过早卖出赢家、过久持有输家）和注意力驱动的买入行为。 |
| [2] Nobel Prize Outreach | 该讲座区分规范模型与描述模型，说明前景理论中的损失厌恶、参照点依赖和框架效应。 |
| [3] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [4] CFA Institute | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to total education, ADPP (Humana People to People) to Guinea Bissau (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, GIZ to Kyrgyzstan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, Belgium to Cambodia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, AusAID to Laos (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Brad M. Barber and Terrance Odean. “The Behavior of Individual Investors.” Handbook of the Economics of Finance. <https://faculty.haas.berkeley.edu/odean/papers%20current%20versions/behavior%20of%20individual%20investors.pdf>（访问日期：2026-10-30）
2. Daniel Kahneman. “Maps of Bounded Rationality.” Nobel Prize Lecture, 2002. <https://www.nobelprize.org/prizes/economic-sciences/2002/kahneman/lecture/>（访问日期：2026-10-30）
3. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
4. CFA Institute. *Research and standards*. CFA Institute. <https://www.cfainstitute.org/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *International aid disbursed to total education, ADPP (Humana People to People) to Guinea Bissau (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_GNB.TOTA.AID.ADPP.HUM>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, GIZ to Kyrgyzstan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_KGZ.TOTA.AID.ADPP.GIZ>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, Belgium to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_KHM.TOTA.AID.BEL>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, AusAID to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_LAO.TOTA.AID.AUS>（访问日期：2026-12-19）
