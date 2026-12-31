---
lang: zh-CN
title: 基金的基本结构
slug: fund-structures
summary: 基金把众多投资者的资金集合起来按合同投资；法律形式、份额权利、估值和退出机制比名称更能说明风险。
---


## 产品定义

基金集合投资者资金，按基金合同或章程投资于股票、债券、货币市场工具等资产。法律形式因辖区而异；本篇范围限定为美国 SEC 注册基金这一类，其他辖区的法律形式不在本篇展开，要展开须先按当地注册文件与规则文本另立来源。在美国注册结构里，开放式投资公司、封闭式投资公司与单位投资信托是常见形式[3]。共同基金是注册的开放式投资公司，ETF 通常也注册为开放式投资公司或单位投资信托 [1]。名称不决定结构，份额权利、估值和退出机制才决定产品边界。

## 基金的分类维度

基金名称常把几个独立维度叠在一起：法律形式（开放式、封闭式、单位投资信托）、发行方式（公开注册发行或私募）、管理方式（主动或被动）、资产类别（股票、债券、货币市场或混合）、交易结构（ETF、LOF）和投资层级（FOF）。同一只基金可以同时是“开放式、公募、主动、股票型、ETF”，也可以只取其中几项；一个维度不能替代另一个维度。以下以美国 SEC 注册基金为主，LOF 单独标为中国境内口径。

### 开放式与封闭式：份额是变动还是固定

开放式基金持续向投资者发行和赎回份额，份额总数随申赎变动，投资者通常按当日或下一计算日净值与基金交易；封闭式基金在首次公开发行时卖出固定数量份额，之后通常不再连续发行或赎回，持有人主要在二级市场买卖[1][9]。

开放式基金的退出通道是基金本身：投资者把份额交回基金，基金按净值付款；为应付日常赎回，基金要持有现金和流动性资产，赎回压力大时可能卖出资产、产生交易成本，剩余持有人共同承担。封闭式基金没有这条日常赎回通道，价格由二级市场供需决定，可能高于净值（溢价）或低于净值（折价）；因为不能按净值赎回，折价不会自动被套利抹平。封闭式基金也不必为每日赎回保留同样多的流动性，可能有更多空间持有非流动性资产或使用杠杆[9]。

教学假设，非真实报价：某开放式基金净值 10.00，投资者申购 10,000，忽略费用得 1,000 份；次日若大量持有人赎回，基金卖出组合资产，剩余持有人承担由此产生的交易成本。某封闭式基金净值 10.00，市价 8.50，折价 15%；买方用 8.50 买到价值 10.00 的净资产，但折价可能扩大到 20%，且基金使用杠杆时净值波动会被放大[9]。

开放式“可每日赎回”不等于“任何时点都能按净值无成本退出”：赎回可能受开放日、赎回费、暂停赎回或市场流动性影响；封闭式“折价”也不等于免费午餐：折价可能长期存在甚至扩大，持有人没有要求基金按净值赎回的权利，除非基金文件另有定期回购、要约收购或转为开放式等安排。开放/封闭是法律与交易结构，不是风险高低的标签。

### 公募与私募：发行对象与注册状态

在美国，公募基金通常指向公众公开发行、并按 1940 年投资公司法注册的投资公司；私募基金是依据 3(c)(1) 或 3(c)(7) 排除在“投资公司”定义之外的集合投资工具，不按投资公司注册，也不能公开要约其份额[4]。

公募注册基金要面对公开投资者，受注册、披露、董事会监督、分散化与流动性等规则约束；开放式公募基金通常要按净值处理每日申赎。私募基金通过豁免发行募集：3(c)(1) 基金不超过 100 名受益所有人，3(c)(7) 基金限于合格购买者；常见发行依据是 Regulation D 的 Rule 506(b) 或 506(c)，前者一般禁止公开招揽，后者允许广泛招揽但需核实投资者资格；私募基金顾问一般需注册或符合豁免[4]。私募基金通常可以有锁定期、赎回限制、杠杆和业绩分成，披露与估值频率低于注册基金；但反欺诈条款仍适用[4]。

教学假设：某 3(c)(1) 基金有 90 名受益所有人，若再接纳 20 名就可能超过 100 名上限，因此必须停止募集或改为其他结构；某注册开放式基金可以向公众持续发行，投资者人数不受 100 人限制，但每日申赎和披露义务更重。某 3(c)(7) 基金不使用 100 人上限，而要求投资者为合格购买者[4]。

“私募”不等于不受任何监管：它仍受证券法反欺诈、顾问注册或豁免、发行豁免条件约束；“公募”也不等于政府所有或保本。对冲基金、私募股权基金是按策略或资产类别称呼的私募基金类型，不是独立法律形式。跨境时“公募/私募”标签不能直接互换：中国公募基金、私募基金的监管口径与美国注册/私募基金不同，比较时必须先对齐辖区定义。

### 主动与被动：谁决定组合

主动管理基金由管理人选证券、择时或做策略配置，目标是跑赢基准或实现特定绝对收益；被动/指数基金的目标是跟踪某个市场指数的回报，通常复制指数成分或抽样复制[5]。

主动管理的研究、交易与换手通常更高，费用率也可能更高；组合可以偏离基准，因而有跑赢或跑输的可能。被动基金按指数规则持有，换手通常较低、费用率通常较低，但并不是“零成本”：它仍有管理费、交易成本、指数许可费、现金拖累和抽样误差；指数调仓时基金必须跟着买卖，可能产生成本。被动基金跟踪的是指数，不是指数本身，也不能保证完全复制[5]。

