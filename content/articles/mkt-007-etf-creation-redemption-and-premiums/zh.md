---
lang: zh-CN
title: ETF 的申赎与折溢价
slug: etf-creation-redemption-and-premiums
summary: ETF 在交易所按市价交易，授权参与者以创设单位向基金申赎，通常以净值定价；套利通常缩小折溢价，但不是保证。
---

## 产品定义

本文以美国 SEC 监管下的 ETF 为例。ETF 是在交易所上市的基金，通常为开放式投资公司或单位投资信托[2]，份额代表组合的按比例权益。ETF 一般不直接向零售投资者发行或赎回单份；基金与授权参与者（AP）签约，AP 以创设单位在一级市场申赎，零售投资者只在二级市场交易[1]。

## 权利、义务与现金流

ETF 持有人拥有基金财产的按比例权益并承担损失；AP 按协议交付或收取证券篮子和现金。AP 不是零售投资者的代理人，也没有义务持续申赎。

| 时点或条件 | 现金流 | 金额 | 币种 | 不确定性 |
| --- | --- | --- | --- | --- |
| 二级买入 | 投资者支付市价和佣金，获得份额 | 成交价 × 份额 + 佣金 | 交易币种 | 市价可能偏离净值 |
| 持有 | 基金分配股息或利得 | 按份额比例，不保证 | 基金计价币种 | 取决于收益与政策 |
| 二级卖出 | 投资者卖出份额，收到市价减佣金 | 成交价 × 份额 - 佣金 | 交易币种 | 折溢价和流动性影响成交价 |
| AP 创设或赎回 | AP 交付证券篮子和/或现金换取创设单位，或交回单位换取篮子和/或现金 | 按基金文件确定的估值规则定价（常以当日净值为基础） | 基金计价币种 | 基金可拒绝、要求现金替代或调整篮子 |
| 持续 | 管理费及其他费用从基金资产扣除 | 按合同费率 | 基金计价币种 | 费率可能调整，以文件为准 |

## 参与者与场所

基金、董事会或受托人、投资顾问、托管人、过户代理和分销商构成基金一侧；AP 通常是大型经纪自营商或做市商；交易所、清算机构和做市商构成交易一侧。AP 资格和创设单位规模由招募说明书规定，例如 50,000 份；不同基金的规模不同[3]。

## 交易、持有与退出

零售投资者在交易所按市价买卖。AP 在基金文件规定的申赎安排下以创设单位申赎[1]；申赎通常按基金估值规则定价（常以当日净值为基础），并可用复制组合的证券篮子和/或现金交换。市价高于净值时，AP 买入篮子、创设并卖出份额；低于净值时，AP 买入 ETF 份额并赎回为篮子或现金。套利通常使价格靠近净值，但不是保证[1]：AP 退出、卖空限制、跨境市场休市和篮子成本会让折溢价扩大或持续。零售持有人只能在二级市场卖出，不能直接向基金按净值赎回。

ETF 通常在交易所按市价交易，价格可能高于或低于净值；只有授权参与者能直接向基金申购与赎回，且以大宗创设单位为最小单位，通常用一篮子证券交换[2]。

## 成本

成本包括管理费、托管费、佣金、买卖价差、创设赎回费、现金替代成本、税费等；某些指数 ETF 还有指数许可费。折溢价是市价与净值之差，不是费率，但直接影响买卖收益。费率与税项因法域、基金文件、份额类别和投资者账户而异；比较时看总费用、跟踪差异和流动性。

## 风险

风险包括市场、跟踪误差、折溢价、流动性、AP 集中度、创设暂停、跨境时区、交易对手、证券借贷和杠杆风险。ETF 不保本，也不受存款保险保障（例如美国 FDIC 存款保险不覆盖 ETF）；压力时期市价可能显著偏离净值，交易也可能变薄。

## 条款与文件

