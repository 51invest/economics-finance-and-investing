---
lang: zh-CN
title: 经济学研究什么
slug: what-economics-studies
summary: 经济学研究人在稀缺条件下如何选择，以及这些选择如何在个人、市场与整体经济层面相互作用。
---


## 定义

**经济学**（economics）研究人在面对稀缺时如何决策。OpenStax《Principles of Economics 3e》把经济学定义为研究人类在稀缺面前如何决策的学科，并把**稀缺**（scarcity）定义为人们对商品、服务和资源的需求超过可得到的数量[1]。

定义有三个要点：想要的比可得到的多；因此必须选择；选择会带来后果，其中既有想要的，也有没预料到的。研究对象也不只是钱：时间、注意力、土地、劳动、机器和规则同样有限。

## 直觉

一个学生周五晚上只有三小时，复习、打工、休息只能取舍；一个城市只有一块地，建医院还是建停车场；一个政府只有有限的税收，增加教育支出就要减少别处。

这类情形的共同结构是：手段有限，目标不止一个。经济学把问题写成“约束下的选择”，并追问两件事：人们实际怎样选，以及改变规则或价格后结果会怎样。

## 正式表达

经济学通常在两个层次提问。**微观经济学**（microeconomics）关注消费者、工人、企业等单个主体的行动及其在市场中的相互作用；**宏观经济学**（macroeconomics）把经济当作整体，关注总产出、就业和价格水平[2]。

分析依靠**模型**（model）：模型保留与问题相关的机制，省略其余细节，并明确写出假设。因此读到一个结论时，要同时问：它在什么假设下成立？关键假设不成立时，结论会怎样变？

衡量整体经济要用有明确定义的官方口径。世界银行把**国内生产总值**（gross domestic product，GDP）定义为一个经济领土在一定核算期内生产货物和服务所得的总收入[3]。 口径明确，边界也明确：换一个定义，数字与结论都可能不同。

## 适用条件

1. **解释的是约束下的选择，不是全部行为。** 资源充裕、习惯固定或目标与权衡无关时，标准模型的解释力有限。
2. **模型是简化，不是现实。** 假设不真实本身不构成否定；关键是假设是否影响所回答的问题，以及是否漏掉了关键机制。
3. **相关不等于因果。** 两个变量同时变化，可能来自第三个因素或反向影响；政策判断需要识别方法。
4. **描述与评价要分开。** “提高停车费会让占用率下降”可以由数据检验；“应该提高停车费”还包含对收入、拥堵和负担分配的判断（英文常称 positive statement 与 normative statement）。数据能约束后一问题的后果，但不能单独决定它。

## 例子与计算

假设某城市有 2,000 个路边停车位，高峰小时通常占用 1,600 个，收费每小时 5 元（人民币）。市政府考虑把收费提到 8 元，并假设高峰占用下降 10%。这个 10% 是教学假设，不是估计结果。

| 项目 | 现状 | 假设方案 |
| --- | ---: | ---: |
| 高峰占用车位（个） | 1,600 | 1,440 |
| 每小时收费（元） | 5 | 8 |
| 每小时收入（元） | 8,000 | 11,520 |

占用变为 1,600 × 0.9 = 1,440 个；收入从 1,600 × 5 = 8,000 元变为 1,440 × 8 = 11,520 元，增加 3,520 元（44%）。接着是两个不同的问题：提价后占用、收入和周边拥堵会怎样，需要估计驾驶者对价格的敏感度；是否应该提价，则取决于如何权衡收入、拥堵和低收入驾驶者的负担。本节用表格而不用图形，因为只有两个方案可比。

<figure>
  <svg role="img" aria-labelledby="fig-park-title fig-park-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-park-title">两种停车收费方案下的每小时收入</title>
    <desc id="fig-park-desc">两根零基线柱，每元 0.01 像素。现状：每小时收费五元、高峰占用车位一千六百个，每小时收入八千元，柱高八十像素。假设方案：收费八元、占用降至一千四百四十个，每小时收入一万一千五百二十元，柱高一百一十五点二像素。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="120" y="100" width="80" height="80" fill="var(--accent)" opacity="0.6"></rect>
    <rect x="250" y="64.8" width="80" height="115.2" fill="var(--gold)" opacity="0.85"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">每小时收入（元，零基线，每 1 元 = 0.01 像素）</text>
      <text x="136" y="96">8,000</text>
      <text x="266" y="60">11,520</text>
      <text x="112" y="200">现状：5 元 × 1,600 位</text>
      <text x="242" y="200">方案：8 元 × 1,440 位</text>
      <text x="60" y="36">涨价 60% 但占用下降 10%，收入反而增加 3,520 元</text>
    </g>
  </svg>
  <figcaption>图 1：价格变化通过数量反应改变结果——现状 5 元 × 1,600 位 = 8,000 元/小时，方案 8 元 × 1,440 位 = 11,520 元/小时（零基线，每元 0.01 像素）。经济学研究的是这种&amp;quot;选择与激励&amp;quot;，而不是单看价格；车位数为教学假设。</figcaption>
