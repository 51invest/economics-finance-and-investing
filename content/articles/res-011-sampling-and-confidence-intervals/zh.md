---
lang: zh-CN
title: 抽样与置信区间
slug: sampling-and-confidence-intervals
summary: 置信区间把样本均值和抽样误差放在一起，给出总体均值的一个范围；95% 指重复抽样下约 95% 的区间会覆盖总体均值，而不是这个区间有 95% 的概率包含它。
---


## 研究问题

某假设策略 36 个月的月均收益为 1.20%，样本标准差 2.40%。仅凭 1.20% 能否推断总体均值？换一批样本，结果会差多少？本文构造均值置信区间，说明标准误、t 分布和覆盖率的含义，并指出区间不能修正有偏样本。数值为教学假设。

## 数据

| 项目 | 数值 | 单位或说明 |
| --- | ---: | --- |
| 样本量 n | 36 | 月 |
| 样本均值 x̄ | 1.20 | % / 月 |
| 样本标准差 s | 2.40 | 百分点 |
| 标准误 s/√n | 0.40 | 百分点 |
| 95% 置信区间 | 0.39 至 2.01 | % / 月 |

这是假设的简单随机样本；原始 36 个观测、抽样框和缺失处理没有给出。真实分析应保存这些信息。

## 方法与假设

样本均值的抽样分布以总体均值 μ 为中心，标准误为 σ/√n；当观察独立同分布且样本量足够大（或总体近似正态）时，样本均值近似正态（OpenStax 7.1）。总体标准差未知时，用样本标准差 s 代替，并改用 t 分布，自由度 n-1：

<div class="formula" role="math" aria-label="标准误等于样本标准差除以样本量的平方根">SE = s / √n</div>

<div class="formula" role="math" aria-label="置信区间等于样本均值加减 t 分位数乘以标准误">CI = x̄ ± t(α/2, n-1) × SE</div>

95% 区间使用 t(0.975, 35) = 2.030（OpenStax 8.2；NIST 说明区间宽度由标准差和样本量决定）。

关键假设：简单随机抽样、观察独立、分布没有极端到使 t 近似失效、样本标准差能代表总体波动。若抽样有偏，区间会偏离目标；若观察相关，公式宽度会低估真实不确定性。

## 结果

SE = 2.40/√36 = 0.40（百分点）。

误差界限 = 2.030×0.40 = 0.812。

95% 区间 = 1.20 ± 0.812，即 0.39% 至 2.01%。

若重复抽取同样大小的样本并每次构造区间，约 95% 的区间会覆盖总体均值；单个区间 [0.39, 2.01] 要么覆盖、要么不覆盖，不能说“总体均值有 95% 的概率落在其中”。区间宽度 1.62 个百分点，主要来自 2.40 的月度波动。若样本量增到 100，SE 降为 0.24，区间变为 0.72% 至 1.68%（假设均值和标准差不变）；样本量仍为 36 时，99% 区间更宽，为 0.11% 至 2.29%。

<figure>
  <svg role="img" aria-labelledby="fig-ci-title fig-ci-desc" viewBox="0 0 420 175" width="100%">
    <title id="fig-ci-title">样本均值与其 95% 置信区间</title>
    <desc id="fig-ci-desc">水平数轴从 0 到 2.5 每月百分数。样本均值 1.20 用圆点标出，95% 置信区间 0.39 至 2.01 用横线与端点竖线表示；0 处画虚线，区间整体位于 0 右侧。</desc>
    <line x1="60" y1="140" x2="380" y2="140" stroke="var(--border)" stroke-width="2"></line>
    <line x1="60" y1="55" x2="60" y2="145" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 3"></line>
    <g stroke="var(--accent)" stroke-width="2">
      <line x1="108" y1="95" x2="308" y2="95"></line>
      <line x1="108" y1="87" x2="108" y2="103"></line>
      <line x1="308" y1="87" x2="308" y2="103"></line>
    </g>
    <circle cx="208" cy="95" r="6" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="70" y="80">95% 区间 0.39 至 2.01（t 分布，df = 35）</text>
      <text x="200" y="120">x̄ = 1.20</text>
      <text x="56" y="158">0</text>
      <text x="122" y="158">0.5</text>
      <text x="183" y="158">1.0</text>
      <text x="245" y="158">1.5</text>
      <text x="306" y="158">2.0</text>
      <text x="368" y="158">2.5</text>
      <text x="66" y="50">月度超额收益（% / 月）；虚线为零效应</text>
    </g>
  </svg>
  <figcaption>图 1：36 个月样本的均值 1.20% / 月，标准误 0.40 百分点，按 df = 35 的 t 临界值 2.030 得 95% 区间 0.39% 至 2.01%（1.20 ± 2.030 × 0.40）。区间不含 0 只说明在该样本下能拒绝&quot;均值为零&quot;，不说明效应大小，也不保证重复抽样一定覆盖真值。数值为教学假设。</figcaption>
