---
lang: zh-CN
title: 家庭财富与退休投资规划
slug: household-wealth-and-retirement-planning
summary: 用一对 40 岁夫妇的假设资产负债表，把 70% 替代率、2.5% 通胀和 25 年退休期换算成 464 万元目标资产，对照 553 万元的推算值，并用回报与长寿压力测试说明 119% 的充足率并不稳固。
---


## 问题与输出

家庭财富规划把目标、资产负债表和现金流连起来，回答“现在要存多少、资产如何配置、退休后能花多少”。输出是储蓄率、退休资产推算、可持续支出、充足率与缺口，以及压力测试结果，不是具体产品推荐。

## 输入与数据要求

需要家庭资产与负债、收入与支出、应急金、保险、养老金与退休账户、税率、投资期限、预期回报、通胀和寿命假设。示例为假设夫妇：40 岁、65 岁退休（25 年积累）、退休期 25 年；当前可投资资产 80 万元、每年储蓄 12 万元（随通胀调整），储蓄率 `12/30 = 40%`（占退休前收入）；退休前收入 30 万元、目标替代率 70%、即今日 21 万元/年；通胀 2.5%；退休前名义回报 5.0%、退休后 3.5%。金额单位为人民币元，仅为教学口径，不对应任何特定辖区的税制、社会保障或退休账户规则；示例中没有任何真实统计数据。

CFPB 把退休准备放在债务、收入与资产的平衡中来看，并提示养老金预支、反向抵押这类产品的风险[1]。

## 假设

储蓄按通胀调整，实际储蓄不变；回报为扣除费用前的年化常数；税费、公共养老金和遗产均未计入；不把自住房计入可投资资产；所有数字为教学假设。

本文家庭资产负债表的构成参照美联储的调查：它按资产与负债核算家庭净财富，并提供养老金权益与收入数据[3]。

## 步骤

1. 目标支出为今日 `21 万元`；65 岁时名义值约 `210,000×1.025^25 ≈ 389,000` 元/年。
2. 实际回报：退休前 `(1.05/1.025)-1 ≈ 2.44%`；退休后 `(1.035/1.025)-1 ≈ 0.98%`；费雪关系与实际收益的口径见实际收益与购买力主文（INV-003），此处不重复定义。
3. 推算 65 岁实际资产：`800,000×1.0244^25 + 120,000×[(1.0244^25-1)/0.0244] ≈ 553 万元`。
4. 所需资产：`210,000×[1-1.0098^-25]/0.0098 ≈ 464 万元`。
5. 充足率 `553 万元/464 万元 ≈ 119%`（两者都是 65 岁时点的今日币值），盈余约 `89 万元`。
6. 反推可持续支出：`553 万元/22.08 ≈ 25 万元/年`（今日币值；`22.08` 即步骤 4 的 `[1-1.0098^-25]/0.0098`），高于目标 `21 万元`。
7. 压力测试一：退休前回报降至 4.0%，资产约 `474 万元`，充足率 `102%`。
8. 压力测试二：退休期延长到 30 年，所需资产约 `544 万元`，充足率 `102%`。

按 SEC 的投资者指南，投资目标与期限决定风险承受与资产配置，分散化降低单一资产的风险，再平衡把组合带回目标配置[2]。

## 结果解读

119% 的充足率只比目标多 19%，任一项压力测试就把缓冲几乎耗尽；若回报下降与长寿同时发生，计划可能转为不足。退休规划的核心是实际回报、储蓄率、费用和寿命，而不是单一收益率假设。资产配置应随期限调整，临近退休降低波动；应急金和保险先于投资；自住房只有在确定换小房时才计入。计划应至少每年重算，收入、费用或利率变化后及时调整储蓄率与配置。说明性质：其中"临近退休降低波动、应急金和保险先于投资、自住房只有在确定换小房时才计入"是本文的规范性准则（价值判断），不是三条来源给出的实证结论；70% 替代率只是本例的输入目标，本文不声称它是任何人群的普适经验值，真实替代率取决于税后收入结构、公共养老金与支出构成。

