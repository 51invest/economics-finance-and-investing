---
lang: zh-CN
title: 增长与生产率
slug: growth-and-productivity
summary: 经济增长来自投入增加与生产率提高；人均产出能否持续上升，取决于劳动生产率，而不是单纯延长劳动时间。
---


## 定义

**经济增长**（economic growth）是实际产出（通常用实际 GDP 衡量）的持续增加；**劳动生产率**（labor productivity）是单位劳动投入创造的产出，常用每小时工作的实际 GDP 衡量 [1]。**全要素生产率**（total factor productivity，TFP）是产出增长中不能由资本和劳动等可测投入解释的部分，常被用作技术、组织与效率变化的综合代理 [2]。

## 直觉

一个经济体可以通过两种方式生产更多：让更多人工作更长时间，或让每个人每小时生产更多。前者受人口与劳动参与率限制，后者可以持续多年。两台同样的机器，由受过更多训练、采用更好流程的工人操作，产出会不同；这体现了人力资本、技术与组织方式的作用 [1]。

## 正式表达

设 `Y` 为实际 GDP，`H` 为总劳动小时，`N` 为人口，则：

`劳动生产率 = Y ÷ H`；

`人均 GDP = Y ÷ N = (Y ÷ H) × (H ÷ N)`。

`Y` 按同一基期不变价计，`劳动生产率` 的单位是「不变价货币/小时」，`人均 GDP` 的单位是「不变价货币/人」；`H` 的单位是小时，`N` 的单位是人。增长率用 `g_X = (X_t ÷ X_{t-1} - 1) × 100%` 计算。对小变化，`g_人均GDP ≈ g_Y - g_N`，`g_劳动生产率 ≈ g_Y - g_H`。若每年按固定速率 `g` 复合增长，则 `期末值 = 期初值 × (1 + g)^年数` [1]；已知期初、期末值和年数时，年均增速为 `(期末值 ÷ 期初值)^(1 ÷ 年数) - 1`。生产函数可写为 `Y = A × F(K, H)`，其中 `K` 为资本存量，`A` 为全要素生产率；`A` 上升表示同样投入能生产更多 [2]。

## 适用条件

1. **实际值口径。** 比较增长应使用同一基期、同一价格口径的实际 GDP；名义增长包含通胀。公开的人均 GDP 增长多为同比百分比，例如世界银行「人均 GDP 增长（annual %）」按 2015 年不变价美元统计 [3]，跨国或跨期比较要先核对基期与币种。
2. **劳动投入口径。** 按小时计算与按就业人数计算的生产率不同；工时缩短时，人均产出可能下降而小时产出上升。
3. **资本深化有边界。** 在常见生产函数假设下，资本/劳动上升的边际产出递减；仅靠堆资本难以维持长期人均增长。
4. **TFP 是残差。** 它包含技术、组织与配置效率，也包含测量误差和未观测投入，不能直接等同于“技术进步”。
5. **增长不等于福利。** GDP 不覆盖分配、环境、家务劳动与闲暇；人均 GDP 上升也不表示每个家庭都改善。

边界说明：本篇登记的 OpenStax 20.2/20.3 页面并不表述 70 法则、资本边际产出递减以及两种生产率口径的区别；本文把这三点作为教科书通识与模型假设给出，属于方法学表述，不是登记来源的引证结论。

## 例子与计算

假设某经济体实际 GDP 年增长 3.0%，劳动小时增长 1.0%，人口增长 0.5%。按近似分解：

- 劳动生产率增长 ≈ `3.0%-1.0% = 2.0%`；
- 人均劳动小时增长 ≈ `1.0%-0.5% = 0.5%`；
- 人均 GDP 增长 ≈ `2.0% + 0.5% = 2.5%`，也可写成 `3.0%-0.5% = 2.5%`。

| 项目 | 假设年增长率 |
| --- | ---: |
| 实际 GDP | 3.0% |
| 劳动小时 | 1.0% |
| 人口 | 0.5% |
| 劳动生产率（推算） | 约 2.0% |
| 人均 GDP（推算） | 约 2.5% |

以上数字均为教学假设，不是任何国家的统计数据，表中的假设增长率与推算增长率都以 %/年 计；加法分解忽略复利交叉项，精确值会略有差异。

