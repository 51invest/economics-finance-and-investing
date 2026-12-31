---
lang: zh-CN
title: 金融机构资产负债表与期限/信用转换
slug: financial-institution-balance-sheets-and-transformation
summary: 金融机构把短期负债变成长期资产，同时承担期限、信用和流动性风险；资本和流动性缓冲决定它能承受多大冲击。
---


## 定义

金融机构的资产负债表左侧是资产（贷款、债券、现金和同业资产），右侧是负债（存款、借款、发行债券）和权益资本。**期限转换**指用短期负债支持长期资产；**信用转换**指把借款人的信用风险加工成存款人或投资者可持有的债权。**净息差**（NIM）是净利息收入除以生息资产，衡量资产负债的利差，但不等于风险调整后的利润。

## 直觉

银行像一台“期限转换器”：一边吸收可以随时取走的存款，一边发放几年后才到期的贷款。存款人希望随时能取，借款人希望长期用钱，银行把两者接起来，赚的是期限溢价和信用溢价。但这台机器有两个脆弱点：如果很多人同时来取钱，短期负债会挤兑长期资产；如果借款人还不上，资产端的信用损失会吃掉资本。资产负债表就是把“钱从哪来、放到哪去、多久能回来”同时列出来的一张图。

## 机制

银行用短期存款发放长期贷款，赚取期限溢价；存款人可随时支取，贷款却不易变现，因此存在流动性错配。信用转换让银行承担借款人违约风险，靠资本吸收损失、靠拨备覆盖预期损失。资本充足率约束风险加权资产，流动性覆盖率要求高质量流动资产覆盖短期净流出，存款保险保护小额存款人但不保护银行资本。影子银行和货币基金也做类似转换，但不受同样的资本和流动性要求[1][2][3]。

## 例子与计算

假设银行资产 100 亿元：90 亿元 5 年期贷款、10 亿元现金；负债为 90 亿元 1 年期存款、10 亿元权益。贷款利率 6%，存款成本 2%，净利息收入为 5.4 − 1.8 = 3.6 亿元，NIM 约 3.6%。若存款利率重定价到 4%，净利息收入降到 1.8 亿元；若 20% 贷款违约、回收率 50%，损失 9 亿元，权益从 10 亿元降到 1 亿元，资本缓冲几乎耗尽。若存款人挤兑 30 亿元，现金只有 10 亿元，银行必须折价卖贷款。以上为教学假设，不含费用和税。

## 第二个算例：净息差、信用损失与久期缺口

假设银行资产 100 亿元：90 亿元贷款、平均收益 6%，10 亿元准备金、收益 1%；负债 92 亿元存款、成本 2%，资本 8 亿元。利息收入 = 90 × 6% + 10 × 1% = 5.5 亿元，利息支出 = 92 × 2% = 1.84 亿元，净利息收入 3.66 亿元，平均资产收益率 3.66%。若贷款损失 10%，即 9 亿元，资本从 8 亿元降到 −1 亿元，银行资不抵债。若资产久期 5 年、负债久期 1 年，利率上升 1%，权益价值大约变化 −(5 − 1) × 100 × 1% = −4 亿元，资本缓冲被压缩一半。以上为教学假设，不含费用、税和表外项目。

## 正式表达

金融机构的资产负债表恒等式是 `资产 = 负债 + 权益`。净息差可写成 `NIM = 净利息收入 / 生息资产`，久期缺口可写成 `DG = D_A − (L/A) × D_L`，其中 `D_A` 是资产久期、`D_L` 是负债久期、`L/A` 是负债与资产之比。缺口为正时，利率上升通常压低权益价值；缺口为负时方向相反。

## 边界与误区

第一，NIM 高不一定是好银行，可能是承担了更高信用或流动性风险。第二，资本充足率不是流动性指标，资本充足的银行也可能因挤兑失败。第三，存款保险保护存款人，不保护股东和债权人，也不覆盖所有产品。第四，表外业务和影子银行同样做期限转换，但披露和监管可能不同。第五，市值损失和会计损失可能不同，持有至到期会计处理会延迟确认。

## 失败模式

第一种失败是把“存款稳定”当成永久：零售存款在压力时也会迁移，网上银行让挤兑更快；应做活期与定期的分层流失假设。第二种失败是只看账面资本、不看风险加权资产：同样 8% 资本充足率，资产风险不同，真实缓冲差别很大。第三种失败是忽略利率对资本的影响：持有至到期会计可以推迟市值损失，但久期缺口仍在经济价值上。第四种失败是表外与影子银行：担保、理财、通道业务可能在压力时回到表内。第五种失败是把流动性覆盖率当成万能：高质量流动性资产在市场压力时也可能折价，且日间流动性另算。

## 三问自检

第一，资产和负债的期限、利率和现金流是否逐项对齐，缺口在利率上升或存款流失时有多大？第二，资本缓冲是否按风险加权资产和信用损失压力测算，表外项目是否计入？第三，流动性来源是否分散：存款、批发融资、央行工具和合格抵押品各占多少，压力时能否动用？三问决定银行是“期限转换器”，还是“期限错配的杠杆”。

