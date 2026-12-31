---
lang: zh-CN
title: GDP 与国民经济核算
slug: gdp-and-national-accounts
summary: GDP 是一定时期内一国境内生产的最终产品和服务的市场价值；生产、收入和支出三种核算方法理论上给出同一总量。
---


## 定义

**国内生产总值**（gross domestic product，GDP）是一国或地区在一定时期内生产的全部最终产品和服务的市场价值 [1]。它可按生产（增加值）、收入（要素报酬加上生产税净额与折旧）和支出（最终使用）三种方法核算，理论上结果相等；OpenStax 19.1 把生产侧、需求侧与收入侧列为同一总量的不同核算视角[1]。BEA 把 GDP 称为衡量美国经济活动的综合指标，衡量在美国生产的最终产品和服务价值 [2]。

## 直觉

面包链：农户卖小麦 100 元，磨坊卖面粉 180 元，面包房卖面包 300 元，零售商卖给消费者 360 元。四笔销售额相加为 940 元，但小麦、面粉和面包是中间投入，直接相加会重复计算。GDP 只计最终销售 360 元；按增加值计为 100 + 80 + 120 + 60 = 360 元，结果一致。

## 正式表达

支出法为

`Y = C + I + G + (X - M)`，

其中 C 为居民消费，I 为企业投资与存货变动，G 为政府购买，X - M 为净出口 [1]。收入法把工资、租金、利息、利润相加 [1]；标准国民账户还会纳入生产税净额与折旧（本文按标准口径补充，不归给[1]）；生产法把各行业增加值相加。人均 GDP = GDP ÷ 人口。GDP 是流量，单位为货币/时期；比较时须说明名义或实际、是否季调。

## 适用条件

1. **只计最终产品。** 中间投入不计，否则重复计算。
2. **发生在境内。** 按生产地原则，外资企业在境内生产计入，本国居民境外生产不计入。
3. **经过市场才计入。** 教材逐字说明：地下经济的服务与非法销售"本应计入、但因无法追踪而没有计入"[1]，自家做早餐这类家庭生产也因不进市场而不计入[1]。本站未取回 SNA 关于"自产自用的货物原则上估算计入"的原文，因此本篇不在这里断言该口径；读者若按 SNA 讨论自有生产货物，需另查其条文。
4. **是时期流量。** 不衡量财富存量、分配、环境代价或闲暇。
5. **受修订和口径影响。** 发布方自述此前公布的估计值"含有历史数据并已被修订"[2]，页面上另设更新信息与既发布估计的入口；跨国比较要声明折算口径——世界银行把按市场汇率的 GDP（现价美元）与按购买力平价的 GDP 列为两个不同序列[3]。

## 例子与计算

假设某经济体 C = 600 亿元、I = 150 亿元、G = 200 亿元、X = 120 亿元、M = 170 亿元。则

`GDP = 600 + 150 + 200 + (120 - 170) = 900` 亿元，

净出口为 -50 亿元。各项占比见下表。若人口为 3000 万人，人均 GDP 为 900 亿元 ÷ 3000 万人 = 3000 元。以上均为教学假设。

| 项目 | 金额（亿元） | 占 GDP |
| --- | ---: | ---: |
| 居民消费 C | 600 | 66.7% |
| 投资 I | 150 | 16.7% |
| 政府购买 G | 200 | 22.2% |
| 净出口 X - M | -50 | -5.6% |
| GDP | 900 | 100% |

## 把模型放进真实判断

这一节不再重复定义，而是把“ECO-011”变成一张可以交给同事复核的判断表。先确定你算的是生产端、支出端还是收入端。三者在理论上恒等，实际统计中却因进口、库存和统计误差出现差额，差额本身就是信息。

1. **先定对象和口径。** 先确定你算的是生产端、支出端还是收入端。三者在理论上恒等，实际统计中却因进口、库存和统计误差出现差额，差额本身就是信息。 把主体、时间、单位、对照组写在表头，后面每个数字都必须能回溯到这四个字段。
2. **再算中间链。** 再把名义增量拆成价格与数量。用平减指数而不是 CPI 去 deflate，因为 GDP 覆盖投资、政府支出和出口，CPI 只覆盖居民消费篮子。 不要只保留最终值；把每个乘数、折扣率与时点单独列栏，并在此处引用[5][6]。把每个乘数、折扣率和时点单独列栏，才能看出结论对哪一步最敏感。
3. **最后做压力测试。** 最后做一次人均与实际口径转换：人口增长会让总量上升而人均停滞，汇率换算会让跨国比较随美元周期摆动。 至少改一个价格、一个时间窗口和一个制度假设，记录结论是否翻转。

