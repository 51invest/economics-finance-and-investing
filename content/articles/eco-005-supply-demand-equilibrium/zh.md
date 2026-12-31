---
lang: zh-CN
title: 供给需求与均衡
slug: supply-demand-equilibrium
summary: 需求与供给曲线描述价格和数量的关系，均衡是两者交点；沿曲线移动和曲线移动是不同问题。
---


## 定义

需求曲线表示在其他条件不变时，消费者在不同价格下愿意并能够购买的数量；供给曲线表示生产者在不同价格下愿意并能够出售的数量。两条曲线相交处是市场均衡：在这个价格下，需求量等于供给量。OpenStax 的《经济学原理》把均衡概括为需求与供给的交点，并强调“沿曲线移动”和“曲线移动”不是同一件事[1]。

## 直觉

价格太高时，卖方愿意生产更多，但买方只愿意购买较少，出现过剩；价格太低时，买方想买更多，但卖方不愿意提供那么多，出现短缺。竞争市场中，价格会向清理市场的方向调整，直到供需数量相等。

## 正式表达

用一个线性教学模型表示：

<div class="formula" role="math" aria-label="需求量等于一百减二倍价格">Q_d = 100 - 2P</div>
<div class="formula" role="math" aria-label="供给量等于二十加二倍价格">Q_s = 20 + 2P</div>

均衡时 `Q_d = Q_s`：

<div class="formula" role="math" aria-label="一百减二倍价格等于二十加二倍价格">100 - 2P = 20 + 2P → P = 20，Q = 60</div>

| 价格 P | 需求量 Q_d | 供给量 Q_s | 状态 |
| ---: | ---: | ---: | --- |
| 10 | 80 | 40 | 短缺 40 |
| 20 | 60 | 60 | 均衡 |
| 30 | 40 | 80 | 过剩 40 |

<figure>
  <svg role="img" aria-labelledby="fig-sd-title fig-sd-desc" viewBox="0 0 440 260" width="100%">
    <title id="fig-sd-title">需求曲线、供给曲线与市场均衡</title>
    <desc id="fig-sd-desc">横轴为数量，纵轴为价格。需求曲线向右下倾斜，供给曲线向右上倾斜，两者在价格二十、数量六十处相交。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="70" y1="210" x2="400" y2="210"></line>
      <line x1="70" y1="40" x2="70" y2="210"></line>
      <line x1="70" y1="125" x2="230" y2="125" stroke-dasharray="3 4"></line>
      <line x1="230" y1="125" x2="230" y2="210" stroke-dasharray="3 4"></line>
    </g>
    <line x1="123" y1="40" x2="337" y2="210" stroke="var(--accent)" stroke-width="2.5"></line>
    <line x1="123" y1="210" x2="337" y2="40" stroke="var(--gold)" stroke-width="2.5"></line>
    <circle cx="230" cy="125" r="4" fill="var(--text)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="100" y="112">均衡 (60, 20)</text>
      <text x="340" y="222">数量</text>
      <text x="38" y="45">价格</text>
      <text x="55" y="130">20</text>
      <text x="220" y="225">60</text>
      <text x="315" y="190" fill="var(--accent)">需求</text>
      <text x="315" y="75" fill="var(--gold)">供给</text>
    </g>
  </svg>
  <figcaption>图 1：线性供需模型中的均衡。图是教学模型，不是对任何真实市场的拟合。</figcaption>
</figure>

## 沿曲线移动与曲线移动

价格变化导致“沿曲线移动”：价格下降，需求量增加；价格上升，需求量减少。收入、偏好、替代品价格、预期或买方数量变化，导致需求曲线整体移动。投入成本、技术、税率、预期或卖方数量变化，导致供给曲线整体移动。

移动方向不能只凭“价格变了”判断。例如，观察到成交价上升，可能是需求曲线右移（价升量增），也可能是供给曲线左移（价升量减）：两者给出相同的价格信号、相反的数量反应，所以只看价格无法确定原因，必须同时看成交量和其他信息。反过来，在只移动一条曲线的比较静态中，价与量同时上升只与需求右移相容；供给右移会带来价跌量升，不能解释价量同升。

## 四步分析

OpenStax 给出的四步法可以直接用于比较静态[2]：

1. 画出初始供需模型和均衡。
2. 判断哪条曲线受影响：需求、供给或两者。
3. 判断移动方向：右移还是左移。
4. 比较新旧均衡的价格和数量，并说明变化方向。

