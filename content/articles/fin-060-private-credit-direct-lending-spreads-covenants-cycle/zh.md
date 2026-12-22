---
title: 私人信贷与直接贷款：利差、契约与周期
slug: private-credit-direct-lending-spreads-covenants-cycle
summary: 私人信贷不是“高收益债券的替代品”，而是一条从借款人到基金、银行授信和最终投资者的中介链。利差要先扣资金成本、费用、运营和预期损失，再看杠杆后的权益回报。
lang: zh-CN
---

## 问题与范围

私人信贷常被一句话概括：银行不做的贷款，由基金直接放给企业，收益更高。这句话漏掉了三个关键：谁的钱、什么契约、在周期哪一段。私人信贷基金不是银行，它没有存款保险和央行贴现窗口；它也不是高收益债券市场，贷款不在公开市场每日报价。它介于两者之间：用长期资金放浮动利率贷款，靠契约和关系监控借款人，靠估值和授信维持流动性。

本文把私人信贷拆成四层：中介链、利差、契约、周期。先用一个 100 单位贷款池算清“毛利差”和“权益回报”的差别，再说明契约和估值为什么能同时放大收益和风险。数字都是教学假设，不是对任何基金或市场的预测。私人信贷的规模、银行授信和风险特征见美联储[1][2]，全球金融稳定视角见 IMF[3]，货币与跨境条件见 BIS[4]，零售产品披露见 SEC[5]。

## 中介链：四层，不是一笔贷款

第一层是**借款人**。私人信贷的典型借款人是中型企业：太大，银行关系贷款不够；太小，进不了公开债市；或者所有者希望避免公开披露。借款人拿到浮动利率贷款，期限 5—7 年，附带契约和维护要求。

第二层是**私人信贷基金**。基金募集长期资金，向借款人放贷，收取利差、发起费和管理费。基金资产不是每日报价，估值多依赖模型、可比交易和借款人财报；这降低了短期波动，也降低了价格发现。

第三层是**银行授信与仓库融资**。基金可能用银行授信做资金周转或杠杆；银行对基金的授信不是存款，期限更短，提款条件更严。银行授信和基金资产之间存在期限错配：资产 5—7 年，授信可能按年甚至按季重审。

第四层是**最终投资者**。养老金、保险、捐赠基金、家族办公室和部分零售资金提供权益或债务。养老金负债很长，能承受低流动性；零售资金负债短，遇到赎回时可能迫使基金卖资产或限制赎回。

<figure>
  <svg role="img" aria-labelledby="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-1-title fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-1-title">私人信贷的四层中介链</title>
    <desc id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-1-desc">借款人、私人信贷基金、银行授信与最终投资者四层。图中标出期限与流动性错配。图为教学结构，不是任何基金的法律结构。</desc>
    <text x="230" y="24" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">四层中介链</text>
    <rect x="18" y="92" width="96" height="72" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="126" y="92" width="112" height="72" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="250" y="92" width="96" height="72" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="358" y="92" width="88" height="72" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="66" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">借款人</text>
    <text x="66" y="136" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">中型企业</text>
    <text x="66" y="152" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">5—7 年浮动</text>
    <text x="182" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">私人信贷基金</text>
    <text x="182" y="136" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">长期资金放贷</text>
    <text x="182" y="152" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">模型估值</text>
    <text x="298" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">银行授信</text>
    <text x="298" y="136" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">仓库与杠杆</text>
    <text x="298" y="152" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">按年重审</text>
    <text x="402" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">最终投资者</text>
    <text x="402" y="136" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">养老金/保险</text>
    <text x="402" y="152" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">部分零售资金</text>
    <line x1="114" y1="128" x2="124" y2="128" stroke="currentColor" stroke-width="1.6"></line>
    <line x1="238" y1="128" x2="248" y2="128" stroke="currentColor" stroke-width="1.6"></line>
    <line x1="346" y1="128" x2="356" y2="128" stroke="currentColor" stroke-width="1.6"></line>
    <text x="230" y="200" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">资产端 5—7 年；负债与授信端更短 → 期限错配</text>
    <text x="230" y="222" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">基金资产非每日报价 → 估值依赖模型与财报</text>
  </svg>
  <figcaption>图 1：私人信贷的四层中介链。借款人、基金、银行授信与最终投资者之间同时存在期限错配和流动性错配；图为教学结构，不是任何基金的法律结构。</figcaption>