</figure>

## 图解：中心、宽度、覆盖率

<figure id="figure-ci-three-layers">
  <svg role="img" aria-labelledby="fig-ci-layers-title fig-ci-layers-desc" viewBox="0 0 380 420" width="100%">
    <title id="fig-ci-layers-title">置信区间的三层解释：标准误、区间宽度与覆盖率边界</title>
    <desc id="fig-ci-layers-desc">第一层由样本标准差二点四、样本量三十六算出标准误零点四，并用 t 临界值二点零三得误差界限零点八一二；第二层比较 n 三十六的百分之九十五区间、n 一百的百分之九十五区间与 n 三十六的百分之九十九区间；第三层说明覆盖率、抽样偏差、依赖结构与经济意义四条边界。</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">置信区间：中心、宽度、覆盖率</text>
    <text x="20" y="43" font-size="9" fill="var(--muted)" font-family="inherit">36 个月，月均 1.20%，样本标准差 2.40%</text>
    <rect x="16" y="54" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="70" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">① 从样本到标准误</text>
    <text x="28" y="91" font-size="9" fill="var(--secondary)" font-family="inherit">SE = s / √n = 2.40 / √36 = 0.40</text>
    <text x="28" y="110" font-size="9" fill="var(--secondary)" font-family="inherit">t(0.975, df = 35) = 2.030</text>
    <text x="28" y="129" font-size="9" fill="var(--secondary)" font-family="inherit">误差界限 = 2.030 × 0.40 = 0.812</text>
    <rect x="16" y="164" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="180" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">② 三个区间，三种宽度</text>
    <text x="28" y="201" font-size="8.9" fill="var(--secondary)" font-family="inherit">95%，n = 36：0.39 – 2.01（宽 1.62）</text>
    <text x="28" y="220" font-size="8.9" fill="var(--secondary)" font-family="inherit">95%，n = 100：0.72 – 1.68（宽 0.96）</text>
    <text x="28" y="239" font-size="8.9" fill="var(--secondary)" font-family="inherit">99%，n = 36：0.11 – 2.29（宽 2.18）</text>
    <text x="28" y="259" font-size="8.4" fill="var(--muted)" font-family="inherit">样本量放大缩窄区间；置信水平抬高加宽区间。</text>
    <rect x="16" y="274" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="290" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">③ 四条边界</text>
    <text x="28" y="311" font-size="8.6" fill="var(--secondary)" font-family="inherit">95% 是重复抽样的覆盖率，不是单个区间的概率</text>
    <text x="28" y="329" font-size="8.6" fill="var(--secondary)" font-family="inherit">区间只覆盖抽样误差，不修选择偏差与幸存偏差</text>
    <text x="28" y="347" font-size="8.6" fill="var(--secondary)" font-family="inherit">序列相关、重叠样本会让普通标准误偏小</text>
    <text x="28" y="365" font-size="8.6" fill="var(--secondary)" font-family="inherit">统计上不含 0 ≠ 经济上重要；还要看效应大小</text>
    <text x="20" y="400" font-size="8.6" fill="var(--muted)" font-family="inherit">图为教学假设；n = 100 与 99% 区间沿用同一均值与标准差。</text>
  </svg>
  <figcaption>图 2：三层读置信区间。先算标准误：2.40/√36 = 0.40，t 临界值 2.030，误差界限 0.812；再比宽度：95%/n=36 为 0.39–2.01，n 增到 100 缩为 0.72–1.68，99%/n=36 放宽到 0.11–2.29；最后看边界：95% 是覆盖率、区间不修偏差、依赖结构会让标准误偏小，统计显著也不等于经济重要。数字为教学假设。</figcaption>
