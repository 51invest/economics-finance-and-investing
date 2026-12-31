---
lang: zh-CN
title: "城市区域与空间"
slug: cities-regions-and-space
summary: "城市与区域经济把距离、密度和土地放在同一个分析框架里：集聚带来效率，拥挤与地租带来成本。"
---


## 定义

**城市与区域经济学**（urban and regional economics）研究经济活动为什么在空间上集中、土地与住房价格怎样形成、交通与公共服务如何改变可达性，以及区域之间的差距如何出现和延续。**集聚经济**（agglomeration economies）指企业与人口在空间上集中后，因共享劳动力、供应商、知识和基础设施而获得的效率提升[3]。

## 直觉

为什么大城市的工资高、房租也高？企业愿意靠近彼此，因为更容易找到供应商和员工；员工愿意靠近企业，因为工作机会多；但人越多，通勤越挤、地价越高。城市规模是集聚收益与拥挤成本相互拉扯的结果，不是“越大越好”或“越小越好”。

## 正式表达

### 集聚

**集聚经济**来自三类机制：劳动力池（企业更容易招到匹配的人）、供应商与投入品共享（中间品运输与库存成本下降）、知识溢出（面对面交流与观察降低学习成本）。集聚也可能带来负外部性：拥堵、污染、地价上涨与公共资源紧张[3]。

### 住房与土地

**住房与土地**市场把空间变成价格。土地供给受规划、基础设施与地理约束；住房价格既反映建造成本，也反映可达性与预期。把房价上涨全部归因于“炒房”，会忽略供给约束、收入增长与利率变化（这一段是本文的分析判断，不是来源统计结论）。

### 交通

**交通**改变可达性（accessibility）：通勤时间缩短会扩大有效劳动力市场与消费市场，也可能把房价推到更高。交通项目的收益与成本应按项目口径计算，至少把时间节省、拥堵缓解、土地价值与财政支出纳入（本文归纳的评估维度）；交通成本如何塑造空间格局见[4]。

### 地方经济与区域结构

**地方经济**依赖产业基础、技能结构与制度；单一产业城市在冲击面前更脆弱。**区域结构**（regional structure）关注核心—外围关系、人口流动与公共服务差距；区域收敛不是自动的，取决于迁移、投资与转移支付（本文判断）。区域人均产出差异最终取决于劳动生产率、资本积累与技能互补[2]。比较地方经济规模时，GDP 是产出口径的总收入，不是收入分配或福利口径；跨国与跨地区比较还要处理汇率与价格差异[1][4]。

## 适用条件

1. 集聚收益的估计要区分“集中带来效率”与“高效率企业选择集中”的选择效应。
2. 住房供给模型依赖规划、土地所有权与建造周期；供给刚性时，需求冲击更多体现为价格而非数量。
3. 交通收益依赖通勤行为、替代路线与诱导需求；只看项目前后的通行时间会低估或高估效果。
4. 区域比较要控制初始条件、产业结构与测量口径，不能把相关差距直接读成政策效果。

## 例子与计算

假设城市 A 月工资 10,000 元、月租金 4,000 元；城市 B 月工资 7,000 元、月租金 1,500 元。两地其他生活成本忽略，数字为本文教学假设。

| 项目 | 城市 A | 城市 B |
| --- | ---: | ---: |
| 月工资 | 10,000 元 | 7,000 元 |
| 月租金 | 4,000 元 | 1,500 元 |
| 工资减租金 | 6,000 元 | 5,500 元 |

城市 A 的工资高 3,000 元，但租金高 2,500 元，净优势只有 500 元。若通勤时间每周多 5 小时、按小时价值 100 元计（按每月 4 周折算），每月多 2,000 元成本，城市 A 的净优势就转为负。这个算例说明：比较城市机会要把工资、租金、通勤与公共服务一起算，不能只看名义工资。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-eco-028-chain-title fig-eco-028-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-eco-028-chain-title">城市区域与空间：三段判断链</title>
    <desc id="fig-eco-028-chain-desc">集聚：密度带来效率，也推高土地与通勤成本；住房与交通：空间成本决定谁可以留下；区域分配：地方经济结构决定收益落在哪里</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">集聚</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">密度带来效率，也推高土地与通勤成本</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">住房与交通</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">空间成本决定谁可以留下</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">区域分配</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">地方经济结构决定收益落在哪里</text>
  </svg>
  <figcaption>图 1：城市区域与空间的三段判断链——集聚 → 住房与交通 → 区域分配。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 常见误解

**城市越大越好。** 集聚收益会被拥堵、地价与污染抵消；最优规模取决于产业、基础设施与治理能力。

**房价只由土地供应决定。** 房价还受收入、利率、预期、规划与建造周期影响；供给只是其中一条约束。

<!-- kp-supplement:start -->
## 知识点精读

### 集聚

**定义**：集聚是人口、企业和活动在地理上集中，通过共享劳动池、供应商和知识溢出提高生产率。

**机制**：集聚收益随规模上升，但通勤、地价和拥挤产生负效应；运输成本下降和产业关联会强化中心。

**例子**：例如软件企业集中在同一城市，招聘、合作和咖啡馆交流降低搜寻与协调成本。

**边界**：集聚不是无限正循环；拥堵、住房成本和污染会限制规模，远程工作与数字基础设施也在改变地理优势。

### 住房土地