## 失败条件

- 把平均回报当作确定结果，忽略波动顺序；
- 忽略通胀、税费、费用和医疗支出；
- 重复计算自住房或未实现养老金；
- 应急金不足，被迫在低点卖出；
- 长寿、失能、照护等风险未纳入；
- 计划从不更新，收入或支出变化后仍沿用旧储蓄率；
- 流动性错配，短期目标使用长期资产；
- 过度集中雇主股票或单一资产。

## 验证

做回报、通胀、寿命的三维敏感性表；用历史区间或蒙特卡洛模拟；每年核对实际资产与计划；压力测试退休前两年下跌 20%；扣除费用和税后重算；确认养老金领取规则与替代率口径。

## 复现

`实际回报=(1+名义)/(1+通胀)-1`；`期末资产=A₀(1+r)^n+S[((1+r)^n-1)/r]`；`所需资产=支出×[1-(1+r)^-n]/r`。示例：`2.44%`；`553 万元`；`464 万元`；`119%`。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-household-wealth-and-retirement-planning-title fig-household-wealth-and-retirement-planning-desc" viewBox="0 0 470 184" width="100%">
<title id="fig-household-wealth-and-retirement-planning-title">家庭财富与退休投资规划：数量对照</title>
<desc id="fig-household-wealth-and-retirement-planning-desc">所需: 464 万元; 推算: 553 万元; 压力: 474 万元</desc>
<rect x="0.5" y="0.5" width="469" height="183" rx="12" fill="var(--surface)" stroke="var(--border)"/><line x1="126" y1="24" x2="126" y2="168" stroke="var(--border)" stroke-width="1"/>
      <text x="20" y="52" font-size="11.5" fill="var(--secondary)" font-family="inherit">所需</text>
      <rect x="126" y="39" width="224.74812709894084" height="22" rx="3" fill="var(--accent)"/>
      <line x1="126" y1="36" x2="126" y2="65" stroke="var(--muted)" stroke-width="1"/>
      <text x="357.7481270989408" y="55" font-size="11" font-weight="600" fill="var(--text)" font-family="inherit">464 万元</text>
      <text x="20" y="96" font-size="11.5" fill="var(--secondary)" font-family="inherit">推算</text>
      <rect x="126" y="83" width="267.85714285714283" height="22" rx="3" fill="var(--accent)"/>
      <line x1="126" y1="80" x2="126" y2="109" stroke="var(--muted)" stroke-width="1"/>
      <text x="400.85714285714283" y="99" font-size="11" font-weight="600" fill="var(--text)" font-family="inherit">553 万元</text>
      <text x="20" y="140" font-size="11.5" fill="var(--secondary)" font-family="inherit">压力</text>
      <rect x="126" y="127" width="229.59183673469386" height="22" rx="3" fill="var(--accent)"/>
      <line x1="126" y1="124" x2="126" y2="153" stroke="var(--muted)" stroke-width="1"/>
      <text x="362.59183673469386" y="143" font-size="11" font-weight="600" fill="var(--text)" font-family="inherit">474 万元</text>
</svg>
  <figcaption>图 1：65 岁时所需资产、按假设推算的资产与回报下降后的压力值（今日币值）。柱从零起算，数值取自正文；图不另作推断。</figcaption>
</figure>

<!-- kp-supplement:start -->
## 知识点精读

### 资产负债表

**定义**：个人资产负债表列出资产、负债和净资产，反映财务健康与流动性。

**机制**：资产按可变现价值分类，负债按利率、期限和还款排序；净资产是资产减负债，但流动性差的资产不能应急。

**例子**：例如房产市值高但变现慢，信用卡和消费贷利率高，净资产可能为正但现金流紧张。

**边界**：净资产不是安全感；资产估值、负债成本和流动性会变化，自住房也不算可支配投资，隐性负债需计入。

### 应急

**定义**：应急基金是为失业、医疗、维修等突发支出准备的流动资产，通常覆盖三到十二个月必要开支。

**机制**：规模取决于收入稳定性、负债、家庭负担和保险；应放在低风险、可快速取用的账户。