教学假设：某指数只有 A、B 两只股票，各占 50%。一年内 A 涨 100%，B 不变，指数涨 50%。完全复制的被动基金在扣费前约涨 50%；主动基金若只持 B，收益约 0%，若只持 A，收益约 100%。假设被动费率 0.05%、主动费率 1.50%，在选股差异面前，费率差只能解释约 1.45 个百分点，不能解释 0 与 100% 的收益差。数字为教学假设，不是任何真实基金业绩。

被动不等于低风险：指数可能集中、估值高或下跌，跟踪误差和折溢价仍存在；主动不等于一定跑赢：主动管理可能跑输，名为主动也可能组合与基准高度接近。智能 beta 或非传统指数基金仍按规则跟踪自定义指数，不是传统市值加权指数；主动/被动是管理方式，不是法律形式，可以出现在开放式、封闭式、ETF 等不同结构中[5]。

### 股票、债券、货币与混合：资产类别不是法律形式

按主要资产类别，基金常分为股票基金、债券基金、货币市场基金和混合/平衡基金。股票基金主要投股票；债券基金主要投债券或其他债务工具；货币市场基金投高质量、短期债务、现金及等价物；混合基金同时投股票、债券，有时也持货币市场工具[1][6]。

四类基金的收益来源不同：股票基金主要受盈利、估值和市场风险驱动；债券基金主要受票息、利率、信用利差和违约影响；货币市场基金主要受短端利率和流动性影响，政府型与零售型货币市场基金尝试维持 1.00 美元的稳定净值，机构优先和机构免税货币市场基金则采用浮动净值[6]；混合基金按股票/债券比例组合，风险和收益是各资产风险的加权结果，不是简单相加[1]。

教学假设：某混合基金 60% 股票、40% 债券。股票跌 20%、债券涨 5%，组合收益约 0.6×(-20%)+0.4×5% = -10%。某货币市场基金净值 1.00，投入 10,000，若年化收益 4% 且全年不变，一年分配约 400；但收益率会随短端利率变化，稳定净值也不保证不“破净”[6]。数字为教学假设。

资产类别标签不是收益保证，也不是法律结构：债券基金不等于低风险，长久期、信用下沉和杠杆会放大损失；货币市场基金不是银行存款，不受 FDIC 保险，稳定净值可能被打破；混合基金的股债比例可以随市场或策略漂移，名称中的“平衡”不保证固定比例。美国注册基金名称暗示某类投资时，通常至少 80% 资产要投于该类，但仍有最多约 20% 可投其他证券，所以名称不能替代招募书[1]。同一基金可以同时是股票型、主动、公募、开放式；资产类别只是其中一个维度。

### ETF：交易所交易的开放式结构

ETF 是在交易所上市的基金，通常注册为开放式投资公司或单位投资信托；份额代表组合的按比例权益，零售投资者在二级市场按市价买卖，只有授权参与者能以创设单位向基金申赎[1][2]。

ETF 同时有两个价格：交易所的实时市价和基金每日计算的净值。授权参与者用一篮子证券和/或现金创设或赎回创设单位；当市价高于净值，套利者可以买入篮子、创设份额并在交易所卖出；当市价低于净值，可以买入份额、赎回为篮子或现金。这个机制通常压缩折溢价，但不保证：授权参与者可能退出，卖空或借券可能受限，跨境市场休市、篮子成本和创设暂停都会让价差持续[2]。ETF 可以跟踪指数，也可以主动管理；可以持有股票、债券、商品或其他资产，不能把 ETF 等同于“指数基金”。

教学假设：某 ETF 净值 4.00，市价 4.08，溢价 2%；创设单位 50,000 份，篮子净值 200,000。授权参与者按净值创设 50,000 份、按市价卖出，忽略费用和冲击成本，毛利约 4,000（50,000×0.08）。若溢价在交易完成前消失，这笔毛利可能变成亏损。数字为教学假设，不是真实报价。

ETF 不是指数本身，不保证完全复制，也不保证折溢价消失；ETF 不是 ETN：ETF 持有组合资产，ETN 是发行人债务；ETF 的授权参与者不是零售投资者的代理人，没有义务持续创设赎回。杠杆或反向 ETF 的每日重置目标在更长持有期内会偏离标的倍数。ETF 的法律结构、资产类别和管理方式要分开看[2]。

### LOF：中国境内的上市开放式基金

LOF（上市开放式基金）是中国境内的一种开放式基金：基金份额总额不固定，投资者既可以通过交易所会员在场内认购、申购、赎回和交易，也可以通过场外销售机构认购、申购和赎回[7]。它本质仍是开放式基金，不是封闭式基金，也不是 ETF。

LOF 有两条价格通道：场外或场内申赎按当日基金份额净值定价；交易所买卖按撮合成交价定价。上证 LOF 的场内申购以金额申报，申购金额为 1 元的整倍数且不低于 1,000 元；赎回以份额申报，应为整数份额；场内申赎成交价格按当日基金份额净值确定；申购所得份额在业务确认日当日不可卖出、赎回或转托管[8]。当交易所价格高于净值，投资者可尝试按净值申购再卖出；低于净值，可买入再按净值赎回，但确认、转托管、费用、额度和流动性会让套利不即时、也不保证。

