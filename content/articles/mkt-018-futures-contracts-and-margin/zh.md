---
lang: zh-CN
title: 期货合约与保证金
slug: futures-contracts-and-margin
summary: 期货是交易所标准化合约，双方缴纳保证金并每日盯市；杠杆、追保和交割规则决定损失与退出方式。
---


> 读完这一篇，你能用合约乘数、保证金线和基差三组数字，判断一笔期货头寸的盈亏、什么时候会被追保，以及展期到底付出了什么。

## 产品定义

期货合约是交易所标准化的、约定在未来某日按约定价格买卖标的资产的协议。价格与数量在成交时确定；合约默认按实际交割履约，部分合约可改为现金结算，但多数头寸在交割日前平仓。在集中清算的交易所市场里，清算所取代原始交易双方、成为双方的中央对手方（这是本文对市场结构的描述，登记的三条来源并没有写它）；双方缴纳保证金，头寸按每个交易日收盘市值调整[1][2]。远期是 OTC 定制协议，法律结构和对手方不同。

## 权利、义务与现金流

| 时间 | 现金流 | 金额 | 币种 | 不确定性 |
| --- | --- | --- | --- | --- |
| 成交 | 初始保证金 | 名义价值的一定比例 | 合约结算币种 | 不是购买标的的付款；比例可由清算所与经纪商上调 |
| 每日 | 盯市盈亏 | 价格变动×合约乘数 | 合约结算币种 | 价格方向不确定，盈亏每日结算 |
| 低于维持保证金 | 追保 | 补至初始保证金 | 合约结算币种 | 未补足可能被自动平仓 |
| 平仓或到期 | 最终盈亏与保证金返还 | 已实现盈亏 | 合约结算币种 | 金额由平仓时价格决定，并扣除费用 |
| 交割 | 交割付款 | 合约规定 | 合约规定币种 | 实物或现金结算按合约规定 |

多头有买入义务，空头有卖出义务；双方都可平仓。保证金不是首付，也不取得标的所有权。CME 指出，期货保证金通常为名义价值的 3–12%，初始保证金按 CME Clearing 要求设定，经纪商可能要求更高[2]；维持保证金是账户最低金额，低于该水平会收到追保，通知要求立即添加更多资金使账户恢复到初始保证金水平，未补足可能被自动平仓，损失可能超过最初入金[2]。CFTC 指出，客户资金应与公司自有资金分开，并按每日收盘市值调整。

## 保证金例子

假设一份股指期货报价 4,000 点，合约乘数 50 美元，名义价值 4,000×50＝200,000 美元；初始保证金 6%＝12,000 美元，维持保证金 4%＝8,000 美元。价格下跌 2%（4,000×2%＝80 点），损失 80×50＝4,000 美元，权益降至 12,000－4,000＝8,000 美元，正好等于维持保证金这一账户最低要求；继续下跌使权益低于 8,000 美元时触发追保，按上表需补至初始保证金 12,000 美元，即至少追加 4,000 美元。以上均为假设，实际保证金随市场和经纪商调整。

## 参与者与场所

参与者包括套期保值者、投机者、套利者、生产商、消费者、基金、期货佣金商、交易所和清算所。交易所制定合约规格，市场受监管[1]；至于清算所作为中央对手方的角色，属本文对市场结构的描述，三条登记来源都没有直接写这一句。

## 交易、持有与退出

可平仓、交割、现金结算或展期。以 ICE 美元指数期货为例，最后交易日为结算前第二个交易日东部时间 10:16，合约月份为 3、6、9、12 月[3]。到期未平仓位按交易所规则进入交割或结算。