</figure>

## 模型与证据

模型回答“如果这些机制成立，世界会怎样”；证据回答“这些机制在现实中是否成立、幅度多大”。两者不能互相代替：模型再自洽，也只是条件性推演；数据再多，若识别不清楚，也只是一组相关。

本站采用的证据读法是：直接观测或受控实验通常强于自然实验和准实验，准实验又强于没有识别策略的相关性；案例能提供机制线索，但不能单独估计总体幅度。读一个实证结论，至少要看四件事：度量口径、样本与时期、对照组或反事实、作者承认的局限。

以停车收费为例。模型预测提高收费会降低占用；要检验这个预测，需要收费变化前后的占用数据，还要排除同时发生的天气、地铁停运、周边商场活动。若只有“收费高的街区占用低”的横截面相关，不能直接说收费导致了下降。即使数据支持“收费降低占用”，也不自动回答“该不该提价”：后者要比较车主、居民、商户和公共交通使用者的得失，属于规范判断。

边界：模型可以被证据推翻的是关键假设和机制，不是它的数学推导；证据能改变对后果的判断，不能单独决定价值排序。两者都缺时，结论只能当作假设，不能当作事实。

## 常见误解

**经济学就是理财和投资。** 投资只是应用之一；经济学还研究劳动、教育、环境、规则和家庭决策。

**经济学只关心利润。** 价格与利润是重要约束和信号，但模型同样处理时间、健康、风险和制度。

**经济学能预测每个人的行为。** 它更多给出群体层面的条件性结论；个体选择还受偏好、信息和情境影响。

**有数字就是科学。** 数据的口径、质量与识别方法决定结论强度，一张相关图不能自动证明因果。

<!-- kp-supplement:start -->
## 知识点精读

### 稀缺

**定义**：稀缺是相对于无限欲望而言资源有限，迫使个人和社会在竞争用途之间做选择。

**机制**：稀缺通过价格、配给、排队和制度分配；机会成本是选择的代价，稀缺越强，取舍越明显。

**例子**：例如一块土地可用于住宅、农业或公园，选择一种用途就放弃其他收益。

**边界**：稀缺不是绝对贫穷；空气在某些情境不稀缺，时间和注意力也稀缺，丰裕资源若被垄断或污染仍可能成为经济稀缺。

### 机会成本

**定义**：机会成本是选择某一用途时放弃的最佳替代用途的价值，而非会计账面成本。

**机制**：机会成本包括显性和隐性成本，取决于可得替代和约束；决策应比较边际收益与机会成本。

**例子**：例如用自有店面开店，账面租金为零，但放弃的出租收入是机会成本。

**边界**：机会成本不是所有被放弃选项的总和；只算最佳替代，且替代集随信息、制度和时间变化，沉没成本不应计入。

### 沉没成本

**定义**：沉没成本是已经发生且无法收回的支出，不应影响未来决策。

**机制**：沉没成本与边际决策无关，但心理账户和损失厌恶会让人“沉没成本谬误”地继续投入。

**例子**：例如已投入大量研发但项目无前景，继续追加应看未来回报，而非已花金额。

**边界**：沉没成本不是无关紧要的历史；它影响现金流和问责，但不该成为继续错误项目的理由，合同义务和退出成本仍需单独计算。

### 激励

**定义**：激励是影响人们行为的奖励和惩罚，包括价格、工资、税收、补贴、合同和制度。

**机制**：激励通过改变边际收益和成本起作用；信息不对称、外部性和多任务会使激励产生意外后果。

**例子**：例如按产量计酬提高产出，但可能牺牲质量；拥堵收费减少高峰出行。

**边界**：激励不是万能杠杆；人们重视公平、身份和内在动机，强激励可能挤出道德行为，政策也会被规避和博弈。

### 边际

**定义**：边际是增加或减少一单位带来的变化，边际决策比较边际收益与边际成本。

**机制**：总效用、总成本和平均值不能直接决定最优；边际递减使需求曲线向下，边际成本决定供给。

**例子**：例如水资源总量很大，但干旱时增加一单位水的边际价值很高。

**边界**：边际不是平均值；平均成本下降时边际成本可能上升，离散和不可分投资使边际分析需调整，外部性也使私人边际与社会边际不同。

### 均衡

**定义**：均衡是系统中相互作用的变量没有内在变化趋势的状态，市场均衡常指供给与需求相等。

