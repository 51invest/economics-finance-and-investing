---
lang: zh-CN
title: 财政政策与乘数
slug: fiscal-policy-and-multiplier
summary: 财政政策通过政府支出与税收影响总需求；乘数把初始支出变化放大为更大的均衡产出变化，但受漏出、挤出与供给约束限制。
---


## 定义

**财政政策**（fiscal policy）是政府通过支出与税收影响经济 [1][3]。**乘数**（multiplier）是自主支出每变化一单位引起的均衡产出变化 [2]；政府购买乘数（也称支出乘数，expenditure multiplier）`k_G = 1 ÷ (1 - MPC)`，一次性税收乘数 `k_T = -MPC ÷ (1 - MPC)`，其中 MPC 为边际消费倾向。财政政策既包括相机抉择的支出与税收调整，也包括随周期自动变化的自动稳定器 [3]。

## 直觉

政府购买 100 个单位，直接形成需求；获得收入的家庭按 MPC 消费一部分，商家再获得收入并继续支出。若 MPC=0.6，第一轮 100，第二轮 60，第三轮 36……总和为 `100 ÷ (1-0.6)=250`。这个多轮收入—支出过程就是乘数效应 [2]。减税先增加可支配收入，再按 MPC 转化为消费，因此同样规模下通常小于政府购买 [3]。

## 正式表达

`MPC + MPS = 1`，MPS 为边际储蓄倾向。

`k_G = 1 ÷ (1 - MPC) = 1 ÷ MPS`；`ΔY = k_G × ΔG`。

`k_T = -MPC ÷ (1 - MPC)`；`ΔY = k_T × ΔT`。

若 `ΔG = ΔT`，平衡预算乘数为 1，`ΔY = ΔG`。模型假设价格固定、存在闲置产能、利率不变、封闭经济、一次性税收，且家庭不因预期未来税收而调整储蓄。

## 适用条件

1. **挤出效应。** 政府借款推高利率，可能减少私人投资；乘数因此变小 [3]。
2. **进口漏出。** 部分需求流向进口，小型开放经济体的乘数通常更小 [3]。
3. **李嘉图等价。** 家庭若预期未来增税，可能把减税储蓄起来。
4. **供给约束。** 接近充分就业时，扩张更多推高价格而非产出 [3]。
5. **时滞与政治。** 支出与减税的选择常带有政治偏好 [1]；识别、立法、执行都需要时间。
6. **乘数不唯一。** 估算随国家、时期、工具与经济状态变化，也受货币条件与财政可持续性影响 [3]；支出乘数通常大于减税和转移支付乘数，但并非必然。

边界说明：税收乘数公式、平衡预算乘数等于 1、李嘉图等价与三类政策时滞四点，均不在登记来源的 supports 之内；本文把它们作为教科书通识与模型假设给出，属方法学表述，不是登记来源的引证结论。

## 例子与计算

假设 MPC=0.6（边际消费倾向是无量纲比例），政府购买增加 100 个单位；下文“单位”指同一个未指明的货币单位，不使用任何国家的财政数据：

`k_G = 1 ÷ (1 - 0.6) = 2.5`；`ΔY = 2.5 × 100 = 250` 个单位。

一次性减税 100 个单位：

`k_T = -0.6 ÷ 0.4 = -1.5`；`ΔY = -1.5 × (-100) = +150` 个单位。

平衡预算情形为 `ΔY = 2.5 × 100 + (-1.5) × 100 = 100` 个单位。

| 措施 | 假设变化（单位） | 乘数 | 均衡产出变化（单位） |
| --- | ---: | ---: | ---: |
| 政府购买 | +100 | 2.5 | +250 |
| 一次性减税 | -100 | -1.5 | +150 |
| 平衡预算 | +100 支出、+100 税收 | — | +100 |

以上均为教学假设：封闭经济、固定价格、无挤出、一次性税；现实乘数通常不同。

