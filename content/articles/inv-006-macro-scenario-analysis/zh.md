---
lang: zh-CN
title: 宏观情景分析
slug: macro-scenario-analysis
summary: 把宏观判断写成可复算的条件情景：基线、通胀上行与衰退路径，再映射到组合暴露；示例数字均为假设，不构成预测或建议。
---


## 问题与输出

宏观情景分析把增长、通胀与政策判断转成少量内部一致、可复算的条件路径，回答组合或公司的现金流与估值会受多大影响。输出是情景表、暴露映射、损益区间、触发条件与复核日期；它不预测未来，也不自动给出买卖指令。

## 输入与数据要求

- 期限与决策：例如 12 个月配置复核。
- 宏观变量：实际 GDP、CPI、失业率、政策利率、10 年期收益率、信用利差、汇率与商品价格；注明频率、单位与取数日期。
- 起点：最新实际值、发布机构、版本；预测值标明来源。
- 暴露：按地区、币种、行业、久期与浮动利率债务拆分；公司分析匹配收入与成本币种。

## 假设

以下数字为教学假设，不是预测，也不对应任何时点的实际数据：期限 12 个月；组合 60% 全球股票、40% 债券；基线为实际 GDP +2.5%、CPI 同比 +2.5%、政策利率 4.0%、10 年期收益率 4.2%、组合收益 +6%；衰退情景为实际 GDP -1.0%、CPI 同比 +1.5%、政策利率 2.5%、10 年期收益率 3.0%、组合收益 -18%；通胀上行情景为实际 GDP +0.5%、CPI 同比 +5.0%、政策利率 6.0%、10 年期收益率 5.2%、组合收益 -10%。本例不给概率，期望值只在步骤中作为算法演示出现。与本公开数据快照对照（快照日 2026-10-29）：`US_INFLATION_POLICY_RATE` 的 2026-09 有效联邦基金利率为 3.749%／年，`US_TREASURY_YIELD_CURVE` 的 2026-09 十年期国债日均为 4.989%、最新一期为 4.98%。基线的 4.0% 比 2026-09 的 3.749% 高约 0.25 个百分点，4.2% 比同月日均 4.989% 低约 0.79 个百分点（比最新一期 4.98% 低 0.78 个百分点），只用于演示情景映射，不得当作当前市场条件；要把情景接到真实起点，须换用快照读数并同步改写全例。

## 步骤

1. 写决策与期限，确定情景服务哪个决定。
2. 建基线：用最新实际值和公开预测作起点，记录机构、日期与关键假设 [1][2]。
3. 建两三个替代情景，检查一致性：名义 GDP 增速约等于实际 GDP 增速加 GDP 平减指数；政策利率与增长、通胀方向不矛盾；信用利差与衰退深度匹配。
4. 映射暴露：按地区、币种、利率和信用敏感度拆分现金流；弹性系数要写来源。
5. 计算影响：先算一阶影响，再考虑政策反应、违约与流动性；结果写成区间。
6. 决定是否给概率：没有证据就保留区间；若给概率，说明主观性并计算期望值。
7. 设触发条件，例如 CPI 超基线 1 个百分点、政策利率变动 50 个基点、信用利差扩大 200 个基点。

公式：`E(r) = Σ p_i × r_i`，`Σ p_i = 1`。若概率为 50%、30%、20%，对应收益 +6%、-18%、-10%，则 `E(r) = 0.5×6% + 0.3×(-18%) + 0.2×(-10%) = -4.4%`；这只是该组主观概率的加权值。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-006-chain-title fig-inv-006-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-006-chain-title">宏观情景分析：三段判断链</title>
    <desc id="fig-inv-006-chain-desc">定决策：期限与服务对象；映射暴露：地区、币种、利率与信用；设触发：CPI、利率、信用利差</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">定决策</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">期限与服务对象</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">映射暴露</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">地区、币种、利率与信用</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">设触发</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">CPI、利率、信用利差</text>
  </svg>
  <figcaption>图 1：宏观情景分析的三段判断链——定决策 → 映射暴露 → 设触发。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 结果解读

情景分析的价值是暴露与脆弱性，不是精确点位。基线说明按假设走会怎样；替代情景说明哪些变量会让结果翻转。美联储把压力测试情景称为假设而非经济预测，IMF 也把预测条件称为工作假设 [1][2]。因此，-18% 到 +6% 的区间比 -4.4% 的单一数字更接近方法本意；概率分布明显变化时，期望值可能改变符号。还要看压力下相关性与流动性。

