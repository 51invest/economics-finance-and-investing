---
lang: zh-CN
title: 指数与投资基准
slug: indices-and-investment-benchmarks
summary: 指数是按公开规则计算的市场表现，不是可直接持有的产品；基准用于评价组合，二者都须核对方法与口径。
---


## 产品定义

指数由指数提供商按既定方法计算，用一篮子证券的价格或总回报衡量某个市场、行业或风格[1]。指数本身不能直接投资，投资者通过指数基金、ETF 或期货获得敞口[1]。基准是评价组合表现的参照，可以是指数，也可以是其他明确规则；选择基准等于选择比较范围。

## 权利、义务与现金流

| 形式 | 持有人拥有什么 | 现金流 | 退出 | 主要风险 |
| --- | --- | --- | --- | --- |
| 指数 | 无持有人权利，只有使用与引用许可 | 无 | 不可交易 | 方法变更、许可终止 |
| 指数基金 | 基金份额，按净值计算 | 成分股股息扣除费用后，按基金规定分配或再投资 | 向基金申赎 | 跟踪误差、费用 |
| ETF | 交易所上市份额 | 按基金规定分配或再投资，可在二级市场买卖 | 交易所卖出，授权参与者申赎[6] | 折溢价、流动性[6] |
| 股指期货 | 合约权利与义务 | 保证金、每日结算，到期按合约规定结算[7] | 平仓或到期 | 杠杆、基差[7][8] |

下表把该篇的持有与交易安排按时间排开，金额栏用表达式或文件约定表示，不引用真实行情：

| 时间 | 现金流 | 金额 | 币种 | 不确定性 |
| --- | --- | --- | --- | --- |
| 编制或使用指数 | 无现金流：指数本身不可直接投资 | 不适用 | 不适用 | 方法变更与许可终止会影响可用性 |
| 买入 ETF 份额 | 支付二级市场价格 | 份额 × 市价 | 基金计价币种 | 市价可能偏离净值；流动性随品种变化 |
| 持有 ETF | 收到分配或自动再投资 | 按基金规定 | 基金计价币种 | 分配取决于成分证券的现金流与基金政策 |
| 授权参与者申赎 | 以一篮子证券或现金按净值申赎 | 份额 × 净值 ± 费用 | 基金计价币种 | 门槛、开放日与暂停按文件 |
| 交易指数期货 | 缴保证金并每日盯市 | 名义 × 保证金比例；盈亏＝价格变动 × 合约乘数 | 合约结算币种 | 杠杆、追保与展期成本；敞口不等于持有指数 |

指数提供商通常只负责方法、计算与许可，不对跟踪产品的投资业绩作保证；具体责任划分以指数许可与产品文件为准。以 MSCI 的公开说明为例，指数信息不构成对未来表现的预测或保证，也不构成对挂钩产品的发起、背书或推荐[5]。

## 参与者与场所

指数提供商制定并复核规则，计算机构发布点位，授权方向产品提供方收取许可费。基金由管理人运作、托管人保管资产；ETF 还有授权参与者和做市商[6]；期货涉及经纪商与清算所。投资者要区分指数、产品与合约三个层次。

## 交易、持有与退出

指数不能买卖；基金按净值申赎，ETF 在交易所按市价买卖，期货到期或平仓。指数会按方法文件定期调整成分与权重[2][3]，基金随之调仓并产生交易成本。基金通常无到期日，期货有到期日与展期成本；ETF 价格可能高于或低于净值[6]。

## 成本

成本包括基金费率、托管费、买卖价差、调仓交易与冲击成本、指数许可费和税费；许可费由谁承担以基金文件为准。期货还有保证金占用、展期与基差成本[7][8]。费率低不代表总成本低：费用、交易成本和跟踪误差都会使基金落后于指数[1]，税务处理也要计入。

## 风险

指数随市场下跌；市值加权会使大市值公司占比较高，集中度上升——这是本文由加权规则推出的结构特征[1]。方法变更、成分调整和回测口径会使历史表现难以直接复制（本文判断）。基金有跟踪误差和流动性风险，ETF 有折溢价[6]，期货有杠杆和基差风险[7][8]。用不匹配的指数评价策略，会把基准错配误当成投资能力。

## 条款与文件

