---
lang: zh-CN
title: 消费与储蓄
slug: consumption-and-saving
summary: 消费是家庭对最终商品和服务的支出，储蓄是可支配收入中未消费的部分；储蓄率衡量这种分配比例，而不是某一时点的存款余额。
---


## 定义

**消费**（consumption）是家庭对最终商品和服务的支出 [1]；**储蓄**（saving）是可支配收入中没有用于消费的部分。两者相加等于**可支配收入**（disposable income，Yd），即 `Yd = C + S`。**储蓄率**是储蓄占可支配收入的百分比 [3]，**平均消费倾向**（average propensity to consume，APC）是消费占可支配收入的百分比。

## 直觉

月可支配收入 10,000 元，消费 8,000 元，储蓄 2,000 元，储蓄率 20%。收入升到 12,000 元时，若消费只增加 1,200 元，储蓄增加 800 元，储蓄率升到 `2,800 ÷ 12,000 ≈ 23.33%`。收入增加的部分没有全部花掉，储蓄率因此上升。储蓄是流量：它记录一段时间内收入与消费的差额，而不是某个时点的存款余额。

## 正式表达

`Yd = C + S`；

`储蓄率 s = S ÷ Yd`；

`APC = C ÷ Yd = 1 - s`（本文给出的定义式：`s` 为储蓄率，该式由 `Yd = C + S` 直接推出）。

把收入变化分解：**边际消费倾向**（marginal propensity to consume，MPC），即 `MPC = ΔC ÷ ΔYd`；**边际储蓄倾向**（marginal propensity to save，MPS），即 `MPS = ΔS ÷ ΔYd`；由 `Yd = C + S` 可得 `MPC + MPS = 1`。线性消费函数 `C = a + b · Yd` 是教学模型，其中 `b` 即 MPC。跨期预算约束为 `C_1 + C_2 ÷ (1 + r) = Y_1 + Y_2 ÷ (1 + r)`（假设没有初始财富，且可按利率 `r` 借贷），说明今天多消费要以未来少消费为代价。

## 适用条件

1. **收入口径。** 可支配收入是税后并包含转移支付的收入，不是工资总额；官方个人储蓄还扣除个人支出，与本文简化式口径不同 [2]。
2. **耐用品在购买时计入。** 汽车和家电按购买时点计入消费，之后的使用不再计入 [1]。住房在消费者价格指数里单列一类，业主住房成本按该类口径计量[2]；"按估算租金（owner-equivalent rent）折算"的具体机制在所引页面中没有出现，本文不把它当作已核实结论。
3. **储蓄是流量。** 把存款转去买股票只是资产组合变化，不改变当期储蓄。
4. **家庭储蓄不等于国民储蓄。** 教材恒等式逐字为 "Total savings = Private savings (S) + Public savings (T – G)"[4]，即总储蓄＝私人储蓄＋政府储蓄（税收减政府购买）。私人储蓄内部是否再分家庭与企业留存收益，该页不作细分，本文也不据此断言。
5. **比较不同时期要用实际值。** 名义储蓄增加可能只是通胀，应扣除价格变化。
6. **生命周期与持久收入。** 按这两个框架的含义：暂时性收入变化主要转为储蓄、对当期消费影响小，持久性收入变化才主要带动消费。旧写法容易被读成相反意思，已按框架原意改写；本站未取回提出该假说的原文，因此这是本文对框架的转述而非实证结论，本篇算例也不使用该框架的任何参数。

## 例子与计算

假设某家庭可支配收入从 10,000 元升到 12,000 元，消费从 8,000 元升到 9,200 元。储蓄从 2,000 元升到 2,800 元；储蓄率从 20% 升到 `2,800 ÷ 12,000 ≈ 23.33%`；APC 从 80% 降到 `9,200 ÷ 12,000 ≈ 76.67%`；`MPC = 1,200 ÷ 2,000 = 0.6`，`MPS = 0.4`。以上均为教学假设。

| 项目 | 收入 10,000 元 | 收入 12,000 元 |
| --- | ---: | ---: |
| 消费 | 8,000 | 9,200 |
| 储蓄 | 2,000 | 2,800 |
| 储蓄率 | 20.00% | 23.33% |
| APC | 80.00% | 76.67% |

