---
lang: zh-CN
title: "产业创新与数字经济"
slug: industry-innovation-and-digital-economy
summary: "创新把研发、扩散、知识产权和竞争政策连成一条链；数字经济改变的是成本结构、网络效应与市场进入方式。"
---


## 定义

**产业创新**（industrial innovation）指新技术、新产品或新组织方式被开发、采用并扩散的过程；**数字经济**（digital economy）则把计算、数据与网络连接作为生产成本和市场组织的核心变量。创新不只是“发明”，还必须被投入使用或提供给潜在用户[3]；知识产权、竞争政策与平台/人工智能则决定创新收益如何分配、市场怎样进入[1][4][5]。

## 直觉

一家药企投入十年研发，失败概率很高；一旦成功，专利让它在一段时间内收回成本。另一家平台企业不靠专利，而靠用户规模和网络效应把竞争者挡在外面。两者的共同点是前期投入大、后期收益不确定；不同点是保护壁垒来自专利还是来自网络。

## 正式表达

### 竞争政策

**竞争政策**（competition policy）通过禁止限制竞争的协议、滥用市场支配地位和可能显著削弱竞争的并购，维持进入与替代的可能性[1]。它保护的是竞争过程，不是某一具体竞争者；判断市场力量要看替代性、进入壁垒与买方/卖方集中度（这三项是本文归纳的审查维度，不是 FTC 页面逐字列出的标准）。

### 研发

**研发**（research and development）把资金与人力转化为新知识或新产品，具有不确定、长周期和外溢性。增长核算把物质资本、人力资本与技术列为增长的组成来源[2]，但研发只是其中一项，不能替代资本积累与技能投资。私人企业往往只获得部分社会收益，因此基础研究常需要公共投入；应用研发则更适合由企业承担，但要防止重复投入与短视（本段对公共投入的判断是本文概括）。

### 技术扩散

创新只有被采用才产生生产率。**技术扩散**（technology diffusion）取决于成本下降、互补资产、标准、培训与组织调整；先采用者与后采用者之间的产出差异可能来自这些互补条件，而不只是技术本身（本文判断）。扩散的测量框架见 Oslo Manual[3]，它不直接证明某一项技术造成了产出差异。

### 知识产权

**知识产权**（intellectual property）用专利、商标、版权等排他权换取公开与投资激励。保护太弱会减少研发；保护太强会抬高后续创新成本、阻碍累积研究。期限、范围与强制许可都是平衡工具[4]。

### 平台与人工智能

**平台**（platform）连接两侧或多侧用户，网络效应使规模本身成为优势，转换成本与数据积累又加固这种优势——这是本文对平台竞争机制的概念性概括，不是某一来源的统计结论。**人工智能**（artificial intelligence）改变的是预测成本、任务自动化与数据依赖；它可能提高生产率，也可能集中市场力量、改变劳动需求，具体影响取决于任务、监管与数据权利[5]。

## 适用条件

1. 竞争政策的效果依赖市场定义与替代品范围；把市场划得过窄会高估市场力量，过宽会低估。
2. 研发回报的估计要区分私人与社会回报，并处理失败项目与成功项目的选择偏差。
3. 技术扩散不是自动的；缺少互补技能、标准与组织调整时，技术投入可能不产生生产率。
4. 知识产权的最优强度取决于创新阶段、行业累积性、许可市场与执法能力，不存在统一答案。

## 例子与计算

假设一家企业投入 1 亿元研发一项新产品，预计成功后每年带来 2,500 万元净收益，持续 5 年，折现率 10%。这些数字是本文教学假设。

| 项目 | 数值 |
| --- | ---: |
| 初始研发投入 | 100,000,000 元 |
| 年净收益 | 25,000,000 元 |
| 5 年年金现值系数（10%） | 3.791 |
| 收益现值 | 94,775,000 元 |
| 净现值 | -5,225,000 元 |