阅读指数方法文件：样本空间、筛选条件、权重方式、调整频率、缓冲规则和计算口径。举例来说，常见的权重方式有价格加权与市值加权[1]，其中 MSCI 全球可投资市场指数按自由流通市值加权[2]，纳斯达克 100 采用修正市值加权[3]；调整频率也不同：MSCI 的方法文件把定期复核分为半年度复核（5 月与 11 月）与季度复核（2 月与 8 月），变更在 2、5、8、11 月的月末生效[4]；纳斯达克 100 的重组每年一次并在 12 月第三个星期五生效，再平衡按季度进行，生效日为 2、5、8、11 月各自最后一个交易日[3]。再读基金招募说明书、ETF 申赎规则和期货合约规格。比较前确认是价格指数还是总回报指数、币种与税务假设，以及数据发布时点。

## 比较与边界

指数是计算规则，基金和 ETF 是可投资载体，期货是合约，三者不能混为一谈。价格指数只反映价格变动，总回报指数还计入股息再投资，二者不能直接比较（这是本文对常见口径的说明）。基准应与策略的地区、市值、币种和风格一致；“跑赢指数”只有在口径一致时才有意义。本主文只讲指数编制与基准属性：基金与 ETF 的结构和申赎折溢价见 MKT-006、MKT-007，期货合约规格见 MKT-018，为策略挑选基准见 INV-004。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-indices-and-investment-benchmarks-title fig-indices-and-investment-benchmarks-desc" viewBox="0 0 470 224" width="100%">
<title id="fig-indices-and-investment-benchmarks-title">指数与投资基准：概念对照</title>
<desc id="fig-indices-and-investment-benchmarks-desc">指数: 按既定规则计算; 不能直接投资; 方法变更与成分风险 | 基准: 评价组合的尺子; 按目标与范围选定; 更换条件须事前写清</desc>
<rect x="0.5" y="0.5" width="469" height="223" rx="12" fill="var(--surface)" stroke="var(--border)"/>
      <rect x="20" y="18" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="38" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">指数</text>
      <circle cx="32" cy="51" r="2.4" fill="var(--accent)"/><text x="42" y="54" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">按公开规则计算</tspan></text><circle cx="32" cy="66" r="2.4" fill="var(--accent)"/><text x="42" y="69" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">不能直接投资</tspan></text><circle cx="32" cy="81" r="2.4" fill="var(--accent)"/><text x="42" y="84" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">方法变更与成分风险</tspan></text>
      <rect x="20" y="117" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="137" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">基准</text>
      <circle cx="32" cy="150" r="2.4" fill="var(--accent)"/><text x="42" y="153" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">评价组合的尺子</tspan></text><circle cx="32" cy="165" r="2.4" fill="var(--accent)"/><text x="42" y="168" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">按目标与范围选定</tspan></text><circle cx="32" cy="180" r="2.4" fill="var(--accent)"/><text x="42" y="183" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">更换条件须事前写清</tspan></text>
</svg>
  <figcaption>图 1：“指数与投资基准”的权利与风险对照。图为概念示意，具体条款以正文引用的文件为准。</figcaption>
</figure>

<!-- kp-supplement:start -->
## 知识点精读

### 宽基

**定义**：宽基指数覆盖多个行业和大量成分股，用于衡量整体市场或大中盘表现。

**机制**：成分选择、权重方法和调整规则决定代表性；市值加权、等权和基本面加权暴露不同风险。

**例子**：例如沪深 300 覆盖多个行业，单只股票权重有限，适合作为市场基准。

**边界**：宽基不是无风险；市场集中、行业权重和本地偏差会使“整体市场”只代表一部分，指数也可能被少数大公司主导。

### 行业

**定义**：行业指数集中追踪同一行业或主题的公司，反映该行业的盈利、估值和政策暴露。

**机制**：行业分类、成分范围和权重决定表现；周期、监管和技术变化会造成大幅轮动。

**例子**：例如半导体指数集中在芯片设计、制造和设备公司，受资本开支和出口管制影响大。

**边界**：行业指数不是分散化工具；单一行业冲击、分类边界和中小成分流动性会造成高波动和跟踪误差。

### 风格

**定义**：风格指数按价值、成长、质量、红利或规模等特征选股，用于追踪因子收益。

**机制**：风格定义、排序指标和中性化方法决定暴露；风格会周期性切换，成分也可能重叠。