<figure>
  <svg role="img" aria-labelledby="fig-mult-title fig-mult-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-mult-title">同等规模财政措施的产出效应</title>
    <desc id="fig-mult-desc">三根零基线柱，比例每单位 0.5 像素：政府购买增加一百，均衡产出增加二百五十，柱高一百二十五像素；一次性减税一百，产出增加一百五十，柱高七十五像素；平衡预算增加一百支出与一百税收，产出增加一百，柱高五十像素。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="55" width="60" height="125" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="190" y="105" width="60" height="75" fill="var(--accent)" opacity="0.6"></rect>
    <rect x="290" y="130" width="60" height="50" fill="var(--gold)" opacity="0.85"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">均衡产出变化（零基线，每 1 单位 = 0.5 像素）</text>
      <text x="106" y="50">+250</text>
      <text x="206" y="100">+150</text>
      <text x="306" y="125">+100</text>
      <text x="84" y="200">购买 +100（×2.5）</text>
      <text x="184" y="200">减税 100（×1.5）</text>
      <text x="284" y="200">平衡预算（×1.0）</text>
    </g>
  </svg>
  <figcaption>图 1：同样 100 单位的财政动作，均衡产出变化分别为 +250（购买乘数 2.5）、+150（减税乘数 1.5）与 +100（平衡预算乘数 1.0）。柱自零基线起、每单位 0.5 像素；三组数字就是正文表内 措施 × 乘数 的结果，属教学假设。</figcaption>
</figure>

## 图解：100 怎样变成 250

<figure id="figure-multiplier-rounds">
  <svg role="img" aria-labelledby="fig-mult-rounds-title fig-mult-rounds-desc" viewBox="0 0 380 300" width="100%">
    <title id="fig-mult-rounds-title">乘数的五段：100 变成 250</title>
    <desc id="fig-mult-rounds-desc">横向堆叠条总长三百像素，按一百、六十、三十六、二十一点六和余下三十二点四分段；前四段每段为上一段的百分之六十，最后一段是第五轮及以后各轮之和，五段合计二百五十。</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">政府购买 100，分轮进入收入与支出</text>
    <text x="20" y="43" font-size="9.5" fill="var(--muted)" font-family="inherit">MPC = 0.6｜每轮只把上一轮的 60% 带入下一轮</text>
    <text x="20" y="58" font-size="9.5" fill="var(--muted)" font-family="inherit">每段金额</text>
    <rect x="40" y="82" width="120" height="46" fill="var(--accent)" opacity="0.9" stroke="var(--surface)" stroke-width="0.8"/>
    <rect x="160" y="82" width="72" height="46" fill="var(--accent)" opacity="0.72" stroke="var(--surface)" stroke-width="0.8"/>
    <rect x="232" y="82" width="43.2" height="46" fill="var(--accent)" opacity="0.55" stroke="var(--surface)" stroke-width="0.8"/>
    <rect x="275.2" y="82" width="25.92" height="46" fill="var(--accent)" opacity="0.4" stroke="var(--surface)" stroke-width="0.8"/>
    <rect x="301.12" y="82" width="38.88" height="46" fill="var(--gold)" opacity="0.55" stroke="var(--surface)" stroke-width="0.8"/>
    <g fill="var(--secondary)" font-size="10" font-weight="600" text-anchor="middle" font-family="inherit">
      <text x="100" y="74">100</text>
      <text x="196" y="74">60</text>
      <text x="253.6" y="74">36</text>
      <text x="288.2" y="74">21.6</text>
      <text x="320.6" y="74">32.4</text>
    </g>
    <line x1="40" y1="143" x2="340" y2="143" stroke="var(--border)" stroke-width="1"/>
    <g fill="var(--muted)" font-size="9" text-anchor="middle" font-family="inherit">
      <text x="100" y="158">第 1 轮</text>
      <text x="196" y="158">第 2 轮</text>
      <text x="253.6" y="158">第 3 轮</text>
      <text x="288.2" y="158">第 4 轮</text>
      <text x="320.6" y="158">其余</text>
    </g>
    <text x="340" y="176" font-size="10.5" font-weight="650" fill="var(--text)" text-anchor="end" font-family="inherit">合计 250</text>
    <text x="190" y="204" font-size="11" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">100 + 60 + 36 + 21.6 + 32.4 = 250</text>
    <text x="190" y="225" font-size="10.5" fill="var(--accent)" text-anchor="middle" font-family="inherit">100 ÷ (1 − 0.6) = 250</text>
    <text x="20" y="250" font-size="9.2" fill="var(--muted)" font-family="inherit">40% 未进入下一轮；本算例只含储蓄漏出，未计税收、进口与挤出。</text>
    <text x="20" y="268" font-size="9.2" fill="var(--muted)" font-family="inherit">“其余 32.4”是第 5 轮及以后各轮之和，不是单独一轮。</text>
  </svg>
  <figcaption>图 2：政府购买 100 单位、MPC=0.6 时，支出按 100、60、36、21.6 和余下 32.4 分轮累加，总额 250。前四轮各把上一轮的 60% 带入下一轮，余下 32.4 是第 5 轮及以后各轮之和；40% 漏出。这是封闭经济、固定价格、无挤出的教学算例，不是财政数据。</figcaption>
