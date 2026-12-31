---
lang: zh-CN
title: 生产与成本
slug: production-and-cost
summary: 生产函数把投入转换为产出，成本随产量与投入价格变化；本篇只覆盖短期成本与产量决策，边际成本决定多生产一单位是否值得，平均可变成本决定短期是否停产，平均总成本决定该价格能否覆盖全部成本。
---


> 读完这一篇，你能用一张成本表判断该生产多少、什么时候该停，以及为什么“多生产一件”的成本不是平均成本。

## 定义

**生产函数**（production function）描述在给定技术下投入与产出的关系；**成本**（cost）是生产所使用资源的经济价值。短期至少有一种投入固定，长期所有投入都可调整[2]。固定成本不随产量变化，可变成本随产量变化；边际成本是增产一单位的总成本增量，平均总成本是总成本除以产量[3]。

## 直觉

假设工作室每天租金 60 元、每名工人工资 30 元，租金当天固定。第一名工人增加 10 件产出，第二名 8 件，第三名 6 件：设备与空间不变，后来者分到的工具和场地越来越少，这就是边际产量递减[2]。多生产一件的边际成本先低后高，平均成本先降后升。

## 正式表达

短期生产函数写作 `Q = f(L, K̄)`，资本 K 固定，劳动 L 可变；边际产量为 `MP_L = ΔQ/ΔL`。

成本关系为
`TC = FC + VC`，
`ATC = TC/Q`，
`AVC = VC/Q`，
`MC = ΔTC/ΔQ`[3]。
经济成本还包括自有资金、场地和业主时间的隐性成本；会计利润只扣显性支出，经济利润同时扣显性与隐性成本[1]。对价格接受者，利润最大化的产量满足 `P = MC`，并且要保证价格高于最低平均可变成本才继续经营[4]。

## 适用条件

1. **技术给定。** 讨论期内没有显著技术进步、学习效应或质量变化。
2. **短期至少一种投入固定。** 厂房、设备或土地不能立即调整，长期可重新选择全部投入。
3. **投入可细分且同质。** 劳动小时、原料可连续增加；投入不可分时应比较离散表。
4. **成本按机会成本计量。** 自有资源也应按其最佳替代用途计价，否则会高估经济利润。
5. **`P = MC` 只适用于价格接受者。** 教材的推导前提是竞争性企业是价格接受者、可在市价卖出任意数量[4]；垄断者面对向下倾斜的需求曲线，按 `MR = MC` 定产[5]。

## 例子与计算

假设工作室每天固定成本 60 元，每名工人工资 30 元，产出与成本如下（成本单位均为元；教学假设）：

| 工人 L | 产量 Q | 边际产量 | 固定成本 | 可变成本 | 总成本 | 边际成本 | 平均总成本 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | — | 60 | 0 | 60 | — | — |
| 1 | 10 | 10 | 60 | 30 | 90 | 3.00 | 9.00 |
| 2 | 18 | 8 | 60 | 60 | 120 | 3.75 | 6.67 |
| 3 | 24 | 6 | 60 | 90 | 150 | 5.00 | 6.25 |
| 4 | 28 | 4 | 60 | 120 | 180 | 7.50 | 6.43 |
| 5 | 30 | 2 | 60 | 150 | 210 | 15.00 | 7.00 |