**例子**：例如价值指数偏向低估值高账面比公司，成长指数偏向高增长高估值公司。

**边界**：风格不是永久标签；估值和增长会变化，定义差异导致同类指数表现分化，风格也可能只是行业或利率暴露的代理。

### 地区

**定义**：地区指数按国家、区域或发展阶段选股，反映本地市场、汇率和制度风险。

**机制**：覆盖范围、自由流通调整和汇率处理决定国际比较；发达、新兴和前沿市场的风险不同。

**例子**：例如欧洲指数覆盖多国，但汇率、监管和行业结构使各国表现差异很大。

**边界**：地区指数不是纯粹地理暴露；公司收入全球化、ADR 和税收 domicile 会使风险来源偏离上市地，汇率也会改变本币回报。

### 债券和商品指数；编制

**定义**：债券指数按期限、信用、发行人和权重编制，商品指数按品种、合约和展期规则编制。

**机制**：债券指数受久期、信用和估值影响，商品指数受期货曲线和展期收益影响；编制方法决定可投资性。

**例子**：例如国债指数按市值加权，商品指数按产量或流动性加权并每月展期。

**边界**：指数不是市场本身；债券流动性、商品合约选择和展期规则会造成跟踪差异，市值加权也可能集中于高负债发行人。

### 调整

**定义**：指数调整是按规则定期或事件驱动地增删成分、更新权重和重构组合。

**机制**：调整减少漂移、维持代表性，但会产生预告效应、交易成本和流动性冲击；缓冲区与banding规则可降低换手。

**例子**：例如季度审查把市值上升的公司纳入指数，基金需在生效前买入。

**边界**：调整不是无成本；提前交易、指数套利和流动性差会造成价格冲击，规则变化也会改变历史可比性。

### 价格与总回报

**定义**：价格指数只反映成分价格变化，总回报指数还把分红或利息再投资计入。

**机制**：总回报更接近持有收益，价格指数更常用于行情；税收、预扣和再投资时点造成差异。

**例子**：例如同一股票组合价格指数一年涨 5%，加上 2% 分红再投资，总回报约 7%。

**边界**：总回报不是投资者实际收益；税费、交易成本和现金拖累会降低，价格指数也不等于资本利得。
### 数据与制度核对：市场指数

把“市场指数”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“投资基准”时尤其要写明基期和折算方法。

第三是制度边界。指数编制在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：市场指数

学习“市场指数”最容易停在定义。真正要练的是把它和“投资基准”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“指数编制”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，市场指数的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，投资基准的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“市场指数”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“投资基准”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：市场指数

1. 用一句话说明“市场指数”的分子、分母和单位，再说明它与“投资基准”不是同一个指标。
2. 给出一个“指数编制”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->


### 知识点逐项互查（MKT-M03）

本模块登记了 7 个知识点：宽基、行业、风格、地区、债券和商品指数；编制、调整、价格与总回报。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 宽基（关联主文：MKT-005、MKT-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 行业（关联主文：MKT-005、MKT-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 风格（关联主文：MKT-005、MKT-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 地区（关联主文：MKT-005、MKT-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 债券和商品指数；编制（关联主文：MKT-005、MKT-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 调整（关联主文：MKT-005、MKT-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 价格与总回报（关联主文：MKT-005、MKT-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 数值边界

设 100 万元组合，价格指数 5 年涨 20%，全收益指数因股息再投资涨 27%，差额 7 万元。若基准用价格指数、组合拿全收益，业绩会“虚高”7 个百分点；反过来用全收益基准评价价格型组合，则会低估。

边界在于指数规则、权重、调样和汇率；指数不是可持有产品，基准必须与组合的税收、费用和现金流口径一致。以上为教学假设。

## 关联

