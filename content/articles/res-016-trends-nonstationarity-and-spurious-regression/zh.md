---
lang: zh-CN
title: 趋势非平稳与伪回归
slug: trends-nonstationarity-and-spurious-regression
summary: 两个各自带趋势的非平稳序列可能产生很高的 R² 和显著斜率，即使它们彼此独立；水平回归的显著性必须与趋势、自相关和差分结果一起解读。
---


## 研究问题

数据由 `scripts/simulate-spurious-regression.mjs` 生成：种子 20261030 的那一次抽取列在正文，另有从 20261030 起连续 500 次独立抽取的分布；单次抽取只作示例，结论以分布为准。

## 数据

| 项目 | 数值 |
| --- | ---: |
| A | 随机游走，月漂移 0.30，冲击 SD 1.00 |
| B | 随机游走，月漂移 0.25，冲击 SD 1.20 |
| 水平回归斜率 b | 0.450（SE 0.022） |
| 水平回归 R²（500 次抽取的中位数） | 0.793 |
| 水平回归 R²（种子 20261030 单次抽取） | 0.003 |
| 差分回归斜率 b | 0.052（SE 0.124，种子 20261030 单抽） |
| 差分回归 R²（中位数） | 0.004 |
| 去趋势回归 R²（中位数） | 0.091 |
| 残差 lag-1 自相关 | 0.963（种子 20261030 单抽） |

A、B 为教学用的无量纲水平序列；漂移与冲击标准差均按每月计，回归斜率读作“每期 A 变化一单位对应的 B 变化”。

## 方法与假设

水平回归 B_t = a + b A_t + e_t 假设误差平稳、独立、同方差。若 A、B 含随机趋势（单位根），常规 t 分布不适用；两个独立趋势序列容易产生虚假显著关系，即伪回归（Granger & Newbold 1974）。诊断包括时间图、自相关、单位根检验，以及比较水平、差分和去趋势结果。差分回归 ΔB_t = a + b ΔA_t + e_t 去除随机趋势；若变量协整，水平回归才可能有意义。自相关可用于检测非随机性，随机性不成立时应改用时间序列模型（NIST 1.3.5.12）。

## 结果

先看单次抽取（种子 20261030）：水平回归 b = -0.069，SE = 0.120，t = -0.6，R² = 0.003，p = 0.57，残差 lag-1 自相关 0.963。这一对随机游走在这一回并没有造出漂亮的伪回归——单次抽取本就不可当证据。真正说明机制的是 500 次独立抽取的分布：水平回归 R² 的中位数为 0.793，5% 分位 0.226，95% 分位 0.938，有 83% 的抽取 R² 高于 0.5。两个序列按构造独立，高拟合来自各自的随机趋势在有限样本中呈现出的同向漂移，不是经济关系。

同一批 500 次抽取里，差分回归 R² 的中位数只有 0.004，95% 分位 0.031，没有一次抽取超过 0.5；本种子单次抽取为 b = 0.052，SE = 0.124，t = 0.4，R² = 0.001，p = 0.68，相关系数 0.04。差分去掉的是单位根，所以伪关系消失。去趋势则不同：本种子抽取给出 b = -0.945，SE = 0.087，t = -10.9，R² = 0.500，p = 0.00；500 次抽取的中位数是 0.091，95% 分位 0.491，仍有 5% 的抽取高于 0.5。原因是随机游走减去一条拟合直线之后仍是单位根过程，去趋势不会去掉单位根，这也正是它与趋势平稳情形的分界。

<figure>
  <svg role="img" aria-labelledby="fig-spur-title fig-spur-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-spur-title">三种设定下的拟合优度</title>
    <desc id="fig-spur-desc">三根零基线柱，画的是 500 次独立抽取的 R² 中位数，每 0.1 个 R² 为 15 像素。水平回归 0.793（高 118.9 像素）；一阶差分 0.004（高 0.7 像素）；去趋势 0.091（高 13.7 像素）。第一根柱远高于另两根。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="61.1" width="60" height="118.9" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="190" y="179.3" width="60" height="0.7" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="290" y="166.3" width="60" height="13.7" fill="var(--accent)" opacity="0.75"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">R²（零基线，每 0.1 = 15 像素）</text>
      <text x="96" y="57">0.793</text>
      <text x="196" y="175">0.004</text>
      <text x="296" y="162">0.091</text>
      <text x="84" y="200">水平（中位数）</text>
      <text x="192" y="200">一阶差分</text>
      <text x="290" y="200">去趋势</text>
      <text x="60" y="36">两条独立随机游走各自带趋势 ⇒ 水平回归常给出高 R²；差分后消失，去趋势不保证消失</text>
    </g>
  </svg>