若产品价格为每件 7 元，产量 24 件时收入为 168 元，总成本为 150 元，利润为 18 元。再增产 4 件，每件的边际成本为 7.50 元，高于价格 7 元，因此停在 24 件；28 件时利润为 196−180=16 元。以上均为教学假设，不是真实企业数据。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-cost-title fig-cost-desc" viewBox="0 0 420 260" width="100%">
    <title id="fig-cost-title">平均总成本与边际成本</title>
    <desc id="fig-cost-desc">横轴为产量，纵轴为每件成本（元）。平均总成本在产量 24 件时最低，为 6.25 元；边际成本低于平均总成本时把平均成本拉低，高于时把它推高[3]。数值见上表。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="60" y1="210" x2="380" y2="210"></line>
      <line x1="60" y1="210" x2="60" y2="45"></line>
    </g>
    <polyline points="160,125.6 240,147.5 300,151.4 340,149.7 360,144.4" fill="none" stroke="var(--gold)" stroke-width="2.5"></polyline>
    <polyline points="110,181.9 200,174.8 270,163.1 320,139.7 350,69.4" fill="none" stroke="var(--accent)" stroke-width="2" stroke-dasharray="5 4"></polyline>
    <circle cx="300" cy="151.4" r="4" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="46" y="214">0</text>
      <text x="150" y="226">10</text>
      <text x="250" y="226">20</text>
      <text x="350" y="226">30</text>
      <text x="350" y="245">产量 Q</text>
      <text x="14" y="38">成本/件</text>
      <text x="306" y="145" fill="var(--gold)">ATC</text>
      <text x="354" y="76" fill="var(--accent)">MC</text>
      <text x="300" y="176" text-anchor="middle" fill="var(--gold)">最低 6.25</text>
    </g>
  </svg>
  <figcaption>图 1：边际成本低于平均总成本时，平均成本下降；高于时上升。图为按上表绘制的教学模型，不是真实企业成本。</figcaption>
</figure>

## 常见误解

**固定成本会影响多生产一件的决策。** 固定成本不随产量变化，不进入边际成本；它影响是否续租或退出。

**平均成本等于边际成本。** 两者只在平均成本最低点附近相交；用平均成本定价会忽略下一件的真实增量。

**边际产量递减意味着产量下降。** 只要边际产量仍为正，总产量继续上升，只是增速放慢。

**会计利润等于经济利润。** 会计利润不扣隐性成本，可能高估经营的真实回报。

## 图解：产量、成本和停不停

下面三张图把“多生产一件”拆成三个问题：新增产量为什么递减、利润被谁拿走、价格低于哪条线才该停。