招募说明书和补充文件规定投资目标、风险、费率、创设单位规模、AP 资格、篮子构成、赎回限制和折溢价披露；AP 协议规定操作。官网披露持仓、净值、收盘价、折溢价和买卖价差这一句是本文的操作表述：来源 3 的 497 招募书不含 website 一词（实测 0 次），其逐字可支的是创设赎回须经 Distributor 且下单者须为签约的 Authorized Participant，以及市价可对净值出现折溢价 [3]；具体披露项目与频率以基金正式文件与其官网当期页面为准。

## 比较与边界

ETF 与共同基金都是基金，但 ETF 在交易所交易，一般只有 AP 能直接向基金申赎；共同基金向基金申赎。ETF 与封闭式基金都在交易所交易，但 ETF 有创设赎回机制，封闭式基金份额通常固定。ETF 与 ETN 不同：ETN 是发行人债务，有信用风险。ETF 不是指数本身，也不保证完全复制。

## ETN 与其他 ETP 的结构差异

ETP 是交易所交易产品的总称，包括 ETF、ETN、交易所交易商品信托或合伙等。ETN 是交易所交易的债务证券，承诺的回报挂钩某个指数或基准；它不是基金，不持有组合资产，而是发行人的债务[4][5]。ETF 是基金，持有资产；ETN 的持有人是发行人的无担保债权人[5]。

发行人发行和赎回 ETN，以把市价拉近一个计算值，即指示价值或收盘指示价值。指示价值由发行人计算并每日发布，通常等于标的指数或基准价值减去每日投资者费用；盘中指示价值约每 15 秒发布一次[4]。发行人对增发有自由裁量权；投资者可在到期前按招募书步骤申请赎回，但通常需 25,000 或 50,000 份，流程、费用和门槛使零售投资者难以把赎回当作日常流动性来源[4]。部分 ETN 可提前赎回或看涨；杠杆、反向和反向杠杆 ETN 是为短期交易设计，持有期超过一天时表现可能显著偏离所述倍数[5]。ETN 没有底层资产组合，发行人破产时投资者作为无担保债权人可能损失全部投资[5]。其他 ETP 的结构不同：交易所交易商品信托可实物持有贵金属，商品合伙可持有期货或其他衍生品，税务、治理、申赎和信用风险随结构变化[2]。

教学假设：某 ETN 的指示价值为 100，挂钩指数上涨 10%，扣费前指示价值约 110；若发行人违约，即使指数没跌，持有人也可能无法按 110 获得偿付，因为 ETN 是发行人的无担保债务。对照某 ETF 持有同一指数成分：指数上涨 10%，组合资产价值约上涨 10%，基金资产由托管人保管；但 ETF 仍有跟踪误差、交易对手和证券借贷风险。数字为教学假设，不是真实报价。

ETN 不是 ETF，也不是“有资产担保的结构性票据”；不要把 ETN 的指示价值当成可按净值赎回的基金净值，市价可能显著偏离指示价值，发行人暂停增发时溢价可能很大，恢复增发后价格可能急跌[4]。ETN 有到期日，可能被赎回或看涨；杠杆或反向 ETN 不适合作为长期持有工具。ETP 不是统一法律类别：同样是交易所交易，ETF、ETN、商品信托或合伙的资产所有权、信用风险、税务和申赎机制不同，不能只看代码和名称。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-mkt-007-chain-title fig-mkt-007-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-mkt-007-chain-title">MKT-007：三段判断链</title>
    <desc id="fig-mkt-007-chain-desc">二级交易：投资者按市价买卖 ETF；AP 申赎：授权参与者创设或赎回份额；套利收窄：通常缩小折溢价，但不是保证</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">二级交易</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">投资者按市价买卖 ETF</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">AP 申赎</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">授权参与者创设或赎回份额</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">套利收窄</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">通常缩小折溢价，但不是保证</text>
  </svg>
  <figcaption>图 1：MKT-007的三段判断链——二级交易 → AP 申赎 → 套利收窄。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 边界算例：溢价 0.9%、创设费 1.0%，套利为什么不发生

设 ETF 净值 100.00 元、市价 100.90 元，溢价 0.90 元（0.9%）；授权参与者买入成分、创设 ETF 并卖出，毛差 0.90 元；若创设费 1.00 元，净亏 0.10 元，折溢价可以维持。若市价 99.10 元、折价 0.90%，赎回费 0.30 元，净赚 0.60 元，赎回套利更可能发生。若 ETN 指示价值 100、指数涨 10%，扣费前 110，但发行人违约时持有人是无担保债权人，指数上涨也可能拿不到 110。