<figure>
  <svg role="img" aria-labelledby="fig-cons-title fig-cons-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-cons-title">两个收入水平下的消费与储蓄</title>
    <desc id="fig-cons-desc">两组零基线柱，比例每元 0.015 像素。左组收入一万元：消费八千元柱高一百二十像素，储蓄两千元柱高三十像素。右组收入一万二千元：消费九千二百元柱高第一百三十八像素，储蓄两千八百元柱高四十二像素。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="80" y="60" width="54" height="120" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="142" y="150" width="54" height="30" fill="var(--gold)" opacity="0.85"></rect>
    <rect x="230" y="42" width="54" height="138" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="292" y="138" width="54" height="42" fill="var(--gold)" opacity="0.85"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">元（零基线，每 1 元 = 0.015 像素）</text>
      <text x="86" y="56">8,000</text>
      <text x="148" y="146">2,000</text>
      <text x="236" y="38">9,200</text>
      <text x="298" y="134">2,800</text>
      <text x="82" y="200">收入 10,000 元</text>
      <text x="232" y="200">收入 12,000 元</text>
      <text x="60" y="212" font-size="10">APC 80.00% → 76.67%；储蓄率 20.00% → 23.33%；MPC = 1,200 ÷ 2,000 = 60%</text>
    </g>
  </svg>
  <figcaption>图 1：收入从 10,000 元增至 12,000 元时消费增 1,200 元、储蓄增 800 元，边际消费倾向 60%，平均消费倾向由 80.00% 降到 76.67%。柱自零基线起、每元 0.015 像素，深色为消费、金色为储蓄；金额为教学假设。</figcaption>
</figure>

## 常见误解

**储蓄就是把钱存进银行。** 储蓄是收入减去消费的流量；存款、买基金和还债只是储蓄的使用方式。

**买股票算投资，所以不算储蓄。** 家庭购买已有金融资产不形成新资本 [1]，也不改变当期储蓄，只是资产交换。

**储蓄率越高越好。** 储蓄率上升可能来自不确定性上升或消费收缩，需要结合背景判断。

**名义储蓄增加就是实际储蓄增加。** 通胀会侵蚀购买力，应使用价格指数调整后再比较（口径见 ECO-012）。

<!-- kp-supplement:start -->
## 知识点精读

### 消费储蓄

**定义**：消费是家庭当期用于商品服务的支出，储蓄是收入中未消费的部分，形成未来消费或投资来源。

**机制**：持久收入与生命周期理论把消费平滑到一生；暂时收入冲击更多进储蓄，信贷约束和预防性动机改变路径。

**例子**：例如年终奖若被视为一次性收入，家庭可能大部分存起来；若被视为永久加薪，消费会更快上升。

**边界**：消费储蓄不是道德选择；财富效应、利率、不确定性和社会保障会改变边际消费倾向，总量数据还受人口结构影响。

### 资本形成

**定义**：资本形成是新增或改善固定资产、设备和存货的投资，增加未来生产能力。

**机制**：企业按预期回报、资本成本和融资条件决定投资；公共基础设施通过降低运输和交易成本影响私人投资。

**例子**：例如工厂购置自动化产线，当期是投资支出，未来多年通过提高产量回收成本。

**边界**：资本形成不等于金融投资或房地产交易；折旧、维护、泡沫和低效项目会使账面投资与真实产能脱节。

### 库存

**定义**：库存是企业持有的原材料、在制品和成品，缓冲供需时点差异并支持连续生产。

**机制**：库存变动是投资的一部分；需求突然下降会留下积压，主动补库和被动累库对周期的含义相反。

**例子**：例如汽车经销商在促销前备货，若销量不及预期，库存上升会迫使降价和减产。

**边界**：库存不是越多越安全；资金占用、损耗、过时和技术迭代会提高成本，及时制也依赖稳定供应链。

### 需求供给

**定义**：总需求是各支出部门计划购买的实际商品服务总量，总供给是价格和产能约束下可生产的实际产出。

**机制**：短期需求冲击可改变产出和价格，长期供给由生产率、劳动和资本决定；缺口通过库存、进口和价格调整吸收。

**例子**：例如财政刺激提高总需求，若产能闲置则产出增加，若接近满负荷则更多表现为涨价和进口。