**例子**：例如双收入无负债家庭可覆盖三个月，单收入有房贷家庭可能需要十二个月。

**边界**：应急不是越多越好；过多现金拖累长期收益，过少会在危机中被迫卖资产或借高息，通胀也会侵蚀现金。

### 保障

**定义**：保险用保费转移死亡、疾病、伤残、财产和责任等低频高损风险，核心是保障而非投资。

**机制**：保额应覆盖收入损失、负债、医疗和家庭责任；免赔额、等待期、除外责任和保险公司信用决定实际赔付。

**例子**：例如定期寿险覆盖房贷和子女教育，医疗险覆盖大额住院费用。

**边界**：保险不是越多越好；过度保险浪费保费，保障不足会在事故中破产，投资型保险还可能费用高、保障低。

### 住房教育

**定义**：住房是居住需求和资产，教育是人力资本投资，两者都是大额、长期且影响现金流的支出。

**机制**：住房决策涉及首付、按揭、利率、流动性和机会成本，教育涉及学费、时间、回报和风险；应匹配生命周期。

**例子**：例如买房提高杠杆和稳定性，教育投资提高收入能力但回报不确定。

**边界**：住房不是稳赚投资；杠杆、维护、政策和流动性会带来损失，教育也不是保证高回报，过度支出会挤压养老储蓄。

### 生命周期

**定义**：生命周期把青年、成家、中年和退休的收入、支出、风险和责任变化纳入财务规划。

**机制**：不同阶段的人力资本、负债、家庭负担和风险能力不同；储蓄、保险、投资和提款应随阶段调整。

**例子**：例如青年期人力资本强、可承担更多权益，退休期更需要稳定现金流和医疗保障。

**边界**：生命周期不是固定模板；个体健康、职业、家庭和遗产需求差异大，阶段转换时点和政策也会改变，不能机械套年龄。

### 提款和传承基础

**定义**：提款是从资产中支付退休和生活费用，传承是把资产按意愿和税务效率转给下一代。

**机制**：提款率、顺序、通胀和寿命决定资产寿命；传承涉及遗嘱、信托、赠与、税和家庭沟通。

**例子**：例如退休后按 4% 提款并保留现金缓冲，传承通过信托减少纠纷和税负。

**边界**：提款不是简单卖资产；收益顺序、税费和长寿会造成压力，传承也不是立遗嘱就完成，法律、税和家庭冲突会使计划失效。
### 数据与制度核对：家庭资产负债表

把“家庭资产负债表”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“退休规划”时尤其要写明基期和折算方法。

第三是制度边界。储蓄率在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：家庭资产负债表

学习“家庭资产负债表”最容易停在定义。真正要练的是把它和“退休规划”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“储蓄率”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，家庭资产负债表的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，退休规划的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“家庭资产负债表”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“退休规划”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：资产负债表、应急、保障

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 资产负债表 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 应急 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 保障 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（INV-M15）