例：需求变为 `Q_d = 120 - 2P`，供给仍为 `Q_s = 20 + 2P`。解得 `120 - 2P = 20 + 2P → P = 25，Q = 70`。需求右移使均衡价格和数量都上升。若供给右移为 `Q_s = 40 + 2P`，则 `100 - 2P = 40 + 2P → P = 15，Q = 70`，均衡价格下降、数量上升。

## 适用条件与边界

供需模型通常假设：市场参与者众多、产品同质、信息可得、没有价格管制或显著市场势力，并且其他条件不变。现实市场可能存在品牌差异、垄断、外部性、公共品、搜索摩擦、预期变化和价格黏性；这些情况下，简单的交点分析不足以解释结果。

均衡也不等于“公平”或“社会最优”。模型只说明在该设定下价格和数量如何一致，不评价分配、外部成本或市场力量。比较静态是“如果其他条件不变，曲线移动会怎样”的推演，不是对现实时点和幅度的预测。

## 常见误解

**价格上升一定是需求增加。** 不一定。供给减少也会提高价格；沿需求曲线移动只说明价格与需求量的关系，不说明曲线移动的原因。

**均衡价格永远会被实现。** 价格管制、菜单成本、库存和预期可能使市场暂时偏离均衡；模型是一个基准，不是现实记录。

**供需模型能回答所有经济问题。** 它适合分析竞争市场的价格数量关系；涉及外部性、公共品、市场势力和宏观总量时，需要其他模型。

<!-- kp-supplement:start -->
## 知识点精读

### 偏好

**定义**：偏好是消费者在给定信息和约束下对不同商品组合的相对排序，描述意愿而不是已经成交的需求。

**机制**：偏好通过边际替代率进入预算约束：多要一单位某商品，愿意放弃多少另一商品；排序变化会移动需求曲线。

**例子**：例如两种咖啡口味评分相近，预算不变时消费者会选价格较低的一杯，但若信息改变，排序也可能改变。

**边界**：偏好受习惯、信息和收入影响；显示偏好只能从选择反推，选择还可能被预算、供给或默认选项限制。

### 效用

**定义**：效用是消费者从商品组合中得到的主观满足程度，是可比较的排序指标，不是货币收入或客观产出。

**机制**：在约束下最大化效用，使各商品最后一单位带来的边际效用与价格之比相等；这给出个人需求曲线。

**例子**：例如口渴时第一杯水的边际效用很高，第五杯较低；因此同样的水在不同数量下估值不同。

**边界**：效用不可跨人直接比较，基数效用与序数效用只是建模口径；真实选择还受认知限制和情绪影响。

### 预算

**定义**：预算约束是给定收入和价格下可购买组合的边界，表示为收入等于各商品支出之和。

**机制**：价格或收入变化旋转或平移预算线，改变可行集；替代效应沿原无差异曲线移动，收入效应把消费者移到新的无差异曲线。

**例子**：例如收入 100 元、苹果 5 元、面包 10 元时，全部买面包只能买 10 个；苹果降价后预算线向外旋转。

**边界**：预算约束假设当期支出不超过当期收入，未计借贷、转移支付和流动性约束；现实家庭还会跨期调配。

### 需求

**定义**：需求是消费者在每一价格下愿意并且能够购买的数量，是偏好、收入、相关价格和预期的综合结果。

**机制**：价格下降通过替代效应增加需求量，通过收入效应改变实际购买力；正常品的需求曲线通常向右下倾斜。

**例子**：例如公交票价从 3 元降到 2 元，部分驾车者改乘公交，需求量上升；票价上升则相反。

**边界**：需求不是单纯欲望；吉芬品、炫耀品、配给和流动性约束可能使价格与需求量同向变化，必须说明商品类型和制度。

### 收入替代效应

**定义**：收入效应是价格变化改变实际购买力引起的数量调整，替代效应是相对价格变化引起的商品间替换。

**机制**：斯卢茨基分解把总需求变化拆成替代效应和收入效应；正常品两者同向，劣等品的收入效应可反向抵消替代效应。

**例子**：例如工资上涨后闲暇变贵，替代效应让人多工作；但收入提高又可能让人少工作，最终工时取决于两者大小。

**边界**：分解依赖补偿性收入变化的口径；希克斯与斯卢茨基补偿不同，且劳动供给、信贷约束和习惯形成会使简单二分失效。

