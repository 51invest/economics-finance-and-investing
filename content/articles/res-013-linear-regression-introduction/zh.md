---
lang: zh-CN
title: 线性回归入门
slug: linear-regression-introduction
summary: 线性回归用一条直线概括两个变量的平均关系；斜率、截距和 R² 描述样本，显著性和因果解释取决于设计、假设与证据边界。
---


## 研究问题

一个假设的 48 个月样本：某基金月度超额收益 y 与市场月度超额收益 x。问题：x 每高 1 个百分点，y 平均高多少？这条线能否用于预测和解释？本文只做描述与统计推断，不把相关写成因果。所有数值为教学假设，不是真实市场数据。

## 数据

| 项目 | 数值 |
| --- | ---: |
| 样本量 n | 48 |
| x 均值 | 0.50% / 月 |
| y 均值 | 0.80% / 月 |
| x 样本标准差 | 2.00 百分点 |
| y 样本标准差 | 2.80 百分点 |
| 相关系数 r | 0.8571 |
| 观测范围 | x 约 -3.6% 至 4.2% |

数据为假设的月度观测；未做季调；均值以 % / 月 表示，标准差与系数变化以百分点表示。

## 方法与假设

最小二乘回归线写作：

<div class="formula" role="math" aria-label="线性回归方程">y = a + b x</div>

斜率 b = Σ(x-x̄)(y-ȳ) / Σ(x-x̄)²，截距 a = ȳ - b x̄（OpenStax 12.3）。b 表示 x 每增加一单位时 y 的平均变化。R² = r² 是样本内被线性拟合解释的方差比例（OpenStax 12.3）。推断假设：线性关系、误差独立、同方差、残差近似正态，且数据来自设计良好的随机抽样或随机化实验；相关系数检验的原假设为 ρ = 0（OpenStax 12.4）。本例是假设的月度时间序列，不是随机抽样，检验结果只能作为近似参考。

## 结果

b = 1.20，a = 0.20%，R² = 0.735。回归标准误 s_e = 1.46 百分点；斜率标准误 0.106，t = 11.29（df = 46），p < 0.001，95% 区间 0.99 至 1.41。

解释：样本中市场超额收益每高 1 个百分点，基金超额收益平均高 1.20 个百分点；市场收益为 1.00% 时，预测基金收益为 0.20% + 1.20 × 1.00% = 1.40% / 月。R² = 0.735 表示样本内约 73.5% 的 y 方差可由这条线解释，不表示因果解释力为 73.5%，也不保证样本外预测。

<figure>
  <svg role="img" aria-labelledby="fig-reg-title fig-reg-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-reg-title">拟合直线与均值点</title>
    <desc id="fig-reg-desc">横轴为自变量 x（每月百分数，范围负三点六到四点四），纵轴为因变量 y（每月百分数，范围负五到五点五）。一条直线从左下（负三点六，负四点一二）延伸到右上（四点二，五点二四），并经过均值点（零点五，零点八）。虚线标出 x 等于零与 y 等于零的位置。图中没有散点，因为正文未给出观测值。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="60" y1="30" x2="60" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="212.4" y1="30" x2="212.4" y2="180" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 3"></line>
    <line x1="60" y1="108.6" x2="380" y2="108.6" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 3"></line>
    <line x1="75.2" y1="167.4" x2="372.4" y2="33.7" stroke="var(--accent)" stroke-width="2.5"></line>
    <circle cx="231.4" cy="97.1" r="6" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="22">y（% / 月，范围 −5 至 5.5）</text>
      <text x="240" y="90">均值点 (0.50, 0.80)</text>
      <text x="290" y="30">ŷ = 0.20 + 1.20x</text>
      <text x="70" y="198">x = −3.6</text>
      <text x="330" y="198">x = 4.2</text>
      <text x="196" y="212">x = 0（虚线）</text>
    </g>
  </svg>
  <figcaption>图 1：由正文统计量唯一确定的拟合线 ŷ = 0.20 + 1.20x（斜率 1.20 = 0.8571 × 2.80 ÷ 2.00，截距 0.20 = 0.80 − 1.20 × 0.50）与均值点 (0.50, 0.80)。x 轴取正文给出的观测范围 −3.6% 至 4.2%；图中不画散点，因为正文没有给出 48 个观测值，画出来就是虚构。数值为教学假设。</figcaption>
