---
lang: zh-CN
title: "互换定价与结构化分层"
slug: swaps-pricing-and-structured-tranching
summary: "互换把两笔现金流交换，结构化产品再把底层资产切成不同优先顺序；定价核心是净现值、对手方和条款。"
---

## 定义

**互换**（swap）是两个交易对手按名义本金交换现金流的合约。利率互换通常一方付固定利率、收浮动利率，另一方相反；名义本金不交换，只用于计算利息。**结构化产品**把债券、衍生品和特殊条款组合成一张票据，常见结构包括分层（tranching）、参与率、障碍和提前赎回。评级针对发行人或特定层级，不等于本金保护。

## 直觉

互换像两个人交换房租：一方付固定金额，另一方付随市场浮动的金额，交换的是现金流，不是本金。利率互换把浮动利率贷款换成固定利率，或反过来；货币互换还会交换本金和利息。结构化分层则像把一池现金流按顺序分给不同投资者：先付优先级，再付中间级，最后剩下才归权益级。层级越靠后，收益越高，但先承担损失；评级不是“安全证明”，而是对现金流顺序和抵押品的判断。

## 机制

互换定价把两端未来现金流折现后求净现值；固定端利率使初始净现值为零，之后随市场利率和信用利差变化。若一方违约，另一方要按重置成本平仓，抵押品和净额结算降低损失。结构化票据把本金投入低风险资产，再用剩余票息购买期权；参与率决定收益上限，障碍决定是否触发敲入/敲出。分层把底层资产的现金流按优先顺序分配，次级层先吸收损失，优先级层获得较稳定但较低的收益[1][3]。

## 例子与计算

假设名义本金 1 亿元，利率互换固定端 3.0%，浮动端为 SOFR 2.5%，每年结算一次。固定端支付 300 万元，浮动端收取 250 万元，净付 50 万元。若浮动端升到 4.0%，净收 100 万元。若市场利率上升使该互换对固定支付方不利，重置成本为 400 万元；有抵押品时按市值追加保证金，无抵押时损失暴露更大。结构化票据假设本金 100 元、参与率 80%、标的上涨 10%，票息约 8 元；若标的跌 30%，障碍触发，本金可能按底层表现赎回。以上为教学假设。

## 第二个算例：互换的净现金流

假设公司有 1 亿元浮动利率贷款，当前基准利率 3.2%，担心利率上升，于是进入五年期利率互换：支付固定 4.0%，收取浮动基准。第一年浮动仍为 3.2%，公司在贷款上付 320 万元，在互换上净付 80 万元，总利息 400 万元，等于锁定 4.0%。第二年浮动升到 5.1%，贷款利息 510 万元，互换净收 110 万元，总利息仍为 400 万元。若浮动跌到 2.0%，贷款利息 200 万元，互换净付 200 万元，总利息还是 400 万元。互换把结果压平，但也放弃了利率下降的好处；若公司实际贷款余额会提前偿还，互换名义本金与贷款不匹配，会留下过度套保风险。以上为教学假设。

## 边界与误区

第一，互换的名义本金不是风险金额，重置成本和抵押品才是。第二，净额结算只在同一对手方、同一协议下有效，跨协议不能自动抵销。第三，结构化票据的评级是发行人信用评级，不覆盖市场风险。第四，参与率、上限和障碍条款会把收益截断，不能用标的涨幅直接推算票息。第五，提前赎回和流动性条款可能让投资者在不利时点被迫退出。

## 失败模式

第一种失败是把互换名义本金当成实际风险。贷款可能提前偿还、摊还或再融资，名义本金不变而实际暴露下降，固定端会变成方向性押注。第二种失败是忽略基差风险：浮动端可能参考不同期限或不同市场的利率，互换收到的浮动与实际贷款付的浮动不完全一致。第三种失败是低估对手方和抵押品风险：场外互换没有中央清算时，交易对手违约会让锁定的现金流中断；有抵押时，追加保证金也会消耗流动性。第四种失败是把分层评级当成无风险：优先级也可能因现金流不足、服务商违约或提前偿还而受损。第五种失败是只看优先级收益率，不看整个瀑布的触发顺序和超额抵押。