## 数据与制度核对

把“国内生产总值”与“支出法”放在一起比较前，先做四项核对。第一，单位与分母是否一致；第二，名义与实际、季调与非季调是否已经统一；第三，样本是否受同一法律和会计规则约束；第四，能否用另一个独立来源重算数量级。

## 三个反例

1. **反例 1。** 把 GDP 增长直接当成居民收入增长：利润、折旧、税收和海外要素收入都会在分配环节改变结果。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。
2. **反例 2。** 用支出法残差证明“统计造假”：残差主要来自库存估值、进口时点和季度调整，不能单独承担因果解释。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。
3. **反例 3。** 拿两个国家的名义美元 GDP 比福利：价格水平、非市场生产和收入分配都没有进入这个数字。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。

三个反例共同指向一件事：模型给出的是条件命题，不是无条件预测。把条件写出来，读者才知道什么时候该用、什么时候该停。

## 决策清单

真正要用这篇文章做判断时，按下面五步走，并把每一步的输出留在纸上。

在《GDP 与国民经济核算》中，先看这几条：
- **范围：** 我讨论的主体、市场和时期是什么，是否与来源样本一致？
- **度量：** 核心变量用水平值、比率还是指数，分母和基期是什么？
- **对照：** 如果没有这个事件或政策，最合理的反事实是什么？
- **敏感：** 哪个假设一改，结论就从“成立”变成“不成立”？
- **复核：** 另一个独立来源能否复算数量级，差异如何解释？

清单不能替代判断，但能防止把一句抽象结论直接搬到一个完全不同的场景。

## 与其他文章的接口

- 与 ECO-013 连读，才能把名义 GDP 变成实际 GDP；平减指数和 CPI 的差异是通胀分析的第一道分叉。
- 与 ECO-021 连读，才能把出口、进口和要素收入放回国际收支，不再把 GDP 当成封闭经济。
- 与 RES-001 连读，先统一单位和流量/存量口径，再做任何跨国图表。

把这些接口写进笔记，比单独记住一篇结论更有用：同一模块的知识点应该能互相校验，而不是各自成立、放在一起就矛盾。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-gdp-title fig-gdp-desc" viewBox="0 0 460 230" width="100%">
    <title id="fig-gdp-title">生产、收入与支出三种核算视角</title>
    <desc id="fig-gdp-desc">三个方框分别表示生产、收入和支出，每个方框内的 GDP 都是 900 亿元。箭头把三者连成循环，表示同一笔产出可按增加值、要素收入和最终支出核算。</desc>
    <defs>
      <marker id="gdp-arrow" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
        <path d="M0,0 L6,3 L0,6 Z" fill="var(--muted)"></path>
      </marker>
    </defs>
    <g fill="var(--surface-2)" stroke="var(--border)" stroke-width="1.2">
      <rect x="20" y="64" width="120" height="70" rx="6"></rect>
      <rect x="170" y="64" width="120" height="70" rx="6"></rect>
      <rect x="320" y="64" width="120" height="70" rx="6"></rect>
    </g>
    <g fill="none" stroke="var(--muted)" stroke-width="1.6" marker-end="url(#gdp-arrow)">
      <line x1="140" y1="92" x2="168" y2="92"></line>
      <line x1="290" y1="92" x2="318" y2="92"></line>
      <path d="M380,134 L380,180 L80,180 L80,136"></path>
    </g>
    <g fill="var(--text)" font-size="12" font-family="inherit" text-anchor="middle">
      <text x="80" y="88">生产</text>
      <text x="80" y="106" fill="var(--muted)">增加值 900</text>
      <text x="230" y="84">收入</text>
      <text x="230" y="102" fill="var(--muted)" font-size="9.5">工资、租金、利息、利润</text>
      <text x="230" y="120" fill="var(--muted)">900</text>
      <text x="380" y="88">支出</text>
      <text x="380" y="106" fill="var(--muted)">C+I+G+NX 900</text>
      <text x="230" y="205" fill="var(--muted)" font-size="11">同一产出的三种核算视角（假设值）</text>
    </g>
  </svg>
  <figcaption>图 1： 假设经济体的 GDP 为 900 亿元，生产、收入和支出三种视角给出同一总量。收入框只列要素收入，生产税净额与折旧未单列。图为教学示意，不是真实统计。</figcaption>