## 相邻概念与反例

银行容易和保险公司、资产管理公司混淆。银行的核心是期限转换和信用创造，资产以贷款为主，负债以存款为主，受资本充足和流动性监管；保险公司承保风险，资产以债券为主，负债是准备金；资产管理公司代客理财，资产和负债不进入自身资产负债表。三者的风险来源不同。反例是“资本充足率 8% 就安全”：同样的 8%，风险加权资产的质量、表外担保和利率久期缺口可能完全不同；资本充足率只是监管底线，不是压力测试。另一个反例是“存款稳定”：零售存款在压力时也会迁移，网上银行让挤兑更快；应做活期、定期和批发融资的分层流失假设。比较金融机构，应同时看资产负债表、风险来源和流动性来源。

## 适用边界

本文的金融机构资产负债表框架适用于有公开报表、可拆分利息与非利息收入、且监管资本口径可识别的银行、保险公司和资产管理公司。若表外担保、衍生品和关联交易不透明，简单的资产负债期限比较会低估风险。它不适用于把账面资本当作压力损失吸收能力，也不适用于忽略会计分类的跨机构比较。使用时先拆表内外、再看期限和流动性，并用利率、信用和赎回三种情景复算；资本充足率不是压力测试。

最后，表外项目要单列。

### 决策单：资产负债表与净息差、期限转换与信用转换、资本、流动性与存款保险 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《金融机构资产负债表与期限/信用转换》时先问：现金流发生在哪一天，谁承担哪一段风险，“资产负债表与净息差”和“期限转换与信用转换”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写资产负债表与净息差：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？“把相关关系当成因果关系”往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写期限转换与信用转换与资本、流动性与存款保险的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-032｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-032｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-032｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-032｜如果只能保留一行，就保留资本、流动性与存款保险的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-032｜这张单子不是一次性作业。每读到一个新数字，就回到“资产负债表与净息差”或“资本、流动性与存款保险”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-032｜存档时把《金融机构资产负债表与期限/信用转换》的“资产负债表与净息差”与“资本、流动性与存款保险”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-032｜来源怎么用：完整出处见文末来源。这条来自Board of Governors of the Federal Reserve System，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 关联

- 继续读：银行 ROE 与资本结构：杠杆、利差、成本与监管约束（FIN-072）。
- FIN-026 金融机构：本文的相邻主文，先读它再读本补篇。
- FIN-004 存款贷款与信用创造：本文的相邻主文，先读它再读本补篇。
- FIN-005 中央银行资产负债表：本文的相邻主文，先读它再读本补篇。
- FIN-007 支付清算与结算：本文的相邻主文，先读它再读本补篇。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料说明

本文用 Board of Governors of the Federal Reserve System、Bank for International Settlements、European Central Bank 核对定义、制度或统计口径；具体条款、数字与日期以来源原文为准[1][2][3]。

第一个误区是只看资产规模，不看资金来源的期限和稳定性；短负债支持长久期资产，会在利率上升或挤兑时放大风险。第二个误区是把账面价值当成市场价值，忽略证券折价和信用损失。第三个误区是把净息差当成固定利差，忽略资产负债重定价速度和竞争。

## 图解

下面四张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">金融机构资产负债表与期限/信用转换：机制链</title>
    <desc id="fig-batch-chain-desc">金融机构资产负债表与期限/信用转换 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金融机构资产负债表与期限/信用转换：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金融机构把短期负债变</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成长期资产，同时承担…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金融机构把短期负债</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">变成长期资产，同时</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">承担期限、信用和流</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">动性风险；资本和流</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">动性缓冲决定它能承…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：金融机构的资产</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">负债表左侧是资产（贷…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：金融机构的资</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产负债表左侧是资产</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">（贷款、债券、现金</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">和同业资产），右侧</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是负债（存款、借款…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设银行资产 100</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">亿元：90 亿元 5…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设银行资产 100</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">亿元：90 亿元 5</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">年期贷款、10</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">亿元现金；负债为</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">90 亿元 1…</text>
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
  <figcaption>图 1：金融机构资产负债表与期限/信用转换的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">金融机构资产负债表与期限/信用转换：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金融机构资产负债表与期限/信用转换：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，NIM 高不一定是好银行，可能</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是承担了更高信用或流动性风险。第</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">二，资本充足率不是流动性指标，资</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本充足的银行也可能因挤兑失败。第…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，NIM 高不一定是好银行，可能</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是承担了更高信用或流动性风险。第</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">二，资本充足率不是流动性指标，资</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本充足的银行也可能因挤兑失败。第…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 2：金融机构资产负债表与期限/信用转换的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">金融机构资产负债表与期限/信用转换：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金融机构资产负债表与期限/信用转换：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金融机构把短期负债变成长</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期资产，同时承担期限、信…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，NIM 高不一定是好银</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行，可能是承担了更高信用…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，NIM 高不一定是好银行，可能是承</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">担了更高信用或流动性风险。第二，资本…</text>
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
  <figcaption>图 3：金融机构资产负债表与期限/信用转换的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-032-financial-institution-balance-sheets-and-transformation-example-title fig-032-financial-institution-balance-sheets-and-transformation-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-032-financial-institution-balance-sheets-and-transformation-example-title">算例三行卡：银行资产负债表：净息差、损失与久期</title>
    <desc id="fig-032-financial-institution-balance-sheets-and-transformation-example-desc">读图路径：三行分别给出关键数字、单位和算例条件；不是市场数据。</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算例三行卡</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单位为文中标注；样本为本文教学假设</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">净利息收入</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">3.66 亿元</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">90 亿贷款 6% + 10 亿准备金 1% − 92 亿存款 2%</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">贷款损失</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">9 亿元</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">90 亿贷款中 10% 损失</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">利率 +1% 权益变化</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">−4 亿元</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">久期缺口 4 年 × 100 亿资产</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">只看数量关系，不构成预测或投资建议</text>
  </svg>
  <figcaption>图 4：净息差、信用损失与久期缺口同时压缩权益。单位为文中标注；样本为本文教学假设，不是市场或统计数据；只用于展示数量关系。</figcaption>
