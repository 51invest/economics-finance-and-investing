---
lang: zh-CN
title: 证据等级与研究报告
slug: evidence-hierarchies-and-research-reports
summary: 12 项模拟研究按证据层级抽样后，平均效应为实现值 A 层 2.4%、B 层 4.5%、C 层 8.2%，全体 4.7%、剔除 C 层后 3.6%；报告应给出分层、范围和证据确定性，而不是一个单一数字。
---


## 研究问题

假设某研究报告要评估“因子 X 能预测收益”这一主张，手上只有 12 项模拟研究。按研究设计、样本覆盖和是否做样本外检验分层后，平均效应从多少降到多少？报告应如何表述证据等级，而不把分层结果藏在一个平均值里？数据由仓内脚本 `scripts/simulate-evidence-hierarchy.mjs` 以种子 20261038 生成，不是真实研究。

## 数据

| 证据层级 | 研究数 | 平均效应 |
| --- | ---: | ---: |
| A：同行评审、全样本、样本外 | 4 | 2.4% |
| B：同行评审、仅样本内 | 5 | 4.5% |
| C：从业者笔记、样本定义不全 | 3 | 8.2% |
| 全部 | 12 | 4.7% |
| A+B | 9 | 3.6% |
| A | 4 | 2.4% |
| 口径与频率 | — | 每项研究一个平均效应（百分比）；一次性模拟设定，无时间序列 |
| 时间范围 | — | 不适用：12 项研究对象由种子生成，不指任何真实期间 |
| 层内标准差 | — | A 0.87%、B 1.37%、C 1.28%（每项仅 3–5 个观测，本身也不稳定） |
| 单位 | — | 平均效应为百分比 |
| 许可 | — | 模拟数据，无外部许可 |

## 方法与假设

把研究分为三层：A 层为同行评审、覆盖完整样本并做样本外检验；B 层为同行评审但只有样本内结果；C 层为从业者笔记、样本定义不全。这里的样本内与样本外口径沿用样本外与过拟合主文（RES-022），本文不重新定义。每层的研究效应是从该层设定的正态分布抽出的实现值：设定均值为 A 2.1%、B 4.8%、C 9.6%，设定标准差为 A 1.5%、B 2.0%、C 3.0%；上表的层均值是这一批 12 个抽样的**实现值**（A 2.4%、B 4.5%、C 8.2%），不是设定参数本身，两者的差就是 3–5 项一层的抽样噪声。计算各层与合并的平均效应。

证据等级不是按研究类型机械排序，这是本文自身的判断。GRADE 工作组首页逐字列出评估证据确定性的域："Explicit consideration should be given to each of the GRADE domains for assessing the certainty in the evidence (i.e., risk of bias, imprecision, inconsistency, indirectness, publication bias, large effects, dose response gradients, and residual plausible opposing bias)"[3]，同页也逐字称其方法是"a common, sensible and transparent approach to grading quality (or certainty) of evidence and strength of recommendations"[3]——域共有八项，本文正文只用到其中五项，这个取舍是本文的选择。数据质量方面，IMF 的 DQAF 页面逐字写道："Assessments have a six-part structure starting with a review of the legal and institutional environment (prerequisites of quality) and followed by an analysis of five dimensions of quality."，五个质量维度在该页列为 Assurances of integrity、Methodological soundness、Accuracy and reliability、Serviceability、Accessibility[1]。Sackett 等（1996）常被引作"循证医学不限于随机试验与荟萃分析"的出处[2]；本站在本环境取不回该页正文，故该句在本中只作书目指引，不作逐字依据（见局限）。

## 结果

12 项研究的合并平均效应为 4.7%；A+B 层 3.6%；A 层 2.4%。C 层三项分别为 7.76%、9.65%、7.20%，均值 8.2%，是把合并均值从 A 层的 2.4% 抬到 4.7% 的主要来源。纳入范围从只含 A 层到全部研究时，合并估计在 2.4%–4.7% 之间。报告若只写 4.7%，会掩盖层级差异；若只写 2.4%，又忽略了 B 层的 5 项证据。用表中舍入后的层均值复算：(4×2.4 + 5×4.5 + 3×8.2) ÷ 12 = 4.725%，(4×2.4 + 5×4.5) ÷ 9 = 3.567%，与脚本输出的 4.7% 与 3.6% 一致。