<figure>
  <svg role="img" aria-labelledby="fig-mp-bars-title fig-mp-bars-desc" viewBox="0 0 440 250" width="100%">
    <title id="fig-mp-bars-title">边际产量随工人增加而递减</title>
    <desc id="fig-mp-bars-desc">固定租金 60 元、每名工人工资 30 元的教学例子里，第 1 至第 5 名工人新增产量分别为 10、8、6、4、2 件。柱高按每件 12 像素绘制，总产量仍在增加，但新增产量递减。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">第 1 名工人增 10 件，第 5 名只增 2 件</text>
    <line x1="50" y1="210" x2="400" y2="210" stroke="var(--border)" stroke-width="1.5"/>
    <g fill="var(--accent)" opacity="0.85">
      <rect x="70" y="90" width="40" height="120"/>
      <rect x="130" y="114" width="40" height="96"/>
      <rect x="190" y="138" width="40" height="72"/>
      <rect x="250" y="162" width="40" height="48"/>
      <rect x="310" y="186" width="40" height="24"/>
    </g>
    <g font-family="inherit" font-size="10.5" fill="var(--text)" text-anchor="middle">
      <text x="90" y="82">10</text><text x="150" y="106">8</text><text x="210" y="130">6</text><text x="270" y="154">4</text><text x="330" y="178">2</text>
    </g>
    <g font-family="inherit" font-size="9.5" fill="var(--muted)" text-anchor="middle">
      <text x="90" y="228">1 人</text><text x="150" y="228">2 人</text><text x="210" y="228">3 人</text><text x="270" y="228">4 人</text><text x="330" y="228">5 人</text>
      <text x="20" y="244" text-anchor="start">单位：件/天；数字为教学假设。</text>
    </g>
  </svg>
  <figcaption>图 2：固定租金 60 元、每名工人 30 元的教学例子里，第 1 至第 5 名工人的新增产量为 10、8、6、4、2 件/天。柱高按每件 12 像素绘制；总产量仍在上升，但边际产量递减。数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-profit-waterfall-title fig-profit-waterfall-desc" viewBox="0 0 440 270" width="100%">
    <title id="fig-profit-waterfall-title">24 件产量下，收入如何变成 18 元利润</title>
    <desc id="fig-profit-waterfall-desc">价格 7 元、产量 24 件时收入 168 元；扣可变成本 90 元余 78 元，再扣固定成本 60 元余 18 元。图中每 1 元约 0.95 像素，金额为教学假设。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">168 元收入，最后剩下 18 元利润</text>
    <line x1="20" y1="232" x2="420" y2="232" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="50" y="72" width="50" height="160" fill="var(--accent)" opacity="0.85"/>
    <rect x="130" y="72" width="50" height="86" fill="var(--gold)" opacity="0.65"/>
    <rect x="210" y="158" width="50" height="57" fill="var(--gold)" opacity="0.65"/>
    <rect x="290" y="215" width="50" height="17" fill="var(--accent)" opacity="0.85"/>
    <line x1="100" y1="158" x2="130" y2="158" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <line x1="180" y1="215" x2="210" y2="215" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <line x1="260" y1="215" x2="290" y2="215" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <g font-family="inherit" font-size="10.5" fill="var(--text)" text-anchor="middle">
      <text x="75" y="64">168</text><text x="155" y="64">−90</text><text x="235" y="150">−60</text><text x="315" y="207">18</text>
    </g>
    <g font-family="inherit" font-size="9.5" fill="var(--muted)" text-anchor="middle">
      <text x="75" y="250">收入</text><text x="155" y="250">可变成本</text><text x="235" y="250">固定成本</text><text x="315" y="250">利润</text>
      <text x="20" y="266" text-anchor="start">单位：元/天；7 元/件、24 件为教学假设。</text>
    </g>
  </svg>
  <figcaption>图 3：价格为 7 元/件、产量 24 件时，收入 168 元的利润传导为：扣可变成本 90 元余 78 元，再扣固定成本 60 元余 18 元。可变成本随产量变化，固定成本不随产量变化。单位元/天；数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-output-tree-title fig-output-tree-desc" viewBox="0 0 440 260" width="100%">
    <title id="fig-output-tree-title">价格 7 元时，产量停在哪、什么时候停产</title>
    <desc id="fig-output-tree-desc">先看下一批 4 件的边际成本 7.50 元是否高于价格 7 元：高于则不扩产，停在 24 件。再看价格是否高于最低平均可变成本 3.00 元：高于则短期继续经营，低于则停产。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">先看下一件的边际成本，再看平均可变成本</text>
    <rect x="20" y="40" width="400" height="40" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="36" y="58" font-size="10" fill="var(--secondary)" font-family="inherit">Q=24 件、P=7 元：下一批 4 件的边际成本是 7.50 元。</text>
    <text x="36" y="73" font-size="10" font-weight="650" fill="var(--accent)" font-family="inherit">7.50 &gt; 7，扩产会减少利润，所以停在 24 件。</text>
    <line x1="220" y1="80" x2="220" y2="104" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M216 101 L220 105 L224 101" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="35" y="106" width="370" height="38" rx="8" fill="var(--surface)" stroke="var(--border)"/>
    <text x="220" y="124" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">短期还要看：P 是否高于最低平均可变成本 3.00 元？</text>
    <text x="220" y="138" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">固定成本 60 元在停产时仍要付，不进入“多做一件”的比较。</text>
    <line x1="150" y1="144" x2="110" y2="174" stroke="var(--border)" stroke-width="1.5"/>
    <line x1="290" y1="144" x2="330" y2="174" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="30" y="176" width="160" height="44" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <text x="110" y="194" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">P &gt; 3.00：继续经营</text>
    <text x="110" y="209" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">产量 24 件，覆盖可变成本</text>
    <rect x="250" y="176" width="160" height="44" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="330" y="194" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">P &lt; 3.00：停产</text>
    <text x="330" y="209" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">生产越多亏越多，但固定成本照付</text>
    <text x="20" y="250" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">决策路径示意；3.00 元/件来自表中最低平均可变成本，数字为教学假设。</text>
  </svg>
  <figcaption>图 4：价格 7 元时，下一批 4 件的边际成本 7.50 元高于价格，所以停在 24 件；短期继续经营的条件是价格高于最低平均可变成本 3.00 元/件。固定成本不随产量变化，停产时仍要承担。图为决策路径示意，数字为教学假设。</figcaption>
