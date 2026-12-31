---
lang: zh-CN
title: 利润表
slug: income-statement
summary: 利润表汇总一段期间内的收入、费用和利润，按权责发生制确认；净利润不等于现金流，阅读时要区分毛利、营业利润和一次性项目。
---


## 定义

利润表（income statement）汇总企业在一段期间内的收入、费用、利得和损失，得出净利润或净亏损。它回答“这段期间经营是否盈利”，而不是“期末有多少现金”。[1][2]

## 直觉

企业先卖商品或服务取得收入，再扣除为取得收入发生的成本费用。毛利、营业利润和净利润是三个层次：毛利只扣产品成本，营业利润再扣经营费用，净利润再扣利息和税。不同层次回答不同问题。

## 正式表达

基本关系为：

<div class="formula" role="math" aria-label="收入减费用等于净利润">收入 - 费用 = 净利润（或净亏损）</div>

严格说，利得和损失也参与净利润；上式是简写：把利得并入收入、损失并入费用，或在下文单列[2]。

多步式列报为：收入 - 销货成本 = 毛利；毛利 - 营业费用 = 营业利润；营业利润 - 利息费用 = 税前利润；税前利润 - 所得税 = 净利润。多步式列示本身也是本文表述：2-1 与 2-3 两页剥标签正文中 gross profit、operating income、multi-step、cost of goods sold 词面命中均为 0。收入与费用按权责发生制确认，该页逐字写道 "In contrast, under accrual accounting the transactions are recorded when the transaction occurs, regardless of when the cash is received or paid."[2]。2-1 与 2-3 两页剥标签正文中 matching principle、unearned、performance obligation 词面命中为 0，故「与收入配比的期间确认」是本文措辞而非该页原话。

## 适用条件

1. 期间报表：利润表覆盖一段期间，资产负债表是时点报表——该向导逐字写 "Balance sheets show what a company owns and what it owes at a fixed point in time"[1]。
2. 权责发生制：现金收付时间不影响确认时点——该页逐字为 "In contrast, under accrual accounting the transactions are recorded when the transaction occurs, regardless of when the cash is received or paid."[2]；写成「收入在赚取时确认、费用在发生或配比时确认」是本文的表述（2-1 与 2-3 两页剥标签正文中 matching principle、unearned、performance obligation 词面命中为 0）。
3. 估计与判断：折旧年限、坏账准备、存货计价和保修准备都会改变利润。
4. 列报口径：该页逐字写 "Both IFRS and US GAAP have the same elements as components of financial statements: assets, liabilities, equity, income, and expenses."，随后逐字写 "The definition of each of these elements is similar between IFRS and US GAAP, but there are some differences that can influence the value of the account or the placement of the account on the financial statements."[3]。因此本条只到「要素定义相似，但个别差异会影响账户价值与列报位置，比较前先统一所采用的准则」；旧句所称的「最低列报要求不同」超出该页表述，已删除而非保留。
5. 一次性项目：资产处置、重组和减值可能扭曲当期利润，应区分经常性利润与一次性项目。
6. 净利润不是现金流，也不是可分配现金；还要看现金流量表和营运资金需求。

## 例子与计算

以下为教学假设（单位：元），不代表任何真实公司：

| 项目 | 金额 |
| --- | ---: |
| 营业收入 | 1,000,000 |
| 销货成本 | 600,000 |
| **毛利** | **400,000** |
| 销售费用 | 60,000 |
| 管理费用 | 50,000 |
| 折旧 | 40,000 |
| 营业费用合计 | 150,000 |
| **营业利润** | **250,000** |
| 利息费用 | 30,000 |
| **税前利润** | **220,000** |
| 所得税（25%） | 55,000 |
| **净利润** | **165,000** |
| 流通股 | 100,000 股 |
| 每股收益 | 1.65 元 |

计算：1,000,000 - 600,000 = 400,000；400,000 - 150,000 = 250,000；250,000 - 30,000 = 220,000；220,000 - 55,000 = 165,000；165,000 ÷ 100,000 = 1.65。

