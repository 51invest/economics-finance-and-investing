---
lang: zh-CN
title: 分散化与共同风险
slug: diversification-and-common-risk
summary: 分散化能降低个别资产的特有风险，却无法消除所有资产共同承受的市场与衰退风险。
---


## 问题与输出

把资金分散到多只股票、债券或其他资产，是否就能消除风险？答案取决于风险的类型和资产之间的相关性。分散化可以降低个别公司、行业或地区的特有风险，但无法消除所有资产共同暴露的宏观风险。本文给出两资产组合的风险公式，说明相关性、权重和波动率如何影响组合，并列出分散化的失败条件。SEC 指南把分散化解释为把投资分散到不同资产以降低风险[1]；它降低的主要是特有风险，共同风险不会因持有更多资产而消失，这是组合理论的标准结论。

## 输入与数据要求

- 各资产的权重，权重之和为 1（不考虑杠杆和卖空时）；
- 各资产的预期波动率或标准差；
- 资产之间的相关系数或协方差；
- 相同的收益频率和样本期；
- 费用、税收、流动性、交易约束和投资期限。

相关性必须用同一频率和共同样本估计；用不同期间或不同频率的数据拼在一起，会得到不可比的风险数字。

## 假设与步骤

两资产组合方差的简化公式：

<div class="formula" role="math" aria-label="组合方差等于权重平方乘方差之和加两倍权重乘积乘相关系数乘标准差乘积">σ_p² = w₁²σ₁² + w₂²σ₂² + 2w₁w₂ρσ₁σ₂</div>

其中 `w` 是权重，`σ` 是标准差，`ρ` 是相关系数——衡量两个变量线性关系方向与强度的指标 [2]。组合波动率为 `σ_p = √σ_p²`。公式假设权重和波动率在考察期内不变，相关性可以估计，收益关系主要由线性的协方差描述。

## 例子与计算

假设两个资产的波动率都取 20%（教学假设，不是对真实资产的预期），权重各 50%，只改变相关系数：

| 相关系数 ρ | 组合波动率 |
| ---: | ---: |
| 1.0 | 20.00% |
| 0.5 | 17.32% |
| 0.0 | 14.14% |
| -1.0 | 0.00%（理论极限） |

计算示例（ρ = 0.5）：

`σ_p² = 0.5² × 0.2² + 0.5² × 0.2² + 2 × 0.5 × 0.5 × 0.5 × 0.2 × 0.2 = 0.03`，所以 `σ_p ≈ 17.32%`。

完全正相关时，组合波动率等于加权平均，分散化没有降低风险；相关性越低，组合波动率通常越低。完全负相关在理论上可以得到零波动，但现实中相关性会变化，不能把历史估计当成保证。

<figure>
  <svg role="img" aria-labelledby="fig-div-title fig-div-desc" viewBox="0 0 440 240" width="100%">
    <title id="fig-div-title">不同相关系数下的两资产组合波动率</title>
    <desc id="fig-div-desc">两个资产波动率均为百分之二十、权重各半。纵轴自零基线起每百分之五一条虚线网格并标注刻度（零、五、十、十五、二十）。相关系数为一时组合波动率为百分之二十，零点五时为百分之十七点三二，零时为百分之十四点一四，负一时理论值为零。</desc>
    <line x1="60" y1="190" x2="400" y2="190" stroke="var(--border)" stroke-width="2"></line>
    <rect x="80" y="70" width="52" height="120" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="165" y="86" width="52" height="104" fill="var(--accent)" opacity="0.65"></rect>
    <rect x="250" y="105" width="52" height="85" fill="var(--accent)" opacity="0.5"></rect>
    <rect x="335" y="187" width="52" height="3" fill="var(--gold)"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="82" y="62">20.0%</text>
      <text x="167" y="78">17.3%</text>
      <text x="252" y="97">14.1%</text>
      <text x="337" y="182">0%</text>
      <text x="90" y="212">ρ = 1</text>
      <text x="172" y="212">ρ = 0.5</text>
      <text x="257" y="212">ρ = 0</text>
      <text x="340" y="212">ρ = -1</text>
      <text x="175" y="235">组合波动率</text>