## 失败条件

- 情景只换 GDP 数字，通胀、政策利率与信用利差互相矛盾；
- 基线没有取数日期或版本，无法复算；
- 把情景概率写成客观频率，制造虚假精确；
- 只做一阶影响，忽略政策反应、违约与流动性；
- 暴露按注册地而非收入与成本币种拆分，重复计算；
- 只给一个下行情景，漏掉滞胀；
- 把情景结果直接当预测或交易建议。

## 验证

1. 用实际 GDP、通胀与名义 GDP 的关系复算情景表。
2. 检查政策利率路径与增长、通胀叙事是否一致。
3. 用历史阶段或样本外数据比较影响的方向与量级。
4. 把弹性、概率和起点各改一次，看结论是否稳健。
5. 让另一人凭输入表复现组合收益。

## 复现

情景表列出情景名称、期限、概率（可空）、GDP、CPI、政策利率、10 年期收益率、信用利差、股票与债券收益、组合收益、关键假设、来源与取数日期，并附暴露表和公式；没有概率时写明“不计算期望值”。

<!-- kp-supplement:start -->
## 知识点精读

### 增长通胀

**定义**：增长影响盈利、就业和风险偏好，通胀影响成本、利率和估值，两者组合决定宏观环境。

**机制**：增长强、通胀温和通常利好风险资产；增长弱、通胀高（滞胀）压缩利润和估值，政策空间受限。

**例子**：例如需求强劲但工资上涨温和，企业利润和股票可能受益；能源冲击则同时推高成本。

**边界**：增长和通胀不是单一数据；领先指标、基数、地区和分配差异很大，市场也可能已提前定价。

### 政策信用

**定义**：政策通过利率、财政、监管和产业工具影响经济，信用通过贷款、债券和影子银行把资金传到实体。

**机制**：宽松政策降低融资成本、扩大信用，但可能推高杠杆和资产价格；紧缩则压缩需求和再融资。

**例子**：例如降息加信贷扩张推动地产和投资，随后监管收紧使高杠杆企业再融资困难。

**边界**：政策不是单向刺激；时滞、传导不畅和信用分化会使效果不均，政策可信度和债务约束也限制空间。

### 流动性

**定义**：流动性是资产快速变现而不显著折价的能力，也指市场资金充裕度和融资条件。

**机制**：市场流动性影响买卖价差和冲击成本，资金流动性影响再融资和杠杆；压力下两者常同时恶化。

**例子**：例如小盘股平时成交少，危机时价差扩大，想卖只能大幅折价。

**边界**：流动性不是恒定的；央行宽松可改善资金面但不一定救活个股，流动性幻觉会在转折时消失。

### 周期

**定义**：周期是经济、盈利、信贷和估值围绕趋势的扩张与收缩，长度和驱动因素各异。

**机制**：周期通过库存、资本开支、信贷和情绪传导；不同资产对早周期、中周期和晚周期的敏感度不同。

**例子**：例如早周期利率下降和信贷放松利好地产和小盘股，晚周期通胀上升则压制长久期资产。

**边界**：周期不是规则钟摆；每次的长度、政策和结构不同，把历史阶段机械套用会误判，市场也会提前或过度反应。

### 情景与市场反应

**定义**：情景分析设定增长、通胀、政策和风险的可能组合，推演资产现金流与估值，而不是预测单点。

**机制**：情景应包含概率、触发条件和市场已定价程度；相同数据在不同增长通胀组合下反应不同。

**例子**：例如通胀高于预期但增长疲弱，市场可能同时卖出股票和债券，因为滞胀风险上升。

**边界**：情景不是预测；概率主观、尾部事件和反馈会改变路径，市场反应还受仓位、流动性和叙事影响。
### 数据与制度核对：宏观情景

把“宏观情景”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“压力测试”时尤其要写明基期和折算方法。

第三是制度边界。情景假设在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：宏观情景

学习“宏观情景”最容易停在定义。真正要练的是把它和“压力测试”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“情景假设”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，宏观情景的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，压力测试的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“宏观情景”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“压力测试”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：增长通胀、政策信用、流动性

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 增长通胀 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 政策信用 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 流动性 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（INV-M03）

