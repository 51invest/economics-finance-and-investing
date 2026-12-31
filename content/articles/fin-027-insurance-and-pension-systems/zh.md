---
lang: zh-CN
title: "保险与养老制度"
slug: insurance-and-pension-systems
summary: "保险与养老都是跨期风险安排：前者把不确定的个体损失汇成可定价的池子，后者把工作期的收入转移到退休期。"
---


## 定义

**保险**（insurance）通过把许多个体的不确定损失汇入一个池子，用保费换取对特定风险的赔付；**养老制度**（pension systems）则把工作期的收入跨期转移到退休期，并通过缴费、投资与给付规则分配长寿风险与投资风险[4]。常见寿险包括定期、终身、万能、指数型与变额结构，保费、现金价值和保证因产品而异[1]。两者都是跨期风险安排，但保险偏重“事件风险”，养老金偏重“寿命与收入风险”。

## 直觉

假设 1,000 人每人每年发生一次 10 万元损失的概率是 1%。没有人能确定自己会不会出事，但池子知道平均约有 10 人出事，总损失约 100 万元。若每人缴 1,000 元，刚好覆盖期望损失；再加上运营费用与风险缓冲，就是保费的雏形。

## 正式表达

### 风险共担

**风险共担**（risk pooling）把独立或弱相关的风险合并，使总损失的相对波动下降。池子越大、风险越独立，平均损失越稳定；但传染病、地震等系统性风险无法靠 pooling 消除，需要再保险、资本或公共救助。

### 保险定价直觉

保费通常由三部分组成：**期望损失**（expected loss）、**风险附加**（risk loading）与**费用**（expenses）。期望损失 = 出险概率 × 平均损失；风险附加补偿资本承担的尾部风险；费用覆盖获客、核保、理赔与合规。

### 准备金

**准备金**（reserves）是保险公司为已发生或预期赔付持有的负债与资产。准备金估计依赖发生率、赔付周期、折现率与费用假设；假设变化会显著改变偿付能力。

### 再保险

**再保险**（reinsurance）把部分风险转移给另一家保险公司，常见形式包括比例再保险与超额赔款再保险。它降低原保险人的尾部风险，但增加交易对手风险与成本；分出保险人应把再保险安排纳入资本充足与风险管理评估[3]。

### 养老金制度与负债

养老金分为**现收现付**（pay-as-you-go）与**基金积累**（funded）两类；给付方式分为**确定给付**（defined benefit）与**确定缴费**（defined contribution）。现收现付把当期缴费付给当期退休者，风险在代际间分配；基金积累把缴费投资起来，风险在个人账户内分配[4]。养老金负债要写清折现率、死亡率、工资增长与给付指数化假设。以美国为例，税收优惠退休计划包括 IRA、401(k)、SEP 与 SIMPLE，规定最低提款一般从 73 岁开始[2]；具体规则与限额按计划类型和年度确定。

## 适用条件

1. 风险池的有效性依赖风险独立性与参保基数；系统性风险与逆向选择会破坏 pooling。
2. 保费计算依赖可靠的损失数据；数据缺失或样本偏差会低估期望损失。
3. 准备金与偿付能力评估对折现率、死亡率与费用假设敏感；假设必须披露并做敏感性分析。
4. 养老金可持续性依赖人口、生产率、缴费率与给付规则；单一情景预测不能当作保证。

## 例子与计算

假设 1,000 名被保险人，每人一年内出险概率 1%，平均损失 100,000 元；每人费用 150 元，风险附加 100 元。数字为本文教学假设。

| 项目 | 计算 | 金额（元/人） |
| --- | --- | ---: |
| 期望损失 | 1% × 100,000 | 1,000 |
| 费用 | 给定 | 150 |
| 风险附加 | 给定 | 100 |
| 毛保费 | 1,000 + 150 + 100 | 1,250 |

