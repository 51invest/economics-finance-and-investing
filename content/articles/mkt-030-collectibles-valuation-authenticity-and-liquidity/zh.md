---
lang: zh-CN
title: 收藏品估值：真伪、来源与流动性
slug: collectibles-valuation-authenticity-and-liquidity
summary: 收藏品的价格来自稀缺、来源和需求，但真伪、交易成本与退出流动性决定了买家实际拿到什么。
---


## 定义

收藏品是非生产性资产：它不产生利息或经营现金流，持有还要支付保管、保险和鉴定费用。其价格由稀缺性、来源（provenance）、品相、作者声誉和买方身份需求共同决定。**来源链**指从创作、首次交易、展览、拍卖到当前持有的可验证记录；**流动性**指在合理时间内以接近估价成交的能力。拍卖纪录只是单次成交，不是随时可兑现的报价。

## 直觉

把收藏品想成一套只有一扇门的房间：买家进门时付一次钱，出门时还要再付一次钱，中间每年交保管、保险和鉴定的费用。画廊标签上的价格只是“进门价”，不是“到手价”；拍卖落槌价也只是“出门前的参考”，不是卖家最终收到的钱。真正决定盈亏的是买入总成本、持有期现金流出和退出时的净回款。

## 机制

估值通常用可比成交：选同一作者、同一时期、相似尺寸和品相的作品，再按日期、品相、来源和买家佣金调整。真伪风险会压低价格，因为买家要承担鉴定失败和无法转售的风险。流动性折价在冷门作者、超大件和涉及出口许可的作品上更明显。法律权利要分开看：买下画作不等于取得版权，版权仍可能属于作者或继承人；专利、商标与实物所有权也各自独立[2][3]。反洗钱规则还要求拍卖行和交易商识别客户与资金来源[1]。

## 例子与计算

假设某作品落槌价 100 万元，买方佣金 20%，卖方佣金 10%，每年保管保险为作品价值的 1%，持有 5 年。买家实际支付 120 万元；5 年持有成本约 5 万元（按落槌价简化计算）；卖出时卖家收到 90 万元，扣持有成本后净 85 万元。即使落槌价不变，买家也亏 35 万元；落槌价必须上涨约 41% 才能打平（120 → 170，再扣 10% 佣金和 5 万元成本）。以上为教学假设，不含税、汇率和融资成本。

## 第二个算例：真伪概率与期望值

假设两件外观相同的作品，市场对“确真”作品的估价为 200 万元。A 件来源链完整、鉴定一致，买家认为 98% 为真；B 件缺少早期记录，买家只认为 80% 为真。若赝品价值按 0 处理，A 的期望价值为 196 万元，B 为 160 万元；即使 B 的落槌价只有 170 万元，按期望值仍可能买贵。现实中赝品未必为零，可能有装饰价值或部分退款，但逻辑不变：真伪不确定性要用概率和下行价值折算，而不是只用一句“来源清晰”。若鉴定费 2 万元、复检费 1 万元，B 的可接受价格还要再扣 3 万元。以上为教学假设。

## 正式表达

收藏品的期望价值可写成 `EV = p × V_genuine + (1 − p) × V_salvage − C_verify`，其中 `p` 是真品概率，`V_genuine` 是真品市场价值，`V_salvage` 是赝品或残值，`C_verify` 是鉴定成本。流动性折价可写成 `(P_market − P_quick) / P_market`，其中 `P_quick` 是快速变现价。

## 边界与误区

第一，稀缺不等于可投资：供给固定但需求可能消失，流动性可能比供给更稀缺。第二，拍卖估价区间不是承诺价，成交价还受当天竞买人和情绪影响。第三，来源清晰不等于真伪已证实，鉴定意见也有利益冲突和错误。第四，版权、物权、展览权和出口许可各自独立，跨境交易还要看来源国法律。第五，把收藏品纳入组合时，应把保管、保险、鉴定和退出时间当作成本，而不是忽略。

## 失败模式

