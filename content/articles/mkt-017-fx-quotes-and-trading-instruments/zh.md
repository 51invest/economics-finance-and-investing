---
lang: zh-CN
title: 外汇报价与交易工具
slug: fx-quotes-and-trading-instruments
summary: 外汇以货币对报价；即期、远期、掉期、期货和期权对应不同的权利、现金流、保证金与对手方风险。
---


## 产品定义

外汇交易是把一种货币兑换成另一种货币，以货币对报价：示例报价 EUR/USD＝1.1000 表示 1 欧元兑 1.1000 美元，前者为基础货币（base currency），后者为报价货币（quote currency）。这里的“基础货币”只是货币对的计价基准，与 FIN-005 中央银行投放的基础货币（monetary base）同名异义；示例汇率也不是实时报价：它是便于手算的整数教学报价，而本站获准的 EUR_USD 月度序列在 2026 年 9 月的观测值为 1.1513（发布在本站 CHART-007 图表页），两者不是同一件事。即期、远期、掉期、货币互换、期货和期权都是汇率工具，结构不同。BIS 2025 年 4 月调查显示，场外外汇日均成交约 9.6 万亿美元；即期约 31%、直接远期约 19%、外汇掉期约 42%、货币互换约 2%、期权约 7%（比例为四舍五入，合计略超 100%）[2]。

## 权利、义务与现金流

| 工具 | 买方或持有人获得什么 | 现金流与保证金 | 主要对手方 |
| --- | --- | --- | --- |
| 即期 | 按成交汇率兑换货币 | 全额支付；通常 T+2 | 银行、做市商 |
| 远期 | 按约定汇率未来交割 | 到期全额交割；可能有抵押品 | OTC 对手 |
| 外汇掉期 | 近端与远端反向交换 | 两笔本金交换；用于融资与展期 | 银行、企业 |
| 外汇期货 | 按交易所规则买卖标准合约 | 初始保证金、每日盯市、追保 | 交易所与清算所 |
| 外汇期权 | 按行权价买卖货币的权利 | 买方付权利金；卖方承担履约义务 | 交易所或 OTC 对手 |

下表把该篇的安排按时间排开，金额栏用表达式或文件约定表示，不引用真实行情：

| 时间 | 现金流 | 金额 | 币种 | 不确定性 |
| --- | --- | --- | --- | --- |
| 即期成交 | 按约定汇率兑换两种货币 | 名义额 × 报价汇率 | 基础货币与报价货币 | 通常 T+2 交割，期间汇率变动；全额支付义务 |
| 签远期合约 | 到期按约定价兑换 | 名义额 × 远期汇率 | 基础货币与报价货币 | 对手方信用与保证金或授信安排；到期必须履约 |
| 做外汇掉期 | 近端与远端反向交换本金 | 两笔本金交换（近端即期、远端远期） | 两种货币 | 展期成本由利差决定；两腿都承担对手方风险 |
| 买入外汇期权 | 付权利金，取得按行权价买卖的权利 | 权利金；行权时按行权价兑换 | 报价货币 | 最大损失为权利金；不履约则期权作废 |
| 卖出外汇期权 | 收权利金，承担履约义务 | 收到权利金；被行权时按行权价兑换 | 报价货币 | 未对冲时亏损可远超权利金 |
| 交易所外汇期货 | 缴保证金并每日盯市 | 名义 × 保证金比例；盈亏＝汇率变动 × 合约乘数 | 合约结算货币 | 追保与强平；与 OTC 远期的规则不同 |

以 ICE 美元指数期货为例：一份合约为 1,000 美元乘以指数，0.010 点＝10 美元，最小变动 0.005 点＝5 美元；合约月份为 3、6、9、12 月，最后交易日为结算前第二个交易日东部时间 10:16[3]。指数非单一货币对。

## 报价、点差与参与者

多数货币对以 0.0001 为 1 个点（pip），以两位小数报价的货币对（如日元相关报价）以 0.01 为 1 个点。买卖价差是点差，零售报价可能含佣金或加价。参与者包括银行、做市商、企业、基金、经纪商、交易所和清算机构；银行间以 OTC 为主，期货和期权在交易所交易。