<figure>
  <svg role="img" aria-labelledby="fig-evi-title fig-evi-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-evi-title">证据层级越弱，报告的平均效应越大</title>
    <desc id="fig-evi-desc">四根零基线柱，每百分点十四像素。A 级（同行评审、全样本、样本外，四项研究）实现平均效应 2.4%，柱高三十三点六像素；B 级（同行评审、仅样本内，五项）4.5%，六十三点零像素；C 级（从业者笔记、样本定义不全，三项）8.2%，一百一十四点八像素；全部十二项合计 4.7%，六十五点八像素。基线在一百八十像素处。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="80" y="146.4" width="56" height="33.6" fill="var(--accent)" opacity="0.9"></rect>
    <rect x="156" y="117" width="56" height="63" fill="var(--accent)" opacity="0.65"></rect>
    <rect x="232" y="65.2" width="56" height="114.8" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="308" y="114.2" width="56" height="65.8" fill="var(--muted)" opacity="0.5"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">平均效应（%，零基线，每 1 个百分点 = 14 像素）</text>
      <text x="86" y="142">2.4</text>
      <text x="162" y="113">4.5</text>
      <text x="238" y="61">8.2</text>
      <text x="314" y="110">4.7</text>
      <text x="72" y="200">A（4 项）</text>
      <text x="148" y="200">B（5 项）</text>
      <text x="224" y="200">C（3 项）</text>
      <text x="298" y="200">全部（12 项）</text>
    </g>
  </svg>
  <figcaption>图 1：按证据层级分组的实现平均效应（零基线，每百分点 14 像素，柱高＝值×14）：A 级 2.4%（4 项，33.6 像素）、B 级 4.5%（5 项，63.0 像素）、C 级 8.2%（3 项，114.8 像素）、全部 4.7%（12 项，65.8 像素）。报告的效应随证据强度下降而上升，&quot;全部平均&quot;被 C 级拉高；比较时要用同一层级，而不是只看一个总数。数值是本文定义模型在种子 20261038 下的一次实跑结果，不是真实研究。；样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 稳健性

- 按研究规模加权，若大样本研究集中在 A 层，合并效应会更接近 2.4%。
- 去掉 C 层中最大的 9.65% 一项，C 层平均降为 7.5%，全样本平均降为 4.28%。
- 把 A 层中一项样本外结果改为不显著，A 层平均会下降，说明层级内部也有质量差异。
- 改变分层标准（例如把“样本外”改为“独立数据”）会改变归属，但“低质量证据效应更大”的方向不变：脚本在 2000 次重复中，C＞B＞A 的实现排序占 98.5%。
- 换种子会改变实现值（例如层均值可能落到设定参数之下或之上），但不会改变分层逻辑；本文发表的就是种子 20261038 这一份实现值。

评估证据确定性时应考虑上文引自 GRADE 首页的域，包括偏倚风险、不精确性、不一致性、间接性与发表偏差[3]。

## 局限

12 项研究是模拟设定，分层标准简化，层均值是点估计，未给置信区间；真实系统综述需要检索策略、纳入排除标准、效应量加权、异质性分析和发表偏差检验。A 层也可能有偏倚；C 层也可能包含有价值的实地信息。证据等级是沟通工具，不是真理标签。未做独立复核，不能称为系统综述或荟萃分析。三份来源中，GRADE 与 IMF 页面可核对；Sackett 等（1996）原文在此次取用中未能打开，因此只作书目指引，不逐字引用。

## 复现