**边界**：总量供需不是单条曲线；预期、瓶颈、能源冲击和全球供应链会使“缺口”难以测量，政策时滞也会改变结果。

### 预期

**定义**：预期是家庭和企业对未来价格、收入、政策和风险的判断，会改变当下的消费、投资和定价。

**机制**：适应性预期按过去外推，理性预期利用所有可得信息；无论哪种，预期通过工资、价格和金融条件自我实现。

**例子**：例如企业预计需求走弱会推迟投资，家庭预计通胀上升可能提前购买，宏观结果因此被预期放大。

**边界**：预期不可直接观测，调查、市场定价和行为实验各有偏差；央行沟通能管理预期，但不能保证准确或统一。

### 冲击和周期

**定义**：冲击是外生的需求、供给、金融或制度变化，周期是经济活动围绕趋势的扩张与收缩。

**机制**：冲击通过传导渠道放大：信贷、库存、就业和预期形成反馈；政策逆周期操作可缓冲，但也可能滞后或推高债务。

**例子**：例如疫情同时打击供给和需求，旅游收入下降又传导到就业和消费，形成比初始冲击更长的收缩。

**边界**：周期不是规则波动；每次冲击的起源、持续性和传导不同，把短期波动外推为长期趋势是常见错误。
### 数据与制度核对：消费

把“消费”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“储蓄”时尤其要写明基期和折算方法。

第三是制度边界。可支配收入在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：消费

学习“消费”最容易停在定义。真正要练的是把它和“储蓄”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“可支配收入”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，消费的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，储蓄的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“消费”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“储蓄”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：消费

1. 用一句话说明“消费”的分子、分母和单位，再说明它与“储蓄”不是同一个指标。
2. 给出一个“可支配收入”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->


### 知识点逐项互查（ECO-M08）

本模块登记了 6 个知识点：消费储蓄、资本形成、库存、需求供给、预期、冲击和周期。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 消费储蓄（关联主文：ECO-015、ECO-016、ECO-018）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 资本形成（关联主文：ECO-015、ECO-016、ECO-018）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 库存（关联主文：ECO-015、ECO-016、ECO-018）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 需求供给（关联主文：ECO-015、ECO-016、ECO-018）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 预期（关联主文：ECO-015、ECO-016、ECO-018）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 冲击和周期（关联主文：ECO-015、ECO-016、ECO-018）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 先修：GDP 与国民经济核算（ECO-011）。
- 进一步阅读：投资与资本形成（ECO-016）、家庭财富与退休投资规划（INV-024）。
- 相关口径：名义值与实际值（ECO-012）、存量与流量（RES-002）。
- 政策应用：财政政策与乘数（ECO-020）以本篇的边际消费倾向为乘数前提。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">消费与储蓄：机制链</title>
    <desc id="fig-batch-chain-desc">消费与储蓄 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">消费与储蓄：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">消费是家庭对最终商品</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">和服务的支出，储蓄是…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">消费是家庭对最终商</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">品和服务的支出，储</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">蓄是可支配收入中未</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">消费的部分；储蓄率</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">衡量这种分配比例…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：消费（consumpt</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ion）是家庭对最终商…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：消费（consum</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ption）是家庭对最</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">终商品和服务的支出</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> ；储蓄（saving）是</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可支配收入中没有用…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设某家庭可支配收入</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">从 10,000 元升到…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设某家庭可支配收</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">入从 10,000</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元升到 12,000</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元，消费从 8,000</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元升到 9,200…</text>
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
  <figcaption>图 2：消费与储蓄的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">消费与储蓄：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">消费与储蓄：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收入口径。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">储蓄就是把钱存进银行。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：消费与储蓄的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">消费与储蓄：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">消费与储蓄：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">消费是家庭对最终商品和服</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">务的支出，储蓄是可支配收…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收入口径。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">储蓄就是把钱存进银行。</text>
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
  <figcaption>图 4：消费与储蓄的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-015-hhcons-5-zh-t wbf-eco-015-hhcons-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-015-hhcons-5-zh-t">家庭最终消费支出占 GDP 比重：五国（1970—2024）</title>