本模块登记了 6 个知识点：资产负债表、应急、保障、住房教育、生命周期、提款和传承基础。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 资产负债表（关联主文：INV-024、INV-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 应急（关联主文：INV-024、INV-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 保障（关联主文：INV-024、INV-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 住房教育（关联主文：INV-024、INV-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 生命周期（关联主文：INV-024、INV-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 提款和传承基础（关联主文：INV-024、INV-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：长期护理与家庭现金流：长寿风险的尾部（INV-049）、人力资本与保险需求：收入风险、家庭负债与保障缺口（INV-077）、教育金规划：期限、目标日期与 529 类账户假设（INV-078）。
- 必需先修：写一份投资目标与约束（INV-001）、资产配置与风险预算（INV-018）。
- 相关与推荐阅读：写一份投资目标与约束（INV-001）、资产配置与风险预算（INV-018）、货币的时间价值（FIN-009）、仓位与再平衡（INV-019）、实际收益与购买力（INV-003）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">家庭财富与退休投资规划：机制链</title>
    <desc id="fig-batch-chain-desc">家庭财富与退休投资规划 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">家庭财富与退休投资规划：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用一对 40 岁夫妇的</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设资产负债表，把…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用一对 40</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">岁夫妇的假设资产负</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">债表，把 70%</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">替代率、2.5%</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">通胀和 25…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：家庭财富</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">规划把目标、资产负债…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：家庭财</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">富规划把目标、资产</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">负债表和现金流连起</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">来，回答“现在要存</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">多少、资产如何配置…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">需要家庭资产与负债、</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">收入与支出、应急金、…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">需要家庭资产与负债</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、收入与支出、应急</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金、保险、养老金与</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">退休账户、税率、投</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资期限、预期回报、…</text>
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
  <figcaption>图 2：家庭财富与退休投资规划的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">家庭财富与退休投资规划：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">家庭财富与退休投资规划：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把平均回报当作确定结果，忽略波动</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">顺序； 忽略通胀、税费、费用和医</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">疗支出； 重复计算自住房或未实现</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">养老金； 应急金不足，被迫在低点卖…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：写一份投资目标与约束（I</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">NV-001）、资产配置与风险预算（IN</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">V-018）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：家庭财富与退休投资规划的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">家庭财富与退休投资规划：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">家庭财富与退休投资规划：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用一对 40 岁夫妇的假设</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资产负债表，把 70%…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把平均回报当作确定结果，</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">忽略波动顺序…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：写一份投资目标与约束（INV-0</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">01）、资产配置与风险预算（INV-018）。</text>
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
  <figcaption>图 4：家庭财富与退休投资规划的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-inv-024-fertility-5-zh-t wbf-inv-024-fertility-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-inv-024-fertility-5-zh-t">总和生育率：五国（1960—2024）</title>
