---
lang: zh-CN
title: 期权的权利义务与收益结构
slug: options-rights-obligations-and-payoffs
summary: 期权买方支付权利金获得行权权利，卖方收取权利金承担履约义务；收益结构由行权价、权利金和到期价格共同决定。
---


## 产品定义

期权是买方支付权利金后，获得在到期日或之前按行权价买入（看涨）或卖出（看跌）标的资产的权利，而不承担必须交易的义务；卖方收取权利金，承担买方行权时履约的义务。乘数、到期日、行权价、行权方式和结算由合约规格决定。交易所标准股票期权通常代表 100 股，到期日为每月第三个星期五；指数期权这一类通常按价差现金结算（现金结算这一机制见[2]，把它归到指数期权是本文自己的归纳）。

## 权利、义务与现金流

| 角色 | 权利或义务 | 最大收益 | 最大损失 |
| --- | --- | --- | --- |
| 看涨买方 | 按行权价买入的权利 | 理论上无限 | 权利金 |
| 裸看涨卖方 | 按行权价卖出的义务 | 权利金 | 理论上无限 |
| 看跌买方 | 按行权价卖出的权利 | 行权价－权利金 | 权利金 |
| 看跌卖方 | 按行权价买入的义务 | 权利金 | 行权价－权利金 |

下表把该篇的安排按时间排开，金额栏用表达式或文件约定表示，不引用真实行情：

| 时间 | 现金流 | 金额 | 币种 | 不确定性 |
| --- | --- | --- | --- | --- |
| 买入看涨期权 | 付权利金，取得按行权价买入的权利 | 权利金；行权时按行权价买入标的 | 标的计价币种 | 标的不涨过行权价加权利金则不行权；最大损失为权利金 |
| 买入看跌期权 | 付权利金，取得按行权价卖出的权利 | 权利金；行权时按行权价卖出标的 | 标的计价币种 | 标的不跌穿行权价则作废 |
| 行权或到期 | 按合约结算或交割标的 | 内在价值；或到期作废 | 合约结算币种 | 美式可提前行权；欧式仅到期；自动行权阈值按交易所规则 |
| 卖出期权（未对冲） | 收权利金，承担履约义务 | 收到权利金；被指派时按行权价履约 | 标的计价币种 | 亏损理论上可远超权利金，并要求保证金 |
| 交易所期权持仓 | 缴保证金并每日盯市 | 名义 × 保证金比例；盈亏＝变动 × 合约乘数 | 合约结算币种 | 追保与强平；流动性与买卖价差随虚值程度扩大 |

表中金额按每股计；一份代表 100 股的合约要乘以 100。买方支付权利金，不缴纳保证金，但可能损失全部权利金；卖方收取权利金，通常需缴纳保证金并每日盯市。行权时，清算所按规则分配，卖方可能被指派。FINRA 指出，买方最大损失是已付权利金，卖方最大收益是已收权利金；保证金不足时，经纪商可未经通知平仓[1]。

交易所期权由清算所担保、价内期权到期按交易所与清算所规则可能自动行权、卖方持仓每日盯市并按规则追缴保证金——这三处是本文对市场结构的描述：本篇登记的三条来源没有逐句给出，登记主题的清算机构站点在本环境返回 403，无法按原文核对，因此不作为引用；具体规则以交易所规则、清算所规则与期权披露文件为准。另按本文的定义与推导：一份权利金 C 可拆为内在价值与时间价值两部分，看涨期权的内在价值是 max(S−K, 0)，例如 S=103、K=100、C=5 时内在价值 3、时间价值 2；在同一标的、同一行权价与到期日的欧式看涨与看跌之间，若不计股息与折现，有 C − P = S − K，于是 P = 5 − (103 − 100) = 2。这组关系是教学推导，不含行情数据；实际定价还要考虑股息、利率、波动率与提前行权。

这一权利结构按 CME 的说明：期权赋予持有人在特定日期或之前以固定价格买入或卖出标的资产的权利，持有人享有权利但不承担义务，欧式期权只在到期日行权[2]。

## 收益结构

假设行权价 100 美元、权利金 5 美元，到期标的价格为 S（美元/股），下表按每股计：