<figure>
  <svg role="img" aria-labelledby="fig-grw-title fig-grw-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-grw-title">产出、劳动与人口的增长率</title>
    <desc id="fig-grw-desc">三根零基线柱，比例每百分点四十像素：实际国内生产总值增长百分之三柱高一百二十像素，劳动小时增长百分之一柱高四十像素，人口增长百分之零点五柱高二十像素。另以文字标出推算的劳动生产率约百分之二与人均国内生产总值约百分之二点五。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="60" width="60" height="120" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="190" y="140" width="60" height="40" fill="var(--accent)" opacity="0.6"></rect>
    <rect x="290" y="160" width="60" height="20" fill="var(--accent)" opacity="0.4"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">年增长率（%，零基线，每 1 个百分点 = 40 像素）</text>
      <text x="106" y="55">3.0%</text>
      <text x="206" y="135">1.0%</text>
      <text x="306" y="155">0.5%</text>
      <text x="96" y="200">实际 GDP</text>
      <text x="200" y="200">劳动小时</text>
      <text x="304" y="200">人口</text>
      <text x="60" y="38" fill="var(--gold)">推算：劳动生产率 ≈ 2.0%（3.0 − 1.0）；人均 GDP ≈ 2.5%（3.0 − 0.5）</text>
    </g>
  </svg>
  <figcaption>图 1：三根零基线柱给出假设的总增长率（实际 GDP 3.0%、劳动小时 1.0%、人口 0.5%，每百分点 40 像素），推算出的劳动生产率 2.0% 与人均 GDP 2.5% 用文字标注而不是柱高表示，因为它们是差值而非同一口径的水平量。数值为教学假设。</figcaption>
</figure>

## 常见误解

**经济增长就是生产率提高。** 增长也可能来自劳动投入增加；生产率只是单位投入的产出。

**GDP 增长 3%，人均也增长 3%。** 人口增长会稀释人均增长；本例中人均增长约为 2.5%。

**资本积累越多，增长一定越快。** 资本深化受边际产出递减约束，持续增长还需要人力资本、技术与制度改进。

**生产率提高等于工人更辛苦。** 生产率可以由技术、组织、教育和规模经济推动，未必增加劳动时间。

<!-- kp-supplement:start -->
## 知识点精读

### 资本积累

**定义**：资本积累是储蓄转化为机器、建筑、基础设施和软件等生产性资产，提高未来产出。

**机制**：追加资本受边际报酬递减约束；储蓄率、投资效率、折旧和融资体系决定资本存量增长。

**例子**：例如一国把更多储蓄投入港口和电网，运输和交易成本下降，企业投资更容易。

**边界**：资本积累不是无限增长引擎；低效项目、维护不足和资本外流会降低回报，技术不进步时边际收益会下降。

### 人口

**定义**：人口通过劳动供给、需求规模、储蓄和创新能力影响经济，数量、年龄结构与质量都重要。

**机制**：人口增长扩大劳动和市场规模，也增加抚养和基础设施需求；生育率、寿命和迁移决定结构变化。

**例子**：例如年轻人口多的国家劳动供给充足，但若教育投入不足，人口红利也可能变成就业压力。

**边界**：人口不是越多越好；资源、就业、女性劳动参与和养老负担决定红利能否实现，预测也受迁移和生育行为影响。

### 技术

**定义**：技术是生产商品服务所需的知识、工艺和组织方法，技术进步提高全要素生产率。

**机制**：创新通过研发、学习、扩散和竞争提升效率；技术采用还取决于技能、资本、基础设施和制度。

**例子**：例如工厂采用自动化排产，减少停机和库存，同样的人力和设备产出更多。

**边界**：新技术不必然转化为生产率；试点失败、工人技能不足、数据质量和组织阻力会造成“生产率悖论”。

### 人力资本

**定义**：人力资本是教育、培训、健康和经验形成的生产能力和解决问题的能力。

**机制**：教育和技能提高劳动边际产出，健康减少缺勤和认知损耗；投资回报受质量、匹配和劳动力需求影响。

**例子**：例如护士接受急救培训后，同样工时能处理更多病患并降低差错。

**边界**：受教育年限不等于能力；学校质量、专业错配、技能过时和健康不平等会使回报差异很大。

### 生产率

**定义**：生产率是单位投入得到的产出，常用劳动生产率、资本生产率和全要素生产率衡量。