</figure>

## 稳健性

改用 z = 1.96 得 0.42% 至 1.98%，与 t 结果接近；小样本时差异更大，应使用 t。提高置信水平会加宽区间，降低样本量也会加宽。检查异常值和子时期：若去掉最大月后均值明显下降，说明结论依赖少数观测。用自助法重抽样可检查非正态下的区间，但不能修复选择偏差。若收益存在序列相关、重叠期或按基金聚类，普通标准误偏小，应使用稳健或聚类标准误。失败条件：便利样本、幸存者偏差、缺失非随机、样本量过小且分布厚尾。

## 局限

置信区间只覆盖抽样误差，不覆盖偏差。95% 覆盖率依赖抽样设计和模型假设；真实金融样本往往不是简单随机样本，基金历史还有幸存和回填偏差。区间不说明经济意义，也不检验因果。样本均值对极端值敏感；非正态、小样本下 t 区间可能失真。本文数值为假设。

## 复现

1. 固定抽样框、期间、频率和缺失规则。
2. 计算 n、x̄ 和 s。
3. 计算 SE = s/√n。
4. 选择置信水平和 t 分位数，自由度 n-1。
5. 计算区间，报告单位、样本期和假设。
6. 检查异常值、子时期和依赖结构。

```text
se = s / sqrt(n)
margin = qt(0.975, df=n-1) * se
ci = (mean - margin, mean + margin)
```

## 结论强度

在假设的 36 个月简单随机样本中，月均收益的 95% 置信区间为 0.39% 至 2.01%。这描述抽样不确定性，不是对策略未来收益的预测，也不证明收益来自技能。若样本有偏或观察相关，区间会过窄。

<!-- kp-supplement:start -->
## 知识点精读

### 置信区间

**定义**：置信区间是围绕估计值构造的区间，在重复抽样下以一定频率覆盖真实参数。

**机制**：区间由估计值、标准误和临界值决定；95% 置信区间不意味着真实参数有 95% 概率落在该区间。

**例子**：例如样本均值 10、标准误 2，95% 区间约为 6.1 到 13.9。

**边界**：置信区间不是概率陈述；频率学派含义是重复抽样覆盖率，模型错误、偏差和多重比较会使实际覆盖下降，窄区间也不代表重要。

### 假设检验

**定义**：假设检验设定原假设和备择假设，用样本数据判断是否拒绝原假设。

**机制**：检验统计量、显著性水平和 p 值衡量证据；p 值是在原假设下观察到至少如此极端结果的概率，不是原假设为真的概率。

**例子**：例如比较两组均值，p 值小于 0.05 常被说成统计显著，但不等于效应大或因果成立。

**边界**：检验不是证明；显著性受样本量、多重比较和设定影响，p 值不能给出效应大小或实际重要性，拒绝原假设也不证明备择假设。

### 效应大小

**定义**：效应大小是结果的实际 magnitude，如均值差、标准化差、相关系数或风险差，独立于样本量。

**机制**：效应大小帮助判断实际重要性；标准化效应便于跨研究比较，但需结合单位和情境解释。

**例子**：例如药物降低血压 5 毫米汞柱，统计显著但临床意义可能有限。

**边界**：效应大小不是 p 值；大样本可使微小效应显著，标准化也会掩盖单位和分布，效应大小仍受测量和设计偏差影响。

### 功效

**定义**：统计功效是当备择假设为真时正确拒绝原假设的概率，通常用 1 减第二类错误概率表示。