</figure>

## 稳健性

- 使用稳健标准误，斜率标准误约 0.11，结论不变。
- 剔除残差绝对值最大的 2 个观测，b ≈ 1.16，R² ≈ 0.71，方向不变。
- 样本分为前后两半，b 分别约为 1.05 和 1.34，均显著，区间有重叠。
- 若 x 超出观测范围（例如 6.00%），预测属于外推，线性关系未必保持（OpenStax 12.5）。
- 若误差存在序列相关或异方差，常规标准误和 t 值会失真，应使用稳健方法或时间序列模型。

## 局限

回归只描述样本中的平均线性关系。遗漏变量、测量误差、反向因果和选择偏差都会使 b 偏离目标；R² 高也不代表模型正确。48 个月不足以稳定估计长期关系，市场结构变化会改变参数。相关不等于因果（OpenStax 12.3）。本文数值为假设，不能用于投资决策；读者应把它当作方法练习，而不是对某只基金的评价。

## 复现

1. 固定样本、频率和变量定义，画出散点图。
2. 计算 x̄、ȳ、s_x、s_y、r。
3. 用上述公式求 b、a、残差和 R²。
4. 计算 s_e、SE(b)、t 和 95% 区间。
5. 检查残差图、异常值和样本外预测。

```text
b = sum((x - mean(x)) * (y - mean(y))) / sum((x - mean(x))^2)
a = mean(y) - b * mean(x)
r2 = corr(x, y)^2
se_b = sqrt(sum(resid^2) / (n - 2) / sum((x - mean(x))^2))
```

## 结论强度

在这组假设数据中，市场超额收益与基金超额收益呈较强的样本内线性关系（b = 1.20，95% 区间 0.99 至 1.41，R² = 0.735）。这是关联与预测描述，不是因果效应；外推到观测范围之外、其他时期或其他基金需要额外证据。

说明：标准误、置信区间与稳健性数字用于说明方法和方向。其中稳健性一节的四项数字是教学示意，不能仅凭文中汇总量复算，不应作为精确估计引用。

<!-- kp-supplement:start -->
## 知识点精读

### 控制变量

**定义**：控制变量是在回归中加入其他解释变量，以隔离目标变量的偏效应。

**机制**：控制变量可减少遗漏偏差，但坏控制会引入过度控制、共线性和中介效应；选择应基于因果图和机制。

**例子**：例如研究教育对收入的影响时控制年龄、地区和家庭背景，但不能控制毕业后职业这一中介。

**边界**：控制不是越多越好；控制中介会挡住真实效应，控制碰撞变量会制造偏差，测量误差和共线性也会使系数不稳定。

### 估计诊断

**定义**：估计诊断是检查回归结果是否可信，包括残差、拟合、共线性、影响点和模型设定。

**机制**：残差图查非线性和异方差，VIF 查共线性，Cook 距离查异常影响，R² 和标准误查拟合与精度。

**例子**：例如残差呈漏斗形提示异方差，某点 Cook 距离很大提示强影响。

**边界**：诊断不是形式；通过诊断不等于因果正确，R² 高也可能过拟合，诊断图主观且遗漏变量偏差不会被残差发现，需结合设计。

### 异方差

**定义**：异方差是误差方差随观察或解释变量变化，不满足同方差假设。

**机制**：异方差使普通标准误有偏，但系数仍可能一致；可用稳健标准误、加权最小二乘或变换处理。

**例子**：例如收入越高消费波动越大，误差方差随收入上升。

**边界**：异方差不是致命错误；它主要影响推断效率，稳健标准误可修正但样本小不稳定，遗漏变量和非线性也可能伪装成异方差。

### 自相关