</figure>

## 常见误解

**GDP 是财富。** GDP 是时期流量，财富是存量；灾害重建可能提高 GDP，却不必然提高福利。

**中间品也计入 GDP。** 中间投入不计，只计最终产品或各环节增加值。

**二手房和股票交易计入 GDP。** 只有相关佣金和服务费计入，资产本身转手不计 [1]。

**GDP 增长等于生活水平同比例提高。** 还要看人口、分配、自产自用、环境与闲暇。

<!-- kp-supplement:start -->
## 知识点精读

### GDP

**定义**：GDP是一定时期内一国境内生产的最终商品和服务市场价值，按生产地而不是所有者国籍统计。

**机制**：支出法把 GDP 拆成消费、投资、政府支出和净出口；生产法加总增加值，收入法加总要素收入，三者应相互一致。

**例子**：例如一家外资工厂在本国生产并出口，其增加值计入本国 GDP，但利润汇出不影响 GDP 的属地口径。

**边界**：GDP不含家务、地下经济、环境损耗和分配；实际 GDP 还需剔价格影响，不能当作福利总量。

### 收入与支出

**定义**：国民收入核算从生产、收入和支出三个角度记录同一经济流量，理论上应相等。

**机制**：企业增加值形成工资、利润、租金和税收；这些收入再被家庭消费、储蓄或纳税，储蓄通过金融和投资回到支出。

**例子**：例如工人获得工资后消费一部分、储蓄一部分，储蓄被银行贷给企业投资，支出与生产在总量上闭合。

**边界**：统计误差、库存变动和转移支付会使三方不完全相等；收入不等于可支配收入，转移支付和税收要单独处理。

### 价格指数

**定义**：价格指数是追踪一篮子商品和服务价格随时间变化的加权指标，用于剔除物价影响。

**机制**：拉氏指数用基期数量加权，帕氏指数用当期数量加权；权重、替代和品质调整决定指数偏差。

**例子**：例如CPI篮子中食品权重较高，食品涨价会明显推高指数，而电子产品降价只部分抵消。

**边界**：价格指数不是单一“生活成本”；不同家庭消费篮子、地区价格和品质变化会造成体感差异，链式加权与 hedonic 调整也有限。

### 名义实际

**定义**：名义值按当期价格计价，实际值按不变价格或购买力计价；实际值等于名义值经过价格指数调整。

**机制**：实际增长剔除通胀，实际利率近似名义利率减通胀；跨期比较必须统一基期和口径。

**例子**：例如工资名义上涨 5%、物价上涨 6%，实际购买力约下降 1%，名义涨薪不等于生活变好。

**边界**：名义与实际之分不解决分配和品质问题；不同价格指数、税后收入和地区差异会使同一调整得出不同结论。

### 就业

**定义**：就业统计通常把在参考期内从事有报酬工作或自雇的人计为就业，失业则指可工作、找工作但未就业。

**机制**：失业率是失业人数占劳动力人数之比；参与率、工时、临时工作和隐性失业补充总量视角。

**例子**：例如每周工作一小时以上也可能计入就业，但收入不足和工时过短意味着就业质量低。

**边界**：就业口径随调查、年龄、灰市和休假规则变化；失业率下降可能因劳动参与下降，不能直接读成景气改善。

### 部门账户

**定义**：部门账户把家庭、企业、政府、金融和外部部门的经济流量与资产负债表分开记录，显示谁储蓄、谁负债。

**机制**：部门净储蓄与投资差额通过金融交易相互融资；政府赤字、家庭储蓄和经常账户赤字存在会计联系。

**例子**：例如家庭净储蓄流入银行，银行购买政府债券，政府赤字与家庭盈余通过金融部门连接。

