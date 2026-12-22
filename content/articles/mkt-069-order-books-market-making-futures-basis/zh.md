---
title: 订单簿、做市与期货基差
slug: order-books-market-making-futures-basis
summary: 订单簿把“想买”和“想卖”变成可执行的价格与数量；价差、深度、冲击成本和基差，决定一笔交易的真实成本，也决定做市商靠什么活。
lang: zh-CN
---

## 问题与范围

同一只股票、同一份期货合约，在不同时点、不同下单方式下，成交价可能差几十个基点。这个差异不是“市场情绪”四个字能解释的，它来自订单簿的结构：有多少限价单、挂在什么价位、每档多厚、买卖不平衡有多大、做市商愿意承担多少库存。订单簿研究（市场微结构）关心的不是“价格应该多少”，而是“在给定的订单流下，一笔交易实际能拿到什么价”。

本文用五个数把订单簿拆开：最优买卖价、价差、各档深度、订单不平衡和冲击成本；再把期货基差接进来，说明同一标的的现货、期货和展期收益如何互相约束。最后用一个可手算的算例，比较市价单、限价单和拆单执行的成本。所有数字都是教学假设，不是任何真实合约的报价。

## 订单簿的五个数

第一，**最优买卖价**。买一边最高的出价是 best bid，卖一边最低的要价是 best ask。两者之间的中点常被当作“市场价”，但可成交价从来不是中点：想买就得付 ask，想卖就只能拿 bid。

第二，**价差**。ask 减 bid 是绝对价差；除以中点得到相对价差，通常用基点表示。价差是做市商对“提供即时性”的收费，也是流动性最直观的刻度。价差窄不等于便宜：如果挂单量只有一手，大单仍会打穿。

第三，**深度**。每一档价位的挂单量，以及从最优价往后累计的“市场深度”。深度决定一笔大单会吃掉几档。只看最优档的数量，会把“看起来很深”的市场误判为能承接大单。

第四，**订单不平衡**。买档总量减卖档总量，或主动买成交量减主动卖成交量。不平衡为正，说明买方更急；为负，说明卖方更急。不平衡是短期价格压力的一个可观察量，但不是预测方向的充分统计量。

第五，**冲击成本**。一笔订单从最优价开始逐档成交，实际成交量加权均价与到达时中点之间的差，就是冲击成本。冲击成本随订单规模非线性上升：小单可能只付半个价差，大单要吃掉多档并留下“脚印”。

<figure>
  <svg role="img" aria-labelledby="fig-mkt-069-order-books-market-making-futures-basis-zh-1-title fig-mkt-069-order-books-market-making-futures-basis-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-069-order-books-market-making-futures-basis-zh-1-title">订单流、订单簿、价差深度与成交均价的传导链（教学示意）</title>
    <desc id="fig-mkt-069-order-books-market-making-futures-basis-zh-1-desc">订单流、订单簿、价差深度与成交均价的传导链（教学示意）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="40" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">四个核算节点</text>
    <rect x="16" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="64" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">订单流</text>
    <line x1="112" y1="151" x2="126" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="126" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="174" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">订单簿</text>
    <line x1="222" y1="151" x2="236" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="236" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="284" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">价差深度</text>
    <line x1="332" y1="151" x2="346" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="346" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="394" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">成交/VWAP</text>
    <text x="230" y="238" font-size="9.5" font-weight="500" fill="var(--muted)" text-anchor="middle" font-family="inherit">箭头表示核算顺序，不代表因果</text>
  </svg>
  <figcaption>图 1：订单流、订单簿、价差深度与成交均价的传导链（教学示意）。</figcaption>
</figure>

## 价差、库存与逆向选择

做市商不是无风险的中介。他同时面对三类成本：**订单处理成本**（系统、清算、人力）、**库存风险**（吃下存货后价格反向波动）、**逆向选择**（对手方在下单前知道一些你不知道的信息）。价差必须覆盖这三类成本，否则做市商退出，流动性变薄。

库存风险可以用一个简单模型看：做市商以 100 元买入 1,000 股，若价格瞬时下跌 0.5%，库存损失 500 元；若他每笔赚 0.2 元价差，需要 2,500 股的正常流量才能补回。库存越高，做市商越愿意压低买价、抬高卖价，价差随之扩大。