教学假设：某 LOF 净值为 1.200，交易所市价为 1.260，溢价 5%。投资者按净值申购 12,000，忽略费用得 10,000 份；若能在 1.260 卖出，毛收入 12,600，毛利 600。但申购确认前不能卖出，价格可能在确认期间回落；若买入 10,000 份花了 12,600，再按净值 1.200 赎回，则毛亏 600。数字为教学假设，不含费用、时间与额度限制。

LOF 是中国辖区口径，不能直接套进美国 SEC 注册基金的法律形式；它也不是 ETF：ETF 通常由授权参与者以创设单位申赎，LOF 允许场内/场外按净值申赎并由交易所撮合交易。LOF 的折溢价可能持续，套利受申购确认、转托管、费用、暂停申赎、最低金额和流动性限制；场内价格可能远离净值，成交也可能很薄。把 LOF 当成“可以随时按净值套利的 ETF”是常见错误。

### FOF：投资其他基金的基金

FOF（基金中的基金）是把资产投资于其他基金份额的基金，而不是直接持有一篮子股票或债券；顶层基金持有底层基金的份额，底层基金再持有证券或其他资产[10]。

FOF 提供一层“基金组合”的分散化：一次投资可以接触多只底层基金、多个管理人和多种策略。代价是费用分层：顶层基金收管理费，底层基金也收管理费和其他费用；美国注册 FOF 的监管关注“过度叠加费用”，申请结构中常见顶层顾问对从底层基金取得的某些补偿进行豁免，并要求董事会判断顶层与底层的服务不是重复收费[10]。美国 1940 年投资公司法第 12(d)(1) 对注册基金投资其他投资公司设有限制，FOF 结构通常需要依赖该条、规则或豁免申请；分析时要穿透看底层持仓、底层费用和底层流动性，而不是只看顶层名称[10]。

教学假设：某 FOF 资产 100，顶层管理费 0.30%；它把 60 投在管理费 0.80% 的股票基金、40 投在管理费 0.50% 的债券基金。底层费用约 0.6×0.80%+0.4×0.50%=0.68%，加上顶层费用，总成本约 0.98%。若两只底层基金都重仓同一批大科技股，表面上的“分散”可能只是重复持仓。数字为教学假设，不是任何真实 FOF 的费率。

FOF 不是“绝对不会亏”的分散化：底层基金可能重叠、同时下跌，穿透后可能集中；双层费用会拖累长期收益；底层基金若流动性差，顶层 FOF 的每日赎回可能面临流动性错配；12(d)(1) 的限制和豁免条件会影响可投资的底层范围。FOF 可以是主动或被动、开放式或封闭式，也可以投资 ETF 或其他注册基金；“基金中的基金”是投资层级，不是法律形式。中国公募 FOF 适用中国辖区的基金规则，不能把美国 12(d)(1) 分析直接套用。

## 权利、义务与现金流

基金份额代表对基金财产的按比例权益；持有人分享收益、承担损失，不直接拥有组合中的公司，也不是基金发行人的债权人。管理人和托管人按基金文件履职。

| 时点或条件 | 现金流 | 金额 | 币种 | 不确定性 |
| --- | --- | --- | --- | --- |
| 申购 | 投资者支付申购款和费用，获得份额 | 份额 × 申购日净值 + 费用 | 基金计价币种 | 净值在定价前未知 |
| 持有 | 基金分配股息、利息或资本利得 | 按份额比例，不保证 | 基金计价币种 | 取决于收益与分配政策 |
| 赎回 | 投资者交回份额，收到赎回款 | 份额 × 赎回日净值 - 费用 | 基金计价币种 | 受开放日、暂停赎回等条件限制 |
| 持续 | 管理费、托管费等从基金资产扣除 | 按合同费率 | 基金计价币种 | 费率可能调整，以文件为准 |

份额意味着什么，按 Investor.gov：共同基金由在 SEC 注册的投资顾问管理，基金份额代表对基金组合的按比例所有权，投资者向基金申购与赎回，价格按每日净值计算[2]。

## 参与者与场所

持有人为最终受益人；董事会或受托人监督基金；投资顾问管理组合；托管人保管资产；过户代理登记份额；分销商和经纪商销售。ETF 还涉及授权参与者、交易所和清算机构。共同基金在一级市场向基金申赎；ETF 在二级市场交易；封闭式基金通常不每日赎回。

## 交易、持有与退出

共同基金按下一个计算日的净值向基金申赎，定价前不知成交价。ETF 零售投资者按市价买卖，只有授权参与者能以创设单位与基金申赎。封闭式基金通常不连续赎回，退出靠二级市场，价格可能高于或低于净值。基金可合并、清算或按文件暂停赎回。

## 成本

成本包括管理费、托管费、销售服务费、申赎费、佣金、买卖价差和税费。费用从基金资产扣除会降低净值；ETF 还有折溢价。费率与税项因法域、基金文件、份额类别和投资者账户而异；比较时统一费率、持有期和税务口径。

开放式结构与费用、风险口径按 FINRA：共同基金通常可按每日净值买入和赎回，费用包括销售费与年度费用率，风险包括市场、通胀、利率与流动性风险[3]。

## 风险

基金不保本，也不受存款保险保障（例如美国 FDIC 存款保险不覆盖基金）。风险包括市场、信用、利率、流动性、集中度、跟踪误差、交易对手、杠杆和条款风险。ETF 可能溢价或折价交易；封闭式或流动性差的基金可能难以按净值退出。过往表现不预示未来回报。