第一种失败是把拍卖纪录当成指数。单件作品的价格受尺寸、品相、来源、竞买人结构和当天情绪影响，无法像股票指数那样代表整个市场。第二种失败是把“来源清晰”当成“真伪已证”：来源记录只能证明流转链，不能证明作者归属，鉴定机构也可能有利益冲突。第三种失败是忽略退出摩擦：大件作品、出口许可、失窃登记和版权争议都会延长成交时间，期间保管保险继续烧钱。第四种失败是把物权与版权混为一谈：买下实物不等于取得复制、展览或衍生开发权。

## 三问自检

第一，问“到手价是多少”：落槌价加买方佣金、税、运输和鉴定，才是买入成本。第二，问“每年要烧多少钱”：保管、保险、维护和融资是否已计入持有期。第三，问“谁会接盘、多久能成交”：买家范围、出口限制和版权状态是否支持你预期的退出时间。三问的答案都应写成数字或区间；只写“长期看好”不足以覆盖收藏品的非流动性。

## 相邻概念与反例

收藏品常被当作“实物资产”或“另类投资”，但它与房地产、股票的关键差别是现金流和估值频率。房产有租金、股票有分红，收藏品只有持有成本和退出价格；房产可以按可比交易高频估值，收藏品可能几年没有一笔公开成交。反例是“拍卖纪录就是市场价”：如果纪录来自一场只有两位竞买人的专场，且买家佣金、税和融资安排未披露，这个价格不能直接用于另一件作品的估值。另一个反例是“稀缺就保值”：稀缺只约束供给，不保证需求；如果下一代的审美或合规偏好改变，供给不变而需求消失，价格仍会下跌。比较收藏品与金融资产时，应把流动性折价、鉴定风险和持有成本单独列出。

## 适用边界

本文的收藏品估值框架适用于有可追溯成交、可鉴定真伪、且买家群体可识别的门类。若作品缺乏出版著录、来源链断裂，或交易主要在私洽市场完成，可比成交和流动性折价都难以估计。它不适用于把收藏品当作抵押品融资的估值，也不适用于无法合法交易的对象。使用时先做真伪和权属审查，再用至少三笔可比成交和持有成本复算；单场拍卖的最高价不能当作整类资产的市场价。

### 决策单：真伪与来源链、可比成交与品相调整、流动性、费用与法律权利 怎么放进同一张表

这张交易单先写“谁付钱、付给谁、什么时候付”。读《收藏品估值：真伪、来源与流动性》时，把“真伪与来源链”“可比成交与品相调整”“流动性、费用与法律权利”分别放进价格、成本和合约三栏。这是概念文，先把定义和边界钉住，不急着找政策结论。

先写真伪与来源链的报价口径：元/吨、元/桶、百分比还是基点？含税还是不含税，现货还是期货，哪一个交割月？“把相关关系当成因果关系”往往来自报价单位和合约单位不一致；先换算成同一单位，再比较价差。

接着写可比成交与品相调整与流动性、费用与法律权利的关系：原料、运费、加工费、保证金和基差谁先动，最后改变哪一项现金流。链条上每一环都要写时间和地点，不能只写“成本上升”。

MKT-030｜然后把正文交易算例放回同一张表：先抄下报价单位、合约单位、手续费、保证金和交割成本，换算成同一单位后复算一次，再改一个参数看价差是否翻转。纸面价差不等于可执行利润；若交割品级、仓库或时间窗口不匹配，价差再大也可能做不了。

MKT-030｜最后写反证：若基差走阔、交割品级不符、保证金上调或库容不足，真伪与来源链的优势是否消失？把“不做的条件”写清楚，比只写方向判断更有用。

MKT-030｜再把合约规则放进来。合约乘数、最小变动、涨跌停、交割单位和最后交易日都会改变盈亏；同一品种不同月份的流动性和基差也不同，不能把主力合约的价格直接套到远月。

MKT-030｜如果只能保留一行，就保留流动性、费用与法律权利的执行条件：在哪一个价格、哪一个合约、扣除哪些费用后仍然为正。其余解释可以压缩，这一行不能省；它决定这张单子是交易计划，还是行情评论。

MKT-030｜这张单子不是一次性作业。每读到一个新数字，就回到“真伪与来源链”或“流动性、费用与法律权利”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

MKT-030｜存档时把《收藏品估值：真伪、来源与流动性》的“真伪与来源链”与“流动性、费用与法律权利”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