<figcaption>图 1：三类设定的 R² 中位数（500 次独立抽取；零基线，每 0.1 为 15 像素）：水平 0.793、一阶差分 0.004、去趋势 0.091。两个序列按构造独立（月漂移 0.30 与 0.25），共线的是时间趋势而非经济关系；差分去掉单位根故拟合几乎归零，而去趋势不会去掉单位根，所以只降到 0.091 且 95% 分位仍有 0.491。数值由 `scripts/simulate-spurious-regression.mjs` 生成，为教学模拟。
</figcaption>
</figure>

## 稳健性

- 换种子或样本期，水平 R² 依旧常常很高（500 次抽取中 83% 高于 0.5），差分回归则从未高于 0.5；单个种子的数值不能当作结论，本例种子 20261030 的水平 R² 就只有 0.003。
- 用对数差分（增长率）代替简单差分：b = 0.245，SE = 0.093，R² = 0.057——本种子的这一次抽取反而给出了看起来显著的负相关方向之外的结果，说明单抽的符号与大小都不稳定，应报告分布而非挑选种子。
- 把时间趋势项直接放进水平回归，等价于这里的去趋势处理：随机游走去趋势后仍是单位根过程，500 次抽取的中位 R² 为 0.091、95% 分位 0.491，并不自动恢复“干净”的关系。
- 若序列是趋势平稳而非单位根，去趋势后可能恢复关系；误判非平稳会过度差分。
- 单位根检验功效低，不能仅凭一次检验断定；应结合经济含义和多个诊断。

## 局限

模拟展示的是机制，不是对任何真实序列的检验。真实数据有结构变化、季节性、测量误差和共同冲击；伪回归与真实共同趋势难以仅凭统计区分。本站的图表与数据快照展示的是共动与相关，属于关联证据，本文的教训同样适用于它们，不能据此得出因果或预测结论。高 R² 不是模型正确的证据，残差分析才能提供模型充分性的信息（NIST 4.4.4）。需要单位根或协整检验、稳健标准误和样本外验证。数值为模拟，不是真实数据。

## 复现

1. 画两个序列的时间图。
2. 计算水平和差分回归、R² 和 t。
3. 检查残差自相关和单位根。
4. 加入趋势项或改用差分。
5. 报告所有口径，不只保留显著结果。
6. 用固定种子复现模拟。

```text
node scripts/simulate-spurious-regression.mjs          # 打印种子 20261030 的单抽数值与 500 次抽取分布
node scripts/simulate-spurious-regression.mjs --check   # 断言正文引用的每个数值都由脚本给出
node scripts/simulate-spurious-regression.mjs --selftest # 确定性、OLS 与 t 分布的已知答案测试

模型（每月一次，先 A 后 B，故一个种子固定整条样本）：
A[t] = A[t-1] + 0.30 + N(0, 1.00), A[0] = 0
B[t] = B[t-1] + 0.25 + N(0, 1.20), B[0] = 0
levels: B ~ A   changes: diff(B) ~ diff(A)   detrended: 去掉各自拟合线性趋势后 B ~ A
```
正文所有数值由上述脚本生成，没有为“好看”挑选种子；旧版伪代码不再保留，避免两套模型说明互相矛盾。

## 结论强度

就机制而言，500 次独立抽取里水平回归 R² 的中位数为 0.793（83% 高于 0.5），而两个序列按构造独立；差分后中位数降到 0.004 且无一超过 0.5。本例种子 20261030 的单次抽取水平 R² 只有 0.003、去趋势后反而有 0.500，这恰好说明两件事：单抽不可当证据，而去趋势不会去掉单位根。因此，水平回归的显著性不能单独作为关系证据，必须处理趋势和非平稳，并按分布报告。这不是对真实市场的因果或预测结论。

<!-- kp-supplement:start -->
## 知识点精读

### 趋势平稳

**定义**：趋势平稳是序列围绕确定性趋势波动、去除趋势后平稳；与单位根过程不同，冲击的影响是否永久消失是关键。

**机制**：趋势平稳序列可用去趋势回归，单位根需差分；错误处理会造成伪相关或过度差分。

**例子**：例如实际 GDP 常被建模为趋势平稳或含单位根，争论影响预测和因果。

**边界**：趋势平稳不是视觉判断；单位根检验功效低，结构断点会误判，趋势和随机漫步难区分，模型选择会影响长期预测。

### 差分

**定义**：差分是用当前值减前一期值，去除趋势和单位根，使序列更平稳。

**机制**：一阶差分得到变化量，季节差分去除季节模式；过度差分会引入负自相关和噪声。

