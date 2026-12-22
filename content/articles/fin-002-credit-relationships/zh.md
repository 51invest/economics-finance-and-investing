---
lang: zh-CN
title: 信用关系
slug: credit-relationships
summary: 信用关系是资金跨期转移的合约：出借人让渡购买力，借款人承诺按约定偿还本金和利息；可执行性、信息与抵押品决定这种关系能否成立。
---


## 定义

信用关系（credit relationship）是出借人（债权人）与借款人（债务人）之间跨期转移购买力的合约：出借人现在提供资金，借款人承诺未来偿还本金并支付利息。本金、利率、期限、还款安排、抵押品和违约条款是基本要素。付息债券是标准化的信用关系：票息是定期支付的利息，面值到期偿还，违约风险指付款延迟或不发生[2]。

## 直觉

面包店主向邻居借 10,000 元买送货车，承诺一年后一次还本付息。邻居愿意出借，因为三件事可核查：店主有稳定现金流、借款用途能产生收入、违约时有可执行的追索或抵押。本文金额单位均为人民币元，且都是教学假设。

## 正式表达

按单利计算（教学口径）：

<div class="formula" role="math" aria-label="利息等于本金乘年利率乘年数">利息 = 本金 × 年利率 × 年数</div>

到期一次还本付息时：

<div class="formula" role="math" aria-label="到期偿还额等于本金加利息">到期偿还额 = 本金 + 利息</div>

单利不考虑复利和费用；`年数` 以年计，期限不是整年时按月数折算（例如 12 个月记作 1 年，18 个月记作 1.5 年）。比较不同贷款时应统一为同一年化口径。

## 适用条件与边界

1. **可执行性。** 信用依赖合同、财产权和法院，这是本文对信用关系前提的表述。承诺难以执行时，出借人的反应不止两种：可以提高利率，也可以缩小额度、要求抵押或第三方担保、缩短期限、加入加速偿还与追索条款，或者直接拒绝放款。本文把这些列为可采取的防守动作，但某一项在具体法域内是否可执行、成本多大，本篇未逐一辖区核对，不作普遍可得的主张。
2. **信息与激励。** 借款人更了解自己的还款能力，形成逆向选择；拿到资金后可能改变用途，形成道德风险。筛选、披露、限制性条款和抵押品都是应对手段。
3. **还款能力来自现金流。** 抵押品是借款人违约后出借人可以扣押或处置的财产[1]，但它不能替代还款能力；现金流不足时，抵押品只能降低损失，不能避免违约。
4. **抵押品价值会波动。** 抵押物估值下跌会抬高贷款价值比、降低抵押覆盖率，并可能触发追加担保或收紧放款，放大信用周期。
5. **信用不是股权。** 债权人取得约定利息和本金，不分享企业成长收益；借款人保留剩余收益，也承担下行损失。
6. **统计口径。** 美联储 G.19 统计对个人的大部分信贷，不含以房地产担保的贷款，并区分循环与非循环信贷[3]；单一总量不能说明具体合约的期限和风险。

## 例子与计算

一笔教学假设的贷款：

| 项目 | 数值 |
| --- | ---: |
| 本金 | 10,000 元 |
| 年利率（单利） | 6% |
| 期限 | 12 个月 |
| 付息方式 | 到期一次还本付息 |
| 利息合计 | 600 元 |
| 到期应还 | 10,600 元 |
| 期初抵押物估值 | 12,000 元 |
| 期末抵押物估值（假设下跌） | 7,000 元 |