</figure>

## 常见误解

**乘数总是大于 1。** 开放经济、挤出、供给受限或信心效应下，乘数可能小于 1，甚至为负 [3]。

**政府购买和减税乘数相同。** 政府购买直接进入总需求；减税先经过储蓄漏出，通常较小 [3]。

**乘数是常数。** 它依赖模型、闲置产能、利率反应、进口和预期 [3]。

**财政政策只有支出。** 税收、转移支付和自动稳定器同样重要 [1][3]。

<!-- kp-supplement:start -->
## 知识点精读

### 税收

**定义**：税收是政府强制征收的收入，用于公共支出、再分配和稳定经济，税基和税率共同决定负担。

**机制**：税收改变工作、投资、消费和选址激励；累进、累退和比例税对分配影响不同，归宿取决于供需弹性。

**例子**：例如对含糖饮料征税，若生产者能转嫁，消费者支付更高价格，购买量下降幅度取决于弹性。

**边界**：税收不是免费收入；征管成本、避税、资本流动和地下经济会侵蚀税基，过高税率也可能减少总产出。

### 支出

**定义**：政府支出是公共消费、投资、转移支付和利息等支出，提供公共品、社会保障和需求支持。

**机制**：支出通过购买商品、补贴家庭和投资基础设施影响总需求与供给能力；结构比总量更决定长期效果。

**例子**：例如修建地铁既是当期需求，也降低通勤成本、扩大劳动力市场，形成长期供给收益。

**边界**：支出不是越多越好；低效项目、腐败、挤占私人投资和债务利息会降低回报，转移支付还需防漏和激励设计。

### 乘数

**定义**：乘数是一单位财政支出或减税引起的总产出变化的倍数，反映支出的再循环效应。

**机制**：乘数大小取决于边际消费倾向、闲置产能、税率、进口和利率反应；经济萧条时通常更高。

**例子**：例如政府修路支付工资，工人消费带动本地商店收入，商店再进货，形成多轮支出。

**边界**：乘数不是固定常数；供给瓶颈、价格上升、债务担忧和货币政策抵消会使其接近零甚至为负。

### 公债

**定义**：公债是政府未偿还的借款余额，发行债券弥补赤字并连接当前支出与未来税负。

**机制**：债务可持续性取决于利率、增长率、初级赤字和期限结构；内债与外债、本币与外币风险不同。

**例子**：例如政府发债建学校，若学校提升生产率和税基，未来偿债能力可能增强；若只用于经常支出则压力更大。

**边界**：公债不是家庭债务的简单类比；主权可征税、滚续和货币融资，但也有违约、通胀和挤占私人融资的风险。

### 社保

**定义**：社会保障是通过缴费或税收筹资、对养老、医疗、失业和贫困风险进行集合保障的制度。

**机制**：现收现付用当期缴费支付当期受益，基金积累把缴费投资起来；人口、工资增长和收益率决定可持续性。

**例子**：例如老龄化使养老金缴费者减少、领取者增加，现收现付制度需要提高缴费、延后退休或降低替代率。

**边界**：社保不是纯储蓄；代际契约、再分配和劳动激励相互交织，资格规则、便携性和基金治理会影响效果。

### 财政货币关系和公共选择

**定义**：财政货币关系指政府预算、债务管理与央行货币操作如何相互影响；公共选择研究政治规则如何塑造财政决定。

**机制**：财政扩张可能迫使央行配合或推高利率；央行购债、透支和最后贷款人角色会模糊边界，规则与独立性是关键。

**例子**：例如政府大举发债时，若央行同时购债压低利率，市场可能担心财政货币化，通胀预期上升。

**边界**：没有单一最优制度；选举周期、利益集团和预算软约束会导致顺周期支出，央行独立性也不能消除财政风险。
### 数据与制度核对：财政政策