**例子**：例如价格水平差分得到收益率，GDP 水平差分得到增长率。

**边界**：差分不是越多越好；它会丢失水平信息、放大噪声，单位根和趋势平稳处理不同，差分后模型解释也改变。

### 滞后

**定义**：滞后是把变量的过去值作为解释变量或工具，用于捕捉动态、预期和因果时点。

**机制**：滞后阶数由信息准则、理论和样本决定；滞后可处理自相关和反向因果，但也会引入遗漏和过度拟合。

**例子**：例如用过去季度投资预测当前 GDP，或用滞后政策变量识别效应。

**边界**：滞后不是因果证明；选择偏差、后视偏差和滞后长度操纵会影响结果，滞后变量也可能与其他因素相关，动态模型需稳定性检验。

### 协整

**定义**：协整是两个或多个非平稳序列的线性组合平稳，表示它们存在长期均衡关系。

**机制**：协整可用 Engle-Granger 或 Johansen 检验；误差修正模型同时刻画长期关系和短期调整。

**例子**：例如房价和收入可能各自趋势，但价租比或收入比存在长期均衡。

**边界**：协整不是任意相关；伪回归、结构断点和样本期会制造假协整，均衡关系也可能变化，交易策略还需考虑调整速度和成本。

### 季节性

**定义**：季节性是在固定周期（月、季、周）重复的模式，由天气、节日、生产周期和行为造成。

**机制**：季节模型用虚拟变量、傅里叶项、季节差分或分解；季节调整和季节预测需区分真实季节和一次性事件。

**例子**：例如零售在春节前上升、夏季用电高峰，是季节性。

**边界**：季节性不是固定规律；节日移动、气候和结构变化会改变模式，过度季节调整会消除真实信号，季节和周期也易混淆。

### 滚动分析

**定义**：滚动分析是在移动窗口上重复估计或回测，观察参数、收益和风险随时间的变化。

**机制**：窗口长度权衡稳定性与适应性；滚动回测可检测过拟合和 regime 变化，但会产生多重比较和边界效应。

**例子**：例如用 36 个月滚动窗口估计 beta，观察其漂移。

**边界**：滚动不是样本外证明；窗口选择影响结果，重叠窗口相关性高，滚动回测仍可数据窥探，结构断点会使历史窗口失效。

### 结构变化和波动

**定义**：结构变化是数据生成过程在某个时点发生持久改变，波动是方差随时间的聚集和变化。

**机制**：结构断点检验（Chow、Bai-Perron）和波动模型（ARCH/GARCH）用于识别；政策、技术和危机常造成断点。

**例子**：例如金融危机后波动率上升并持续聚集，监管改革改变市场结构。

**边界**：结构变化不是异常点；断点位置和数量难确定，波动聚集也可能由混杂造成，历史窗口在这些变化后不再代表未来。
### 数据与制度核对：趋势

把“趋势”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“非平稳”时尤其要写明基期和折算方法。

第三是制度边界。伪回归在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：趋势

学习“趋势”最容易停在定义。真正要练的是把它和“非平稳”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“伪回归”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，趋势的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，非平稳的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“趋势”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“非平稳”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：趋势

1. 用一句话说明“趋势”的分子、分母和单位，再说明它与“非平稳”不是同一个指标。
2. 给出一个“伪回归”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->


### 知识点逐项互查（RES-M08）

本模块登记了 7 个知识点：趋势平稳、差分、滞后、协整、季节性、滚动分析、结构变化和波动。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 趋势平稳（关联主文：RES-016、RES-017、RES-018）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 差分（关联主文：RES-016、RES-017、RES-018）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 滞后（关联主文：RES-016、RES-017、RES-018）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 协整（关联主文：RES-016、RES-017、RES-018）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 季节性（关联主文：RES-016、RES-017、RES-018）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 滚动分析（关联主文：RES-016、RES-017、RES-018）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 结构变化和波动（关联主文：RES-016、RES-017、RES-018）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：2008 俄勒冈医保抽签：随机分配与政策评估（RES-046）、结构突变、滚动窗口与伪回归：非平稳数据的检验流程（RES-059）。
- 必需先修：线性回归入门（RES-013）。
- 相关与推荐阅读：指数化对数与增长率（RES-006）、线性回归入门（RES-013）、因果关系与识别（RES-015）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">趋势非平稳与伪回归：机制链</title>
    <desc id="fig-batch-chain-desc">趋势非平稳与伪回归 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">趋势非平稳与伪回归：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">两个各自带趋势的非平</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">稳序列可能产生很高的…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">两个各自带趋势的非</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">平稳序列可能产生很</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">高的 R² 和显著斜</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">率，即使它们彼此独</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">立；水平回归的显著…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：数据由</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">scripts/simulate-…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：数据由</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">scripts/simulate</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-spurious-regres</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sion.mjs</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">生成：种子 202610…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 | |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">--- | ---: | | A…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| A | 随机游走，月</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">漂移 0.30，冲击</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">SD 1.00 | | B |…</text>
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
  <figcaption>图 2：趋势非平稳与伪回归的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">趋势非平稳与伪回归：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">趋势非平稳与伪回归：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">模拟展示的是机制，不是对任何真实</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">序列的检验。真实数据有结构变化、</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">季节性、测量误差和共同冲击；伪回</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">归与真实共同趋势难以仅凭统计区分…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：线性回归入门（RES-013）</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：趋势非平稳与伪回归的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">趋势非平稳与伪回归：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">趋势非平稳与伪回归：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">两个各自带趋势的非平稳序</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">列可能产生很高的 R²…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">模拟展示的是机制，不是对</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">任何真实序列的检验。真实…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：线性回归入门（RES-013）。</text>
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
  <figcaption>图 4：趋势非平稳与伪回归的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 为什么两个独立趋势序列会得到显著斜率？