总保费收入为 125 万元，期望赔付为 100 万元，费用为 15 万元，风险附加为 10 万元。若实际出险率达到 1.5%，赔付升至 150 万元，比期望赔付多 50 万元。125 万元保费先支付 15 万元费用，剩 110 万元可用于赔付；其中 10 万元风险附加吸收 10 万元额外赔付，仍缺 40 万元——这正是资本与再保险存在的理由。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fin-027-chain-title fig-fin-027-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-fin-027-chain-title">保险与养老制度：三段判断链</title>
    <desc id="fig-fin-027-chain-desc">期望损失：保费的第一块是平均赔付；风险附加与费用：尾部风险、资本占用与运营成本加进来；准备金、再保险与养老金：跨期与长寿风险被分散</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">期望损失</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">保费的第一块是平均赔付</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">风险附加与费用</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">尾部风险、资本占用与运营成本加进来</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">准备金、再保险与养老金</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">跨期与长寿风险被分散</text>
  </svg>
  <figcaption>图 1：保险与养老制度的三段判断链——期望损失 → 风险附加与费用 → 准备金、再保险与养老金。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 常见误解

**保险就是把钱存起来。** 保险的核心是风险共担与定价，不是储蓄；没有池子与承保，单纯存钱无法应对低概率大损失。

**养老金只要收益率高就能持续。** 可持续性还取决于人口结构、缴费基数、给付承诺与折现假设；高收益伴随高风险，不能替代制度改革。

<!-- kp-supplement:start -->
## 知识点精读

### 风险共担

**定义**：风险共担把许多独立或弱相关的风险集合起来，用保费和资本吸收个别损失。

**机制**：大数法则降低相对波动，但相关性、逆选择和道德风险决定池子是否可持续；资本和再保险提供缓冲。

**例子**：例如车险把大量车主的碰撞风险集合，少数事故由全体保费和准备金支付。

**边界**：风险共担不是消除风险；系统性灾害、长尾责任和相关性上升会同时打击池子，跨群体补贴也会引发公平争议。

### 保险定价直觉

**定义**：保险定价把预期赔付、费用、资本成本和风险缓冲加成保费，核心是损失频率与严重度。

**机制**：纯保费等于预期赔付现值，加载覆盖费用和利润；经验、模型和再保险影响价格，逆选择会推高费率。

**例子**：例如某类车损年均赔付 800 元、费用 200 元，保费至少需覆盖 1000 元并留资本缓冲。

**边界**：保费不是精算真值；数据不足、灾害模型偏差和监管限制会造成低估，价格战和跨补贴也会扭曲信号。

### 准备金

**定义**：准备金是保险公司为已发生或预期赔付保留的负债，分为未到期责任准备金和未决赔款准备金。

**机制**：准备金按精算假设折现，受死亡率、发病率、退保和投资收益率影响；资本和再保安排支持偿付能力。

**例子**：例如已发生但尚未结案的车祸赔案需要未决赔款准备金，长期寿险需要寿命和利率假设。

**边界**：准备金不是现金存款；假设偏差、折现率和长尾责任会使估计不足，释放准备金可短期美化利润但损害未来偿付。

### 再保险

**定义**：再保险是保险公司向再保险人转移部分承保风险，换取分保费和赔付补偿。

**机制**：比例再保按保费和赔款份额分担，非比例再保覆盖超过免赔额或限额的损失；再保降低波动和资本占用。

**例子**：例如巨灾再保覆盖一次风暴超过 1 亿元的损失，保险公司保留免赔额以内部分。

**边界**：再保不是消除风险；对手方违约、基差和条款争议会产生残余风险，依赖再保也可能削弱原保险人核保纪律。

### 养老金制度与负债

**定义**：养老金负债是未来承诺给付的现值，受折现率、寿命、工资增长和资产回报影响。

**机制**：DB 计划负债与资产缺口决定缴费和资本；DC 计划把投资风险给个人，但仍受费用和长寿风险影响。

**例子**：例如利率下降提高 DB 负债现值，企业需增加缴费或调整待遇。

**边界**：养老金负债不是精确数字；折现率和人口假设争议大，代际契约和隐性担保可能低估财政风险。
### 数据与制度核对：保险

把“保险”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“风险共担”时尤其要写明基期和折算方法。

第三是制度边界。养老金在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：保险

学习“保险”最容易停在定义。真正要练的是把它和“风险共担”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“养老金”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，保险的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，风险共担的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“保险”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“风险共担”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：风险共担、保险定价直觉、准备金

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 风险共担 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 保险定价直觉 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 准备金 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（FIN-M14）