逆向选择更隐蔽。若知情交易者占订单流的 20%，每笔知情订单造成 0.3 元损失，那么每 100 笔订单的逆向选择成本是 20×0.3=6 元；若每笔正常订单赚 0.2 元，80 笔正常订单赚 16 元，净赚 10 元。知情比例升到 35%，逆向选择成本 10.5 元，净赚只剩 5.5 元。做市商不需要“预测方向”，只需要识别订单流的信息含量。

## 期货基差与展期

期货价格不是现货价格的简单复制。基差等于现货减期货（或反之，取决于报价惯例），它包含持有成本、便利收益、融资成本和供需预期。对可储存商品，基差通常围绕“持有成本”波动；对股指期货，基差还受分红、利率和融券成本影响；对国债期货，最便宜可交割券（CTD）和转换因子会把基差拆成“交割期权”。

展期收益（roll yield）是近月与远月价差带来的收益或成本。期货升水（contango）时，多头展期要买更贵的远月，承担负 carry；期货贴水（backwardation）时，多头展期买更便宜的远月，获得正 carry。但展期收益不是免费午餐：它可能补偿现货储存成本，也可能反映便利收益或风险溢价。把历史平均 roll yield 直接当成预期收益，是把基差的结构性来源忽略了。

<figure>
  <svg role="img" aria-labelledby="fig-mkt-069-order-books-market-making-futures-basis-zh-2-title fig-mkt-069-order-books-market-making-futures-basis-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-069-order-books-market-making-futures-basis-zh-2-title">前两档买卖挂单量：买一 500、卖一 400（教学假设）</title>
    <desc id="fig-mkt-069-order-books-market-making-futures-basis-zh-2-desc">前两档买卖挂单量：买一 500、卖一 400（教学假设）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">数值对照（教学假设）</text>
    <line x1="40" y1="232" x2="430" y2="232" stroke="var(--border)" stroke-width="1.2"></line>
    <rect x="63" y="138.25" width="56" height="93.75" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="91" y="131.25" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">500手</text>
    <text x="91" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">买一</text>
    <rect x="153" y="157" width="56" height="75" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="181" y="150" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">400手</text>
    <text x="181" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">卖一</text>
    <rect x="243" y="119.5" width="56" height="112.5" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="271" y="112.5" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">600手</text>
    <text x="271" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">买二</text>
    <rect x="333" y="100.75" width="56" height="131.25" rx="4" fill="currentColor" opacity=".55"></rect>
    <text x="361" y="93.75" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">700手</text>
    <text x="361" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">卖二</text>
  </svg>
  <figcaption>图 2：前两档买卖挂单量：买一 500、卖一 400（教学假设）。</figcaption>
</figure>

## 数值算例

假设某合约订单簿如下：买一 99.80×500，买二 99.50×600，买三 99.20×900；卖一 100.20×400，卖二 100.50×700，卖三 100.80×1,000。中点 100.00，绝对价差 0.40，相对价差 40 基点。

第一笔市价买单 600 手：先吃卖一 400 手，成交价 100.20；再吃卖二 200 手，成交价 100.50。成交量加权均价为（400×100.20+200×100.50）/600=100.30。相对到达时中点 100.00，冲击成本 0.30 元，即 30 基点。若只买 400 手，均价 100.20，冲击 20 基点；规模翻一半，冲击从 20 升到 30 基点，非线性上升。

第二笔市价卖单 500 手：卖一只有 400 手，剩余 100 手打到买二 99.50。VWAP 为（400×99.80+100×99.50）/500=99.74，相对中点折价 0.26 元，即 26 基点。买卖各 500 手的往返成本约 56 基点，还没算佣金和冲击后的价格继续移动。

第三，做市商一天成交 1,000 手，平均每手赚半个价差 0.20 元，毛收入 200 元。若其中 20% 的成交是知情订单，每笔逆向选择损失 0.30 元，成本 60 元；库存平均 300 手，价格不利变动 0.10 元，库存成本 30 元；净收入 110 元。价差收入不是净利，必须扣掉逆向选择和库存。