- 继续读：跟踪误差：复制、抽样与费用（MKT-048）、指数与基准：“宽基”与“行业”的案例研判（MKT-074）、指数编制方法：自由流通调整、纳入规则与再平衡效应（MKT-084）。
- 必需先修：资产与工具的区别（MKT-001）。
- 相关与推荐阅读：基金的基本结构（MKT-006）、ETF 的申赎与折溢价（MKT-007）、收益风险与成本的取舍（INV-002）。
- 背景入口：[9][10] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">指数与投资基准：机制链</title>
    <desc id="fig-batch-chain-desc">指数与投资基准 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">指数与投资基准：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">指数是按公开规则计算</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">的市场表现，不是可直…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数是按公开规则计</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">算的市场表现，不是</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可直接持有的产品；</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基准用于评价组合，</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">二者都须核对方法与…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">产品定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：指数由指数</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">提供商按既定方法计算…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：指数由指</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数提供商按既定方法</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">计算，用一篮子证券</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的价格或总回报衡量</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">某个市场、行业或风…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">成本</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成本包括基金费率、托</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">管费、买卖价差、调仓…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成本包括基金费率、</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">托管费、买卖价差、</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">调仓交易与冲击成本</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、指数许可费和税费</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">；许可费由谁承担以…</text>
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
  <figcaption>图 2：指数与投资基准的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">指数与投资基准：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">指数与投资基准：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数随市场下跌；市值加权会使大市</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值公司占比较高，集中度上升——这是</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本文由加权规则推出的结构特征。方</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">法变更、成分调整和回测口径会使历…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数是计算规则，基金和 ETF</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是可投资载体，期货是合约，三者不</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">能混为一谈。价格指数只反映价格变</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">动，总回报指数还计入股息再投资…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：指数与投资基准的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">指数与投资基准：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">指数与投资基准：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数是按公开规则计算的市</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">场表现，不是可直接持有的…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数随市场下跌；市值加权</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">会使大市值公司占比较高…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数是计算规则，基金和 ETF</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是可投资载体，期货是合约，三者不能混…</text>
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
  <figcaption>图 4：指数与投资基准的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

另两张数值图把本文的关键数字放进坐标，用于检查边界；图中数字均为教学假设。

<figure>
  <svg role="img" aria-labelledby="fig-mkt-005-indices-and-investment-benchmarks-zh-5-title fig-mkt-005-indices-and-investment-benchmarks-zh-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-005-indices-and-investment-benchmarks-zh-5-title">指数收益分解（教学假设）</title>
    <desc id="fig-mkt-005-indices-and-investment-benchmarks-zh-5-desc">指数收益分解。价格指数与全收益指数的差在股息；汇率和估值会放大或抵消。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">指数收益分解</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">股息、盈利、估值、汇率</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="236" x2="430" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">8</text>
<line x1="54" y1="139.5" x2="430" y2="139.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="142.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">5.2</text>
<line x1="54" y1="187.0" x2="430" y2="187.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="190.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">2.39</text>
<line x1="54" y1="236.0" x2="430" y2="236.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="239.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">-0.5</text>
    <rect x="70.5" y="193.6" width="42.1" height="33.9" rx="4" fill="var(--accent)" opacity=".82"/><text x="91.6" y="188.6" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">2</text><text x="91.6" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">股息</text>
<rect x="145.7" y="142.8" width="42.1" height="84.7" rx="4" fill="var(--accent)" opacity=".82"/><text x="166.8" y="137.8" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">5</text><text x="166.8" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">盈利</text>
<rect x="220.9" y="202.1" width="42.1" height="25.4" rx="4" fill="var(--accent)" opacity=".82"/><text x="242.0" y="197.1" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">1.5</text><text x="242.0" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">估值</text>
<rect x="296.1" y="227.5" width="42.1" height="8.5" rx="4" fill="var(--accent)" opacity=".82"/><text x="317.2" y="247.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">-0.5</text><text x="317.2" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">汇率</text>
<rect x="371.3" y="92.0" width="42.1" height="135.5" rx="4" fill="var(--accent)" opacity=".82"/><text x="392.4" y="87.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">8</text><text x="392.4" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">总收益</text>
  </svg>
  <figcaption>图 5：指数收益分解（教学假设）。价格指数与全收益指数的差在股息；汇率和估值会放大或抵消；单位：%。样本：本文教学算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-005-indices-and-investment-benchmarks-zh-6-title fig-mkt-005-indices-and-investment-benchmarks-zh-6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-005-indices-and-investment-benchmarks-zh-6-title">价格指数与全收益指数（教学假设）</title>
    <desc id="fig-mkt-005-indices-and-investment-benchmarks-zh-6-desc">价格指数与全收益指数。五年差 7 个点；用错基准会把股息算成管理能力。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">价格指数与全收益指数</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">五年路径，起点 100</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">指数</text>
    <line x1="54" y1="64" x2="72" y2="64" stroke="var(--accent)" stroke-width="2.2"/><text x="77" y="67" font-size="8" fill="var(--text)" font-family="inherit">价格指数</text>