本模块登记了 5 个知识点：风险共担、保险定价直觉、准备金、再保险、养老金制度与负债。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 风险共担（关联主文：FIN-027、FIN-035、FIN-047）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 保险定价直觉（关联主文：FIN-027、FIN-035、FIN-047）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 准备金（关联主文：FIN-027、FIN-035、FIN-047）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 再保险（关联主文：FIN-027、FIN-035、FIN-047）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 养老金制度与负债（关联主文：FIN-027、FIN-035、FIN-047）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：年金与长寿风险：定价、通胀与养老金的期限匹配（FIN-078）、保险偿付能力与长寿风险转移（FIN-089）。
| 知识 ID | 标题 | 关系 |
| --- | --- | --- |
| FIN-002 | 信用关系 | 先修 |
| FIN-009 | 货币的时间价值 | 建议阅读 |
| FIN-013 | 风险溢价 | 建议阅读 |
| FIN-024 | 公司治理与利益冲突 | 建议阅读 |
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">保险与养老制度：机制链</title>
    <desc id="fig-batch-chain-desc">保险与养老制度 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">保险与养老制度：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">保险与养老都是跨期风</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">险安排：前者把不确定…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">保险与养老都是跨期</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">风险安排：前者把不</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">确定的个体损失汇成</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可定价的池子，后者</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把工作期的收入转移…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：保险（insuranc</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">e）通过把许多个体的…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：保险（insura</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nce）通过把许多个</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">体的不确定损失汇入</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一个池子，用保费换</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">取对特定风险的赔付…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设 1,000</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">名被保险人，每人一年…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设 1,000</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">名被保险人，每人一</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">年内出险概率</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1%，平均损失</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">100,000…</text>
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
  <figcaption>图 2：保险与养老制度的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">保险与养老制度：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">保险与养老制度：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">风险池的有效性依赖风险独立性与参</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">保基数；系统性风险与逆向选择会破</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">坏 pooling。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">保险就是把钱存起来。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：保险与养老制度的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">保险与养老制度：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">保险与养老制度：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">保险与养老都是跨期风险安</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">排：前者把不确定的个体损…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">风险池的有效性依赖风险独</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">立性与参保基数；系统性风…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">保险就是把钱存起来。</text>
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
  <figcaption>图 4：保险与养老制度的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-027-zh-key-num-5-title fin-027-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-027-zh-key-num-5-title">《保险与养老制度》关键数字核对算例</title>
    <desc id="fin-027-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：1%、1.5%、10%。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《保险与养老制度》关键数字核对算例</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">从正文与图注抽取的共享数值 · 单位见卡片</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值一</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">1%</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">10 万元损失的概率是 1</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit">%。没有人能确定自己会不会</text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值二</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">1.5%</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">，赔付升至 150 万元，</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit">比期望赔付多 50 万元。</text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值三</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">10%</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">r(--text)&quot; te</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit">xt-anchor=&quot;mi</text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">复算提示：先确认单位、分母与基期，再按正文算例重算。</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">来源：本文正文与图注；假设：按文中口径；教学算例，非官方统计。</text>
  </svg>
  <figcaption>图 5：《保险与养老制度》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-027-age65-share-6-zh-t wbf-fin-027-age65-share-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-027-age65-share-6-zh-t">65 岁及以上人口占比：五国（1960—2025）</title>