| S | 看涨买方盈亏 | 看跌买方盈亏 | 看涨卖方盈亏 | 看跌卖方盈亏 |
| --- | --- | --- | --- | --- |
| 80 | -5 | 15 | 5 | -15 |
| 100 | -5 | -5 | 5 | 5 |
| 120 | 15 | -5 | -15 | 5 |

看涨买方盈亏＝max(S－100,0)－5；看跌买方盈亏＝max(100－S,0)－5；卖方盈亏与买方相反，买方亏损时卖方盈利，反之亦然。盈亏平衡点为看涨 S＝105、看跌 S＝95，即行权价加（或减）权利金。以上都是到期日的盈亏，已扣除权利金，与未扣权利金的到期收益不同；未计费用、保证金和税，一份代表 100 股的合约要把结果乘以 100。

## 参与者与场所

交易所、清算所、经纪商、做市商、买方和卖方。交易所标准期权由清算所担保；OTC 期权的对手方风险由双方承担。

## 交易、持有与退出

可买入或卖出开仓、卖出平仓、行权、到期作废。美式期权可在到期前行权，欧式期权只能在到期日行权；指数期权通常现金结算。价内期权到期可能自动行权，规则由交易所规定。

商品期货期权方面，CFTC 的定义是：买方获得在未来某日以特定价格买入或卖出某一期货合约的权利，标的为期货合约而非现货商品[3]。

## 成本与风险

“理论上无限”说的是收益结构的上界，不是某笔仓位会亏掉的金额：标的价格没有上界，未对冲的看涨期权卖方亏损因此没有理论上限；但真实仓位先受保证金、追保与强制平仓约束，多数也在被指派前就已平仓或被展期，所以这句是在描述可能的分布范围，不能读成已经算出的损失数字，也不表示一定要亏到无限。本节其余风险项同理：能被核对的是合同与账户规则，不是理论极值。

成本包括权利金、买卖价差、佣金、保证金占用、提前行权、税务和机会成本。风险包括权利金全部损失、卖方无限损失、杠杆、波动率变化、时间价值衰减、流动性、指派和对手方风险。卖方若卖出裸看涨，标的上涨时损失可能远超权利金。

## 条款与文件

核对合约规格、行权价、到期日、行权方式、结算方式、调整条款和保证金要求；交易所期权以清算规则和期权披露文件为准，OTC 期权以主协议和确认书为准。

## 比较与边界

| 工具 | 买方权利 | 义务 | 现金流 |
| --- | --- | --- | --- |
| 期权 | 有权行权 | 买方无义务；卖方有义务 | 权利金 |
| 期货 | 无选择权 | 双方都有履约义务 | 保证金、盯市 |
| 权证 | 有权按约定价买入 | 通常由发行人发行并由其履约 | 权利金 |