**定义**：住房土地市场把土地用途、区位、开发许可和住房需求连接起来，价格同时反映居住价值和稀缺。

**机制**：土地供给、规划、信贷和人口迁移决定房价与租金；住房既是消费品也是资产，金融化会放大周期。

**例子**：例如大城市就业集中但新增住宅有限，房价和租金上涨，通勤圈向外扩张。

**边界**：住房不是普通商品；地段不可复制、交易成本高、公共品配套和租户保护使市场出清受限，价格也受预期和信贷影响。

### 交通

**定义**：交通基础设施通过降低旅行时间和运输成本改变市场范围、通勤、产业选址和土地价值。

**机制**：道路、轨道、港口和机场的连接产生可达性收益，也带来拥堵、污染和沿线分配效应；定价和投资时点很关键。

**例子**：例如地铁开通缩短通勤，沿线住房需求上升，企业更愿在站点周边设店。

**边界**：交通不是越多越好；诱导需求、债务和维护成本会抵消收益，项目评估需计入拥堵、环境和公平影响。

### 地方经济

**定义**：地方经济是一个地区内的生产、就业、收入和公共服务体系，受产业基础、劳动技能、资本和制度影响。

**机制**：地方通过产业集群、税基、公共服务和通勤网络竞争与协作；外部冲击会沿供应链和人口流动传导。

**例子**：例如一座汽车城依赖整车厂，工厂减产会迅速影响零部件、零售和地方税收。

**边界**：地方不是封闭系统；通勤、转移支付和远程工作使边界模糊，单一产业依赖会放大周期风险。

### 区域与空间结构

**定义**：区域与空间结构是人口、产业、城市和基础设施在空间上的分布，包括核心—边缘、城市体系和城乡关系。

**机制**：规模经济、运输成本、资源禀赋和政策决定集中与分散；核心区提供市场和就业，边缘区提供资源、粮食和生态服务。

**例子**：例如沿海城市群吸引制造和服务，内陆资源区提供能源和劳动力，区域间通过贸易和迁移相互依赖。

**边界**：空间结构不是自然给定；行政区划、基础设施和土地政策会重塑机会，区域差距过大也会带来政治和社会压力。
### 数据与制度核对：集聚经济

把“集聚经济”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“城市经济学”时尤其要写明基期和折算方法。

第三是制度边界。住房与土地在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：集聚经济

学习“集聚经济”最容易停在定义。真正要练的是把它和“城市经济学”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“住房与土地”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，集聚经济的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，城市经济学的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“集聚经济”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“城市经济学”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：集聚、住房土地、交通

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 集聚 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 住房土地 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 交通 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（ECO-M18）

本模块登记了 5 个知识点：集聚、住房土地、交通、地方经济、区域与空间结构。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 集聚（关联主文：ECO-028、ECO-044、ECO-055）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 住房土地（关联主文：ECO-028、ECO-044、ECO-055）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 交通（关联主文：ECO-028、ECO-044、ECO-055）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 地方经济（关联主文：ECO-028、ECO-044、ECO-055）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 区域与空间结构（关联主文：ECO-028、ECO-044、ECO-055）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：住房可负担性：土地、通勤与分区（ECO-055）、集聚与城市经济：规模效应、通勤成本与住房供给（ECO-092）。
| 知识 ID | 标题 | 关系 |
| --- | --- | --- |
| ECO-005 | 供给需求与均衡 | 先修 |
| ECO-016 | 投资与资本形成 | 建议阅读 |
| ECO-017 | 增长与生产率 | 建议阅读 |
| ECO-024 | 收入分配与不平等 | 建议阅读 |
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">城市区域与空间：机制链</title>
    <desc id="fig-batch-chain-desc">城市区域与空间 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">城市区域与空间：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">城市与区域经济把距离</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">、密度和土地放在同一…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">城市与区域经济把距</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">离、密度和土地放在</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同一个分析框架里：</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">集聚带来效率，拥挤</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与地租带来成本。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：城市与区域经济</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">学（urban and…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：城市与区域经</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">济学（urban and</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">regional economi</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cs）研究经济活动为</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">什么在空间上集中、…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设城市 A 月工资</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">10,000 元、月租金…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设城市 A</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">月工资 10,000</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元、月租金 4,000</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元；城市 B 月工资</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">7,000 元、月租金…</text>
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
  <figcaption>图 2：城市区域与空间的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">城市区域与空间：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">城市区域与空间：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">集聚收益的估计要区分“集中带来效</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">率”与“高效率企业选择集中”的选择</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">效应。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">城市越大越好。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：城市区域与空间的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">城市区域与空间：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">城市区域与空间：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">城市与区域经济把距离、密</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">度和土地放在同一个分析框…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">集聚收益的估计要区分“集</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">中带来效率”与“高效率企…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">城市越大越好。</text>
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
  <figcaption>图 4：城市区域与空间的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="eco-028-zh-key-num-5-title eco-028-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="eco-028-zh-key-num-5-title">《城市区域与空间》关键数字核对算例</title>
    <desc id="eco-028-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：10、000、7。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《城市区域与空间》关键数字核对算例</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">从正文与图注抽取的共享数值 · 单位见卡片</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值一</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">10</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">10</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值二</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">000</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">000</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值三</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">7</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">7</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">复算提示：先确认单位、分母与基期，再按正文算例重算。</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">来源：本文正文与图注；假设：按文中口径；教学算例，非官方统计。</text>
  </svg>
  <figcaption>图 5：《城市区域与空间》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-028-urban-6-zh-t wbf-eco-028-urban-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-028-urban-6-zh-t">城镇人口占总人口比重（1990—2024）</title>