同一货币对的两种标价互为倒数：示例报价 EUR/USD = 1.1000 说的是 1 欧元兑 1.1000 美元；若换成“1 美元兑多少欧元”来读，就是 1 ÷ 1.1000 ≈ 0.9091 欧元。哪种叫直接标价、哪种叫间接标价，取决于把哪一种货币当作本币：同一个数字，对以美元为本币的读者是直接标价，对以欧元为本币的读者就是间接标价（这一层的说法属本文口径整理）。倒数换算只改变价格的呈现形式，不改变点差、费用和对手方结构，也不能用来判断谁“更便宜”。

## 交易、持有与退出

即期在结算日全额支付；远期可到期交割、提前平仓或展期；掉期通过近端和远端两笔交换融资与展期；期货通常平仓或展期，也可交割；期权可平仓、行权或到期作废。零售外汇常见滚动展期和隔夜利息，规则随辖区变化。即期的 T+2 结算、展期与隔夜利息这三处是本文对市场惯例的描述：本篇登记的三条来源没有逐条给出（CFTC 页面只讲风险与保证金，BIS 页面只给成交额与工具占比，ICE 页面只给该合约自身的最后交易日与结算安排），具体结算日与计息规则以账户协议和交易所规则为准。

## 成本与风险

成本包括点差、佣金、隔夜利息、保证金占用和税费。风险包括汇率反向变动、杠杆、流动性、结算时差、交易对手违约、监管和跨境资金限制。CFTC 提示，保证金交易可能使投资者承担远超入金的损失，外汇市场波动大、风险高[1]。期货每日盯市并可能追保；OTC 远期和掉期的信用风险取决于对手方与抵押安排。

## 条款与文件

OTC 交易使用主协议与确认书，约定结算日、汇率、名义本金、抵押品和终止条款；期货与期权以交易所合约规格、保证金和清算规则为准；零售账户还需核对牌照与客户资金隔离。

## 比较与边界

| 工具 | 法律权利 | 现金流 | 主要风险 |
| --- | --- | --- | --- |
| 即期 | 即时兑换 | 全额支付 | 结算、流动性 |
| 远期 | 到期兑换的合约权利 | 到期交割 | 对手方、信用 |
| 期货 | 标准化合约权利义务 | 保证金、盯市 | 杠杆、追保、基差 |
| 期权 | 买方权利、卖方义务 | 权利金、行权 | 买方最多损失权利金；未对冲的卖方亏损可远超权利金 |

外汇期货标准化、集中清算；零售外汇多为 OTC，依赖交易对手。美元指数不等于单一货币对汇率。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fx-quotes-and-trading-instruments-title fig-fx-quotes-and-trading-instruments-desc" viewBox="0 0 470 323" width="100%">
<title id="fig-fx-quotes-and-trading-instruments-title">外汇报价与交易工具：概念对照</title>
<desc id="fig-fx-quotes-and-trading-instruments-desc">即期: 立即交割; 全额本金; 结算与对手方风险 | 远期: 约定未来交割; 锁定价格，存在信用敞口; 对手方与流动性风险 | 期权: 支付权利金获得权利; 买方没有履约义务; 权利金、波动率与保证金风险</desc>
<rect x="0.5" y="0.5" width="469" height="322" rx="12" fill="var(--surface)" stroke="var(--border)"/>
      <rect x="20" y="18" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="38" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">即期</text>
      <circle cx="32" cy="51" r="2.4" fill="var(--accent)"/><text x="42" y="54" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">立即交割</tspan></text><circle cx="32" cy="66" r="2.4" fill="var(--accent)"/><text x="42" y="69" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">全额本金</tspan></text><circle cx="32" cy="81" r="2.4" fill="var(--accent)"/><text x="42" y="84" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">结算与对手方风险</tspan></text>
      <rect x="20" y="117" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="137" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">远期</text>
      <circle cx="32" cy="150" r="2.4" fill="var(--accent)"/><text x="42" y="153" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">约定未来交割</tspan></text><circle cx="32" cy="165" r="2.4" fill="var(--accent)"/><text x="42" y="168" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">锁定价格，存在信用敞口</tspan></text><circle cx="32" cy="180" r="2.4" fill="var(--accent)"/><text x="42" y="183" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">对手方与流动性风险</tspan></text>
      <rect x="20" y="216" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="236" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">期权</text>
      <circle cx="32" cy="249" r="2.4" fill="var(--accent)"/><text x="42" y="252" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">支付权利金获得权利</tspan></text><circle cx="32" cy="264" r="2.4" fill="var(--accent)"/><text x="42" y="267" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">买方没有履约义务</tspan></text><circle cx="32" cy="279" r="2.4" fill="var(--accent)"/><text x="42" y="282" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">权利金、波动率与保证金风险</tspan></text>