计算：25,000,000 × 3.791 = 94,775,000 元；减去 1 亿元，净现值为 -522.5 万元。在这个假设下项目不划算；若年净收益提高到 2,800 万元，收益现值约为 1.061 亿元，净现值转正。这说明研发决策对成功概率与收益持续期非常敏感，不能只看“技术很先进”。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-eco-027-chain-title fig-eco-027-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-eco-027-chain-title">产业创新与数字经济：三段判断链</title>
    <desc id="fig-eco-027-chain-desc">研发与扩散：知识先产生，再决定采用速度；产权与竞争：知识产权和竞争政策改变激励与进入；平台与人工智能：规模与任务边界被重新划分</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">研发与扩散</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">知识先产生，再决定采用速度</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">产权与竞争</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">知识产权和竞争政策改变激励与进入</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">平台与人工智能</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">规模与任务边界被重新划分</text>
  </svg>
  <figcaption>图 1：产业创新与数字经济的三段判断链——研发与扩散 → 产权与竞争 → 平台与人工智能。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 常见误解

**创新等于发明。** 发明只是起点；采用、扩散、组织调整和商业化才决定生产率。

**知识产权越强越促进创新。** 过强的排他权会抬高后续研究成本、阻碍累积创新；保护强度要与行业结构匹配。

<!-- kp-supplement:start -->
## 知识点精读

### 竞争政策

**定义**：竞争政策是防止垄断、卡特尔和滥用市场支配地位的法律与执法体系，目标是保护竞争过程。

**机制**：执法通过禁止合谋、审查并购、约束排他和自我优待维持进入；市场定义、相关市场和效率抗辩决定案件。

**例子**：例如两家平台合并被要求剥离业务，以免合并后提高佣金并排挤新进入者。

**边界**：竞争不是越多越好；自然垄断、网络效应和知识产权需要权衡，执法也可能滞后、被俘获或误伤效率。

### 研发

**定义**：研发是企业或公共机构为创造新产品、工艺和知识进行的系统性投入，具有不确定性和外溢。

**机制**：研发通过知识积累、专利和先发优势提高生产率；融资、人才、税收抵免和合作网络影响投入强度。

**例子**：例如药企投入多年临床试验，少数成功药物覆盖大量失败项目的成本。

**边界**：研发投入不等于成果；失败率高、评估期长，基础研究外溢强但私人回报低，需要公共支持且避免重复和寻租。

### 技术扩散

**定义**：技术扩散是新技术通过采用、模仿、许可和人员流动传播到更多企业和地区的进程。

**机制**：扩散速度取决于相对优势、吸收能力、互补投资、标准和网络效应；贸易、外商直接投资和培训加速传播。

**例子**：例如一项节能电机在少数工厂试点后，通过供应商培训和补贴扩展到行业，能耗逐步下降。

**边界**：发明不等于普及；技能不足、改造成本、知识产权和路径依赖会造成采用鸿沟，落后地区可能被进一步边缘化。

### 知识产权

**定义**：知识产权是专利、版权、商标和商业秘密等对知识成果的排他性权利，用有限垄断换取公开和投资激励。

**机制**：专利期限、权利要求、审查质量和执法强度决定保护范围；许可、交叉许可和标准必要专利影响扩散。

**例子**：例如新药专利使企业可在专利期内回收研发成本，专利到期后仿制药进入并降价。

**边界**：保护过强会阻碍后续创新和可及性，过弱则削弱投资；专利丛林、常青化和跨境执法差异是主要争议。

### 平台与人工智能经济影响

**定义**：平台与人工智能通过匹配、自动化、数据和规模经济改变生产、就业、竞争和权力结构。

**机制**：平台降低搜索和交易成本、产生网络效应；人工智能降低预测和内容成本，也可能集中数据、替代任务和放大偏见。

**例子**：例如推荐算法提高匹配效率，却可能形成信息茧房；生成式模型提升客服效率，也改变岗位技能需求。

**边界**：效率收益不是自动共享；垄断、劳动替代、隐私、版权和算力门槛决定分配，模型输出也需验证和问责。
### 数据与制度核对：创新

把“创新”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“研发”时尤其要写明基期和折算方法。

第三是制度边界。平台经济在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：创新