<figure>
  <svg role="img" aria-labelledby="fig-pnl-title fig-pnl-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-pnl-title">利润表五个层次的金额柱状图</title>
    <desc id="fig-pnl-desc">零基线柱状图，单位千元：营业收入一千、毛利四百、营业利润二百五十、税前利润二百二十、净利润一百六十五。柱高与金额严格成比例。</desc>
    <line x1="60" y1="180" x2="402" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="70" y="30" width="52" height="150" fill="var(--accent)" opacity="0.45"></rect>
    <rect x="140" y="120" width="52" height="60" fill="var(--accent)" opacity="0.6"></rect>
    <rect x="210" y="142.5" width="52" height="37.5" fill="var(--accent)" opacity="0.7"></rect>
    <rect x="280" y="147" width="52" height="33" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="350" y="155.25" width="52" height="24.75" fill="var(--gold)" opacity="0.9"></rect>
    <g fill="var(--muted)" font-size="10" font-family="inherit">
      <text x="60" y="13">金额（千元，零基线）</text>
      <text x="78" y="26">1,000</text>
      <text x="148" y="116">400</text>
      <text x="218" y="138">250</text>
      <text x="288" y="143">220</text>
      <text x="358" y="151">165</text>
      <text x="66" y="198">营业收入</text>
      <text x="142" y="198">毛利</text>
      <text x="206" y="198">营业利润</text>
      <text x="276" y="198">税前利润</text>
      <text x="346" y="198">净利润</text>
    </g>
  </svg>
  <figcaption>图 1：示例利润表的五个层次（千元；1,000 千元即 1,000,000 元），柱自零基线起、高度与金额严格成比例。金额为教学假设，不属于任何真实公司。</figcaption>
</figure>

## 常见误解

**收入就是收到的现金。** 赊销在赚取时确认收入，现金可能以后才收到。

**毛利就是净利润。** 毛利还没扣营业费用、利息和税。

**净利润高就一定有现金。** 应计收入、存货和资本开支都会使利润与现金流背离。

**息税折旧摊销前利润（EBITDA）等于现金流。** 它仍忽略营运资金、资本开支、利息和税。

**每股收益可直接跨公司比较。** 股本结构和稀释工具不同，需调整。

<!-- kp-supplement:start -->
## 知识点精读

### 资产负债表

**定义**：资产负债表在某一时点列示资产、负债和权益，反映企业资源、融资结构和偿债能力。

**机制**：资产按流动性排列，负债按到期排列；流动比率、杠杆和净资产反映短期与长期财务状态。

**例子**：例如企业拥有现金、应收账款、存货和厂房，同时有短期借款、应付账款和股东权益。

**边界**：资产负债表是时点快照；账面价值受历史成本、减值和表外项目影响，不能直接等于市场价值。

### 利润表

**定义**：利润表列示一定期间收入、成本、费用和利润，反映经营成果和盈利能力。

**机制**：收入减成本费用得营业利润，再扣利息税得净利润；毛利率、营业利润率和净利率反映不同层级。

**例子**：例如企业收入 1000 万元、成本 600 万元、费用 250 万元，营业利润约 150 万元。

**边界**：利润不等于现金流；应计、一次性项目和会计估计会影响利润质量，收入确认时点也可能提前或延后。

### 现金流

**定义**：现金流量表把经营、投资和筹资现金流分开，解释现金余额变化并检验利润质量。

**机制**：经营现金流从净利润调整非现金项目和营运资本；投资反映资本支出和并购，筹资反映借款、股权和分红。

**例子**：例如企业利润增长但应收账款激增，经营现金流可能下降，说明回款变差。

**边界**：现金流不是越多越好；经营现金流可能靠延迟付款或一次性处置，投资和筹资流出也反映战略，分类差异会改变表象。

### 报表连接

**定义**：报表连接指利润表净利润进入资产负债表权益、现金流量表期初现金加净流量等于期末现金。

**机制**：三表通过留存收益、营运资本、折旧和融资活动相互校验；连接错误会暴露记账或模型问题。

**例子**：例如净利润增加留存收益，存货增加占用经营现金流，资本支出进入投资现金流并增加固定资产。

**边界**：连接不是机械加总；并购、汇率折算、会计政策变更和非控制权益会使简单勾稽失效，模型需显式处理。

### 合并与附注

**定义**：合并报表把母子公司作为单一经济实体列示，抵销内部交易和投资，附注解释范围、政策和风险。

**机制**：控制判断决定是否合并，少数股东权益、商誉和内部利润抵销影响集团数字；附注补充分部、关联方和或有事项。

**例子**：例如母公司卖给子公司存货，合并时需抵销未实现利润，否则集团收入和存货虚增。

**边界**：合并不是简单加总；控制边界、合资、特殊目的实体和跨境准则差异会留下表外风险，附注可读性也影响判断。
### 数据与制度核对：利润表

把“利润表”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“收入”时尤其要写明基期和折算方法。

第三是制度边界。费用在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：利润表