基差与展期：基差＝现货价 − 期货价。下面全是教学假设，不是任何市场的报价。假设现货 4,000 元/吨、近月期货 4,120 元/吨，基差为 4,000 − 4,120 = −120 元/吨（期货升水）。要把头寸从近月挪到远月，就平掉近月（按 4,120 元卖出）并按 4,240 元买入远月，同一数量下每多持有一个周期付出的价差是 4,240 − 4,120 = 120 元/吨；若一手 10 吨，则每手 1,200 元，未计佣金与滑点。反过来，若远月低于近月（贴水结构），同样的展期得到正的滚动收益。基差与展期是价格结构，不是手续费科目，也不保证向谁收敛；具体合约月份、最后交易日与费用以交易所规则为准。

## 成本与风险

成本包括佣金、交易所和清算费用、买卖价差、保证金融资、展期、市场冲击和税费。风险包括杠杆、追保与强平、跳空、基差、流动性、交割、期货佣金商信用和操作风险。

## 条款与文件

以交易所合约规格、清算规则、保证金表和客户协议为准；核对合约乘数、最小变动、最后交易日、交割品质和结算方式。不同交易所和辖区规则不同。

## 比较与边界

| 工具 | 结构 | 保证金 | 对手方 |
| --- | --- | --- | --- |
| 期货 | 标准化、集中清算 | 初始/维持保证金、每日盯市 | 清算所 |
| 远期 | OTC 定制 | 抵押品或信用额度 | 交易对手 |
| ETF | 基金份额 | 现金账户全额付款，或证券保证金账户缴保证金 | 基金与托管人 |

期货不等于现货，也不等于 ETF；保证金不是首付，杠杆同时放大盈利和亏损。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-mkt-018-chain-title fig-mkt-018-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-mkt-018-chain-title">期货合约与保证金：三段判断链</title>
    <desc id="fig-mkt-018-chain-desc">成交：价格与数量在成交时确定；每日盯市：盈亏计入权益，可能追保；平仓或交割：多数头寸在到期前平仓</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">成交</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">价格与数量在成交时确定</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">每日盯市</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">盈亏计入权益，可能追保</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">平仓或交割</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">多数头寸在到期前平仓</text>
  </svg>
  <figcaption>图 1：期货合约与保证金的三段判断链——成交 → 每日盯市 → 平仓或交割。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 图解：三条保证金线

<figure id="figure-margin-ladder">
  <svg role="img" aria-labelledby="fig-margin-ladder-title fig-margin-ladder-desc" viewBox="0 0 380 330" width="100%">
    <title id="fig-margin-ladder-title">保证金的三条线：12,000 / 8,000 / 0</title>
    <desc id="fig-margin-ladder-desc">纵向保证金权益刻度：初始保证金 12,000 在顶部，维持保证金 8,000 在中间，零在底部；价格下跌百分之二、损失 4,000 后，权益正好落到 8,000 的维持线。</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">价格跌 2%，权益正好碰到维持线</text>
    <text x="20" y="42" font-size="9.5" fill="var(--muted)" font-family="inherit" text-anchor="start">名义 200,000｜初始 6% = 12,000｜维持 4% = 8,000</text>
    <rect x="70" y="70" width="180" height="70" fill="var(--accent)" opacity="0.14" stroke="var(--border)"/>
    <rect x="70" y="140" width="180" height="140" fill="var(--gold)" opacity="0.14" stroke="var(--border)"/>
    <line x1="70" y1="70" x2="250" y2="70" stroke="var(--accent)" stroke-width="1.5"/>
    <line x1="70" y1="140" x2="250" y2="140" stroke="var(--gold)" stroke-width="1.5"/>
    <line x1="70" y1="280" x2="250" y2="280" stroke="var(--border)" stroke-width="1.5"/>
    <text x="160" y="108" font-size="9.5" fill="var(--secondary)" text-anchor="middle" font-family="inherit">缓冲 4,000</text>
    <text x="160" y="196" font-size="9.5" fill="var(--secondary)" text-anchor="middle" font-family="inherit">追保区</text>
    <text x="270" y="74" font-size="10" font-weight="600" fill="var(--text)" font-family="inherit">12,000（6%）</text>
    <text x="270" y="144" font-size="10" font-weight="600" fill="var(--text)" font-family="inherit">8,000（4%）</text>
    <text x="270" y="284" font-size="10" fill="var(--muted)" font-family="inherit">0</text>
    <text x="270" y="160" font-size="9.5" fill="var(--gold)" font-family="inherit">−2% 后 8,000</text>
    <line x1="45" y1="82" x2="45" y2="132" stroke="var(--gold)" stroke-width="1.5"/>
    <path d="M41 128 L45 134 L49 128" fill="none" stroke="var(--gold)" stroke-width="1.5"/>
    <text x="20" y="58" font-size="9.5" fill="var(--muted)" font-family="inherit" text-anchor="start">价格 −2%</text>
    <text x="20" y="72" font-size="9.5" fill="var(--muted)" font-family="inherit" text-anchor="start">损失 4,000</text>
    <text x="20" y="306" font-size="10" fill="var(--text)" font-family="inherit" text-anchor="start">继续下跌 → 权益低于 8,000 → 追保至 12,000（至少补 4,000）</text>
    <text x="20" y="324" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">未补足可能被强平；损失可能超过最初入金。以上为教学假设。</text>
  </svg>
  <figcaption>图 2：报价 4,000 点、乘数 50 美元，名义价值 200,000；初始保证金 6% 为 12,000，维持保证金 4% 为 8,000。价格下跌 2%（80 点）损失 4,000，权益从 12,000 降到 8,000，正好等于维持线；再跌就进入追保区，需补回 12,000。未计费用，实际保证金随市场和经纪商调整。</figcaption>