</figure>

<!-- kp-supplement:start -->
## 知识点精读

### 生产函数

**定义**：生产函数描述给定技术下投入组合与最大产出之间的关系，常用劳动、资本和材料表示。

**机制**：边际产品递减意味着其他投入不变时，增加一单位投入带来的新增产出下降；技术进步使整条生产函数上移。

**例子**：例如一块农田增加化肥，前几袋增产明显，继续增加则增产递减，过量还可能减产。

**边界**：生产函数是技术关系的简化，不包含组织、激励和质量差异；短期固定投入与长期可调整投入要分开。

### 成本

**定义**：成本是生产一定产出所放弃的资源价值，包括显性货币支出和隐性机会成本。

**机制**：总成本分为固定成本和可变成本；平均成本与边际成本决定短期供给和停产点，边际成本等于边际收益时利润最大。

**例子**：例如面包店月租是固定成本，面粉和工时是可变成本；多烤一炉面包的新增成本主要是面粉和加班工资。

**边界**：会计成本与经济学家成本口径不同；沉没成本不应进入边际决策，联合成本需要可分离的分配规则。

### 规模经济

**定义**：规模经济是产出扩大时单位成本下降的现象，来自分工、专用设备、批量采购和学习效应。

**机制**：规模经济使长期平均成本向下；规模不经济来自管理复杂度、协调成本和瓶颈，长期成本曲线可能先降后平再升。

**例子**：例如汽车厂年产 10 万辆比年产 1 万辆更能摊薄模具和研发费用，但年产 100 万辆时管理和物流可能变复杂。

**边界**：规模经济不等于越大越好；范围经济、网络效应和最低有效规模要分开，市场容量和运输成本会限制实现。

### 利润

**定义**：经济利润是总收入减去全部机会成本，会计利润只扣显性成本；正常利润是对企业家才能的报酬。

**机制**：竞争会把经济利润压向零，但进入壁垒、创新租金和风险补偿可使利润持续；利润信号引导资源进入或退出。

**例子**：例如一家餐厅账面盈利 20 万元，但店主放弃的工资和自有铺面租金共 25 万元，经济利润为负。

**边界**：利润受会计口径、时间跨度、风险和垄断租金影响；短期暴利不证明长期可复制，亏损也可能是投资期或沉没成本。

### 进入退出

**定义**：进入是新的生产者进入市场，退出是现有生产者停止生产并释放资源；两者改变竞争程度和价格。

**机制**：正经济利润吸引进入，供给增加压低价格；亏损促使退出，供给减少支撑价格；进入壁垒决定调整速度。

**例子**：例如网约车早期补贴带来大量司机进入，随后供给过剩、补贴下降，部分司机退出。

**边界**：进入退出受牌照、资本、沉没成本和退出壁垒限制；短期价格信号可能滞后，且进入者质量与规模并不相同。

### 企业边界

**定义**：企业边界决定哪些活动由企业内部组织、哪些通过市场交易，核心是比较内部协调成本与市场交易成本。

**机制**：专用资产、频繁交易和不确定性提高市场交易成本，推动纵向一体化；规模扩大又带来管理成本和激励弱化。

**例子**：例如汽车厂把座椅生产外包给多家供应商，但把关键发动机留在内部，以保护技术和协调质量。

**边界**：边界不是固定线；外包、平台和长期合约可介于市场与层级之间，资产专用性和契约不完全程度会改变选择。
### 数据与制度核对：生产函数

把“生产函数”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“边际产量”时尤其要写明基期和折算方法。

第三是制度边界。固定成本与可变成本在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：生产函数

学习“生产函数”最容易停在定义。真正要练的是把它和“边际产量”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“固定成本与可变成本”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，生产函数的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，边际产量的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“生产函数”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“边际产量”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：生产函数