MKT-030｜来源怎么用：完整出处见文末来源。这条来自Financial Action Task Force，只支撑合约规则或成本口径，不构成交易建议。引用时把作者、标题、年份和访问日期写全，别把教学报价当成实时行情。

## 关联

- 继续读：收藏品价格指数：重复交易、幸存者偏差与真伪（MKT-064）、艺术品与收藏品定价：拍卖记录、交易成本与价格指数（MKT-097）、葡萄酒、名表与稀缺资产：仓储、真伪与流动性折价（MKT-098）。
- MKT-028 收藏与其他另类：本文的相邻主文，先读它再读本补篇。
- MKT-021 房地产与 REITs：本文的相邻主文，先读它再读本补篇。
- MKT-022 私募股权信贷与对冲基金：本文的相邻主文，先读它再读本补篇。
- MKT-009 黄金持有方式比较：本文的相邻主文，先读它再读本补篇。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料说明

本文用 FATF、WIPO、USPTO 核对定义、制度或统计口径；具体条款、数字与日期以来源原文为准[1][2][3]。

第一个误区是只看拍卖成交价，不看买方佣金、卖方佣金、保险和运输；到手收益可能远低于落槌价。第二个误区是把“有证书”当成“必然真品”，忽略鉴定机构的利益冲突和证书可伪造。第三个误区是忽略流动性：估值 100 万元不等于能在合理时间内变现 100 万元。

## 图解

下面四张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">收藏品估值：真伪、来源与流动性：机制链</title>
    <desc id="fig-batch-chain-desc">收藏品估值：真伪、来源与流动性 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">收藏品估值：真伪、来源与流动性：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">收藏品的价格来自稀缺</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">、来源和需求，但真伪…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收藏品的价格来自稀</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">缺、来源和需求，但</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">真伪、交易成本与退</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">出流动性决定了买家</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">实际拿到什么。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：收藏品是非生产</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">性资产：它不产生利息…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：收藏品是非生</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产性资产：它不产生</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">利息或经营现金流，</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">持有还要支付保管、</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">保险和鉴定费用。其…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设某作品落槌价</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">100 万元，买方佣金…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设某作品落槌价</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">100 万元，买方佣金</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 20%，卖方佣金</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">10%，每年保管保险</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">为作品价值的…</text>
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
  <figcaption>图 1：收藏品估值：真伪、来源与流动性的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">收藏品估值：真伪、来源与流动性：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">收藏品估值：真伪、来源与流动性：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，稀缺不等于可投资：供给固定</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">但需求可能消失，流动性可能比供给</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">更稀缺。第二，拍卖估价区间不是承</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">诺价，成交价还受当天竞买人和情绪…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，稀缺不等于可投资：供给固定</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">但需求可能消失，流动性可能比供给</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">更稀缺。第二，拍卖估价区间不是承</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">诺价，成交价还受当天竞买人和情绪…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 2：收藏品估值：真伪、来源与流动性的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">收藏品估值：真伪、来源与流动性：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">收藏品估值：真伪、来源与流动性：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收藏品的价格来自稀缺、来</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">源和需求，但真伪、交易成…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，稀缺不等于可投资：</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">供给固定但需求可能消失…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，稀缺不等于可投资：供给固定但需</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">求可能消失，流动性可能比供给更稀缺。…</text>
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
  <figcaption>图 3：收藏品估值：真伪、来源与流动性的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-030-collectibles-valuation-authenticity-and-liquidity-example-title fig-030-collectibles-valuation-authenticity-and-liquidity-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-030-collectibles-valuation-authenticity-and-liquidity-example-title">算例三行卡：收藏品：落槌价、到手价与退出</title>
    <desc id="fig-030-collectibles-valuation-authenticity-and-liquidity-example-desc">读图路径：三行分别给出关键数字、单位和算例条件；不是市场数据。</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算例三行卡</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单位为文中标注；样本为本文教学假设</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">落槌价</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">100 万元</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">拍卖成交价</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">买家实付</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">120 万元</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">含 20% 买方佣金</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">五年后净收回</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">85 万元</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">90 万元卖出减 5 万元持有成本</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">只看数量关系，不构成预测或投资建议</text>
  </svg>
  <figcaption>图 4：落槌价不是到手价，退出还要扣佣金和持有成本。单位为文中标注；样本为本文教学假设，不是市场或统计数据；只用于展示数量关系。</figcaption>