## 三问自检

第一，互换的固定端、浮动端、期限和名义本金是否与实际暴露逐项匹配？第二，分层现金流的瀑布顺序、触发条件、超额抵押和服务商是谁？第三，对手方、抵押品、提前偿还和基差风险由谁承担？三问有一项缺失，收益率就可能来自未定价的风险，而不是稳定的套利。

## 相邻概念与反例

互换容易和期货、远期混淆。期货在交易所清算、标准化、每日保证金；远期在场外、到期交换一次现金流；互换是一串现金流的交换，期限更长，名义本金通常不交换。三者的对手方风险、抵押品和会计处理不同。分层容易和担保债券、ABS 混淆：担保债券有双重追索权，ABS 依赖资产池现金流，分层则把同一资产池切成不同优先级的份额。反例是“优先级评级高就没有风险”：优先级仍可能因现金流不足、服务商违约或提前偿还受损，评级只是对结构和抵押品的判断。另一个反例是“互换名义本金就是风险”：贷款提前偿还或摊还会让实际暴露下降，名义本金不变会变成过度套保。比较结构化产品，应逐层看现金流顺序、触发条件和超额抵押。

## 适用边界

本文的互换与分层框架适用于有标准 ISDA 条款、抵押品安排、现金流瀑布和触发条件清楚的结构化产品。若对手方单一、抵押品估值不透明，或分层文件允许管理人改变资产池，优先级保护会被削弱。它不适用于把评级当作违约概率，也不适用于忽略提前偿还和展期的静态现金流。使用时先读瀑布、触发和超额抵押，再用提前偿还、违约和利率冲击三种情景复算；名义本金不是风险暴露。

## 关联

- MKT-020 互换与结构化产品：本文的相邻主文，先读它再读本补篇。
- MKT-018 期货合约与保证金：本文的相邻主文，先读它再读本补篇。
- MKT-019 期权的权利义务与收益结构：本文的相邻主文，先读它再读本补篇。
- 背景入口：[15][16] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料说明

本文用 U.S. Commodity Futures Trading Commission、Bank for International Settlements、U.S. Securities and Exchange Commission (EDGAR) 核对定义、制度或统计口径；具体条款、数字与日期以来源原文为准[1][2][3]。

## 产品定义、权利与现金流结构

互换是双方约定交换现金流或风险的合约：利率互换交换固定与浮动利息，信用互换交换信用保护，总收益互换交换标的回报与融资成本。名义本金通常不交换，交换的是按名义本金计算的净现金流。

固定端支付固定利率、收取浮动；浮动端相反。信用保护买方在信用事件发生时获得赔付，卖方收取保费并承担赔付义务。结构化分层则把同一资产池的现金流按优先级切成不同档位。

| 日期/条件 | 现金流/收付 | 金额 | 币种 | 不确定性 |
| --- | --- | ---: | --- | --- |
| T0 签约 | 不交换本金 | 0 | CNY/USD | 名义本金与终止条款 |
| 每期 | 固定腿与浮动腿净额 | 固定 − 浮动 | 结算币种 | 重置日与计息基准 |
| 终止或信用事件 | 终止付款或赔付 | 按市值或约定金额 | 结算币种 | 违约与结算失败 |

## 参与者、交易、持有与退出

参与者包括交易商、企业与非金融客户、清算所、抵押品管理人、信用保护买方与卖方、特殊目的载体和分层投资人。交易商报价与对冲，清算所集中清算，SPV 持有资产池并向各档位分配现金流。

互换可以双边或集中清算，持有期要支付或收取净额、提交抵押品并处理重置；退出可以反向平仓、转让、压缩或终止。结构化产品还要处理资产池提前还款、违约和档位顺序。

## 成本、风险与条款文件

成本：买卖价差、清算费、抵押品资金成本、法律与文件费用、终止费和结构化发行费。抵押品成本常被忽略，但它会显著改变互换的实际收益。