### 弹性

**定义**：弹性是数量对价格、收入或相关商品价格变化的百分比响应，等于百分比变化之比，不带单位。

**机制**：需求价格弹性绝对值大于 1 为富有弹性，小于 1 为缺乏弹性；它决定降价对总收益的方向。

**例子**：例如食盐涨价 10% 而购买量只降 1%，需求缺乏弹性，总支出反而上升；旅游套餐则可能富有弹性。

**边界**：弹性随价格区间、时间尺度和替代品变化；点弹性与弧弹性口径不同，短期与长期弹性也常不同。

### 跨期选择

**定义**：跨期选择是在不同时点之间分配消费和储蓄，核心是比较现在消费与未来消费的边际替代率。

**机制**：利率把未来消费折算到今天；费雪方程把名义利率拆成实际利率和预期通胀，流动性约束会使当期消费偏离平滑路径。

**例子**：例如年利率 5% 时，今天少消费 100 元可在一年后多消费约 105 元；若借款利率更高，提前消费更贵。

**边界**：跨期模型假设可借贷、可预测寿命和稳定偏好；借贷约束、不确定性、遗赠动机和自控问题会让实际储蓄偏离模型。
### 数据与制度核对：需求

把“需求”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“供给”时尤其要写明基期和折算方法。

第三是制度边界。市场均衡在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：需求

学习“需求”最容易停在定义。真正要练的是把它和“供给”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“市场均衡”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，需求的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，供给的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“需求”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“供给”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->


### 知识点逐项互查（ECO-M02）

本模块登记了 7 个知识点：偏好、效用、预算、需求、收入替代效应、弹性、跨期选择。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 偏好（关联主文：ECO-005、ECO-006、ECO-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 效用（关联主文：ECO-005、ECO-006、ECO-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 预算（关联主文：ECO-005、ECO-006、ECO-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 需求（关联主文：ECO-005、ECO-006、ECO-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 收入替代效应（关联主文：ECO-005、ECO-006、ECO-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 弹性（关联主文：ECO-005、ECO-006、ECO-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 跨期选择（关联主文：ECO-005、ECO-006、ECO-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：消费者与家庭：“偏好”与“效用”的案例研判（ECO-075）。
- 相关与推荐阅读（本文未设必需先修）：经济学研究什么（ECO-001）、稀缺与选择（ECO-002）、机会成本与沉没成本（ECO-003）、边际与激励（ECO-004）。
- 后续应用：弹性、消费者与生产者剩余、价格管制、税收归宿和国际贸易。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">供给需求与均衡：机制链</title>
    <desc id="fig-batch-chain-desc">供给需求与均衡 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">供给需求与均衡：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">需求与供给曲线描述价</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">格和数量的关系，均衡…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">需求与供给曲线描述</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格和数量的关系，</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">均衡是两者交点；沿</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">曲线移动和曲线移动</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是不同问题。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：需求曲线表示在</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">其他前提不变时，消费…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：需求曲线表示</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">在其他前提不变时，</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">消费者在不同价格下</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">愿意并能够购买的数</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">量；供给曲线表示生…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">需求曲线表示在其他前</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">提不变时，消费者在不…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">需求曲线表示在其他</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">前提不变时，消费者</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">在不同价格下愿意并</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">能够购买的数量；供</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">给曲线表示生产者在…</text>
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
  <figcaption>图 2：供给需求与均衡的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">供给需求与均衡：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">供给需求与均衡：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">供需模型通常假设：市场参与者众多</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、产品同质、信息可得、没有价格管</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">制或显著市场势力，并且其他条件不</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">变。现实市场可能存在品牌差异、垄…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格上升一定是需求增加。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：供给需求与均衡的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">供给需求与均衡：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">供给需求与均衡：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">需求与供给曲线描述价格和</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数量的关系，均衡是两者交…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">供需模型通常假设：市场参</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与者众多、产品同质、信息…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格上升一定是需求增加。</text>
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
  <figcaption>图 4：供给需求与均衡的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="eco-005-zh-key-num-5-title eco-005-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="eco-005-zh-key-num-5-title">《供给需求与均衡》关键数字核对算例</title>
    <desc id="eco-005-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：100、20、60。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《供给需求与均衡》关键数字核对算例</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">从正文与图注抽取的共享数值 · 单位见卡片</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值一</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">100</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">100</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值二</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">20</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">20</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值三</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">60</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">60</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">复算提示：先确认单位、分母与基期，再按正文算例重算。</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">来源：本文正文与图注；假设：按文中口径；教学算例，非官方统计。</text>
  </svg>
  <figcaption>图 5：《供给需求与均衡》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