</figure>

## 练习

1. **概念辨别：** 概念辨别：为什么“拍卖成交价上涨”不能直接当作收藏品的年化收益？
2. **计算或推理：** 计算：落槌价 100 万元、买卖双方佣金各 10%、持有 3 年保管保险共 3 万元，忽略税和融资，打平所需落槌价约为多少？
3. **适用条件：** 适用条件：买下一件作品后，哪些权利不会自动随实物转移？
4. 用 100 字说明“收藏品估值：真伪、来源与流动性”里的核心指标，必须写出分母和单位。
5. 把“真伪与来源链”与“可比成交与品相调整”各写成一个可观察变量，并指出二者的时间差。
6. 给“流动性、费用与法律权利”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《收藏品估值：真伪、来源与流动性》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《收藏品估值：真伪、来源与流动性》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《收藏品估值：真伪、来源与流动性》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念迁移。** 把《收藏品估值：真伪、来源与流动性》中“真伪与来源链”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **反事实演算。** 从《收藏品估值：真伪、来源与流动性》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《收藏品估值：真伪、来源与流动性》中，核心来源[1]《Money Laundering and Terrorist Financing in the Art and Antiquities Market》（FATF）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：MKT-028 收藏与其他另类：本文的相邻主文，先读它再读本补篇。请结合《收藏品估值：真伪、来源与流动性》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 成交价是单次交易，未扣买方佣金、卖方佣金、保管保险、鉴定和税费；且不同作品不可直接比较。

**2.** 买入支付 110 万元；卖出净额需 113 万元（含 3 万元持有成本），落槌价需约 125.6 万元（113/0.9）。

**3.** 版权、商标、专利、展览许可和出口许可等权利各自独立，不随实物所有权自动转移。

**12.** 参考答案：来源[1]为 FATF 的《Money Laundering and Terrorist Financing in the Art and Antiquities Market》（https://www.fatf-gafi.org/en/publications/Methodsandtrends/Money-Laundering-Terrorist-Financing-Art-Antiquities-Market.html，访问日期 2026-11-21），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：MKT-028 收藏与其他另类：本文的相邻主文，先读它再读本补篇。结合本文的核心内容：收藏品是非生产性资产：它不产生利息或经营现金流，持有还要支付保管、保险和鉴定费用。 作答时还应写出边界或反例：第一，稀缺不等于可投资：供给固定但需求可能消失，流动性可能比供给更稀缺。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-030-01"></div>

<div data-photo="PH-MKT-030-02"></div>

<div data-photo="PH-MKT-030-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] FATF | 用于核对“收藏品估值：真伪、来源与流动性”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] WIPO | 用于核对“收藏品估值：真伪、来源与流动性”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] USPTO | 用于核对“收藏品估值：真伪、来源与流动性”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to basic education, CIDA to Vietnam (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, Denmark to Zambia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, Sida to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, Japan Government to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Financial Action Task Force. *Money Laundering and Terrorist Financing in the Art and Antiquities Market*. FATF. © FATF/OECD; linked summary only. <https://www.fatf-gafi.org/en/publications/Methodsandtrends/Money-Laundering-Terrorist-Financing-Art-Antiquities-Market.html>（访问日期：2026-11-21）
2. World Intellectual Property Organization. *Frequently Asked Questions: Copyright*. WIPO. © WIPO; linked summary only. <https://www.wipo.int/en/web/copyright/faq-copyright>（访问日期：2026-11-21）
3. U.S. Patent and Trademark Office. *Managing a patent: Nature of rights*. USPTO. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.uspto.gov/patents/basics/manage>（访问日期：2026-11-21）
4. U.S. Securities and Exchange Commission. *SEC market regulation*. SEC. <https://www.sec.gov/>（访问日期：2026-11-25）
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
7. World Bank. *International aid disbursed to basic education, CIDA to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_VNM.BAS.AID.CIDA>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, Denmark to Zambia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_ZMB.BAS.AID.DNK>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, Sida to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_AFG.BAS.AID.SIDA>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, Japan Government to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_ETH.BAS.AID.JPN>（访问日期：2026-12-19）