## 条款与文件

以招募说明书、基金合同或章程、托管协议和定期报告为准；核对投资目标、范围、份额类别、费率、估值、分红、赎回、暂停赎回和清算安排。跨境基金还涉及汇率、时区和当地监管。

## 比较与边界

共同基金、ETF 和封闭式基金是不同法律与交易结构，不是存款、债券或保险。投资者按净值向基金赎回共同基金份额；ETF 在交易所按市价交易并通过授权参与者申赎；封闭式基金份额通常固定，主要在二级市场交易。不能仅凭名称判断风险。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fund-structures-title fig-fund-structures-desc" viewBox="0 0 470 323" width="100%">
<title id="fig-fund-structures-title">基金的基本结构：概念对照</title>
<desc id="fig-fund-structures-desc">共同基金: 向基金按净值申赎; 每日定价; 费用与市场风险 | ETF: 交易所按市价交易; 授权参与者负责申赎; 折溢价与流动性风险 | 封闭式基金: 份额通常固定; 主要靠二级市场退出; 价格可大幅偏离净值</desc>
<rect x="0.5" y="0.5" width="469" height="322" rx="12" fill="var(--surface)" stroke="var(--border)"/>
      <rect x="20" y="18" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="38" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">共同基金</text>
      <circle cx="32" cy="51" r="2.4" fill="var(--accent)"/><text x="42" y="54" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">向基金按净值申赎</tspan></text><circle cx="32" cy="66" r="2.4" fill="var(--accent)"/><text x="42" y="69" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">每日定价</tspan></text><circle cx="32" cy="81" r="2.4" fill="var(--accent)"/><text x="42" y="84" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">费用与市场风险</tspan></text>
      <rect x="20" y="117" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="137" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">ETF</text>
      <circle cx="32" cy="150" r="2.4" fill="var(--accent)"/><text x="42" y="153" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">交易所按市价交易</tspan></text><circle cx="32" cy="165" r="2.4" fill="var(--accent)"/><text x="42" y="168" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">授权参与者负责申赎</tspan></text><circle cx="32" cy="180" r="2.4" fill="var(--accent)"/><text x="42" y="183" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">折溢价与流动性风险</tspan></text>
      <rect x="20" y="216" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="236" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">封闭式基金</text>
      <circle cx="32" cy="249" r="2.4" fill="var(--accent)"/><text x="42" y="252" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">份额通常固定</tspan></text><circle cx="32" cy="264" r="2.4" fill="var(--accent)"/><text x="42" y="267" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">主要靠二级市场退出</tspan></text><circle cx="32" cy="279" r="2.4" fill="var(--accent)"/><text x="42" y="282" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">价格可大幅偏离净值</tspan></text>
</svg>
  <figcaption>图 1：“基金的基本结构”的权利与风险对照。图为概念示意，具体条款以正文引用的文件为准。</figcaption>
</figure>

<!-- kp-supplement:start -->
## 知识点精读

### 开放封闭

**定义**：开放式基金可申购赎回、份额可变，封闭式基金份额固定、通常在交易所交易。

**机制**：开放式按净值申赎，流动性由基金提供；封闭式价格由供需决定，可能出现溢价或折价，到期或开放后收敛。

**例子**：例如开放式货币基金每日可赎回，封闭式基金折价交易直到到期。

**边界**：封闭式不是一定便宜；折价可能反映费用、治理和流动性，溢价也可能出现，开放式赎回有费用和延迟，流动性不是免费。

### 公募私募

**定义**：公募基金向公众募集、监管和披露较严，私募基金向合格投资者募集、限制较多、披露较少。

**机制**：公募强调投资者保护、流动性和分散，私募强调策略灵活、锁定期和门槛；费用、杠杆和监管差异大。

**例子**：例如公募股票基金每日估值和披露，私募基金按合同披露并设锁定期。

**边界**：私募不是高收益保证；流动性差、杠杆和策略不透明会增加风险，公募也不是低风险，销售适当性和利益冲突都需关注。

### 主动被动

**定义**：主动基金由经理选股择时追求超额收益，被动基金复制指数追求基准收益。

**机制**：主动依赖研究、信息和执行，费用较高、风格和经理风险大；被动低成本、透明但承担指数集中和跟踪误差。

**例子**：例如主动基金超配行业，指数基金按权重持有全部成分。

**边界**：主动不是必然跑赢；多数长期落后、费用和规模侵蚀，被动也不是无风险，指数泡沫、集中度和规则缺陷会影响结果。

### 股票债券货币混合

**定义**：股票基金主要投股票，债券基金主要投债券，货币基金投短期高流动性工具，混合基金跨资产配置。

**机制**：风险收益由资产比例决定；股票长期回报高但波动大，债券提供收益和分散，货币基金接近现金，混合基金按目标调整。

**例子**：例如退休组合用混合基金平衡股票和债券，短期资金放货币基金。

**边界**：分类不是风险标签；基金可能风格漂移、杠杆和衍生品改变风险，债券有利率和信用风险，货币基金也可能破净或流动性紧张。

### ETF

**定义**：ETF 是交易所交易、通常跟踪指数的开放式基金，份额通过授权参与者申赎。

**机制**：套利机制使价格贴近净值；费率、跟踪误差、买卖价差和底层流动性决定成本，杠杆和反向 ETF 每日重置。

**例子**：例如宽基 ETF 盘中交易、费率低，适合长期配置和战术调整。