1. 用种子 20261038 生成 12 项研究：A 层 4 项、B 层 5 项、C 层 3 项，每项效应从该层设定的均值与标准差抽出的正态实现值。
2. 计算各层与合并平均。
3. 做剔除最大 C 层研究的敏感性检验。
4. 按 DQAF 与 GRADE 维度填写证据表。
5. 报告分层、区间、局限、来源和复核状态（谁复核、复核到什么程度），不只报一个数。

正文全部数值由 `scripts/simulate-evidence-hierarchy.mjs` 一次实跑产生：不带参数打印逐项效应与各层统计量，`--selftest` 断言结构并以 2000 次重复检验参数能否被恢复，`--check` 把本文表格与实跑值逐条比对，同时禁止把设定参数当实现值留下。

```text
script = scripts/simulate-evidence-hierarchy.mjs; seed = 20261038
studies = 12; A = 4; B = 5; C = 3
effect[k,i] = layerMean[k] + layerSd[k] * N(0,1)
layerMean = A 2.1, B 4.8, C 9.6 (%)   layerSd = A 1.5, B 2.0, C 3.0 (%)
realised: A 2.4, B 4.5, C 8.2; all 4.7; A+B 3.6
drop largest C (9.65): C 7.5, all 4.28
2000 replications recover the parameters: A 2.09, B 4.79, C 9.65
```

## 结论强度

平均效应随证据层级下降而上升，说明合并数字依赖纳入哪些研究；这不是说低层级研究一定错；报告必须展示分层、范围和确定性。结论支持在研究报告中使用证据等级和数据质量清单，不支持用一个 4.7% 的单一数字代表全部证据。按结论类型分开表述：本文的数字只是观察与方法层面的演示，既不构成“因子 X 能预测收益”的相关证据，更不构成因果证据；因果结论需要的设计与假设见因果关系与识别主文（RES-015），多次尝试带来的假阳性见多重检验与数据窥探主文（RES-023）。同一标准也适用于本站自己的图：CHART-004、CHART-008 这类共动图的验证说明写明同期共动不等于因果、不能据此推断方向性结论，因此引用它们最多支持“两条序列同向变动”，不能升级为因果主张。

<!-- kp-supplement:start -->
## 知识点精读

### 问题

**定义**：研究问题是可回答、有边界、有理论或现实意义的疑问，应明确对象、时间、机制和可观测含义。

**机制**：好问题具体、可检验、不过宽；它决定数据、设计和结论范围，模糊问题会导致事后挑数据。

**例子**：例如“最低工资上升是否降低低技能就业”比“最低工资好不好”更可研究。

**边界**：问题不是命题；预设答案、价值判断和不可观测概念会使研究无法检验，问题过窄也可能缺乏意义，需与文献和决策连接。

### 文献

**定义**：文献综述是系统阅读、比较和综合已有研究，识别共识、争议、方法和空白。

**机制**：文献综述应覆盖关键理论、证据、方法和数据，说明检索范围和评价标准； gap 需具体而非“没人研究”。

**例子**：例如比较最低工资研究的不同国家、时期和识别方法，指出制度背景差异。

**边界**：文献不是堆引用；选择性引用、英语偏误和发表偏差会误导，综述也可能复制他人错误，需批判性评估而非罗列。

### 研究设计

**定义**：研究设计是把问题转化为可检验方案，包括数据、样本、识别策略、变量、对照和预分析计划。

**机制**：设计需处理偏差、混杂、功效和伦理；实验、准实验、观察和模拟各有识别假设，预注册减少事后调整。

**例子**：例如用双重差分评估政策，事先定义处理组、对照组、结果和时间窗口。

**边界**：设计不是方法堆砌；识别假设不成立、测量错误和样本不足会使结果无效，复杂设计也不能替代清晰问题，事后改设计会引入偏差。

### 复现

**定义**：复现是用相同数据、代码和方法得到相同结果，或在新数据中验证结论。

**机制**：复现需要可得数据、版本化代码、环境、随机种子和文档；计算复现与实证复现不同。

**例子**：例如公开清洗脚本和回归代码，其他研究者运行得到相同系数。

**边界**：复现不是保证正确；数据不可得、代码缺失和保密限制会阻碍，复现相同错误也可能，独立复现和稳健性更重要。