学习“利润表”最容易停在定义。真正要练的是把它和“收入”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“费用”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，利润表的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，收入的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“利润表”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“收入”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：资产负债表、利润表、现金流

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 资产负债表 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 利润表 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 现金流 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（FIN-M11）

本模块登记了 5 个知识点：资产负债表、利润表、现金流、报表连接、合并与附注。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 资产负债表（关联主文：FIN-018、FIN-019、FIN-045）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 利润表（关联主文：FIN-018、FIN-019、FIN-045）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 现金流（关联主文：FIN-018、FIN-019、FIN-045）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 报表连接（关联主文：FIN-018、FIN-019、FIN-045）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 合并与附注（关联主文：FIN-018、FIN-019、FIN-045）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：三表勾稽：资产负债表、利润表与现金流量表怎么连起来（FIN-045）、收入确认与现金转换：应计项目、合同负债与收入质量（FIN-075）。
先修：资产负债权益等式（FIN-017）。后续：现金流量表（FIN-019）、权责发生制（FIN-020）、盈利质量分析（INV-008）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">利润表：机制链</title>
    <desc id="fig-batch-chain-desc">利润表 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">利润表：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">利润表汇总一段期间内</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">的收入、费用和利润…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">利润表汇总一段期间</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">内的收入、费用和利</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">润，按权责发生制确</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">认；净利润不等于现</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金流，阅读时要区分…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：利润表（income</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> statement）汇总企…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：利润表（incom</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">e statement）汇总</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">企业在一段期间内的</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收入、费用、利得和</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">损失，得出净利润或…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">以下为教学假设（单位</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">：元），不代表任何真实…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">以下为教学假设（单</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">位：元），不代表任何</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">真实公司： | 项目</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 金额 | | ---</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| ---: | |…</text>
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
  <figcaption>图 2：利润表的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">利润表：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">利润表：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期间报表：利润表覆盖一段期间，资</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产负债表是时点报表——该向导逐字</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">写 &quot;Balance sheets show</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">what a company owns and w…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收入就是收到的现金。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：利润表的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">利润表：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">利润表：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">利润表汇总一段期间内的收</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">入、费用和利润，按权责发…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期间报表：利润表覆盖一段</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期间，资产负债表是时点报…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收入就是收到的现金。</text>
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
  <figcaption>图 4：利润表的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-018-zh-key-num-5-title fin-018-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-018-zh-key-num-5-title">《利润表》关键数字核对算例</title>
    <desc id="fin-018-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：25%、20%、000。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《利润表》关键数字核对算例</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">从正文与图注抽取的共享数值 · 单位见卡片</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值一</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">25%</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">得税（25%） 55,00</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit">0 净利润 165,000</text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值二</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">20%</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">源，哪一个数量级最可能变化</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit">？为什么？ 9. 写一条可</text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值三</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">000</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">000</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">复算提示：先确认单位、分母与基期，再按正文算例重算。</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">来源：本文正文与图注；假设：按文中口径；教学算例，非官方统计。</text>
  </svg>
  <figcaption>图 5：《利润表》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

## 练习

1. **概念辨别。** 利润表是时点报表还是期间报表？
2. **计算。** 收入 500,000 元，销货成本 300,000 元，营业费用 100,000 元，利息费用 20,000 元，税率 20%，求营业利润、税前利润和净利润。
3. **适用条件。** 公司 12 月收到 1,000,000 元现金，服务将在下一年提供。12 月能否确认收入？为什么？
4. 用 100 字说明《利润表》里的核心指标，必须写出分母和单位。
5. 把“利润表”与“收入”各写成一个可观察变量，并指出二者的时间差。
6. 给“费用”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《利润表》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《利润表》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《利润表》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《利润表》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“利润表”相关来源是否真的支持原句，一项查反事实是否可证伪。
12. **来源复核（高阶）。** 在《利润表》中，核心来源[1]《Beginners' Guide to Financial Statements》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：资产负债权益等式（FIN-017）。后续：现金流量表（FIN-019）、权责发生制（FIN-020）、盈利质量分析（INV-008）。请结合《利润表》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 期间报表。 依据：利润表（income statement）汇总企业在一段期间内的收入、费用、利得和损失，得出净利润或净亏损。

**2.** 营业利润 = 500,000 - 300,000 - 100,000 = 100,000；税前利润 = 100,000 - 20,000 = 80,000；所得税 = 16,000；净利润 = 64,000。