把“财政政策”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“支出乘数”时尤其要写明基期和折算方法。

第三是制度边界。税收乘数在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：财政政策

学习“财政政策”最容易停在定义。真正要练的是把它和“支出乘数”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“税收乘数”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，财政政策的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，支出乘数的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“财政政策”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“支出乘数”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：财政政策

1. 用一句话说明“财政政策”的分子、分母和单位，再说明它与“支出乘数”不是同一个指标。
2. 给出一个“税收乘数”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->


### 知识点逐项互查（ECO-M12）

本模块登记了 6 个知识点：税收、支出、乘数、公债、社保、财政货币关系和公共选择。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 税收（关联主文：ECO-020、ECO-040）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 支出（关联主文：ECO-020、ECO-040）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 乘数（关联主文：ECO-020、ECO-040）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 公债（关联主文：ECO-020、ECO-040）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 社保（关联主文：ECO-020、ECO-040）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 财政货币关系和公共选择（关联主文：ECO-020、ECO-040）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：自动稳定器与地方财政：乘数的制度边界（ECO-065）、自动稳定器与债务可持续性：赤字、增长率与利率的动态（ECO-088）、财政货币互动与债务可持续性：利率、增长与通胀的三角约束（ECO-099）。
- 先修：GDP 与国民经济核算（ECO-011）、经济周期（ECO-018）。
- 延伸：货币政策传导（ECO-019）、宏观情景分析（INV-006）、消费与储蓄（ECO-015）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">财政政策与乘数：机制链</title>
    <desc id="fig-batch-chain-desc">财政政策与乘数 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">财政政策与乘数：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">财政政策通过政府支出</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">与税收影响总需求；乘…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">财政政策通过政府支</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">出与税收影响总需求</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">；乘数把初始支出变</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">化放大为更大的均衡</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产出变化，但受漏出…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：财政政策（fisca</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">l policy）是政府通…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：财政政策（fis</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cal policy）是政</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">府通过支出与税收影</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">响经济 。乘数（mul</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">tiplier）是自主支…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设 MPC=0.6（边际</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">消费倾向是无量纲比例…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设 MPC=0.6（边</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">际消费倾向是无量纲</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">比例），政府购买增</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">加 100 个单位；下</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">文“单位”指同一个…</text>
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
  <figcaption>图 3：财政政策与乘数的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">财政政策与乘数：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">财政政策与乘数：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">挤出效应。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">乘数总是大于 1。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：财政政策与乘数的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">财政政策与乘数：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">财政政策与乘数：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">财政政策通过政府支出与税</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收影响总需求；乘数把初始…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">挤出效应。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">乘数总是大于 1。</text>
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
  <figcaption>图 5：财政政策与乘数的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-020-govcons-6-zh-t wbf-eco-020-govcons-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-020-govcons-6-zh-t">一般政府最终消费支出占 GDP 比重（1990—2024）</title>