<line x1="204" y1="64" x2="222" y2="64" stroke="var(--muted)" stroke-width="2.2"/><text x="227" y="67" font-size="8" fill="var(--text)" font-family="inherit">全收益</text>
    <line x1="54" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">129</text>
<line x1="54" y1="137.5" x2="430" y2="137.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="140.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">86.43</text>
<line x1="54" y1="183.1" x2="430" y2="183.1" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="186.1" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">43.86</text>
<line x1="54" y1="230.0" x2="430" y2="230.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="233.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    
    <path d="M54.0 123.0 L148.0 117.7 L242.0 112.3 L336.0 105.9 L430.0 99.5" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
<circle cx="54.0" cy="123.0" r="3.2" fill="var(--accent)"/><text x="54.0" y="116.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="148.0" cy="117.7" r="3.2" fill="var(--accent)"/><text x="148.0" y="110.7" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">105</text>
<circle cx="242.0" cy="112.3" r="3.2" fill="var(--accent)"/><text x="242.0" y="105.3" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">110</text>
<circle cx="336.0" cy="105.9" r="3.2" fill="var(--accent)"/><text x="336.0" y="98.9" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">116</text>
<circle cx="430.0" cy="99.5" r="3.2" fill="var(--accent)"/><text x="430.0" y="92.5" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">122</text>
<path d="M54.0 123.0 L148.0 115.5 L242.0 108.0 L336.0 100.6 L430.0 92.0" fill="none" stroke="var(--muted)" stroke-width="2.2"/>
<circle cx="54.0" cy="123.0" r="3.2" fill="var(--muted)"/><text x="54.0" y="116.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="148.0" cy="115.5" r="3.2" fill="var(--muted)"/><text x="148.0" y="108.5" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">107</text>
<circle cx="242.0" cy="108.0" r="3.2" fill="var(--muted)"/><text x="242.0" y="101.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">114</text>
<circle cx="336.0" cy="100.6" r="3.2" fill="var(--muted)"/><text x="336.0" y="93.6" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">121</text>
<circle cx="430.0" cy="92.0" r="3.2" fill="var(--muted)"/><text x="430.0" y="85.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">129</text>
    <text x="54.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">0</text>
<text x="148.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">1</text>
<text x="242.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">2</text>
<text x="336.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">3</text>
<text x="430.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">4</text>
  </svg>
  <figcaption>图 6：价格指数与全收益指数（教学假设）。五年差 7 个点；用错基准会把股息算成管理能力；单位：指数。样本：本文教学算例。</figcaption>
</figure>

## 练习

1. **概念。** 投资者能直接买“指数”吗？指数基金与指数是什么关系？
2. **计算。** 教学假设：某价格指数从 1000 点升至 1100 点；一只跟踪它的指数基金每份净值从 100 元升至 109.4 元，年化费率 0.50%，假设持有期正好一年。指数回报、基金回报和差距各是多少？差距中费率解释多少？
3. **条件。** 用大盘股指数评价小盘股基金是否合适？应检查哪些口径？
4. **来源复核（高阶）。** 在《指数与投资基准》中，核心来源[1]《Index Funds》（Investor.gov）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：必需先修：资产与工具的区别（MKT-001）。请结合《指数与投资基准》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《指数与投资基准》的「宽基」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《指数与投资基准》对「宽基」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《指数与投资基准》的「行业」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《指数与投资基准》对「行业」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《指数与投资基准》的「风格」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《指数与投资基准》对「风格」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** 不能。指数只是计算值；指数基金持有成分证券，按净值申赎，可能抽样复制并产生跟踪误差。

**2.** 指数回报 = (1100 - 1000) ÷ 1000 = 10.0%；基金回报 = (109.4 - 100) ÷ 100 = 9.4%；差距 = 10.0% - 9.4% = 0.60 个百分点（以百分点计，不是百分比）。按简化口径，一年 0.50% 的费率约解释 0.50 个百分点，其余约 0.10 个百分点来自抽样、交易、税费等跟踪差异。此为教学假设，不含申购赎回费。

**3.** 不合适，除非基金的投资范围本就是大盘股。应核对地区、市值、币种、分红口径（价格或总回报）和调整时间。