风险：交易对手风险、基差风险、抵押品与再质押风险、重置风险、信用事件风险、模型风险、分层顺序风险和法律文件风险。互换的名义本金不是实际风险敞口，净额与抵押品才是。

条款：主要文件是 ISDA 主协议、确认书、信用支持附件、清算规则和结构化发行文件。要核对名义本金、重置日、计息基准、信用事件定义、优先顺序和终止条款。

## 互换与结构化产品的品种谱系：七类工具的定义、机制与边界

### 利率基差与跨币种互换：基准、本金与基差

**定义。** 利率基差互换交换两个浮动利率基准，例如一方支付 3 个月 SOFR、收取 1 个月 SOFR 加一个基差；跨币种互换则交换两种货币的本金和利息，通常期初按即期汇率交换、期末按同一汇率换回，浮动腿上再加一个跨币种基差[1][5]。基差不是固定费用，而是把两个资金市场之间的融资、流动性和信用差异折成一个点差。

**机制。** 利率基差来自基准、期限和重定价日的错配：贷款按 1 个月利率重定价，互换却按 3 个月结算，两个利率不会完全同步。跨币种基差来自两种货币的资金供求：当一个市场需要大量换入美元时，愿意为美元融资支付溢价，基差就会偏离零。本金交换把本金端的汇率锁在期初汇率，但两边的利息仍各按本币支付，因此利息仍有汇率敞口；基差走阔会改变互换市值和提前终止成本[5]。

**例子。** 一家公司有 1 亿美元贷款，按 1 个月 SOFR 4.0% 加 80 个基点付息，年利息 480 万美元。它进入基差互换：收取 1 个月 SOFR 加 20 个基点（420 万美元），支付 3 个月 SOFR 4.2%（420 万美元）。贷款加互换合计仍是 480 万美元，等于 3 个月 SOFR 4.2% 加 60 个基点。若基差从 20 个基点降到 −10 个基点，收取腿变成 390 万美元，合计变成 510 万美元，等于 3 个月 SOFR 加 90 个基点；贷款本身的 80 个基点信用价差没有消失，只是被基差变化放大或缩小。跨币种例子：A 期初支付 9,000 万欧元、收取 1 亿美元（汇率 1.1111），期间支付美元 SOFR 4% 即 400 万美元、收取 €STR 2% 加 25 个基点即 202.5 万欧元，期末按 1.1111 换回本金；本金汇率锁定，利息仍随汇率折算。均为教学假设。

**边界。** 基差互换不消除贷款的信用价差，也不把浮动利率变成固定利率；跨币种互换锁定本金汇率，但不锁定利息的汇率，也不消除对手方和抵押品风险。基差可以长期偏离零，负基差不是无风险套利，因为套利者要占用资产负债表并承担融资和信用风险[5]。跨辖区、跨清算所的基差报价和本金交换安排不同，不能只看产品名称。

### 总收益与商品互换：融资腿与固定价格

**定义。** 总收益互换（TRS）中，一方收取参考资产的总收益（价格变动加期间收入），另一方收取浮动融资利率加价差；参考资产可以是一只债券、一个指数或一篮子资产。商品互换则是固定价格与浮动商品价格之间的交换，按约定数量结算，可以现金结算，也可以在条款写明时实物交割[1]。

**机制。** TRS 把“持有资产”拆成两条腿：总收益腿复制资产回报，融资腿把资金成本显性化。交易商可以用现货或期货对冲参考资产，投资者则获得杠杆暴露而不必把资产放进自己的资产负债表。商品互换把价格风险从生产或采购成本中剥离，但等级、地点、交割月份和运输成本仍留在现货端；固定价格只锁定一个约定口径，不锁定所有商品风险[1]。

**例子。** TRS 名义 1,000 万美元，参考资产总收益 8%（价格 6% 加收入 2%），融资腿 SOFR 加 50 个基点即 5.5%。总收益接收方收取 80 万美元、支付 55 万美元，净收 25 万美元。若参考资产总收益为 −10%，接收方要支付 100 万美元，再加 55 万美元融资，净付 155 万美元；杠杆放大了方向判断错误的后果。商品互换：生产者对 10 万桶原油做固定 70 美元、浮动 75 美元的互换，收到 700 万美元固定、支付 750 万美元浮动，互换净付 50 万美元；现货按 75 美元卖出得 750 万美元，合计仍是 700 万美元。若浮动跌到 65 美元，互换净收 50 万美元，现货卖 650 万美元，合计还是 700 万美元。均为教学假设，未计费用和保证金。