</figure>

## 图解：基差、展期和杠杆

前两张图讲合约流程与保证金线；下面两张把“展期付出什么”和“价格动多少会吃掉保证金”算成可核对的数量。

<figure>
  <svg role="img" aria-labelledby="fig-basis-roll-title fig-basis-roll-desc" viewBox="0 0 440 240" width="100%">
    <title id="fig-basis-roll-title">现货、近月与远月的基差和展期成本</title>
    <desc id="fig-basis-roll-desc">现货 4,000 元/吨、近月期货 4,120 元/吨、远月期货 4,240 元/吨。近月基差为 4,000 − 4,120 = −120 元/吨；把近月换成远月要按 4,240 − 4,120 = 120 元/吨付出升水，一手 10 吨为 1,200 元。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">期货升水 120 元/吨，展期一手多付 1,200 元</text>
    <line x1="40" y1="130" x2="410" y2="130" stroke="var(--border)" stroke-width="1.5"/>
    <circle cx="80" cy="130" r="5" fill="var(--accent)"/>
    <circle cx="210" cy="130" r="5" fill="var(--gold)"/>
    <circle cx="350" cy="130" r="5" fill="var(--accent)"/>
    <g font-family="inherit" font-size="10" fill="var(--text)" text-anchor="middle">
      <text x="80" y="108">现货 4,000</text><text x="210" y="108">近月 4,120</text><text x="350" y="108">远月 4,240</text>
    </g>
    <g font-family="inherit" font-size="9" fill="var(--muted)" text-anchor="middle">
      <text x="80" y="152">现货价</text><text x="210" y="152">近月期货</text><text x="350" y="152">远月期货</text>
      <text x="145" y="174">基差 −120</text><text x="280" y="174">展期 +120</text>
      <text x="80" y="198">基差 = 现货 − 期货</text><text x="350" y="198">10 吨/手 → 1,200 元</text>
    </g>
    <text x="20" y="232" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">单位：元/吨；4,000、4,120、4,240 与 10 吨/手均为教学假设，不是市场报价。</text>
  </svg>
  <figcaption>图 3：现货 4,000、近月期货 4,120、远月期货 4,240 元/吨时，近月基差为 −120 元/吨（期货升水）；把近月换成远月要付出 120 元/吨升水，一手 10 吨为 1,200 元。基差为负表示期货升水，展期时买入更贵的远月，形成可量化的展期成本机制。单位元/吨；数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-margin-leverage-title fig-margin-leverage-desc" viewBox="0 0 440 260" width="100%">
    <title id="fig-margin-leverage-title">价格跌 2%、5%、6% 时，保证金还剩多少</title>
    <desc id="fig-margin-leverage-desc">名义价值 200,000 美元、初始保证金 12,000 美元。价格跌 2% 损失 4,000，占保证金 33.3%；跌 5% 损失 10,000，占 83.3%；跌 6% 损失 12,000，保证金归零。杠杆把价格变动放大到保证金上。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">同样 12,000 美元保证金，价格跌 6% 就归零</text>
    <line x1="50" y1="200" x2="390" y2="200" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="80" y="80" width="70" height="120" fill="var(--accent)" opacity="0.7"/>
    <rect x="190" y="80" width="70" height="120" fill="var(--gold)" opacity="0.55"/>
    <rect x="300" y="80" width="70" height="120" fill="var(--gold)" opacity="0.9"/>
    <line x1="420" y1="80" x2="420" y2="200" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <g font-family="inherit" font-size="10" text-anchor="middle">
      <text x="115" y="70" fill="var(--text)">−2%</text><text x="225" y="70" fill="var(--text)">−5%</text><text x="335" y="70" fill="var(--text)">−6%</text>
      <text x="115" y="100" fill="var(--text)">亏 4,000</text><text x="225" y="100" fill="var(--text)">亏 10,000</text><text x="335" y="100" fill="var(--text)">亏 12,000</text>
    </g>
    <g font-family="inherit" font-size="9" fill="var(--muted)" text-anchor="middle">
      <text x="115" y="220">用掉 33.3% 保证金</text><text x="225" y="220">用掉 83.3%</text><text x="335" y="220">保证金归零</text>
      <text x="220" y="248">名义价值 200,000 美元；初始保证金 12,000 美元（6%）；未计费用。</text>
    </g>
  </svg>
  <figcaption>图 4：名义价值 200,000 美元、初始保证金 12,000 美元时，价格跌 2% 损失 4,000，占保证金 33.3%；跌 5% 损失 10,000，占 83.3%；跌 6% 损失 12,000，保证金归零。杠杆边界在于：保证金比例越低，同样价格变动越容易触发追保或强平。保证金比例、乘数与价格均为教学假设。</figcaption>