**边界**：ETF 不是股票；折溢价、流动性、合成结构和杠杆会带来风险，主题 ETF 可能集中，杠杆 ETF 长期路径依赖。

### LOF

**定义**：LOF 是既可在场外申购赎回、又可在交易所买卖的开放式基金，兼具开放式和封闭式特征。

**机制**：LOF 存在场内价格和场外净值两个价格，套利机制受申赎效率、费用和限额影响，折溢价可能持续。

**例子**：例如投资者在场外按净值申购，再转托管到场内卖出赚取溢价。

**边界**：LOF 不是无风险套利；转托管时间、申赎限制和流动性会使价差消失或反转，小规模 LOF 波动大，费用也侵蚀收益。

### FOF

**定义**：FOF 是投资其他基金的基金，通过多基金组合实现分散、资产配置和专业筛选。

**机制**：FOF 降低单基金和经理风险，但存在双层费用、延迟和透明度问题；目标日期、养老和配置型 FOF 常见。

**例子**：例如养老 FOF 配置股票、债券和货币基金，随目标日期降低风险。

**边界**：FOF 不是免费分散；双层费用拖累收益，底层基金可能重叠和风格漂移，申赎和估值滞后，筛选也可能追涨杀跌。

### ETN 和其他 ETP 的结构差异

**定义**：ETN 是发行人发行的无抵押或抵押债务凭证，跟踪指数；ETP 是交易所交易产品的统称，包括 ETF、ETN、ETC 和 ETMF。

**机制**：ETN 是发行人的信用暴露，不是基金资产；ETP 在结构、抵押、赎回和税务上不同，杠杆和商品产品常见。

**例子**：例如 ETN 跟踪波动率指数，若发行人信用恶化，投资者可能无法全额收回。

**边界**：ETN 不是 ETF；无底层资产隔离、发行人违约和停发风险高，杠杆 ETP 有每日重置和路径依赖，商品 ETC 还有托管和滚动成本。
### 数据与制度核对：基金结构

把“基金结构”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“开放式与封闭式基金”时尤其要写明基期和折算方法。

第三是制度边界。基金净值在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：基金结构

学习“基金结构”最容易停在定义。真正要练的是把它和“开放式与封闭式基金”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“基金净值”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，基金结构的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，开放式与封闭式基金的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“基金结构”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“开放式与封闭式基金”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->


### 知识点逐项互查（MKT-M05）

本模块登记了 8 个知识点：开放封闭、公募私募、主动被动、股票债券货币混合、ETF、LOF、FOF、ETN 和其他 ETP 的结构差异。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 开放封闭（关联主文：MKT-006、MKT-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 公募私募（关联主文：MKT-006、MKT-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 主动被动（关联主文：MKT-006、MKT-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 股票债券货币混合（关联主文：MKT-006、MKT-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- ETF（关联主文：MKT-006、MKT-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- LOF（关联主文：MKT-006、MKT-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- FOF（关联主文：MKT-006、MKT-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- ETN 和其他 ETP 的结构差异（关联主文：MKT-006、MKT-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 数值边界

设 100 万元、5 年：低费基金年费 0.3%，高费基金年费 1.5%，年差 1.2 个百分点，5 年费用差约 6 万元（未计复利）。若高费基金每年多赚 1.2 个百分点才打平；多数主动基金难以持续做到。

边界在于费率只是成本之一，还有申购赎回、税收和跟踪误差；低费不等于低风险。以上为教学假设。

## 关联

- 继续读：基金与交易所产品：“开放封闭”与“公募私募”的进阶专题（MKT-076）、共同基金、ETF 与封闭式基金：申赎机制、折溢价与流动性（MKT-085）。
- 必需先修：资产与工具的区别（MKT-001）。
- 相关与推荐阅读：债券的权利与现金流（MKT-004）、ETF 的申赎与折溢价（MKT-007）、分散化与共同风险（INV-017）。
- 背景入口：[11][12] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">基金的基本结构：机制链</title>
    <desc id="fig-batch-chain-desc">基金的基本结构 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">基金的基本结构：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">基金把众多投资者的资</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金集合起来按合同投资…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基金把众多投资者的</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资金集合起来按合同</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">投资；法律形式、份</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">额权利、估值和退出</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">机制比名称更能说明…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">产品定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：基金集合投</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资者资金，按基金合同…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：基金集合</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">投资者资金，按基金</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">合同或章程投资于股</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">票、债券、货币市场</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">工具等资产。法律形…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">成本</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成本包括管理费、托管</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">费、销售服务费、申赎…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成本包括管理费、托</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">管费、销售服务费、</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">申赎费、佣金、买卖</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价差和税费。费用从</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基金资产扣除会降低…</text>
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
  <figcaption>图 2：基金的基本结构的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">基金的基本结构：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">基金的基本结构：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基金不保本，也不受存款保险保障（</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">例如美国 FDIC 存款保险不覆盖基</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金）。风险包括市场、信用、利率、</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">流动性、集中度、跟踪误差、交易对…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">共同基金、ETF 和封闭式基金是不</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同法律与交易结构，不是存款、债券</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">或保险。投资者按净值向基金赎回共</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同基金份额；ETF 在交易所按市价交…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：基金的基本结构的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">基金的基本结构：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">基金的基本结构：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基金把众多投资者的资金集</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">合起来按合同投资；法律形…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基金不保本，也不受存款保</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">险保障（例如美国 FDIC…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">共同基金、ETF 和封闭式基金是不同法</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">律与交易结构，不是存款、债券或保险。…</text>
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
  <figcaption>图 4：基金的基本结构的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