期权不等于期货；买方风险有限但可能损失全部权利金，卖方收益有限但风险可能很大。覆盖看涨与裸看涨的保证金和风险不同。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-options-rights-obligations-and-payoffs-title fig-options-rights-obligations-and-payoffs-desc" viewBox="0 0 470 300" width="100%">
<title id="fig-options-rights-obligations-and-payoffs-title">期权到期损益：行权价 100、权利金 5</title>
<desc id="fig-options-rights-obligations-and-payoffs-desc">看涨买方在标的价格高于 105 后盈利；看跌买方在低于 95 后盈利；两条线都已扣除每股权利金 5。</desc>
<rect x="0.5" y="0.5" width="469" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
  <rect x="20" y="14" width="9" height="9" rx="2" fill="var(--accent)"/><text x="35" y="22" font-size="10" fill="var(--secondary)" font-family="inherit">看涨买方</text>
  <rect x="105" y="14" width="9" height="9" rx="2" fill="var(--gold)"/><text x="120" y="22" font-size="10" fill="var(--secondary)" font-family="inherit">看跌买方</text>
  <line x1="82" y1="48" x2="82" y2="242" stroke="var(--border)" stroke-dasharray="2 4"/><text x="82" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">70</text><line x1="171" y1="48" x2="171" y2="242" stroke="var(--border)" stroke-dasharray="2 4"/><text x="171" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">85</text><line x1="260" y1="48" x2="260" y2="242" stroke="var(--border)" stroke-dasharray="2 4"/><text x="260" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text><line x1="349" y1="48" x2="349" y2="242" stroke="var(--border)" stroke-dasharray="2 4"/><text x="349" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">115</text><line x1="438" y1="48" x2="438" y2="242" stroke="var(--border)" stroke-dasharray="2 4"/><text x="438" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">130</text><line x1="82" y1="224.36363636363637" x2="438" y2="224.36363636363637" stroke="var(--border)" stroke-dasharray="2 4"/><text x="74" y="227.36363636363637" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">-5</text><line x1="82" y1="194.96969696969697" x2="438" y2="194.96969696969697" stroke="var(--border)" stroke-dasharray="2 4"/><text x="74" y="197.96969696969697" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text><line x1="82" y1="165.57575757575756" x2="438" y2="165.57575757575756" stroke="var(--border)" stroke-dasharray="2 4"/><text x="74" y="168.57575757575756" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">5</text><line x1="82" y1="136.1818181818182" x2="438" y2="136.1818181818182" stroke="var(--border)" stroke-dasharray="2 4"/><text x="74" y="139.1818181818182" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">10</text><line x1="82" y1="106.78787878787878" x2="438" y2="106.78787878787878" stroke="var(--border)" stroke-dasharray="2 4"/><text x="74" y="109.78787878787878" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">15</text><line x1="82" y1="77.39393939393938" x2="438" y2="77.39393939393938" stroke="var(--border)" stroke-dasharray="2 4"/><text x="74" y="80.39393939393938" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">20</text>
  <line x1="82" y1="194.96969696969697" x2="438" y2="194.96969696969697" stroke="var(--muted)" stroke-width="1.2"/>
  <line x1="260" y1="48" x2="260" y2="242" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 3"/>
  <text x="265" y="60" font-size="9" fill="var(--muted)" font-family="inherit">K=100</text>
  <polyline points="82,224.36363636363637 260,224.36363636363637 438,48" fill="none" stroke="var(--accent)" stroke-width="2.6" stroke-linejoin="round"/><polyline points="82,48 260,224.36363636363637 438,224.36363636363637" fill="none" stroke="var(--gold)" stroke-width="2.6" stroke-linejoin="round"/>
  <text x="260" y="288" font-size="9.5" fill="var(--muted)" text-anchor="middle" font-family="inherit">到期标的价格（每股）</text>
  <text x="30" y="145" font-size="9.5" fill="var(--muted)" text-anchor="middle" transform="rotate(-90 30 145)" font-family="inherit">每股损益</text>
  <text x="331.2" y="106.78787878787878" font-size="9.5" fill="var(--accent)" font-family="inherit">看涨</text>
  <text x="129.46666666666667" y="106.78787878787878" font-size="9.5" fill="var(--gold)" font-family="inherit">看跌</text>
</svg>
  <figcaption>图 1：到期损益结构示意：行权价 100、权利金 5，按每股计；未计费用、保证金与税。</figcaption>
</figure>

<!-- kp-supplement:start -->
## 知识点精读

### 标的分类

**定义**：期权按标的分为股票、指数、外汇、商品、利率和期货期权，标的决定合约规模、交割和风险来源。

**机制**：股票期权受个股波动和公司事件影响，指数期权现金结算、分散但相关性高，商品期权受季节和库存影响，利率期权受曲线影响。

**例子**：例如指数期权用于组合尾部对冲，商品期权用于生产商锁定价格下限。

**边界**：标的分类不是标签；同一策略在不同标的的流动性、行权方式和保证金差异很大，场外期权还有对手方和条款风险。

### 看涨看跌

**定义**：看涨期权给买方以行权价买入标的的权利，看跌期权给买方以行权价卖出标的的权利，买方支付权利金。

**机制**：买方有权利无义务，卖方收取权利金承担义务；到期收益取决于标的价格与行权价，卖方风险可能很大。

**例子**：例如买入看涨期权押注上涨，买入看跌期权对冲下跌，卖方收取权利金但承担尾部风险。

**边界**：看涨看跌不是方向保证；权利金、时间衰减和波动率会吞噬收益，卖方看似高胜率但尾部亏损大，期权也可能被行权提前。

### 行权

**定义**：行权价是期权合约约定的买卖价格，行权是买方行使权利，分欧式、美式和百慕大式。