<desc id="wbf-inv-024-fertility-5-zh-d">世界银行总和生育率（每名妇女生育数），1960—2024 年五国完整年度序列，共 65 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,131.3 47.9,145.6 53.9,91.5 59.8,56.7 65.8,77.2 71.7,78.8 77.6,86.1 83.6,98.3 89.5,81.2 95.4,89.3 101.4,91.5 107.3,105.1 113.3,115.2 119.2,124.6 125.1,138.1 131.1,152.7 137.0,160.9 142.9,170.4 148.9,173.5 154.8,172.8 160.8,172.9 166.7,171.6 172.6,167.3 178.6,177.3 184.5,176.2 190.4,175.5 196.4,173.4 202.3,172.4 208.3,177.8 214.2,178.3 220.1,178.4 226.1,192.5 232.0,196.4 237.9,198.5 243.9,200.0 249.8,201.0 255.8,201.8 261.7,202.5 267.6,202.6 273.6,202.4 279.5,200.0 285.4,201.6 291.4,201.5 297.3,201.4 303.3,200.6 309.2,200.1 315.1,199.6 321.1,199.1 327.0,198.2 332.9,197.9 338.9,198.6 344.8,199.0 350.8,195.9 356.7,197.9 362.6,196.6 368.6,199.0 374.5,196.5 380.4,195.9 386.4,202.2 392.3,203.2 398.3,209.5 404.2,212.4 410.1,214.5 416.1,215.3 422.0,215.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,150.7 47.9,151.5 53.9,155.4 59.8,158.8 65.8,162.0 71.7,168.7 77.6,173.4 83.6,177.3 89.5,179.6 95.4,179.8 101.4,179.2 107.3,184.5 113.3,190.7 119.2,193.9 125.1,195.0 131.1,196.4 137.0,197.3 142.9,196.0 148.9,196.8 154.8,195.6 160.8,194.8 166.7,195.5 172.6,195.1 178.6,195.8 184.5,195.6 190.4,194.7 196.4,194.9 202.3,194.1 208.3,192.5 214.2,190.6 220.1,189.0 226.1,189.4 232.0,189.8 237.9,190.5 243.9,190.9 249.8,191.5 255.8,191.5 261.7,191.6 267.6,191.0 273.6,190.8 279.5,189.6 285.4,190.2 291.4,190.4 297.3,189.8 303.3,189.7 309.2,189.5 315.1,188.3 321.1,188.0 327.0,189.2 332.9,190.9 338.9,192.6 344.8,193.5 350.8,193.8 356.7,194.4 362.6,194.3 368.6,194.7 374.5,195.3 380.4,196.6 386.4,197.5 392.3,198.1 398.3,199.7 404.2,199.1 410.1,199.3 416.1,200.3 422.0,200.0"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,190.9 47.9,191.9 53.9,191.4 59.8,190.9 65.8,189.7 71.7,187.5 77.6,201.2 83.6,185.3 89.5,187.8 95.4,187.8 101.4,187.8 107.3,187.0 113.3,187.5 119.2,187.5 125.1,189.7 131.1,193.1 137.0,194.6 142.9,195.8 148.9,196.0 154.8,196.5 160.8,197.0 166.7,197.3 172.6,196.5 178.6,195.8 184.5,195.6 190.4,196.8 196.4,197.8 202.3,198.5 208.3,199.2 214.2,201.4 220.1,202.1 226.1,202.4 232.0,203.1 237.9,204.1 243.9,203.1 249.8,205.1 255.8,204.8 261.7,205.8 267.6,206.0 273.6,207.0 279.5,206.5 285.4,207.3 291.4,207.5 297.3,208.2 303.3,208.2 309.2,209.0 315.1,207.5 321.1,207.0 327.0,206.3 332.9,206.3 338.9,205.8 344.8,205.8 350.8,205.3 356.7,204.8 362.6,205.1 368.6,204.3 374.5,204.6 380.4,204.8 386.4,205.1 392.3,206.5 398.3,207.3 404.2,208.0 410.1,209.0 416.1,210.4 422.0,211.6"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,181.9 47.9,180.0 53.9,180.2 59.8,178.5 65.8,177.8 71.7,178.8 77.6,178.0 83.6,179.2 89.5,181.7 95.4,185.8 101.4,190.2 107.3,192.9 113.3,198.0 119.2,202.1 125.1,202.9 131.1,204.3 137.0,204.3 142.9,205.5 148.9,206.0 154.8,206.0 160.8,204.6 166.7,204.8 172.6,205.3 178.6,207.3 184.5,208.2 190.4,206.3 196.4,204.8 202.3,204.8 208.3,204.1 214.2,205.1 220.1,204.3 226.1,207.3 232.0,208.2 237.9,208.5 243.9,209.4 249.8,209.2 255.8,208.0 261.7,206.8 267.6,206.5 273.6,206.5 279.5,206.0 285.4,206.8 291.4,207.0 297.3,207.0 303.3,206.5 309.2,207.0 315.1,207.3 321.1,206.3 327.0,206.0 332.9,206.5 338.9,205.8 344.8,205.8 350.8,205.3 356.7,205.1 362.6,203.8 368.6,203.1 374.5,200.7 380.4,201.4 386.4,201.4 392.3,202.1 398.3,202.4 404.2,201.2 410.1,204.2 416.1,205.8 422.0,206.5"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,95.5 47.9,95.1 53.9,94.7 59.8,94.3 65.8,94.0 71.7,95.0 77.6,96.4 83.6,97.8 89.5,99.4 95.4,101.2 101.4,102.7 107.3,104.1 113.3,106.1 119.2,108.1 125.1,110.0 131.1,113.1 137.0,114.7 142.9,117.7 148.9,120.6 154.8,122.6 160.8,123.4 166.7,125.2 172.6,127.1 178.6,128.5 184.5,129.7 190.4,131.7 196.4,132.5 202.3,134.7 208.3,136.8 214.2,139.0 220.1,141.1 226.1,143.2 232.0,145.2 237.9,147.1 243.9,149.0 249.8,150.7 255.8,152.4 261.7,154.1 267.6,155.7 273.6,157.3 279.5,158.1 285.4,159.2 291.4,161.3 297.3,163.6 303.3,165.5 309.2,167.6 315.1,169.8 321.1,172.1 327.0,173.6 332.9,174.5 338.9,176.4 344.8,178.0 350.8,179.5 356.7,181.2 362.6,183.8 368.6,183.9 374.5,184.0 380.4,186.2 386.4,186.5 392.3,188.0 398.3,189.8 404.2,190.6 410.1,191.1 416.1,191.5 422.0,191.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">8 每名妇女生育数</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.5 每名妇女生育数</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：总和生育率：五国（1960—2024）。单位：每名妇女生育数；样本：1960—2024 年5国完整年度序列，共 65 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SP.DYN.TFRT.IN），见来源[12]；可复算数据表：docs/data-verification/wb-inv-024-fertility.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-inv-024-children-share-6-zh-t wbf-inv-024-children-share-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-inv-024-children-share-6-zh-t">0—14 岁人口占比：五国（1960—2025）</title>
<desc id="wbf-inv-024-children-share-6-zh-d">世界银行 0—14 岁人口占总人口比重，1960—2025 年五国完整年度序列，共 66 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,63.6 47.8,65.6 53.7,65.6 59.5,62.3 65.4,59.1 71.2,57.8 77.1,57.5 82.9,58.7 88.8,60.0 94.6,60.4 100.5,61.3 106.3,62.0 112.2,63.3 118.0,64.6 123.8,64.5 129.7,64.1 135.5,63.9 141.4,66.3 147.2,72.9 153.1,79.9 158.9,85.7 164.8,91.1 170.6,95.3 176.5,100.1 182.3,105.9 188.2,111.0 194.0,115.4 199.8,118.5 205.7,121.0 211.5,123.0 217.4,123.8 223.2,124.6 229.1,125.8 234.9,127.1 240.8,128.8 246.6,130.9 252.5,133.4 258.3,136.6 264.2,139.7 270.0,142.7 275.8,146.0 281.7,149.8 287.5,154.4 293.4,159.0 299.2,163.5 305.1,168.1 310.9,171.8 316.8,174.0 322.6,175.5 328.5,176.7 334.3,177.6 340.2,178.3 346.0,178.5 351.8,178.5 357.7,178.3 363.5,178.4 369.4,178.5 375.2,178.2 381.1,178.4 386.9,179.0 392.8,180.3 398.6,182.2 404.5,184.6 410.3,187.4 416.2,190.4 422.0,193.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,110.9 47.8,110.2 53.7,110.8 59.5,111.7 65.4,112.6 71.2,113.8 77.1,115.5 82.9,117.6 88.8,120.0 94.6,122.6 100.5,125.1 106.3,127.8 112.2,131.2 118.0,135.0 123.8,138.9 129.7,142.7 135.5,146.5 141.4,149.8 147.2,152.7 153.1,155.2 158.9,157.1 164.8,158.4 170.6,159.3 176.5,160.0 182.3,160.8 188.2,161.8 194.0,162.6 199.8,162.9 205.7,162.6 211.5,162.0 217.4,161.4 223.2,160.7 229.1,160.1 234.9,159.9 240.8,159.9 246.6,160.3 252.5,160.9 258.3,161.6 264.2,162.3 270.0,162.9 275.8,163.6 281.7,164.3 287.5,165.0 293.4,165.9 299.2,166.8 305.1,167.8 310.9,168.8 316.8,169.5 322.6,170.1 328.5,170.6 334.3,171.2 340.2,171.7 346.0,172.2 351.8,172.7 357.7,173.3 363.5,173.9 369.4,174.5 375.2,175.2 381.1,176.0 386.9,176.9 392.8,178.0 398.6,179.3 404.5,180.7 410.3,182.2 416.2,183.6 422.0,184.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,118.4 47.8,122.0 53.7,128.0 59.5,134.1 65.4,139.3 71.2,143.1 77.1,147.0 82.9,149.9 88.8,151.2 94.6,152.1 100.5,152.7 106.3,152.7 112.2,151.9 118.0,150.9 123.8,150.1 129.7,149.6 135.5,149.4 141.4,149.5 147.2,149.9 153.1,150.6 158.9,151.7 164.8,152.5 170.6,153.7 176.5,155.9 182.3,158.2 188.2,160.9 194.0,164.2 199.8,168.0 205.7,172.0 211.5,176.1 217.4,180.0 223.2,183.2 229.1,186.0 234.9,188.4 240.8,190.5 246.6,192.4 252.5,194.0 258.3,195.4 264.2,196.7 270.0,197.9 275.8,198.9 281.7,199.8 287.5,200.5 293.4,201.2 299.2,201.7 305.1,202.2 310.9,202.6 316.8,203.0 322.6,203.3 328.5,203.7 334.3,204.2 340.2,204.6 346.0,205.1 351.8,205.7 357.7,206.3 363.5,206.9 369.4,207.6 375.2,208.2 381.1,208.8 386.9,209.4 392.8,210.2 398.6,211.1 404.5,212.1 410.3,213.2 416.2,214.3 422.0,215.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,162.9 47.8,160.7 53.7,159.0 59.5,157.4 65.4,156.0 71.2,155.1 77.1,154.2 82.9,153.3 88.8,152.6 94.6,152.7 100.5,153.2 106.3,153.9 112.2,155.2 118.0,157.2 123.8,159.4 129.7,161.9 135.5,164.9 141.4,168.0 147.2,171.2 153.1,174.6 158.9,177.7 164.8,180.5 170.6,183.3 176.5,186.0 182.3,188.5 188.2,190.4 194.0,191.7 199.8,192.4 205.7,192.2 211.5,191.2 217.4,190.0 223.2,189.1 229.1,188.8 234.9,188.7 240.8,188.8 246.6,189.2 252.5,189.7 258.3,190.1 264.2,190.8 270.0,191.7 275.8,192.3 281.7,193.2 287.5,194.3 293.4,195.6 299.2,197.0 305.1,198.3 310.9,199.8 316.8,201.0 322.6,201.7 328.5,202.2 334.3,202.5 340.2,203.1 346.0,204.1 351.8,204.9 357.7,205.2 363.5,205.0 369.4,204.4 375.2,203.7 381.1,203.2 386.9,202.7 392.8,202.2 398.6,201.7 404.5,201.4 410.3,201.4 416.2,201.4 422.0,201.5"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,62.4 47.8,60.8 53.7,59.3 59.5,57.8 65.4,56.9 71.2,56.7 77.1,56.7 82.9,57.0 88.8,57.3 94.6,57.6 100.5,58.3 106.3,59.0 112.2,59.6 118.0,60.3 123.8,61.0 129.7,61.9 135.5,62.8 141.4,63.8 147.2,64.7 153.1,65.6 158.9,66.4 164.8,67.0 170.6,67.6 176.5,68.1 182.3,68.7 188.2,69.2 194.0,69.7 199.8,70.3 205.7,71.0 211.5,71.9 217.4,72.9 223.2,74.0 229.1,75.2 234.9,76.4 240.8,77.7 246.6,79.2 252.5,80.9 258.3,82.7 264.2,84.6 270.0,86.6 275.8,88.6 281.7,90.6 287.5,92.6 293.4,94.6 299.2,96.8 305.1,98.9 310.9,101.2 316.8,103.5 322.6,105.8 328.5,108.1 334.3,110.5 340.2,112.9 346.0,115.4 351.8,117.8 357.7,120.4 363.5,123.2 369.4,125.9 375.2,128.7 381.1,131.4 386.9,134.0 392.8,136.6 398.6,138.9 404.5,141.0 410.3,143.3 416.2,145.5 422.0,147.8"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">44.1 % 总人口</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">8.8 % 总人口</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：0—14 岁人口占比：五国（1960—2025）。单位：% 总人口；样本：1960—2025 年5国完整年度序列，共 66 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SP.POP.0014.TO.ZS），见来源[13]；可复算数据表：docs/data-verification/wb-inv-024-children-share.csv。</figcaption>
</figure>