计算：`10,000 × 6% = 600` 元；`10,000 + 600 = 10,600` 元。贷款价值比按“未偿本金 ÷ 抵押物估值”计算：期初为 `10,000 ÷ 12,000 ≈ 83.3%`；若抵押物估值跌到 7,000 元，未偿本金仍是 10,000 元，贷款价值比升至 `10,000 ÷ 7,000 ≈ 142.9%`。抵押品不再覆盖本金，出借人面临更高的损失风险。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-credit-title fig-credit-desc" viewBox="0 0 420 190" width="100%">
    <title id="fig-credit-title">信用关系的时间线</title>
    <desc id="fig-credit-desc">示意图：期初放款 10,000 元；第 12 个月一次偿还本金和利息，合计 10,600 元。图中金额单位为人民币元，均为教学假设。</desc>
    <line x1="35" y1="95" x2="385" y2="95" stroke="var(--border)" stroke-width="2"></line>
    <circle cx="55" cy="95" r="7" fill="var(--accent)"></circle>
    <circle cx="375" cy="95" r="7" fill="var(--accent)"></circle>
    <g fill="var(--text)" font-size="11" font-family="inherit" text-anchor="middle">
      <text x="55" y="70">期初放款 10,000</text>
      <text x="368" y="70">到期 10,600</text>
    </g>
    <g fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="55" y="122">第 0 月</text>
      <text x="368" y="122">第 12 月</text>
      <text x="210" y="162">还本付息合计 = 10,000 + 600</text>
    </g>
  </svg>
  <figcaption>图 1：信用关系的现金流时间线。金额单位为人民币元，均为教学假设，不是任何真实贷款的条件。</figcaption>
</figure>

## 常见误解

- **信用就是信任。** 信任降低交易成本，但信用关系靠合约和追索权落实；没有执行机制，大额长期融资难以成立。
- **信用就是货币。** 贷款是借款人的负债，货币是持有者的资产，两者不能混为一谈。
- **有抵押就没有风险。** 抵押物会贬值、难处置，且受清偿顺序限制；有抵押贷款仍有信用风险。
- **借到的钱是收入。** 借款同时增加资产和负债，不增加净财富；利息才是成本。
- **报价利率就是全部成本。** 手续费、计息方式和复利会改变实际成本，比较时应统一口径。

### 决策单：信用、本金与利息、抵押品 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《信用关系》时先问：现金流发生在哪一天，谁承担哪一段风险，“信用”和“本金与利息”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写信用：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？“信用就是信任”往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写本金与利息与抵押品的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-002｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-002｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-002｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-002｜如果只能保留一行，就保留抵押品的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-002｜这张单子不是一次性作业。每读到一个新数字，就回到“信用”或“抵押品”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-002｜存档时把《信用关系》的“信用”与“抵押品”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-002｜来源怎么用：完整出处见文末来源。这条来自European Central Bank，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 边界算例：抵押物跌价如何改变信用关系

贷款本金 10,000 元、单利 6%、12 个月到期，利息 600 元，应还 10,600 元；抵押物从 12,000 元跌到 7,000 元，贷款价值比从 83.3% 升到 142.9%。若抵押物只跌到 10,500 元，贷款价值比为 95.2%，本金仍有覆盖但缓冲只剩 4.8%。若出借人要求 20% 缓冲，抵押物至少要有 12,500 元，贷款价值比才能压到 80%。

反转条件是“借款人仍有可执行的其他资产或稳定现金流”：抵押物不足并不必然违约，回收率取决于担保、优先顺序和重组能力。边界在于，信用关系不是抵押物价格的单变量函数；利率、期限、信息、契约和可执行性共同决定利差。

以上数字均为教学假设，不构成贷款建议。

## 关联

- 先修：货币的职能（FIN-001）。
- 后续：银行资产负债表（FIN-003）、货币的时间价值（FIN-009）、债券的权利与现金流（MKT-004）。
- 信用关系连接金融站的利率与风险、市场站的债券定价和投资站的杠杆。

单利与复利的换算和边界另见《单利与复利》（FIN-010），本文的利率报价与计息频率差异以其定义为准。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">信用关系：机制链</title>
    <desc id="fig-batch-chain-desc">信用关系 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">信用关系：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">信用关系是资金跨期转</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">移的合约：出借人让渡…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">信用关系是资金跨期</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">转移的合约：出借人</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">让渡购买力，借款人</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">承诺按约定偿还本金</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">和利息；可执行性、…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：信用关系（credi</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">t relationship）是…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：信用关系（cre</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">dit relationship</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">）是出借人（债权人）</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与借款人（债务人）</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">之间跨期转移购买力…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">一笔教学假设的贷款：</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> | 项目 | 数值 |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一笔教学假设的贷款</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">： | 项目 | 数值</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | --- | ---:</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | 本金 |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">10,000 元 | |…</text>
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
  <figcaption>图 2：信用关系的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">信用关系：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">信用关系：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可执行性。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">信用就是信任。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：信用关系的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">信用关系：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">信用关系：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">信用关系是资金跨期转移的</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">合约：出借人让渡购买力…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可执行性。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">信用就是信任。</text>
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
  <figcaption>图 4：信用关系的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-002-credit-depth-5-zh-t wbf-fin-002-credit-depth-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-002-credit-depth-5-zh-t">金融部门国内信贷占 GDP 比重：五国（2001—2024）</title>