<desc id="wbf-fin-027-age65-share-6-zh-d">世界银行 65 岁及以上人口占总人口比重，1960—2025 年五国完整年度序列，共 66 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,211.3 47.8,211.8 53.7,212.2 59.5,212.6 65.4,213.0 71.2,213.3 77.1,213.3 82.9,213.3 88.8,213.2 94.6,213.0 100.5,212.9 106.3,212.7 112.2,212.5 118.0,212.2 123.8,211.9 129.7,211.4 135.5,211.0 141.4,210.6 147.2,210.1 153.1,209.4 158.9,208.8 164.8,208.2 170.6,207.7 176.5,207.2 182.3,206.7 188.2,206.1 194.0,205.5 199.8,205.0 205.7,204.5 211.5,203.8 217.4,203.2 223.2,202.5 229.1,201.8 234.9,200.9 240.8,199.9 246.6,198.9 252.5,197.9 258.3,196.9 264.2,195.7 270.0,194.4 275.8,193.2 281.7,192.1 287.5,190.9 293.4,189.9 299.2,188.9 305.1,188.0 310.9,187.1 316.8,186.1 322.6,185.3 328.5,184.4 334.3,183.4 340.2,182.3 346.0,180.9 351.8,179.3 357.7,177.5 363.5,175.2 369.4,172.6 375.2,169.7 381.1,166.5 386.9,163.2 392.8,159.8 398.6,156.4 404.5,153.0 410.3,149.8 416.2,147.8 422.0,146.3"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,182.4 47.8,181.8 53.7,181.4 59.5,181.0 65.4,180.6 71.2,179.9 77.1,179.2 82.9,178.8 88.8,178.3 94.6,177.8 100.5,177.2 106.3,176.6 112.2,176.1 118.0,175.5 123.8,174.7 129.7,173.9 135.5,173.0 141.4,172.0 147.2,171.1 153.1,170.0 158.9,169.1 164.8,168.3 170.6,167.6 176.5,166.8 182.3,166.0 188.2,165.3 194.0,164.5 199.8,163.7 205.7,163.0 211.5,162.3 217.4,161.8 223.2,161.5 229.1,161.3 234.9,161.2 240.8,161.2 246.6,161.2 252.5,161.3 258.3,161.5 264.2,161.8 270.0,162.2 275.8,162.5 281.7,162.8 287.5,162.9 293.4,163.0 299.2,163.0 305.1,162.8 310.9,162.5 316.8,161.8 322.6,160.7 328.5,159.6 334.3,158.6 340.2,157.3 346.0,155.4 351.8,153.5 357.7,151.7 363.5,149.9 369.4,148.1 375.2,146.1 381.1,144.1 386.9,141.8 392.8,139.4 398.6,137.0 404.5,134.4 410.3,131.3 416.2,128.4 422.0,125.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,200.8 47.8,200.2 53.7,199.5 59.5,198.9 65.4,198.1 71.2,197.3 77.1,196.3 82.9,195.2 88.8,194.4 94.6,193.6 100.5,192.9 106.3,192.1 112.2,191.0 118.0,189.9 123.8,188.9 129.7,187.8 135.5,186.6 141.4,185.2 147.2,183.8 153.1,182.4 158.9,181.0 164.8,179.6 170.6,178.2 176.5,176.9 182.3,175.3 188.2,173.4 194.0,171.7 199.8,169.8 205.7,167.7 211.5,165.3 217.4,162.7 223.2,159.8 229.1,156.8 234.9,153.8 240.8,150.9 246.6,147.8 252.5,144.6 258.3,141.2 264.2,137.9 270.0,134.7 275.8,131.3 281.7,127.8 287.5,124.4 293.4,121.5 299.2,118.3 305.1,114.4 310.9,110.3 316.8,106.4 322.6,102.7 328.5,99.7 334.3,97.7 340.2,94.4 346.0,89.3 351.8,83.9 357.7,79.1 363.5,74.9 369.4,71.4 375.2,68.7 381.1,66.5 386.9,64.8 392.8,63.1 398.6,61.3 404.5,60.2 410.3,59.3 416.2,58.0 422.0,56.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,166.7 47.8,165.5 53.7,164.2 59.5,163.1 65.4,161.9 71.2,160.6 77.1,159.2 82.9,157.4 88.8,155.9 94.6,155.0 100.5,153.7 106.3,152.3 112.2,151.1 118.0,149.8 123.8,148.3 129.7,146.7 135.5,145.4 141.4,144.1 147.2,142.8 153.1,142.0 158.9,142.2 164.8,143.8 170.6,145.9 176.5,148.0 182.3,149.1 188.2,148.6 194.0,147.6 199.8,146.7 205.7,146.3 211.5,146.5 217.4,146.6 223.2,146.4 229.1,146.1 234.9,145.5 240.8,144.5 246.6,143.4 252.5,142.6 258.3,141.9 264.2,140.9 270.0,139.2 275.8,137.1 281.7,134.8 287.5,132.3 293.4,129.6 299.2,126.4 305.1,122.9 310.9,119.1 316.8,116.1 322.6,114.4 328.5,113.0 334.3,112.7 340.2,113.0 346.0,112.3 351.8,111.2 357.7,110.4 363.5,109.8 369.4,109.3 375.2,108.4 381.1,107.5 386.9,106.4 392.8,105.1 398.6,103.4 404.5,101.5 410.3,99.5 416.2,97.1 422.0,94.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 47.8,215.1 53.7,214.7 59.5,214.4 65.4,214.0 71.2,213.8 77.1,213.6 82.9,213.6 88.8,213.5 94.6,213.3 100.5,213.2 106.3,213.0 112.2,212.7 118.0,212.5 123.8,212.2 129.7,212.1 135.5,211.9 141.4,211.8 147.2,211.6 153.1,211.5 158.9,211.5 164.8,211.4 170.6,211.3 176.5,211.3 182.3,211.2 188.2,211.2 194.0,211.2 199.8,211.1 205.7,211.1 211.5,211.0 217.4,210.9 223.2,210.8 229.1,210.7 234.9,210.5 240.8,210.3 246.6,210.1 252.5,209.8 258.3,209.6 264.2,209.3 270.0,209.0 275.8,208.7 281.7,208.4 287.5,208.1 293.4,207.7 299.2,207.4 305.1,207.1 310.9,206.9 316.8,206.6 322.6,206.3 328.5,205.9 334.3,205.6 340.2,205.1 346.0,204.6 351.8,204.1 357.7,203.4 363.5,202.4 369.4,201.4 375.2,200.3 381.1,199.1 386.9,197.9 392.8,196.8 398.6,196.0 404.5,195.1 410.3,193.8 416.2,192.4 422.0,191.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">32.1 % 总人口</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">1.2 % 总人口</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：65 岁及以上人口占比：五国（1960—2025）。单位：% 总人口；样本：1960—2025 年5国完整年度序列，共 66 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SP.POP.65UP.TO.ZS），见来源[12]；可复算数据表：docs/data-verification/wb-fin-027-age65-share.csv。</figcaption>
</figure>