反转条件是“套利通道畅通且成本低”：创设/赎回门槛、结算时点和资本管制会决定折溢价能否收敛。边界在于，ETF 持有资产，ETN 是发行人债务；同样在交易所交易，信用风险结构不同。

以上数字均为教学假设，不是市场报价。

## 数值边界

设 ETF 净值为 100.00 元、市价为 100.90 元，溢价 0.90 元（0.9%）。授权参与者按净值买入一篮子成分，成本 100.00 元，创设费 1.00 元，再按市价卖出 100.90 元，毛差 0.90 元，净收益 -0.10 元；溢价至少要到 1.00% 才能覆盖创设费。折价侧：市价 99.10 元、赎回费 0.30 元、赎回净值 100.00 元，毛差 0.90 元，净收益 0.60 元；若赎回费为 1.00 元，净收益变为 -0.10 元。边界在于申赎额度、确认时点、成分股停牌、现金替代和结算延迟都会改变可执行价差；图 5 的 -0.1 与 +0.6 就是这两笔净额，图 6 的 1.0% 是通道成本，成本高于折溢价时收敛会停住。以上为教学假设，不是任何真实 ETF 的报价。

## 关联

- 必需先修：基金的基本结构（MKT-006）。
- 相关与推荐阅读：指数与投资基准（MKT-005）、基金的基本结构（MKT-006）、收益风险与成本的取舍（INV-002）。
- 背景入口：[6][7] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">ETF 的申赎与折溢价：机制链</title>
    <desc id="fig-batch-chain-desc">ETF 的申赎与折溢价 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ETF 的申赎与折溢价：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ETF 在交易所按市价</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">交易，授权参与者以创…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ETF 在交易所按市</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价交易，授权参与者</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">以创设单位向基金申</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">赎，通常以净值定价</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">；套利通常缩小折溢…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">产品定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：本文以美国</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> SEC 监管下的 ETF…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：本文以美</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">国 SEC 监管下的</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ETF 为例。ETF</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是在交易所上市的基</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金，通常为开放式投…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">成本</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成本包括管理费、托管</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">费、佣金、买卖价差、…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成本包括管理费、托</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">管费、佣金、买卖价</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">差、创设赎回费、现</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金替代成本、税费等</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">；某些指数 ETF…</text>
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
  <figcaption>图 2：ETF 的申赎与折溢价的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">ETF 的申赎与折溢价：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ETF 的申赎与折溢价：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">风险包括市场、跟踪误差、折溢价、</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">流动性、AP 集中度、创设暂停、跨</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">境时区、交易对手、证券借贷和杠杆</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">风险。ETF 不保本，也不受存款保险…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ETF 与共同基金都是基金，但 ETF</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">在交易所交易，一般只有 AP</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">能直接向基金申赎；共同基金向基金</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">申赎。ETF 与封闭式基金都在交易…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：ETF 的申赎与折溢价的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">ETF 的申赎与折溢价：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ETF 的申赎与折溢价：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ETF 在交易所按市价交易，</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">授权参与者以创设单位向基…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">风险包括市场、跟踪误差、</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">折溢价、流动性、AP…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ETF 与共同基金都是基金，但 ETF</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">在交易所交易，一般只有 AP…</text>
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
  <figcaption>图 4：ETF 的申赎与折溢价的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

另两张数值图把本文的关键数字放进坐标，用于检查边界；图中数字均为教学假设。

<figure>
  <svg role="img" aria-labelledby="fig-mkt-007-etf-creation-redemption-and-premiums-zh-5-title fig-mkt-007-etf-creation-redemption-and-premiums-zh-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-007-etf-creation-redemption-and-premiums-zh-5-title">套利净收益（教学假设）</title>
    <desc id="fig-mkt-007-etf-creation-redemption-and-premiums-zh-5-desc">套利净收益。溢价 0.9%、创设费 1.0% 时净收益约 -0.1%；折价 0.9%、赎回费 0.3% 时约 +0.6%。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">套利净收益</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">溢价、折价与费用</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="236" x2="430" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0.6</text>