**机制**：价格调整使超额需求消失；均衡可为稳定、不稳定或多重，预期和制度影响收敛。

**例子**：例如房价上涨抑制需求、刺激供给，最终形成新的均衡价格。

**边界**：均衡不是现实永远静止；它可能是暂时、多重或被冲击打断，价格刚性、信息不完全和权力会使市场远离均衡。

### 实证与规范

**定义**：实证分析描述“是什么”和因果关系，规范分析讨论“应该是什么”和价值判断。

**机制**：实证依赖数据和可检验命题，规范涉及福利、公平和伦理；政策建议常混合两者，需明确价值前提。

**例子**：例如“最低工资提高会减少多少就业”是实证问题，“最低工资是否公平”是规范问题。

**边界**：实证不是价值中立；问题选择、测量和模型含假设，规范也不能只靠偏好，混淆两者会把政治判断伪装成科学结论。

### 模型与证据

**定义**：模型是对现实的简化表达，证据是检验或支持模型主张的数据、实验和历史材料。

**机制**：模型通过假设、机制和可检验含义组织思考；证据通过识别、样本和稳健性评估模型，二者迭代。

**例子**：例如供需模型预测价格上限造成短缺，可用市场数据检验，但需控制垄断和管制。

**边界**：模型不是现实；假设过强、遗漏变量和外部有效性会限制定论，证据也不是唯一真理，测量、发表偏差和利益冲突会影响结论。
### 数据与制度核对：经济学

把“经济学”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“微观经济学”时尤其要写明基期和折算方法。

第三是制度边界。宏观经济学在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：经济学

学习“经济学”最容易停在定义。真正要练的是把它和“微观经济学”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“宏观经济学”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，经济学的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，微观经济学的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“经济学”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“微观经济学”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->


### 知识点逐项互查（ECO-M01）

本模块登记了 8 个知识点：稀缺、机会成本、沉没成本、激励、边际、均衡、实证与规范、模型与证据。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 稀缺（关联主文：ECO-001、ECO-002、ECO-003、ECO-004）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 机会成本（关联主文：ECO-001、ECO-002、ECO-003、ECO-004）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 沉没成本（关联主文：ECO-001、ECO-002、ECO-003、ECO-004）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 激励（关联主文：ECO-001、ECO-002、ECO-003、ECO-004）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 边际（关联主文：ECO-001、ECO-002、ECO-003、ECO-004）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 均衡（关联主文：ECO-001、ECO-002、ECO-003、ECO-004）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 实证与规范（关联主文：ECO-001、ECO-002、ECO-003、ECO-004）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 模型与证据（关联主文：ECO-001、ECO-002、ECO-003、ECO-004）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 经济学分站：[返回经济学分站](../../)
- 继续读：稀缺与选择（ECO-002）、机会成本与沉没成本（ECO-003）、边际与激励（ECO-004）、供给需求与均衡（ECO-005）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">经济学研究什么：机制链</title>
    <desc id="fig-batch-chain-desc">经济学研究什么 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">经济学研究什么：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">经济学研究人在稀缺条</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">件下如何选择，以及这…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">经济学研究人在稀缺</text>
      <text x="22" y="142" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">前提下如何选择，以</text>
      <text x="22" y="160" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">及这些选择如何在个</text>
      <text x="22" y="178" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">人、市场与整体经济</text>
      <text x="22" y="196" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">层面相互作用。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：经济学（econom</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ics）研究人在面对稀…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：经济学（econo</text>
      <text x="131" y="142" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">mics）研究人在面对</text>
      <text x="131" y="160" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">稀缺时如何决策。O</text>
      <text x="131" y="178" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">penStax《Princip</text>
      <text x="131" y="196" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">les of Economics</text>
      <text x="131" y="214" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 3e》把经济学定义</text>
      <text x="131" y="232" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">为研究人类在稀</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设某城市有 2,000</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">个路边停车位，高峰小…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设某城市有 2,00</text>
      <text x="240" y="142" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">0 个路边停车位，高</text>
      <text x="240" y="160" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">峰小时通常占用</text>
      <text x="240" y="178" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1,600 个，收费每小</text>
      <text x="240" y="196" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">时 5 元（人民币）。</text>
      <text x="240" y="214" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">市政府考虑把收费提</text>
      <text x="240" y="232" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">到 8 元，并假设高</text>
      <text x="240" y="250" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">峰占用下降 10%…</text>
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
  <figcaption>图 2：经济学研究什么 的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">经济学研究什么：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">经济学研究什么：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="140" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">解释的是约束下的选择，不是全部行</text>
      <text x="24" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">为。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="140" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设某城市有 2,000</text>
      <text x="188" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个路边停车位，高峰小时通常占用</text>
      <text x="188" y="176" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1,600 个，收费每小时 5</text>
      <text x="188" y="194" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元（人民币）。市政府考虑把收费提</text>
      <text x="188" y="212" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">到 8 元，并假设高峰占用下降 10%…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：经济学研究什么 的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">经济学研究什么：对象、条件与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">经济学研究什么：一张表看对象、条件与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">经济学研究人在稀缺条件下</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">如何选择，以及这些选择如…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">条件</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">解释的是约束下的选择，不</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是全部行为。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">经济学就是理财和投资。</text>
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
  <figcaption>图 4：经济学研究什么 的对象、条件与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别：** 下列哪项属于宏观经济学问题？A. 一家企业是否涨价；B. 全国失业率为何上升；C. 一个家庭如何分配时间；D. 某行业的进入门槛。