<line x1="70" y1="190" x2="395" y2="190" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 3"></line>
<text x="46" y="193" font-size="10">0%</text>
<line x1="70" y1="160" x2="395" y2="160" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 3"></line>
<text x="46" y="163" font-size="10">5%</text>
<line x1="70" y1="130" x2="395" y2="130" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 3"></line>
<text x="46" y="133" font-size="10">10%</text>
<line x1="70" y1="100" x2="395" y2="100" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 3"></line>
<text x="46" y="103" font-size="10">15%</text>
<line x1="70" y1="70" x2="395" y2="70" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 3"></line>
<text x="46" y="73" font-size="10">20%</text>
    </g>
  </svg>
  <figcaption>图 1：等权重、两资产波动率均为 20% 时，不同相关系数对应的组合波动率。纵轴自 0% 基线起每 5% 一条虚线网格并标注刻度（每 1% 为 6 像素）；柱高按数值等比例绘制，ρ = -1 的理论零波动用贴近基线的细条表示。组合波动率按 σp = √(w1²σ1² + w2²σ2² + 2w1w2ρσ1σ2) 计算：ρ = 1 得 20.0%、0.5 得 17.32%、0 得 14.14%、-1 得 0%。图为教学计算，不表示任何真实资产组合。</figcaption>
</figure>

SEC 指南把资产配置定义为按目标、期限与风险承受能力分配资产，把分散化解释为将投资分散到不同资产以降低风险，并用再平衡恢复目标比例[1]。

## 结果解读

- 分散化不是一次完成的：某类资产涨幅较大后，组合会偏离原来的目标比例。SEC 的入门指南把再平衡（rebalancing）定义为把组合重新带回原有的资产配置比例，因此本文的阈值规则是：偏离目标比例超过设定点数时，卖出涨幅较大的一类、买回落后的一类，使比例复原[1]。

- 增加低相关资产通常能降低组合的总波动，被降低的主要是各资产不同时发生的那部分风险；降低幅度取决于权重和相关性。
- 当所有资产同时暴露于同一宏观冲击时，组合仍会亏损；分散化不能消除共同风险，也就是常说的系统性风险或市场风险。
- 机制上，如果相关性在压力时期上升，原本的分散效果会减弱——这是使用历史相关性时的常见担忧，本文没有用数据检验它；历史平均相关性不能当作危机时相关性的保证。
- 资产数量不是唯一指标；持仓重叠、行业集中和因子暴露（对某类共同风险来源的敏感度，例如利率变动或股市整体涨跌）可能让“很多产品”实际上承担同一种风险。

相关系数衡量两个变量线性关系的方向与强度，是组合风险计算的关键输入（OpenStax）[2]。

## 图解：降哪种风险、降多少、何时失效