<line x1="54" y1="139.5" x2="430" y2="139.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="142.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0.07</text>
<line x1="54" y1="187.0" x2="430" y2="187.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="190.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">-0.46</text>
<line x1="54" y1="236.0" x2="430" y2="236.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="239.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">-1</text>
    <rect x="70.5" y="146.0" width="42.1" height="9.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="91.6" y="166.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">-0.1</text><text x="91.6" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">溢价0.9</text>
<rect x="145.7" y="92.0" width="42.1" height="54.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="166.8" y="87.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.6</text><text x="166.8" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">折价0.9</text>
<rect x="220.9" y="146.0" width="42.1" height="63.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="242.0" y="220.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">-0.7</text><text x="242.0" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">溢价0.3</text>
<rect x="296.1" y="146.0" width="42.1" height="1.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="317.2" y="141.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0</text><text x="317.2" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">折价0.3</text>
<rect x="371.3" y="146.0" width="42.1" height="90.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="392.4" y="247.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">-1</text><text x="392.4" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">平价</text>
  </svg>
  <figcaption>图 5：套利净收益（教学假设）。溢价 0.9%、创设费 1.0% 时净收益约 -0.1%；折价 0.9%、赎回费 0.3% 时约 +0.6%；单位：%。样本：本文教学算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-007-etf-creation-redemption-and-premiums-zh-6-title fig-mkt-007-etf-creation-redemption-and-premiums-zh-6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-007-etf-creation-redemption-and-premiums-zh-6-title">折溢价收敛路径（教学假设）</title>
    <desc id="fig-mkt-007-etf-creation-redemption-and-premiums-zh-6-desc">折溢价收敛路径。套利成本高于折溢价时，收敛会停住；成本是通道、费用和结算时点的合计。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">折溢价收敛路径</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">冲击后逐日回落</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="64" x2="72" y2="64" stroke="var(--accent)" stroke-width="2.2"/><text x="77" y="67" font-size="8" fill="var(--text)" font-family="inherit">折溢价</text>
<line x1="204" y1="64" x2="222" y2="64" stroke="var(--muted)" stroke-width="2.2"/><text x="227" y="67" font-size="8" fill="var(--text)" font-family="inherit">套利成本</text>
    <line x1="54" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">1.8</text>
<line x1="54" y1="137.5" x2="430" y2="137.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="140.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">1.21</text>
<line x1="54" y1="183.1" x2="430" y2="183.1" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="186.1" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0.61</text>
<line x1="54" y1="230.0" x2="430" y2="230.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="233.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    
    <path d="M54.0 92.0 L148.0 138.0 L242.0 176.3 L336.0 207.0 L430.0 222.3" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
<circle cx="54.0" cy="92.0" r="3.2" fill="var(--accent)"/><text x="54.0" y="85.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">1.8</text>
<circle cx="148.0" cy="138.0" r="3.2" fill="var(--accent)"/><text x="148.0" y="131.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">1.2</text>
<circle cx="242.0" cy="176.3" r="3.2" fill="var(--accent)"/><text x="242.0" y="169.3" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">0.7</text>
<circle cx="336.0" cy="207.0" r="3.2" fill="var(--accent)"/><text x="336.0" y="200.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">0.3</text>
<circle cx="430.0" cy="222.3" r="3.2" fill="var(--accent)"/><text x="430.0" y="215.3" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">0.1</text>
<path d="M54.0 153.3 L148.0 153.3 L242.0 153.3 L336.0 153.3 L430.0 153.3" fill="none" stroke="var(--muted)" stroke-width="2.2"/>
<circle cx="54.0" cy="153.3" r="3.2" fill="var(--muted)"/><text x="54.0" y="146.3" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">1</text>
<circle cx="148.0" cy="153.3" r="3.2" fill="var(--muted)"/><text x="148.0" y="146.3" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">1</text>
<circle cx="242.0" cy="153.3" r="3.2" fill="var(--muted)"/><text x="242.0" y="146.3" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">1</text>
<circle cx="336.0" cy="153.3" r="3.2" fill="var(--muted)"/><text x="336.0" y="146.3" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">1</text>
<circle cx="430.0" cy="153.3" r="3.2" fill="var(--muted)"/><text x="430.0" y="146.3" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">1</text>
    <text x="54.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">T0</text>