### 证据等级

**定义**：证据等级是对研究设计、偏差控制和可推广性的分级，如系统综述、随机试验、准实验、观察研究和案例。

**机制**：等级反映内部有效性和外部有效性的权衡；随机试验强识别但可能样本窄，观察研究更真实但混杂多。

**例子**：例如随机试验支持药物因果效应，系统综述综合多研究，案例提供机制但难推广。

**边界**：等级不是绝对排序；好观察研究可优于差试验，证据等级也因问题而异，机械套用会忽略情境和测量质量。

### 结论边界与报告

**定义**：结论边界说明研究能主张什么、不能主张什么，报告是透明呈现问题、方法、结果、不确定性和局限。

**机制**：边界包括样本、时期、识别假设、测量误差和外推范围；报告应避免选择性结果、夸大因果和隐藏利益冲突。

**例子**：例如研究只覆盖某国某时期，结论不能直接推广到所有国家；置信区间和局限应报告。

**边界**：边界不是免责声明；事后补限、选择性报告和 p-hacking 会误导，透明也不能修复坏设计，结论应匹配证据强度。
### 数据与制度核对：证据等级

把“证据等级”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“研究报告”时尤其要写明基期和折算方法。

第三是制度边界。证据确定性在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：证据等级

学习“证据等级”最容易停在定义。真正要练的是把它和“研究报告”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“证据确定性”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，证据等级的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，研究报告的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“证据等级”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“研究报告”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：问题、文献、研究设计

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 问题 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 文献 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 研究设计 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（RES-M14）

本模块登记了 6 个知识点：问题、文献、研究设计、复现、证据等级、结论边界与报告。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 问题（关联主文：RES-024、RES-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 文献（关联主文：RES-024、RES-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 研究设计（关联主文：RES-024、RES-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 复现（关联主文：RES-024、RES-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 证据等级（关联主文：RES-024、RES-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 结论边界与报告（关联主文：RES-024、RES-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：证据综合、元分析与研究合并（RES-049）、元分析与研究综合：效应量、异质性与发表偏差（RES-050）、研究可复现性：代码、数据与环境审计（RES-061）。
- 必需先修：因果关系与识别（RES-015）、多重检验与数据窥探（RES-023）。
- 相关与推荐阅读：可复现研究流程（RES-008）、因果关系与识别（RES-015）、多重检验与数据窥探（RES-023）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">证据等级与研究报告：机制链</title>
    <desc id="fig-batch-chain-desc">证据等级与研究报告 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">证据等级与研究报告：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">项模拟研究按证据层级</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">抽样后，平均效应为实…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">项模拟研究按证据层</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">级抽样后，平均效应</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">为实现值 A 层</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">2.4%、B 层</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">4.5%、C 层…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：假设某研究</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">报告要评估“因子 X…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：假设某研</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">究报告要评估“因子</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> X 能预测收益”这</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一主张，手上只有</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">12 项模拟研究。按…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 证据层级 |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究数 | 平均效应…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 证据层级 |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究数 | 平均效应</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> | | --- | ---:</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| ---: | |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A：同行评审、全样…</text>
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
  <figcaption>图 2：证据等级与研究报告的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">证据等级与研究报告：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">证据等级与研究报告：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">项研究是模拟设定，分层标准简化，</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">层均值是点估计，未给置信区间；真</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">实系统综述需要检索策略、纳入排除</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">标准、效应量加权、异质性分析和发…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：因果关系与识别（RES-01</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">5）、多重检验与数据窥探（RES-023</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：证据等级与研究报告的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">证据等级与研究报告：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">证据等级与研究报告：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">项模拟研究按证据层级抽样</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">后，平均效应为实现值 A…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">项研究是模拟设定，分层标</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">准简化，层均值是点估计…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：因果关系与识别（RES-015）、</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">多重检验与数据窥探（RES-023）。</text>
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
  <figcaption>图 4：证据等级与研究报告的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 计算 12 项研究的合并平均效应。