</svg>
  <figcaption>图 1：“外汇报价与交易工具”中即期、远期与期权的特征对照。图为概念示意，具体条款以正文引用的文件为准。</figcaption>
</figure>

## 图解：100 个点，吃掉多少保证金

<figure id="figure-fx-pnl-chain">
  <svg role="img" aria-labelledby="fig-fx-pnl-title fig-fx-pnl-desc" viewBox="0 0 380 320" width="100%">
    <title id="fig-fx-pnl-title">EUR/USD 下跌一百点对保证金的影响</title>
    <desc id="fig-fx-pnl-desc">EUR/USD 从 1.1000 跌到 1.0900，一百个点；买入十万欧元，名义价值十一万美元，一个点十美元，损失一千美元；保证金百分之五为五千五百美元，损失占保证金百分之十八点二。</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">100 个点，吃掉多少保证金</text>
    <text x="20" y="43" font-size="9.5" fill="var(--muted)" font-family="inherit">EUR/USD 1.1000｜买入 100,000 欧元｜保证金 5%</text>
    <text x="60" y="58" font-size="9.2" fill="var(--muted)" font-family="inherit">出场 1.0900</text>
    <text x="340" y="58" font-size="9.2" fill="var(--muted)" text-anchor="end" font-family="inherit">入场 1.1000</text>
    <line x1="60" y1="72" x2="340" y2="72" stroke="var(--gold)" stroke-width="1.2"/>
    <path d="M60 72 L67 68 M60 72 L67 76" fill="none" stroke="var(--gold)" stroke-width="1.2"/>
    <path d="M340 72 L333 68 M340 72 L333 76" fill="none" stroke="var(--gold)" stroke-width="1.2"/>
    <circle cx="60" cy="72" r="3" fill="var(--down)"/>
    <circle cx="340" cy="72" r="3" fill="var(--accent)"/>
    <text x="190" y="94" font-size="9.2" fill="var(--gold)" text-anchor="middle" font-family="inherit">−0.0100＝100 个点</text>
    <line x1="40" y1="112" x2="340" y2="112" stroke="var(--border)" stroke-width="1.2"/>
    <line x1="60" y1="64" x2="60" y2="112" stroke="var(--down)" stroke-width="1" stroke-dasharray="3 3"/>
    <line x1="340" y1="64" x2="340" y2="112" stroke="var(--accent)" stroke-width="1" stroke-dasharray="3 3"/>
    <g fill="var(--muted)" font-size="8.8" text-anchor="middle" font-family="inherit">
      <text x="60" y="130">1.0900</text>
      <text x="115" y="130">1.0925</text>
      <text x="190" y="130">1.0950</text>
      <text x="265" y="130">1.0975</text>
      <text x="340" y="130">1.1000</text>
    </g>
    <rect x="40" y="165" width="300" height="22" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="165" width="54.5" height="22" fill="var(--down)" opacity="0.62"/>
    <text x="40" y="157" font-size="9.2" fill="var(--muted)" font-family="inherit">保证金 5,500 USD</text>
    <text x="340" y="157" font-size="9.2" fill="var(--muted)" text-anchor="end" font-family="inherit">损失 1,000（18.2%）</text>
    <line x1="94.5" y1="160" x2="94.5" y2="192" stroke="var(--text)" stroke-width="1" stroke-dasharray="2 3"/>
    <text x="100" y="181" font-size="8.8" fill="var(--down)" font-family="inherit">18.2%</text>
    <text x="20" y="238" font-size="9.2" fill="var(--muted)" font-family="inherit">1 个点 = 0.0001 → 10 USD（按 100,000 欧元计）</text>
    <text x="20" y="258" font-size="9.2" fill="var(--muted)" font-family="inherit">100 个点 → 1,000 USD；保证金 = 110,000 × 5% = 5,500 USD</text>
    <text x="20" y="282" font-size="9" fill="var(--muted)" font-family="inherit">未计点差、佣金与隔夜利息；示例报价不是实时汇率。</text>
  </svg>
  <figcaption>图 2：EUR/USD 从 1.1000 跌到 1.0900，是 100 个点。买入 100,000 欧元的名义价值为 110,000 美元；1 个点值 10 美元，100 个点损失 1,000 美元。5% 保证金为 5,500 美元，损失占保证金约 18.2%。数字为教学报价，未计费用。</figcaption>