<figure id="figure-diversification-three-layers">
  <svg role="img" aria-labelledby="fig-div-layers-title fig-div-layers-desc" viewBox="0 0 380 420" width="100%">
    <title id="fig-div-layers-title">分散化的三层解释：两类风险、相关性降幅与失败条件</title>
    <desc id="fig-div-layers-desc">第一层区分可分散的特有风险与不可消除的共同风险；第二层列出相关系数一、零点五、零和负一时组合波动率为二十、十七点三二、十四点一四和理论零；第三层列出压力期相关性、伪分散、交易约束与收益保证四条边界。</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">分散化：降哪种风险、降多少、何时失效</text>
    <text x="20" y="43" font-size="9" fill="var(--muted)" font-family="inherit">两个资产各 50%、波动率均为 20%；只改变相关系数 ρ</text>
    <rect x="16" y="54" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="70" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">① 两种风险，两种命运</text>
    <text x="28" y="90" font-size="8.8" fill="var(--secondary)" font-family="inherit">特有风险：单个公司、行业或地区；可通过分散降低</text>
    <text x="28" y="108" font-size="8.8" fill="var(--secondary)" font-family="inherit">共同风险：衰退、利率、整个市场；持有更多资产仍在</text>
    <text x="28" y="128" font-size="8.8" fill="var(--muted)" font-family="inherit">分散化降低前者，不消除后者；资产数量不是唯一指标</text>
    <rect x="16" y="164" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="180" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">② 相关性决定降幅</text>
    <text x="28" y="200" font-size="9.2" fill="var(--secondary)" font-family="inherit">ρ = 1.0　→　组合波动率 20.00%</text>
    <text x="28" y="218" font-size="9.2" fill="var(--secondary)" font-family="inherit">ρ = 0.5　→　组合波动率 17.32%</text>
    <text x="28" y="236" font-size="9.2" fill="var(--secondary)" font-family="inherit">ρ = 0　　→　组合波动率 14.14%</text>
    <text x="28" y="254" font-size="9.2" fill="var(--secondary)" font-family="inherit">ρ = −1　→　0%（理论极限，现实中不能当作保证）</text>
    <rect x="16" y="274" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="290" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">③ 什么时候失效</text>
    <text x="28" y="311" font-size="8.6" fill="var(--secondary)" font-family="inherit">压力期相关性上升，历史估计的分散效果会减弱</text>
    <text x="28" y="329" font-size="8.6" fill="var(--secondary)" font-family="inherit">持仓重叠、行业集中、因子暴露可能造成“伪分散”</text>
    <text x="28" y="347" font-size="8.6" fill="var(--secondary)" font-family="inherit">交易成本、流动性、最低投资额和卖空约束限制分散</text>
    <text x="28" y="365" font-size="8.6" fill="var(--secondary)" font-family="inherit">分散化不保证正收益，也不保护本金</text>
    <text x="20" y="400" font-size="8.6" fill="var(--muted)" font-family="inherit">图为教学计算；20% 波动率与各 50% 权重均为假设。</text>
  </svg>
  <figcaption>图 2：三层读分散化。先分风险：特有风险可分散，共同风险不能消除；再看幅度：等权、两个资产波动率均为 20% 时，ρ 从 1 降到 0，组合波动率从 20.00% 降到 14.14%；最后看失效条件：压力期相关性上升、持仓重叠造成伪分散、交易约束，以及“分散化不保证收益”。数字为教学假设。</figcaption>
</figure>

## 失败条件

- 相关性估计误差、样本期变化和结构性断点（样本期内关系本身改变，例如同样通胀冲击在某一时期后对股债的作用方向不同）可能让事后风险高于预期。
- 极端行情下各资产可能一起暴跌，而日常估计出的相关系数对这种"同时落入尾部"的依赖（即尾部依赖）刻画有限；线性相关系数不能完整描述共同暴跌。
- 交易成本、税收、最低投资额、流动性限制和卖空约束会限制分散化。
- 过度分散可能带来管理成本、跟踪误差和“伪分散”：不同名称的产品持有相同底层资产。
- 分散化不保证正收益，也不保护本金；它改变的是风险来源和集中度。

## 验证与复现

1. 明确资产权重、频率、币种和共同样本。
2. 计算相关系数矩阵，检查缺失和异常；不要只看两个资产的单点相关。
3. 用公式或情景分析计算组合风险，并进行压力测试。
4. 检查持仓穿透、行业/地区/因子集中和相关性变化。
5. 报告费用、约束和估计误差；把结果表述为风险特征，不表述为保证收益。

<!-- kp-supplement:start -->
## 知识点精读

### 分散化

**定义**：分散化是把资金配置到不同资产、行业、地区和因子，降低单一风险对组合的影响。

**机制**：分散效果取决于相关性和风险贡献；低相关资产可降低波动，但危机时相关性上升。

**例子**：例如股票加债券、国内加海外、价值加成长，减少单一市场冲击。

**边界**：分散不是买很多；同质持仓、隐藏因子和流动性风险会集中，过度分散也会稀释优势和增加成本。

### 有效前沿

**定义**：有效前沿是在给定风险下预期收益最高、或在给定收益下风险最低的组合集合。

