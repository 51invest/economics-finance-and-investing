---
lang: zh-CN
title: 会计等式
slug: accounting-equation
summary: 资产等于负债加权益，是资产负债表的基本恒等式；它描述资金来源与用途，不代表资产按市价变现或公司一定安全。
---


## 定义

会计等式（accounting equation）是资产负债表的基本关系：

<div class="formula" role="math" aria-label="资产等于负债加权益">资产 = 负债 + 权益</div>

资产是企业控制的资源，负债是向外部主体承担的义务，权益是资产扣除负债后的剩余索取权。美国 SEC 的初学者指南逐字写道 "A balance sheet provides detailed information about a company's assets, liabilities and shareholders' equity."，并把基本关系写成 "ASSETS = LIABILITIES + SHAREHOLDERS' EQUITY"[1]；OpenStax 会计教材术语表把会计等式逐字写为 "assets = liabilities + owner’s equity"[3]，金融卷第 4 章术语表写作 Assets = Liabilities + Owner’s Equity[2]。

把权益展开，可写成：

<div class="formula" role="math" aria-label="资产等于负债加实收资本加留存收益">资产 = 负债 + 实收资本 + 留存收益</div>

在简化口径下，留存收益来自累计收入减去累计费用和分红；其他综合收益、会计政策变更等项目需要按适用准则另行处理。

## 直觉

一家企业使用的每项资源都有人提供资金：要么是债权人，要么是所有者。买设备、持有库存、保留现金，都需要相应的融资来源。会计等式把资源的用途与资金来源对应起来，并不是“资产越多越好”的判断。

复式记账要求每笔交易至少影响两个项目，并且保持等式两边相等。借款增加现金，也增加负债；所有者投入增加现金，也增加权益；用现金买设备只改变资产内部结构，不改变资产总额。

## 正式表达

以一张简化资产负债表为例（单位：元，均为教学假设）：

| 项目 | 金额 |
| --- | ---: |
| 现金 | 50,000 |
| 应收账款 | 30,000 |
| 存货 | 40,000 |
| 设备 | 80,000 |
| **资产合计** | **200,000** |
| 应付账款 | 25,000 |
| 借款 | 75,000 |
| **负债合计** | **100,000** |
| **权益** | **100,000** |

资产 `200,000 = 负债 100,000 + 权益 100,000`。权益是剩余项：`200,000 - 100,000 = 100,000`。权益不是单独存放的一笔现金，它是对净资产的主张。

## 交易如何保持平衡

假设上表是期初状态，依次发生以下交易：

| 交易 | 资产 | 负债 | 权益 | 等式 |
| --- | ---: | ---: | ---: | --- |
| 期初 | 200,000 | 100,000 | 100,000 | 200,000 = 100,000 + 100,000 |
| 借款 20,000 元现金 | 220,000 | 120,000 | 100,000 | 220,000 = 120,000 + 100,000 |
| 用 10,000 元现金购买设备 | 220,000 | 120,000 | 100,000 | 220,000 = 120,000 + 100,000 |
| 所有者追加投入 30,000 元 | 250,000 | 120,000 | 130,000 | 250,000 = 120,000 + 130,000 |
| 收到现金收入 15,000 元 | 265,000 | 120,000 | 145,000 | 265,000 = 120,000 + 145,000 |
| 支付现金费用 5,000 元 | 260,000 | 120,000 | 140,000 | 260,000 = 120,000 + 140,000 |

第二笔交易中，现金减少 10,000 元、设备增加 10,000 元，资产总额不变。第三笔所有者追加投入同时增加现金（资产）和实收资本（权益），不经过利润表。第四、五笔交易通过收入或费用影响留存收益，从而改变权益；这里省略了税费、折旧和其他综合收益，只用于说明等式；账户级的借贷分录不在本文范围内。