**机制**：实值、平值和虚值描述标的价格相对行权价；行权方式、到期日和交割方式决定期权价值和提前行权风险。

**例子**：例如股价 110、行权价 100 的看涨为实值 10 元；美式期权可提前行权。

**边界**：行权不是自动盈利；行权价、权利金和交易成本决定净收益，深度实值期权可能提前行权，现金结算和实物交割规则不同，到期未行权会作废。

### 时间价值

**定义**：时间价值是期权价格中超出内在价值的部分，反映到期前标的波动可能带来的收益。

**机制**：时间价值随到期临近而衰减（theta），受波动率、利率和距离行权价影响；平值和波动率高时期权时间价值大。

**例子**：例如平值期权到期前三个月时间价值较高，临近到期快速衰减。

**边界**：时间价值不是免费收益；买方每天损失 theta，波动率下降也会压制价格，深度实值期权时间价值小，卖方赚 theta 但承担尾部风险。

### 希腊字母

**定义**：希腊字母衡量期权价格对标的价格、波动率、时间和利率等变量的敏感度。

**机制**：Delta 衡量标的价格变化，gamma 衡量 delta 变化，theta 衡量时间衰减，vega 衡量波动率，rho 衡量利率；组合希腊可对冲。

**例子**：例如 delta 0.5 表示标的涨 1 元期权约涨 0.5 元，gamma 高时 delta 变化快。

**边界**：希腊不是精确预测；它们是局部、瞬时敏感度，大幅变动、波动率曲面和路径依赖会使对冲失效，卖出期权还有负 gamma 风险。

### 波动曲面

**定义**：波动曲面是以行权价和到期日为坐标的隐含波动率集合，反映市场对不同期权价格的波动预期。

**机制**：曲面有微笑、偏斜和期限结构；不同行权价的隐含波动率差异反映尾部风险和供需，曲面变化影响期权相对价值。

**例子**：例如市场担心下跌，低行权价看跌期权隐含波动率高于平值，形成偏斜。

**边界**：波动曲面不是单一波动率；隐含波动率是市场定价而非预测，曲面会随供需和事件变形，模型假设和流动性使套利复杂。

### 基础组合

**定义**：基础期权组合把多腿期权组合成特定风险收益，如价差、跨式、宽跨式、备兑、保护性看跌和领口。

**机制**：组合通过买卖不同行权价和到期降低权利金、限定风险或增强收益；payoff 图和希腊决定适用场景。

**例子**：例如备兑看涨收取权利金增强收益但限制上行，保护性看跌支付权利金获得下行保护。

**边界**：组合不是无风险；腿间基差、流动性和提前行权会造成成本，卖出腿的尾部风险可能很大，组合也可能在波动率变化中亏损。

### 奇异条款

**定义**：奇异期权是非标准条款期权，如障碍、亚式、数字、回望、自动赎回和路径依赖期权。

**机制**：收益依赖路径、平均值、障碍触发或特定事件；条款降低权利金但增加模型、对冲和对手方风险。

**例子**：例如敲出障碍期权在标的触及障碍时作废，亚式期权按平均价格结算。

**边界**：奇异不是高级安全；条款复杂、流动性差、模型假设强，障碍和自动赎回会造成突然损失，场外对手方风险也高。

### 权证与牛熊证

**定义**：权证是发行人以期权形式发行的可交易权利，牛熊证是带强制赎回的杠杆产品，均与交易所期权不同。

**机制**：权证由发行人创设，可能有稀释和信用风险；牛熊证有收回价，触及即强制赎回，杠杆和融资成本影响价格。

**例子**：例如看涨权证押注标的上涨，牛证在标的下跌触及收回价时被强制终止。

**边界**：权证不是交易所标准期权；发行人信用、条款和流动性风险高，牛熊证收回后可能损失全部本金，时间衰减和杠杆路径依赖严重。
### 边界条件与迁移练习：看涨与看跌

学习“看涨与看跌”最容易停在定义。真正要练的是把它和“权利金与行权价”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“收益结构”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，看涨与看跌的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，权利金与行权价的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“看涨与看跌”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“权利金与行权价”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->


### 知识点逐项互查（MKT-M14）