1. 用一句话说明“生产函数”的分子、分母和单位，再说明它与“边际产量”不是同一个指标。
2. 给出一个“固定成本与可变成本”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->


### 知识点逐项互查（ECO-M03）

本模块登记了 6 个知识点：生产函数、成本、规模经济、利润、进入退出、企业边界。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 生产函数（关联主文：ECO-008、ECO-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 成本（关联主文：ECO-008、ECO-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 规模经济（关联主文：ECO-008、ECO-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 利润（关联主文：ECO-008、ECO-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 进入退出（关联主文：ECO-008、ECO-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 企业边界（关联主文：ECO-008、ECO-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：企业与生产：“生产函数”与“成本”的案例研判（ECO-076）。
- 先修：边际与激励（ECO-004）。
- 相关：效用与预算约束（ECO-007）、竞争与垄断（ECO-009）、需求弹性（ECO-006）。
- 另见：供给需求与均衡（ECO-005）。
- 背景资料：[6] FRED，只用于核对概念来源与制度口径，不替代正文数字。
- 背景入口：[7][8] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. **概念辨别：** 下列哪一项在短期属于固定成本？A. 厂房租金；B. 小时工资；C. 面粉；D. 按用电量计费的电费。
2. **计算：** 若产品价格为每件 8 元，最优产量、收入、总成本与利润各是多少？
3. **适用条件：** 为什么 `P = MC` 不适用于垄断者？
4. **来源复核（高阶）。** 在《生产与成本》中，核心来源[1]《Principles of Economics 3e, 7.1 Explicit and Implicit Costs, and Accounting and Eco…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：先修：边际与激励（ECO-004）。请结合《生产与成本》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《生产与成本》的「生产函数」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《生产与成本》对「生产函数」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《生产与成本》的「成本」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《生产与成本》对「成本」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《生产与成本》的「规模经济」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《生产与成本》对「规模经济」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** A。租金在短期不随产量变化；工资与面粉随产量变化。电费按本题设定随生产规模变动，故归为可变成本——若供电合同含与实际用电量无关的固定容量费，那一部分应归入固定成本，分类取决于合同而非项目名。

**2.** 产量 28 件：再增产的 4 件每件边际成本 7.50 元，低于 8 元；再增产 2 件则每件边际成本 15 元，高于 8 元。收入 8×28=224 元，总成本 180 元，利润 44 元。

**3.** 垄断者面对向下倾斜的需求曲线，多卖一单位必须降低价格，边际收益低于价格；其最优条件是 `MR = MC`，而不是 `P = MC`。

**4.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 7.1 Explicit and Implicit Costs, and Accounting and Economic Profit》（https://openstax.org/books/principles-economics-3e/pages/7-1-explicit-and-implicit-costs-and-accounting-and-economic-profit，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：先修：边际与激励（ECO-004）。结合本文的核心内容：生产函数（production function）描述在给定技术下投入与产出的关系；成本（cost）是生产所使用资源的经济价值。 作答时还应写出边界或反例：技术给定。 讨论期内没有显著技术进步、学习效应或质量变化。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：生产函数描述给定技术下投入组合与最大产出之间的关系，常用劳动、资本和材料表示。 机制：边际产品递减意味着其他投入不变时，增加一单位投入带来的新增产出下降；技术进步使整条生产函数上移。

**7.** 参考答案：边界：生产函数是技术关系的简化，不包含组织、激励和质量差异；短期固定投入与长期可调整投入要分开。 例子：例如一块农田增加化肥，前几袋增产明显，继续增加则增产递减，过量还可能减产。

**8.** 参考答案：定义：成本是生产一定产出所放弃的资源价值，包括显性货币支出和隐性机会成本。 机制：总成本分为固定成本和可变成本；平均成本与边际成本决定短期供给和停产点，边际成本等于边际收益时利润最大。

**9.** 参考答案：边界：会计成本与经济学家成本口径不同；沉没成本不应进入边际决策，联合成本需要可分离的分配规则。 例子：例如面包店月租是固定成本，面粉和工时是可变成本；多烤一炉面包的新增成本主要是面粉和加班工资。