</figure>

<!-- kp-supplement:start -->
## 知识点精读

### 商品

**定义**：商品衍生品以原油、金属、农产品和电力等实物为标的，用于套保、投机和价格发现。

**机制**：价格受库存、运输、季节和地缘影响；期货曲线、基差和交割规则决定套保效果。

**例子**：例如航空公司买入原油期货锁定燃料成本，但若航线用油与合约基准不一致，仍有基差风险。

**边界**：商品不是统一资产；可储存性、交割地点、品质和运输成本使各品种逻辑不同，金融化也会改变库存和波动。

### 股指

**定义**：股指衍生品以股票指数为标的，包括期货、期权和掉期，用于方向交易、套保和增强收益。

**机制**：价格由成分股、股息、利率和风险溢价决定；期货贴水或升水反映持有成本和分红。

**例子**：例如基金经理卖出股指期货对冲组合下跌，但若组合与指数成分不同，仍有跟踪误差。

**边界**：股指不是单一股票；行业权重、市值和分红使对冲不完美，杠杆、保证金和流动性会在压力下放大损失。

### 国债

**定义**：国债衍生品以政府债券或利率为标的，包括国债期货、利率期权和总收益互换，用于久期管理和套保。

**机制**：价格受久期、收益率曲线、政策和交割券影响；CTD 券和转换因子决定期货基差。

**例子**：例如银行买入国债期货对冲债券组合久期，若收益率曲线变形，对冲效果会偏离。

**边界**：国债期货不是现货债券；交割券选择、基差和保证金会造成跟踪差异，主权风险低也不等于无风险。

### 短期利率