**边界**：部门账户是会计恒等，不是因果证明；部门内部异质性和估值变化会掩盖风险，时序与合并口径也重要。
### 数据与制度核对：国内生产总值

把“国内生产总值”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“支出法”时尤其要写明基期和折算方法。

第三是制度边界。增加值在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：国内生产总值

学习“国内生产总值”最容易停在定义。真正要练的是把它和“支出法”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“增加值”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，国内生产总值的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，支出法的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“国内生产总值”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“支出法”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：GDP、收入与支出、价格指数

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| GDP | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 收入与支出 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 价格指数 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |

<figure>
  <svg role="img" aria-labelledby="eco-011-zh-fig5-title eco-011-zh-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-011-zh-fig5-title">参数扰动下的结果敏感性</title>
    <desc id="eco-011-zh-fig5-desc">以国内生产总值为对象的四项教学情景：基准 100，折价上升、成本上升和时滞延长分别把结果压到 74、88 和 61。数字为教学假设，不是实测。</desc>
    <rect x="14" y="10" width="432" height="30" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">同一个模型，四个假设</text>
    <line x1="40" y1="236" x2="430" y2="236" stroke="var(--border)"></line>
    <rect x="54" y="94" width="58" height="142" fill="var(--accent)" opacity="0.55"></rect>
    <text x="83" y="86" text-anchor="middle" font-size="10" fill="var(--text)">100</text>
    <text x="83" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">基准</text>
    <rect x="152" y="131" width="58" height="105" fill="var(--accent)" opacity="0.65"></rect>
    <text x="181" y="123" text-anchor="middle" font-size="10" fill="var(--text)">74</text>
    <text x="181" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">折价 +10%</text>
    <rect x="250" y="111" width="58" height="125" fill="var(--accent)" opacity="0.75"></rect>
    <text x="279" y="103" text-anchor="middle" font-size="10" fill="var(--text)">88</text>
    <text x="279" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">成本 +10%</text>
    <rect x="348" y="150" width="58" height="86" fill="var(--accent)" opacity="0.8500000000000001"></rect>
    <text x="377" y="142" text-anchor="middle" font-size="10" fill="var(--text)">61</text>
    <text x="377" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">时滞 +2 季</text>
  </svg>
  <figcaption>图 2： 参数扰动下的结果敏感性。 四项情景使用同一教学模型；柱高只说明方向和量级，不是统计估计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="eco-011-zh-fig6-title eco-011-zh-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-011-zh-fig6-title">结论可用性矩阵</title>
    <desc id="eco-011-zh-fig6-desc">四项边界条件：把 GDP 增长直接当成居民收入增长：利润、折旧、税收和海外要素收入都会在分配环节改变结果。；用支出法残差证明“统计造假”：残差主要来自库存估值、进口时点和季度调整，不能单独承担因果解释。；拿两个国家的名义美元 GDP 比福利：价格水平、非市场生产和收入分配都没有进入这个数字。满足多数条件才可外推，否则降级为情景分析。</desc>
    <text x="230" y="40" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">先过边界，再谈结论</text>
    <rect x="24" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">条件大多成立</text>
    <foreignObject x="34" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">可以外推，但记录版本</div></foreignObject>
    <rect x="238" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">缺一项关键条件</text>
    <foreignObject x="248" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">降级为情景分析</div></foreignObject>
    <rect x="24" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">口径不一致</text>
    <foreignObject x="34" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">先重算，不比较</div></foreignObject>
    <rect x="238" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">机制方向相反</text>
    <foreignObject x="248" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">结论不可用</div></foreignObject>
  </svg>
  <figcaption>图 3： 结论可用性矩阵。 矩阵是判断工具，不是概率估计；任一格落入右侧或下侧，都应先回到数据核对。</figcaption>
</figure>


### 知识点逐项互查（ECO-M07）