**边界。** TRS 不是资产所有权：投票权、分红税、托管和融资安排都可能不同，参考资产的公司行动和重组会改变应付金额。商品互换不保证实物供应，也不消除基差、品质、地点和运输风险；对手方违约、抵押品和追加保证金仍要单独看。商品互换的“固定价格”只对应条款里的数量、品质、地点和结算方式，换一个交割地就不是同一个价格。

### 信用违约互换：保费、信用事件与回收

**定义。** 信用违约互换（CDS）中，保护买方支付保费，保护卖方在约定信用事件发生时赔付；赔付可以按回收价值现金结算，也可以实物交割约定债务。合约要写明参考实体、参考债务、优先级、期限、信用事件定义和结算方式[4][14]。CDS 不是保险单，它是 bilateral 或清算的衍生合约，保护范围由条款定义，不由“违约”这个词自然覆盖。

**机制。** 保费通常按名义本金乘点差按年支付，信用事件发生后按拍卖或协议确定回收价，卖方支付“名义本金减回收价值”或交付债务换取面值。CDS 点差随信用质量、流动性、无风险利率和对手方风险变化；CDS 与同发行人债券之间的价差是基差，受参考债务、交付义务和清算规则影响。参考债务没有标准化时，同一参考实体的两笔 CDS 可能不能完全对冲，这是 ISDA 推动标准参考债务的原因[14]。

**例子。** 名义 1,000 万美元、点差 150 个基点，保护买方每年支付 15 万美元；两年没有事件，累计支付 30 万美元。若发生信用事件、回收率 40%，现金结算赔付 600 万美元；买方持有的债券同时贬值约 600 万美元，赔付对冲了大部分损失，但保费和基差仍是成本。卖方收到 30 万美元保费，事件发生时支付 600 万美元。若没有事件，买方损失 30 万美元保费，卖方获得 30 万美元。均为教学假设，未计 upfront、资金成本和税务。

**边界。** CDS 只覆盖条款列明的信用事件，评级下调、利差走阔或流动性恶化不一定触发赔付；重组、参考债务替换和交付义务会把“同一发行人”拆成不同风险。保护买方仍承担卖方对手方风险，卖方则承担跳空和集中度风险。CDS 不是债券保险，也不能把主权 CDS 的点差直接当成违约概率。

### 信用指数：一篮子 CDS、滚动序列与基差

**定义。** CDX 和 iTraxx 是可交易的 CDS 指数：CDX 覆盖北美和新兴市场，iTraxx 覆盖欧洲、亚洲和中东非洲；指数由规则选出一篮子单名 CDS，按半年滚动一个新序列，并有不同期限和分层[6][7]。指数点差是成分点差的加权结果，不是某一家发行人的信用价差。

**机制。** 买保护的人支付指数点差，获得一篮子信用事件的保护；卖保护的人收取点差，承担篮子内任一名字的事件赔付。指数每半年滚动，新旧序列的成分和流动性不同；信用事件通过拍卖结算，事件名字从篮子中移除或按规则处理。指数还可以切成分层（tranches），把同一篮子的信用风险按优先顺序分配[6]。指数点差走阔时，保护买方获得市值收益，但 carry 成本继续发生。

**例子。** 名义 1,000 万美元的五年期 CDX 投资级指数，点差 60 个基点，保护买方每年支付 6 万美元。若点差走阔 10 个基点、风险久期约 4.5，保护买方市值收益约 10bp×4.5×1,000 万＝4.5 万美元，但一年 carry 仍付 6 万美元；点差不变时，收益为负 carry。若篮子内一个名字发生信用事件，按拍卖结算，指数不是“一家违约就全损”，也不是“永远不会损失”。均为教学假设。