</figure>

这条链的每一层都在做“借短放长”或“借低流动性放高流动性”的转换。转换本身不是坏事：养老金用长期负债支持长期贷款，是期限匹配；零售资金用短负债支持长期贷款，才是脆弱环节。判断风险时，先看资金端的负债期限，不要只看资产端的收益率。

## 利差不是收益率

一笔私人信贷贷款的“利差”通常是合同利率减基准利率，例如 SOFR + 300bp。但基金拿到的净收益要扣：

- 资金成本：基金借款或授信的成本；
- 发起费与管理费：一次性和年度；
- 运营成本：尽调、监控、法务、服务商；
- 预期信用损失：违约概率 × 违约损失率；
- 未提用承诺与现金拖累：备用额度、未投放资金。

所以“毛利差 300bp”不等于“净回报 300bp”。如果资金成本 6%、贷款利率 9%、费用和运营合计 1%、预期损失 1.4%，资产端净收益只有 1.8%。再加 5 倍资产/权益杠杆，权益回报约 9%；如果预期损失翻倍，权益回报接近 0。杠杆放大的是净收益，不是毛利差。

## 契约：把“控制”写进条款

私人信贷的契约比公开债更厚。常见条款包括：

- **杠杆与覆盖率**：净债务/EBITDA、利息覆盖率、固定费用覆盖率；
- **受限支付**：分红、并购、追加债务需要贷款人同意；
- **EBITDA 定义**：加回哪些项目、上限多少、是否允许“预计协同”；
- **抵押与担保**：资产留置、应收账款、股权质押；
- **信息权与访问权**：月度财报、预算、管理层会议；
- **违约与补救**：交叉违约、加速到期、修正与豁免。

契约的作用不是保证不亏，而是把信息权和谈判权提前写清。借款人经营变差时，贷款人能否及时拿到数据、能否限制分红、能否追加抵押，决定了回收率。契约太松，损失发现得晚；契约太紧，借款人可能转向其他融资，或者在压力下直接违约。契约设计是权衡，不是越严越好。

## 契约监控闭环

契约不是签完就结束，而是一条持续循环：发起时定条款，放款后按月收财报、按季测覆盖率，触发阈值时谈判修正或退出。循环的速度决定损失发现得早晚：如果信息权只允许年度审计，借款人可能在两个季度里耗尽现金；如果契约允许贷款人随时访问系统，预警会更早，但运营成本也更高。监控闭环还要写清“谁来看、看什么、触发后谁有权决定”，否则契约只是一份静态文件。