**机制**：生产率由技术、资本深化、技能、管理和资源配置决定；跨企业资源错配会拖累总量。

**例子**：例如两名工人一天组装 20 台设备而非 10 台，劳动生产率翻倍；但若设备更贵，资本回报未必提高。

**边界**：生产率不是道德评价；测量受工时、质量、无形投资和行业差异影响，裁员短期提高人均产出也可能损失能力。

### 增长核算和内生增长基础

**定义**：增长核算把产出增长分解为资本、劳动和全要素生产率贡献；内生增长把技术进步来源纳入模型。

**机制**：增长核算用要素份额加权投入增长，余项即 TFP；内生增长强调研发、人力资本、知识和规模报酬。

**例子**：例如一国资本增长 5%、劳动增长 2%，按份额贡献 3.5 个百分点，余下增长来自效率提升。

**边界**：增长核算的余项是“未知”而非纯技术；测量误差、要素份额变化和制度质量会混淆，内生增长模型也依赖可检验假设。
### 数据与制度核对：经济增长

把“经济增长”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“劳动生产率”时尤其要写明基期和折算方法。

第三是制度边界。全要素生产率在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：经济增长

学习“经济增长”最容易停在定义。真正要练的是把它和“劳动生产率”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“全要素生产率”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，经济增长的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，劳动生产率的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“经济增长”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“劳动生产率”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：资本积累、人口、技术

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 资本积累 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 人口 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 技术 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（ECO-M09）

本模块登记了 6 个知识点：资本积累、人口、技术、人力资本、生产率、增长核算和内生增长基础。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 资本积累（关联主文：ECO-017、ECO-037）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 人口（关联主文：ECO-017、ECO-037）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 技术（关联主文：ECO-017、ECO-037）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 人力资本（关联主文：ECO-017、ECO-037）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 生产率（关联主文：ECO-017、ECO-037）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 增长核算和内生增长基础（关联主文：ECO-017、ECO-037）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：全要素生产率与增长核算：索洛余值、资本深化与技术扩散（ECO-083）、人口转型、储蓄率与潜在增长（ECO-098）。
- 先修：GDP 与国民经济核算（ECO-011）、投资与资本形成（ECO-016）。
- 进一步阅读：经济周期（ECO-018）、价格指数与通胀（ECO-013）。
- 投资分析：实际收益与购买力（INV-003）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">增长与生产率：机制链</title>
    <desc id="fig-batch-chain-desc">增长与生产率 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">增长与生产率：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">经济增长来自投入增加</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">与生产率提高；人均产…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">经济增长来自投入增</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">加与生产率提高；人</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">均产出能否持续上升</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，取决于劳动生产率</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，而不是单纯延长劳…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：经济增长（econo</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">mic growth）是实际…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：经济增长（eco</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nomic growth）是</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">实际产出（通常用实</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">际 GDP 衡量）的持</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">续增加；劳动生产率…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设某经济体实际</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">GDP 年增长 3.0%，劳…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设某经济体实际</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP 年增长 3.0%，</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">劳动小时增长 1.0%</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，人口增长 0.5%。</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">按近似分解…</text>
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
  <figcaption>图 2：增长与生产率的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">增长与生产率：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">增长与生产率：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">实际值口径。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">经济增长就是生产率提高。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：增长与生产率的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">增长与生产率：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">增长与生产率：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">经济增长来自投入增加与生</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产率提高；人均产出能否持…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">实际值口径。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">经济增长就是生产率提高。</text>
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
  <figcaption>图 4：增长与生产率的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-017-gdppc-5-zh-t wbf-eco-017-gdppc-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-017-gdppc-5-zh-t">人均 GDP（2015 年不变价）：五国长期水平（1990—2024）</title>