</figure>

<!-- kp-supplement:start -->
## 知识点精读

### 即期

**定义**：即期外汇交易是约定在近两个营业日内交割的货币交换，价格是即期汇率。

**机制**：即期汇率由利差、贸易流、资本流动和预期决定；报价分买入价、卖出价和中间价。

**例子**：例如企业今天按即期汇率把美元换成人民币，两个工作日后交割。

**边界**：即期不是现金即时到手；交割时点、结算风险和流动性会影响实际成本，报价点差在压力下扩大。

### 交叉报价

**定义**：交叉报价是不通过美元而直接计算两种非美元货币之间的汇率，通常由各自对美元的汇率推导。

**机制**：交叉汇率应满足三角套利一致；报价点差、流动性和交易习惯决定直接交叉盘的可用性。

**例子**：例如欧元兑日元可由欧元兑美元和美元兑日元相乘得到，偏离会触发三角套利。

**边界**：交叉报价不是独立价格；美元流动性和各币种点差会影响合成汇率，直接交叉盘可能更贵或更薄。

### 远期

**定义**：远期外汇合约约定未来某日按固定汇率交换货币，用于锁定汇率风险。

**机制**：远期汇率由即期和利差决定，接近利率平价；可交割与不可交割、期限和对手方信用不同。

**例子**：例如出口商锁定六个月后美元收款的人民币汇率，避免美元贬值损失。

**边界**：远期不是免费保险；锁定后放弃有利变动，远期点数反映利差但可能有基差和信用风险，对手方违约也需考虑。

### NDF

**定义**：NDF 是无本金交割的远期外汇合约，按约定汇率与定盘汇率之差以本币或美元现金结算。

**机制**：NDF 常用于资本管制或不可自由兑换货币，报价反映离岸预期、利差和管制风险。

**例子**：例如企业用美元结算的 NDF 对冲人民币汇率，到期只支付差额，不实际交割人民币。

**边界**：NDF 不是现货替代；定盘价、结算币种、管制和对手方风险会造成基差，流动性也可能集中于少数期限。

### 外汇掉期

**定义**：外汇掉期是在即期买入一种货币的同时，用远期卖出同种货币，或反向操作，本质是短期外汇融资。

**机制**：掉期点由利差和期限决定，常用于滚动美元流动性、管理现金和套利；近端与远端同时成交。

**例子**：例如银行即期买入美元、一个月远期卖出美元，向对手方融出人民币换取短期美元。

**边界**：掉期不是 outright 远期；它同时锁定近端和远端，基差、抵押和滚动风险会影响成本，不能单独用来对冲长期敞口。

### 货币互换

**定义**：货币互换是双方交换不同货币的本金和利息流，期限较长，常用于资产负债和跨境融资对冲。

**机制**：互换包含本金交换和两端利息，基差反映两种货币融资供需；交易对手和抵押品风险重要。

**例子**：例如企业发行美元债，用货币互换换成人民币并锁定利息，到期换回美元。

**边界**：货币互换不是简单远期；本金、利息和基差结构复杂，提前终止、信用和监管资本会影响成本。

### 外汇期货期权