本模块登记了 6 个知识点：GDP、收入与支出、价格指数、名义实际、就业、部门账户。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- GDP（关联主文：ECO-011、ECO-012）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 收入与支出（关联主文：ECO-011、ECO-012）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 价格指数（关联主文：ECO-011、ECO-012）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 名义实际（关联主文：ECO-011、ECO-012）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 就业（关联主文：ECO-011、ECO-012）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 部门账户（关联主文：ECO-011、ECO-012）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：GDP 修订与季度噪声：初值、终值与修订偏差（ECO-063）、宏观核算：“GDP”与“收入与支出”的进阶专题（ECO-079）、GDP 核算与数字经济：生产边界、免费服务与质量调整（ECO-085）。
- 先修：本文无必需先修。
- 相关：名义值与实际值（ECO-012）、存量与流量（RES-002）。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">GDP 与国民经济核算：机制链</title>
    <desc id="fig-batch-chain-desc">GDP 与国民经济核算 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">GDP 与国民经济核算：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">GDP 是一定时期内一</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">国境内生产的最终产品…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP 是一定时期内</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一国境内生产的最终</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产品和服务的市场价</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值；生产、收入和支</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">出三种核算方法理论…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：国内生产总值（g</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ross domestic…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：国内生产总值</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">（gross domestic</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">product，GDP）是一</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">国或地区在一定时期</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">内生产的全部最终产…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设某经济体 C =</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">600 亿元、I = 150…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设某经济体 C =</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">600 亿元、I =</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">150 亿元、G =</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">200 亿元、X =</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">120 亿元、M =…</text>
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
  <figcaption>图 4： GDP 与国民经济核算的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">GDP 与国民经济核算：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">GDP 与国民经济核算：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">只计最终产品。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP 是财富。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 5： GDP 与国民经济核算的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">GDP 与国民经济核算：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">GDP 与国民经济核算：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP 是一定时期内一国境</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">内生产的最终产品和服务的…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">只计最终产品。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP 是财富。</text>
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
  <figcaption>图 6： GDP 与国民经济核算的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-011-gdp-7-zh-t wbf-eco-011-gdp-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-011-gdp-7-zh-t">世界银行 GDP（现价美元）：五国经济总量（1990—2024）</title>