本模块登记了 5 个知识点：增长通胀、政策信用、流动性、周期、情景与市场反应。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 增长通胀（关联主文：INV-006、INV-028、INV-038）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 政策信用（关联主文：INV-006、INV-028、INV-038）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 流动性（关联主文：INV-006、INV-028、INV-038）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 周期（关联主文：INV-006、INV-028、INV-038）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 情景与市场反应（关联主文：INV-006、INV-028、INV-038）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。


### 知识点互查记录（INV-M03）

复核本模块时，建议按“概念界定、机制链条、边界条件、例子复算、来源核对”五个环节逐项留痕：第1项围绕“增长通胀”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第2项围绕“政策信用”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第3项围绕“流动性”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第4项围绕“周期”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第5项围绕“情景与市场反应”记录其定义出处、与相邻知识点的联系以及一个可复算例子；并把关联主文（INV-006、INV-028、INV-038、INV-006、INV-028、INV-038）中的同一表述相互对照。若发现口径不一致，应标明差异来自时间范围、样本对象还是指标定义，再决定修改正文还是收窄结论；复核完成后保留记录，供下一次更新按同一路径复查。

## 关联

- 继续读：宏观与跨资产研究：“增长通胀”与“政策信用”的案例研判（INV-056）、宏观情景与资产配置：增长、通胀、利率四象限（INV-064）。
- 必需先修：建立投资研究流程（INV-005）。
- 相关与推荐阅读：收益风险与成本的取舍（INV-002）、频率与时间对齐（RES-003）、季调与数据修订（RES-004）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">宏观情景分析：机制链</title>
    <desc id="fig-batch-chain-desc">宏观情景分析 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">宏观情景分析：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">把宏观判断写成可复算</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">的前提情景：基线、通…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把宏观判断写成可复</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">算的前提情景：基线</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、通胀上行与衰退路</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">径，再映射到组合暴</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">露；示例数字均为假…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：宏观情景</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">分析把增长、通胀与政…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：宏观情</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">景分析把增长、通胀</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与政策判断转成少量</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">内部一致、可复算的</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">前提路径，回答组合…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">期限与决策：例如 12</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">个月配置复核。…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期限与决策：例如</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">12 个月配置复核。</text>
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
  <figcaption>图 2：宏观情景分析的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">宏观情景分析：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">宏观情景分析：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">情景只换 GDP 数字，通胀、政策利</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">率与信用利差互相矛盾；</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基线没有取数日期或版本，无法复算</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">； 把情景概率写成客观频率，制造虚…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：建立投资研究流程（INV-0</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">05）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：宏观情景分析的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">宏观情景分析：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">宏观情景分析：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把宏观判断写成可复算的前</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">提情景：基线、通胀上行与…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">情景只换 GDP</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数字，通胀、政策利率与信…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：建立投资研究流程（INV-005）</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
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
  <figcaption>图 4：宏观情景分析的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="snap-inv-006-major-economies-cpi-5-zh-t snap-inv-006-major-economies-cpi-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="snap-inv-006-major-economies-cpi-5-zh-t">主要经济体 CPI 同比（2015—2026）</title>