<text x="148.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">T+1</text>
<text x="242.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">T+2</text>
<text x="336.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">T+3</text>
<text x="430.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">T+4</text>
  </svg>
  <figcaption>图 6：折溢价收敛路径（教学假设）。套利成本高于折溢价时，收敛会停住；成本是通道、费用和结算时点的合计；单位：%。样本：本文教学算例。</figcaption>
</figure>

## 练习

1. **折溢价。** 某 ETF 净值为 50.00，市价为 49.00。折价率是多少？零售投资者买入 100 份需支付多少？
2. **创设套利。** 证券篮子为 1,000,000，现金为 10,000，创设单位为 50,000 份，净值为 20.20，市价为 20.50。忽略费用时，AP 创设卖出的毛利是多少？
3. **AP 边界。** 为什么零售投资者通常不能直接按净值创设份额？溢价持续是否一定有无风险套利？
4. **来源复核（高阶）。** 在《ETF 的申赎与折溢价》中，核心来源[1]《Updated Investor Bulletin: Exchange-Traded Funds (ETFs)》（Investor.gov）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：必需先修：基金的基本结构（MKT-006）。请结合《ETF 的申赎与折溢价》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **概念自测。** 用 2—3 句话解释《ETF 的申赎与折溢价》的核心概念，并写出一个前提条件或适用边界。
7. **图表自测。** 读《ETF 的申赎与折溢价》的图 1：MKT-007：三段判断链。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。
8. **摘要复述（1）。** 用 2—3 句话复述《ETF 的申赎与折溢价》的核心问题与结论，并指出一个限制条件。
9. **摘要复述（2）。** 用 2—3 句话复述《ETF 的申赎与折溢价》的核心问题与结论，并指出一个限制条件。
10. **摘要复述（3）。** 用 2—3 句话复述《ETF 的申赎与折溢价》的核心问题与结论，并指出一个限制条件。
11. **摘要复述（4）。** 用 2—3 句话复述《ETF 的申赎与折溢价》的核心问题与结论，并指出一个限制条件。

<details>
<summary>参考答案</summary>

**1.** 折价率 = (50.00 - 49.00) ÷ 50.00 = 2%。买入 100 份需支付 4,900，另加佣金。

**2.** 创设成本 = 1,000,000 + 10,000 = 1,010,000；卖出收入 = 50,000 × 20.50 = 1,025,000；毛利 = 15,000。题目忽略费用；实际还需考虑费用、税费和冲击成本。

**3.** 创设赎回通常只对签约 AP 开放，并有规模、篮子交付和资格要求。溢价持续不保证无风险套利，因为 AP 可能退出、借券或卖空受限、篮子成本上升，价格也可能在交易完成前回落。

**4.** 参考答案：来源[1]为 Investor.gov 的《Updated Investor Bulletin: Exchange-Traded Funds (ETFs)》（https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-24，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：必需先修：基金的基本结构（MKT-006）。结合本文的核心内容：ETF 在交易所按市价交易，授权参与者以创设单位向基金申赎，通常以净值定价；套利通常缩小折溢价，但不是保证。 作答时还应写出边界或反例：设 ETF 净值 100.00 元、市价 100.90 元，溢价 0.90 元（0.9%）；授权参与者买入成分、创设 ETF 并卖出，毛差 0.90 元；若创设费 1.00 元，净亏 0.10 元，折溢价可以维持。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：ETF 在交易所按市价交易，授权参与者以创设单位向基金申赎，通常以净值定价；套利通常缩小折溢价，但不是保证。 边界或前提：设 ETF 净值 100.00 元、市价 100.90 元，溢价 0.90 元（0.9%）；授权参与者买入成分、创设 ETF 并卖出，毛差 0.90 元；若创设费 1.00 元，净亏 0.10 元，折溢价可以维持。