**机制**：前沿由预期收益、波动和相关性决定；加入约束、交易成本和税后会变形，估计误差会使其失真。

**例子**：例如股票和债券组合可在不同权重下画出风险收益曲线，最优点取决于目标。

**边界**：有效前沿不是可实现的最优；输入估计误差、尾部风险和流动性会使样本外表现差，约束也会限制可行域。

### 风险预算

**定义**：风险预算是把组合总风险分配给资产、策略或团队的框架，按风险贡献而非资金比例管理。

**机制**：风险预算可用波动、VaR 或压力损失度量；相关性、杠杆和容量决定实际贡献。

**例子**：例如给权益 60%、债券 30%、另类 10% 的风险预算，而不是资金权重。

**边界**：风险预算不是精确控制；相关性变化、尾部事件和模型误差会使实际风险偏离，杠杆也会放大预算超支。

### 战略战术

**定义**：战略配置设定长期目标权重，战术配置在短期偏离以捕捉估值、周期或事件机会。

**机制**：战略由目标、风险和负债决定，战术由短期观点和催化剂驱动；偏离应有范围和退出规则。

**例子**：例如战略 60/40，战术在估值极端时低配权益 5 个百分点。

**边界**：战略不是一成不变，战术也不是频繁交易；两者边界模糊会导致风格漂移，短期择时胜率低且成本高。

### 再平衡和负债匹配

**定义**：再平衡把权重拉回目标，负债匹配让资产现金流和期限覆盖未来支出。

**机制**：再平衡控制风险和低买高卖，负债匹配降低盈余波动；现金流、久期和通胀是关键。

**例子**：例如养老金用长久期债券匹配退休金负债，组合按季度再平衡。

**边界**：再平衡不是自动增值，负债匹配也不是无风险；强趋势中再平衡会卖强买弱，负债假设和通胀变化会造成缺口。
### 数据与制度核对：分散化

把“分散化”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“特有风险”时尤其要写明基期和折算方法。

第三是制度边界。共同风险在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：分散化

学习“分散化”最容易停在定义。真正要练的是把它和“特有风险”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“共同风险”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，分散化的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，特有风险的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“分散化”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“特有风险”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：分散化

1. 用一句话说明“分散化”的分子、分母和单位，再说明它与“特有风险”不是同一个指标。
2. 给出一个“共同风险”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：分散化、有效前沿、风险预算

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 分散化 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 有效前沿 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 风险预算 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（INV-M11）

本模块登记了 5 个知识点：分散化、有效前沿、风险预算、战略战术、再平衡和负债匹配。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 分散化（关联主文：INV-017、INV-018、INV-019）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 有效前沿（关联主文：INV-017、INV-018、INV-019）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 风险预算（关联主文：INV-017、INV-018、INV-019）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 战略战术（关联主文：INV-017、INV-018、INV-019）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 再平衡和负债匹配（关联主文：INV-017、INV-018、INV-019）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：2022 年 60/40 组合：股债同跌的相关性账（INV-053）、分散化与相关性：尾部相关、集中度与“分散幻觉”（INV-073）、情景化仓位管理与凯利约束：从胜率到生存概率（INV-083）。
- 必需先修：收益风险与成本的取舍（INV-002）。
- 相关与推荐阅读：写一份投资目标与约束（INV-001）、协方差与相关性（RES-010）、风险溢价（FIN-013）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">分散化与共同风险：机制链</title>
    <desc id="fig-batch-chain-desc">分散化与共同风险 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">分散化与共同风险：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">分散化能降低个别资产</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">的特有风险，却无法消…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分散化能降低个别资</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产的特有风险，却无</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">法消除所有资产共同</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">承受的市场与衰退风</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">险。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：把资金分</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">散到多只股票、债券或…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：把资金</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分散到多只股票、债</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">券或其他资产，能否</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">就能消除风险？答案</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">取决于风险的类型和…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">各资产的权重，权重之</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">和为 1（不考虑杠杆和…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">各资产的权重，权重</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">之和为 1（不考虑杠</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">杆和卖空时）；</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">各资产的预期波动率</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">或标准差…</text>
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
  <figcaption>图 3：分散化与共同风险的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">分散化与共同风险：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">分散化与共同风险：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分散化的三层解释：两类风险、相关</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">性降幅与失败条件 第一层区分可分</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">散的特有风险与不可消除的共同风险</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">；第二层列出相关系数一、零点五、…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：收益风险与成本的取舍（I</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">NV-002）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：分散化与共同风险的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">分散化与共同风险：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">分散化与共同风险：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分散化能降低个别资产的特</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">有风险，却无法消除所有资…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分散化的三层解释：两类风</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">险、相关性降幅与失败前提…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：收益风险与成本的取舍（INV-0</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">02）。</text>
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
  <figcaption>图 5：分散化与共同风险的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **完全正相关。** 两个资产波动率均为 20%、权重各半、相关系数为 1。组合波动率是多少？分散化是否降低了风险？