<desc id="wbf-eco-020-govcons-6-zh-d">世界银行一般政府最终消费支出占 GDP 比重年度序列；1990—2024 年五国完整年度观测，共 35 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,136.7 53.2,131.4 64.4,134.4 75.5,140.0 86.7,145.7 97.9,149.1 109.1,154.4 120.2,158.3 131.4,161.4 142.6,160.8 153.8,160.9 164.9,154.3 176.1,147.6 187.3,145.2 198.5,146.3 209.6,147.7 220.8,148.3 232.0,145.9 243.2,136.3 254.4,125.1 265.5,126.6 276.7,134.2 287.9,142.2 299.1,148.4 310.2,154.1 321.4,158.2 332.6,159.8 343.8,163.2 354.9,163.2 366.1,161.4 377.3,149.9 388.5,158.3 399.6,165.4 410.8,167.1 422.0,166.1"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,93.7 53.2,99.2 64.4,92.2 75.5,90.0 86.7,90.7 97.9,88.6 109.1,85.4 120.2,89.7 131.4,93.3 142.6,88.8 153.8,91.2 164.9,93.6 176.1,89.9 187.3,89.4 198.5,96.2 209.6,97.7 220.8,103.8 232.0,110.0 243.2,105.1 254.4,83.9 265.5,89.4 276.7,96.1 287.9,93.7 299.1,89.3 310.2,90.0 321.4,89.3 332.6,86.8 343.8,88.2 354.9,87.5 366.1,81.8 377.3,56.7 388.5,58.0 399.6,62.9 410.8,69.5 422.0,61.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,173.7 53.2,173.2 64.4,168.3 75.5,160.7 86.7,155.7 97.9,150.8 109.1,150.2 120.2,148.6 131.4,142.7 142.6,135.5 153.8,131.6 164.9,122.7 176.1,115.8 187.3,114.8 198.5,116.1 209.6,115.9 220.8,118.3 232.0,118.3 243.2,113.8 254.4,96.2 265.5,97.4 276.7,88.1 287.9,87.4 299.1,88.7 310.2,89.5 321.4,94.7 332.6,94.3 343.8,97.0 354.9,95.5 366.1,91.1 377.3,78.3 388.5,77.1 399.6,74.8 410.8,82.7 422.0,82.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,163.5 53.2,159.1 64.4,153.6 75.5,154.7 86.7,158.1 97.9,168.3 109.1,169.7 120.2,162.4 131.4,147.1 142.6,128.9 153.8,122.8 164.9,128.2 176.1,132.6 187.3,142.4 198.5,151.2 209.6,148.6 220.8,147.9 232.0,150.4 243.2,151.8 254.4,148.4 265.5,150.4 276.7,141.7 287.9,136.7 299.1,136.2 310.2,137.0 321.4,132.1 332.6,130.3 343.8,129.0 354.9,124.7 366.1,120.6 377.3,114.8 388.5,130.9 399.6,126.9 410.8,120.1 422.0,126.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,196.2 53.2,198.9 64.4,201.0 75.5,199.8 86.7,207.1 97.9,205.8 109.1,208.5 120.2,199.5 131.4,188.2 142.6,184.7 153.8,187.7 164.9,190.1 176.1,195.8 187.3,201.5 198.5,207.5 209.6,208.1 220.8,215.3 232.0,214.5 243.2,205.8 254.4,194.0 265.5,199.8 276.7,198.8 287.9,204.0 299.1,209.0 310.2,207.1 321.4,207.3 332.6,208.8 343.8,202.9 354.9,202.2 366.1,199.8 377.3,192.0 388.5,206.6 399.6,197.2 410.8,203.3 422.0,202.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">23.1 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">8.8 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">美国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">德国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">中国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：一般政府最终消费支出占 GDP 比重（1990—2024）。单位：% GDP；样本：1990—2024 年5国完整年度序列，共 35 个年度观测（美国、德国、日本、中国、印度）；数据来源：World Bank Open Data（NE.CON.GOVT.ZS），见来源[13]；可复算数据表：docs/data-verification/wb-eco-020-govcons.csv。</figcaption>
</figure>

## 练习

1. **概念辨别：** MPC=0.75 时，政府购买乘数与一次性税收乘数各是多少？
2. **计算：** MPC=0.8，政府购买增加 50 个单位。简单模型下均衡产出增加多少？若挤出使有效乘数降为 3，增加多少？
3. **适用条件：** 为什么现实中的财政乘数可能小于简单模型？
4. 用 100 字说明《财政政策与乘数》里的核心指标，必须写出分母和单位。
5. 把“财政政策”与“支出乘数”各写成一个可观察变量，并指出二者的时间差。
6. 给“税收乘数”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《财政政策与乘数》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《财政政策与乘数》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《财政政策与乘数》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“财政政策”的常见误读，用一个反例或数量级估算说明它为什么不成立。
11. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“财政政策”相关来源是否真的支持原句，一项查反事实是否可证伪。
12. **来源复核（高阶）。** 在《财政政策与乘数》中，核心来源[1]《Principles of Economics 3e, 30.4 Using Fiscal Policy to Fight Recession, Unemployme…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：GDP 与国民经济核算（ECO-011）、经济周期（ECO-018）。请结合《财政政策与乘数》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** `k_G = 1 ÷ (1-0.75) = 4`；`k_T = -0.75 ÷ 0.25 = -3`。

**2.** 简单模型 `k_G = 1 ÷ (1-0.8) = 5`，`ΔY = 5 × 50 = 250` 个单位；有效乘数为 3 时，`ΔY = 3 × 50 = 150` 个单位。