**机制**：功效随样本量、效应大小、显著水平和方差变化；功效不足会漏掉真实效应，功效过高会把微小差异当重要。

**例子**：例如小样本检测小效应，功效可能只有 30%，真实效应常被漏掉。

**边界**：功效不是事后借口；低功效研究不可靠，事后功效计算也有争议，高功效不等于设计无偏，测量和多重比较仍会影响。

### 贝叶斯更新与多重检验

**定义**：贝叶斯更新用先验和似然得到后验，多重检验是同时检验许多假设时控制错误率。

**机制**：后验正比于先验乘似然，随数据更新；多重检验用 Bonferroni、FDR 等方法控制假阳性。

**例子**：例如先验认为某策略难有效，看到有限证据后后验仍保守；检验 100 个因子需校正阈值。

**边界**：贝叶斯不是主观任意；先验选择影响结果，后验也依赖模型；多重检验校正会降低功效，未校正的“显著”结果常是数据窥探。
### 数据与制度核对：抽样

把“抽样”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“标准误”时尤其要写明基期和折算方法。

第三是制度边界。中心极限定理在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：抽样

学习“抽样”最容易停在定义。真正要练的是把它和“标准误”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“中心极限定理”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，抽样的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，标准误的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“抽样”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“标准误”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：置信区间、假设检验、效应大小

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 置信区间 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 假设检验 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 效应大小 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（RES-M03）

本模块登记了 5 个知识点：置信区间、假设检验、效应大小、功效、贝叶斯更新与多重检验。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 置信区间（关联主文：RES-011、RES-012、RES-023）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 假设检验（关联主文：RES-011、RES-012、RES-023）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 效应大小（关联主文：RES-011、RES-012、RES-023）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 功效（关联主文：RES-011、RES-012、RES-023）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 贝叶斯更新与多重检验（关联主文：RES-011、RES-012、RES-023）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。


### 知识点互查记录（RES-M03）

复核本模块时，建议按“概念界定、机制链条、边界条件、例子复算、来源核对”五个环节逐项留痕：第1项围绕“置信区间”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第2项围绕“假设检验”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第3项围绕“效应大小”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第4项围绕“功效”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第5项围绕“贝叶斯更新与多重检验”记录其定义出处、与相邻知识点的联系以及一个可复算例子；并把关联主文（RES-011、RES-012、RES-023、RES-011、RES-012、RES-023）中的同一表述相互对照。若发现口径不一致，应标明差异来自时间范围、样本对象还是指标定义，再决定修改正文还是收窄结论；复核完成后保留记录，供下一次更新按同一路径复查。

## 关联

- 必需先修：概率分布与期望方差（RES-009）。
- 相关与推荐阅读：概率分布与期望方差（RES-009）、假设检验与实际意义（RES-012）、线性回归入门（RES-013）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">抽样与置信区间：机制链</title>
    <desc id="fig-batch-chain-desc">抽样与置信区间 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">抽样与置信区间：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">置信区间把样本均值和</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">抽样误差放在一起，给…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">置信区间把样本均值</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">和抽样误差放在一起</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，给出总体均值的一</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个范围；95%</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指重复抽样下约…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：某假设策略</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> 36 个月的月均收益…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：某假设策</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">略 36 个月的月均</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收益为 1.20%，样本</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">标准差 2.40%。仅</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">凭 1.20%…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">单位或说明 | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单位或说明 | |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">--- | ---: |</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">--- | | 样本量</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">n | 36 | 月 | |…</text>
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
  <figcaption>图 3：抽样与置信区间的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">抽样与置信区间：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">抽样与置信区间：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">置信区间只覆盖抽样误差，不覆盖偏</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">差。95% 覆盖率依赖抽样设计和模</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">型假设；真实金融样本往往不是简单</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">随机样本，基金历史还有幸存和回填…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：概率分布与期望方差（RES</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-009）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：抽样与置信区间的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">抽样与置信区间：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">抽样与置信区间：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">置信区间把样本均值和抽样</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">误差放在一起，给出总体均…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">置信区间只覆盖抽样误差，</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">不覆盖偏差。95%…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：概率分布与期望方差（RES-00</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">9）。</text>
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
  <figcaption>图 5：抽样与置信区间的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 解释“95% 置信区间”的正确说法和常见错误说法。