**定义**：外汇期货是交易所标准化的未来货币交割合约，外汇期权是买入或卖出货币的权利。

**机制**：期货有保证金、每日盯市和到期交割，期权有权利金、波动率和时间衰减；交易所清算降低对手方风险。

**例子**：例如出口商买入美元看跌期权，若美元下跌可行使，若上涨只损失权利金。

**边界**：期货期权不是万能对冲；基差、保证金追缴、流动性和期权定价偏差会造成损失，标准合约也不一定匹配现金流。

### 在岸离岸与交割

**定义**：在岸市场受本地监管和结算规则约束，离岸市场在境外交易同一货币；交割是实际交换货币或现金结算。

**机制**：在岸与离岸汇率可能因管制、流动性和参与者不同而分化；可交割与不可交割合约处理不同。

**例子**：例如 CNH 与 CNY 在资本管制或风险事件时出现价差，企业需选择可交割的渠道。

**边界**：在岸离岸不是同一市场；套利受管制和结算限制，交割地点、法律和时区会造成风险，价差也可能持续。
### 数据与制度核对：外汇报价

把“外汇报价”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“即期与远期”时尤其要写明基期和折算方法。

第三是制度边界。外汇期货在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：外汇报价

学习“外汇报价”最容易停在定义。真正要练的是把它和“即期与远期”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“外汇期货”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，外汇报价的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，即期与远期的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“外汇报价”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“即期与远期”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->


### 知识点逐项互查（MKT-M12）

本模块登记了 8 个知识点：即期、交叉报价、远期、NDF、外汇掉期、货币互换、外汇期货期权、在岸离岸与交割。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 即期（关联主文：MKT-017、MKT-033）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 交叉报价（关联主文：MKT-017、MKT-033）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 远期（关联主文：MKT-017、MKT-033）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- NDF（关联主文：MKT-017、MKT-033）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 外汇掉期（关联主文：MKT-017、MKT-033）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 货币互换（关联主文：MKT-017、MKT-033）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 外汇期货期权（关联主文：MKT-017、MKT-033）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 在岸离岸与交割（关联主文：MKT-017、MKT-033）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：购买力平价、实际汇率与利差交易：三层检验与失效条件（MKT-079）、外汇期权与波动率微笑：执行价、偏度与尾部风险（MKT-081）、外汇套息、对冲成本与利率平价偏离（MKT-100）。
- 必需先修：资产与工具的区别（MKT-001）。
- 相关与推荐阅读：资产与工具的区别（MKT-001）、期货合约与保证金（MKT-018）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">外汇报价与交易工具：机制链</title>
    <desc id="fig-batch-chain-desc">外汇报价与交易工具 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">外汇报价与交易工具：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">外汇以货币对报价；即</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">期、远期、掉期、期货…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">外汇以货币对报价；</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">即期、远期、掉期、</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期货和期权对应不同</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的权利、现金流、保</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">证金与对手方风险。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">产品定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：外汇交易是</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">把一种货币兑换成另一…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：外汇交易</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是把一种货币兑换成</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">另一种货币，以货币</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">对报价：示例报价</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">EUR/USD＝1.1000…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">成本与风险</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成本包括点差、佣金、</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">隔夜利息、保证金占用…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成本包括点差、佣金</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、隔夜利息、保证金</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">占用和税费。风险包</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">括汇率反向变动、杠</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">杆、流动性、结算时…</text>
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
  <figcaption>图 3：外汇报价与交易工具的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">外汇报价与交易工具：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">外汇报价与交易工具：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成本包括点差、佣金、隔夜利息、保</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">证金占用和税费。风险包括汇率反向</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">变动、杠杆、流动性、结算时差、交</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">易对手违约、监管和跨境资金限制。…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 工具 | 法律权利 | 现金流 |</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">主要风险 | | --- | --- | ---</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | | 即期 | 即时兑换 |</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">全额支付 | 结算、流动性…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：外汇报价与交易工具的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">外汇报价与交易工具：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">外汇报价与交易工具：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">外汇以货币对报价；即期、</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">远期、掉期、期货和期权对…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成本包括点差、佣金、隔夜</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">利息、保证金占用和税费。…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 工具 | 法律权利 | 现金流 |</text>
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
  <figcaption>图 5：外汇报价与交易工具的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-mkt-017-fx-6-zh-t wbf-mkt-017-fx-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-mkt-017-fx-6-zh-t">官方汇率（本币/美元，年均）：五国（2000—2025）</title>