<desc id="wbf-eco-028-urban-6-zh-d">世界银行城镇人口占总人口比重年度序列；1990—2024 年五国完整年度观测，共 35 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,213.7 53.2,211.8 64.4,210.5 75.5,209.2 86.7,207.8 97.9,206.5 109.1,202.8 120.2,199.2 131.4,195.5 142.6,191.9 153.8,187.7 164.9,184.6 176.1,180.9 187.3,177.3 198.5,174.1 209.6,171.0 220.8,167.5 232.0,163.6 243.2,160.8 254.4,157.4 265.5,155.1 276.7,148.5 287.9,145.3 299.1,141.7 310.2,138.5 321.4,134.5 332.6,130.6 343.8,127.1 354.9,123.9 366.1,120.8 377.3,118.7 388.5,115.7 399.6,114.4 410.8,113.6 422.0,112.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,215.3 53.2,214.8 64.4,214.3 75.5,213.8 86.7,213.3 97.9,212.8 109.1,212.3 120.2,211.8 131.4,211.2 142.6,210.7 153.8,210.0 164.9,209.4 176.1,208.7 187.3,208.0 198.5,207.2 209.6,206.4 220.8,205.5 232.0,204.6 243.2,203.7 254.4,202.7 265.5,201.8 276.7,200.8 287.9,200.0 299.1,199.2 310.2,198.4 321.4,197.6 332.6,196.8 343.8,196.0 354.9,195.2 366.1,194.3 377.3,193.5 388.5,192.7 399.6,191.9 410.8,191.2 422.0,190.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,88.8 53.2,88.1 64.4,87.2 75.5,86.2 86.7,85.1 97.9,83.9 109.1,82.8 120.2,81.7 131.4,80.7 142.6,79.8 153.8,79.1 164.9,78.5 176.1,77.9 187.3,77.4 198.5,76.8 209.6,76.3 220.8,75.8 232.0,75.5 243.2,75.2 254.4,75.0 265.5,75.0 276.7,75.0 287.9,75.0 299.1,75.1 310.2,75.2 321.4,75.3 332.6,75.5 343.8,75.8 354.9,76.1 366.1,76.5 377.3,76.8 388.5,76.8 399.6,76.7 410.8,76.6 422.0,76.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,89.8 53.2,88.3 64.4,86.7 75.5,85.3 86.7,84.0 97.9,82.6 109.1,81.1 120.2,79.3 131.4,77.3 142.6,75.4 153.8,73.9 164.9,72.7 176.1,71.7 187.3,70.8 198.5,70.0 209.6,69.2 220.8,68.5 232.0,67.8 243.2,67.1 254.4,66.4 265.5,65.7 276.7,65.0 287.9,64.3 299.1,63.6 310.2,63.0 321.4,62.3 332.6,61.6 343.8,61.0 354.9,60.4 366.1,59.8 377.3,59.2 388.5,58.6 399.6,58.1 410.8,57.4 422.0,56.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,190.9 53.2,188.9 64.4,186.9 75.5,184.9 86.7,182.8 97.9,180.8 109.1,178.7 120.2,176.6 131.4,174.5 142.6,172.4 153.8,170.3 164.9,168.1 176.1,165.9 187.3,163.7 198.5,161.6 209.6,159.3 220.8,157.2 232.0,155.1 243.2,153.0 254.4,150.9 265.5,148.9 276.7,146.8 287.9,144.7 299.1,142.7 310.2,140.6 321.4,138.6 332.6,136.5 343.8,134.4 354.9,132.4 366.1,130.3 377.3,128.3 388.5,126.2 399.6,124.2 410.8,122.2 422.0,120.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">92.9 % 总人口</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">20.6 % 总人口</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">印度</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">美国</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">巴西</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">尼日利亚</text>
</svg>
  <figcaption>图 6：城镇人口占总人口比重（1990—2024）。单位：% 总人口；样本：1990—2024 年5国完整年度序列，共 35 个年度观测（中国、印度、美国、巴西、尼日利亚）；数据来源：World Bank Open Data（SP.URB.TOTL.IN.ZS），见来源[12]；可复算数据表：docs/data-verification/wb-eco-028-urban.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-028-population-density-7-zh-t wbf-eco-028-population-density-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-028-population-density-7-zh-t">人口密度：五国（1961—2024）</title>