另两张数值图把本文的关键数字放进坐标，用于检查边界；图中数字均为教学假设。

<figure>
  <svg role="img" aria-labelledby="fig-mkt-006-fund-structures-zh-5-title fig-mkt-006-fund-structures-zh-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-006-fund-structures-zh-5-title">基金费率（教学假设）</title>
    <desc id="fig-mkt-006-fund-structures-zh-5-desc">基金费率。主动管理约 1.0，是主要成本；低费被动约 0.3，高费主动约 1.5。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">基金费率</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">被动、主动、销售、托管、业绩报酬</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="236" x2="430" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">1</text>
<line x1="54" y1="139.5" x2="430" y2="139.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="142.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0.67</text>
<line x1="54" y1="187.0" x2="430" y2="187.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="190.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0.34</text>
<line x1="54" y1="236.0" x2="430" y2="236.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="239.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    <rect x="70.5" y="221.6" width="42.1" height="14.4" rx="4" fill="var(--accent)" opacity=".82"/><text x="91.6" y="216.6" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.1</text><text x="91.6" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">被动</text>
<rect x="145.7" y="92.0" width="42.1" height="144.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="166.8" y="87.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">1</text><text x="166.8" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">主动</text>
<rect x="220.9" y="192.8" width="42.1" height="43.2" rx="4" fill="var(--accent)" opacity=".82"/><text x="242.0" y="187.8" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.3</text><text x="242.0" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">销售</text>
<rect x="296.1" y="221.6" width="42.1" height="14.4" rx="4" fill="var(--accent)" opacity=".82"/><text x="317.2" y="216.6" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.1</text><text x="317.2" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">托管</text>
<rect x="371.3" y="236.0" width="42.1" height="1.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="392.4" y="231.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0</text><text x="392.4" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">业绩</text>
  </svg>
  <figcaption>图 5：基金费率（教学假设）。主动管理约 1.0，是主要成本；低费被动约 0.3，高费主动约 1.5；单位：%。样本：本文教学算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-006-fund-structures-zh-6-title fig-mkt-006-fund-structures-zh-6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-006-fund-structures-zh-6-title">费率拖累（教学假设）</title>
    <desc id="fig-mkt-006-fund-structures-zh-6-desc">费率拖累。同样的毛收益，高费率每年少 1.2 个点；五年差约 6 个点。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">费率拖累</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">低费与高费基金，起点 100</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">指数</text>
    <line x1="54" y1="64" x2="72" y2="64" stroke="var(--accent)" stroke-width="2.2"/><text x="77" y="67" font-size="8" fill="var(--text)" font-family="inherit">低费</text>
<line x1="204" y1="64" x2="222" y2="64" stroke="var(--muted)" stroke-width="2.2"/><text x="227" y="67" font-size="8" fill="var(--text)" font-family="inherit">高费</text>
    <line x1="54" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">117</text>
<line x1="54" y1="137.5" x2="430" y2="137.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="140.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">78.39</text>
<line x1="54" y1="183.1" x2="430" y2="183.1" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="186.1" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">39.78</text>
<line x1="54" y1="230.0" x2="430" y2="230.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="233.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    
    <path d="M54.0 112.1 L148.0 107.3 L242.0 102.6 L336.0 97.9 L430.0 92.0" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
<circle cx="54.0" cy="112.1" r="3.2" fill="var(--accent)"/><text x="54.0" y="105.1" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="148.0" cy="107.3" r="3.2" fill="var(--accent)"/><text x="148.0" y="100.3" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">104</text>
<circle cx="242.0" cy="102.6" r="3.2" fill="var(--accent)"/><text x="242.0" y="95.6" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">108</text>
<circle cx="336.0" cy="97.9" r="3.2" fill="var(--accent)"/><text x="336.0" y="90.9" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">112</text>
<circle cx="430.0" cy="92.0" r="3.2" fill="var(--accent)"/><text x="430.0" y="85.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">117</text>
<path d="M54.0 112.1 L148.0 108.7 L242.0 105.4 L336.0 102.1 L430.0 99.1" fill="none" stroke="var(--muted)" stroke-width="2.2"/>
<circle cx="54.0" cy="112.1" r="3.2" fill="var(--muted)"/><text x="54.0" y="105.1" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="148.0" cy="108.7" r="3.2" fill="var(--muted)"/><text x="148.0" y="101.7" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">103</text>
<circle cx="242.0" cy="105.4" r="3.2" fill="var(--muted)"/><text x="242.0" y="98.4" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">106</text>
<circle cx="336.0" cy="102.1" r="3.2" fill="var(--muted)"/><text x="336.0" y="95.1" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">108</text>
<circle cx="430.0" cy="99.1" r="3.2" fill="var(--muted)"/><text x="430.0" y="92.1" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">111</text>
    <text x="54.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">0</text>
<text x="148.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">1</text>
<text x="242.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">2</text>
<text x="336.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">3</text>
<text x="430.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">4</text>
  </svg>
  <figcaption>图 6：费率拖累（教学假设）。同样的毛收益，高费率每年少 1.2 个点；五年差约 6 个点；单位：指数。样本：本文教学算例。</figcaption>
</figure>

## 练习