<desc id="wbf-eco-015-hhcons-5-zh-d">世界银行家庭与为住户服务的非营利机构最终消费支出占 GDP 比重，1970—2024 年五国完整年度序列，共 55 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,153.7 49.0,159.0 56.1,156.0 63.1,157.0 70.1,157.3 77.2,162.6 84.2,153.0 91.3,161.3 98.3,171.0 105.3,166.6 112.4,160.5 119.4,152.7 126.4,152.3 133.5,151.9 140.5,161.3 147.6,160.8 154.6,160.2 161.6,164.7 168.7,164.9 175.7,159.9 182.7,163.7 189.8,170.7 196.8,179.5 203.9,183.8 210.9,183.4 217.9,177.6 225.0,173.9 232.0,177.0 239.0,178.4 246.1,176.1 253.1,174.3 260.1,178.3 267.2,180.3 274.2,187.6 281.3,194.6 288.3,197.7 295.3,203.8 302.4,208.5 309.4,212.1 316.4,212.0 323.5,215.3 330.5,213.1 337.6,211.6 344.6,210.2 351.6,207.3 358.7,203.6 365.7,199.9 372.7,200.6 379.8,200.7 386.8,199.3 393.9,203.3 400.9,202.6 407.9,204.6 415.0,198.6 422.0,197.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,128.7 49.0,129.3 56.1,129.4 63.1,130.9 70.1,128.9 77.2,125.7 84.2,125.3 91.3,125.6 98.3,128.0 105.3,128.4 112.4,125.3 119.4,128.6 126.4,123.0 133.5,120.2 140.5,123.8 147.6,121.1 154.6,119.4 161.6,118.2 168.7,117.5 175.7,118.1 182.7,116.5 189.8,116.0 196.8,114.8 203.9,113.0 210.9,113.4 217.9,112.9 225.0,112.8 232.0,114.2 239.0,113.2 246.1,111.9 253.1,109.3 260.1,106.5 267.2,105.1 274.2,104.0 281.3,104.7 288.3,105.1 295.3,105.5 302.4,104.8 309.4,102.4 316.4,101.5 323.5,102.0 330.5,100.6 337.6,102.7 344.6,104.4 351.6,104.5 358.7,105.2 365.7,103.7 372.7,103.4 379.8,104.4 386.8,105.9 393.9,107.4 400.9,102.8 407.9,102.9 415.0,103.5 422.0,102.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,181.7 49.0,177.9 56.1,176.7 63.1,177.8 70.1,175.8 77.2,167.7 84.2,166.6 91.3,166.1 98.3,166.1 105.3,163.1 112.4,162.7 119.4,164.1 126.4,160.4 133.5,159.1 140.5,160.9 147.6,162.0 154.6,163.1 161.6,162.9 168.7,165.6 175.7,165.8 182.7,165.9 189.8,167.6 196.8,165.1 203.9,161.5 210.9,158.4 217.9,157.7 225.0,159.1 232.0,158.6 239.0,156.1 246.1,152.3 253.1,154.2 260.1,151.8 267.2,149.7 274.2,149.8 281.3,150.0 288.3,149.5 295.3,148.8 302.4,149.4 309.4,146.4 316.4,140.2 323.5,142.6 330.5,141.4 337.6,140.0 344.6,138.4 351.6,141.0 358.7,147.0 365.7,150.6 372.7,151.1 379.8,150.7 386.8,151.5 393.9,153.4 400.9,154.4 407.9,148.0 415.0,151.2 422.0,153.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,146.5 49.0,145.8 56.1,143.7 63.1,145.2 70.1,145.9 77.2,137.7 84.2,138.0 91.3,137.1 98.3,139.0 105.3,138.0 112.4,135.5 119.4,133.6 126.4,133.9 133.5,133.6 140.5,134.2 147.6,136.3 154.6,141.2 161.6,139.8 168.7,141.4 175.7,141.2 182.7,143.9 189.8,144.9 196.8,144.8 203.9,142.0 210.9,143.6 217.9,144.7 225.0,143.1 232.0,143.0 239.0,144.8 246.1,142.8 253.1,141.6 260.1,141.7 267.2,142.2 274.2,138.9 281.3,139.8 288.3,138.4 295.3,141.5 302.4,147.0 309.4,146.5 316.4,139.0 323.5,143.8 330.5,147.0 337.6,145.6 344.6,146.9 351.6,150.3 358.7,151.3 365.7,151.9 372.7,153.5 379.8,152.9 386.8,152.4 393.9,158.8 400.9,160.8 407.9,152.1 415.0,151.7 422.0,150.6"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,63.1 49.0,61.1 56.1,61.2 63.1,63.7 70.1,56.7 77.2,69.7 84.2,78.9 91.3,74.8 98.3,73.7 105.3,76.3 112.4,69.4 119.4,75.1 126.4,78.5 133.5,77.1 140.5,80.3 147.6,85.8 154.6,85.2 161.6,90.9 168.7,95.4 175.7,102.0 182.7,105.7 189.8,105.9 196.8,110.2 203.9,111.2 210.9,113.2 217.9,117.1 225.0,114.2 232.0,116.4 239.0,116.7 246.1,116.1 253.1,117.0 260.1,115.6 267.2,119.4 274.2,124.5 281.3,135.2 288.3,138.4 295.3,142.7 302.4,143.9 309.4,140.8 316.4,143.2 323.5,147.4 330.5,142.4 337.6,141.5 344.6,137.5 351.6,135.9 358.7,132.9 365.7,132.0 372.7,133.9 379.8,132.0 386.8,126.5 393.9,125.9 400.9,126.4 407.9,139.5 415.0,141.5 422.0,140.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">85.4 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">30.8 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1970</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：家庭最终消费支出占 GDP 比重：五国（1970—2024）。单位：% GDP；样本：1970—2024 年5国完整年度序列，共 55 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（NE.CON.PRVT.ZS），见来源[13]；可复算数据表：docs/data-verification/wb-eco-015-hhcons.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-015-savings-6-zh-t wbf-eco-015-savings-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-015-savings-6-zh-t">总储蓄占 GDP 比重：五国（1996—2024）</title>
<desc id="wbf-eco-015-savings-6-zh-d">世界银行国民总储蓄占 GDP 比重，1996—2024 年五国完整年度序列，共 29 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,110.5 55.6,106.4 69.1,112.2 82.7,119.8 96.3,123.2 109.9,116.9 123.4,110.2 137.0,95.3 150.6,81.7 164.1,81.0 177.7,71.4 191.3,62.9 204.9,56.7 218.4,62.6 232.0,58.7 245.6,67.8 259.1,69.7 272.7,74.6 286.3,73.6 299.9,82.8 313.4,88.1 327.0,86.2 340.6,88.5 354.1,90.5 367.7,89.6 381.3,84.6 394.9,84.0 408.4,93.6 422.0,92.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,190.9 55.6,185.8 69.1,183.5 82.7,185.5 96.3,185.9 109.9,190.8 123.4,196.3 137.0,200.3 150.6,199.0 164.1,197.4 177.7,192.8 191.3,200.3 204.9,210.4 218.4,215.3 232.0,209.0 245.6,205.0 259.1,196.3 272.7,195.5 286.3,190.9 299.9,190.7 313.4,195.5 327.0,193.7 340.6,192.7 354.1,191.5 367.7,196.3 381.3,199.2 394.9,196.7 408.4,201.7 422.0,203.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,126.1 55.6,126.9 69.1,132.3 82.7,139.8 96.3,137.5 109.9,142.9 123.4,147.9 137.0,147.7 150.6,145.6 164.1,145.1 177.7,143.6 191.3,141.3 204.9,148.2 218.4,162.4 232.0,158.3 245.6,161.9 259.1,164.5 272.7,163.1 286.3,159.4 299.9,149.0 313.4,146.7 327.0,144.3 340.6,144.6 354.1,144.3 367.7,148.1 381.3,142.6 394.9,146.0 408.4,141.1 422.0,138.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,177.9 55.6,177.5 69.1,175.6 82.7,179.7 96.3,180.3 109.9,179.7 123.4,181.6 137.0,186.0 150.6,175.5 164.1,176.1 177.7,166.4 191.3,158.5 204.9,162.7 218.4,174.2 232.0,167.9 245.6,158.1 259.1,162.1 272.7,163.0 286.3,158.9 299.9,158.3 313.4,154.6 327.0,155.3 340.6,150.4 354.1,154.2 367.7,160.7 381.3,154.9 394.9,164.8 408.4,162.9 422.0,168.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,159.5 55.6,157.3 69.1,164.4 82.7,165.4 96.3,163.4 109.9,162.8 123.4,155.0 137.0,144.9 150.6,132.8 164.1,128.2 177.7,119.9 191.3,117.2 204.9,120.4 218.4,123.1 232.0,120.2 245.6,125.2 259.1,124.6 272.7,128.7 286.3,132.2 299.9,136.5 313.4,139.6 327.0,139.7 340.6,141.0 354.1,148.2 367.7,152.5 381.3,147.5 394.9,133.0 408.4,128.7 422.0,129.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">54.3 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">10.9 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1996</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：总储蓄占 GDP 比重：五国（1996—2024）。单位：% GDP；样本：1996—2024 年5国完整年度序列，共 29 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（NY.GNS.ICTR.ZS），见来源[14]；可复算数据表：docs/data-verification/wb-eco-015-savings.csv。</figcaption>
</figure>