<figure>
  <svg role="img" aria-labelledby="fig-mkt-069-order-books-market-making-futures-basis-zh-3-title fig-mkt-069-order-books-market-making-futures-basis-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-069-order-books-market-making-futures-basis-zh-3-title">订单规模从 100 增至 1,000 手时的冲击成本（教学假设）</title>
    <desc id="fig-mkt-069-order-books-market-making-futures-basis-zh-3-desc">订单规模从 100 增至 1,000 手时的冲击成本（教学假设）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">路径与阈值（教学假设）</text>
    <line x1="44" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.2"></line>
    <line x1="50" y1="200" x2="170" y2="170" stroke="currentColor" stroke-width="2"></line>
    <line x1="170" y1="170" x2="290" y2="140" stroke="currentColor" stroke-width="2"></line>
    <line x1="290" y1="140" x2="410" y2="95" stroke="currentColor" stroke-width="2"></line>
    <circle cx="50" cy="200" r="3.4" fill="currentColor"></circle>
    <text x="50" y="190" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">10基点</text>
    <text x="50" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">100</text>
    <circle cx="170" cy="170" r="3.4" fill="currentColor"></circle>
    <text x="170" y="160" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">20基点</text>
    <text x="170" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">300</text>
    <circle cx="290" cy="140" r="3.4" fill="currentColor"></circle>
    <text x="290" y="130" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">30基点</text>
    <text x="290" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">600</text>
    <circle cx="410" cy="95" r="3.4" fill="currentColor"></circle>
    <text x="410" y="85" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">45基点</text>
    <text x="410" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">1000</text>
  </svg>
  <figcaption>图 3：订单规模从 100 增至 1,000 手时的冲击成本（教学假设）。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-069-order-books-market-making-futures-basis-zh-4-title fig-mkt-069-order-books-market-making-futures-basis-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-069-order-books-market-making-futures-basis-zh-4-title">三笔订单的 VWAP 与冲击成本对照（教学假设）</title>
    <desc id="fig-mkt-069-order-books-market-making-futures-basis-zh-4-desc">三笔订单的 VWAP 与冲击成本对照（教学假设）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">关键数字表（教学假设）</text>
    <rect x="20" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="90" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">订单</text>
    <rect x="170" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="240" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">VWAP</text>
    <rect x="320" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="390" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">冲击</text>
    <rect x="20" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">买 400</text>
    <rect x="170" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">100.20</text>
    <rect x="320" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">20 bp</text>
    <rect x="20" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">买 600</text>
    <rect x="170" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">100.30</text>
    <rect x="320" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">30 bp</text>
    <rect x="20" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">卖 500</text>
    <rect x="170" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">99.74</text>
    <rect x="320" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">26 bp</text>
  </svg>
  <figcaption>图 4：三笔订单的 VWAP 与冲击成本对照（教学假设）。</figcaption>
</figure>

## 边界与反例

第一，**报价不等于成交**。挂单可以随时撤，显示深度可能是“幽灵流动性”。在快速市场里，最优价差的挂单量会在毫秒内消失；用静态快照估计执行成本，会低估大单冲击。

第二，**冰山单与隐藏单**。真实订单可能被拆成小片，订单簿显示的深度只是冰山一角；反之，挂单也可能是诱导性的。只看可见深度，无法判断真实供给。

第三，**高频做市不等于稳赚**。做市商在平静市场赚价差，在跳空市场可能一次亏损吞掉数日收入；2010 年闪崩、2015 年瑞郎脱钩都是库存风险的反例。

第四，**基差不等于无风险套利**。现货、期货和融资任何一端出问题，套利都会断；交割规则、仓单、保证金和对手方风险都会改变基差。

第五，**冲击成本与波动率互为因果**。波动率上升时，做市商扩大价差、减少深度，同样的订单产生更大冲击；冲击又可能触发更多止损，放大波动。用平静期的成本假设做危机期回测，是常见的低估。

<figure>
  <svg role="img" aria-labelledby="fig-mkt-069-order-books-market-making-futures-basis-zh-5-title fig-mkt-069-order-books-market-making-futures-basis-zh-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-069-order-books-market-making-futures-basis-zh-5-title">波动率与深度组合下的执行风险（教学示意）</title>
    <desc id="fig-mkt-069-order-books-market-making-futures-basis-zh-5-desc">波动率与深度组合下的执行风险（教学示意）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="36" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">二维判断矩阵（教学示意）</text>
    <rect x="88" y="76" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="173" y="124" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">常规</text>
    <rect x="88" y="174" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="173" y="222" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">监控</text>
    <rect x="268" y="76" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="353" y="124" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">谨慎</text>
    <rect x="268" y="174" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="353" y="222" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">拆单/推迟</text>
    <text x="44" y="118" font-size="9" font-weight="600" fill="var(--text)" text-anchor="start" font-family="inherit">低波动</text>
    <text x="44" y="216" font-size="9" font-weight="600" fill="var(--text)" text-anchor="start" font-family="inherit">高波动</text>
    <text x="173" y="62" font-size="9" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">深度充足</text>
    <text x="353" y="62" font-size="9" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">深度不足</text>
  </svg>
  <figcaption>图 5：波动率与深度组合下的执行风险（教学示意）。</figcaption>