<desc id="snap-inv-006-major-economies-cpi-5-zh-d">美国、日本、中国、英国为 BIS 长期 CPI 月度同比，欧元区为 ECB HICP 月度同比，各序列保留本国定义。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,202.0 44.7,201.1 47.5,201.8 50.2,203.4 52.9,201.3 55.7,199.2 58.4,198.6 61.1,198.3 63.9,201.3 66.6,198.6 69.3,194.3 72.1,191.3 74.8,183.0 77.5,187.6 80.3,189.7 83.0,186.2 85.7,187.6 88.5,187.8 91.2,190.0 93.9,187.0 96.7,181.8 99.4,179.5 102.1,178.8 104.9,173.8 107.6,168.3 110.3,165.2 113.1,169.9 115.8,172.2 118.5,176.4 121.3,179.6 124.0,178.3 126.7,175.6 129.5,171.8 132.2,174.3 134.9,172.2 137.7,173.4 140.4,173.9 143.2,172.1 145.9,170.1 148.6,168.8 151.4,164.4 154.1,163.5 156.8,162.5 159.6,165.7 162.3,171.2 165.0,168.0 167.8,172.5 170.5,176.0 173.2,180.6 176.0,181.0 178.7,176.6 181.4,174.9 184.2,177.5 186.9,179.4 189.6,177.3 192.4,178.1 195.1,178.6 197.8,177.9 200.6,174.1 203.3,171.1 206.0,168.5 208.8,170.5 211.5,180.8 214.2,196.5 217.0,199.3 219.7,192.4 222.4,188.0 225.2,183.8 227.9,183.0 230.6,185.4 233.4,185.5 236.1,183.1 238.8,182.6 241.6,179.0 244.3,166.8 247.0,146.7 249.8,135.9 252.5,130.7 255.2,131.1 258.0,132.6 260.7,130.8 263.4,120.0 266.2,112.3 268.9,109.4 271.6,103.6 274.4,98.5 277.1,89.8 279.8,93.5 282.6,89.3 285.3,83.1 288.0,90.0 290.8,93.4 293.5,94.2 296.2,100.2 299.0,108.4 301.7,116.9 304.4,117.5 307.2,122.4 309.9,136.0 312.6,136.7 315.4,148.2 318.1,162.2 320.8,159.5 323.6,153.2 326.3,152.7 329.1,158.7 331.8,160.0 334.5,157.2 337.3,160.6 340.0,159.8 342.7,155.6 345.5,157.2 348.2,158.3 350.9,162.2 353.7,163.2 356.4,167.9 359.1,169.1 361.9,167.0 364.6,165.1 367.3,163.3 370.1,161.8 372.8,164.1 375.5,169.7 378.3,170.8 381.0,170.2 383.7,166.1 386.5,165.7 389.2,162.9 391.9,161.7 394.7,165.3 397.4,166.0 400.1,169.8 402.9,169.4 405.6,158.5 408.3,151.3 411.1,145.6 413.8,154.9 416.5,157.1 419.3,156.7 422.0,152.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,168.8 44.7,171.9 47.5,170.4 50.2,191.9 52.9,193.4 55.7,196.3 58.4,197.8 61.1,199.3 63.9,200.8 66.6,197.8 69.3,197.8 72.1,199.3 74.8,202.3 77.5,197.8 80.3,200.8 83.0,203.7 85.7,206.7 88.5,205.2 91.2,206.7 93.9,208.2 96.7,206.7 99.4,199.3 102.1,193.4 104.9,196.3 107.6,194.8 110.3,197.8 113.1,199.3 115.8,196.3 118.5,194.9 121.3,194.9 124.0,194.8 126.7,191.9 129.5,191.9 132.2,197.8 134.9,193.4 137.7,187.5 140.4,183.0 143.2,181.5 145.9,186.0 148.6,193.4 151.4,191.9 154.1,191.9 156.8,189.0 159.6,184.6 162.3,186.1 165.0,183.1 167.8,190.5 170.5,197.9 173.2,197.9 176.0,197.9 178.7,193.5 181.4,189.0 184.2,192.0 186.9,192.0 189.6,193.5 192.4,196.4 195.1,197.9 197.8,197.9 200.6,193.5 203.3,190.6 206.0,190.6 208.8,193.5 211.5,193.5 214.2,197.9 217.0,197.9 219.7,199.3 222.4,197.9 225.2,200.8 227.9,203.7 230.6,208.0 233.4,213.8 236.1,215.3 238.8,209.5 241.6,208.0 244.3,206.6 247.0,215.3 249.8,211.0 252.5,206.6 255.2,203.7 258.0,205.2 260.7,197.9 263.4,199.3 266.2,193.5 268.9,190.5 271.6,195.0 274.4,187.7 277.1,184.8 279.8,168.5 282.6,168.6 285.3,170.1 288.0,167.3 290.8,162.9 293.5,161.6 296.2,152.8 299.0,151.4 301.7,148.5 304.4,144.2 307.2,158.9 309.9,157.6 312.6,156.4 315.4,159.4 318.1,158.0 320.8,158.1 323.6,159.7 326.3,161.3 329.1,157.3 331.8,163.0 334.5,167.3 337.3,173.0 340.0,164.4 342.7,166.0 345.5,167.6 348.2,164.8 350.9,164.9 353.7,165.0 356.4,161.0 359.1,167.9 361.9,170.9 364.6,162.7 367.3,153.1 370.1,149.1 372.8,154.5 375.5,154.7 378.3,153.5 381.0,153.7 383.7,156.4 386.5,159.3 389.2,163.5 391.9,163.4 394.7,165.1 397.4,174.5 400.1,181.2 402.9,183.7 405.6,182.5 408.3,183.9 411.1,181.3 413.8,178.7 416.5,176.1 419.3,176.2 422.0,173.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,189.1 44.7,180.0 47.5,180.0 50.2,178.7 52.9,182.6 55.7,181.3 58.4,178.6 61.1,174.7 63.9,180.0 66.6,183.9 69.3,181.2 72.1,178.7 74.8,176.1 77.5,170.8 80.3,169.5 83.0,169.5 85.7,173.5 88.5,174.8 91.2,176.1 93.9,181.4 96.7,173.5 99.4,170.8 102.1,169.6 104.9,173.5 107.6,166.9 110.3,190.5 113.1,189.2 115.8,185.3 118.5,179.9 121.3,181.3 124.0,182.7 126.7,178.7 129.5,181.3 132.2,178.6 134.9,179.9 137.7,178.6 140.4,183.9 143.2,165.4 145.9,176.1 148.6,180.1 151.4,181.4 154.1,180.1 156.8,177.4 159.6,173.4 162.3,170.8 165.0,169.5 167.8,173.5 170.5,177.5 173.2,178.8 176.0,181.5 178.7,172.0 181.4,168.0 184.2,162.8 186.9,162.7 189.6,161.4 192.4,161.4 195.1,158.8 197.8,149.4 200.6,139.9 203.3,139.9 206.0,127.8 208.8,130.4 211.5,141.5 214.2,155.0 217.0,168.5 219.7,168.4 222.4,165.7 225.2,169.7 227.9,179.0 230.6,194.6 233.4,207.7 236.1,198.6 238.8,203.7 241.6,206.4 244.3,197.2 247.0,189.3 249.8,181.3 252.5,185.3 255.2,189.3 258.0,193.2 260.7,195.8 263.4,182.7 266.2,169.5 268.9,182.7 271.6,190.5 274.4,190.5 277.1,183.9 279.8,174.7 282.6,174.6 285.3,168.3 288.0,165.7 290.8,168.3 293.5,164.4 296.2,173.5 299.0,180.0 301.7,177.4 304.4,173.6 307.2,187.8 309.9,191.7 312.6,199.5 315.4,198.2 318.1,200.8 320.8,204.7 323.6,199.5 326.3,200.8 329.1,203.4 331.8,207.3 334.5,204.7 337.3,211.2 340.0,191.7 342.7,199.5 345.5,196.9 348.2,196.9 350.9,198.2 353.7,194.3 356.4,193.0 359.1,195.6 361.9,196.9 364.6,198.2 367.3,199.5 370.1,194.3 372.8,209.9 375.5,202.1 378.3,202.1 381.0,202.1 383.7,199.5 386.5,200.8 389.2,206.0 391.9,204.7 394.7,191.7 397.4,190.4 400.1,198.2 402.9,183.9 405.6,187.8 408.3,185.2 411.1,185.2 413.8,187.8 416.5,194.3 419.3,190.4 422.0,189.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,208.6 44.7,204.7 47.5,202.1 50.2,198.2 52.9,193.0 55.7,194.3 58.4,193.0 61.1,195.6 63.9,198.2 66.6,195.6 69.3,199.5 72.1,198.2 74.8,196.9 77.5,202.1 80.3,200.8 83.0,204.7 85.7,202.1 88.5,199.5 91.2,198.2 93.9,198.2 96.7,195.6 99.4,194.3 102.1,193.0 104.9,186.5 107.6,178.7 110.3,174.8 113.1,181.3 115.8,176.1 118.5,182.6 121.3,183.9 124.0,183.9 126.7,181.3 129.5,180.0 132.2,182.6 134.9,181.3 137.7,183.9 140.4,183.9 143.2,186.5 145.9,182.6 148.6,185.2 151.4,174.8 154.1,174.8 156.8,172.2 159.6,173.5 162.3,173.5 165.0,170.9 167.8,176.1 170.5,181.3 173.2,182.6 176.0,181.3 178.7,182.6 181.4,178.7 184.2,185.2 186.9,183.9 189.6,187.8 192.4,187.8 195.1,190.4 197.8,191.7 200.6,187.8 203.3,183.9 206.0,182.6 208.8,185.2 211.5,191.7 214.2,196.9 217.0,199.5 219.7,196.9 222.4,195.6 225.2,203.4 227.9,204.7 230.6,204.7 233.4,204.7 236.1,204.7 238.8,189.1 241.6,189.1 244.3,183.9 247.0,180.0 249.8,174.8 252.5,176.1 255.2,172.2 258.0,161.8 260.7,156.6 263.4,147.5 266.2,137.1 268.9,135.8 271.6,134.5 274.4,124.1 277.1,104.7 279.8,103.4 282.6,95.6 285.3,89.1 288.0,85.2 290.8,82.6 293.5,72.2 296.2,63.1 299.0,69.6 301.7,81.3 304.4,89.1 307.2,90.4 309.9,111.1 312.6,111.1 315.4,121.5 318.1,129.3 320.8,131.9 323.6,133.2 326.3,144.9 329.1,163.1 331.8,169.6 334.5,163.1 337.3,164.4 340.0,167.0 342.7,169.6 345.5,169.6 348.2,167.0 350.9,168.3 353.7,167.0 356.4,172.2 359.1,178.7 361.9,174.8 364.6,172.2 367.3,169.6 370.1,168.3 372.8,170.9 375.5,172.2 378.3,172.2 381.0,176.1 383.7,174.8 386.5,174.8 389.2,174.8 391.9,172.2 394.7,173.5 397.4,174.8 400.1,178.7 402.9,176.1 405.6,167.0 408.3,161.8 411.1,159.2 413.8,164.4 416.5,163.1 419.3,159.2 422.0,151.4"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,196.9 44.7,200.8 47.5,200.8 50.2,203.4 52.9,199.5 55.7,200.8 58.4,199.5 61.1,199.5 63.9,202.1 66.6,202.1 69.3,198.2 72.1,198.2 74.8,198.2 77.5,196.9 80.3,194.3 83.0,196.9 85.7,196.9 88.5,195.6 91.2,193.0 93.9,193.0 96.7,189.1 99.4,189.1 102.1,186.5 104.9,180.1 107.6,176.0 110.3,170.9 113.1,171.0 115.8,165.8 118.5,163.3 121.3,165.9 124.0,167.2 126.7,163.5 129.5,162.2 132.2,162.3 134.9,159.8 137.7,162.5 140.4,162.4 143.2,165.2 145.9,169.1 148.6,169.2 151.4,169.4 154.1,169.4 156.8,168.1 159.6,167.0 162.3,169.6 165.0,169.6 167.8,171.0 170.5,173.5 173.2,177.1 176.0,177.3 178.7,176.0 181.4,173.7 184.2,175.0 186.9,175.0 189.6,175.0 192.4,177.6 195.1,177.6 197.8,181.3 200.6,182.6 203.3,183.8 206.0,177.6 208.8,178.9 211.5,181.4 214.2,189.9 217.0,193.6 219.7,192.4 222.4,186.3 225.2,198.4 227.9,193.6 230.6,191.2 233.4,196.0 236.1,192.4 238.8,191.2 241.6,194.8 244.3,191.2 247.0,181.6 249.8,173.3 252.5,168.5 255.2,174.6 258.0,158.9 260.7,161.5 263.4,147.2 266.2,134.0 268.9,130.6 271.6,130.5 274.4,121.0 277.1,109.3 279.8,84.0 282.6,83.5 285.3,78.2 288.0,70.1 290.8,73.3 293.5,69.0 296.2,56.7 299.0,62.4 301.7,64.2 304.4,70.8 307.2,65.0 309.9,69.9 312.6,88.2 315.4,87.9 318.1,97.3 320.8,111.7 323.6,114.2 326.3,114.7 329.1,141.1 331.8,149.5 334.5,149.7 337.3,148.4 340.0,156.1 342.7,159.5 345.5,169.9 348.2,175.1 350.9,175.1 353.7,172.0 356.4,171.1 359.1,179.1 361.9,171.3 364.6,167.3 367.3,167.4 370.1,162.3 372.8,164.5 375.5,166.6 378.3,155.1 381.0,157.1 383.7,154.3 386.5,150.3 389.2,152.4 391.9,151.4 394.7,158.5 397.4,157.7 400.1,161.5 402.9,161.6 405.6,158.0 408.3,164.1 411.1,163.2 413.8,167.1 416.5,164.3 419.3,160.7 422.0,156.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">12.1 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.1 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2015-01</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026-09</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">美国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">日本</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">中国</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">欧元区</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">英国</text>
</svg>
  <figcaption>图 5：主要经济体 CPI 同比（2015—2026）。单位：%；样本：2015-01 至 2026-09 的 140 个月度观测；数据来源：BIS 长期 CPI 统计与欧洲央行 HICP，见来源[12][13]；可复算数据表：data/snapshots/2026-11-04/major-economies-cpi.json。</figcaption>