<desc id="wbf-eco-017-gdppc-5-zh-d">世界银行人均 GDP（2015 年不变价美元），按千美元换算；1990—2024 年五国完整年度观测，共 35 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.4 53.2,214.2 64.4,213.9 75.5,213.6 86.7,213.2 97.9,212.9 109.1,212.6 120.2,212.2 131.4,211.9 142.6,211.6 153.8,211.2 164.9,210.8 176.1,210.3 187.3,209.7 198.5,209.1 209.6,208.3 220.8,207.3 232.0,206.0 243.2,205.1 254.4,204.1 265.5,202.8 276.7,201.6 287.9,200.5 299.1,199.4 310.2,198.2 321.4,197.0 332.6,195.8 343.8,194.5 354.9,193.1 366.1,191.8 377.3,191.3 388.5,189.2 399.6,188.3 410.8,186.7 422.0,185.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,122.8 53.2,124.2 64.4,122.2 75.5,120.9 86.7,118.3 97.9,116.8 109.1,114.3 120.2,111.0 131.4,107.5 142.6,103.6 153.8,100.3 164.9,100.4 176.1,99.5 187.3,97.2 198.5,93.8 209.6,90.7 220.8,88.4 232.0,87.1 243.2,88.1 254.4,92.5 265.5,90.3 276.7,89.3 287.9,87.4 299.1,85.7 310.2,83.5 321.4,80.6 332.6,79.2 343.8,76.8 354.9,73.5 366.1,70.6 377.3,74.2 388.5,65.7 399.6,62.8 410.8,59.5 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,147.5 53.2,145.4 64.4,145.0 75.5,145.6 86.7,145.1 97.9,143.6 109.1,141.6 120.2,140.7 131.4,142.3 142.6,142.7 153.8,140.6 164.9,140.5 176.1,140.7 187.3,139.8 198.5,138.2 209.6,136.7 220.8,135.6 232.0,134.2 243.2,135.2 254.4,140.1 265.5,136.9 276.7,136.9 287.9,135.5 299.1,133.7 310.2,132.9 321.4,131.3 332.6,130.6 343.8,129.2 354.9,128.3 366.1,128.5 377.3,132.0 388.5,128.6 399.6,127.0 410.8,125.9 422.0,125.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,145.4 53.2,142.4 64.4,141.4 75.5,142.7 86.7,141.0 97.9,140.1 109.1,139.5 120.2,138.2 131.4,136.6 142.6,134.9 153.8,132.7 164.9,131.4 176.1,131.8 187.3,132.3 198.5,131.3 209.6,130.5 220.8,127.1 232.0,124.3 243.2,123.3 254.4,128.3 265.5,124.5 276.7,119.2 287.9,118.9 299.1,118.7 310.2,117.0 321.4,116.1 332.6,114.6 343.8,112.0 354.9,111.1 366.1,110.2 377.3,114.5 388.5,110.5 399.6,108.5 410.8,109.8 422.0,110.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 53.2,215.3 64.4,215.3 75.5,215.2 86.7,215.2 97.9,215.1 109.1,215.0 120.2,215.0 131.4,214.9 142.6,214.8 153.8,214.8 164.9,214.7 176.1,214.7 187.3,214.6 198.5,214.4 209.6,214.3 220.8,214.2 232.0,214.0 243.2,214.0 254.4,213.8 265.5,213.6 276.7,213.5 287.9,213.4 299.1,213.2 310.2,213.0 321.4,212.8 332.6,212.5 343.8,212.3 354.9,212.1 366.1,212.0 377.3,212.3 388.5,211.9 399.6,211.6 410.8,211.2 422.0,210.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">72.2 千美元（2015 年不变价）</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-4.8 千美元（2015 年不变价）</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：人均 GDP（2015 年不变价）：五国长期水平（1990—2024）。单位：千美元（2015 年不变价）；样本：1990—2024 年5国完整年度序列，共 35 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（NY.GDP.PCAP.KD），见来源[3]；可复算数据表：docs/data-verification/wb-eco-017-gdppc.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-017-gdp-per-capita-ppp-6-zh-t wbf-eco-017-gdp-per-capita-ppp-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-017-gdp-per-capita-ppp-6-zh-t">人均 GDP（PPP，2021 年不变国际元）：五国（1990—2025）</title>
<desc id="wbf-eco-017-gdp-per-capita-ppp-6-zh-d">世界银行人均 GDP（购买力平价，2021 年不变国际元）年度序列，1990—2025 年五国完整年度数据，共 36 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 52.9,215.0 63.7,214.5 74.6,214.0 85.4,213.4 96.3,212.9 107.1,212.4 118.0,211.9 128.9,211.4 139.7,210.9 150.6,210.3 161.4,209.6 172.3,208.8 183.1,207.9 194.0,206.8 204.9,205.5 215.7,204.0 226.6,201.9 237.4,200.4 248.3,198.8 259.1,196.7 270.0,194.8 280.9,193.1 291.7,191.3 302.6,189.4 313.4,187.5 324.3,185.6 335.1,183.5 346.0,181.3 356.9,179.2 367.7,178.3 378.6,174.9 389.4,173.5 400.3,171.0 411.1,168.6 422.0,166.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,125.3 52.9,126.6 63.7,124.7 74.6,123.4 85.4,120.7 96.3,119.3 107.1,116.7 118.0,113.5 128.9,110.0 139.7,106.1 150.6,102.8 161.4,102.9 172.3,102.0 183.1,99.7 194.0,96.3 204.9,93.2 215.7,90.9 226.6,89.6 237.4,90.7 248.3,95.1 259.1,92.8 270.0,91.8 280.9,90.0 291.7,88.2 302.6,86.0 313.4,83.2 324.3,81.8 335.1,79.4 346.0,76.1 356.9,73.1 367.7,76.8 378.6,68.3 389.4,65.3 400.3,62.1 411.1,59.3 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,142.7 52.9,140.4 63.7,140.0 74.6,140.7 85.4,140.1 96.3,138.4 107.1,136.2 118.0,135.2 128.9,136.9 139.7,137.4 150.6,135.1 161.4,135.1 172.3,135.2 183.1,134.2 194.0,132.4 204.9,130.9 215.7,129.6 226.6,128.1 237.4,129.2 248.3,134.5 259.1,131.1 270.0,131.1 280.9,129.5 291.7,127.6 302.6,126.6 313.4,124.9 324.3,124.1 335.1,122.5 346.0,121.6 356.9,121.8 367.7,125.6 378.6,121.9 389.4,120.2 400.3,119.0 411.1,118.8 422.0,117.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,129.5 52.9,125.7 63.7,124.5 74.6,126.0 85.4,124.0 96.3,122.8 107.1,122.1 118.0,120.4 128.9,118.4 139.7,116.3 150.6,113.5 161.4,112.0 172.3,112.4 183.1,113.0 194.0,111.8 204.9,110.8 215.7,106.5 226.6,103.1 237.4,101.8 248.3,108.0 259.1,103.3 270.0,96.6 280.9,96.3 291.7,96.0 302.6,93.8 313.4,92.7 324.3,90.8 335.1,87.6 346.0,86.4 356.9,85.3 367.7,90.7 378.6,85.7 389.4,83.2 400.3,84.8 411.1,85.1 422.0,84.8"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,214.3 52.9,214.4 63.7,214.2 74.6,214.1 85.4,213.9 96.3,213.6 107.1,213.3 118.0,213.2 128.9,213.0 139.7,212.6 150.6,212.5 161.4,212.3 172.3,212.2 183.1,211.8 194.0,211.3 204.9,210.9 215.7,210.4 226.6,209.9 237.4,209.7 248.3,209.1 259.1,208.5 270.0,208.1 280.9,207.6 291.7,207.1 302.6,206.4 313.4,205.5 324.3,204.6 335.1,203.8 346.0,203.0 356.9,202.6 367.7,203.7 378.6,202.3 389.4,201.2 400.3,200.1 411.1,198.9 422.0,197.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">82952 2021 年不变国际元</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-4354 2021 年不变国际元</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：人均 GDP（PPP，2021 年不变国际元）：五国（1990—2025）。单位：2021 年不变国际元；样本：1990—2025 年5国完整年度序列，共 36 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（NY.GDP.PCAP.PP.KD），见来源[12]；可复算数据表：docs/data-verification/wb-eco-017-gdp-per-capita-ppp.csv。</figcaption>
</figure>