## 练习

1. 概念辨别：区分现收现付与基金积累养老金，各说明风险由谁承担。
2. 计算或推理：在上例中，若平均损失升至 120,000 元、其他不变，毛保费应为多少？
3. 适用条件：说明为什么传染病风险难以仅靠保险池子分散。
4. 结合《保险与养老制度》：**边界检查。** 列出两个会让本文结论失效的条件，并说明你会用什么数据发现它们。
5. 结合《保险与养老制度》：**比较阅读。** 与同模块的另外一篇主文相比，本文多回答了哪个问题、少回答了哪个？
6. 结合《保险与养老制度》：**决策场景。** 给一个你熟悉的真实场景，写出做决定前必须核对的三项数据和一项反例。
7. **概念复述。** 用不超过三句话解释“保险”，并举一个它不适用的小例子。
8. **机制链。** 把“保险”到“风险共担”的传导写成三步，指出哪一步最依赖未言明的假设。
9. **反事实演算。** 从《保险与养老制度》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
10. 结合《保险与养老制度》：**来源对比。** 比较来源[1]《Insurance》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
11. **来源复核（高阶）。** 在《保险与养老制度》中，核心来源[1]《Insurance》（FINRA）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：| FIN-002 | 信用关系 | 先修 |。请结合《保险与养老制度》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 FINRA 的《Insurance》（https://www.finra.org/investors/investing/investment-products/insurance，访问日期 2026-11-05），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：| FIN-002 | 信用关系 | 先修 |。结合本文的核心内容：保险（insurance）通过把许多个体的不确定损失汇入一个池子，用保费换取对特定风险的赔付；养老制度（pension systems）则把工作期的收入跨期转移到退休期，并通过缴费、投资与给付规则分配长寿风险与投资风险[4]。 作答时还应写出边界或反例：风险池的有效性依赖风险独立性与参保基数；系统性风险与逆向选择会破坏 pooling。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-027-01"></div>