2. 计算 A+B 层的平均效应。
3. 为什么不能只按“是否随机试验”排序？
4. 研究报告至少应写明哪些内容？
5. **来源复核（高阶）。** 在《证据等级与研究报告》中，核心来源[1]《Fifth Review of the Fund's Data Standards Initiatives》（International Monetary Fund）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
6. **跨文综合（高阶）。** 本文「关联」指出：必需先修：因果关系与识别（RES-015）、多重检验与数据窥探（RES-023）。请结合《证据等级与研究报告》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
7. **要点自测。** 在《证据等级与研究报告》的「问题」知识点中，定义是什么？请同时写出它的作用机制。
8. **边界自测。** 《证据等级与研究报告》对「问题」的适用边界是怎样说明的？请举出文中一个例子或反例。
9. **要点自测。** 在《证据等级与研究报告》的「文献」知识点中，定义是什么？请同时写出它的作用机制。
10. **边界自测。** 《证据等级与研究报告》对「文献」的适用边界是怎样说明的？请举出文中一个例子或反例。
11. **要点自测。** 在《证据等级与研究报告》的「研究设计」知识点中，定义是什么？请同时写出它的作用机制。

<details>
<summary>参考答案</summary>

**1.** (4×2.4% + 5×4.5% + 3×8.2%) ÷ 12 = 4.725% ≈ 4.7%，与脚本实跑的 4.7% 一致。

**2.** (4×2.4% + 5×4.5%) ÷ 9 = 3.567% ≈ 3.6%。

**3.** 金融研究很少有随机试验；执行质量、样本外检验和复现同样重要——这也是本文按多维域而非研究类型分层的理由。

**4.** 问题、数据、方法、分层结果、区间、局限、来源和复核状态；不能只报一个合并数字。

**5.** 参考答案：来源[1]为 International Monetary Fund 的《Fifth Review of the Fund's Data Standards Initiatives》（https://www.imf.org/external/np/sta/dsbb/2003/eng/dqaf.htm，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**6.** 参考答案：必需先修：因果关系与识别（RES-015）、多重检验与数据窥探（RES-023）。结合本文的核心内容：例子：例如“最低工资上升是否降低低技能就业”比“最低工资好不好”更可研究。 作答时还应写出边界或反例：例子：例如“最低工资上升是否降低低技能就业”比“最低工资好不好”更可研究。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**7.** 参考答案：定义：研究问题是可回答、有边界、有理论或现实意义的疑问，应明确对象、时间、机制和可观测含义。 机制：好问题具体、可检验、不过宽；它决定数据、设计和结论范围，模糊问题会导致事后挑数据。

**8.** 参考答案：边界：问题不是命题；预设答案、价值判断和不可观测概念会使研究无法检验，问题过窄也可能缺乏意义，需与文献和决策连接。 例子：例如“最低工资上升是否降低低技能就业”比“最低工资好不好”更可研究。

**9.** 参考答案：定义：文献综述是系统阅读、比较和综合已有研究，识别共识、争议、方法和空白。 机制：文献综述应覆盖关键理论、证据、方法和数据，说明检索范围和评价标准； gap 需具体而非“没人研究”。

**10.** 参考答案：边界：文献不是堆引用；选择性引用、英语偏误和发表偏差会误导，综述也可能复制他人错误，需批判性评估而非罗列。 例子：例如比较最低工资研究的不同国家、时期和识别方法，指出制度背景差异。