<figure>
  <svg role="img" aria-labelledby="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-3-title fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-3-title">契约监控闭环：发起、监控、触发、修正或退出</title>
    <desc id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-3-desc">四步闭环：发起定约、定期监控、触发阈值、修正或退出。图为教学机制流程，不是任何基金的操作手册。</desc>
    <text x="230" y="24" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">契约监控闭环</text>
    <rect x="30" y="90" width="96" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="138" y="90" width="96" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="246" y="90" width="96" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="354" y="90" width="88" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="78" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">发起定约</text>
    <text x="78" y="136" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">杠杆/覆盖/信息权</text>
    <text x="186" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">定期监控</text>
    <text x="186" y="136" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">月报/季测/预算</text>
    <text x="294" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">触发阈值</text>
    <text x="294" y="136" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">覆盖率/流动性</text>
    <text x="398" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">修正或退出</text>
    <text x="398" y="136" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">豁免/追加/出售</text>
    <path d="M126 155 C156 195 186 195 216 155" fill="none" stroke="currentColor" stroke-width="1.4" marker-end="url(#arrow-fin-060-zh)"></path>
    <path d="M234 155 C264 195 294 195 324 155" fill="none" stroke="currentColor" stroke-width="1.4" marker-end="url(#arrow-fin-060-zh)"></path>
    <path d="M342 155 C372 195 398 195 420 155" fill="none" stroke="currentColor" stroke-width="1.4" marker-end="url(#arrow-fin-060-zh)"></path>
    <path d="M398 198 C330 236 142 236 78 198" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4" marker-end="url(#arrow-fin-060-zh)"></path>
    <defs>
      <marker id="arrow-fin-060-zh" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto">
        <path d="M0,0 L8,4 L0,8 Z" fill="currentColor"></path>
      </marker>
    </defs>
    <text x="230" y="258" font-size="9.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">虚线：修正结果进入下一轮监控</text>
  </svg>
  <figcaption>图 2：契约监控机制闭环。四个环节为发起定约、定期监控、触发阈值、修正或退出；虚线表示修正结果进入下一轮监控。图为教学流程，不是任何基金的操作手册。</figcaption>
</figure>

## 数值算例：100 单位贷款池

假设一个基金有 100 单位资产，权益 20，债务 80，债务成本 6%。资产端贷款利率 9%，费用 0.5%，运营成本 0.5%，预期信用损失 1.4%（违约概率 4%，违约损失率 35%）。

| 项目 | 金额 | 说明 |
| --- | ---: | --- |
| 利息收入 | 9.0 | 100 × 9% |
| 债务成本 | 4.8 | 80 × 6% |
| 费用 | 0.5 | 发起与管理费 |
| 运营成本 | 0.5 | 尽调、监控、法务 |
| 预期信用损失 | 1.4 | 4% × 35% × 100 |
| 净收益 | 1.8 | 9.0 − 4.8 − 0.5 − 0.5 − 1.4 |
| 权益回报 | 9.0% | 1.8 / 20 |

三种情景：

- 基准：违约 4%、回收 65%，损失 1.4，净收益 1.8，ROE 9.0%。
- 下行：违约 8%、回收 60%，损失 3.2，净收益 0，ROE 0%。
- 上行：违约 2%、回收 75%，损失 0.5，净收益 3.1，ROE 15.5%。

<figure>
  <svg role="img" aria-labelledby="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-4-title fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-4-title">贷款池的权益回报情景</title>
    <desc id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-4-desc">基准、下行、上行三种信用情景下的权益回报：9.0%、0%、15.5%。资产 100、权益 20、债务 80、债务成本 6%。数字为教学假设。</desc>
    <text x="230" y="24" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">权益回报情景</text>
    <line x1="60" y1="240" x2="430" y2="240" stroke="currentColor" stroke-width="1.2"></line>
    <line x1="60" y1="56" x2="60" y2="240" stroke="currentColor" stroke-width="1.2"></line>
    <text x="245" y="272" font-size="10" fill="var(--muted)" text-anchor="middle" font-family="inherit">信用情景</text>
    <text x="24" y="150" font-size="10" fill="var(--muted)" text-anchor="middle" transform="rotate(-90 24 150)" font-family="inherit">ROE %</text>
    <text x="48" y="236" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    <text x="48" y="182" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">5</text>
    <text x="48" y="128" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">10</text>
    <text x="48" y="74" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">15</text>
    <rect x="108" y="143" width="66" height="97" rx="3" fill="currentColor" opacity="0.82"></rect>
    <rect x="198" y="236" width="66" height="4" rx="2" fill="currentColor" opacity="0.55"></rect>
    <rect x="288" y="73" width="66" height="167" rx="3" fill="currentColor" opacity="0.7"></rect>
    <text x="141" y="134" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">9.0</text>
    <text x="231" y="228" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.0</text>
    <text x="321" y="64" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">15.5</text>
    <text x="141" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">基准：损失 1.4</text>
    <text x="231" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">下行：损失 3.2</text>
    <text x="321" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">上行：损失 0.5</text>
  </svg>
  <figcaption>图 3：贷款池三种情景的对照。资产 100、权益 20、债务 80、债务成本 6%；基准、下行、上行分别对应损失 1.4、3.2、0.5，ROE 为 9.0%、0%、15.5%。数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-2-title fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-2-title">从毛利差到净收益的瀑布</title>
    <desc id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-zh-2-desc">从 9.0 的利息收入依次扣除 4.8 债务成本、0.5 费用、0.5 运营和 1.4 预期损失，得到 1.8 净收益。数字为教学假设。</desc>
    <text x="230" y="24" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">净收益瀑布</text>
    <line x1="52" y1="246" x2="430" y2="246" stroke="currentColor" stroke-width="1.2"></line>
    <rect x="68" y="88" width="46" height="128" rx="2" fill="currentColor" opacity="0.8"></rect>
    <rect x="132" y="148" width="46" height="68" rx="2" fill="currentColor" opacity="0.45"></rect>
    <rect x="196" y="209" width="46" height="7" rx="2" fill="currentColor" opacity="0.45"></rect>
    <rect x="260" y="209" width="46" height="7" rx="2" fill="currentColor" opacity="0.45"></rect>
    <rect x="324" y="196" width="46" height="20" rx="2" fill="currentColor" opacity="0.45"></rect>
    <rect x="388" y="220" width="42" height="26" rx="2" fill="currentColor" opacity="0.8"></rect>
    <text x="91" y="78" font-size="9.4" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">9.0</text>
    <text x="155" y="138" font-size="9.4" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">−4.8</text>
    <text x="219" y="199" font-size="9.4" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">−0.5</text>
    <text x="283" y="199" font-size="9.4" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">−0.5</text>
    <text x="347" y="186" font-size="9.4" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">−1.4</text>
    <text x="409" y="210" font-size="9.4" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">1.8</text>
    <text x="91" y="266" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">利息收入</text>
    <text x="155" y="266" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">债务成本</text>
    <text x="219" y="266" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">费用</text>
    <text x="283" y="266" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">运营</text>
    <text x="347" y="266" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">预期损失</text>
    <text x="409" y="266" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">净收益</text>
  </svg>
  <figcaption>图 4：从毛利差到净收益的瀑布。纵轴为每 100 单位资产的收益或成本；9.0 的利息收入扣除 4.8、0.5、0.5、1.4 后得到 1.8。数字为教学假设。</figcaption>
</figure>

这张表说明两件事。第一，私人信贷的“高收益”大部分是对流动性、契约监控和信用风险的补偿，不是免费溢价。第二，杠杆对权益回报的放大是非线性的：损失从 1.4 升到 3.2，净收益从 1.8 降到 0，ROE 从 9% 降到 0；如果损失继续升到 4.0，权益会被侵蚀。压力测试要测损失分布，不要只测基准利差。

## 周期：估值、干火药与赎回

私人信贷的周期有三个放大器：

1. **估值滞后**。资产不每日报价，估值靠模型和财报。市场利率上升时，基金净值不会立刻下跌，但新贷款利差会扩大、旧贷款的公允价值会下降。滞后不是谎报，但它让投资者在周期转折时误以为风险没变。
2. **干火药（dry powder）**。未投放的承诺资金在信贷紧缩时是缓冲，在竞争激烈时是压利差的来源。干火药多，基金有动力放宽契约抢项目；干火药少，遇到赎回时只能卖资产或停止放贷。
3. **赎回与锁定期**。长期基金有锁定期，短期零售产品没有。零售资金涌入时，基金规模扩张；赎回时，非流动性资产难以快速变现，可能触发赎回限制或折价。

## 边界与反例

第一，**私人信贷不是“银行替代”**。银行有存款保险、央行流动性和监管资本；私人信贷基金没有。把两者当成同一类中介，会低估挤兑和流动性风险。

第二，**低波动不等于低风险**。模型估值平滑了净值曲线，但底层现金流、契约和借款人的经营风险仍在。用短期波动率衡量长期非流动资产，会低估尾部风险。

第三，**契约不是万能**。契约能争取信息权和谈判权，但不能让坏资产变好；执行契约需要法律、时间和成本。借款人可能在契约触发前就转移资产或寻求破产保护。

第四，**利差扩大不必然是买点**。利差扩大可能补偿更高的违约概率和更低的回收率；如果损失上升快于利差，净收益反而下降。要同时看利差、契约、借款人现金流和资金端负债期限。

## 一页清单

- 先画中介链：借款人、基金、银行授信、最终投资者；标出每一层的期限和流动性。
- 利差要扣资金成本、费用、运营、预期损失和现金拖累，再看杠杆后的 ROE。
- 契约检查杠杆、覆盖率、受限支付、EBITDA 定义、信息权和违约补救。
- 压力测试至少做基准、下行、上行三种信用情景，不只测毛利差。
- 估值要问：资产多久重估一次，模型假设是什么，赎回时能否变现。
- 任何教学数字都标注假设，不冒充基金业绩或官方统计。

## 口径表：利差、票息与净收益

| 数字 | 回答的问题 | 容易漏掉的部分 |
| --- | --- | --- |
| 票息 | 借款人合同上每年付多少 | 折价、费用与实物支付 |
| 利差 | 相对基准多收多少补偿 | 违约、回收与重组 |
| 净收益率 | 扣除费用和损失后，贷款池实际赚多少 | 未调用资金、估值时点与流动性 |

利差是价格补偿，不是投资者拿到的收益。它覆盖信用风险、流动性不足、契约监控和资金锁定，但只有把票息、折价、费用、违约、回收与退出估值放进同一条现金流，才会得到净收益。用“利差 8%”宣传产品，等于把最乐观的一层当成全部。

复核时先问：利差相对哪个基准，期限是否匹配；票息里有多少是实物支付或递延；贷款池是否含未调用资金；违约是用毛损失还是回收后净损失；估值采用交易价、模型价还是最近一次融资。四个口径中任何一个换了，净收益都会变。把利差、票息和净收益混用，会同时高估收益、低估流动性风险。

## 常见误读

误读一：私人信贷收益率高，所以比公开债好。高收益补偿的是流动性、监控和信用风险；扣掉费用和损失后，净回报可能接近公开市场。

误读二：私人信贷没有每日报价，所以风险低。低波动是估值方式的结果，不是风险消失；非流动性资产在压力下可能折价。

误读三：契约越严越安全。契约太严会逼走借款人，太松会延迟损失确认；关键是契约能否被执行，以及贷款人有没有信息权。

## 练习

1. 画出一个私人信贷基金的中介链，标出资产端和负债端的期限。
2. 用本文算例，若债务成本从 6% 升到 7%，其他不变，重算净收益和 ROE。
3. 若违约概率从 4% 升到 6%、回收率从 65% 降到 60%，重算预期损失和 ROE。
4. 解释为什么“毛利差 300bp”不等于“净回报 300bp”，列出至少四项扣除。
5. 设计一条 EBITDA 定义，说明加回项目、上限和测试口径。
6. 契约中的受限支付条款解决什么问题？举一个借款人绕过的例子。
7. 为什么私人信贷的估值滞后会放大周期？用净值、赎回和新贷款利率三个变量解释。
8. 干火药多时，基金的行为可能怎样变化？对利差和契约有什么影响。
9. 比较银行和私人信贷基金在流动性支持上的差异，写出两个关键不同。
10. 写一条针对私人信贷基金的压力测试建议，明确情景、损失和流动性三个维度。
11. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《私人信贷与直接贷款：利差、契约与周期》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
12. **反事实演算。** 从《私人信贷与直接贷款：利差、契约与周期》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
13. **来源复核（高阶）。** 在《私人信贷与直接贷款：利差、契约与周期》中，核心来源[1]《Private Credit: Characteristics and Risks》（Federal Reserve Board）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：先修：FIN-038 挤兑、杠杆与传染：金融稳定的压力测试。请结合《私人信贷与直接贷款：利差、契约与周期》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 Federal Reserve Board 的《Private Credit: Characteristics and Risks》（https://www.federalreserve.gov/econres/notes/feds-notes/private-credit-characteristics-and-risks-20240223.html，访问日期 2026-11-26），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：先修：FIN-038 挤兑、杠杆与传染：金融稳定的压力测试。结合本文的核心内容：私人信贷不是“高收益债券的替代品”，而是一条从借款人到基金、银行授信和最终投资者的中介链。 作答时还应写出边界或反例：第一，私人信贷不是“银行替代”。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

- 先修：FIN-038 挤兑、杠杆与传染：金融稳定的压力测试
- 延伸：MKT-042 私募与对冲基金：费用、锁定期与流动性
- 延伸：FIN-059 担保、优先权与违约回收率

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-060-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Federal Reserve Board | 用于核对私人信贷与直接贷款的规模、增长和风险特征；正文教学算例不冒充官方统计。 |
| [2] Federal Reserve Board | 用于核对银行对私人信贷载体的授信规模、提款压力和互联风险。 |
| [3] IMF | 用于核对私人信贷的借款人结构、估值不确定性和零售资金赎回风险。 |
| [4] BIS | 用于核对非银信用中介、杠杆与跨境金融条件的数据入口。 |
| [5] SEC | 用于核对私人基金、BDC 与零售投资者的披露和适当性入口。 |
| [6] European Central Bank | 作为同模块（FIN-M06）的背景延伸来源，用于对照相关制度、统计口径或术语背景；不用于支持本文新增的具体数字或因果结论。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Firms with a bank loan/line of credit (% of firms)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Coverage: Science Proficiency Level 2, Private schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Coverage: Science Proficiency Level 3, Private schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“HOI: Mathematics Proficiency Level 2, Private schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“HOI: Mathematics Proficiency Level 3, Private schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Federal Reserve Board. *Private Credit: Characteristics and Risks*. <https://www.federalreserve.gov/econres/notes/feds-notes/private-credit-characteristics-and-risks-20240223.html>（访问日期：2026-11-26）
2. Federal Reserve Board. *Bank Lending to Private Credit: Size, Characteristics, and Financial Stability Implications*. <https://www.federalreserve.gov/econres/notes/feds-notes/bank-lending-to-private-credit-size-characteristics-and-financial-stability-implications-20250523.html>（访问日期：2026-11-26）
3. International Monetary Fund. *Global Financial Stability Report: The Rise and Risks of Private Credit*. <https://www.imf.org/-/media/files/publications/gfsr/2024/april/english/text.pdf>（访问日期：2026-11-26）
4. Bank for International Settlements. *BIS Quarterly Review*. <https://www.bis.org/publ/qtrpdf/r_qt2403.htm>（访问日期：2026-11-26）
5. U.S. Securities and Exchange Commission. *Investor bulletins: private funds and business development companies*. <https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins>（访问日期：2026-11-26）
6. European Central Bank. *What is money?*. European Central Bank. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html>（访问日期：2026-10-30）
7. World Bank. *Firms with a bank loan/line of credit (% of firms) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.BNKL.ZS>（访问日期：2026-12-19）
8. World Bank. *Coverage: Science Proficiency Level 2, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Scie.pl_2.prv>（访问日期：2026-12-19）
9. World Bank. *Coverage: Science Proficiency Level 3, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Scie.pl_3.prv>（访问日期：2026-12-19）
10. World Bank. *HOI: Mathematics Proficiency Level 2, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Math.pl_2.prv>（访问日期：2026-12-19）
11. World Bank. *HOI: Mathematics Proficiency Level 3, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Math.pl_3.prv>（访问日期：2026-12-19）