<desc id="wbf-eco-011-gdp-7-zh-d">世界银行现价美元 GDP 年度序列，按万亿美元换算；1990—2024 年五国完整观测，共 35 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.8 53.2,214.7 64.4,214.4 75.5,214.3 86.7,213.7 97.9,212.8 109.1,212.0 120.2,211.5 131.4,211.1 142.6,210.8 153.8,210.1 164.9,209.4 176.1,208.6 187.3,207.6 198.5,205.9 209.6,204.1 220.8,201.5 232.0,197.1 243.2,191.3 254.4,188.4 265.5,182.9 276.7,174.9 287.9,169.4 299.1,163.5 310.2,158.5 321.4,155.1 332.6,154.2 343.8,148.3 354.9,139.5 366.1,137.2 377.3,134.8 388.5,117.3 399.6,116.7 410.8,117.0 422.0,114.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,184.2 53.2,183.1 64.4,181.2 75.5,179.3 86.7,177.0 97.9,175.0 109.1,172.7 120.2,169.9 131.4,167.3 142.6,164.2 153.8,160.8 164.9,159.0 176.1,157.1 187.3,154.2 198.5,150.0 209.6,145.5 220.8,141.3 232.0,137.7 243.2,136.1 254.4,137.7 265.5,134.6 276.7,131.5 287.9,128.0 299.1,124.5 310.2,120.6 321.4,116.8 332.6,114.0 343.8,109.6 354.9,103.9 366.1,99.1 377.3,100.0 388.5,87.1 399.6,74.4 410.8,64.8 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,199.0 53.2,196.4 64.4,194.6 75.5,191.5 86.7,188.9 97.9,186.0 109.1,189.3 120.2,191.8 131.4,194.1 142.6,191.2 153.8,189.2 164.9,192.5 176.1,193.6 187.3,191.8 198.5,189.8 209.6,190.1 220.8,191.4 232.0,191.5 243.2,188.6 254.4,187.6 265.5,185.0 276.7,182.5 287.9,182.2 299.1,188.0 310.2,189.5 321.4,192.0 332.6,188.9 343.8,189.3 354.9,188.6 366.1,188.1 377.3,188.4 388.5,188.2 399.6,192.5 410.8,192.8 422.0,193.9"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,207.1 53.2,206.5 64.4,205.1 75.5,205.4 86.7,204.7 97.9,202.6 109.1,203.1 120.2,204.7 131.4,204.5 142.6,204.7 153.8,206.0 164.9,206.0 176.1,205.3 187.3,202.9 198.5,201.2 209.6,201.0 220.8,200.1 232.0,197.7 243.2,196.0 254.4,197.8 265.5,197.8 276.7,195.9 287.9,197.1 299.1,196.0 310.2,195.1 321.4,198.0 332.6,197.4 343.8,196.1 354.9,194.5 366.1,195.0 377.3,195.1 388.5,192.8 399.6,193.7 410.8,191.6 422.0,190.8"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.0 53.2,215.3 64.4,215.2 75.5,215.3 86.7,215.0 97.9,214.8 109.1,214.6 120.2,214.5 131.4,214.5 142.6,214.3 153.8,214.2 164.9,214.1 176.1,214.0 187.3,213.5 198.5,212.9 209.6,212.3 220.8,211.6 232.0,210.1 243.2,210.2 254.4,209.5 265.5,207.6 276.7,206.8 287.9,206.8 299.1,206.6 310.2,205.6 321.4,205.3 332.6,204.2 343.8,202.3 354.9,202.0 366.1,201.3 377.3,202.2 388.5,199.5 399.6,199.0 410.8,197.6 422.0,196.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">31.6 万亿美元</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.1 万亿美元</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 7：世界银行 GDP（现价美元）：五国经济总量（1990—2024）。单位：万亿美元；样本：1990—2024 年5国完整年度序列，共 35 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（NY.GDP.MKTP.CD），见来源[3]；可复算数据表：docs/data-verification/wb-eco-011-gdp.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-011-gdp-ppp-8-zh-t wbf-eco-011-gdp-ppp-8-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-011-gdp-ppp-8-zh-t">GDP（购买力平价，现价国际元）：五国（1990—2025）</title>
<desc id="wbf-eco-011-gdp-ppp-8-zh-d">世界银行按购买力平价计算的 GDP（现价国际元），按万亿国际元换算；1990—2025 年五国完整年度数据，共 36 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.9 52.9,214.3 63.7,213.5 74.6,212.5 85.4,211.4 96.3,210.4 107.1,209.3 118.0,208.2 128.9,207.2 139.7,206.0 150.6,204.6 161.4,203.0 172.3,201.2 183.1,199.0 194.0,196.3 204.9,192.9 215.7,188.6 226.6,183.3 237.4,179.1 248.3,175.0 259.1,169.7 270.0,163.9 280.9,158.4 291.7,153.6 302.6,149.3 313.4,146.1 324.3,141.9 335.1,136.6 346.0,129.2 356.9,121.7 367.7,117.7 378.6,103.3 389.4,91.1 400.3,79.2 411.1,68.6 422.0,56.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,195.8 52.9,195.1 63.7,193.6 74.6,192.3 85.4,190.6 96.3,189.2 107.1,187.5 118.0,185.5 128.9,183.6 139.7,181.4 150.6,178.9 161.4,177.6 172.3,176.2 183.1,174.2 194.0,171.2 204.9,167.9 215.7,164.9 226.6,162.3 237.4,161.1 248.3,162.3 259.1,160.0 270.0,157.8 280.9,155.3 291.7,152.8 302.6,149.9 313.4,147.2 324.3,145.2 335.1,142.0 346.0,137.9 356.9,134.4 367.7,135.1 378.6,125.8 389.4,116.6 400.3,109.7 411.1,103.8 422.0,98.0"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,209.4 52.9,208.7 63.7,208.4 74.6,208.2 85.4,207.8 96.3,207.3 107.1,206.7 118.0,206.3 128.9,206.5 139.7,206.3 150.6,205.5 161.4,205.1 172.3,204.7 183.1,204.4 194.0,203.6 204.9,203.0 215.7,202.2 226.6,201.5 237.4,201.3 248.3,202.2 259.1,201.3 270.0,200.9 280.9,200.2 291.7,199.3 302.6,199.1 313.4,198.4 324.3,198.6 335.1,198.1 346.0,197.8 356.9,197.5 367.7,197.6 378.6,196.5 389.4,195.0 400.3,193.4 411.1,192.9 422.0,192.4"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,213.2 52.9,212.7 63.7,212.4 74.6,212.3 85.4,212.0 96.3,211.7 107.1,211.5 118.0,211.4 128.9,211.1 139.7,210.7 150.6,210.4 161.4,210.0 172.3,209.7 183.1,209.5 194.0,209.0 204.9,208.8 215.7,208.0 226.6,207.4 237.4,206.9 248.3,207.2 259.1,206.5 270.0,205.6 280.9,205.3 291.7,204.7 302.6,204.0 313.4,203.6 324.3,202.5 335.1,201.6 346.0,200.8 356.9,199.8 367.7,199.9 378.6,198.6 389.4,196.4 400.3,195.4 411.1,194.7 422.0,194.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 52.9,215.1 63.7,214.8 74.6,214.5 85.4,214.0 96.3,213.5 107.1,213.0 118.0,212.6 128.9,212.1 139.7,211.3 150.6,210.9 161.4,210.2 172.3,209.8 183.1,208.8 194.0,207.7 204.9,206.3 215.7,204.9 226.6,203.3 237.4,202.5 248.3,201.1 259.1,199.3 270.0,197.8 280.9,195.7 291.7,194.4 302.6,193.2 313.4,191.7 324.3,189.5 335.1,187.3 346.0,184.0 356.9,181.3 367.7,181.9 378.6,175.7 389.4,169.0 400.3,163.3 411.1,157.8 422.0,151.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">44.5 万亿国际元</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.2 万亿国际元</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 8：GDP（购买力平价，现价国际元）：五国（1990—2025）。单位：万亿国际元；样本：1990—2025 年5国完整年度序列，共 36 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（NY.GDP.MKTP.PP.CD），见来源[12]；可复算数据表：docs/data-verification/wb-eco-011-gdp-ppp.csv。</figcaption>
</figure>