<desc id="wbf-eco-028-population-density-7-zh-d">世界银行人口密度（每平方公里陆地面积人口数），1961—2024 年五国完整年度序列，共 64 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,198.3 48.0,198.1 54.1,197.5 60.1,196.9 66.1,196.3 72.2,195.6 78.2,194.9 84.2,194.1 90.3,193.4 96.3,192.6 102.3,191.7 108.3,191.0 114.4,190.3 120.4,189.6 126.4,189.0 132.5,188.5 138.5,188.0 144.5,187.6 150.6,187.1 156.6,186.7 162.6,186.2 168.7,185.7 174.7,185.2 180.7,184.7 186.8,184.2 192.8,183.6 198.8,183.0 204.9,182.3 210.9,181.7 216.9,181.1 223.0,180.6 229.0,180.0 235.0,179.6 241.0,179.1 247.1,178.6 253.1,178.1 259.1,177.7 265.2,177.3 271.2,176.9 277.2,176.5 283.3,176.2 289.3,175.9 295.3,175.6 301.4,175.3 307.4,175.0 313.4,174.8 319.5,174.5 325.5,174.3 331.5,174.0 337.6,173.8 343.6,173.5 349.6,173.2 355.7,172.9 361.7,172.6 367.7,172.3 373.7,172.0 379.8,171.7 385.8,171.5 391.8,171.3 397.9,171.2 403.9,171.1 409.9,171.1 416.0,171.2 422.0,171.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,215.3 48.0,215.2 54.1,215.1 60.1,215.0 66.1,214.9 72.2,214.8 78.2,214.8 84.2,214.7 90.3,214.6 96.3,214.5 102.3,214.4 108.3,214.3 114.4,214.3 120.4,214.2 126.4,214.1 132.5,214.0 138.5,214.0 144.5,213.9 150.6,213.8 156.6,213.7 162.6,213.6 168.7,213.5 174.7,213.5 180.7,213.4 186.8,213.3 192.8,213.2 198.8,213.1 204.9,213.1 210.9,213.0 216.9,212.9 223.0,212.7 229.0,212.6 235.0,212.5 241.0,212.4 247.1,212.3 253.1,212.1 259.1,212.0 265.2,211.9 271.2,211.8 277.2,211.7 283.3,211.6 289.3,211.5 295.3,211.4 301.4,211.3 307.4,211.2 313.4,211.1 319.5,211.0 325.5,210.8 331.5,210.7 337.6,210.6 343.6,210.6 349.6,210.5 355.7,210.4 361.7,210.3 367.7,210.2 373.7,210.1 379.8,210.0 385.8,209.9 391.8,209.9 397.9,209.8 403.9,209.8 409.9,209.7 416.0,209.6 422.0,209.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,135.2 48.0,134.4 54.1,133.5 60.1,132.5 66.1,131.6 72.2,130.7 78.2,129.8 84.2,128.7 90.3,127.6 96.3,126.5 102.3,124.4 108.3,123.0 114.4,121.6 120.4,120.2 126.4,118.9 132.5,117.8 138.5,116.8 144.5,115.8 150.6,114.9 156.6,114.0 162.6,113.3 168.7,112.4 174.7,111.7 180.7,110.5 186.8,109.8 192.8,109.2 198.8,108.6 204.9,108.1 210.9,107.7 216.9,107.3 223.0,106.9 229.0,106.4 235.0,106.1 241.0,105.7 247.1,105.5 253.1,105.2 259.1,104.9 265.2,104.6 271.2,104.3 277.2,104.2 283.3,103.9 289.3,103.6 295.3,103.3 301.4,103.3 307.4,103.3 313.4,103.2 319.5,103.1 325.5,103.0 331.5,103.0 337.6,103.0 343.6,103.2 349.6,103.4 355.7,103.6 361.7,103.7 367.7,103.9 373.7,103.9 379.8,104.0 385.8,104.2 391.8,104.3 397.9,104.7 403.9,105.2 409.9,105.7 416.0,106.3 422.0,106.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,150.9 48.0,150.2 54.1,149.6 60.1,149.0 66.1,148.4 72.2,147.7 78.2,147.4 84.2,147.1 90.3,146.5 96.3,146.2 102.3,146.1 108.3,145.7 114.4,145.5 120.4,145.4 126.4,145.7 132.5,146.1 138.5,146.2 144.5,146.3 150.6,146.3 156.6,146.1 162.6,146.0 168.7,146.1 174.7,146.3 180.7,146.5 186.8,146.7 192.8,146.7 198.8,146.5 204.9,146.2 210.9,145.7 216.9,145.0 223.0,144.4 229.0,143.8 235.0,143.3 241.0,143.0 247.1,142.8 253.1,142.6 259.1,142.4 265.2,142.4 271.2,142.4 277.2,142.2 283.3,142.1 289.3,142.0 295.3,141.9 301.4,141.9 307.4,142.0 313.4,142.0 319.5,142.1 325.5,142.3 331.5,142.5 337.6,142.6 343.6,144.0 349.6,143.9 355.7,143.8 361.7,143.4 367.7,142.7 373.7,142.2 379.8,141.9 385.8,141.7 391.8,141.5 397.9,141.4 403.9,141.4 409.9,141.4 416.0,141.3 422.0,141.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,171.2 48.0,170.0 54.1,168.7 60.1,167.5 66.1,166.2 72.2,165.0 78.2,163.8 84.2,162.5 90.3,161.2 96.3,159.9 102.3,158.5 108.3,157.1 114.4,155.6 120.4,154.0 126.4,152.4 132.5,150.8 138.5,149.1 144.5,147.3 150.6,145.6 156.6,143.7 162.6,141.9 168.7,140.0 174.7,138.0 180.7,136.0 186.8,134.0 192.8,132.0 198.8,129.9 204.9,127.8 210.9,125.7 216.9,123.5 223.0,121.3 229.0,119.2 235.0,117.0 241.0,114.8 247.1,112.6 253.1,110.4 259.1,108.2 265.2,106.0 271.2,103.7 277.2,101.5 283.3,99.2 289.3,97.0 295.3,94.8 301.4,92.6 307.4,90.5 313.4,88.4 319.5,86.4 325.5,84.4 331.5,82.4 337.6,80.3 343.6,78.3 349.6,76.3 355.7,74.4 361.7,72.5 367.7,70.7 373.7,68.9 379.8,67.1 385.8,65.4 391.8,63.7 397.9,62.2 403.9,60.9 409.9,59.6 416.0,58.2 422.0,56.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">525.4 人/平方公里</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-17.4 人/平方公里</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1961</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 7：人口密度：五国（1961—2024）。单位：人/平方公里；样本：1961—2024 年5国完整年度序列，共 64 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（EN.POP.DNST），见来源[13]；可复算数据表：docs/data-verification/wb-eco-028-population-density.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-028-rural-share-8-zh-t wbf-eco-028-rural-share-8-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-028-rural-share-8-zh-t">农村人口占总人口比重：五国（1960—2025）</title>
<desc id="wbf-eco-028-rural-share-8-zh-d">世界银行农村人口占总人口比重，1960—2025 年五国完整年度序列，共 66 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,62.8 47.8,61.9 53.7,57.7 59.5,56.7 65.4,59.8 71.2,59.1 77.1,58.8 82.9,58.6 88.8,58.3 94.6,58.1 100.5,57.8 106.3,57.6 112.2,57.3 118.0,57.5 123.8,57.4 129.7,57.8 135.5,58.0 141.4,58.2 147.2,59.0 153.1,61.2 158.9,62.1 164.8,63.7 170.6,64.5 176.5,66.8 182.3,69.7 188.2,71.1 194.0,72.9 199.8,74.5 205.7,75.6 211.5,76.4 217.4,76.4 223.2,77.9 229.1,79.0 234.9,80.1 240.8,81.2 246.6,82.3 252.5,85.4 258.3,88.4 264.2,91.4 270.0,94.4 275.8,97.9 281.7,100.5 287.5,103.5 293.4,106.5 299.2,109.1 305.1,111.7 310.9,114.5 316.8,117.8 322.6,120.1 328.5,122.9 334.3,124.8 340.2,130.2 346.0,132.9 351.8,135.8 357.7,138.5 363.5,141.8 369.4,145.0 375.2,147.9 381.1,150.6 386.9,153.1 392.8,154.8 398.6,157.3 404.5,158.4 410.3,159.0 416.2,159.8 422.0,160.8"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,168.4 47.8,169.4 53.7,170.4 59.5,171.4 65.4,172.3 71.2,173.2 77.1,174.0 82.9,174.7 88.8,175.3 94.6,175.6 100.5,175.8 106.3,175.9 112.2,175.9 118.0,176.0 123.8,176.0 129.7,176.0 135.5,176.1 141.4,176.1 147.2,176.2 153.1,176.2 158.9,176.3 164.8,176.5 170.6,176.6 176.5,176.9 182.3,177.2 188.2,177.5 194.0,177.8 199.8,178.2 205.7,178.6 211.5,179.1 217.4,179.5 223.2,180.1 229.1,180.8 234.9,181.7 240.8,182.6 246.6,183.6 252.5,184.5 258.3,185.4 264.2,186.3 270.0,187.0 275.8,187.5 281.7,188.0 287.5,188.5 293.4,189.0 299.2,189.4 305.1,189.9 310.9,190.2 316.8,190.5 322.6,190.8 328.5,190.9 334.3,190.9 340.2,190.9 346.0,190.9 351.8,190.8 357.7,190.8 363.5,190.7 369.4,190.5 375.2,190.3 381.1,190.0 386.9,189.7 392.8,189.5 398.6,189.5 404.5,189.5 410.3,189.6 416.2,189.7 422.0,189.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,154.3 47.8,156.4 53.7,158.4 59.5,160.3 65.4,162.2 71.2,164.0 77.1,165.7 82.9,167.4 88.8,169.1 94.6,170.7 100.5,172.4 106.3,174.1 112.2,176.2 118.0,178.2 123.8,179.8 129.7,180.7 135.5,181.0 141.4,181.1 147.2,181.2 153.1,181.3 158.9,181.4 164.8,181.6 170.6,181.8 176.5,182.0 182.3,182.3 188.2,182.5 194.0,182.8 199.8,183.0 205.7,183.3 211.5,183.6 217.4,183.9 223.2,184.1 229.1,184.4 234.9,184.7 240.8,185.0 246.6,185.3 252.5,185.5 258.3,185.7 264.2,185.9 270.0,186.2 275.8,186.5 281.7,187.7 287.5,190.6 293.4,194.5 299.2,198.6 305.1,202.0 310.9,204.5 316.8,206.8 322.6,209.0 328.5,210.7 334.3,211.8 340.2,212.3 346.0,212.6 351.8,212.9 357.7,213.1 363.5,213.3 369.4,213.5 375.2,213.7 381.1,213.9 386.9,214.1 392.8,214.2 398.6,214.4 404.5,214.6 410.3,214.9 416.2,215.1 422.0,215.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,180.4 47.8,181.4 53.7,182.5 59.5,183.6 65.4,184.7 71.2,185.8 77.1,186.8 82.9,187.6 88.8,188.2 94.6,188.6 100.5,188.7 106.3,188.8 112.2,188.9 118.0,189.0 123.8,189.0 129.7,189.1 135.5,189.1 141.4,189.2 147.2,189.2 153.1,189.2 158.9,189.3 164.8,189.3 170.6,189.3 176.5,189.4 182.3,189.4 188.2,189.4 194.0,189.4 199.8,189.4 205.7,189.5 211.5,189.5 217.4,189.5 223.2,189.5 229.1,189.5 234.9,189.5 240.8,189.5 246.6,189.6 252.5,189.6 258.3,189.6 264.2,189.6 270.0,189.6 275.8,189.7 281.7,189.7 287.5,189.7 293.4,189.7 299.2,189.8 305.1,189.8 310.9,189.9 316.8,189.9 322.6,190.0 328.5,190.0 334.3,190.1 340.2,190.2 346.0,190.3 351.8,190.5 357.7,190.7 363.5,190.9 369.4,191.2 375.2,191.5 381.1,191.9 386.9,192.2 392.8,192.5 398.6,192.9 404.5,193.2 410.3,193.5 416.2,193.7 422.0,194.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,59.0 47.8,59.2 53.7,59.4 59.5,59.7 65.4,60.1 71.2,60.4 77.1,60.8 82.9,61.3 88.8,61.7 94.6,62.2 100.5,62.7 106.3,63.3 112.2,63.9 118.0,64.7 123.8,65.5 129.7,66.4 135.5,67.4 141.4,68.3 147.2,69.2 153.1,70.0 158.9,70.7 164.8,71.3 170.6,71.8 176.5,72.3 182.3,72.7 188.2,73.1 194.0,73.5 199.8,73.9 205.7,74.3 211.5,74.7 217.4,75.1 223.2,75.5 229.1,75.9 234.9,76.3 240.8,76.7 246.6,77.1 252.5,77.6 258.3,78.0 264.2,78.4 270.0,78.9 275.8,79.4 281.7,80.0 287.5,80.5 293.4,81.1 299.2,81.8 305.1,82.5 310.9,83.2 316.8,83.9 322.6,84.7 328.5,85.5 334.3,86.3 340.2,87.0 346.0,87.7 351.8,88.4 357.7,89.0 363.5,89.7 369.4,90.4 375.2,91.0 381.1,91.7 386.9,92.4 392.8,93.0 398.6,93.7 404.5,94.4 410.3,95.0 416.2,95.7 422.0,96.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">89.2 % 总人口</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">1.7 % 总人口</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 8：农村人口占总人口比重：五国（1960—2025）。单位：% 总人口；样本：1960—2025 年5国完整年度序列，共 66 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SP.RUR.TOTL.ZS），见来源[14]；可复算数据表：docs/data-verification/wb-eco-028-rural-share.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-028-population-growth-9-zh-t wbf-eco-028-population-growth-9-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-028-population-growth-9-zh-t">人口年增长率：五国（1961—2025）</title>
<desc id="wbf-eco-028-population-growth-9-zh-d">世界银行人口年增长率，1961—2025 年五国完整年度序列，共 65 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,186.7 47.9,123.9 53.9,68.0 59.8,72.7 65.8,70.6 71.7,56.7 77.6,64.1 83.6,62.7 89.5,58.3 95.4,57.6 101.4,58.1 107.3,68.0 113.3,73.9 119.2,81.3 125.1,91.6 131.1,99.1 137.0,105.4 142.9,106.2 148.9,106.4 154.8,109.1 160.8,108.2 166.7,101.6 172.6,102.6 178.6,107.1 184.5,105.4 190.4,101.1 196.4,97.1 202.3,96.9 208.3,99.6 214.2,101.8 220.1,105.3 226.1,110.1 232.0,112.7 237.9,113.3 243.9,114.8 249.8,116.1 255.8,117.0 261.7,119.2 267.6,122.4 273.6,125.0 279.5,127.1 285.4,129.1 291.4,130.7 297.3,131.7 303.3,131.9 309.2,132.9 315.1,134.1 321.1,134.4 327.0,135.0 332.9,135.4 338.9,133.3 344.8,128.8 350.8,129.2 356.7,130.4 362.6,132.1 368.6,132.4 374.5,131.3 380.4,136.0 386.4,139.8 392.3,143.8 398.3,148.9 404.2,152.4 410.1,155.5 416.1,156.2 422.0,157.8"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,95.3 47.9,99.4 53.9,102.8 59.8,104.5 65.8,109.2 71.7,112.5 77.6,114.7 83.6,117.8 89.5,118.6 95.4,112.1 101.4,108.7 107.3,115.4 113.3,119.3 119.2,120.7 125.1,118.3 131.1,119.5 137.0,117.6 142.9,115.7 148.9,114.2 154.8,119.2 160.8,118.4 166.7,119.4 172.6,120.7 178.6,122.4 184.5,121.7 190.4,120.4 196.4,121.4 202.3,120.9 208.3,119.7 214.2,113.3 220.1,106.3 226.1,104.6 232.0,106.9 237.9,110.0 243.9,111.3 249.8,112.2 255.8,110.8 261.7,112.1 267.6,112.7 273.6,113.9 279.5,118.1 285.4,120.2 291.4,122.6 297.3,120.3 303.3,120.5 309.2,119.0 315.1,119.4 321.1,119.6 327.0,122.0 332.9,123.0 338.9,124.9 344.8,124.7 350.8,126.1 356.7,124.7 362.6,124.7 368.6,125.1 374.5,128.3 380.4,131.9 386.4,134.3 392.3,138.0 398.3,146.6 404.2,132.5 410.1,123.8 416.1,119.1 422.0,134.1"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,121.3 47.9,120.2 53.9,117.3 59.8,116.4 65.8,115.2 71.7,120.7 77.6,116.6 83.6,113.4 89.5,111.3 95.4,112.6 101.4,77.0 107.3,104.1 113.3,103.9 119.2,106.5 125.1,108.5 131.1,115.3 137.0,118.9 142.9,120.9 148.9,123.0 154.8,125.0 160.8,127.1 166.7,128.2 172.6,128.2 178.6,129.8 184.5,130.6 190.4,133.8 196.4,135.5 202.3,137.7 208.3,138.3 214.2,140.6 220.1,138.5 226.1,139.3 232.0,140.9 237.9,142.4 243.9,143.9 249.8,144.2 255.8,143.8 261.7,142.7 267.6,145.7 273.6,146.2 279.5,143.7 285.4,144.0 291.4,144.6 297.3,150.8 303.3,151.6 309.2,149.8 315.1,148.0 321.1,150.3 327.0,152.4 332.9,151.3 338.9,158.3 344.8,157.4 350.8,156.9 356.7,156.5 362.6,155.6 368.6,153.7 374.5,154.8 380.4,156.3 386.4,156.8 392.3,162.0 398.3,167.7 404.2,167.1 410.1,168.6 416.1,166.8 422.0,168.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,125.6 47.9,121.9 53.9,120.3 59.8,124.4 65.8,122.8 71.7,123.4 77.6,136.3 83.6,136.8 89.5,124.9 95.4,140.6 101.4,145.7 107.3,135.6 113.3,141.2 119.2,150.6 125.1,164.7 131.1,166.6 137.0,159.7 142.9,154.9 148.9,150.4 154.8,144.9 160.8,146.7 166.7,155.2 172.6,160.9 178.6,163.8 184.5,159.6 190.4,150.4 196.4,146.7 202.3,138.6 208.3,125.5 214.2,122.5 220.1,127.1 226.1,126.0 232.0,129.5 237.9,140.1 243.9,141.9 249.8,142.1 255.8,147.0 261.7,151.4 267.6,149.7 273.6,147.3 279.5,146.2 285.4,146.2 291.4,150.1 297.3,152.7 303.3,153.9 309.2,155.8 315.1,156.5 321.1,158.5 327.0,160.6 332.9,157.2 338.9,215.3 344.8,145.5 350.8,142.6 356.7,137.7 362.6,122.4 368.6,124.4 374.5,139.2 380.4,141.7 386.4,144.2 392.3,149.2 398.3,150.5 404.2,152.7 410.1,147.5 416.1,142.6 422.0,151.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,70.0 47.9,70.9 53.9,71.8 59.8,71.9 65.8,75.0 71.7,78.8 77.6,78.6 83.6,78.5 89.5,79.7 95.4,76.1 101.4,76.2 107.3,76.9 113.3,75.0 119.2,73.3 125.1,71.2 131.1,71.5 137.0,71.3 142.9,73.3 148.9,72.5 154.8,70.4 160.8,71.6 166.7,72.2 172.6,72.0 178.6,71.8 184.5,72.4 190.4,73.1 196.4,74.0 202.3,75.0 208.3,75.6 214.2,76.3 220.1,77.9 226.1,79.2 232.0,80.2 237.9,82.1 243.9,83.2 249.8,83.7 255.8,84.7 261.7,85.8 267.6,86.9 273.6,87.7 279.5,88.0 285.4,90.0 291.4,92.7 297.3,93.7 303.3,96.2 309.2,98.5 315.1,100.5 321.1,102.8 327.0,102.5 332.9,102.2 338.9,103.5 344.8,105.0 350.8,106.4 356.7,108.8 362.6,111.2 368.6,111.2 374.5,112.2 380.4,114.5 386.4,116.4 392.3,118.7 398.3,123.8 404.2,124.9 410.1,121.8 416.1,121.5 422.0,121.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">3.2 %/年</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.2 %/年</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1961</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 9：人口年增长率：五国（1961—2025）。单位：%/年；样本：1961—2025 年5国完整年度序列，共 65 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SP.POP.GROW），见来源[15]；可复算数据表：docs/data-verification/wb-eco-028-population-growth.csv。</figcaption>
</figure>