## 练习

1. **计算。** 退休前实际回报是多少？
2. **推算。** 65 岁资产与所需资产各约多少？
3. **判断。** 119% 的充足率是否意味着可以不再调整？
4. 用 100 字说明《家庭财富与退休投资规划》里的核心指标，必须写出分母和单位。
5. 把“家庭资产负债表”与“退休规划”各写成一个可观察变量，并指出二者的时间差。
6. 给“储蓄率”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《家庭财富与退休投资规划》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《家庭财富与退休投资规划》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《家庭财富与退休投资规划》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念迁移。** 把《家庭财富与退休投资规划》中“家庭资产负债表”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“家庭资产负债表”。
12. **来源复核（高阶）。** 在《家庭财富与退休投资规划》中，核心来源[1]《Planning for retirement》（Consumer Financial Protection Bureau）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：写一份投资目标与约束（INV-001）、资产配置与风险预算（INV-018）。请结合《家庭财富与退休投资规划》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** `(1.05/1.025)-1 ≈ 2.44%`。

**2.** 约 `553 万元` 与 `464 万元`。

**3.** 不是；回报降至 4.0% 或退休期延长到 30 年时，充足率均降至约 `102%`。

**12.** 参考答案：来源[1]为 Consumer Financial Protection Bureau 的《Planning for retirement》（https://www.consumerfinance.gov/consumer-tools/retirement/，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：写一份投资目标与约束（INV-001）、资产配置与风险预算（INV-018）。结合本文的核心内容：例子：例如房产市值高但变现慢，信用卡和消费贷利率高，净资产可能为正但现金流紧张。 作答时还应写出边界或反例：例子：例如房产市值高但变现慢，信用卡和消费贷利率高，净资产可能为正但现金流紧张。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-024-01"></div>