**边界。** 指数是篮子，不是单名 CDS，也不是债券基金；指数与自己的债券组合之间存在成分、期限、优先级和流动性基差，不能用指数点差直接给组合定价。新旧序列、分层、拍卖规则和信用事件定义都会改变结果；指数流动性好不等于每个成分都能随时对冲。

### 通胀工具：TIPS、盈亏平衡与通胀互换

**定义。** TIPS 是美国财政部发行的通胀挂钩债券：本金按 CPI 调整，票息按调整后本金支付，到期时如果本金因通缩低于原始本金，仍按原始本金偿还[8]。盈亏平衡通胀率是同期限名义国债收益率减 TIPS 实际收益率，表示两者回报相等的通胀率[9]。通胀互换则是固定通胀率与真实 CPI 通胀率之间的交换，通常到期净额结算；通胀上限和下限再把收益截断[10]。

**机制。** TIPS 把本金和票息连接到 CPI，投资者承担的是实际利率、流动性、税收和 CPI 口径风险，而不是名义购买力风险。盈亏平衡不是单纯的通胀预期，它包含通胀风险溢价和 TIPS 流动性溢价，所以可能高于或低于真实预期[9]。通胀互换把固定腿和浮动腿的净额在到期结算，浮动腿挂钩非季调 CPI，并有约三个月的指数滞后；因此同样叫“通胀”，TIPS、零息通胀互换和同比通胀互换覆盖的时间段不同[10]。

**例子。** 10 万美元 TIPS，实际票息 2%，CPI 一年上涨 4%，调整后本金 10.4 万美元，当年票息 2,080 美元；若 CPI 下跌 4%，票息按 9.6 万美元算是 1,920 美元，但到期本金仍有 10 万美元下限[8]。名义国债收益率 4.5%、同期限 TIPS 实际收益率 2.0%，盈亏平衡约 2.5%；若实际通胀 3.5%，TIPS 回报比名义国债高约 1 个百分点。通胀互换名义 1,000 万美元、收取固定 2.5%、支付实际 3.5%，净付 1% 即 10 万美元；若实际 1.5%，净收 10 万美元。均为教学假设，未计税收、费用和滞后月份。

**边界。** 盈亏平衡不是通胀预测，不能把 2.5% 直接当成未来 CPI；通胀风险溢价和流动性溢价会让它偏离预期[9]。TIPS 有到期通缩下限，但期间票息仍随调整后本金下降，且通胀调整在联邦税上可能当年计入[8]。通胀互换有对手方、抵押品、指数滞后和 CPI 口径风险；上限和下限会截断收益，也可能让投资者在通胀刚好落在区间外时承担机会成本。

### 结构化票据：本金保护、参与率与障碍

**定义。** 结构化票据是“债务工具加嵌入式衍生条款”的证券，回报挂钩股票、指数、利率、商品或汇率；常见条款包括本金保护、参与率、收益上限、敲入/障碍、自动赎回和 worst-of[11]。本金保护通常是“到期时”的保护，而且只对发行人（及担保人，如有）的信用成立；它不是存款保险，也不是随时可按面值卖出的承诺[11]。

**机制。** 票据用一个固定收益部分承载本金和条件票息，用剩余部分买入或卖出期权，形成参与、封顶和障碍。参与率决定标的涨幅中有多少传给投资者，上限把超过部分截断，敲入条款在标的跌破某个水平后改变到期赔付，自动赎回则在某个观察日提前结束。发行人把发行价定在估计价值之上，差额覆盖销售、结构设计和对冲成本，所以二级市场卖出可能立即折价[11]。

**例子。** 10 万美元、3 年期票据，到期本金保护以发行人履约为条件，参与率 50%，指数涨幅上限 20%，敲入水平为初始水平的 70%。若指数三年涨 30%，参与收益按 20% 上限计算为 10%，到期拿 11 万美元；若指数跌 40% 并跌破 70% 敲入线，到期可能按 1:1 承担跌幅，只拿 6 万美元；若指数跌 25% 但没有跌破敲入线，到期仍可能拿回 10 万美元。若票据在第一个观察日达到自动赎回条件，发行人提前按约定价赎回，投资者拿回本金加条件票息，但失去后续参与。均为教学假设，未计费用和税费。