</figure>

## 练习

1. **概念。** 为什么压力测试情景不是预测？
2. **计算。** 概率 50%、30%、20%，收益 +6%、-18%、-10%，期望收益是多少？
3. **适用条件。** 一家收入 40% 来自欧洲、成本以美元计的公司，除美国 GDP 外还应关注哪个变量？
4. 用 100 字说明《宏观情景分析》里的核心指标，必须写出分母和单位。
5. 把“宏观情景”与“压力测试”各写成一个可观察变量，并指出二者的时间差。
6. 给“情景假设”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《宏观情景分析》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《宏观情景分析》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《宏观情景分析》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **回源核对。** 回到来源[1]《2026 Stress Test Scenarios》，找出正文关于“宏观情景”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《宏观情景分析》中哪一个结论需要重写。
11. **概念迁移。** 把《宏观情景分析》中“宏观情景”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
12. **来源复核（高阶）。** 在《宏观情景分析》中，核心来源[1]《2026 Stress Test Scenarios》（Board of Governors of the Federal Reser…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：建立投资研究流程（INV-005）。请结合《宏观情景分析》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 它是给定假设下的条件路径，用于检验脆弱性，不包含对真实概率的断言。

**2.** `0.5×6% + 0.3×(-18%) + 0.2×(-10%) = -4.4%`；这是该组主观概率下的加权值。