**3.** 挤出、进口漏出、李嘉图等价、供给约束、时滞与不确定性都会使实际乘数小于简单模型。

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 30.4 Using Fiscal Policy to Fight Recession, Unemployment, and Inflation》（https://openstax.org/books/principles-economics-3e/pages/30-4-using-fiscal-policy-to-fight-recession-unemployment-and-inflation，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：GDP 与国民经济核算（ECO-011）、经济周期（ECO-018）。结合本文的核心内容：财政政策（fiscal policy）是政府通过支出与税收影响经济 [1][3]。 作答时还应写出边界或反例：挤出效应。 政府借款推高利率，可能减少私人投资；乘数因此变小 [3]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-020-01"></div>

<div data-photo="PH-ECO-020-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 财政政策是使用政府支出与税收政策影响经济路径；扩张性财政政策通过增加支出或减税使总需求外移，收缩性政策使其内移；使用支出还是减税常带有政治偏好。 |
| [2] OpenStax | 支出乘数指支出变化引起大于一比一的 GDP 变化；其原因是甲方的支出成为乙方的收入，并引发后续支出与收入；乘数在正负方向都起作用，且部分支出乘数可能小于 1。 |
| [3] International Monetary Fund | 财政政策是使用政府支出与税收影响经济；GDP = C + I + G + NX，政府直接控制 G，并通过税收、转移支付与支出影响 C、I、NX；自动稳定器无需政府新行动即可发挥作用；乘数受储蓄与进口漏出、货币条件、财政可持续性影响，支出措施通常大于减税或转移支付，小型开放经济体通常更小；约束包括通胀担忧、外汇储备、汇率压力与挤出；乘数在开放经济、挤出、供给受限或信心效应下可能小于 1，甚至为负。 |
| [4] OECD | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Adjusted savings: education expenditure (% of GNI)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Proportion of population facing financial hardship due to out-of-pocket health expenditure (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Proportion of population further impoverished due to out-of-pocket health expenditure, based on the societal poverty line (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Proportion of population facing impoverishing out-of-pocket health expenditure, based on the societal poverty line (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Proportion of population facing large (but non-impoverishing) out-of-pocket health expenditure (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Military expenditure (current USD)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示政府直接消费规模的跨国差异；该指标不含转移支付与公共投资，不能单独代表完整财政规模。 |

## 来源

正文中的 [1][2][3] 对应以下来源。

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "30.4 Using Fiscal Policy to Fight Recession, Unemployment, and Inflation." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/30-4-using-fiscal-policy-to-fight-recession-unemployment-and-inflation>（访问日期：2026-10-30）
2. 同上书，"25.2 The Building Blocks of Keynesian Analysis." <https://openstax.org/books/principles-economics-3e/pages/25-2-the-building-blocks-of-keynesian-analysis>（访问日期：2026-10-30）
3. Horton, Mark, and Asmaa El-Ganainy. "Fiscal Policy: Taking and Giving Away." International Monetary Fund. <https://www.imf.org/en/Publications/fandd/issues/Series/Back-to-Basics/Fiscal-Policy>（访问日期：2026-10-30）
4. OECD. *GDP and spending*. OECD. <https://www.oecd.org/en/topics/sub-issues/gdp-and-spending.html>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Adjusted savings: education expenditure (% of GNI) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.AEDU.GN.ZS>（访问日期：2026-12-19）
8. World Bank. *Proportion of population facing financial hardship due to out-of-pocket health expenditure (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH_UHC_FH40>（访问日期：2026-12-19）
9. World Bank. *Proportion of population further impoverished due to out-of-pocket health expenditure, based on the societal poverty line (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH_UHC_FH40_FURTHER>（访问日期：2026-12-19）
10. World Bank. *Proportion of population facing impoverishing out-of-pocket health expenditure, based on the societal poverty line (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH_UHC_FH40_IMPOV>（访问日期：2026-12-19）
11. World Bank. *Proportion of population facing large (but non-impoverishing) out-of-pocket health expenditure (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH_UHC_FH40_LARGE>（访问日期：2026-12-19）
12. World Bank. *Military expenditure (current USD) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/MS.MIL.XPND.CD>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator NE.CON.GOVT.ZS: General government final consumption expenditure (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/NE.CON.GOVT.ZS>（访问日期：2026-12-21）