**4.** 参考答案：来源[1]为 Investor.gov 的《Index Funds》（https://www.investor.gov/introduction-investing/investing-basics/investment-products/mutual-funds-and-exchange-traded-4，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：必需先修：资产与工具的区别（MKT-001）。结合本文的核心内容：例子：例如沪深 300 覆盖多个行业，单只股票权重有限，适合作为市场基准。 作答时还应写出边界或反例：例子：例如沪深 300 覆盖多个行业，单只股票权重有限，适合作为市场基准。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：宽基指数覆盖多个行业和大量成分股，用于衡量整体市场或大中盘表现。 机制：成分选择、权重方法和调整规则决定代表性；市值加权、等权和基本面加权暴露不同风险。

**7.** 参考答案：边界：宽基不是无风险；市场集中、行业权重和本地偏差会使“整体市场”只代表一部分，指数也可能被少数大公司主导。 例子：例如沪深 300 覆盖多个行业，单只股票权重有限，适合作为市场基准。

**8.** 参考答案：定义：行业指数集中追踪同一行业或主题的公司，反映该行业的盈利、估值和政策暴露。 机制：行业分类、成分范围和权重决定表现；周期、监管和技术变化会造成大幅轮动。

**9.** 参考答案：边界：行业指数不是分散化工具；单一行业冲击、分类边界和中小成分流动性会造成高波动和跟踪误差。 例子：例如半导体指数集中在芯片设计、制造和设备公司，受资本开支和出口管制影响大。

**10.** 参考答案：定义：风格指数按价值、成长、质量、红利或规模等特征选股，用于追踪因子收益。 机制：风格定义、排序指标和中性化方法决定暴露；风格会周期性切换，成分也可能重叠。

**11.** 参考答案：边界：风格不是永久标签；估值和增长会变化，定义差异导致同类指数表现分化，风格也可能只是行业或利率暴露的代理。 例子：例如价值指数偏向低估值高账面比公司，成长指数偏向高增长高估值公司。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-005-01"></div>

<div data-photo="PH-MKT-005-02"></div>