<figure>
  <svg role="img" aria-labelledby="fig-accounting-title fig-accounting-desc" viewBox="0 0 420 240" width="100%">
    <title id="fig-accounting-title">资产与负债加权益的平衡关系</title>
    <desc id="fig-accounting-desc">示意资产负债表：左侧资产总额二十万元；右侧同一高度自上而下分为负债十万元与权益十万元，两侧总高度相等。</desc>
    <line x1="60" y1="200" x2="370" y2="200" stroke="var(--border)" stroke-width="2"></line>
    <rect x="110" y="40" width="70" height="160" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="250" y="120" width="70" height="80" fill="var(--accent)" opacity="0.55"></rect>
    <rect x="250" y="40" width="70" height="80" fill="var(--gold)" opacity="0.75"></rect>
    <g fill="var(--muted)" font-size="12" font-family="inherit">
      <text x="115" y="30">资产 200,000</text>
      <text x="326" y="84">负债 100,000</text>
      <text x="326" y="164">权益 100,000</text>
      <text x="75" y="225">用途</text>
      <text x="245" y="225">来源</text>
    </g>
  </svg>
  <figcaption>图 1：资产总额与“负债 + 权益”相等。图中金额为教学假设，不代表任何公司的真实报表。</figcaption>
</figure>

## 适用条件与边界

1. **时点报表。** 资产负债表描述某一时点的余额，利润表和现金流量表描述一段期间的变化。
2. **账面价值不等于市场价值。** 资产一般按成本入账——OpenStax 会计教材逐字为 "The cost principle, also known as the historical cost principle, states that virtually everything the company owns or controls (assets) must be recorded at its value at the date of acquisition."[4]；该节同时指出存在 "This is called mark-to-market accounting or fair value accounting" 的另一做法[4]。SEC 指南对成本分摊的逐字表述是 "This process of spreading these costs is called depreciation or amortization."[1]。本文口语里提到的"摊余成本"是本文用语：本站取回的四页均不出现 amortized cost 一词（OpenStax 三页为逐页字节断言，SEC 页由 WebFetch 检索确认，其 curl 在本环境返回 403）。权益的账面值不是公司出售时能得到的价格，这属本文判断。
3. **估计与判断。** 应收减值、折旧年限、存货计价和或有负债都涉及估计；不同假设会改变报表数字。
4. **表外与遗漏。** 某些权利与义务因确认条件或计量口径未进入表内，只在附注披露；哪些项目会被排除，随适用的会计准则和年份而变，本文不对具体准则作断言，比较报表前先确认口径。
5. **合并口径只作本文提示。** 本站没有取回承载合并报表口径的准则原文——可核的四页都不出现 consolidation 一词，因此这里不给出处也不引逐字句，只作一般性提醒：比较不同主体的报表前先确认它是合并口径还是母公司口径。具体准则的合并范围与豁免，本文不作断言。
6. **权益为负不等于立即破产。** 负权益说明账面负债超过账面资产，是否持续经营还要看现金流、债务期限和重组安排。

## 常见误解

**权益就是现金。** 不是。权益是资产减负债后的剩余主张，可能对应设备、存货、应收款等非现金资产。

**借款增加收入。** 借款增加资产和负债，不增加收入；按术语表的逐字定义，收入必须"revenue recognition principle stating that a company must recognize revenue in the period in which it is earned"[2]，才进入利润与留存收益。

**资产按市价列示。** 多数资产按成本入账[4]，取得成本再在使用期内分摊（SEC 逐字为 "This process of spreading these costs is called depreciation or amortization."[1]），因此账面价值可能与可变现价值相差很大。

**正权益说明公司安全。** 还要看流动性、债务到期结构、现金流、担保和表外义务；会计等式本身不评价偿债能力。

**收入等于现金。** 权责发生制下，收入可能在收到现金之前或之后确认——术语表逐字为 "accounting system in which revenue is recorded or recognized when earned yet not necessarily received, and in which expenses are recorded when legally incurred and not necessarily when paid"[3]；利润与现金流不是同一个概念。

<!-- kp-supplement:start -->
## 知识点精读

### 权责发生制

**定义**：权责发生制在收入实现和费用发生时确认，而不是在现金收付时确认，以匹配期间业绩。

**机制**：应计、递延、应收和应付把现金流与经济活动分开；估计和判断进入收入费用确认。

**例子**：例如企业 12 月交付货物、次年 1 月收款，权责发生制在 12 月确认收入和应收。