## 练习

1. **概念辨别：** 下列哪项计入 GDP？A. 购买二手车；B. 券商佣金；C. 政府转移支付；D. 自产自用、不进市场的家庭生产。
2. **计算：** 若 C = 800、I = 200、G = 250、X = 150、M = 200（亿元），GDP、净出口和居民消费占比各是多少？
3. **适用条件：** 为什么 GDP 不能直接衡量社会福利？
4. **口径压力测试。** 把“国内生产总值”换成另一个来源的定义，列出两处差异，并判断结论是否仍成立。
5. **反事实推演。** 假如支出法反向变化，写出最先改变的中间量和最终结论。
6. 结合《GDP 与国民经济核算》：**数据核对。** 取文中一个数字，找到分母与基期；来源没给时，说明你怎样处理这个缺口。
7. 结合《GDP 与国民经济核算》：**写作练习。** 用三句话向非专业读者解释结论，必须包含一个条件和一个反例。
8. **来源复核（高阶）。** 在《GDP 与国民经济核算》中，核心来源[1]《Principles of Economics 3e, 19.1 Measuring the Size of the Economy: Gross Domestic…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：相关：名义值与实际值（ECO-012）、存量与流量（RES-002）。请结合《GDP 与国民经济核算》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **要点自测。** 在《GDP 与国民经济核算》的「GDP」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《GDP 与国民经济核算》对「GDP」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** B。佣金是当期提供的服务；二手车本身（生产于上期）、转移支付（不对应当期生产）不计入。D 按本文采用的市场边界不计入：教材把不进市场的家庭生产列为不计入项[1]；若改用 SNA 的自产自用货物估算口径则结论不同，本站未取回该原文，因此本题以教材的市场边界为准（与"适用条件与边界"第 3 条同一口径，两处不再相互矛盾）。

**2.** `GDP = 800 + 200 + 250 + (150 - 200) = 1200` 亿元；净出口为 -50 亿元；居民消费占 `800 ÷ 1200 ≈ 66.7%`。

**3.** GDP 不含分配、自产自用、环境代价和闲暇，也不反映存量财富；人均和实际值只是补充，不能替代福利分析。