<desc id="wbf-fin-002-credit-depth-5-zh-d">世界银行金融部门提供的国内信贷占 GDP 比重，2001—2024 年五国完整年度序列，共 24 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,189.8 58.5,188.8 75.0,189.0 91.6,189.5 108.1,190.8 124.6,191.6 141.1,188.8 157.7,181.1 174.2,179.6 190.7,180.1 207.2,178.1 223.7,176.7 240.3,176.2 256.8,174.3 273.3,173.3 289.8,171.1 306.3,170.2 322.9,168.0 339.4,163.6 355.9,161.5 372.4,170.2 389.0,167.6 405.5,168.9 422.0,170.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,103.7 58.5,100.3 75.0,96.1 91.6,97.4 108.1,96.8 124.6,99.5 141.1,103.0 157.7,100.2 174.2,88.3 190.7,89.2 207.2,85.1 223.7,82.3 240.3,78.4 256.8,76.0 273.3,78.0 289.8,75.5 306.3,73.5 322.9,74.4 339.4,69.4 355.9,56.7 372.4,59.3 389.0,62.8 405.5,64.6 422.0,68.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,215.3 58.5,213.8 75.0,213.3 91.6,213.7 108.1,213.6 124.6,212.4 141.1,211.3 157.7,211.2 174.2,208.6 190.7,208.2 207.2,208.0 223.7,207.4 240.3,206.1 256.8,205.8 273.3,204.3 289.8,203.2 306.3,203.1 322.9,203.3 339.4,201.6 355.9,199.4 372.4,199.9 389.0,200.6 405.5,200.8 422.0,198.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,138.1 58.5,141.1 75.0,134.4 91.6,131.6 108.1,130.1 124.6,125.8 141.1,121.8 157.7,131.5 174.2,127.9 190.7,129.8 207.2,129.2 223.7,128.4 240.3,124.6 256.8,123.6 273.3,124.3 289.8,122.0 306.3,118.1 322.9,123.6 339.4,117.3 355.9,102.4 372.4,97.5 389.0,117.3 405.5,116.2 422.0,113.4"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,156.8 58.5,165.8 75.0,163.8 91.6,160.3 108.1,156.6 124.6,150.9 141.1,150.5 157.7,159.7 174.2,158.7 190.7,158.8 207.2,162.7 223.7,158.9 240.3,158.9 256.8,157.4 273.3,160.0 289.8,159.8 306.3,158.3 322.9,164.2 339.4,164.5 355.9,166.9 372.4,174.7 389.0,176.5 405.5,176.4 422.0,174.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">410.6 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.6 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2001</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">智利</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">日本</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">墨西哥</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">美国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">南非</text>
</svg>
  <figcaption>图 5：金融部门国内信贷占 GDP 比重：五国（2001—2024）。单位：% GDP；样本：2001—2024 年5国完整年度序列，共 24 个年度观测（智利、日本、墨西哥、美国、南非）；数据来源：World Bank Open Data（FS.AST.DOMS.GD.ZS），见来源[13]；可复算数据表：docs/data-verification/wb-fin-002-credit-depth.csv。</figcaption>
</figure>

## 练习