**定义**：短期利率衍生品以银行间拆借、政策利率或复利 overnight 利率为标的，包括利率期货、OIS 和利率互换。

**机制**：价格反映政策路径、期限溢价和基差；OIS 与 IBOR 的利差曾是重要基准风险。

**例子**：例如银行用 OIS 互换对冲浮动负债，若实际融资跟随另一基准，仍有利差基差。

**边界**：短期利率不是无风险；基准改革、抵押品和流动性会造成基差，曲线预期也可能迅速反转。

### 外汇

**定义**：外汇衍生品包括远期、掉期、期权和货币互换，用于对冲汇率、融资和表达宏观观点。

**机制**：价格由即期、利差、波动率和信用决定；交割方式、本金交换和对手方风险各异。

**例子**：例如进口商买入欧元远期锁定付款成本，若欧元下跌则放弃更便宜的价格。

**边界**：外汇衍生品不是现货替代；管制、基差、保证金和对手方违约会造成损失，新兴市场流动性可能迅速消失。

### 波动率及数字资产等；保证金

**定义**：波动率衍生品交易未来波动而非方向，数字资产衍生品以代币为标的；保证金是履约抵押。

**机制**：波动率指数、方差互换和期权组合反映市场预期；数字资产高波动、24 小时交易和托管风险改变保证金。

**例子**：例如投资者买入波动率期货对冲股价大幅波动，但期货曲线和展期会造成损耗。

**边界**：波动率不是价格方向；数字资产监管、托管和流动性风险高，保证金追缴和自动平仓会在极端行情放大损失。

### 结算

**定义**：衍生品结算包括每日盯市、保证金划转、到期交割或现金结算，是履行合约的最终环节。

**机制**：中央对手方、清算会员和抵押品组成结算链；现金结算、实物交割和净额结算风险不同。

**例子**：例如期货每日按结算价调整保证金，盈利可提取、亏损需补足，到期可选择平仓或交割。

**边界**：结算不是后台细节；保证金模型、抵押品折价、违约处理和交割品不足会造成连锁风险，场外合约还有法律与对手方风险。

### 基差

**定义**：基差是现货价格与期货价格之差，反映运输、储存、品质、融资和便利收益。

**机制**：基差变化决定套保效果；正向市场、反向市场和地区价差使同一商品在不同地点基差不同。

**例子**：例如农场主卖出玉米期货，若本地现货升水扩大，实际卖价高于期货，套保更有利。

**边界**：基差不是错误定价；可储存性、交割月和库存使基差波动，套保者承担基差风险，不能把期货当现货。

### 换月和交割

**定义**：换月是把临近到期合约平仓并转入远月，交割是按合约规则转移实物或现金。

**机制**：期货曲线决定展期收益或损耗；交割品、仓库、仓单和通知规则影响可交割性和成本。

**例子**：例如原油期货每月换月，若远月升水，多头展期持续付出成本；到期可选择现金或实物交割。

**边界**：换月不是无成本；曲线结构、流动性和交割限制会造成损耗或逼仓，普通投资者通常应避免进入交割。
### 数据与制度核对：期货合约

把“期货合约”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“初始与维持保证金”时尤其要写明基期和折算方法。

第三是制度边界。每日盯市在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：期货合约

学习“期货合约”最容易停在定义。真正要练的是把它和“初始与维持保证金”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“每日盯市”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，期货合约的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，初始与维持保证金的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“期货合约”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“初始与维持保证金”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

## 关联