**8.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 19.1 Measuring the Size of the Economy: Gross Domestic Product》（https://openstax.org/books/principles-economics-3e/pages/19-1-measuring-the-size-of-the-economy-gross-domestic-product，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：相关：名义值与实际值（ECO-012）、存量与流量（RES-002）。结合本文的核心内容：国内生产总值（gross domestic product，GDP）是一国或地区在一定时期内生产的全部最终产品和服务的市场价值 [1]。 作答时还应写出边界或反例：只计最终产品。 中间投入不计，否则重复计算。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：定义：GDP是一定时期内一国境内生产的最终商品和服务市场价值，按生产地而不是所有者国籍统计。 机制：支出法把 GDP 拆成消费、投资、政府支出和净出口；生产法加总增加值，收入法加总要素收入，三者应相互一致。

**11.** 参考答案：边界：GDP不含家务、地下经济、环境损耗和分配；实际 GDP 还需剔价格影响，不能当作福利总量。 例子：例如一家外资工厂在本国生产并出口，其增加值计入本国 GDP，但利润汇出不影响 GDP 的属地口径。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-011-01"></div>

<div data-photo="PH-ECO-011-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | GDP 是一国在给定年份生产的全部最终产品和服务的价值；支出法为 C+I+G+(X−M)；中间品、二手货和转移支付不计入。同页的市场边界逐字为"The entire underground economy of services paid “under the table” and illegal sales should be counted, but is not, because it is impossible to track these sales."与"Also, production of some goods—such as home production as when you make your breakfast—is not counted because these goods are not sold in the marketplace."。 |
| [2] U.S. Bureau of Economic Analysis | BEA 把 GDP 描述为衡量美国经济活动的综合指标，衡量在美国生产的最终产品和服务价值。同页逐字声明"Released estimates are subject to revision"性质的说明："Previously published estimates contain historical data and have since been revised."，并列有 Information on Updates 与 Previously Published Estimates 两个入口。 |
| [3] World Bank | GDP 可定义为一定核算期内一个经济领土生产活动产生的总收入，按当期价格以现价美元表示。同一页的指标切换把按市场汇率折算的"GDP (current US$)"与按购买力平价折算的"GDP, PPP (constant 2021 international $)"列为两个不同序列，说明跨国比较必须声明用的是哪一套折算口径。该页正文由脚本渲染，未取得 PPP 的定义句，故本篇不断言 PPP 的换算方法。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve Bank of St. Louis (FRED) | 用作“国内生产总值”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [6] The Concise Encyclopedia of Economics, Liberty Fund (Econlib) | 用作“国内生产总值”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [7] World Bank | 世界银行公开指标“Gross national expenditure (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Gross national expenditure deflator (base year varies by country)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Gross national expenditure (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Gross national expenditure (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Gross domestic savings (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国按购买力平价计算的 GDP 规模（现价国际元）；PPP 口径不等于市场汇率口径，也不直接衡量福利。 |

## 来源

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "19.1 Measuring the Size of the Economy: Gross Domestic Product." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/19-1-measuring-the-size-of-the-economy-gross-domestic-product>（访问日期：2026-10-30）
2. U.S. Bureau of Economic Analysis. "Gross Domestic Product." <https://www.bea.gov/data/gdp/gross-domestic-product>（访问日期：2026-10-30）
3. World Bank. "GDP (current US$)." <https://data.worldbank.org/indicator/NY.GDP.MKTP.CD>（访问日期：2026-10-30）
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *Real Potential Gross Domestic Product (GDPPOT), series notes*. Federal Reserve Bank of St. Louis (FRED). <https://fred.stlouisfed.org/series/GDPPOT>（访问日期：2026-11-25）
6. David R. Henderson. *Opportunity Cost*. The Concise Encyclopedia of Economics, Liberty Fund (Econlib). <https://www.econlib.org/library/Enc/OpportunityCost.html>（访问日期：2026-11-25）
7. World Bank. *Gross national expenditure (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.DAB.TOTL.ZS>（访问日期：2026-12-19）
8. World Bank. *Gross national expenditure deflator (base year varies by country) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.DAB.DEFL.ZS>（访问日期：2026-12-19）
9. World Bank. *Gross national expenditure (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.DAB.TOTL.CD>（访问日期：2026-12-19）
10. World Bank. *Gross national expenditure (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.DAB.TOTL.CN>（访问日期：2026-12-19）
11. World Bank. *Gross domestic savings (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDS.TOTL.ZS>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator NY.GDP.MKTP.PP.CD: GDP, PPP (current international $)*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.MKTP.PP.CD>（访问日期：2026-12-21）