## 练习

1. **概念辨别：** 家庭购买新建住房在国民核算中属于消费还是投资？
2. **计算：** 可支配收入 8,000 元、消费 6,800 元；收入升到 9,000 元、消费 7,400 元。求两期储蓄率与 MPC。
3. **适用条件：** 为什么直接用储蓄率比较不同收入家庭需要谨慎？
4. **来源复核（高阶）。** 在《消费与储蓄》中，核心来源[1]《Principles of Economics 3e, 19.1 Measuring the Size of the Economy: Gross Domestic…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：先修：GDP 与国民经济核算（ECO-011）。请结合《消费与储蓄》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《消费与储蓄》的「消费储蓄」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《消费与储蓄》对「消费储蓄」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《消费与储蓄》的「资本形成」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《消费与储蓄》对「资本形成」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《消费与储蓄》的「库存」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《消费与储蓄》对「库存」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** 投资。新建住宅计入住宅固定投资，不计入消费 [1]。

**2.** 储蓄分别为 1,200 元和 1,600 元；储蓄率为 15% 和 `1,600 ÷ 9,000 ≈ 17.78%`；`MPC = 600 ÷ 1,000 = 0.6`。

**3.** 收入水平、家庭规模、生命周期阶段和社会保障不同，相同储蓄率的含义不同；暂时性收入也会扭曲当期储蓄率。