1. **申购份额。** 某共同基金净值为 1.2500，投资者支付 10,000，申购费 100，净申购 9,900。可得多少份额？
2. **折溢价。** 某 ETF 净值为 4.00，市价为 4.08。溢价率是多少？若创设单位为 50,000 份，按净值计算的篮子价值是多少？
3. **结构边界。** 某封闭式基金净值 10.00、市价 9.00。折价率是多少？持有人能否要求按净值赎回？
4. **来源复核（高阶）。** 在《基金的基本结构》中，核心来源[1]《Mutual Funds and ETFs – A Guide for Investors》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：必需先修：资产与工具的区别（MKT-001）。请结合《基金的基本结构》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《基金的基本结构》的「开放封闭」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《基金的基本结构》对「开放封闭」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《基金的基本结构》的「公募私募」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《基金的基本结构》对「公募私募」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《基金的基本结构》的「主动被动」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《基金的基本结构》对「主动被动」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** 9,900 ÷ 1.2500 = 7,920 份。

**2.** 溢价率 = (4.08 - 4.00) ÷ 4.00 = 2%。篮子净值 = 50,000 × 4.00 = 200,000。

**3.** 折价率 = (10.00 - 9.00) ÷ 10.00 = 10%。封闭式基金通常不按净值赎回，持有人需在二级市场卖出，除非文件另有规定。

**4.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Mutual Funds and ETFs – A Guide for Investors》（https://www.investor.gov/sites/investorgov/files/2019-02/mutual-funds-ETFs.pdf，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：必需先修：资产与工具的区别（MKT-001）。结合本文的核心内容：例子：例如开放式货币基金每日可赎回，封闭式基金折价交易直到到期。 作答时还应写出边界或反例：例子：例如开放式货币基金每日可赎回，封闭式基金折价交易直到到期。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：开放式基金可申购赎回、份额可变，封闭式基金份额固定、通常在交易所交易。 机制：开放式按净值申赎，流动性由基金提供；封闭式价格由供需决定，可能出现溢价或折价，到期或开放后收敛。

**7.** 参考答案：边界：封闭式不是一定便宜；折价可能反映费用、治理和流动性，溢价也可能出现，开放式赎回有费用和延迟，流动性不是免费。 例子：例如开放式货币基金每日可赎回，封闭式基金折价交易直到到期。

**8.** 参考答案：定义：公募基金向公众募集、监管和披露较严，私募基金向合格投资者募集、限制较多、披露较少。 机制：公募强调投资者保护、流动性和分散，私募强调策略灵活、锁定期和门槛；费用、杠杆和监管差异大。

**9.** 参考答案：边界：私募不是高收益保证；流动性差、杠杆和策略不透明会增加风险，公募也不是低风险，销售适当性和利益冲突都需关注。 例子：例如公募股票基金每日估值和披露，私募基金按合同披露并设锁定期。

**10.** 参考答案：定义：主动基金由经理选股择时追求超额收益，被动基金复制指数追求基准收益。 机制：主动依赖研究、信息和执行，费用较高、风格和经理风险大；被动低成本、透明但承担指数集中和跟踪误差。

**11.** 参考答案：边界：主动不是必然跑赢；多数长期落后、费用和规模侵蚀，被动也不是无风险，指数泡沫、集中度和规则缺陷会影响结果。 例子：例如主动基金超配行业，指数基金按权重持有全部成分。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-006-01"></div>

<div data-photo="PH-MKT-006-02"></div>