**11.** 参考答案：定义：研究设计是把问题转化为可检验方案，包括数据、样本、识别策略、变量、对照和预分析计划。 机制：设计需处理偏差、混杂、功效和伦理；实验、准实验、观察和模拟各有识别假设，预注册减少事后调整。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-024-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] International Monetary Fund | 该页逐字给出 DQAF 的结构与维度："Assessments have a six-part structure starting with a review of the legal and institutional environment (prerequisites of quality) and followed by an analysis of five dimensions of quality."，五个质量维度逐字列为 "Assurances of integrity"、"Methodological soundness"、"Accuracy and reliability"、"Serviceability"、"Accessibility"。因此本文旧稿写的"诚信、方法健全性、准确性、适用性、可获取性和前提条件"六个同级维度有两处不成立：prerequisites 是六段结构里的第一环（法律与制度环境），不是第六个维度；页面上也没有名为"适用性"的维度。取证方式：本机 curl 对该 URL 返回 403 与 431 字节机器人拦截体，正文由两条独立提问的网络取回路径取得，两次都给出同一句六段结构（首字母大小写不同）与同一组五个维度名，按"两路径一致"登记；逐字串未经 HTML 字节层核对，故只登记短语级别的一致性，页面级长句不作逐字断言。 |
| [2] BMJ, 312(7023), 71-72 | 本条在本环境**取不回正文**，因此正文不再由它承担逐字依据：curl 对该 URL 与其 http 变体均返回连接层失败（HTTP 000、0 字节）；两条网络取回提问中，第一条只给出短语 "not restricted to randomised trials and meta-analyses" 与 "Integration of individual clinical expertise with the best external evidence."，第二条未返回可核对的完整句。按本站既定规则（两条独立提问须一致才可登记），这句在本中只作书目指引：正文把它改写为"本文自身的判断＋该文献常被视为该观点的出处"，并声明取不回。许可维持 unknown。 |
| [3] GRADE Working Group | 首页逐字列出评估证据确定性的域："Explicit consideration should be given to each of the GRADE domains for assessing the certainty in the evidence (i.e., risk of bias, imprecision, inconsistency, indirectness, publication bias, large effects, dose response gradients, and residual plausible opposing bias)"，并逐字称其方法为 "a common, sensible and transparent approach to grading quality (or certainty) of evidence and strength of recommendations"。域共八项（含 large effects、dose response gradients、residual plausible opposing bias 三项），本文正文只使用前五项，该取舍是本文的选择。取证方式：该主机 HTTPS 在本环境握手失败（curl 000），HTTP 返回 200、96,075 字节，逐字串由剥 style/script 与标签后的正文切片取得并与原 HTML 复核；页脚逐字为 "© 2004-2026 - The GRADE Working Group"，页内无 "All rights reserved" 或任何允许转载的字样。 |
| [4] NIST | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“B-READY: Business Location Pillar 2: Quality of Public Services and Transparency of Information for Business Location”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Georgia, grade 1, English, students in higher level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CM2, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Georgia, grade 9, Language, students in higher level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CP, Mathematics, optimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. International Monetary Fund. “Fifth Review of the Fund's Data Standards Initiatives.” June 25, 2003. License unknown. <https://www.imf.org/external/np/sta/dsbb/2003/eng/dqaf.htm>（访问日期：2026-11-03）
2. Sackett, David L., William M. C. Rosenberg, J. A. Muir Gray, R. Brian Haynes, and W. Scott Richardson. “Evidence based medicine: what it is and what it isn't.” *BMJ* 312, no. 7023 (1996): 71–72. License unknown. <https://pmc.ncbi.nlm.nih.gov/articles/PMC2349778/>（访问日期：2026-10-30，本环境取不回正文）
3. GRADE Working Group. “GRADE home.” License unknown. <https://www.gradeworkinggroup.org/>（访问日期：2026-11-03；本次仅取到公开摘要）
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *B-READY: Business Location Pillar 2: Quality of Public Services and Transparency of Information for Business Location — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BL.P2>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes in Georgia, grade 1, English, students in higher level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.15_GEO.LEAR.TEST.1.ENG.HIGH>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Niger, CM2, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.15_NER.LEAR.TEST.CM2.MATH.MEAN>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Georgia, grade 9, Language, students in higher level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.16_GEO.LEAR.TEST.9.LANG.HIGH>（访问日期：2026-12-19）
11. World Bank. *National assessment for learning outcomes in Niger, CP, Mathematics, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.16_NER.LEAR.TEST.CP.MATH.OPTIM>（访问日期：2026-12-19）