**4.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 19.1 Measuring the Size of the Economy: Gross Domestic Product》（https://openstax.org/books/principles-economics-3e/pages/19-1-measuring-the-size-of-the-economy-gross-domestic-product，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：先修：GDP 与国民经济核算（ECO-011）。结合本文的核心内容：消费（consumption）是家庭对最终商品和服务的支出 [1]；储蓄（saving）是可支配收入中没有用于消费的部分。 作答时还应写出边界或反例：收入口径。 可支配收入是税后并包含转移支付的收入，不是工资总额；官方个人储蓄还扣除个人支出，与本文简化式口径不同 [2]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：消费是家庭当期用于商品服务的支出，储蓄是收入中未消费的部分，形成未来消费或投资来源。 机制：持久收入与生命周期理论把消费平滑到一生；暂时收入冲击更多进储蓄，信贷约束和预防性动机改变路径。

**7.** 参考答案：边界：消费储蓄不是道德选择；财富效应、利率、不确定性和社会保障会改变边际消费倾向，总量数据还受人口结构影响。 例子：例如年终奖若被视为一次性收入，家庭可能大部分存起来；若被视为永久加薪，消费会更快上升。

**8.** 参考答案：定义：资本形成是新增或改善固定资产、设备和存货的投资，增加未来生产能力。 机制：企业按预期回报、资本成本和融资条件决定投资；公共基础设施通过降低运输和交易成本影响私人投资。

**9.** 参考答案：边界：资本形成不等于金融投资或房地产交易；折旧、维护、泡沫和低效项目会使账面投资与真实产能脱节。 例子：例如工厂购置自动化产线，当期是投资支出，未来多年通过提高产量回收成本。

**10.** 参考答案：定义：库存是企业持有的原材料、在制品和成品，缓冲供需时点差异并支持连续生产。 机制：库存变动是投资的一部分；需求突然下降会留下积压，主动补库和被动累库对周期的含义相反。