<desc id="wbf-mkt-017-fx-6-zh-d">世界银行官方汇率年度均值（本币/美元）；2000—2025 年五国完整年度观测，共 26 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.6 57.2,214.6 72.4,214.6 87.6,214.6 102.8,214.6 118.0,214.6 133.2,214.6 148.4,214.6 163.6,214.7 178.8,214.7 194.0,214.7 209.2,214.8 224.4,214.8 239.6,214.8 254.8,214.8 270.0,214.8 285.2,214.8 300.4,214.7 315.6,214.8 330.8,214.7 346.0,214.7 361.2,214.8 376.4,214.7 391.6,214.7 406.8,214.7 422.0,214.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,203.5 57.2,201.9 72.4,201.5 87.6,202.6 102.8,203.4 118.0,203.2 133.2,202.5 148.4,202.4 163.6,204.0 178.8,205.1 194.0,205.7 209.2,206.6 224.4,206.6 239.6,204.6 254.8,203.7 270.0,202.0 285.2,203.4 300.4,203.0 315.6,203.2 330.8,203.3 346.0,203.6 361.2,203.2 376.4,200.8 391.6,199.8 406.8,198.6 422.0,198.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,210.5 57.2,210.2 72.4,210.1 87.6,210.3 102.8,210.4 118.0,210.6 133.2,210.4 148.4,210.9 163.6,210.6 178.8,210.1 194.0,210.4 209.2,210.3 224.4,209.5 239.6,209.0 254.8,208.7 270.0,208.3 285.2,208.0 300.4,208.2 315.6,207.9 330.8,207.6 346.0,207.2 361.2,207.2 376.4,206.7 391.6,206.3 406.8,206.2 422.0,205.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,89.3 57.2,71.4 72.4,75.8 87.6,82.5 102.8,87.5 118.0,101.1 133.2,108.8 148.4,111.7 163.6,92.7 178.8,72.9 194.0,86.4 209.2,91.8 224.4,89.7 239.6,93.2 254.8,98.0 270.0,89.2 285.2,85.9 300.4,89.2 315.6,92.7 330.8,85.4 346.0,83.7 361.2,87.8 376.4,71.3 391.6,69.7 406.8,63.3 422.0,56.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 57.2,215.2 72.4,215.2 87.6,215.2 102.8,215.2 118.0,215.2 133.2,215.3 148.4,215.3 163.6,215.3 178.8,215.3 194.0,215.3 209.2,215.3 224.4,215.3 239.6,215.3 254.8,215.2 270.0,215.1 285.2,215.1 300.4,215.1 315.6,215.1 330.8,215.1 346.0,214.9 361.2,214.9 376.4,214.9 391.6,214.9 406.8,214.9 422.0,214.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">1536 本币/美元</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-112.0 本币/美元</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">日本</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">印度</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">韩国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">巴西</text>
</svg>
  <figcaption>图 6：官方汇率（本币/美元，年均）：五国（2000—2025）。单位：本币/美元；样本：2000—2025 年5国完整年度序列，共 26 个年度观测（中国、日本、印度、韩国、巴西）；数据来源：World Bank Open Data（PA.NUS.FCRF），见来源[11]；可复算数据表：docs/data-verification/wb-mkt-017-fx.csv。</figcaption>
</figure>

## 练习