学习“创新”最容易停在定义。真正要练的是把它和“研发”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“平台经济”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，创新的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，研发的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“创新”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“研发”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：竞争政策、研发、技术扩散

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 竞争政策 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 研发 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 技术扩散 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（ECO-M17）

本模块登记了 5 个知识点：竞争政策、研发、技术扩散、知识产权、平台与人工智能经济影响。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 竞争政策（关联主文：ECO-027、ECO-043、ECO-054）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 研发（关联主文：ECO-027、ECO-043、ECO-054）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 技术扩散（关联主文：ECO-027、ECO-043、ECO-054）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 知识产权（关联主文：ECO-027、ECO-043、ECO-054）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 平台与人工智能经济影响（关联主文：ECO-027、ECO-043、ECO-054）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：产业政策与竞争：选择性补贴、进入壁垒与政府失灵（ECO-091）、产业政策与全球供应链重构：补贴、韧性及效率权衡（ECO-100）。
| 知识 ID | 标题 | 关系 |
| --- | --- | --- |
| ECO-009 | 竞争与垄断 | 先修 |
| ECO-017 | 增长与生产率 | 建议阅读 |
| ECO-023 | 比较优势与贸易 | 建议阅读 |
| ECO-024 | 收入分配与不平等 | 建议阅读 |
- 背景入口：[6][7] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">产业创新与数字经济：机制链</title>
    <desc id="fig-batch-chain-desc">产业创新与数字经济 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">产业创新与数字经济：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">创新把研发、扩散、知</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">识产权和竞争政策连成…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">创新把研发、扩散、</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">知识产权和竞争政策</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">连成一条链；数字经</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">济改变的是成本结构</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、网络效应与市场进…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：产业创新（indus</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">trial innovation）…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：产业创新（ind</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ustrial innovati</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">on）指新技术、新产</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">品或新组织方式被开</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">发、采用并扩散的过…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设一家企业投入 1</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">亿元研发一项新产品…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设一家企业投入</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1 亿元研发一项新</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产品，预计成功后每</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">年带来 2,500</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">万元净收益，持续…</text>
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
  <figcaption>图 2：产业创新与数字经济的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">产业创新与数字经济：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">产业创新与数字经济：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">竞争政策的效果依赖市场定义与替代</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">品范围；把市场划得过窄会高估市场</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">力量，过宽会低估。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">创新等于发明。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：产业创新与数字经济的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">产业创新与数字经济：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">产业创新与数字经济：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">创新把研发、扩散、知识产</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">权和竞争政策连成一条链…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">竞争政策的效果依赖市场定</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">义与替代品范围；把市场划…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">创新等于发明。</text>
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
  <figcaption>图 4：产业创新与数字经济的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="eco-027-zh-key-num-5-title eco-027-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="eco-027-zh-key-num-5-title">《产业创新与数字经济》关键数字核对算例</title>
    <desc id="eco-027-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：10%、10、100。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《产业创新与数字经济》关键数字核对算例</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">从正文与图注抽取的共享数值 · 单位见卡片</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值一</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">10%</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">%。这些数字是本文教学假设</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit">。 项目 数值 --- -</text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值二</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">10</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">10</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值三</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">100</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">100</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">复算提示：先确认单位、分母与基期，再按正文算例重算。</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">来源：本文正文与图注；假设：按文中口径；教学算例，非官方统计。</text>
  </svg>
  <figcaption>图 5：《产业创新与数字经济》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-027-rd-6-zh-t wbf-eco-027-rd-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-027-rd-6-zh-t">研发支出占 GDP 比重：五国（1999—2023）</title>