## 练习

1. **概念辨别：** 实际 GDP 增长 4.0%，劳动小时增长 2.0%，劳动生产率约增长多少？
2. **计算：** 人均实际 GDP（教学假设值，同一基期不变价，单位：元）从 20,000 增至 24,000，历时 10 年。求年复合增长率；按该速度，翻倍约需多少年（用 70 法则估算：翻倍年数 ≈ `70 ÷ 年增长率百分数`）？
3. **适用条件：** 为什么只靠增加资本存量难以让人均产出持续高速增长？
4. 用 100 字说明《增长与生产率》里的核心指标，必须写出分母和单位。
5. 把“经济增长”与“劳动生产率”各写成一个可观察变量，并指出二者的时间差。
6. 给“全要素生产率”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《增长与生产率》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《增长与生产率》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《增长与生产率》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念迁移。** 把《增长与生产率》中“经济增长”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **证据分级。** 从《增长与生产率》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
12. **来源复核（高阶）。** 在《增长与生产率》中，核心来源[1]《Principles of Economics 3e, 20.2 Labor Productivity and Economic Growth》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：GDP 与国民经济核算（ECO-011）、投资与资本形成（ECO-016）。请结合《增长与生产率》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 约 `4.0%-2.0% = 2.0%`。这是近似分解，精确值为 `1.04 ÷ 1.02 - 1 ≈ 1.96%`。