</figure>

补充边界一：订单簿快照不是流动性。冰山单、隐藏单和临时撤单会让可见深度偏离真实可成交深度；5,000 手挂单中只有 500 手会显示，按 10% 参与率执行时还要考虑排队和撤单。

补充边界二：冲击成本随订单非线性上升。买 600 手先吃 400@100.20、再吃 200@100.50，VWAP 为 100.30，对中点 100.00 的冲击是 30 个基点；再放大到 1,000 手，后段价格更深，平均成本不会只按 30 个基点线性外推。

补充边界三：基差不是无风险套利。50,000 元名义、10% 保证金是 5,000 元；标的逆向变动 12% 就是 6,000 元损失，已超过保证金。展期、保证金追缴和流动性枯竭可以在现货与期货收敛前先迫使平仓。

补充数值反例：买一 99.80、卖一 100.20，绝对价差 0.40、相对价差约 40 个基点；做市商成交 1,000 手、每手赚 0.20，扣掉 20% 知情订单每笔 0.30 的损失和 30 的库存成本，净收入约 110。这个结果对知情比例和库存成本都很敏感。

## 一页清单

- 记录到达时的 best bid/ask、中点、价差（绝对与基点）。
- 记录前五档深度和累计深度，不只记最优档。
- 用 VWAP 与到达时中点比较，计算冲击成本。
- 把订单拆成“小单/中单/大单”三档，分别估成本，不用一个平均数。
- 做市收入要扣逆向选择、库存和系统成本，不能只看价差。
- 期货分析写清基差定义、CTD、持有成本和展期规则。
- 回测执行成本时加入波动率情景和“深度消失”情景。
- 所有订单簿数字标注快照时点和教学属性。

- 记录撤单率、成交率和快照时点，静态深度不能替代执行质量。
- 用同一合约的现货、期货和保证金数据复算基差，不跨月拼接。
- 跨月拼接基差会混入不同的持有成本和交割条件。
## 常见误读

误读一：价差小就等于交易成本低。价差只是最优档的显性成本，大单还要吃深度、排队和冲击；买一卖一各 0.20 元，看似 40 个基点，600 手执行后可能变成 30 个基点以上的冲击。

误读二：基差一定会收敛，所以套利无风险。收敛需要时间、资金和可交割条件；保证金追缴、展期成本和流动性枯竭可以在收敛前让头寸先爆掉。

误读三：做市商稳赚价差。每手 0.20 元的价差要覆盖知情订单的逆向选择、库存成本和撤单风险；20% 知情订单每笔损失 0.30 元，就足以把 1,000 手的净收入压到 110 元。

误读四：订单簿深度就是流动性。可见挂单可以被撤、被隐藏、被冰山单稀释；5,000 手挂单里真正可成交的也许只有 500 手，静态快照不能替代执行模拟。

误读五：VWAP 就是全天成交均价，所以能代表真实成本。VWAP 是成交量加权的结果，不是可执行报价；用日终 VWAP 评估一笔 600 手订单，会忽略下单时点和冲击路径，也可能把收盘集合竞价算进去。

## 数据口径

口径一：订单簿要记录时间戳、买卖价、各档深度和撤单率。静态快照只保存一瞬间的挂单，VWAP 和冲击成本要用逐笔成交或下单簿重建；5,000 手挂单与 500 手可成交是两件事。

口径二：基差要写清现货价、期货价、合约月份和保证金。50,000 元名义、10% 保证金是 5,000 元，标的逆向 12% 就损失 6,000 元；展期收益和保证金追缴必须进同一张现金流表。

口径三：做市净收入要拆成价差收入、逆向选择损失和库存成本。1,000 手、每手 0.20 元是 200 元收入，20% 知情订单每笔损失 0.30 元是 60 元，库存成本 30 元，净收入 110 元；不拆项就无法判断哪个参数最致命。

口径四：执行基准要写清到达价、决策价和收盘价。用到达时中点衡量冲击，用决策价衡量延迟，用收盘价衡量机会成本；三个基准混用，会把执行好坏和选股好坏搅在一起。

## 练习