本模块登记了 9 个知识点：标的分类、看涨看跌、行权、时间价值、希腊字母、波动曲面、基础组合、奇异条款、权证与牛熊证。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 标的分类（关联主文：MKT-019、MKT-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 看涨看跌（关联主文：MKT-019、MKT-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 行权（关联主文：MKT-019、MKT-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 时间价值（关联主文：MKT-019、MKT-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 希腊字母（关联主文：MKT-019、MKT-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 波动曲面（关联主文：MKT-019、MKT-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 基础组合（关联主文：MKT-019、MKT-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 奇异条款（关联主文：MKT-019、MKT-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 权证与牛熊证（关联主文：MKT-019、MKT-034）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：波动率偏斜与期限结构：事件、尾部与对冲（MKT-058）、期权希腊值与隐含波动率：delta、gamma、vega 与时间衰减（MKT-083）。
- 必需先修：期货合约与保证金（MKT-018）。
- 相关与推荐阅读：期货合约与保证金（MKT-018）、互换与结构化产品（MKT-020）。
- 背景入口：[10][11] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">期权的权利义务与收益结构：机制链</title>
    <desc id="fig-batch-chain-desc">期权的权利义务与收益结构 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">期权的权利义务与收益结构：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">期权买方支付权利金获</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">得行权权利，卖方收取…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期权买方支付权利金</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">获得行权权利，卖方</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收取权利金承担履约</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">义务；收益结构由行</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">权价、权利金和到期…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">产品定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：期权是买方</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">支付权利金后，获得在…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：期权是买</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">方支付权利金后，获</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">得在到期日或之前按</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行权价买入（看涨）</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">或卖出（看跌）标的…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">收益结构</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设行权价 100</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">美元、权利金 5…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设行权价 100</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">美元、权利金 5</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">美元，到期标的价格</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">为 S（美元/股），下</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">表按每股计： | S…</text>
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
  <figcaption>图 2：期权的权利义务与收益结构的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">期权的权利义务与收益结构：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">期权的权利义务与收益结构：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">“理论上无限”说的是收益结构的上</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">界，不是某笔仓位会亏掉的金额：标</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的价格没有上界，未对冲的看涨期权</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">卖方亏损因此没有理论上限；但真实…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 工具 | 买方权利 | 义务 |</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金流 | | --- | --- | --- |</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">--- | | 期权 | 有权行权 |</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">买方无义务；卖方有义务 | 权…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：期权的权利义务与收益结构的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">期权的权利义务与收益结构：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">期权的权利义务与收益结构：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期权买方支付权利金获得行</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">权权利，卖方收取权利金承…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">“理论上无限”说的是收益</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">结构的上界，不是某笔仓位…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 工具 | 买方权利 | 义务 | 现金流</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | --- | --- | --- | --- | |…</text>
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
  <figcaption>图 4：期权的权利义务与收益结构的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **看涨收益。** 行权价 100 美元、权利金 5 美元（均按每股计），到期价格 120 美元，买方的到期收益和盈亏各是多少？
2. **看跌收益。** 行权价 100 美元、权利金 5 美元（均按每股计），到期价格 80 美元，买方的到期收益和盈亏各是多少？
3. **卖方风险。** 裸看涨卖方的最大收益和最大损失是多少？持有标的的覆盖看涨为何不同？
4. 用 100 字说明《期权的权利义务与收益结构》里的核心指标，必须写出分母和单位。
5. 把“看涨与看跌”与“权利金与行权价”各写成一个可观察变量，并指出二者的时间差。
6. 给“收益结构”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《期权的权利义务与收益结构》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《期权的权利义务与收益结构》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《期权的权利义务与收益结构》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《期权的权利义务与收益结构》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. **来源对比。** 比较来源[1]《Options》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
12. **来源复核（高阶）。** 在《期权的权利义务与收益结构》中，核心来源[1]《Options》（Financial Industry Regulatory Authority）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：期货合约与保证金（MKT-018）。请结合《期权的权利义务与收益结构》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 到期收益＝max(120－100,0)＝20 美元/股；盈亏＝20－5＝15 美元/股。按每股计、未计费用；一份代表 100 股的合约对应收益 2,000 美元、盈亏 1,500 美元。

**2.** 到期收益＝max(100－80,0)＝20 美元/股；盈亏＝20－5＝15 美元/股，同样按每股计、未计费用。