## 练习

1. **计算。** 若 `Q_d = 100 - 2P`、`Q_s = 20 + 2P`，求均衡价格和数量；若价格被定为 30，出现短缺还是过剩？数量是多少？
2. **移动判断。** 消费者收入上升使正常品需求曲线右移，供给不变。均衡价格和数量如何变化？
3. **边界。** 为什么不能用“成交价上涨”直接证明需求曲线右移？请给出一个替代解释。
4. 用 100 字说明《供给需求与均衡》里的核心指标，必须写出分母和单位。
5. 把“需求”与“供给”各写成一个可观察变量，并指出二者的时间差。
6. 给“市场均衡”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《供给需求与均衡》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《供给需求与均衡》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《供给需求与均衡》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“需求”。
11. **概念迁移。** 把《供给需求与均衡》中“需求”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
12. **来源复核（高阶）。** 在《供给需求与均衡》中，核心来源[1]《Principles of Economics 3e, 3.1 Demand, Supply, and Equilibrium in Markets for Good…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：后续应用：弹性、消费者与生产者剩余、价格管制、税收归宿和国际贸易。请结合《供给需求与均衡》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 均衡为 `100 - 2P = 20 + 2P`，所以 `P = 20`、`Q = 60`。价格 30 时，需求量为 40、供给量为 80，出现 40 单位过剩。

**2.** 需求右移通常使均衡价格和数量都上升；具体幅度取决于曲线斜率。

**3.** 供给左移也会提高价格；此外，数据口径、品质变化或市场摩擦也可能影响观察价格。需要更多信息区分曲线移动。

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 3.1 Demand, Supply, and Equilibrium in Markets for Goods and Services》（https://openstax.org/books/principles-economics-3e/pages/3-1-demand-supply-and-equilibrium-in-markets-for-goods-and-services，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：后续应用：弹性、消费者与生产者剩余、价格管制、税收归宿和国际贸易。结合本文的核心内容：需求曲线表示在其他条件不变时，消费者在不同价格下愿意并能够购买的数量；供给曲线表示生产者在不同价格下愿意并能够出售的数量。 作答时还应写出边界或反例：供需模型通常假设：市场参与者众多、产品同质、信息可得、没有价格管制或显著市场势力，并且其他条件不变。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[3][4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-005-01"></div>

<div data-photo="PH-ECO-005-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 需求与供给曲线表示价格与数量的关系，均衡是两条曲线的交点；沿曲线移动与曲线移动不同。 |
| [2] OpenStax | 用四步法分析曲线移动后的新均衡：画初始模型、判断受影响曲线、确定移动方向、比较新旧均衡。 |
| [3] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [4] OECD | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Market capitalization of listed domestic companies (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Market capitalization of listed domestic companies (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“B-READY: Market Competition: Overall Score”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“B-READY: Market Competition Pillar 1: Quality of Regulations that Promote Market Competition”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Self-Employed-Top 60 Percent (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “3.1 Demand, Supply, and Equilibrium in Markets for Goods and Services.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/3-1-demand-supply-and-equilibrium-in-markets-for-goods-and-services>（访问日期：2026-10-30）
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “3.3 Changes in Equilibrium Price and Quantity: The Four-Step Process.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/3-3-changes-in-equilibrium-price-and-quantity-the-four-step-process>（访问日期：2026-10-30）
3. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
4. OECD. *GDP and spending*. OECD. <https://www.oecd.org/en/topics/sub-issues/gdp-and-spending.html>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Market capitalization of listed domestic companies (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/CM.MKT.LCAP.CD>（访问日期：2026-12-19）
8. World Bank. *Market capitalization of listed domestic companies (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/CM.MKT.LCAP.GD.ZS>（访问日期：2026-12-19）
9. World Bank. *B-READY: Market Competition: Overall Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.MC.OS>（访问日期：2026-12-19）
10. World Bank. *B-READY: Market Competition Pillar 1: Quality of Regulations that Promote Market Competition — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.MC.P1>（访问日期：2026-12-19）
11. World Bank. *Self-Employed-Top 60 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.SelfEmp.T60>（访问日期：2026-12-19）