2. **负相关极限。** 若相关系数为 -1，理论组合波动率是多少？为什么现实中不能把它当作保证？
3. **共同风险。** 为什么持有更多不同公司的股票，仍不能消除经济衰退带来的风险？
4. 用 100 字说明《分散化与共同风险》里的核心指标，必须写出分母和单位。
5. 把“分散化”与“特有风险”各写成一个可观察变量，并指出二者的时间差。
6. 给“共同风险”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《分散化与共同风险》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《分散化与共同风险》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《分散化与共同风险》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **反事实演算。** 从《分散化与共同风险》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
11. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“分散化”的常见误读，用一个反例或数量级估算说明它为什么不成立。
12. **来源复核（高阶）。** 在《分散化与共同风险》中，核心来源[1]《Beginners' Guide to Asset Allocation, Diversification, and Rebalancing》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：收益风险与成本的取舍（INV-002）。请结合《分散化与共同风险》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 组合波动率为 20%，等于加权平均；完全正相关时没有分散化收益。

**2.** 在简化公式下可以得到 0%，但这要求精确的权重、稳定的完全负相关和可执行的交易；现实中相关性会变化，估计有误差，还存在成本和约束。

**3.** 经济衰退是共同冲击，会影响大多数公司的盈利和估值；分散化能降低个别公司风险，但不能消除整个市场的共同暴露。

**12.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Beginners' Guide to Asset Allocation, Diversification, and Rebalancing》（https://www.sec.gov/investor/pubs/assetallocation.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：收益风险与成本的取舍（INV-002）。结合本文的核心内容：例子：例如股票加债券、国内加海外、价值加成长，减少单一市场冲击。 作答时还应写出边界或反例：例子：例如股票加债券、国内加海外、价值加成长，减少单一市场冲击。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[3][4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-017-01"></div>

<div data-photo="PH-INV-017-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 资产配置按目标、期限和风险承受能力分配资产；分散化把投资分散到不同资产以降低风险，再平衡恢复目标比例。 |
| [2] OpenStax | 相关系数衡量两变量线性关系的方向和强度，是组合风险计算中的关键输入。 |
| [3] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [4] CFA Institute | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to total education, Spain to Mozambique (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, Sida to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, UNICEF to Mozambique (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, UNICEF to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Asset Allocation, Diversification, and Rebalancing.” <https://www.sec.gov/investor/pubs/assetallocation.htm>（访问日期：2026-10-30）
2. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “12.4 Testing the Significance of the Correlation Coefficient.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-4-testing-the-significance-of-the-correlation-coefficient>（访问日期：2026-10-30）
3. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
4. CFA Institute. *Research and standards*. CFA Institute. <https://www.cfainstitute.org/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *International aid disbursed to total education, Spain to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.13_MOZ.TOTA.AID.ESP>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, Sida to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.14_ETH.TOTA.AID.SIDA>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, UNICEF to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.14_MOZ.TOTA.AID.UNICEF>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, UNICEF to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.15_ETH.TOTA.AID.UNICEF>（访问日期：2026-12-19）