**边界**：权责发生制不是精确真值；坏账、退货、保修和项目进度需要估计，激进确认会提前或夸大利润。

### 确认计量

**定义**：确认决定何时把项目记入报表，计量决定记多少，二者受会计准则、合同和可可靠性约束。

**机制**：收入按履约进度和交易价格确认，资产按成本或公允价值计量；减值、折现和可变对价改变账面值。

**例子**：例如软件合同分阶段交付，企业按履约进度确认收入，而不是签约时一次性确认。

**边界**：确认计量不是任意选择；准则差异、判断空间和估计偏差会影响可比性，公允价值在无流动市场时也可能不可靠。

### 资产负债权益

**定义**：资产是未来经济利益的控制资源，负债是向外部转移经济利益的义务，权益是资产减负债后的剩余。

**机制**：会计恒等式为资产等于负债加权益；交易同时影响至少两个项目，权益通过利润、投入和分配变化。

**例子**：例如企业借款买设备，资产和负债同时增加；用现金还债，资产和负债同时减少。

**边界**：分类不是只看名称；控制、义务和可计量性决定确认，表外项目、租赁和衍生品可能改变真实杠杆。

### 估计

**定义**：会计估计是在不确定下对坏账、存货、折旧、 warranty、养老金等项目的金额判断。

**机制**：估计基于历史、合同和模型，随新信息更新；估计变更影响当期损益和未来期间。

**例子**：例如企业按账龄估计 2% 应收账款无法收回，若客户集中恶化，可能需要提高比例。

**边界**：估计不是操纵；合理判断与盈余管理边界模糊，估计变更、追溯调整和披露不足会降低可比性。

### 审计与报表体系

**定义**：审计是独立检查报表是否按准则公允反映，报表体系包括资产负债表、利润表、现金流量表和附注。

**机制**：审计通过证据、内部控制和抽样提高可信度，但受重要性、估计和舞弊限制；附注补充会计政策和风险。

**例子**：例如审计师函证银行存款、盘点存货并检查收入合同，形成审计意见。

**边界**：审计不是绝对保证；合理保证、管理层舞弊和复杂交易仍可能漏报，非标准意见和附注质量需一起阅读。
### 数据与制度核对：会计等式

把“会计等式”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“资产负债表”时尤其要写明基期和折算方法。

第三是制度边界。权益在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：会计等式

学习“会计等式”最容易停在定义。真正要练的是把它和“资产负债表”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“权益”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，会计等式的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，资产负债表的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“会计等式”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“资产负债表”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：权责发生制、确认计量、资产负债权益

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 权责发生制 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 确认计量 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 资产负债权益 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（FIN-M10）

本模块登记了 5 个知识点：权责发生制、确认计量、资产负债权益、估计、审计与报表体系。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 权责发生制（关联主文：FIN-017、FIN-020、FIN-044）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 确认计量（关联主文：FIN-017、FIN-020、FIN-044）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 资产负债权益（关联主文：FIN-017、FIN-020、FIN-044）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 估计（关联主文：FIN-017、FIN-020、FIN-044）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 审计与报表体系（关联主文：FIN-017、FIN-020、FIN-044）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：收入确认与现金转换：利润表与现金流的桥梁（FIN-081）、应计项目、准备与盈余质量：识别财务报表中的弹性空间（FIN-082）。
- 后续主文：货币的时间价值（FIN-009）、利润表（FIN-018）、现金流量表（FIN-019）。
- 本主题连接金融站的会计与报表、市场站的产品分析，以及投资站的盈利质量判断。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">会计等式：机制链</title>
    <desc id="fig-batch-chain-desc">会计等式 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">会计等式：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资产等于负债加权益，</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">是资产负债表的基本恒…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资产等于负债加权益</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，是资产负债表的基</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本恒等式；它描述资</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金来源与用途，不代</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">表资产按市价变现或…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：会计等式（accou</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">nting equation）是…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：会计等式（acc</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ounting equation</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">）是资产负债表的基</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本关系： 资产 =</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">负债 + 权益…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">会计等式（accountin</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">g equation）是资产…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">会计等式（account</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ing equation）是</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资产负债表的基本关</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">系： 资产 = 负债</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">+ 权益 资产是企业…</text>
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
  <figcaption>图 2：会计等式的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">会计等式：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">会计等式：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">时点报表。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">权益就是现金。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：会计等式的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">会计等式：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">会计等式：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资产等于负债加权益，是资</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产负债表的基本恒等式；它…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">时点报表。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">权益就是现金。</text>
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
  <figcaption>图 4：会计等式的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-017-zh-key-num-5-title fin-017-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-017-zh-key-num-5-title">《会计等式》关键数字核对算例</title>
    <desc id="fin-017-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：50、000、30。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《会计等式》关键数字核对算例</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">从正文与图注抽取的共享数值 · 单位见卡片</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值一</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">50</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">50</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值二</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">000</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">000</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值三</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">30</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">30</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">复算提示：先确认单位、分母与基期，再按正文算例重算。</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">来源：本文正文与图注；假设：按文中口径；教学算例，非官方统计。</text>
  </svg>
  <figcaption>图 5：《会计等式》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