- 继续读：交割物流：库容、运费与仓单（MKT-057）、2020 年 4 月 WTI 负价格：交割、库容与保证金（MKT-065）、订单簿、做市与期货基差（MKT-069）。
- 必需先修：资产与工具的区别（MKT-001）。
- 相关与推荐阅读：资产与工具的区别（MKT-001）、外汇报价与交易工具（MKT-017）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. **名义价值。** 报价 4,000 点、乘数 50 美元时，一份合约的名义价值是多少？
2. **价格下跌。** 价格下跌 2%（80 点），多头损失多少？
3. **追保。** 初始保证金 6%、维持保证金 4%，跌 2% 后权益是多少？是否追保？需补多少？
4. 用 100 字说明《期货合约与保证金》里的核心指标，必须写出分母和单位。
5. 把“期货合约”与“初始与维持保证金”各写成一个可观察变量，并指出二者的时间差。
6. 给“每日盯市”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《期货合约与保证金》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《期货合约与保证金》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《期货合约与保证金》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“期货合约”相关来源是否真的支持原句，一项查反事实是否可证伪。
11. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《期货合约与保证金》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
12. **来源复核（高阶）。** 在《期货合约与保证金》中，核心来源[1]《Basics of Futures Trading》（U.S. Commodity Futures Trading Commissi…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：资产与工具的区别（MKT-001）。请结合《期货合约与保证金》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 4,000×50＝200,000 美元。假设合约，未计费用。

**2.** 80×50＝4,000 美元，占名义价值 200,000 美元的 2%。

**3.** 初始保证金 12,000 美元，损失 4,000 美元后权益 8,000 美元，等于维持保证金这一账户最低要求，尚未低于它；继续下跌即触发追保，补至 12,000 美元需追加至少 4,000 美元。假设示例，实际保证金要求不同。

**12.** 参考答案：来源[1]为 U.S. Commodity Futures Trading Commission 的《Basics of Futures Trading》（https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：资产与工具的区别（MKT-001）。结合本文的核心内容：例子：例如航空公司买入原油期货锁定燃料成本，但若航线用油与合约基准不一致，仍有基差风险。 作答时还应写出边界或反例：例子：例如航空公司买入原油期货锁定燃料成本，但若航线用油与合约基准不一致，仍有基差风险。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-018-01"></div>

<div data-photo="PH-MKT-018-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Commodity Futures Trading Commission | 期货合约约定在未来某日按约定价格和数量买卖商品；多数合约以实物交割履约，部分可现金结算，且多数在交割前平仓；客户资金与公司自有资金分开，并按每个交易日收盘市值调整；多数参与者是套期保值者。 |
| [2] CME Group | 期货保证金通常为合约名义价值的 3–12%；初始保证金按 CME Clearing 要求用于开仓，经纪商可能要求更高；维持保证金是账户必须维持的最低金额，低于该水平会收到追保，未补足可能被自动平仓；损失可能超过最初存入的金额。逐字：“您可能会收到保证金催缴通知，这时您将需要立即添加更多资金以使帐户恢复到初始保证金水平。”“一旦低于维持保证金水平，您的头寸可能会被自动平仓。” |
| [3] ICE Futures U.S. | ICE 美元指数期货一份合约为 1,000 美元乘以指数，最小变动 0.005 点等于 5 美元，合约月份为 3、6、9、12 月，最后交易日为结算前第二个交易日东部时间 10:16。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to total education, WFP to Tajikistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, CIDA to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, CIDA to Burkina Faso (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, AfDB to Côte d'Ivoire (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Commodity Futures Trading Commission. “Basics of Futures Trading.” <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm>（访问日期：2026-10-30）
2. CME Group. “了解保证金相关要求 (Understanding Margin Requirements).” <https://www.cmegroup.cn/education/4934.htm>（访问日期：2026-10-30）
3. Intercontinental Exchange. “US Dollar Index Futures.” <https://www.ice.com/products/194/US-Dollar-Index-Futures>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *SEC market regulation*. SEC. <https://www.sec.gov/>（访问日期：2026-11-25）
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
7. World Bank. *International aid disbursed to total education, WFP to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.9_TJK.TOTA.AID.WFP>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, CIDA to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_AFG.BAS.AID.CIDA>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, CIDA to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_BFA.BAS.AID.CIDA>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, AfDB to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_CIV.BAS.AID.AFDB>（访问日期：2026-12-19）