<desc id="wbf-eco-027-rd-6-zh-d">世界银行研发支出占 GDP 比重年度序列；1999—2023 年五国完整年度观测，共 25 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,169.9 57.8,166.0 73.7,160.3 89.5,162.9 105.3,160.4 121.2,154.5 137.0,151.7 152.8,144.6 168.7,139.2 184.5,135.1 200.3,129.3 216.2,123.3 232.0,113.3 247.8,104.2 263.7,100.8 279.5,96.5 295.3,100.3 311.2,100.4 327.0,89.5 342.8,82.1 358.7,78.6 374.5,72.6 390.3,69.8 406.2,60.3 422.0,56.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,137.1 57.8,137.0 73.7,134.6 89.5,133.1 105.3,131.7 121.2,131.9 137.0,126.2 152.8,122.7 168.7,120.2 184.5,120.3 200.3,123.8 216.2,127.2 232.0,123.2 247.8,124.7 263.7,121.0 279.5,118.5 295.3,123.4 311.2,128.5 327.0,126.3 342.8,124.5 358.7,124.8 374.5,123.3 390.3,124.2 406.2,120.3 422.0,118.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,155.5 57.8,153.2 73.7,153.5 89.5,152.4 105.3,151.1 121.2,152.6 137.0,152.6 152.8,151.6 168.7,152.0 184.5,146.2 200.3,141.8 216.2,142.3 232.0,139.5 247.8,136.6 263.7,138.3 279.5,136.8 295.3,134.8 311.2,134.4 327.0,130.6 342.8,128.3 358.7,125.9 374.5,126.7 390.3,127.3 406.2,128.4 422.0,125.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,147.3 57.8,144.4 73.7,143.8 89.5,147.2 105.3,147.1 121.2,149.5 137.0,148.9 152.8,147.2 168.7,144.6 184.5,139.7 200.3,137.9 216.2,140.9 232.0,140.0 247.8,142.4 263.7,141.6 279.5,141.1 295.3,138.6 311.2,136.2 327.0,134.5 342.8,130.5 358.7,124.7 374.5,114.4 390.3,112.6 406.2,111.9 422.0,113.6"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 57.8,210.0 73.7,208.3 89.5,203.9 105.3,201.7 121.2,198.2 137.0,194.6 152.8,192.4 168.7,192.3 184.5,189.6 200.3,181.6 216.2,179.8 232.0,177.2 247.8,172.3 263.7,169.3 279.5,168.4 295.3,167.2 311.2,165.6 327.0,164.9 342.8,164.0 358.7,160.2 374.5,154.4 390.3,153.4 406.2,149.2 422.0,146.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">5.3 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.4 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1999</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">韩国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">日本</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">德国</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">美国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">中国</text>
</svg>
  <figcaption>图 6：研发支出占 GDP 比重：五国（1999—2023）。单位：% GDP；样本：1999—2023 年5国完整年度序列，共 25 个年度观测（韩国、日本、德国、美国、中国）；数据来源：World Bank Open Data（GB.XPD.RSDV.GD.ZS），见来源[9]；可复算数据表：docs/data-verification/wb-eco-027-rd.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-027-internet-users-7-zh-t wbf-eco-027-internet-users-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-027-internet-users-7-zh-t">互联网使用人口占比：五国（1993—2024）</title>