2. **计算：** 沿用停车例子。若占用只下降 5%，收费仍为 8 元，每小时收入是多少？与现状相差多少？
3. **适用条件：** 为什么“假设不真实”本身不足以否定一个模型？
4. 用 100 字说明《经济学研究什么》里的核心指标，必须写出分母和单位。
5. 把“经济学”与“微观经济学”各写成一个可观察变量，并指出二者的时间差。
6. 给“宏观经济学”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《经济学研究什么》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《经济学研究什么》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《经济学研究什么》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《经济学研究什么》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. **反事实演算。** 从《经济学研究什么》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《经济学研究什么》中，核心来源[1]《Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：继续读：稀缺与选择（ECO-002）、机会成本与沉没成本（ECO-003）、边际与激励（ECO-004）、供给需求与均衡（ECO-005）。请结合《经济学研究什么》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** B。A、C、D 都针对单个主体或单个市场，属于微观经济学；B 关注整体就业。

**2.** 占用 1,600 × 0.95 = 1,520 个；收入 1,520 × 8 = 12,160 元，比现状 8,000 元多 4,160 元。这是假设情形下的算术，不是提价效果预测。

**3.** 模型只需在所回答的问题上保留关键机制。例如分析停车费对占用率的影响时，可以暂不处理天气；如果天气与出行高度相关并会改变结论，这个假设就必须放宽。

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?》（https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：继续读：稀缺与选择（ECO-002）、机会成本与沉没成本（ECO-003）、边际与激励（ECO-004）、供给需求与均衡（ECO-005）。结合本文的核心内容：经济学（economics）研究人在面对稀缺时如何决策。 作答时还应写出边界或反例：解释的是约束下的选择，不是全部行为。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-001-01"></div>

<div data-photo="PH-ECO-001-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 经济学的定义是研究人在稀缺面前如何决策；稀缺指对商品、服务和资源的需求超过可得到的数量。 |
| [2] OpenStax | 微观经济学关注个体主体的行动，宏观经济学把经济作为整体考察。 |
| [3] World Bank Data | 国内生产总值是在一个经济领土内、一定核算期内生产货物和服务所得的总收入，属于有明确定义的官方统计口径。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“111300:BALANCE OF EXPENDITURES OF RESIDENTS ABROAD AND EXPENDITURES OF NON-RESIDENTS IN THE ECONOMIC TERRITORY”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“CPIA economic management cluster average (1=low to 6=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Poverty Headcount ($1.90 a day)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Poverty Headcount ($2.50 a day)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Employers-Top 60 Percent (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. OpenStax. *Principles of Economics 3e*, “1.1 What Is Economics, and Why Is It Important?” CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important>（访问日期：2026-10-30）
2. OpenStax. *Principles of Economics 3e*, “1.2 Microeconomics and Macroeconomics.” CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/1-2-microeconomics-and-macroeconomics>（访问日期：2026-10-30）
3. World Bank. “GDP (current US$)” indicator NY.GDP.MKTP.CD, metadata definition. 许可：CC BY 4.0。 <https://data.worldbank.org/indicator/NY.GDP.MKTP.CD>（访问日期：2026-10-30）
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
7. World Bank. *111300:BALANCE OF EXPENDITURES OF RESIDENTS ABROAD AND EXPENDITURES OF NON-RESIDENTS IN THE ECONOMIC TERRITORY — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/111300>（访问日期：2026-12-19）
8. World Bank. *CPIA economic management cluster average (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.ECON.XQ>（访问日期：2026-12-19）
9. World Bank. *Poverty Headcount ($1.90 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.HCount.1.90usd>（访问日期：2026-12-19）
10. World Bank. *Poverty Headcount ($2.50 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.HCount.2.5usd>（访问日期：2026-12-19）
11. World Bank. *Employers-Top 60 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Employer.T60>（访问日期：2026-12-19）