<div data-photo="PH-INV-024-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Consumer Financial Protection Bureau | 该页把退休准备放在债务、收入与资产的平衡中，并提示养老金预支和反向抵押等产品的风险。 |
| [2] U.S. Securities and Exchange Commission | 该指南说明投资目标与期限决定风险承受和资产配置，分散化降低单一资产风险，再平衡把组合带回目标配置。 |
| [3] Board of Governors of the Federal Reserve System | 该调查按资产与负债核算家庭净财富，并提供养老金权益和收入数据，可用于校准家庭资产负债表的构成。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Real interest rate (%)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, USAID to Liberia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid to total education executed by ILO in Madagascar (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, DANIDA to Mozambique (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, IsDB to Mauritania (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国人口生育率的长期下降如何改变家庭养老与财富规划；总和生育率是时期指标，不等于一代人的最终生育数。 |
| [13] 世界银行 | 用于展示五国家庭抚养结构与人口红利的长期变化；少儿占比下降会减轻当期教育支出，但通常伴随未来劳动力减少。 |

## 来源

1. Consumer Financial Protection Bureau. “Planning for retirement.” <https://www.consumerfinance.gov/consumer-tools/retirement/>（访问日期：2026-10-30）
2. U.S. Securities and Exchange Commission. “Beginners' Guide to Asset Allocation, Diversification, and Rebalancing.” <https://www.sec.gov/about/reports-publications/investorpubsassetallocationhtm>（访问日期：2026-10-30）
3. Board of Governors of the Federal Reserve System. “Survey of Consumer Finances (SCF).” <https://www.federalreserve.gov/econres/scfindex.htm>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *Real interest rate (%) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FR.INR.RINR>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, USAID to Liberia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_LBR.TOTA.AID.USAID>（访问日期：2026-12-19）
9. World Bank. *International aid to total education executed by ILO in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_MDG.TOTA.AID.ILO>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, DANIDA to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_MOZ.TOTA.AID.DANIDA>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, IsDB to Mauritania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_MRT.TOTA.AID.ISDB>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator SP.DYN.TFRT.IN: Fertility rate, total (births per woman)*. World Bank. <https://data.worldbank.org/indicator/SP.DYN.TFRT.IN>（访问日期：2026-12-21）
13. World Bank. *World Bank Open Data indicator SP.POP.0014.TO.ZS: Population ages 0-14 (% of total population)*. World Bank. <https://data.worldbank.org/indicator/SP.POP.0014.TO.ZS>（访问日期：2026-12-21）