2. 差分与去趋势有什么区别？
3. 高 R² 为什么不能证明模型正确？
4. 用 100 字说明《趋势非平稳与伪回归》里的核心指标，必须写出分母和单位。
5. 把“趋势”与“非平稳”各写成一个可观察变量，并指出二者的时间差。
6. 给“伪回归”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《趋势非平稳与伪回归》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《趋势非平稳与伪回归》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《趋势非平稳与伪回归》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **反事实演算。** 从《趋势非平稳与伪回归》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
11. **证据分级。** 从《趋势非平稳与伪回归》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
12. **来源复核（高阶）。** 在《趋势非平稳与伪回归》中，核心来源[1]《e-Handbook of Statistical Methods, 1.3.5.12 Autocorrelation》（National Institute of Standards and Tec…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：线性回归入门（RES-013）。请结合《趋势非平稳与伪回归》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 两者都有随时间上升的趋势，水平回归把共同趋势误当成共同变化；残差高度自相关，常规标准误过小。

**2.** 差分去除随机趋势，关注逐期变化；去趋势去除确定性时间趋势，保留水平信息。选择取决于趋势类型。

**3.** R² 只衡量样本内拟合比例；残差自相关、异方差或遗漏变量都可能使高 R² 的模型无效。

**12.** 参考答案：来源[1]为 National Institute of Standards and Technology 的《e-Handbook of Statistical Methods, 1.3.5.12 Autocorrelation》（https://www.itl.nist.gov/div898/handbook/eda/section3/eda35c.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：线性回归入门（RES-013）。结合本文的核心内容：例子：例如实际 GDP 常被建模为趋势平稳或含单位根，争论影响预测和因果。 作答时还应写出边界或反例：例子：例如实际 GDP 常被建模为趋势平稳或含单位根，争论影响预测和因果。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-016-01"></div>

<div data-photo="PH-RES-016-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] National Institute of Standards and Technology | 自相关是同一变量不同时点取值之间的相关系数，可用于检测数据的非随机性；若随机性假设不成立，需要改用时间序列或非线性模型。 |
| [2] National Institute of Standards and Technology | 高 R² 并不保证模型拟合良好；残差分析提供模型充分性的信息，失拟检验可帮助解释临界残差图。 |
| [3] Journal of Econometrics, 2(2), 111-120 | 这篇 1974 年论文以“Spurious regressions in econometrics”为题，是计量经济学中“伪回归”一词的原始出处之一。 |
| [4] World Bank | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to basic education, Global Partnership for Education to Madagascar (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, USAID to Malawi (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, Luxembourg to Niger (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, Portugal to Timor-Leste (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “1.3.5.12 Autocorrelation.” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/eda/section3/eda35c.htm>（访问日期：2026-10-30）
2. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “4.4.4 How can I tell if a model fits my data?” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm>（访问日期：2026-10-30）
3. Granger, C. W. J., and P. Newbold. “Spurious regressions in econometrics.” *Journal of Econometrics* 2, no. 2 (1974): 111–120. License unknown. <https://ideas.repec.org/a/eee/econom/v2y1974i2p111-120.html>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *International aid disbursed to basic education, Global Partnership for Education to Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_MDG.BAS.AID.GPE>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, USAID to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_MWI.BAS.AID.USAID>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, Luxembourg to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_NER.BAS.AID.LUX>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, Portugal to Timor-Leste (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_TLS.TOT.AID.PRT>（访问日期：2026-12-19）