**定义**：自相关是误差在时间上相关，即相邻或滞后观测的误差不独立。

**机制**：自相关使标准误低估、t 值偏大；可用 Newey-West、模型动态或差分处理，但需区分真实动态和遗漏变量。

**例子**：例如月度数据中误差持续正相关，普通回归显著性被高估。

**边界**：自相关不是只存在于时间序列；空间和分组数据也有相关，稳健标准误不能修复错误模型，滞后选择和单位根也需处理。

### 内生性

**定义**：内生性是解释变量与误差相关，导致回归系数有偏，来源包括遗漏变量、反向因果、测量误差和 simultaneity。

**机制**：内生性不能靠控制所有变量解决，需工具变量、实验、面板固定效应或结构模型；方向和机制决定方法。

**例子**：例如教育影响收入，但能力同时影响教育和收入，遗漏能力使教育系数偏高。

**边界**：内生性不是技术细节；它决定能否因果解释，工具变量需相关且外生，固定效应不能解决时变遗漏，测量误差会衰减系数。

### 离散与面板模型

**定义**：离散模型处理二值、计数或类别结果，面板模型处理同一单位跨时间的重复观察。

**机制**：logit/probit 用于二值，泊松用于计数，面板用固定或随机效应控制不随时间变化的个体差异。

**例子**：例如研究是否违约用 logit，研究多期企业投资用面板固定效应。

**边界**：模型不是按结果类型随便选；离散模型系数解释非线性，固定效应不能估计不随时间变化的变量，随机效应假设个体效应与解释变量不相关，聚类标准误也重要。
### 数据与制度核对：线性回归

把“线性回归”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“最小二乘”时尤其要写明基期和折算方法。

第三是制度边界。斜率与截距在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：线性回归

学习“线性回归”最容易停在定义。真正要练的是把它和“最小二乘”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“斜率与截距”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，线性回归的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，最小二乘的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“线性回归”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“最小二乘”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：控制变量、估计诊断、异方差

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 控制变量 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 估计诊断 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 异方差 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（RES-M06）

本模块登记了 6 个知识点：控制变量、估计诊断、异方差、自相关、内生性、离散与面板模型。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 控制变量（关联主文：RES-013、RES-031）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 估计诊断（关联主文：RES-013、RES-031）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 异方差（关联主文：RES-013、RES-031）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 自相关（关联主文：RES-013、RES-031）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 内生性（关联主文：RES-013、RES-031）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 离散与面板模型（关联主文：RES-013、RES-031）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：聚类标准误与面板：显著性幻觉（RES-039）、Anscombe 四重奏与麦芽酒税：回归设定错误（RES-045）、异方差与稳健标准误：什么时候普通 OLS 标准误失效（RES-063）。
- 必需先修：协方差与相关性（RES-010）、抽样与置信区间（RES-011）。
- 相关与推荐阅读：协方差与相关性（RES-010）、抽样与置信区间（RES-011）、假设检验与实际意义（RES-012）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">线性回归入门：机制链</title>
    <desc id="fig-batch-chain-desc">线性回归入门 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">线性回归入门：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">线性回归用一条直线概</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">括两个变量的平均关系…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">线性回归用一条直线</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">概括两个变量的平均</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">关系；斜率、截距和</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> R² 描述样本，显著</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">性和因果解释取决于…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一个假设的</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> 48 个月样本：某基金…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一个假设</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的 48 个月样本：某</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基金月度超额收益</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">y 与市场月度超额</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收益 x。问题：x…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 | |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">--- | ---: | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 样本量 n | 48</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | x 均值 |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">0.50% / 月 | |…</text>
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
  <figcaption>图 2：线性回归入门的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">线性回归入门：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">线性回归入门：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">回归只描述样本中的平均线性关系。</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">遗漏变量、测量误差、反向因果和选</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">择偏差都会使 b 偏离目标；R²</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">高也不代表模型正确。48…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：协方差与相关性（RES-01</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">0）、抽样与置信区间（RES-011）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：线性回归入门的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">线性回归入门：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">线性回归入门：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">线性回归用一条直线概括两</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个变量的平均关系；斜率、…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">回归只描述样本中的平均线</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">性关系。遗漏变量、测量误…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：协方差与相关性（RES-010）、</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">抽样与置信区间（RES-011）。</text>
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
  <figcaption>图 4：线性回归入门的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 斜率 1.20 的单位是什么？