2. 若 n = 100、均值 1.20%、s = 2.40%，求 95% 区间（t = 1.984）。
3. 如果只调查仍然存续的基金，置信区间会怎样？
4. 用 100 字说明《抽样与置信区间》里的核心指标，必须写出分母和单位。
5. 把“抽样”与“标准误”各写成一个可观察变量，并指出二者的时间差。
6. 给“中心极限定理”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《抽样与置信区间》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《抽样与置信区间》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《抽样与置信区间》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **回源核对。** 回到来源[1]《Introductory Statistics 2e, 7.1 The Central Limit Theorem for Sample Means (Averages)》，找出正文关于“抽样”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《抽样与置信区间》中哪一个结论需要重写。
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“抽样”。
12. **来源复核（高阶）。** 在《抽样与置信区间》中，核心来源[1]《Introductory Statistics 2e, 7.1 The Central Limit Theorem for Sample Means (Average…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：概率分布与期望方差（RES-009）。请结合《抽样与置信区间》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 正确：重复抽样下约 95% 的区间覆盖总体均值。错误：这个区间有 95% 概率包含总体均值，或总体均值有 95% 概率落在区间内。

**2.** SE = 0.24；误差界限 = 1.984×0.24 ≈ 0.476；区间为 0.72% 至 1.68%。

**3.** 中心会偏高，因为已清盘的基金被排除；区间只反映抽样误差，不能修复幸存者偏差，可能整体偏离真实总体。

**12.** 参考答案：来源[1]为 OpenStax 的《Introductory Statistics 2e, 7.1 The Central Limit Theorem for Sample Means (Averages)》（https://openstax.org/books/introductory-statistics-2e/pages/7-1-the-central-limit-theorem-for-sample-means-averages，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：概率分布与期望方差（RES-009）。结合本文的核心内容：例子：例如样本均值 10、标准误 2，95% 区间约为 6.1 到 13.9。 作答时还应写出边界或反例：例子：例如样本均值 10、标准误 2，95% 区间约为 6.1 到 13.9。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-011-01"></div>

<div data-photo="PH-RES-011-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 样本均值的抽样分布随样本量增大趋近正态，其中心等于总体均值，标准误为 σ/√n。 |
| [2] OpenStax | 总体标准差未知时使用样本标准差 s 和 t 分布；误差界限为 t(α/2)(s/√n)，自由度 n−1，区间为样本均值加减误差界限；假设随机抽样和近似正态总体。 |
| [3] National Institute of Standards and Technology | 置信区间是均值的区间估计；95% 指重复抽样下约 95% 的区间会覆盖真实均值；区间宽度由标准差和样本量决定，样本越大越精确。 |
| [4] World Bank | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Statistical performance indicators (SPI): Pillar 4 data sources score (scale 0-100)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, Switzerland to Niger (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, WFP to Sierra Leone (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, WFP to Tajikistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, ChildFund NZAID and UNICEF to Timor-Leste (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “7.1 The Central Limit Theorem for Sample Means (Averages).” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/7-1-the-central-limit-theorem-for-sample-means-averages>（访问日期：2026-10-30）
2. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “8.2 A Single Population Mean using the Student t Distribution.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/8-2-a-single-population-mean-using-the-student-t-distribution>（访问日期：2026-10-30）
3. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “1.3.5.2 Confidence Limits for the Mean.” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/eda/section3/eda352.htm>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Statistical performance indicators (SPI): Pillar 4 data sources score (scale 0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.SPI.PIL4>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, Switzerland to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_NER.BAS.AID.CHE>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, WFP to Sierra Leone (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_SLE.BAS.AID.WFP>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, WFP to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_TJK.BAS.AID.WFP>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, ChildFund NZAID and UNICEF to Timor-Leste (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_TLS.TOT.AID.CFNZL>（访问日期：2026-12-19）