<div data-photo="PH-FIN-027-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] FINRA | 人寿保险包括定期、终身、万能、指数型和变额等结构；保费、现金价值和保证因产品而异，变额产品的现金价值随市场波动且没有保证。 覆盖范围注记（2026-11-05 重读，HTTP 200，96,430 字节，去标签文本 11,709 字符，缓存 .scratch/pages/m023-finra-insurance.html）：cash value 出现 3 次、surrender 1 次、annuit 1 次、indexed 3 次，而 policy loan、exclusion、waiting period 各 0 次；因此该页支持结构与现金价值两点，不支持保单贷款、除外责任与等待期这些条目，正文把后者标为本文整理。 |
| [2] Internal Revenue Service | 退休计划包括 IRA、401(k)、SEP 和 SIMPLE 等；美国规定的最低提款通常从 73 岁开始，具体规则和限额按计划类型与年度确定。 覆盖范围注记（2026-11-05 重读，HTTP 200，107,907 字节，去标签文本 6,990 字符，缓存 .scratch/pages/m023-irs-retirement.htm）：required minimum 出现 2 次、age 73 恰 1 次，正文用的年龄确在页面上；75 出现 0 次，即该页没有按出生年的 75 岁分档，正文也没有写这一档（原待办要的正是这条未主张的信息，按第 208、219 轮的同一教训不再当成缺口）。penalt* 出现 2 次而 10% 出现 0 次，因此正文只说提前领取可能有罚金，不给百分比。 |
| [3] International Association of Insurance Supervisors | 监管要求保险人有效管理再保险及其他风险转移工具；分出保险人应把再保险安排纳入风险管理与内部控制系统，并在资本充足评估中反映再保险人信用风险；再保险合同的风险转移程度会影响监管资本计算。 |
| [4] OECD Publishing | 养老金第二层包括确定给付、积分制与确定缴费三类；确定给付可采取现收现付、基金积累或两者混合；确定缴费以个人账户积累缴费，基金积累型把账户资产投资于金融资产，名义账户型则记名义资本。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Coverage of social insurance programs (% of population)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Coverage of social insurance programs (% of population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Generosity of social insurance programs (% of total welfare of beneficiary households)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Total reserves (includes gold, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Total reserves (% of total external debt)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国人口老龄化如何扩大养老与保险需求；65 岁以上人口占比是人口结构指标，不反映实际退休年龄或领取年金的年限。 |

## 来源

1. FINRA. *Insurance*. FINRA. https://www.finra.org/investors/investing/investment-products/insurance（访问日期：2026-11-05）
2. U.S. Internal Revenue Service. *Retirement plans*. Internal Revenue Service. https://www.irs.gov/retirement-plans（访问日期：2026-11-05）
3. International Association of Insurance Supervisors. *Insurance Core Principles, ICP 13: Reinsurance and Other Forms of Risk Transfer*. International Association of Insurance Supervisors. https://www.iais.org/uploads/2022/01/171102-Revised-ICP-13-adopted.pdf（访问日期：2026-11-21）
4. OECD. *Pensions at a Glance 2025: Architecture of national pension systems*. OECD Publishing. https://www.oecd.org/en/publications/pensions-at-a-glance-2025_e40274c1-en/full-report/architecture-of-national-pension-systems_2850d0fe.html（访问日期：2026-11-21）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Coverage of social insurance programs (% of population) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_si_allsi.cov_pop_tot>（访问日期：2026-12-19）
8. World Bank. *Coverage of social insurance programs (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/allsi.cov_pop>（访问日期：2026-12-19）
9. World Bank. *Generosity of social insurance programs (% of total welfare of beneficiary households) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/allsi.gen_pop>（访问日期：2026-12-19）
10. World Bank. *Total reserves (includes gold, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/FI.RES.TOTL.CD>（访问日期：2026-12-19）
11. World Bank. *Total reserves (% of total external debt) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/FI.RES.TOTL.DT.ZS>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator SP.POP.65UP.TO.ZS: Population ages 65 and above (% of total population)*. World Bank. <https://data.worldbank.org/indicator/SP.POP.65UP.TO.ZS>（访问日期：2026-12-21）