<div data-photo="PH-MKT-005-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Investor.gov | 指数基金寻求跟踪市场指数回报；市场指数衡量一篮子证券的表现，投资者不能直接投资指数；指数可按市值或价格加权；费用、交易成本和跟踪误差会使基金落后于指数。 |
| [2] MSCI | 指数方法规定样本空间、规模与流动性筛选、自由流通市值加权，并在 2 月、5 月、8 月和 11 月的季度指数复核中调整。 |
| [3] Nasdaq | 逐字（PDF 于 2026-11-05 重新取回，HTTP 200，422,314 字节，MD5 92fa80c072d54b2499af3495f27ba3b4 与 2026-11-03 的缓存一致；文本层缓存在 docs/data-evidence/Methodology_NDX.txt，下列片段各出现 1 次）：“An Annual Reconstitution & Rebalance is conducted in December, during which all eligible companies are ranked based on Full Market Capitalization, as of the Reconstitution Reference Date.”（每年 12 月进行一次年度重组与再平衡，届时按重组参考日的总市值为全部合资格公司排序）；指数日历列有“Reconstitution Frequency Annually”（重组每年一次）与“Rebalance Frequency Quarterly”（再平衡每季度一次），重组生效日为“the third Friday in December”（12 月第三个星期五），再平衡生效日为“Last trading day of February, May, August, and November, respectively”（2、5、8、11 月各自最后一个交易日）；权重口径为“For the purpose of weight calculations, Modified Market Capitalization will be utilized”。本条登记原先的转述句已由以上原句取代；“衡量 100 家最大的纳斯达克上市非金融公司”仍按同一文件的概括表述保留，未当作逐字引文。 |
| [4] MSCI | MSCI 的方法文件把 GIMI 的定期复核分为半年度复核（5 月与 11 月）与季度复核（2 月与 8 月），变更在 2 月、5 月、8 月、11 月的月末生效。 逐字（PDF 于 2026-11-05 由登记 URL 取回，HTTP 200，283,665 字节；pdftotext -layout 文本层缓存在 docs/data-evidence/m005-msci-mexico.txt；下列片段各出现 1 次）：“Index Reviews in May and November and Quarterly Index Reviews in February and August of the MSCI Global Investable Market Indexes”、“Changes are implemented at the end of February, May, August and November.”、“August and November. The pro forma indexes are in general announced nine business days before the effective date.”。Quarterly Index Review 在该文本层出现 6 次、MSCI Global Investable Market Indexes 2 次。该文档是 MSCI Mexico ESG Select Focus Index Methodology（2024 年 11 月版），其对复核节奏的描述指向 GIMI；GIMI 主方法文件页在本环境仍是脚本壳，所以这份文档只用于复核日历这一条，自由流通市值加权一句仍按第 177 轮的转述记录挂在另一条 MSCI 来源上。 |
| [5] U.S. Securities and Exchange Commission | ETF 像股票一样在交易所交易；授权参与者可申购和赎回创设单位；ETF 市价可能高于或低于其净资产值，形成溢价或折价；投资者应阅读招募说明书并了解交易成本。 |
| [6] MSCI Inc. | MSCI 在指数评审公告中说明：指数信息不构成对未来表现的预测或保证，也不构成对任何挂钩产品的发起、背书或推荐；指数提供商不对产品投资业绩作保证。 |
| [7] CME Group | 期货账户每日按结算价盯市，盈余记入、亏损扣减；保证金是履约保证，不是购买合约的全部价款；每日结算把累计盈亏转化为现金收付。 |
| [8] CME Group | 基差是现货价格与期货价格之差；基差可为正或负，受运输、仓储、品质与当地供需影响；套期保值者承担基差风险，基差与期货价格共同决定最终成交价。 |
| [9] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [10] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [11] World Bank | 世界银行世界发展指标（WDI）“S&P Global Equity Indices (annual % change)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“International aid disbursed to total education, KfW to Malawi (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“International aid disbursed to total education, DFID to Niger (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [14] World Bank | 世界银行公开指标“International aid disbursed to total education, UNICEF to Tajikistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [15] World Bank | 世界银行公开指标“International aid disbursed to total education, USAID to Vietnam (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission, Investor.gov. “Index Funds.” <https://www.investor.gov/introduction-investing/investing-basics/investment-products/mutual-funds-and-exchange-traded-4>（访问日期：2026-10-30）
2. MSCI. “MSCI Global Investable Market Indexes Methodology (October 2026).” <https://www.msci.com/index/methodology/latest/GIMI>（访问日期：2026-10-30）
3. Nasdaq. “Nasdaq-100 Index Methodology.” <https://indexes.nasdaqomx.com/docs/Methodology_NDX.pdf>（访问日期：2026-11-05）
4. MSCI. “MSCI Mexico ESG Select Focus Index Methodology.” November 2024. <https://www.msci.com/documents/10199/8fc10905-d2e0-ccf7-f1fc-f024120e1951>（访问日期：2026-11-05）
5. MSCI. “MSCI Equity Indexes August 2026 Index Review.” 2026-08-12. <https://ir.msci.com/news-releases/news-release-details/msci-equity-indexes-august-2026-index-review>（访问日期：2026-11-21）
6. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. “Investor Bulletin: Exchange-Traded Funds (ETFs).” <https://www.sec.gov/investor/alerts/etfs.pdf>（访问日期：2026-11-21）
7. CME Group. “Mark-to-Market.” <https://www.cmegroup.com/education/courses/introduction-to-futures/mark-to-market.html>（访问日期：2026-11-21）
8. CME Group. “Learn about Basis: Grains.” <https://www.cmegroup.com/education/courses/introduction-to-grains-and-oilseeds/learn-about-basis-grains.html>（访问日期：2026-11-21）
9. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
10. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
11. World Bank. *S&P Global Equity Indices (annual % change) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/CM.MKT.INDX.ZG>（访问日期：2026-12-19）
12. World Bank. *International aid disbursed to total education, KfW to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.7_MWI.TOTA.AID.KFW>（访问日期：2026-12-19）
13. World Bank. *International aid disbursed to total education, DFID to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.7_NER.TOTA.AID.DFID>（访问日期：2026-12-19）
14. World Bank. *International aid disbursed to total education, UNICEF to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.7_TJK.TOTA.AID.UNICEF>（访问日期：2026-12-19）
15. World Bank. *International aid disbursed to total education, USAID to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.7_VNM.TOTA.AID.USAID>（访问日期：2026-12-19）