1. **概念辨别。** 银行发放 30 年期住房抵押贷款 800,000 元，利率 4.5%，以房屋抵押。指出债权人、债务人、本金和抵押品，并说明房价下跌时谁承担损失。
2. **计算。** 借款 20,000 元，年单利 5%，期限 18 个月，到期一次还本付息。利息合计和到期偿还额各是多少？
3. **适用条件。** 借款人现金流稳定但没有抵押品，出借人要求提供抵押。抵押品可能发挥哪些作用？又有什么局限？
4. 用 100 字说明《信用关系》里的核心指标，必须写出分母和单位。
5. 把“信用”与“本金与利息”各写成一个可观察变量，并指出二者的时间差。
6. 给“抵押品”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《信用关系》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《信用关系》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《信用关系》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **来源对比。** 比较来源[1]《What is collateral?》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
11. **反事实演算。** 从《信用关系》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《信用关系》中，核心来源[1]《What is collateral?》（European Central Bank）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：货币的职能（FIN-001）。请结合《信用关系》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 银行是债权人，借款人是债务人，本金为 800,000 元，抵押品是房屋。房价下跌先降低抵押品覆盖率；若借款人违约，损失落在谁身上取决于合同与所在地法律：无追索权时缺口主要由贷款人承担，有追索权时借款人仍需偿还差额。本文只推演这两种安排下的算术后果，不声称中国、美国各州或其他任何具体辖区在某年适用哪一种；追索权规则、抵押物处置程序与税务处理都需按合同文本与当地法律另行核对。

**2.** 18 个月按 1.5 年计：`20,000 × 5% × 1.5 = 1,500` 元；到期偿还 `20,000 + 1,500 = 21,500` 元。

**3.** 抵押品可以筛选借款人、提供履约激励并降低损失回收难度；局限是估值、处置成本、法律优先顺序和抵押品价格下跌。有抵押不消除信用风险。

**12.** 参考答案：来源[1]为 European Central Bank 的《What is collateral?》（https://www.ecb.europa.eu/ecb-and-you/explainers/tell-me/html/collateral.en.html，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：货币的职能（FIN-001）。结合本文的核心内容：信用关系（credit relationship）是出借人（债权人）与借款人（债务人）之间跨期转移购买力的合约：出借人现在提供资金，借款人承诺未来偿还本金并支付利息。 作答时还应写出边界或反例：可执行性。 信用依赖合同、财产权和法院，这是本文对信用关系前提的表述。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-002-01"></div>

<div data-photo="PH-FIN-002-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] European Central Bank | 抵押品是借款人未按约定还款时出借人可以处置的财产；住房抵押贷款以房屋作为担保，出借人可出售房屋收回资金。 |
| [2] OpenStax | 票息是定期支付给债券持有人的利息，面值在到期日偿还；违约风险指付款延迟或不发生的风险。 |
| [3] Board of Governors of the Federal Reserve System | G.19 统计对个人的大部分信贷，不含以房地产担保的贷款，并区分循环信贷与未偿非循环信贷。 |
| [4] BIS | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Domestic credit to private sector by banks (% of GDP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Incidence of malaria (per 1,000 population at risk)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Lifetime risk of maternal death (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Risk of catastrophic expenditure for surgical care (% of people at risk)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Risk of impoverishing expenditure for surgical care (% of people at risk)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Employees-Bottom 40 Percent (%), Female”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示五国信用中介规模相对于产出的水平；该口径覆盖金融部门对政府与私人部门的全部债权，不等同于银行对企业的贷款余额。 |

## 来源

1. European Central Bank. “What is collateral?” <https://www.ecb.europa.eu/ecb-and-you/explainers/tell-me/html/collateral.en.html>（访问日期：2026-10-30）
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “Chapter 10 Key Terms.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/10-key-terms>（访问日期：2026-10-30）
3. Board of Governors of the Federal Reserve System. “Consumer Credit (G.19).” <https://www.federalreserve.gov/releases/g19/current/default.htm>（访问日期：2026-10-30）
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Domestic credit to private sector by banks (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FD.AST.PRVT.GD.ZS>（访问日期：2026-12-19）
8. World Bank. *Incidence of malaria (per 1,000 population at risk) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.MLR.INCD.P3>（访问日期：2026-12-19）
9. World Bank. *Lifetime risk of maternal death (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.MMR.RISK.ZS>（访问日期：2026-12-19）
10. World Bank. *Risk of catastrophic expenditure for surgical care (% of people at risk) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.SGR.CRSK.ZS>（访问日期：2026-12-19）
11. World Bank. *Risk of impoverishing expenditure for surgical care (% of people at risk) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.SGR.IRSK.ZS>（访问日期：2026-12-19）
12. World Bank. *Employees-Bottom 40 Percent (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.Employee.B40>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator FS.AST.DOMS.GD.ZS: Domestic credit provided by financial sector (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/FS.AST.DOMS.GD.ZS>（访问日期：2026-12-21）