<desc id="wbf-eco-027-internet-users-7-zh-d">世界银行互联网使用人口占总人口比重，1993—2024 年五国完整年度序列，共 32 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 54.3,215.3 66.5,215.3 78.8,215.3 91.0,215.3 103.3,215.0 115.5,214.1 127.8,212.3 140.1,210.9 152.3,207.6 164.6,204.9 176.8,203.1 189.1,201.0 201.4,197.7 213.6,188.5 225.9,177.5 238.1,166.9 250.4,157.9 262.6,151.2 274.9,144.5 287.2,138.6 299.4,135.1 311.7,131.1 323.9,126.2 336.2,124.4 348.5,105.8 360.7,108.0 373.0,98.0 385.2,92.9 397.5,88.7 409.7,85.5 422.0,61.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,211.5 54.3,207.2 66.5,199.8 78.8,187.8 91.0,179.1 103.3,164.9 115.5,155.3 127.8,143.1 140.1,133.1 152.3,116.8 164.6,112.0 176.8,106.8 189.1,101.5 201.4,99.8 213.6,89.7 225.9,91.4 238.1,96.4 250.4,95.2 262.6,98.5 274.9,90.2 287.2,95.7 299.4,93.0 311.7,90.4 323.9,72.0 336.2,69.1 348.5,67.1 360.7,65.5 373.0,64.0 385.2,62.4 397.5,60.0 409.7,58.6 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,214.6 54.3,214.0 66.5,212.6 78.8,208.0 91.0,200.0 103.3,192.8 115.5,179.5 127.8,165.1 140.1,150.8 152.3,137.3 164.6,134.2 176.8,110.8 189.1,103.2 201.4,100.3 213.6,90.9 225.9,89.0 238.1,84.7 250.4,84.3 262.6,82.9 274.9,82.1 287.2,67.5 299.4,66.0 311.7,62.8 323.9,59.2 336.2,61.7 348.5,66.7 360.7,60.0 373.0,64.2 385.2,76.4 397.5,73.1 409.7,72.9 422.0,72.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,214.5 54.3,213.8 66.5,212.2 78.8,210.2 91.0,204.1 103.3,198.8 115.5,180.4 127.8,164.7 140.1,162.3 152.3,133.5 164.6,121.7 176.8,106.9 189.1,100.2 201.4,94.4 213.6,89.4 225.9,84.7 238.1,83.0 250.4,78.0 262.6,79.2 274.9,77.4 287.2,74.3 299.4,70.9 311.7,68.6 323.9,74.3 336.2,73.9 348.5,69.5 360.7,67.7 373.0,64.9 385.2,62.2 397.5,61.8 409.7,60.4 422.0,58.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 54.3,215.3 66.5,215.3 78.8,215.2 91.0,215.2 103.3,215.1 115.5,214.9 127.8,214.4 140.1,214.2 152.3,212.7 164.6,212.5 176.8,212.0 189.1,211.3 201.4,210.6 213.6,208.7 225.9,208.0 238.1,206.7 250.4,202.7 262.6,198.4 274.9,196.7 287.2,194.7 299.4,192.7 311.7,190.4 323.9,187.7 336.2,184.8 348.5,181.7 360.7,165.9 373.0,142.6 385.2,132.8 397.5,121.7 409.7,114.4 422.0,106.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">102.3 % 人口</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-7.6 % 人口</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1993</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 7：互联网使用人口占比：五国（1993—2024）。单位：% 人口；样本：1993—2024 年5国完整年度序列，共 32 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（IT.NET.USER.ZS），见来源[14]；可复算数据表：docs/data-verification/wb-eco-027-internet-users.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-027-fixed-broadband-8-zh-t wbf-eco-027-fixed-broadband-8-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-027-fixed-broadband-8-zh-t">固定宽带订阅数：五国（2001—2023）</title>
<desc id="wbf-eco-027-fixed-broadband-8-zh-d">世界银行每百人固定宽带订阅数，2001—2023 年五国完整年度序列，共 23 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.2 59.3,214.4 76.5,212.3 93.8,208.6 111.1,205.4 128.4,201.8 145.6,197.8 162.9,193.6 180.2,188.3 197.5,182.7 214.7,175.1 232.0,170.6 249.3,167.4 266.5,164.8 283.8,146.0 301.1,135.0 318.4,117.8 335.6,115.0 352.9,105.0 370.2,96.8 387.5,84.0 404.7,70.7 422.0,59.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,199.6 59.3,191.1 76.5,181.9 93.8,170.7 111.1,154.9 128.4,144.8 145.6,132.3 162.9,126.9 180.2,124.5 197.5,120.3 214.7,117.0 232.0,113.3 249.3,110.5 266.5,109.5 283.8,105.8 301.1,103.1 318.4,101.5 335.6,99.8 352.9,97.1 370.2,90.5 387.5,86.0 404.7,84.3 422.0,82.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,204.8 59.3,189.6 76.5,174.5 93.8,161.8 111.1,151.6 128.4,143.1 145.6,138.1 162.9,133.2 180.2,125.7 197.5,122.3 214.7,117.9 232.0,116.6 249.3,114.3 266.5,111.7 283.8,108.6 301.1,105.9 318.4,103.8 335.6,101.0 352.9,98.1 370.2,93.5 387.5,89.7 404.7,86.5 422.0,80.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,206.4 59.3,201.7 76.5,196.3 93.8,185.5 111.1,169.4 128.4,151.2 145.6,130.4 162.9,117.5 180.2,107.5 197.5,102.2 214.7,97.5 232.0,94.6 249.3,91.8 266.5,88.3 283.8,84.5 301.1,80.7 318.4,75.5 335.6,72.1 352.9,68.1 370.2,63.9 387.5,61.3 404.7,59.4 422.0,56.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 59.3,215.3 76.5,215.3 93.8,215.3 111.1,214.9 128.4,214.6 145.6,214.4 162.9,213.8 180.2,213.1 197.5,212.2 214.7,211.6 232.0,211.2 249.3,211.3 266.5,211.1 283.8,210.9 301.1,210.5 318.4,210.7 335.6,210.7 352.9,210.5 370.2,209.6 387.5,208.5 404.7,207.1 422.0,205.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">49 每百人订阅数</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-3.6 每百人订阅数</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2001</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 8：固定宽带订阅数：五国（2001—2023）。单位：每百人订阅数；样本：2001—2023 年5国完整年度序列，共 23 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（IT.NET.BBND.P2），见来源[15]；可复算数据表：docs/data-verification/wb-eco-027-fixed-broadband.csv。</figcaption>
</figure>