## 练习

1. 概念辨别：区分集聚经济与规模经济，各举一个城市例子。
2. 计算或推理：在上例中加入每月 1,500 元的通勤成本，重算两地净优势。
3. 适用条件：说明什么情况下交通改善会推高房价而不是降低通勤成本。
4. 结合《城市区域与空间》：**边界检查。** 列出两个会让本文结论失效的条件，并说明你会用什么数据发现它们。
5. 结合《城市区域与空间》：**比较阅读。** 与同模块的另外一篇主文相比，本文多回答了哪个问题、少回答了哪个？
6. 结合《城市区域与空间》：**决策场景。** 给一个你熟悉的真实场景，写出做决定前必须核对的三项数据和一项反例。
7. **概念复述。** 用不超过三句话解释“集聚经济”，并举一个它不适用的小例子。
8. **机制链。** 把“集聚经济”到“城市经济学”的传导写成三步，指出哪一步最依赖未言明的假设。
9. **回源核对。** 回到来源[1]《GDP (current US$), indicator NY.GDP.MKTP.CD, metadata definition》，找出正文关于“集聚经济”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《城市区域与空间》中哪一个结论需要重写。
10. **图表解读。** 观察图 1“城市区域与空间：三段判断链”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
11. **来源复核（高阶）。** 在《城市区域与空间》中，核心来源[1]《GDP (current US$), indicator NY.GDP.MKTP.CD, metadata definition》（World Bank Data）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：| ECO-005 | 供给需求与均衡 | 先修 |。请结合《城市区域与空间》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 World Bank Data 的《GDP (current US$), indicator NY.GDP.MKTP.CD, metadata definition》（https://data.worldbank.org/indicator/NY.GDP.MKTP.CD，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：| ECO-005 | 供给需求与均衡 | 先修 |。结合本文的核心内容：城市与区域经济学（urban and regional economics）研究经济活动为什么在空间上集中、土地与住房价格怎样形成、交通与公共服务如何改变可达性，以及区域之间的差距如何出现和延续。 作答时还应写出边界或反例：集聚收益的估计要区分“集中带来效率”与“高效率企业选择集中”的选择效应。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-028-01"></div>