1. **名义价值。** EUR/USD＝1.1000，买入 100,000 欧元，美元名义价值是多少？
2. **点值。** 汇率变动 1 个点（0.0001）对应多少美元？50 个点呢？
3. **杠杆。** 保证金比例 5% 时需多少保证金？若汇率下跌 100 个点，损失多少，占保证金多少？
4. 用 100 字说明《外汇报价与交易工具》里的核心指标，必须写出分母和单位。
5. 把“外汇报价”与“即期与远期”各写成一个可观察变量，并指出二者的时间差。
6. 给“外汇期货”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《外汇报价与交易工具》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《外汇报价与交易工具》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《外汇报价与交易工具》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **图表解读。** 观察图 1“外汇报价与交易工具：概念对照”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
11. **回源核对。** 回到来源[1]《Fraud Advisory: Foreign Currency (Forex) Fraud》，找出正文关于“外汇报价”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《外汇报价与交易工具》中哪一个结论需要重写。
12. **来源复核（高阶）。** 在《外汇报价与交易工具》中，核心来源[1]《Fraud Advisory: Foreign Currency (Forex) Fraud》（U.S. Commodity Futures Trading Commissi…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：资产与工具的区别（MKT-001）。请结合《外汇报价与交易工具》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 100,000×1.1000＝110,000 美元。假设报价，未计费用。

**2.** 100,000×0.0001＝10 美元；50 个点为 500 美元。

**3.** 保证金 110,000×5%＝5,500 美元；损失 1,000 美元，占保证金约 18.2%。假设示例，未计点差、佣金和隔夜利息。

**12.** 参考答案：来源[1]为 U.S. Commodity Futures Trading Commission 的《Fraud Advisory: Foreign Currency (Forex) Fraud》（https://www.cftc.gov/LearnAndProtect/FraudAwarenessPrevention/CFTCFraudAdvisories/fraudadv_forex，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：资产与工具的区别（MKT-001）。结合本文的核心内容：例子：例如企业今天按即期汇率把美元换成人民币，两个工作日后交割。 作答时还应写出边界或反例：例子：例如企业今天按即期汇率把美元换成人民币，两个工作日后交割。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-017-01"></div>

<div data-photo="PH-MKT-017-02"></div>

<div data-photo="PH-MKT-017-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Commodity Futures Trading Commission | 外汇市场波动大、风险高；保证金交易可能使投资者承担远超已存入金额的损失。 |
| [2] Bank for International Settlements | 2025 年 4 月场外外汇日均成交约 9.6 万亿美元；按工具分，即期约 31%、直接远期约 19%、外汇掉期约 42%、货币互换约 2%、期权约 7%（四舍五入）。 |
| [3] ICE Futures U.S. | ICE 美元指数期货一份合约为 1,000 美元乘以指数，报价 0.010 点等于 10 美元，最小变动 0.005 点等于 5 美元，合约月份为 3、6、9、12 月，最后交易日为结算前第二个交易日东部时间 10:16，按六种成分货币实物结算。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to total education, WFP to Laos (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, Italy to Mozambique (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, USAID to Malawi (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, Luxembourg to Niger (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] 世界银行 | 用于展示五国本币对美元汇率的长期路径；不同本币量纲差异大，图中比较的是各自对美元的变动幅度而非绝对水平。 |

## 来源

1. U.S. Commodity Futures Trading Commission. “Fraud Advisory: Foreign Currency (Forex) Fraud.” <https://www.cftc.gov/LearnAndProtect/FraudAwarenessPrevention/CFTCFraudAdvisories/fraudadv_forex>（访问日期：2026-10-30）
2. Bank for International Settlements. “OTC foreign exchange turnover in April 2025.” <https://www.bis.org/statistics/rpfx25_fx.htm>（访问日期：2026-10-30）
3. Intercontinental Exchange. “US Dollar Index Futures.” <https://www.ice.com/products/194/US-Dollar-Index-Futures>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *SEC market regulation*. SEC. <https://www.sec.gov/>（访问日期：2026-11-25）
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
7. World Bank. *International aid disbursed to total education, WFP to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.9_LAO.TOTA.AID.WFP>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, Italy to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.9_MOZ.TOTA.AID.ITA>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, USAID to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.9_MWI.TOTA.AID.USAID>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, Luxembourg to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.9_NER.TOTA.AID.LUX>（访问日期：2026-12-19）
11. World Bank. *World Bank Open Data indicator PA.NUS.FCRF: PA.NUS.FCRF*. World Bank. <https://data.worldbank.org/indicator/PA.NUS.FCRF>（访问日期：2026-12-21）