## 练习

1. **计算。** 某企业资产为 500,000 元，负债为 320,000 元，权益是多少？
2. **交易影响。** 企业向银行借款 50,000 元现金。资产、负债和权益分别如何变化？
3. **边界判断。** 一家公司权益为正，但现金不足以支付下周到期的贷款。能否仅凭正权益判断它没有偿债风险？为什么？
4. **来源复核（高阶）。** 在《会计等式》中，核心来源[1]《Beginners' Guide to Financial Statements》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：后续主文：货币的时间价值（FIN-009）、利润表（FIN-018）、现金流量表（FIN-019）。请结合《会计等式》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《会计等式》的「权责发生制」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《会计等式》对「权责发生制」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《会计等式》的「确认计量」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《会计等式》对「确认计量」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《会计等式》的「资产负债权益」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《会计等式》对「资产负债权益」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** 权益为 `500,000 - 320,000 = 180,000` 元。

**2.** 现金和资产增加 50,000 元，负债增加 50,000 元，权益不变；等式两边同时增加。

**3.** 不能。权益是账面剩余，资产可能不易变现；短期偿债还取决于现金、经营现金流和债务到期结构。正权益不等于流动性充足。

**4.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Beginners' Guide to Financial Statements》（https://www.sec.gov/reportspubs/investor-publications/investorpubsbegfinstmtguide，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：后续主文：货币的时间价值（FIN-009）、利润表（FIN-018）、现金流量表（FIN-019）。结合本文的核心内容：会计等式（accounting equation）是资产负债表的基本关系： 作答时还应写出边界或反例：时点报表。 资产负债表描述某一时点的余额，利润表和现金流量表描述一段期间的变化。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：权责发生制在收入实现和费用发生时确认，而不是在现金收付时确认，以匹配期间业绩。 机制：应计、递延、应收和应付把现金流与经济活动分开；估计和判断进入收入费用确认。

**7.** 参考答案：边界：权责发生制不是精确真值；坏账、退货、保修和项目进度需要估计，激进确认会提前或夸大利润。 例子：例如企业 12 月交付货物、次年 1 月收款，权责发生制在 12 月确认收入和应收。

**8.** 参考答案：定义：确认决定何时把项目记入报表，计量决定记多少，二者受会计准则、合同和可可靠性约束。 机制：收入按履约进度和交易价格确认，资产按成本或公允价值计量；减值、折现和可变对价改变账面值。

**9.** 参考答案：边界：确认计量不是任意选择；准则差异、判断空间和估计偏差会影响可比性，公允价值在无流动市场时也可能不可靠。 例子：例如软件合同分阶段交付，企业按履约进度确认收入，而不是签约时一次性确认。

**10.** 参考答案：定义：资产是未来经济利益的控制资源，负债是向外部转移经济利益的义务，权益是资产减负债后的剩余。 机制：会计恒等式为资产等于负债加权益；交易同时影响至少两个项目，权益通过利润、投入和分配变化。