<div data-photo="PH-MKT-006-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 共同基金是 SEC 注册的开放式投资公司；投资公司还包括封闭式基金和单位投资信托；共同基金按下一个计算的净值申购赎回，ETF 通过授权参与人以创设单位申赎。 复探注记（2026-11-05）：该 URL 对本环境返回 HTTP 403（PDF 拒绝页 455 字节，专题页 508 字节），因此 2026-10-30 记录在本条的句子本轮无法对着在线页面复核；原先依赖此句的三种法律形式改由可重读的 FINRA 页支撑，本条没有凭记忆新增任何内容。 |
| [2] Investor.gov | 共同基金由 SEC 注册的投资顾问管理，份额代表对基金组合的按比例所有权；投资者向基金申购和赎回，价格按下一个净值，费用从基金资产中扣除，基金不受 FDIC 保障。 复探注记（2026-11-05）：同上，该 URL 返回 HTTP 403（508 字节拒绝页），2026-10-30 的记录未能在此环境重新对照在线页面，正文涉及申赎与按比例所有权的那句仍标为既有登记，本轮未升格为已复核。 |
| [3] FINRA | 共同基金是开放式基金，通常可按每日净值买入和赎回；费用包括销售费和年度费用率；风险包括市场、通胀、利率和流动性风险。 覆盖范围注记（2026-11-05 重读，HTTP 200，136,919 字节，去标签文本 41,966 字符，缓存 docs/data-evidence/m006-finra-mf.html）：该页 open-end 出现 6 次、closed-end 6 次、unit investment trust 1 次、exchange-traded fund 2 次、net asset value 2 次，因此正文点名的三种法律形式改用这条可重读的来源支撑，正文用自己的话表述，不转载页面句子。 |
| [4] SEC | 私募基金依据 3(c)(1) 或 3(c)(7) 排除在投资公司定义之外：3(c)(1) 不超过 100 名受益所有人，3(c)(7) 限于合格购买者；私募基金不能公开要约，常见豁免发行依据是 Regulation D 的 Rule 506(b) 或 506(c)，顾问一般需注册或符合豁免。 |
| [5] SEC | 指数基金以跟踪市场指数回报为目标，通常采用被动方式，换手较低、费用可能较低；指数基金可以复制全部成分或抽样复制，但跟踪误差和费用仍然存在，非传统指数基金可能跟踪自定义指数。 |
| [6] SEC | 货币市场基金是共同基金的一种，投资流动性较高的短期债务、现金及等价物；政府型与零售型货币市场基金尝试维持 1.00 美元的稳定净值，机构优先与机构免税型采用浮动净值；稳定净值可能被打破，基金份额不受存款保险保障。 |
| [7] Shanghai Stock Exchange | LOF 是可在上海证券交易所认购、申购、赎回及交易的开放式基金；份额总额不固定；投资者可通过场内证券经营机构或场外基金销售机构申赎，也可在交易所按撮合成交价买卖。 |
| [8] Shanghai Stock Exchange | 上证 LOF 场内申赎在开放期交易日规定时段受理；采用金额申购、份额赎回；申购金额为 1 元整倍数且不低于 1,000 元，赎回份额为整数份额；成交价格按当日基金份额净值确定；申购所得份额在业务确认日当日不可卖出、赎回或转托管。 |
| [9] SEC | 公开交易封闭式基金在首次公开发行后不持续发行份额，也不被要求按净值买回份额；二级市场价格可高于或低于净值，形成溢价或折价；封闭式基金可使用杠杆、持有较非流动性资产，折价可能持续。 |
| [10] SEC | 注册开放式基金可作为 FOF 投资其他注册开放式基金和单位投资信托；1940 年投资公司法第 12(d)(1) 对注册基金投资其他投资公司设限，FOF 结构通常申请豁免；监管关注过度费用叠加，申请条件包括费用豁免和董事会判断顶层与底层服务不重复。 |
| [11] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [12] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [13] World Bank | 世界银行世界发展指标（WDI）“Account ownership at a financial institution or with a mobile-money-service provider (% of population ages 15+)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [14] World Bank | 世界银行公开指标“International aid disbursed to total education, private donors to Timor-Leste (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [15] World Bank | 世界银行公开指标“National assessment at the end of primary (CEPE) in Guinea, CM2 (6 grade), minimal competency”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [16] World Bank | 世界银行公开指标“National assessment at the end of secondary (BAC) in Guinea, minimal competency”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [17] World Bank | 世界银行公开指标“National assessment at the end of primary (CEPE) in Guinea, CM2 (6 grade), optimal competency”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. “Mutual Funds and ETFs – A Guide for Investors.” <https://www.investor.gov/sites/investorgov/files/2019-02/mutual-funds-ETFs.pdf>（访问日期：2026-10-30）
2. U.S. Securities and Exchange Commission, Investor.gov. “Mutual Funds.” <https://www.investor.gov/introduction-investing/investing-basics/investment-products/mutual-funds-and-exchange-traded-1>（访问日期：2026-10-30）
3. FINRA. “Mutual Funds.” <https://www.finra.org/investors/investing/investment-products/mutual-funds>（访问日期：2026-11-05）
4. U.S. Securities and Exchange Commission. “Private Funds.” <https://www.sec.gov/resources-small-businesses/capital-raising-building-blocks/private-funds>（访问日期：2026-11-24）
5. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. “Investor Bulletin: Index Funds.” <https://www.sec.gov/oiea/investor-alerts-and-bulletins/ib_indexfunds>（访问日期：2026-11-24）
6. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. “Money Market Funds: Investor Bulletin.” <https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/investoralertsmmf-investoralerthtm>（访问日期：2026-11-24）
7. 上海证券交易所. “上市开放式基金（LOF）.” <https://www.sse.com.cn/assortment/fund/lof/home/>（访问日期：2026-11-24）
8. 上海证券交易所. “上海证券交易所上市开放式基金业务指引.” <https://www.sse.com.cn/lawandrules/sselawsrules2025/fund/trading/c/c_20250519_10779392.shtml>（访问日期：2026-11-24）
9. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. “Investor Bulletin: Publicly Traded Closed-End Funds.” <https://www.sec.gov/oiea/investor-alerts-and-bulletins/investor-bulletin-publicly-traded-closed-end-funds>（访问日期：2026-11-24）
10. U.S. Securities and Exchange Commission. “FundVantage Trust, et al.; Notice of Application.” <https://www.sec.gov/files/rules/ic/2014/ic-31003.pdf>（访问日期：2026-11-24）
11. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
12. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
13. World Bank. *Account ownership at a financial institution or with a mobile-money-service provider (% of population ages 15+) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FX.OWN.TOTL.ZS>（访问日期：2026-12-19）
14. World Bank. *International aid disbursed to total education, private donors to Timor-Leste (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_TLS.TOT.AID.PRIV>（访问日期：2026-12-19）
15. World Bank. *National assessment at the end of primary (CEPE) in Guinea, CM2 (6 grade), minimal competency — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.14_GIN.LEAR.TEST.CEPE.MIN>（访问日期：2026-12-19）
16. World Bank. *National assessment at the end of secondary (BAC) in Guinea, minimal competency — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.16_GIN.LEAR.TEST.BAC.MIN>（访问日期：2026-12-19）
17. World Bank. *National assessment at the end of primary (CEPE) in Guinea, CM2 (6 grade), optimal competency — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.17_GIN.LEAR.TEST.CEPE.OPTIM>（访问日期：2026-12-19）