**边界。** “100% 本金保护”只在到期和发行人履约时成立，提前卖出、发行人违约、worst-of 条款或敲入都可能让本金低于面值[11]。评级是发行人或其他层级的信用评级，不是对标的、障碍或流动性的保证；worst-of 票据的赔付取决于一篮子中表现最差的那一个，不是平均表现[12]。结构化票据不是存款，也不是持有标的资产；发行价、二级市场价和估计价值是三个不同数字。

### CFD 与路径依赖：保证金、融资与强平

**定义。** 差价合约（CFD）是给持有人标的价、水平或价值的多空暴露，并以现金结算的衍生合约；ESMA 的定义把它与期权、期货、互换和远期利率协议区分开[13]。投资者不取得标的资产，只与经纪商或交易对手结算价格差，并按保证金和融资条款维持头寸。

**机制。** CFD 的杠杆让名义敞口远大于保证金：价格小幅反向变动就会吃掉大部分权益，经纪商在保证金低于维持水平时强制平仓；持仓过夜还要支付或收取融资费，买卖价差和滑点另计[13]。路径依赖指结果不只取决于期末价格，还取决于价格走过的路径：一次临时下跌可能触发强平，即使之后价格回到原点；跳空可能跳过止损；自动赎回、敲入和 worst-of 票据也把路径写进条款。CFD 的终端赔付看起来是线性的，但保证金和融资让它事实上路径依赖。

**例子。** 账户权益 1 万美元，10 倍杠杆买入名义 10 万美元的指数 CFD。标的下跌 5%，损失 5,000 美元，权益剩 5,000 美元；下跌 10%，损失 1 万美元，权益归零；若经纪商在保证金降到维持水平时强平，账户可能在反弹前就被关闭。融资费按名义 10 万美元、年化 5% 计算约 5,000 美元/年，等于账户权益的一半；价差和滑点再叠加。若价格先跌 12% 触发强平、随后反弹 15%，投资者仍已离场。均为教学假设，未计税费和隔夜费的具体计息规则。

**边界。** CFD 不是股票所有权：没有投票权、分红权和股东权利，交易对手是经纪商，承担经纪商信用风险。杠杆上限、强平比例、负余额保护和销售限制因辖区而异，不能把欧盟的 30:1 到 2:1 上限当成全球统一规则[13]。负余额保护也不是所有市场都有；CFD 不适合把短期杠杆当成长期储蓄替代。

七类工具的共同读法是三问：交换的是什么风险，结算是本金、净额还是保证金，哪一部分风险仍留在现货或资产负债表上。名称相同不代表条款相同，读产品文件比记产品名称更重要。

## 图解