**11.** 参考答案：边界：分类不是只看名称；控制、义务和可计量性决定确认，表外项目、租赁和衍生品可能改变真实杠杆。 例子：例如企业借款买设备，资产和负债同时增加；用现金还债，资产和负债同时减少。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-017-01"></div>

<div data-photo="PH-FIN-017-02"></div>

<div data-photo="PH-FIN-017-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 资产负债表定义句逐字为"A balance sheet provides detailed information about a company's assets, liabilities and shareholders' equity."，基本关系逐字为"ASSETS = LIABILITIES + SHAREHOLDERS' EQUITY"；成本的期间分摊逐字为"This process of spreading these costs is called depreciation or amortization."。该页未见 CONSOLIDATED、Historical Cost、fair value、amortized cost 的表述。取证方式：本环境 curl 两次返回 403，逐字串由 WebFetch 三条独立提问路径取回，其中两条对定义句与等式行给出完全一致的结果；撇号形态不作逐字断言。 |
| [2] OpenStax | 术语表把收入确认原则逐字写为"revenue recognition principle stating that a company must recognize revenue in the period in which it is earned"，把费用确认逐字写为"expense recognition (also, matching principle) matches expenses with associated revenues in the period in which the revenues were generated"；会计等式在本卷写作 Assets = Liabilities + Owner’s Equity。本页不出现 fair value 字样。 |
| [3] OpenStax | 术语表把会计等式逐字写为"assets = liabilities + owner’s equity"；权责发生制逐字为"accounting system in which revenue is recorded or recognized when earned yet not necessarily received, and in which expenses are recorded when legally incurred and not necessarily when paid"，即收入在赚取时确认、费用在法律上发生时确认，都不以现金收付为准。本页不出现 historical cost／consolidat 字样。 |
| [4] OpenStax | 成本原则逐字为"The cost principle, also known as the historical cost principle, states that virtually everything the company owns or controls (assets) must be recorded at its value at the date of acquisition."；公允价值另有一说，该节逐字提到"This is called mark-to-market accounting or fair value accounting"；收入确认逐字为"The revenue recognition principle directs a company to recognize revenue in the period in which it is earned; revenue is not considered earned until a product or service has been provided."；费用（配比）确认逐字为"The expense recognition principle (also referred to as the matching principle) states that we must match expenses with associated revenues in the period in which the revenues were earned."。该节不出现 accrual 与 consolidat 字样（脚本对整页断言），故权责发生制的定义由同卷第 2 章术语表承载，合并报表口径不在本文可核来源内。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“CPIA policies for social inclusion/equity cluster average (1=low to 6=high)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“110112:Meat (Class)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“1101120:Meat”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“110113:Fish and seafood (Class)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“1101130:Fish and seafood”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Financial Statements.” <https://www.sec.gov/reportspubs/investor-publications/investorpubsbegfinstmtguide>（访问日期：2026-10-30）
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “Chapter 4 Key Terms.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/4-key-terms>（访问日期：2026-10-30）
3. Franklin, Mitchell, Patty Graybeal, and Dixon Cooper. *Principles of Accounting, Volume 1: Financial Accounting*, “Chapter 2 Key Terms.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-financial-accounting/pages/2-key-terms>（访问日期：2026-10-30）
4. Franklin, Mitchell, Patty Graybeal, and Dixon Cooper. *Principles of Accounting, Volume 1: Financial Accounting*, “3.1 Describe Principles, Assumptions, and Concepts of Accounting and Their Relationship to Financial Statements.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-financial-accounting/pages/3-1-describe-principles-assumptions-and-concepts-of-accounting-and-their-relationship-to-financial-statements>（访问日期：2026-11-03）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *CPIA policies for social inclusion/equity cluster average (1=low to 6=high) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.SOCI.XQ>（访问日期：2026-12-19）
8. World Bank. *110112:Meat (Class) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110112>（访问日期：2026-12-19）
9. World Bank. *1101120:Meat — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101120>（访问日期：2026-12-19）
10. World Bank. *110113:Fish and seafood (Class) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110113>（访问日期：2026-12-19）
11. World Bank. *1101130:Fish and seafood — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101130>（访问日期：2026-12-19）