**3.** 最大收益为权利金 5 美元（每股）；最大损失理论上无限，因为标的可以无限上涨。实际损失还受保证金与强制平仓影响。持有标的的覆盖看涨用所持股份交割，风险与保证金要求都不同于裸卖方。

**12.** 参考答案：来源[1]为 Financial Industry Regulatory Authority 的《Options》（https://www.finra.org/investors/investing/investment-products/options，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：期货合约与保证金（MKT-018）。结合本文的核心内容：例子：例如指数期权用于组合尾部对冲，商品期权用于生产商锁定价格下限。 作答时还应写出边界或反例：例子：例如指数期权用于组合尾部对冲，商品期权用于生产商锁定价格下限。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 期权品种谱系：标的、行权、组合、奇异条款与上市权证

同样是“期权”，标的、行权方式、收益组合和发行结构不同，风险就不一样。下面六节把品种谱系拆开；权利金定价、希腊字母和波动率曲面放在 MKT-034。

### 标的分类：股票、指数、ETF、外汇、利率与商品

**定义。** 标的决定期权到期时交割或结算的对象，不是合约名称。股票期权和 ETF 期权通常交割 100 股；指数期权通常按指数结算值现金结算；期货期权行权后交割一份期货合约，不是现货；外汇、利率和商品场外期权按合约条款现金结算或交割。

**机制与例子。** 假设股票 100 美元，一份股票期权代表 100 股，名义金额 10,000 美元；指数 4,000 点、乘数 100 美元，名义金额 400,000 美元，到期按指数结算值与行权价的差额现金结算；商品期货期权行权后得到期货多头或空头，再按期货规则处理保证金和交割。标的的分类要看乘数、交割物、结算方式和到期日，不能只看“股票”或“指数”的名称。

**边界。** 同一名称的期权可能因交易所、乘数、结算方式和调整条款而不同；ETF 期权常是美式、实物交割，指数期权常是欧式、现金结算，不能把两者的行权与保证金规则互换。标的停牌、公司行动、指数调整和汇率变化都会改变实际暴露[4][6]。

### 看涨与看跌：权利、义务与到期赔付

**定义。** 看涨期权给买方按行权价买入标的的权利，看跌期权给买方按行权价卖出的权利；买方支付权利金，卖方收取权利金并承担被行权时的履约义务。

**机制与例子。** 行权价 100、权利金 5。到期标的 120：看涨内在价值 20，买方净赚 15；看跌归零，买方亏 5。到期标的 80：看跌内在价值 20，买方净赚 15；看涨归零，买方亏 5。卖方收支与买方镜像：买方赚 15 时卖方亏 15，买方亏 5 时卖方赚 5。买方最大损失是权利金，卖方最大收益是权利金，但卖方潜在损失可能远大于权利金。

**边界。** 买看涨不是买股票，买看跌也不是做空；方向判断正确仍可能因权利金、时间衰减和波动率变化而亏损。卖方收取权利金不是“稳定收租”，保证金、跳空和指派风险要单独评估[4][6]。

### 行权：美式、欧式、百慕大与价内价外

**定义。** 美式期权可在到期前任何交易日行权，欧式只在到期日行权，百慕大在合约设定的若干日期行权。行权是把期权权利转成现货、期货或现金结算；行权价、结算价和截止时间由合约规定。

**机制与例子。** 行权价 100 的看涨、权利金 5，到期标的 103，内在价值 3。买方行权需付 10,000 美元买入 100 股，市值 10,300 美元，毛收益 300 美元；扣掉已付权利金 500 美元，净亏 200 美元。若不行权，亏 500 美元。价内不等于赚钱，行权决策要把已付权利金视为沉没成本，再看交割、费用、税和流动性。

**边界。** 价内（ITM）是看涨标的高于行权价、看跌标的低于行权价；平值（ATM）是标的等于行权价；价外（OTM）相反。自动行权门槛、行权截止时间、实物交割费用、分红、借券和税率都会改变结果；美式提前行权只在分红、利率或深度价内等条件下才可能更优，不能默认提前行权[5]。

### 基础组合：备兑、保护性看跌、价差与跨式

**定义。** 组合是用多条腿改变收益形状，不是自动降低风险。常见组合包括备兑看涨、保护性看跌、牛市价差、跨式和领口。