下面四张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">互换定价与结构化分层：机制链</title>
    <desc id="fig-batch-chain-desc">互换定价与结构化分层 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">互换定价与结构化分层：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">互换把两笔现金流交换</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">，结构化产品再把底层…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">互换把两笔现金流交</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">换，结构化产品再把</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">底层资产切成不同优</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">先顺序；定价核心是</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">净现值、对手方和条…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：互换（swap）是两</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">个交易对手按名义本金…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：互换（swap）是</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">两个交易对手按名义</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本金交换现金流的合</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">约。利率互换通常一</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">方付固定利率、收浮…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设名义本金 1</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">亿元，利率互换固定端…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设名义本金 1</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">亿元，利率互换固定</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">端 3.0%，浮动端为</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">SOFR 2.5%，每年结</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">算一次。固定端支付…</text>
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
  <figcaption>图 1：互换定价与结构化分层的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">互换定价与结构化分层：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">互换定价与结构化分层：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，互换的名义本金不是风险金额</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，重置成本和抵押品才是。第二，净</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">额结算只在同一对手方、同一协议下</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">有效，跨协议不能自动抵销。第三…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，互换的名义本金不是风险金额</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，重置成本和抵押品才是。第二，净</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">额结算只在同一对手方、同一协议下</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">有效，跨协议不能自动抵销。第三…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 2：互换定价与结构化分层的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">互换定价与结构化分层：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">互换定价与结构化分层：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">互换把两笔现金流交换，结</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">构化产品再把底层资产切成…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，互换的名义本金不是</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">风险金额，重置成本和抵押…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，互换的名义本金不是风险金额，重</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">置成本和抵押品才是。第二，净额结算只…</text>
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
  <figcaption>图 3：互换定价与结构化分层的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-037-swaps-pricing-and-structured-tranching-example-title fig-037-swaps-pricing-and-structured-tranching-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-037-swaps-pricing-and-structured-tranching-example-title">算例三行卡：利率互换：固定腿、浮动腿与净额</title>
    <desc id="fig-037-swaps-pricing-and-structured-tranching-example-desc">读图路径：三行分别给出关键数字、单位和算例条件；不是市场数据。</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算例三行卡</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单位为文中标注；样本为本文教学假设</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">固定腿支付</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">300 万元</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">1 亿元 × 3.0%</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">浮动腿收取</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">250 万元</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">1 亿元 × 2.5%</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">净支付</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">50 万元</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">300 − 250</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">只看数量关系，不构成预测或投资建议</text>
  </svg>
  <figcaption>图 4：互换看净额，不看名义本金。单位为文中标注；样本为本文教学假设，不是市场或统计数据；只用于展示数量关系。</figcaption>
</figure>

## 练习

1. **概念辨别：** 概念辨别：为什么互换的名义本金不是最大损失？
2. **计算或推理：** 计算：名义 1 亿元、固定 3.0%、浮动 2.5%，一年净结算多少？
3. **适用条件：** 适用条件：结构化票据的评级为什么不能当成保本？
4. **来源复核（高阶）。** 在《互换定价与结构化分层》中，核心来源[1]《Swaps Report Data Dictionary》（U.S. Commodity Futures Trading Commissi…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：MKT-020 互换与结构化产品：本文的相邻主文，先读它再读本补篇。请结合《互换定价与结构化分层》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **概念自测。** 用 2—3 句话解释《互换定价与结构化分层》的核心概念，并写出一个前提条件或适用边界。
7. **图表自测。** 读《互换定价与结构化分层》的图 1：互换定价与结构化分层：机制链。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。
8. **摘要复述（1）。** 用 2—3 句话复述《互换定价与结构化分层》的核心问题与结论，并指出一个限制条件。
9. **摘要复述（2）。** 用 2—3 句话复述《互换定价与结构化分层》的核心问题与结论，并指出一个限制条件。
10. **摘要复述（3）。** 用 2—3 句话复述《互换定价与结构化分层》的核心问题与结论，并指出一个限制条件。
11. **摘要复述（4）。** 用 2—3 句话复述《互换定价与结构化分层》的核心问题与结论，并指出一个限制条件。

<details>
<summary>参考答案</summary>

**1.** 名义本金只用于计算利息，实际风险是利率变动后的重置成本和违约损失；抵押品可以降低但不能消除。

**2.** 固定付 300 万元，浮动收 250 万元，净付 50 万元。

**3.** 评级针对发行人或其他层级，不覆盖标的下跌、障碍触发和流动性风险；本金可能按条款减少。

**4.** 参考答案：来源[1]为 U.S. Commodity Futures Trading Commission 的《Swaps Report Data Dictionary》（https://www.cftc.gov/MarketReports/SwapsReports/DataDictionary/index.htm，访问日期 2026-11-05），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：MKT-020 互换与结构化产品：本文的相邻主文，先读它再读本补篇。结合本文的核心内容：互换（swap）是两个交易对手按名义本金交换现金流的合约。 作答时还应写出边界或反例：第一，互换的名义本金不是风险金额，重置成本和抵押品才是。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：互换（swap）是两个交易对手按名义本金交换现金流的合约。 边界或前提：第一，互换的名义本金不是风险金额，重置成本和抵押品才是。

**7.** 参考答案：图 1「互换定价与结构化分层：机制链」。图注：图 1：互换定价与结构化分层的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。

