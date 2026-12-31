---
lang: zh-CN
title: 互换与结构化产品
slug: swaps-and-structured-products
summary: 互换交换的是现金流而非本金，结构化产品把债务工具与衍生条款组合；两者都依赖交易对手、抵押品和发行文件。
---


## 产品定义

互换是双方约定在一段时间内交换现金流的合约，通常以名义本金计算，本金本身不一定交换。利率互换常见为固定与浮动利率交换，货币互换涉及不同货币本金和利息。结构化产品把债务与衍生条款组合，使收益与利率、汇率、股票或指数挂钩。BIS 统计显示，2025 年 6 月末全球 OTC 衍生品名义金额 846 万亿美元，总市场价值 21.8 万亿美元[2]；利率衍生品占名义金额 79%。名义金额不是损失，也不是实际本金。

## 权利、义务与现金流

| 角色 | 权利或义务 | 现金流 | 主要风险与利率方向 |
| --- | --- | --- | --- |
| 固定支付方 | 支付固定、收取浮动 | 净差额 | 对手方信用、利率；利率上行有利、下行不利 |
| 浮动支付方 | 支付浮动、收取固定 | 净差额 | 对手方信用、利率；利率下行有利、上行不利 |
| 票据投资者 | 持有发行人债务 | 本金、条件票息、赎回 | 发行人信用、挂钩资产、流动性 |

下表把该篇的安排按时间排开，金额栏用表达式或文件约定表示，不引用真实行情：

| 时间 | 现金流 | 金额 | 币种 | 不确定性 |
| --- | --- | --- | --- | --- |
| 互换重置日 | 按参考利率重设浮动端 | 名义 ×（浮动利率 − 固定利率）× 期间 | 合约名义币种 | 参考利率与利差在重置时才确定 |
| 固定支付方 | 支付固定、收取浮动，只结算净差额 | 净差额；通常不含本金交换 | 合约名义币种 | 利率方向：上行有利、下行不利；对手方信用 |
| 货币互换 | 交换两种货币的本金与利息 | 本金与利息按两种货币分别计算 | 两种货币 | 汇率变动改变实际敞口；两腿都需履约 |
| 持有结构化票据 | 到期收本金或按条件部分或全部损失 | 面值；条件票息与赎回按发行文件 | 发行币种 | 发行人与挂钩资产风险；发行人信用不等同于标的担保 |
| 提前退出 | 在二级市场卖出或向发行人回售 | 市价 − 买卖价差；或按回售条款 | 交易币种 | 流动性差、价格可显著低于面值；发行人可能不报价 |
| 衍生品清算 | 缴保证金并每日盯市 | 名义 × 保证金比例 | 合约结算币种 | 追保与强平；未清算的 OTC 合约依赖抵押品或信用 |

同一货币、同一支付周期的利率互换通常只按利息净额支付；货币互换可能交换本金。票据到期应付金额可能低于、等于或高于本金[3]，是否保本因此取决于条款；写明保本的票据一般还要求持有人到期持有，并以发行人（及担保人，如有）履约为条件[3]。

## 例子

假设 5 年期利率互换，名义本金 1,000 万美元，固定 4.0%，浮动第一年 3.5%，按年支付，两条腿同日按净额结算。固定腿 10,000,000×4.0%＝400,000 美元，浮动腿 10,000,000×3.5%＝350,000 美元，固定支付方净支付 0.5%，即 50,000 美元；第二年浮动 4.5%（450,000 美元）时，固定支付方净收取 50,000 美元。假设 1 年期票据，本金 100,000 美元，100% 到期保本（以持有到期和发行人履约为条件），参与指数上涨的 50%；指数涨 10% 时赎回 100,000＋50%×10%×100,000＝105,000 美元，指数下跌时赎回 100,000 美元，发行人违约则可能损失全部或部分本金。均为假设，未计费用。

## 保证金与抵押品

清算互换通常要缴纳初始保证金并被追缴变动保证金，OTC 互换通过主协议的信用支持附件约定抵押品与终止净额——这是本文对市场结构的描述，登记的三条来源没有给出这些定义句，具体以清算所规则和主协议附件为准。票据投资者不缴保证金，但承担本文所称的嵌入式杠杆（收益随挂钩资产放大或缩减的结构）、发行费用和二级市场折价。