<div data-photo="PH-ECO-028-02"></div>

<div data-photo="PH-ECO-028-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] World Bank Data | 国内生产总值是在一个经济领土内、一定核算期内生产货物和服务所得的总收入，属于有明确定义的官方统计口径。 |
| [2] OpenStax | 劳动生产率是单位劳动投入创造的产出价值；人力资本、技术变化与规模经济是其决定因素；人均 GDP 的持续增长依赖生产率提高或互补的资本增加；复合增长可用 GDP 期初值 × (1 + 增长率)^年数 计算。 |
| [3] World Bank Data360 | 城市化通过规模、专业化与创新提高生产率；企业集聚降低采购与匹配成本、促进知识溢出；连通基础设施帮助人们接近机会。 |
| [4] World Bank | 发展可沿密度、距离、分割三个维度理解；集聚经济、迁移与交通成本塑造城市与区域格局；增长在空间上不平衡，政策应改善人们接近机会的条件。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Persons living in urban areas with adequate housing (% of persons living in urban areas with disability i.e. at least a lot of functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Persons living in urban areas with adequate housing (% of persons living in urban areas with any degree of functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Persons living in urban areas with adequate housing (% of persons living in urban areas with no functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Persons living in urban areas with adequate housing (% of persons living in urban areas with none or some degree of functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Account, urban (% age 15+)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国城镇化水平的长期变化；各国城镇定义不同，跨国比较需注意统计口径。 |
| [13] 世界银行 | 用于展示五国人口空间集聚程度的长期变化；全国平均密度掩盖城市与乡村的分布差异，不能替代城市层面的密度与通勤数据。 |
| [14] 世界银行 | 用于展示五国城乡人口结构的长期变化；城乡划分依据各国行政定义，跨国差异部分来自统计口径而非真实居住形态。 |
| [15] 世界银行 | 用于展示五国人口规模变化的长期节奏；人口增长是自然变动与净迁移之和，城市人口增长还取决于城乡迁移与行政区划调整。 |

## 来源

1. World Bank. *GDP (current US$), indicator NY.GDP.MKTP.CD, metadata definition*. World Bank Data. https://data.worldbank.org/indicator/NY.GDP.MKTP.CD（访问日期：2026-10-30）
2. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 20.2 Labor Productivity and Economic Growth*. OpenStax. https://openstax.org/books/principles-economics-3e/pages/20-2-labor-productivity-and-economic-growth（访问日期：2026-10-30）
3. World Bank. *Building Productive Cities for an Urbanizing World*. World Bank Data360. https://data360.worldbank.org/en/atlas/urban-development（访问日期：2026-11-21）
4. World Bank. *World Development Report 2009: Reshaping Economic Geography*. World Bank. https://digitallibrary.un.org/record/1305303/files/WDR2009Eng.pdf（访问日期：2026-11-21）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
7. World Bank. *Persons living in urban areas with adequate housing (% of persons living in urban areas with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_urb>（访问日期：2026-12-19）
8. World Bank. *Persons living in urban areas with adequate housing (% of persons living in urban areas with any degree of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_any_dfcl_urb>（访问日期：2026-12-19）
9. World Bank. *Persons living in urban areas with adequate housing (% of persons living in urban areas with no functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_none_dfcl_urb>（访问日期：2026-12-19）
10. World Bank. *Persons living in urban areas with adequate housing (% of persons living in urban areas with none or some degree of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_nosome_dfcl_urb>（访问日期：2026-12-19）
11. World Bank. *Account, urban (% age 15+) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/account.t.d.10>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator SP.URB.TOTL.IN.ZS: Urban population (% of total population)*. World Bank. <https://data.worldbank.org/indicator/SP.URB.TOTL.IN.ZS>（访问日期：2026-12-21）
13. World Bank. *World Bank Open Data indicator EN.POP.DNST: Population density (people per sq. km of land area)*. World Bank. <https://data.worldbank.org/indicator/EN.POP.DNST>（访问日期：2026-12-21）
14. World Bank. *World Bank Open Data indicator SP.RUR.TOTL.ZS: Rural population (% of total population)*. World Bank. <https://data.worldbank.org/indicator/SP.RUR.TOTL.ZS>（访问日期：2026-12-21）
15. World Bank. *World Bank Open Data indicator SP.POP.GROW: Population growth (annual %)*. World Bank. <https://data.worldbank.org/indicator/SP.POP.GROW>（访问日期：2026-12-21）