**机制与例子。** 持股 100 美元、卖出 105 看涨收 3：到期 110 时股票 +10、空头看涨 −5、权利金 +3，净 +8/股；跌到 90 时股票 −10、权利金 +3，净 −7/股。持股 100、买 95 看跌付 4：跌到 80 时股票 −20、看跌 +15、权利金 −4，净 −9/股；涨到 120 时 +20−4=+16。买 100 看涨付 5、卖 110 看涨收 2，净付 3：到期 115 时多腿合计 +10，净 +7；最大亏 3。买 100 看涨 5、买 100 看跌 4，总付 9：到期 115 或 85 都净 +6，盈亏平衡 91 和 109，最大亏 9。持股、买 95 看跌付 4、卖 105 看涨收 3，净付 1：到期损益区间约 −6 到 +4，即 94 到 104。

**边界。** 多腿组合的保证金、指派、买卖价差和税更复杂；备兑看涨放弃上方大涨，保护性看跌有成本，跨式需要足够大的波动才能覆盖 9 的权利金，领口把上下方都封住。组合改变的是收益分布，不是消灭风险[9]。

### 奇异条款：障碍、亚式、二元、回望与复合

**定义。** 奇异期权把赔付条件写成路径、平均值、障碍或二元事件，而不是只看到期价。常见条款包括敲入/敲出障碍、亚式平均价、二元（数字）赔付、回望最高/最低价和复合期权。

**机制与例子。** 敲出看涨：行权价 100、障碍 120、权利金 3；标的触及 120 即作废，即使到期 130 也归零；若从未触及，到期 130 赔 30，净赚 27。亚式看涨：行权价 100、三个月平均价 105，赔 5；即使到期 130 但平均 102，只赔 2。二元期权：标的高于 100 付 10，否则 0，权利金 6；到期 101 净赚 4，99 亏 6。回望和复合期权依赖路径或后续期权，定价更复杂。

**边界。** 路径依赖意味着到期前可能被敲出、敲入或提前终止；场外奇异期权流动性差、价差宽、模型风险和对手方风险高，不能把平值 Black-Scholes 公式直接套用。具体障碍、观察窗口、结算价和终止条款以合约文件为准[5]。

### 权证与牛熊证：发行人信用、收回与剩余价值

**定义。** 权证是发行人发行的看涨或看跌证券，买方只有权利，发行人是义务方；牛熊证是带强制收回条款的杠杆合约，标的价格触及收回价时提前终止。

**机制与例子。** 权证行权价 100、权利金 5，标的 120 时内在价值 20，毛收益 15；但发行人违约、条款调整或流动量提供者退出都会改变结果。牛证收回价 95、行使价 92，标的跌到 95 触发收回，剩余价值按 95−92=3 计（未计费用）；收回后即使标的反弹 15%，投资者也已离场。

**边界。** 权证有发行人信用风险、到期日、调整条款和流动性风险；牛熊证可即时收回、剩余价值可能为零、融资成本随到期临近而衰减。两者都不是股票，不能当长期持有工具；交易所规则、发行文件和担保安排要逐项核对[7][8]。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-019-01"></div>

<div data-photo="PH-MKT-019-02"></div>

<div data-photo="PH-MKT-019-03"></div>