## 参与者与场所

参与者包括交易商、企业、基金、银行、清算所和监管机构；结构化产品还有发行人、承销商和托管人。标准化互换可集中清算，非标准化以 OTC 为主。

## 交易、持有与退出

互换可持有至到期、提前终止或反向平仓，终止金额按协议计算。票据通常持有至到期，二级市场可能缺乏流动性，提前卖出可能低于本金。

## 成本与风险

价差、融资、抵押品、清算、税费。风险包括市场、信用、流动性、基差、提前终止、复杂性、挂钩资产、发行人违约和监管。

## 条款与文件

互换以主协议、确认书、信用支持附件和清算规则为准；结构化产品以募集说明书、产品补充和风险因素为准。核对名义本金、期限、参考利率、支付频率、保本条款、赎回和费用。

## 比较与边界

| 工具 | 结构 | 本金交换 | 主要风险 |
| --- | --- | --- | --- |
| 利率互换 | 交换利息现金流 | 通常不交换 | 利率、对手方 |
| 货币互换 | 交换不同货币本金和利息 | 通常交换 | 汇率、对手方 |
| 结构化票据 | 债务加衍生条款 | 投资者支付本金 | 发行人信用、挂钩资产、流动性 |

互换是长期、可定制的现金流交换，期货是标准合约；票据不等于持有挂钩资产，也不是存款，保本取决于发行人信用和持有到期。

本文两条口径来自两家监管方：CFTC 的说明把利率互换建立在参考利率之上，例如以固定利率交换浮动利率的支付；SEC EDGAR 上的发行文件写明该结构化票据是 BofA Finance LLC 的无担保优先债务[1][3]。

## 互换与结构化产品的品种谱系

互换和结构化产品不是单一品种。按“交换什么风险、是否交换本金、如何结算、谁是对手方”四问，可以把常见品种分成六组：

| 工具 | 交换或挂钩 | 本金 | 主要风险 |
| --- | --- | --- | --- |
| 利率基差与跨币种互换 | 两个浮动基准；两种货币的利息与本金 | 跨币种通常交换本金 | 基差、汇率、对手方与抵押品[1][5] |
| 总收益与商品互换 | 标的总回报；固定价格与浮动商品价格 | 通常不交换 | 融资、基差、商品品质与地点[1] |
| CDS 与信用指数 | 信用保护；一篮子信用风险 | 不交换 | 信用事件定义、回收、指数基差[4][6][7] |
| 通胀工具 | 固定通胀率与 CPI；TIPS 本金挂钩 CPI | 互换不交换；TIPS 是本金挂钩 | CPI 口径、指数滞后、实际利率[8][9][10] |
| 结构化票据 | 债务加嵌入式期权 | 投资者支付本金 | 发行人信用、挂钩资产、流动性[3][11][12] |
| CFD | 标的价、水平或价值的差价 | 不交换，只交保证金 | 杠杆、强平、经纪商信用[13] |

这张表只做入口，不替代条款。CDS 的保护范围由信用事件定义决定，信用指数还有滚动序列和分层，通胀互换与 TIPS 覆盖的时间段不同，结构化票据的本金保护只在到期且发行人履约时成立；逐项机制与算例见 MKT-037 的“互换与结构化产品的品种谱系”一节[4][6][8][11][13]。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-mkt-020-chain-title fig-mkt-020-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-mkt-020-chain-title">互换与结构化产品：三段判断链</title>
    <desc id="fig-mkt-020-chain-desc">双方：交换的是现金流，不是本金；固定与浮动：按同一参考利率净额结算；抵押与终止：保证金、信用支持与提前终止</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">双方</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">交换的是现金流，不是本金</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">固定与浮动</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">按同一参考利率净额结算</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">抵押与终止</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">保证金、信用支持与提前终止</text>
  </svg>
  <figcaption>图 1：互换与结构化产品的三段判断链——双方 → 固定与浮动 → 抵押与终止。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 图解：两条腿、净额、风险