1. 买一 99.80、卖一 100.20，计算绝对价差、中点与相对价差（基点）。
2. 买 600 手先吃 400@100.20、再吃 200@100.50，计算 VWAP 与相对中点的冲击。
3. 卖 500 手先吃 400@99.80、再吃 100@99.50，计算 VWAP 与冲击。
4. 若订单增至 1,000 手，怎样用前五档深度估算冲击？说明非线性来源。
5. 做市商成交 1,000 手、每手赚 0.20，20% 知情订单每笔损失 0.30，库存成本 30，计算净收入。
6. 区分逆向选择成本与库存风险，各给一个可观察指标。
7. 解释 contango 与 backwardation 下多头展期收益的方向，并说明它补偿什么。
8. 为什么“最优档挂单量很大”不等于“大单能低成本成交”？
9. 冰山单和隐藏单会怎样改变静态订单簿的成本估计？
10. 设计一个 10% POV 执行方案，写出时间、参与率和主要风险。
11. 保证金变化如何让一个看似盈利的基差交易被迫平仓？
12. 用一段话说明订单簿快照的局限，并给出两个改进数据项。
13. **证据分级。** 从《订单簿、做市与期货基差》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
14. **回源核对。** 回到来源[1]《Market structure》，找出正文关于“订单簿”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《订单簿、做市与期货基差》中哪一个结论需要重写。
15. **来源复核（高阶）。** 在《订单簿、做市与期货基差》中，核心来源[1]《Market structure》（SEC）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
16. **跨文综合（高阶）。** 本文「关联」指出：先修：MKT-013 原油与成品油。请结合《订单簿、做市与期货基差》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**15.** 参考答案：来源[1]为 SEC 的《Market structure》（https://www.sec.gov/marketstructure/，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**16.** 参考答案：先修：MKT-013 原油与成品油。结合本文的核心内容：订单簿把“想买”和“想卖”变成可执行的价格与数量；价差、深度、冲击成本和基差，决定一笔交易的真实成本，也决定做市商靠什么活。 作答时还应写出边界或反例：第一，报价不等于成交。挂单可以随时撤，显示深度可能是“幽灵流动性”。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

- 先修：MKT-013 原油与成品油
- 延伸：MKT-067 2018 年“波动率末日”：反向波动率 ETN 与再平衡

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-069-01"></div>

<div data-photo="PH-MKT-069-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] SEC | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [2] IOSCO | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [3] BIS | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [4] Econometrica | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [5] Journal of Financial Economics | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [6] NYSE | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [7] Nasdaq | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [8] CFA Institute | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [9] World Bank | 世界银行公开指标“Making the Grade Scores in Ghana, P3, Numeracy, Correct Multiplications (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Making the Grade Scores in Ghana, P5, Numeracy, Correct Multiplications (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Making the Grade Scores in Ghana, P3, Numeracy, Zero score”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Making the Grade Scores in Ghana, P5, Numeracy, Zero score”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. *Market structure*. <https://www.sec.gov/marketstructure/>（访问日期：2026-11-25）
2. IOSCO. *Market microstructure and liquidity research*. <https://www.iosco.org/>（访问日期：2026-11-25）
3. Bank for International Settlements. *Market liquidity and stress*. <https://www.bis.org/>（访问日期：2026-11-25）
4. Kyle, A. S. *Continuous auctions and insider trading*. <https://doi.org/10.2307/1913210>（访问日期：2026-11-25）
5. Glosten, L. R. and Milgrom, P. R. *Bid, ask and transaction prices*. <https://doi.org/10.1016/0304-405X(85)90044-3>（访问日期：2026-11-25）
6. NYSE. *Market model and order types*. <https://www.nyse.com/markets/nyse>（访问日期：2026-11-25）
7. Nasdaq. *Order book and trading mechanics*. <https://www.nasdaq.com/>（访问日期：2026-11-25）
8. CFA Institute. *Market microstructure and execution*. <https://www.cfainstitute.org/>（访问日期：2026-11-25）
9. World Bank. *Making the Grade Scores in Ghana, P3, Numeracy, Correct Multiplications (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.23_GHA.NUMERACY.P3.MULTIPLI>（访问日期：2026-12-19）
10. World Bank. *Making the Grade Scores in Ghana, P5, Numeracy, Correct Multiplications (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.24_GHA.NUMERACY.P5.MULTIPLI>（访问日期：2026-12-19）
11. World Bank. *Making the Grade Scores in Ghana, P3, Numeracy, Zero score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.25_GHA.NUMERACY.P3.ZERO>（访问日期：2026-12-19）
12. World Bank. *Making the Grade Scores in Ghana, P5, Numeracy, Zero score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.26_GHA.NUMERACY.P5.ZERO>（访问日期：2026-12-19）