## 练习

1. 概念辨别：区分研发投入、技术扩散与知识产权保护各自解决的问题。
2. 计算或推理：把上例年净收益改为 2,800 万元，重算净现值并判断项目是否值得。
3. 适用条件：举一个平台网络效应很强但市场仍可能被新进入者颠覆的情形。
4. 结合《产业创新与数字经济》：**边界检查。** 列出两个会让本文结论失效的条件，并说明你会用什么数据发现它们。
5. 结合《产业创新与数字经济》：**比较阅读。** 与同模块的另外一篇主文相比，本文多回答了哪个问题、少回答了哪个？
6. 结合《产业创新与数字经济》：**决策场景。** 给一个你熟悉的真实场景，写出做决定前必须核对的三项数据和一项反例。
7. **概念复述。** 用不超过三句话解释“创新”，并举一个它不适用的小例子。
8. **机制链。** 把“创新”到“研发”的传导写成三步，指出哪一步最依赖未言明的假设。
9. **图表解读。** 观察图 1“产业创新与数字经济：三段判断链”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
10. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“创新”。
11. **来源复核（高阶）。** 在《产业创新与数字经济》中，核心来源[1]《The Antitrust Laws》（Federal Trade Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：| ECO-009 | 竞争与垄断 | 先修 |。请结合《产业创新与数字经济》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 Federal Trade Commission 的《The Antitrust Laws》（https://www.ftc.gov/advice-guidance/competition-guidance/guide-antitrust-laws/antitrust-laws，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：| ECO-009 | 竞争与垄断 | 先修 |。结合本文的核心内容：产业创新（industrial innovation）指新技术、新产品或新组织方式被开发、采用并扩散的过程；数字经济（digital economy）则把计算、数据与网络连接作为生产成本和市场组织的核心变量。 作答时还应写出边界或反例：竞争政策的效果依赖市场定义与替代品范围；把市场划得过窄会高估市场力量，过宽会低估。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-027-01"></div>