<figure id="figure-swap-three-layers">
  <svg role="img" aria-labelledby="fig-swap-layers-title fig-swap-layers-desc" viewBox="0 0 380 420" width="100%">
    <title id="fig-swap-layers-title">利率互换的三层解释：两条利息腿、净额结算与信用风险</title>
    <desc id="fig-swap-layers-desc">第一层按名义一千万美元分别计算固定腿四十万和浮动腿三十五万；第二层给出第一年固定方净付五万、第二年浮动升至四点五后固定方净收五万；第三层列出对手方、基差、结构化票据与保本条件。</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">利率互换：两条腿、净额、风险</text>
    <text x="20" y="43" font-size="9" fill="var(--muted)" font-family="inherit">名义 1,000 万美元｜固定 4.0%｜浮动第一年 3.5%、第二年 4.5%</text>
    <rect x="16" y="54" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="70" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">① 两条腿各算各的</text>
    <text x="28" y="90" font-size="8.8" fill="var(--secondary)" font-family="inherit">固定腿：1,000 万 × 4.0% = 400,000 美元</text>
    <text x="28" y="108" font-size="8.8" fill="var(--secondary)" font-family="inherit">浮动腿：1,000 万 × 3.5% = 350,000 美元</text>
    <text x="28" y="128" font-size="8.8" fill="var(--muted)" font-family="inherit">名义本金只用于计息；通常不交换本金</text>
    <rect x="16" y="164" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="180" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">② 只结算净额</text>
    <text x="28" y="201" font-size="8.8" fill="var(--secondary)" font-family="inherit">第 1 年：400,000 − 350,000 = +50,000（固定方付）</text>
    <text x="28" y="220" font-size="8.8" fill="var(--secondary)" font-family="inherit">第 2 年：400,000 − 450,000 = −50,000（固定方收）</text>
    <text x="28" y="241" font-size="8.8" fill="var(--muted)" font-family="inherit">同一笔合约，利率一变，收付方向就反转</text>
    <rect x="16" y="274" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="290" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">③ 风险不在名义</text>
    <text x="28" y="311" font-size="8.6" fill="var(--secondary)" font-family="inherit">对手方违约、抵押品与追加保证金</text>
    <text x="28" y="329" font-size="8.6" fill="var(--secondary)" font-family="inherit">浮动端基准错配 → 基差风险</text>
    <text x="28" y="347" font-size="8.6" fill="var(--secondary)" font-family="inherit">结构化票据：发行人信用 + 挂钩资产 + 流动性</text>
    <text x="28" y="365" font-size="8.6" fill="var(--secondary)" font-family="inherit">保本取决于持有到期与发行人履约，不是存款保险</text>
    <text x="20" y="400" font-size="8.6" fill="var(--muted)" font-family="inherit">图为教学算例；未计费用，假设两条腿同日按净额结算。</text>
  </svg>
  <figcaption>图 2：三层读互换。两条腿分开算：固定 4.0% 是 400,000 美元，浮动 3.5% 是 350,000 美元；结算只看净额：第一年固定方付 50,000，第二年浮动升到 4.5% 后固定方收 50,000。风险不在 1,000 万名义，而在对手方、抵押品、基准错配和票据发行人信用；保本有条件。数字为教学假设。</figcaption>
</figure>

<!-- kp-supplement:start -->
## 知识点精读

### 利率基差和跨币种互换

**定义**：利率互换交换固定与浮动利息，基差互换交换不同浮动基准，跨币种互换交换不同币种的本金和利息。

**机制**：互换定价来自远期曲线、基差、信用和抵押品；跨币种互换还涉及汇率、基差和对手方风险。

**例子**：例如银行用固定对浮动互换对冲债券久期，用跨币种互换把美元负债换成人民币。

**边界**：互换不是无风险套利；基差、抵押品、期限错配和对手方风险会造成损失，非标准条款和流动性也限制退出。

### 总收益与商品互换

**定义**：总收益互换交换资产总收益与融资成本，商品互换交换固定价格与浮动商品价格或指数收益。