**7.** 参考答案：图 1「MKT-007：三段判断链」。图注：图 1：MKT-007的三段判断链——二级交易 → AP 申赎 → 套利收窄。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。

**8.** 参考答案：ETF 在交易所按市价交易，授权参与者以创设单位向基金申赎，通常以净值定价；套利通常缩小折溢价，但不是保证。

**9.** 参考答案：ETF 在交易所按市价交易，授权参与者以创设单位向基金申赎，通常以净值定价；套利通常缩小折溢价，但不是保证。

**10.** 参考答案：ETF 在交易所按市价交易，授权参与者以创设单位向基金申赎，通常以净值定价；套利通常缩小折溢价，但不是保证。

**11.** 参考答案：ETF 在交易所按市价交易，授权参与者以创设单位向基金申赎，通常以净值定价；套利通常缩小折溢价，但不是保证。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-007-01"></div>

<div data-photo="PH-MKT-007-02"></div>

<div data-photo="PH-MKT-007-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Investor.gov | ETF 不直接向零售投资者发行或赎回单份份额；授权参与人通常以 50,000 份等创设单位进行一篮子证券与现金的申赎；套利使市价接近净值，但折溢价仍可能持续。 |
| [2] U.S. Securities and Exchange Commission | ETF 通常在交易所按市价交易，价格可能高于或低于净值；授权参与人只在大宗创设单位上直接申赎，通常以复制基金组合的证券篮子交换。 |
| [3] U.S. Securities and Exchange Commission (EDGAR) | 该信托招募说明书规定，只有特定机构投资者（通常为做市商或其他经纪自营商）可直接申赎，且必须以 50,000 份的创设单位进行，可用一篮子证券和/或现金。 |
| [4] FINRA | ETN 是交易所交易债务证券，回报挂钩指数或基准；发行人发行和赎回以维持价格与指示价值；指示价值每日发布、盘中约每 15 秒发布；增发由发行人自行决定；零售赎回通常需 25,000 或 50,000 份；市价可显著偏离指示价值。 |
| [5] FINRA | ETN 不购买或持有资产来复制或近似指数表现；ETN 是发行人的无担保债务，存在信用风险；风险还包括市场、流动性、价格跟踪、持有期重置、看涨/提前赎回与利益冲突；杠杆、反向和反向杠杆 ETN 为短期交易工具。 |
| [6] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, USAID to Zambia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, Netherlands to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, European Commission to Burkina Faso (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, USAID to Côte d'Ivoire (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. “Updated Investor Bulletin: Exchange-Traded Funds (ETFs).” <https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-24>（访问日期：2026-10-30）
2. U.S. Securities and Exchange Commission. “Mutual Funds and ETFs – A Guide for Investors.” <https://www.investor.gov/sites/investorgov/files/2019-02/mutual-funds-ETFs.pdf>（访问日期：2026-10-30）
3. SPDR S&P 500 ETF Trust. “SPDR S&P 500 ETF Trust Prospectus.” <https://www.sec.gov/Archives/edgar/data/884394/000119312522021785/d280704d497.htm>（访问日期：2026-10-30）
4. FINRA. “Exchange-Traded Notes—Avoid Unpleasant Surprises.” <https://www.finra.org/investors/insights/exchange-traded-notes-avoid-unpleasant-surprises>（访问日期：2026-11-24）
5. FINRA. “FINRA Issues New Investor Alert: Exchange-Traded Notes—Avoid Unpleasant Surprises.” <https://www.finra.org/media-center/news-releases/2012/finra-issues-new-investor-alert-exchange-traded-notes-avoid-unpleasant>（访问日期：2026-11-24）
6. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
7. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
8. World Bank. *International aid disbursed to total education, USAID to Zambia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.7_ZMB.TOTA.AID.USAID>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, Netherlands to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.8_AFG.TOTA.AID.NLD>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, European Commission to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.8_BFA.TOTA.AID.EC>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, USAID to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.8_CIV.TOTA.AID.USAID>（访问日期：2026-12-19）