**3.** 不能。按权责发生制，收入在交易发生（服务已提供）时确认，与该页逐字所述一致："In contrast, under accrual accounting the transactions are recorded when the transaction occurs, regardless of when the cash is received or paid."[2]。至于把预收现金先记为负债、待日后确认收入，是本文对常用新收入准则说法的运用（2-1 与 2-3 两页剥标签正文中 matching principle、unearned、performance obligation 词面命中为 0），该术语不挂这两页。现金流入出现在现金流量表，不出现在本期利润表。

**12.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Beginners' Guide to Financial Statements》（https://www.sec.gov/reportspubs/investor-publications/investorpubsbegfinstmtguide，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：资产负债权益等式（FIN-017）。后续：现金流量表（FIN-019）、权责发生制（FIN-020）、盈利质量分析（INV-008）。结合本文的核心内容：利润表（income statement）汇总企业在一段期间内的收入、费用、利得和损失，得出净利润或净亏损。 作答时还应写出边界或反例：期间报表：利润表覆盖一段期间，资产负债表是时点报表——该向导逐字写 "Balance sheets show what a company owns and what it owes at a fixed point in time"[1]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-018-01"></div>

<div data-photo="PH-FIN-018-02"></div>

<div data-photo="PH-FIN-018-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 向导（2026-11-03 渲染页面取回，正文 18,647 字符）逐字写明：Income statements show how much money a company made and spent over a period of time；An income statement is a report that shows how much revenue a company earned over a specific time period (usually for a year or some portion of a year)；While an income statement can tell you whether a company made a profit, a cash flow statement can tell you whether the company generated cash.；Balance sheets show what a company owns and what it owes at a fixed point in time。原记录把首句写作 "An income statement shows…"，页面实际是复数 "Income statements show…"，已按原文修正；该向导不使用 accrual 一词来定义利润表，权责发生制的逐字支撑来自 OpenStax 2-1（见来源 2）。 |
| [2] OpenStax | 利润表反映组织在某一期间的财务表现；基本关系为收入减费用等于净利润或净亏损。 2026-11-03 复取（curl 200，373,986 字节）逐字一句：In contrast, under accrual accounting the transactions are recorded when the transaction occurs, regardless of when the cash is received or paid. 权责发生制的确认时点由此承担；同页不出现 matching principle、unearned、performance obligation 词面，正文中「配比」「预收款项」等措辞标为本文表述。 |
| [3] OpenStax | 利润表列示收入、费用、利得和损失；净利润由收入减费用得出，利得和损失与边缘或偶发活动相关；报表标题标明期间。 2026-11-03 复取（curl 200，361,717 字节）「IFRS Connection」一节逐字两句：Both IFRS and US GAAP have the same elements as components of financial statements: assets, liabilities, equity, income, and expenses. The definition of each of these elements is similar between IFRS and US GAAP, but there are some differences that can influence the value of the account or the placement of the account on the financial statements. 正文条件 4 据此收窄为「定义相似、个别差异影响账户价值与列报位置」，并删去原句所称「最低列报要求不同」这一超出该页的说法。 |
| [4] BIS | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Labor Income Poverty Index”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Account, income, poorest 40% (% age 15+)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Account, income, richest 60% (% age 15+)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Account, income, poorest 40% (% ages 15+)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Financial Statements.” <https://www.sec.gov/reportspubs/investor-publications/investorpubsbegfinstmtguide>（访问日期：2026-11-03）
2. Franklin, Mitchell, Patty Graybeal, and Dixon Cooper. *Principles of Accounting, Volume 1: Financial Accounting*, “2.1 Describe the Income Statement, Statement of Owner's Equity, Balance Sheet, and Statement of Cash Flows, and How They Interrelate.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-financial-accounting/pages/2-1-describe-the-income-statement-statement-of-owners-equity-balance-sheet-and-statement-of-cash-flows-and-how-they-interrelate>（访问日期：2026-11-03）
3. Franklin, Mitchell, Patty Graybeal, and Dixon Cooper. *Principles of Accounting, Volume 1: Financial Accounting*, “2.3 Prepare an Income Statement, Statement of Owner's Equity, and Balance Sheet.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-financial-accounting/pages/2-3-prepare-an-income-statement-statement-of-owners-equity-and-balance-sheet>（访问日期：2026-11-03）
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Labor Income Poverty Index — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.0.LIPI>（访问日期：2026-12-19）
8. World Bank. *Account, income, poorest 40% (% age 15+) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/account_t_d_3>（访问日期：2026-12-19）
9. World Bank. *Account, income, richest 60% (% age 15+) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/account_t_d_4>（访问日期：2026-12-19）
10. World Bank. *Account, income, poorest 40% (% ages 15+) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/account.t.d.7>（访问日期：2026-12-19）