**机制**：TRS 让一方获得资产收益而不直接持有，商品互换帮助生产者锁定价格；融资、信用和基差是核心风险。

**例子**：例如对冲基金用 TRS 获得股票组合收益，航空公司用商品互换锁定燃油成本。

**边界**：互换不是直接投资；TRS 有对手方和融资风险，商品互换有基差、流动性和结算风险，场外条款可能隐藏杠杆。

### CDS

**定义**：CDS 是信用违约互换，买方支付保费，卖方在参考实体违约或信用事件时赔付。

**机制**：CDS 利差反映信用风险和流动性，可用于对冲、投机和资本结构套利；参考实体、事件定义和结算方式决定赔付。

**例子**：例如投资者买入 CDS 对冲债券违约，或卖出 CDS 收取保费承担信用风险。

**边界**：CDS 不是保险单；对手方、基差、事件认定和流动性风险会造成损失，裸卖 CDS 有尾部风险，监管和清算规则也重要。

### 信用指数

**定义**：信用指数是跟踪一篮子 CDS 的指数，如 CDX 和 iTraxx，按行业和评级分组。

**机制**：指数利差反映整体信用风险，可交易、分层和对冲；成分、滚动和流动性影响价格，指数基差与单名 CDS 相关。

**例子**：例如投资级 CDX 利差扩大表示市场担忧信用，投资者可买保护或卖保护表达观点。

**边界**：信用指数不是单名信用；成分变化、滚动、流动性和基差会造成偏离，指数对冲不能完全消除个体违约风险，分层也有相关性风险。

### 通胀工具

**定义**：通胀工具包括通胀挂钩债券、通胀互换和盈亏平衡通胀，用于对冲或表达通胀预期。

**机制**：通胀挂钩债券本金和利息随 CPI 调整，实际收益率反映实际回报；通胀互换交换固定与 CPI 挂钩收益，盈亏平衡是名义与实际收益率之差。

**例子**：例如投资者买 TIPS 对冲通胀，或通过通胀互换收取固定、支付 CPI。

**边界**：通胀工具不是完美对冲；CPI 口径、滞后、税收和流动性会造成基差，个人消费篮子不同，极端通胀和通缩也会改变本金调整。

### 结构票据

**定义**：结构票据是嵌入衍生结构的债券，收益与指数、利率、汇率或信用挂钩，常有本金保护、上限或自动赎回。

**机制**：收益由期权组合决定，发行人对冲或承担风险；保本、参与率、障碍和自动赎回条款影响实际回报。

**例子**：例如保本结构票据提供最低本金加指数参与，自动赎回票据在指数上涨到阈值时提前到期。

**边界**：结构票据不是普通债券；条款复杂、流动性差、发行人信用和模型风险高，最高收益常不可实现，费用和机会成本也需考虑。

### CFD 与路径依赖

**定义**：CFD 是差价合约，投资者与经纪商交换标的價格变动，无需持有资产；路径依赖是收益取决于价格经过的路径而非仅终点。

**机制**：CFD 用保证金和融资成本放大暴露，可做多空；路径依赖产品如障碍、自动赎回和累积期权，路径触发会改变收益。

**例子**：例如 CFD 交易指数，支付融资费，价格反向时追保证金；自动赎回票据在路径中触及障碍即提前终止。

**边界**：CFD 不是股票；对手方、保证金、融资和监管风险高，路径依赖产品模型复杂、流动性差，历史模拟可能低估触发概率。
### 数据与制度核对：利率基差与跨币种互换

把“利率基差与跨币种互换”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“总收益与商品互换”时尤其要写明基期和折算方法。

第三是制度边界。信用违约互换与信用指数在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：利率基差与跨币种互换

学习“利率基差与跨币种互换”最容易停在定义。真正要练的是把它和“总收益与商品互换”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“信用违约互换与信用指数”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，利率基差与跨币种互换的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，总收益与商品互换的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“利率基差与跨币种互换”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“总收益与商品互换”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->


### 知识点逐项互查（MKT-M15）