<div data-photo="PH-ECO-027-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Federal Trade Commission | 美国联邦反垄断三法的范围与目的（2026-11-03 渲染页面逐字取证）：《谢尔曼法》The Sherman Act outlaws "every contract, combination, or conspiracy in restraint of trade," and any "monopolization, attempted monopolization, or conspiracy or combination to monopolize."；The antitrust laws proscribe unlawful mergers and business practices in general terms, leaving courts to decide which ones are illegal based on the facts of each case.；the antitrust laws have had the same basic objective: to protect the process of competition for the benefit of consumers；These include plain arrangements among competing individuals or businesses to fix prices, divide markets, or rig bids. These acts are "per se" violations of the Sherman Act。该页正文不出现 structure 一词，也没有把垄断结构本身列为违法的表述。 |
| [2] OpenStax | 物质资本、人力资本与技术是经济增长的组成部分；对它们的投资会带来更高的生产率。 2026-11-03 重取整页核对，物质资本逐字为"The category of physical capital includes the plant and equipment that firms use as well as things like roads (also called infrastructure)."，即道路类基础设施计入物质资本；该页不出现 residential／depreciation／inventories 字样，住宅投资与折旧计量不由本来源支撑。 |
| [3] OECD Publishing | 创新是新或改进的产品/流程，并已被投入使用或提供给潜在用户；创新不同于发明，必须实施；手册给出创新活动、扩散与测量框架。 |
| [4] WIPO | 知识产权包括专利、版权、商标等；专利以公开技术信息换取排他权；知识产权制度需在创新者利益与更广泛的公共利益之间取得平衡。 |
| [5] OECD Publishing | 人工智能可通过更低成本的预测、推荐或决策带来生产率收益，但需要数据、技能与流程等互补投入；同时带来公平、隐私、安全、问责与劳动转换等政策问题。 |
| [6] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] World Bank | 世界银行世界发展指标（WDI）“B-READY: International Trade Pillar 3: Efficiency of Importing Goods, Exporting Goods, and Engaging in Digital Trade”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Research and development expenditure (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Net official development assistance and official aid received (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Net official development assistance and official aid received (constant 2023 US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Net official development assistance received (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“Unpaid Workers-Top 60 Percent (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [14] 世界银行 | 用于展示五国数字经济接入基础的普及轨迹；互联网使用率来自家庭调查或运营商估算，不等同于宽带质量、数字技能或实际生产率收益。 |
| [15] 世界银行 | 用于展示五国固定宽带基础设施的普及水平；订阅数按线路计，可能包含企业线路，不等于家庭普及率或网络质量。 |

## 来源

1. Federal Trade Commission. *The Antitrust Laws*. Federal Trade Commission. https://www.ftc.gov/advice-guidance/competition-guidance/guide-antitrust-laws/antitrust-laws（访问日期：2026-11-03）
2. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 20.3 Components of Economic Growth*. OpenStax. https://openstax.org/books/principles-economics-3e/pages/20-3-components-of-economic-growth（访问日期：2026-10-30）
3. OECD. *Oslo Manual 2018: Guidelines for Collecting, Reporting and Using Data on Innovation, 4th Edition*. OECD Publishing. https://www.oecd.org/en/publications/2018/10/oslo-manual-2018_g1g9373b.html（访问日期：2026-11-21）
4. World Intellectual Property Organization. *What is Intellectual Property?*. WIPO. https://www.wipo.int/about-ip/en（访问日期：2026-11-21）
5. OECD. *Artificial Intelligence in Society*. OECD Publishing. https://www.oecd.org/en/publications/artificial-intelligence-in-society_eedfee77-en.html（访问日期：2026-11-21）
6. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
7. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
8. World Bank. *B-READY: International Trade Pillar 3: Efficiency of Importing Goods, Exporting Goods, and Engaging in Digital Trade — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.IT.P3>（访问日期：2026-12-19）
9. World Bank. *Research and development expenditure (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GB.XPD.RSDV.GD.ZS>（访问日期：2026-12-19）
10. World Bank. *Net official development assistance and official aid received (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.ODA.ALLD.CD>（访问日期：2026-12-19）
11. World Bank. *Net official development assistance and official aid received (constant 2023 US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.ODA.ALLD.KD>（访问日期：2026-12-19）
12. World Bank. *Net official development assistance received (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.ODA.ODAT.CD>（访问日期：2026-12-19）
13. World Bank. *Unpaid Workers-Top 60 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Unpaid.T60>（访问日期：2026-12-19）
14. World Bank. *World Bank Open Data indicator IT.NET.USER.ZS: Individuals using the Internet (% of population)*. World Bank. <https://data.worldbank.org/indicator/IT.NET.USER.ZS>（访问日期：2026-12-21）
15. World Bank. *World Bank Open Data indicator IT.NET.BBND.P2: Fixed broadband subscriptions (per 100 people)*. World Bank. <https://data.worldbank.org/indicator/IT.NET.BBND.P2>（访问日期：2026-12-21）