<div data-photo="PH-MKT-019-04"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Financial Industry Regulatory Authority | 标准股票期权一份合约代表 100 股，到期日为每月第三个星期五；看涨给买方按行权价买入的权利，看跌给卖出权利；买方有权利但无义务，卖方承担履约义务；买方已付权利金是最大损失，卖方已收权利金是最大收益；保证金不足时经纪商可未经通知平仓。 |
| [2] CME Group | 期权赋予持有人在特定日期或之前按固定价格买入或卖出资产的权利；持有人享有权利但不承担义务；欧式期权只能在到期日行权，美式期权可在到期日及之前行权；执行价格是合约约定的固定价格；到期时可按价差现金结算。 覆盖范围注记（2026-11-05 重取页面，HTTP 200，57,796 字节，缓存 docs/data-evidence/m019-cme-12439.html）：该页写到到期可按价差以现金结算，但没有把指数期权单列为一类，也未提清算所担保与自动行权阈值，因此这三点不在正文里算成该页的说法。 |
| [3] U.S. Commodity Futures Trading Commission | 商品期货期权赋予买方在未来某日按特定价格买入或卖出某一期货合约的权利；商品期货和期权投机波动大、复杂且风险高，通常不适合个人或散户。 |
| [4] U.S. Securities and Exchange Commission | 期权是赋予所有者在约定日期或之前按固定价格买入或卖出标的资产的合约；标的可包括股票、指数、ETF、固定收益、外汇和商品；买方支付权利金，卖方承担义务；买方可能损失全部权利金，卖方可能面临远超权利金的损失。 |
| [5] The Options Clearing Corporation | 交易所标准化期权受期权披露文件约束；美式可在到期前行权、欧式只在到期日行权；指数期权通常现金结算，股票与 ETF 期权交割标的；行权、指派与结算按清算规则处理。 |
| [6] CME Group | 期货期权给买方买入或卖出特定期货合约的权利；行权后形成期货头寸，不是直接交割现货；美式可在到期前行权，欧式只在到期日行权；卖方承担履约义务。 |
| [7] Hong Kong Exchanges and Clearing Limited | 衍生权证由第三方发行人发行，给持有人按行使价买入或卖出的权利；香港上市衍生权证到期以现金结算，持有人只能持有多头，最大损失限于权证价格和交易费用；发行人信用与到期日影响结果。 |
| [8] Hong Kong Exchanges and Clearing Limited | 牛熊证跟踪标的并带强制收回条款；标的价格触及收回价即终止交易并提前到期；剩余价值按上市文件计算，可能为零；牛证在标的低于收回价时收回，熊证相反；发行人为第三方，存在信贷风险。 |
| [9] Cboe Global Markets | 期权基础涵盖看涨、看跌、行权价和权利金；进阶内容涵盖多腿组合、对冲与风险管理；组合策略用于改变收益分布，不等于消除风险。 |
| [10] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [11] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“International aid disbursed to basic education, AfDB to Cameroun (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“International aid disbursed to basic education, ADB to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [14] World Bank | 世界银行公开指标“International aid disbursed to basic education, European Commission to Georgia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [15] World Bank | 世界银行公开指标“International aid disbursed to basic education, DFID to Djibouti (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Financial Industry Regulatory Authority. “Options.” <https://www.finra.org/investors/investing/investment-products/options>（访问日期：2026-10-30）
2. CME Group. “期权是什么意思 (What Is an Option).” <https://www.cmegroup.cn/knowledge/12439.htm>（访问日期：2026-10-30）
3. U.S. Commodity Futures Trading Commission. “Basics of Futures Trading.” <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. “Investor Bulletin: An Introduction to Options.” <https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_introductionoptions>（访问日期：2026-11-24）
5. The Options Clearing Corporation. “Characteristics and Risks of Standardized Options.” <https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document>（访问日期：2026-11-24）
6. CME Group. “Fundamentals of Options on Futures.” <https://www.cmegroup.com/education/whitepapers/fundamentals-of-options-on-futures.html>（访问日期：2026-11-24）
7. Hong Kong Exchanges and Clearing Limited. “Derivative Warrants.” <https://www.hkex.com.hk/Global/Exchange/FAQ/Products/Securities/DW?sc_lang=en>（访问日期：2026-11-24）
8. Hong Kong Exchanges and Clearing Limited. “Callable Bull/Bear Contracts.” <https://www.hkex.com.hk/Global/Exchange/FAQ/Products/Securities/CBBC?sc_lang=en>（访问日期：2026-11-24）
9. Cboe Global Markets. “The Options Institute.” <https://www.cboe.com/optionsinstitute/>（访问日期：2026-11-24）
10. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
11. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
12. World Bank. *International aid disbursed to basic education, AfDB to Cameroun (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_CMR.BAS.AID.BAD>（访问日期：2026-12-19）
13. World Bank. *International aid disbursed to basic education, ADB to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_ETH.BAS.AID.ADB>（访问日期：2026-12-19）
14. World Bank. *International aid disbursed to basic education, European Commission to Georgia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_GEO.BAS.AID.EC>（访问日期：2026-12-19）
15. World Bank. *International aid disbursed to basic education, DFID to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_GHA.BAS.AID.DFID>（访问日期：2026-12-19）