</figure>

## 练习

1. **概念辨别：** 概念辨别：资本充足和流动性充足为什么不是同一件事？
2. **计算或推理：** 计算：贷款 90 亿元、收益率 6%，存款 90 亿元、成本 2%，净利息收入是多少？
3. **适用条件：** 适用条件：存款保险保护谁，不保护谁？
4. 用 100 字说明“金融机构资产负债表与期限/信用转换”里的核心指标，必须写出分母和单位。
5. 把“资产负债表与净息差”与“期限转换与信用转换”各写成一个可观察变量，并指出二者的时间差。
6. 给“资本、流动性与存款保险”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《金融机构资产负债表与期限/信用转换》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《金融机构资产负债表与期限/信用转换》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《金融机构资产负债表与期限/信用转换》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. 结合《金融机构资产负债表与期限/信用转换》：**图表解读。** 观察图 1“图示”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
11. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《金融机构资产负债表与期限/信用转换》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
12. **来源复核（高阶）。** 在《金融机构资产负债表与期限/信用转换》中，核心来源[1]《Assets and Liabilities of Commercial Banks in the United States (H.8)》（Board of Governors of the Federal Reser…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：FIN-026 金融机构：本文的相邻主文，先读它再读本补篇。请结合《金融机构资产负债表与期限/信用转换》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 资本充足看长期损失吸收能力，流动性看短期现金兑付能力；资本充足的银行也可能因集中挤兑失败。

**2.** 90 × 6% = 5.4 亿元；90 × 2% = 1.8 亿元；净利息收入 3.6 亿元。

**3.** 保护受保存款人（在限额内）；不保护银行股东、普通债权人、未受保产品，也不消除银行经营风险。

**12.** 参考答案：来源[1]为 Board of Governors of the Federal Reserve System 的《Assets and Liabilities of Commercial Banks in the United States (H.8)》（https://www.federalreserve.gov/releases/h8/current/default.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：FIN-026 金融机构：本文的相邻主文，先读它再读本补篇。结合本文的核心内容：金融机构的资产负债表左侧是资产（贷款、债券、现金和同业资产），右侧是负债（存款、借款、发行债券）和权益资本。 作答时还应写出边界或反例：第一，NIM 高不一定是好银行，可能是承担了更高信用或流动性风险。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-032-01"></div>

<div data-photo="PH-FIN-032-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | 用于核对“金融机构资产负债表与期限/信用转换”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] Bank for International Settlements | 用于核对“金融机构资产负债表与期限/信用转换”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] European Central Bank | 用于核对“金融机构资产负债表与期限/信用转换”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Account ownership at a financial institution or with a mobile-money-service provider, primary education or less (% of population ages 15+)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Gross capital formation (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Gross capital formation (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Gross capital formation (constant 2015 US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Gross capital formation (constant LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Board of Governors of the Federal Reserve System. *Assets and Liabilities of Commercial Banks in the United States (H.8)*. Board of Governors of the Federal Reserve System. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.federalreserve.gov/releases/h8/current/default.htm>（访问日期：2026-10-30）
2. Committee on Payments and Market Infrastructures; International Organization of Securities Commissions. *Principles for Financial Market Infrastructures*. Bank for International Settlements. © BIS; linked summary only. <https://www.bis.org/committees/cpmi/pfmi/overview>（访问日期：2026-11-21）
3. European Central Bank. *What is money?*. European Central Bank. ECB statistics terms; attribution required. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.sec.gov/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Account ownership at a financial institution or with a mobile-money-service provider, primary education or less (% of population ages 15+) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FX.OWN.TOTL.PL.ZS>（访问日期：2026-12-19）
8. World Bank. *Gross capital formation (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.TOTL.CD>（访问日期：2026-12-19）
9. World Bank. *Gross capital formation (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.TOTL.CN>（访问日期：2026-12-19）
10. World Bank. *Gross capital formation (constant 2015 US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.TOTL.KD>（访问日期：2026-12-19）
11. World Bank. *Gross capital formation (constant LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.TOTL.KN>（访问日期：2026-12-19）