本模块登记了 7 个知识点：利率基差和跨币种互换、总收益与商品互换、CDS、信用指数、通胀工具、结构票据、CFD 与路径依赖。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 利率基差和跨币种互换（关联主文：MKT-020、MKT-037）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 总收益与商品互换（关联主文：MKT-020、MKT-037）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- CDS（关联主文：MKT-020、MKT-037）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 信用指数（关联主文：MKT-020、MKT-037）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 通胀工具（关联主文：MKT-020、MKT-037）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 结构票据（关联主文：MKT-020、MKT-037）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- CFD 与路径依赖（关联主文：MKT-020、MKT-037）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：CDS 与债券基差：信用风险的相对定价（MKT-059）、信用违约互换（CDS）：信用保护、交易对手与基差风险（MKT-086）。
- 必需先修：期货合约与保证金（MKT-018）、期权的权利义务与收益结构（MKT-019）。
- 相关与推荐阅读：期货合约与保证金（MKT-018）、期权的权利义务与收益结构（MKT-019）。
- 背景入口：[14][15] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">互换与结构化产品：机制链</title>
    <desc id="fig-batch-chain-desc">互换与结构化产品 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">互换与结构化产品：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">互换交换的是现金流而</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">非本金，结构化产品把…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">互换交换的是现金流</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">而非本金，结构化产</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">品把债务工具与衍生</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">条款组合；两者都依</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">赖交易对手、抵押品…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">产品定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：互换是双方</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">约定在一段时间内交换…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：互换是双</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">方约定在一段时间内</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交换现金流的合约，</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">通常以名义本金计算</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，本金本身不一定交…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设 5 年期利率互换</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">，名义本金 1,000…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设 5 年期利率互</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">换，名义本金 1,000</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 万美元，固定</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">4.0%，浮动第一年</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">3.5%，按年支付，两…</text>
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
  <figcaption>图 3：互换与结构化产品的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">互换与结构化产品：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">互换与结构化产品：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价差、融资、抵押品、清算、税费。</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">风险包括市场、信用、流动性、基差</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、提前终止、复杂性、挂钩资产、发</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行人违约和监管。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 工具 | 结构 | 本金交换 |</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">主要风险 | | --- | --- | ---</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | | 利率互换 |</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交换利息现金流 | 通常不交换 |…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：互换与结构化产品的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">互换与结构化产品：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">互换与结构化产品：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">互换交换的是现金流而非本</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金，结构化产品把债务工具…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价差、融资、抵押品、清算</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、税费。风险包括市场、信…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 工具 | 结构 | 本金交换 |</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">主要风险 | | --- | --- | --- |…</text>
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
  <figcaption>图 5：互换与结构化产品的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **互换净额。** 名义本金 1,000 万美元，固定 4.0%，浮动 3.5%，固定支付方净支付多少？
2. **方向反转。** 若浮动升至 4.5%，哪一方支付、金额多少？
3. **结构化票据。** 本金 100,000 美元，参与率 50%，指数上涨 10%，赎回多少？若指数下跌 10% 且票据 100% 保本，赎回多少？
4. **保本条件。** 为什么“100% 到期保本”仍可能损失本金？
5. **适用条件。** 什么情况下这场利率互换不该被用来管理久期？写出一条可反驳条件。
6. **来源复核（高阶）。** 在《互换与结构化产品》中，核心来源[1]《Swaps Report Data Dictionary》（U.S. Commodity Futures Trading Commissi…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
7. **跨文综合（高阶）。** 本文「关联」指出：必需先修：期货合约与保证金（MKT-018）、期权的权利义务与收益结构（MKT-019）。请结合《互换与结构化产品》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
8. **要点自测。** 在《互换与结构化产品》的「利率基差和跨币种互换」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《互换与结构化产品》对「利率基差和跨币种互换」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《互换与结构化产品》的「总收益与商品互换」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《互换与结构化产品》对「总收益与商品互换」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** 4.0%－3.5%＝0.5%；0.5%×10,000,000＝50,000 美元，即固定腿 400,000 美元减浮动腿 350,000 美元的净额。假设按年支付、同日净额结算，未计费用。