**3.** 欧元兑美元汇率与欧洲需求；汇率同时影响收入折算和相对竞争力。

**12.** 参考答案：来源[1]为 Board of Governors of the Federal Reserve System 的《2026 Stress Test Scenarios》（https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：建立投资研究流程（INV-005）。结合本文的核心内容：例子：例如需求强劲但工资上涨温和，企业利润和股票可能受益；能源冲击则同时推高成本。 作答时还应写出边界或反例：例子：例如需求强劲但工资上涨温和，企业利润和股票可能受益；能源冲击则同时推高成本。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[3][4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-006-01"></div>

<div data-photo="PH-INV-006-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | 美联储 2026 年压力测试情景于 2026 年 2 月 4 日发布，覆盖 2026 年第一季度至 2029 年第一季度，包含基线、严重不利情景和全球市场冲击；文件明确称这些情景是假设性的，不是经济预测。 |
| [2] International Monetary Fund | IMF 的 WEO 预测建立在明确假设上，例如实际有效汇率、既定政策和油价路径；该页称这些假设是工作假设而非预测。 |
| [3] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [4] CFA Institute | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Energy intensity level of primary energy (MJ/$2021 PPP GDP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, Japan Government to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, WFP to Cambodia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, Japan to Mozambique (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, WFP to Malawi (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] Bank for International Settlements | 用于核对美、日、中、英四国 CPI 月度同比口径；各序列保留本国定义。 |
| [13] European Central Bank | 用于核对欧元区 HICP 月度同比口径；HICP 与各国 CPI 篮子不可直接逐项比较。 |

## 来源

1. Board of Governors of the Federal Reserve System. “2026 Stress Test Scenarios.” <https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm>（访问日期：2026-10-30）
2. International Monetary Fund. “World Economic Outlook (WEO) Database: Assumptions and Data Conventions.” <https://www.imf.org/en/Publications/WEO/weo-database/assumptions-and-data-conventions>（访问日期：2026-10-30）
3. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
4. CFA Institute. *Research and standards*. CFA Institute. <https://www.cfainstitute.org/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *Energy intensity level of primary energy (MJ/$2021 PPP GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EG.EGY.PRIM.PP.KD>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, Japan Government to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_ETH.TOTA.AID.JPN>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, WFP to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_KHM.TOTA.AID.WFP>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, Japan to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_MOZ.TOTA.AID.JPN>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, WFP to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_MWI.TOTA.AID.WFP>（访问日期：2026-12-19）
12. Bank for International Settlements. *Consumer price indices (CPIs) — BIS statistics*. Bank for International Settlements. <https://www.bis.org/statistics/cpi.htm>（访问日期：2026-11-04）
13. European Central Bank. *Harmonised Index of Consumer Prices (HICP) — annual rate of change*. European Central Bank. <https://www.ecb.europa.eu/stats/macroeconomic_and_sectoral/hicp/html/index.en.html>（访问日期：2026-11-04）