**10.** 参考答案：定义：规模经济是产出扩大时单位成本下降的现象，来自分工、专用设备、批量采购和学习效应。 机制：规模经济使长期平均成本向下；规模不经济来自管理复杂度、协调成本和瓶颈，长期成本曲线可能先降后平再升。

**11.** 参考答案：边界：规模经济不等于越大越好；范围经济、网络效应和最低有效规模要分开，市场容量和运输成本会限制实现。 例子：例如汽车厂年产 10 万辆比年产 1 万辆更能摊薄模具和研发费用，但年产 100 万辆时管理和物流可能变复杂。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-008-01"></div>

<div data-photo="PH-ECO-008-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 显性成本是实际支付，隐性成本是自有资源的机会成本；会计利润只减显性成本，经济利润同时减显性与隐性成本。 |
| [2] OpenStax | 短期中固定投入不能轻易调整，可变投入可以调整；固定资本存在时，边际产量最终递减。 |
| [3] OpenStax | 总成本等于固定成本加可变成本；平均总成本是总成本除以产量，边际成本是总成本增量除以产量增量；边际成本低于平均总成本时后者下降。 |
| [4] OpenStax | 价格接受者的产量规则逐字为"we can also write the profit-maximizing rule for a perfectly competitive firm as a recommendation to produce at the quantity of output where P = MC."，配套的停产条件逐字为"This rule means that the firm checks the market price, and then looks at its marginal cost to determine the quantity to produce—and makes sure that the price is greater than the minimum average variable cost."；价格接受者本身定义为"Since a perfectly competitive firm is a price taker, it can sell whatever quantity it wishes at the market-determined price."。 |
| [5] OpenStax | 垄断者的规则逐字为"a profit-maximizing monopoly should follow the rule of producing up to the quantity where marginal revenue is equal to marginal cost"，且该节只给 MR=MC，不讨论无谓损失。 |
| [6] FRED | 只作背景与制度入口，用于核对本文概念的历史来源或官方口径；正文数字仍以原有来源为准。 |
| [7] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“100000:GROSS DOMESTIC PRODUCT”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“1000000:GROSS DOMESTIC PRODUCT”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“150000:GROSS FIXED CAPITAL FORMATION”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“1501000:GROSS FIXED CAPITAL FORMATION”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“Barley production (metric tons)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “7.1 Explicit and Implicit Costs, and Accounting and Economic Profit.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/7-1-explicit-and-implicit-costs-and-accounting-and-economic-profit>（访问日期：2026-10-30）
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “7.2 Production in the Short Run.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/7-2-production-in-the-short-run>（访问日期：2026-10-30）
3. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “7.3 Costs in the Short Run.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/7-3-costs-in-the-short-run>（访问日期：2026-10-30）
4. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “8.2 How Perfectly Competitive Firms Make Output Decisions.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/8-2-how-perfectly-competitive-firms-make-output-decisions>（访问日期：2026-11-03）
5. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “9.2 How a Profit-Maximizing Monopoly Chooses Output and Price.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/9-2-how-a-profit-maximizing-monopoly-chooses-output-and-price>（访问日期：2026-11-03）
6. Federal Reserve Bank of St. Louis. *Nonfarm Business Sector: Real Output Per Hour of All Persons*. FRED. <https://fred.stlouisfed.org/series/OPHNFB>（访问日期：2026-11-25）
8. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
9. World Bank. *100000:GROSS DOMESTIC PRODUCT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/100000>（访问日期：2026-12-19）
10. World Bank. *1000000:GROSS DOMESTIC PRODUCT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1000000>（访问日期：2026-12-19）
11. World Bank. *150000:GROSS FIXED CAPITAL FORMATION — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/150000>（访问日期：2026-12-19）
12. World Bank. *1501000:GROSS FIXED CAPITAL FORMATION — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1501000>（访问日期：2026-12-19）
13. World Bank. *Barley production (metric tons) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.PRD.BLY.MT>（访问日期：2026-12-19）