**2.** 浮动升到 4.5% 时浮动腿为 450,000 美元，浮动支付方净支付 0.5%，即 50,000 美元；固定支付方净收取 50,000 美元。

**3.** 上涨时 100,000＋50%×10%×100,000＝105,000 美元；下跌且保本时赎回 100,000 美元，但以持有到期和发行人履约为条件。均为假设。

**4.** 保本以持有到期和发行人（及担保人）履约为条件；提前卖出、发行人违约或参与条款可能使实际收回低于本金。

**5.** 当对手方信用成本上升、或浮动端与目标久期并不来自同一利率基准时，互换不能可靠地压缩久期，甚至放大风险；可反驳条件例如：用于对冲的浮动端与资产负债的利率重定价基准不一致，或追加保证金要求使持仓成本超过久期收益。

**6.** 参考答案：来源[1]为 U.S. Commodity Futures Trading Commission 的《Swaps Report Data Dictionary》（https://www.cftc.gov/MarketReports/SwapsReports/DataDictionary/index.htm，访问日期 2026-11-05），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**7.** 参考答案：必需先修：期货合约与保证金（MKT-018）、期权的权利义务与收益结构（MKT-019）。结合本文的核心内容：例子：例如银行用固定对浮动互换对冲债券久期，用跨币种互换把美元负债换成人民币。 作答时还应写出边界或反例：例子：例如银行用固定对浮动互换对冲债券久期，用跨币种互换把美元负债换成人民币。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**8.** 参考答案：定义：利率互换交换固定与浮动利息，基差互换交换不同浮动基准，跨币种互换交换不同币种的本金和利息。 机制：互换定价来自远期曲线、基差、信用和抵押品；跨币种互换还涉及汇率、基差和对手方风险。

**9.** 参考答案：边界：互换不是无风险套利；基差、抵押品、期限错配和对手方风险会造成损失，非标准条款和流动性也限制退出。 例子：例如银行用固定对浮动互换对冲债券久期，用跨币种互换把美元负债换成人民币。

**10.** 参考答案：定义：总收益互换交换资产总收益与融资成本，商品互换交换固定价格与浮动商品价格或指数收益。 机制：TRS 让一方获得资产收益而不直接持有，商品互换帮助生产者锁定价格；融资、信用和基差是核心风险。

**11.** 参考答案：边界：互换不是直接投资；TRS 有对手方和融资风险，商品互换有基差、流动性和结算风险，场外条款可能隐藏杠杆。 例子：例如对冲基金用 TRS 获得股票组合收益，航空公司用商品互换锁定燃油成本。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-020-01"></div>

<div data-photo="PH-MKT-020-02"></div>

<div data-photo="PH-MKT-020-03"></div>