**8.** 参考答案：互换把两笔现金流交换，结构化产品再把底层资产切成不同优先顺序；定价核心是净现值、对手方和条款。

**9.** 参考答案：互换把两笔现金流交换，结构化产品再把底层资产切成不同优先顺序；定价核心是净现值、对手方和条款。

**10.** 参考答案：互换把两笔现金流交换，结构化产品再把底层资产切成不同优先顺序；定价核心是净现值、对手方和条款。

**11.** 参考答案：互换把两笔现金流交换，结构化产品再把底层资产切成不同优先顺序；定价核心是净现值、对手方和条款。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-037-01"></div>

<div data-photo="PH-MKT-037-02"></div>

<div data-photo="PH-MKT-037-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Commodity Futures Trading Commission | 用于核对“互换定价与结构化分层”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 同一页也列出总收益互换和其他商品（含商品互换）类别，用于品种谱系表的分类。 |
| [2] Bank for International Settlements | 用于核对“互换定价与结构化分层”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] U.S. Securities and Exchange Commission (EDGAR) | 用于核对“互换定价与结构化分层”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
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
| [14] International Swaps and Derivatives Association, Inc. | 单名 CDS 确认书对参考债务/标准参考债务的最佳实践；同一参考实体和优先级但参考债务不同的 CDS 可能无法完全对冲，标准参考债务用于降低这种不一致。 |
| [15] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [16] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [17] World Bank | 世界银行世界发展指标（WDI）“Net financial flows, IDA (NFL, current US$)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [18] World Bank | 世界银行公开指标“International aid disbursed to basic education, WFP to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [19] World Bank | 世界银行公开指标“International aid disbursed to basic education, DANIDA to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [20] World Bank | 世界银行公开指标“International aid disbursed to basic education, BEI to Albania (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [21] World Bank | 世界银行公开指标“International aid disbursed to basic education, AFD to Burkina Faso (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Commodity Futures Trading Commission. *Swaps Report Data Dictionary*. U.S. Commodity Futures Trading Commission. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.cftc.gov/MarketReports/SwapsReports/DataDictionary/index.htm>（访问日期：2026-11-05）
2. Bank for International Settlements. *OTC derivatives statistics at end-June 2025*. Bank for International Settlements. BIS terms: non-commercial download, display and redistribution allowed with attribution. <https://www.bis.org/publ/otc_hy2512.htm>（访问日期：2026-11-05）
3. BofA Finance LLC; Bank of America Corporation. *Notes Linked to One or More Common Equity Securities (424B2 product supplement)*. U.S. Securities and Exchange Commission (EDGAR). U.S. public information; copying and further distribution allowed. <https://www.sec.gov/Archives/edgar/data/1682472/000119312522315468/d427660d424b2.htm>（访问日期：2026-10-30）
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
14. International Swaps and Derivatives Association, Inc.. *Best Practices for Single-name Credit Default Swap Confirmations Regarding Reference Obligation or Standard Reference Obligation*. International Swaps and Derivatives Association, Inc.. © 2024 International Swaps and Derivatives Association, Inc. All rights reserved. Linked summary only.. <https://www.isda.org/a/UDQgE/ISDA-Best-Practices-for-Single-name-RO-SRO-CDS-Confirmation-091824.pdf>（访问日期：2026-11-24）
15. U.S. Commodity Futures Trading Commission. “Commitments of Traders reports.” <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）

16. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
17. World Bank. *Net financial flows, IDA (NFL, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.MIDA.CD>（访问日期：2026-12-19）
18. World Bank. *International aid disbursed to basic education, WFP to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.17_ETH.BAS.AID.WFP>（访问日期：2026-12-19）
19. World Bank. *International aid disbursed to basic education, DANIDA to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_AFG.BAS.AID.DANIDA>（访问日期：2026-12-19）
20. World Bank. *International aid disbursed to basic education, BEI to Albania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_ALB.BAS.AID.BEI>（访问日期：2026-12-19）
21. World Bank. *International aid disbursed to basic education, AFD to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_BFA.BAS.AID.AFD>（访问日期：2026-12-19）