**2.** `(24,000 ÷ 20,000)^(1/10) - 1 ≈ 1.84%`；翻倍时间约 `70 ÷ 1.84 ≈ 38` 年。

**3.** 资本/劳动上升会遇到边际产出递减；持续增长需要技术进步、人力资本、组织效率和制度改善，且要扣除人口增长与折旧。

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 20.2 Labor Productivity and Economic Growth》（https://openstax.org/books/principles-economics-3e/pages/20-2-labor-productivity-and-economic-growth，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：GDP 与国民经济核算（ECO-011）、投资与资本形成（ECO-016）。结合本文的核心内容：经济增长（economic growth）是实际产出（通常用实际 GDP 衡量）的持续增加；劳动生产率（labor productivity）是单位劳动投入创造的产出，常用每小时工作的实际 GDP 衡量 [1]。 作答时还应写出边界或反例：实际值口径。 比较增长应使用同一基期、同一价格口径的实际 GDP；名义增长包含通胀。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-017-01"></div>

<div data-photo="PH-ECO-017-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 劳动生产率是单位劳动投入创造的产出价值；人力资本、技术变化与规模经济是其决定因素；人均 GDP 的持续增长依赖生产率提高或互补的资本增加；复合增长可用 GDP 期初值 × (1 + 增长率)^年数 计算。 |
| [2] OpenStax | 物质资本、人力资本与技术是经济增长的组成部分；资本深化指人均资本水平上升；增长核算研究分解各投入与生产率的贡献；人均生产函数把产出写成人均资本、人均人力资本与技术的函数。 |
| [3] World Bank | 该指标表示人均 GDP 相对上一年的百分比变化，采用 2015 年不变价美元序列；数据来自各国官方统计、OECD 与世界银行工作人员估算。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Households and NPISHs Final consumption expenditure per capita growth (annual %)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Adjusted net national income per capita (annual % growth)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“GNI per capita growth (annual %)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Renewable electricity (% in total electricity output)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Net ODA received per capita (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国人均 GDP（2021 年不变国际元）长期水平；人均产出不等于生产率增速或福利。 |

## 来源

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "20.2 Labor Productivity and Economic Growth." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/20-2-labor-productivity-and-economic-growth>（访问日期：2026-10-30）
2. 同上书，"20.3 Components of Economic Growth." <https://openstax.org/books/principles-economics-3e/pages/20-3-components-of-economic-growth>（访问日期：2026-10-30）
3. World Bank. "GDP per capita growth (annual %)." CC BY-4.0. <https://data.worldbank.org/indicator/NY.GDP.PCAP.KD.ZG>（访问日期：2026-10-30）
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
7. World Bank. *Households and NPISHs Final consumption expenditure per capita growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.CON.PRVT.PC.KD.ZG>（访问日期：2026-12-19）
8. World Bank. *Adjusted net national income per capita (annual % growth) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.NNTY.PC.KD.ZG>（访问日期：2026-12-19）
9. World Bank. *GNI per capita growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GNP.PCAP.KD.ZG>（访问日期：2026-12-19）
10. World Bank. *Renewable electricity (% in total electricity output) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/4.1_SHARE.RE.IN.ELECTRICITY>（访问日期：2026-12-19）
11. World Bank. *Net ODA received per capita (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.ODA.ODAT.PC.ZS>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator NY.GDP.PCAP.PP.KD: GDP per capita, PPP (constant 2021 international $)*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.PCAP.PP.KD>（访问日期：2026-12-21）