<div data-photo="PH-MKT-020-04"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Commodity Futures Trading Commission | 利率互换的标的以参考利率为基础，例如按固定利率与浮动利率交换支付；外汇互换是在特定日期按固定汇率交换两种货币，并在之后的日期反向交换。 覆盖范围注记（2026-11-05 重取，HTTP 200，87,518 字节，缓存 docs/data-evidence/m020-cftc-swapsdd.htm）：去标签文本里 margin 出现 3 次、collateral 5 次，initial／variation／netting 各 0 次，因此本页没有定义清算互换的初始保证金、变动保证金或终止净额，正文不把这些机制算成该页的说法。 同一页也列出总收益互换和其他商品（含商品互换）类别，用于品种谱系表的分类。 |
| [2] Bank for International Settlements | 2025 年 6 月末全球场外衍生品名义金额为 846 万亿美元，总市场价值为 21.8 万亿美元；利率衍生品占名义金额约 79%，外汇衍生品名义金额为 155 万亿美元。 口径注记（2026-11-05 重取，HTTP 200，137,269 字节，缓存 docs/data-evidence/m020-bis-otc.htm）：页面出现总市场价值字样 9 次，但文本层没有关于净额协议或抵押品的说明（各 0 次），因此正文只引用其公布的数值，不判定总市场价值是净额前还是净额后、抵押品前还是抵押品后的口径。 |
| [3] U.S. Securities and Exchange Commission (EDGAR) | 该结构化票据是 BofA Finance LLC 发行的无担保优先票据，由 Bank of America Corporation 担保；付款受发行人及担保人信用风险影响，回报与标的股票或存托凭证表现挂钩，到期金额可能低于、等于或高于本金，且票据通常不在证券交易所上市。 覆盖范围注记（2026-11-05）：本文件写明到期应付金额可能低于、等于或高于本金，正文的三档保本表述以此为依据；该文件未使用“嵌入式杠杆”一词，正文因此把该词标为本文自己的说法。 |
| [4] U.S. Commodity Futures Trading Commission | 信用违约互换、商品互换、货币互换与基差互换的术语定义；本页是术语表，不是具体合约条款，也不提供违约概率或估值。 |
| [5] Bank for International Settlements | 2007 年货币市场动荡期间，非美金融机构用互换市场补美元融资，导致跨币种基差偏离抛补利率平价、流动性受损；本文只用它解释基差来源，不把 2008 年报价当成当前水平。 |
| [6] S&P Global | CDX 是覆盖北美与新兴市场的可交易 CDS 指数族；按 3 月/9 月半年滚动，成分信用事件（破产、未能支付）通过拍卖结算；可交易分层、期权和 first-to-default 篮子。 |
| [7] S&P Global | iTraxx 覆盖欧洲、亚洲、中东与非洲；欧洲基准 125 名等权，Crossover 75 名次级投资级；3/5/7/10 年期限，每半年按流动性确定新序列；亚太通常 5 年。 |
| [8] TreasuryDirect | TIPS 本金随 CPI 升降，票息按调整后本金每半年支付；到期按调整后本金与原本金孰高偿还；通胀调整可能影响联邦税。 |
| [9] Board of Governors of the Federal Reserve System | TIPS 实际收益率与同期限名义收益率之差给出盈亏平衡通胀/通胀补偿；它是投资者通胀预期的一个指标，也可能受风险溢价驱动。 |
| [10] Board of Governors of the Federal Reserve System, Finance and Economics Discussion Series 2023-061 | 通胀互换是场外衍生品，买方付固定、收取实际通胀，到期净额结算；固定费率可含保险/风险溢价；浮动腿挂钩非季调 CPI，指数滞后 3 个月，覆盖 t−3 到 t+9。 |
| [11] U.S. Securities and Exchange Commission | 结构化票据由债券与嵌入式衍生品组成，回报挂钩指数、股票、利率、商品或汇率；本金保护受发行人信用风险约束；发行价可能高于估计价值；参与率、上限、敲入、赎回与流动性条款会改变赔付。 |
| [12] FINRA | FINRA 2026 年对非保本 worst-of 结构化票据的集中度与监管实践开展审查；worst-of 赔付取决于一篮子中表现最差的参考资产，集中持有会放大损失。 |
| [13] European Securities and Markets Authority | ESMA 的 CFD 定义：除期权、期货、互换和远期利率协议外，给持有人标的价/水平/价值多空暴露、现金结算的衍生品；杠杆上限按标的波动性从 30:1 到 2:1，并限制激励、负余额保护等。 |
| [14] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [15] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [16] World Bank | 世界银行世界发展指标（WDI）“Net financial flows, IBRD (NFL, current US$)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [17] World Bank | 世界银行公开指标“Realization of national assessments (yes=1, no=0, see notes if available)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [18] World Bank | 世界银行公开指标“Administration of oral reading fluency tests (yes=1, no=0, see notes if available)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [19] World Bank | 世界银行公开指标“Binding coverage, manufactured products (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [20] World Bank | 世界银行公开指标“Tariff rate, applied, weighted mean, manufactured products (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Commodity Futures Trading Commission. “Swaps Report Data Dictionary.” <https://www.cftc.gov/MarketReports/SwapsReports/DataDictionary/index.htm>（访问日期：2026-11-05）
2. Bank for International Settlements. “OTC derivatives statistics at end-June 2025.” <https://www.bis.org/publ/otc_hy2512.htm>（访问日期：2026-11-05）
3. BofA Finance LLC; Bank of America Corporation. “Notes Linked to One or More Common Equity Securities (424B2 product supplement).” U.S. Securities and Exchange Commission, EDGAR. <https://www.sec.gov/Archives/edgar/data/1682472/000119312522315468/d427660d424b2.htm>（访问日期：2026-10-30）
4. U.S. Commodity Futures Trading Commission. *CFTC Glossary*. U.S. Commodity Futures Trading Commission. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.cftc.gov/LearnAndProtect/EducationCenter/CFTCGlossary/index.htm>（访问日期：2026-11-24）
5. Naohiko Baba; Frank Packer; Teppei Nagano. *The spillover of money market turbulence to FX swap and cross-currency swap markets*. Bank for International Settlements. BIS terms: non-commercial download, display and redistribution allowed with attribution. <https://www.bis.org/publ/qtrpdf/r_qt0803h.pdf>（访问日期：2026-11-24）
6. S&P Dow Jones Indices. *CDX: Tradable CDS Indices*. S&P Global. © 2026 S&P Global. All rights reserved. Linked summary only.. <https://www.spglobal.com/spdji/en/indices/products/markit-cdx.html>（访问日期：2026-11-24）
7. S&P Dow Jones Indices. *iTraxx: Tradable CDS Indices*. S&P Global. © 2026 S&P Global. All rights reserved. Linked summary only.. <https://www.spglobal.com/spdji/en/indices/products/markit-itraxx.html>（访问日期：2026-11-24）
8. U.S. Department of the Treasury. *Treasury Inflation-Protected Securities (TIPS)*. TreasuryDirect. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.treasurydirect.gov/marketable-securities/tips/>（访问日期：2026-11-24）
9. Board of Governors of the Federal Reserve System. *TIPS Yield Curve and Inflation Compensation*. Board of Governors of the Federal Reserve System. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.federalreserve.gov/data/tips-yield-curve-and-inflation-compensation.htm>（访问日期：2026-11-24）
10. Anthony M. Diercks; Colin Campbell; Steve Sharpe; Daniel Soques. *The Swaps Strike Back: Evaluating Expectations of One-Year Inflation*. Board of Governors of the Federal Reserve System, Finance and Economics Discussion Series 2023-061. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.federalreserve.gov/econres/feds/files/2023061pap.pdf>（访问日期：2026-11-24）
11. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. *Investor Bulletin: Structured Notes*. U.S. Securities and Exchange Commission. U.S. public information; copying and further distribution allowed. <https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_structurednotes>（访问日期：2026-11-24）
12. FINRA. *FINRA Announces Review of Higher-Risk Structured Products*. FINRA. © 2026 FINRA. All rights reserved. Linked summary only.. <https://www.finra.org/media-center/newsreleases/2026/finra-announces-review-higher-risk-structured-products>（访问日期：2026-11-24）
13. European Securities and Markets Authority. *Additional information on the agreed product intervention measures relating to contracts for differences and binary options*. European Securities and Markets Authority. © European Securities and Markets Authority. Cited and linked only; no reproduction.. <https://www.esma.europa.eu/sites/default/files/library/esma35-43-1000_additional_information_on_the_agreed_product_intervention_measures_relating_to_contracts_for_differences_and_binary_options.pdf>（访问日期：2026-11-24）
14. U.S. Commodity Futures Trading Commission. “Commitments of Traders reports.” <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）

15. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
16. World Bank. *Net financial flows, IBRD (NFL, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.MIBR.CD>（访问日期：2026-12-19）
17. World Bank. *Realization of national assessments (yes=1, no=0, see notes if available) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3_NATIONAL.ASSESSMENTS>（访问日期：2026-12-19）
18. World Bank. *Administration of oral reading fluency tests (yes=1, no=0, see notes if available) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.4_ORAL.READING.TEST>（访问日期：2026-12-19）
19. World Bank. *Binding coverage, manufactured products (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.TAX.MANF.BC.ZS>（访问日期：2026-12-19）
20. World Bank. *Tariff rate, applied, weighted mean, manufactured products (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.TAX.MANF.WM.AR.ZS>（访问日期：2026-12-19）