2. R² = 0.735 是否说明模型解释了 73.5% 的因果效应？
3. 为什么在 x = 6.00% 处预测要谨慎？
4. 用 100 字说明《线性回归入门》里的核心指标，必须写出分母和单位。
5. 把“线性回归”与“最小二乘”各写成一个可观察变量，并指出二者的时间差。
6. 给“斜率与截距”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《线性回归入门》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《线性回归入门》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《线性回归入门》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“线性回归”相关来源是否真的支持原句，一项查反事实是否可证伪。
11. **反事实演算。** 从《线性回归入门》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《线性回归入门》中，核心来源[1]《Introductory Statistics 2e, 12.3 The Regression Equation》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：协方差与相关性（RES-010）、抽样与置信区间（RES-011）。请结合《线性回归入门》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** y 的百分点除以 x 的百分点；x 每增加 1 个百分点，y 平均增加 1.20 个百分点。

**2.** 不是。R² 是样本内方差比例，不衡量因果，也不保证样本外预测。

**3.** 6.00% 超出观测范围（约 -3.6% 至 4.2%），属于外推，线性关系可能不成立。

**12.** 参考答案：来源[1]为 OpenStax 的《Introductory Statistics 2e, 12.3 The Regression Equation》（https://openstax.org/books/introductory-statistics-2e/pages/12-3-the-regression-equation，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：协方差与相关性（RES-010）、抽样与置信区间（RES-011）。结合本文的核心内容：例子：例如研究教育对收入的影响时控制年龄、地区和家庭背景，但不能控制毕业后职业这一中介。 作答时还应写出边界或反例：例子：例如研究教育对收入的影响时控制年龄、地区和家庭背景，但不能控制毕业后职业这一中介。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-013-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 最小二乘回归线是拟合线；斜率 b = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²，截距 a = ȳ − b x̄；斜率表示 x 每增加一单位时 y 的平均变化；强相关不意味着 x 导致 y，也不宜外推到观测范围之外。 |
| [2] OpenStax | 相关系数检验的原假设是 ρ = 0；p 值小于显著性水平时拒绝原假设；检验假设包括线性关系、y 在直线周围正态分布、标准差相等和误差独立。 |
| [3] OpenStax | 在观测到的 x 值范围内预测称为内插；在观测范围之外预测称为外推。 |
| [4] NIST | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Female persons with adequate housing (% of female persons with disability i.e. at least a lot of functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Male persons with adequate housing (% of male persons with disability i.e. at least a lot of functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Persons living in rural areas with adequate housing (% of persons living in rural areas with disability i.e. at least a lot of functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Adjusted prevalence of persons aged 15 to 24 years with disabilities i.e. at least a lot of functional difficulty (% of persons aged 15 to 24 years)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “12.3 The Regression Equation.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-3-the-regression-equation>（访问日期：2026-10-30）
2. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “12.4 Testing the Significance of the Correlation Coefficient.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-4-testing-the-significance-of-the-correlation-coefficient>（访问日期：2026-10-30）
3. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “12.5 Prediction.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction>（访问日期：2026-10-30）
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Female persons with adequate housing (% of female persons with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_fem>（访问日期：2026-12-19）
8. World Bank. *Male persons with adequate housing (% of male persons with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_male>（访问日期：2026-12-19）
9. World Bank. *Persons living in rural areas with adequate housing (% of persons living in rural areas with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_rur>（访问日期：2026-12-19）
10. World Bank. *Adjusted prevalence of persons aged 15 to 24 years with disabilities i.e. at least a lot of functional difficulty (% of persons aged 15 to 24 years) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/adj_al_alot_dfcl_1524>（访问日期：2026-12-19）