**11.** 参考答案：边界：库存不是越多越安全；资金占用、损耗、过时和技术迭代会提高成本，及时制也依赖稳定供应链。 例子：例如汽车经销商在促销前备货，若销量不及预期，库存上升会迫使降价和减产。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-015-01"></div>

<div data-photo="PH-ECO-015-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 支出法核算中，消费是家庭的消费支出；投资指购买新的资本品，因此新建住宅属于投资而不是消费。 |
| [2] U.S. Bureau of Economic Analysis | 个人收入来自工资薪金等来源；可支配个人收入是个人收入减去税收；个人消费支出是消费者支出；个人储蓄等于可支配个人收入减去个人支出，个人支出包括个人消费支出、个人利息支付和个人转移支付。同页列出 CPI 八大类，住房类逐字为"Housing (renter’s cost of housing, homeowner’s cost of housing, fuel oil, bedroom furniture"，即业主住房成本按该类的口径计量；该页不出现 owner-equivalent rent／imputed rent 字样，具体折算机制不由本来源支撑。 |
| [3] U.S. Bureau of Economic Analysis | 个人储蓄率是个人储蓄占可支配个人收入的百分比。 |
| [4] OpenStax | 国民储蓄构成逐字为"The U.S. economy has two main sources for financial capital: private savings from inside the U.S. economy and public savings. Total savings = Private savings (S) + Public savings (T – G)"，即总储蓄＝私人储蓄＋政府储蓄（税收减购买）。该页不出现 retained earnings，私人储蓄内部的家庭／企业之分不由本来源细分。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Adjusted savings: consumption of fixed capital (current US$)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Survey mean consumption or income per capita, bottom 40% of population (2021 PPP $ per day)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Annualized average growth rate in per capita real survey mean consumption or income, bottom 40% of population (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Survey mean consumption or income per capita, total population (2021 PPP $ per day)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Annualized average growth rate in per capita real survey mean consumption or income, total population (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Pesticide consumption (kg per hectare)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示五国居民消费在总产出中的份额及其长期变化；消费占比高不直接等于福利水平高，需与投资、政府支出和净出口一并解读。 |
| [14] 世界银行 | 用于展示五国国民储蓄率的长期水平；国民总储蓄是国民核算口径，与家庭存款余额或居民储蓄率不是同一概念。 |

## 来源

正文中的 [1][2][3][4] 对应以下来源。

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "19.1 Measuring the Size of the Economy: Gross Domestic Product." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/19-1-measuring-the-size-of-the-economy-gross-domestic-product>（访问日期：2026-10-30）
2. U.S. Bureau of Economic Analysis. "Personal Income and Outlays." <https://www.bea.gov/data/income-saving/personal-income>（访问日期：2026-10-30）
3. U.S. Bureau of Economic Analysis. "Personal Saving Rate." <https://www.bea.gov/data/income-saving/personal-saving-rate>（访问日期：2026-10-30）
4. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "31.1 How Government Borrowing Affects Investment and the Trade Balance." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/31-1-how-government-borrowing-affects-investment-and-the-trade-balance>（访问日期：2026-11-03）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Adjusted savings: consumption of fixed capital (current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.DKAP.CD>（访问日期：2026-12-19）
8. World Bank. *Survey mean consumption or income per capita, bottom 40% of population (2021 PPP $ per day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.SPR.PC40>（访问日期：2026-12-19）
9. World Bank. *Annualized average growth rate in per capita real survey mean consumption or income, bottom 40% of population (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.SPR.PC40.ZG>（访问日期：2026-12-19）
10. World Bank. *Survey mean consumption or income per capita, total population (2021 PPP $ per day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.SPR.PCAP>（访问日期：2026-12-19）
11. World Bank. *Annualized average growth rate in per capita real survey mean consumption or income, total population (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.SPR.PCAP.ZG>（访问日期：2026-12-19）
12. World Bank. *Pesticide consumption (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.USE.PEST.ZS>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator NE.CON.PRVT.ZS: Households and NPISHs final consumption expenditure (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/NE.CON.PRVT.ZS>（访问日期：2026-12-21）
14. World Bank. *World Bank Open Data indicator NY.GNS.ICTR.ZS: Gross savings (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/NY.GNS.ICTR.ZS>（访问日期：2026-12-21）
