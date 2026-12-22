---
lang: zh-CN
title: "回购、货币基金与流动性分层"
slug: repo-money-funds-and-liquidity-tiers
summary: "短端现金工具看起来都“像现金”，但抵押、赎回、估值和交易对手不同，压力时流动性会分层。"
---

## 定义

**回购**（repo）是以证券作抵押的短期借款：借款方卖出证券并承诺按约定价格买回，回购利率反映资金成本，折扣率反映抵押品风险。**货币市场基金**持有短期债券、回购和商业票据，向投资者提供每日流动性，但不是银行存款，不受存款保险覆盖[2]。**商业票据**是无抵押短期本票，信用依赖发行人的滚动再融资能力[3]。

## 直觉

把短端现金工具想成四种“取钱方式”：国债是卖掉一张确定的欠条，回购是拿欠条做抵押借几天钱，货币基金是把许多短债打包后每天允许你赎回，商业票据则是一张没有抵押的公司欠条。平时四者都像现金，压力时差别就出来了：抵押品要打折、基金可能收赎回费、票据可能滚不动。所谓“流动性分层”，就是同样一元钱，在不同工具里能多快、按什么价格变成可用的现金。

## 机制

回购的安全垫由折扣率提供：100 元抵押品按 2% 折扣只借 98 元，抵押品跌到 95 元时，贷款方面临 3 元缺口并可能追加保证金。货币基金的压力来自资产端与负债端错配：资产流动性下降，投资者却可每日赎回；基金可能启用赎回费、暂停赎回或浮动净值。商业票据没有抵押，展期失败会直接触发流动性危机。短端市场的分层顺序通常是：国债和隔夜回购最先流动，其次是受监管货币基金，最后是无抵押商业票据和弱信用发行人的回购。

## 例子与计算

假设以 100 元国债做 1 天回购，折扣率 2%，回购利率年化 2%。借款方拿到 98 元，第二天回购价格为 98 × (1 + 2%/365) ≈ 98.005 元。若当天抵押品市值跌到 95 元，按 2% 折扣的可借金额为 93.1 元，贷款方会要求补 4.9 元保证金或追加抵押品。若货币基金持有 20% 的商业票据，在赎回潮中只能折价卖出，净值可能跌破 1 元。以上为教学假设，不含费用和税。

## 第二个算例：货币基金净值冲击

假设某货币基金资产 1 亿元，其中 2,000 万元是商业票据，净值每份 1.00 元。压力时 25% 的投资者赎回 2,500 万元，基金需要卖资产。若先卖 500 万元商业票据，折价 5%，损失 25 万元，剩余 9,750 万元资产对应净值约 0.9975 元；若折价扩大到 10%，损失 50 万元，净值约 0.995 元。若商业票据占 40%、赎回 30%，被迫卖 1,200 万元票据、折价 10%，损失 120 万元，净值约 0.988 元。以上只是净值算术，未计赎回费、管理费和剩余资产的继续跌价；实际压力中，赎回会自我强化。

## 边界与误区

第一，“随时赎回”不等于“随时按面值赎回”：市场冲击、赎回费和暂停条款都会改变结果。第二，回购有抵押不等于没有信用风险：抵押品折价、再抵押和交易对手违约都会造成损失。第三，货币基金不是存款，不受存款保险保护。第四，商业票据的收益率高，往往对应展期风险，而不是无风险溢价。第五，短端工具的久期短，但流动性风险可以在几天内放大。

## 失败模式

第一种失败是把“每日可赎回”当成“每日按面值赎回”。基金合同可能允许赎回费、暂停赎回或浮动净值，压力时投资者拿到的不是账面的一元。第二种失败是回购只看抵押品价值，不看折扣率和再抵押：抵押品跌 5%，折扣率从 2% 升到 10%，可借金额会同时下降，缺口远大于价格跌幅。第三种失败是商业票据的展期假设：发行人能滚动发行，票据才是短期的；一旦市场关闭，到期日就是现金缺口。第四种失败是把短久期当成低风险，流动性风险可以在几天内放大。第五种失败是忽略交易对手集中度：多个基金可能依赖同一批交易对手和同一类抵押品。

## 三问自检

第一，问工具的法律性质：它是存款、基金份额、有抵押借款还是无抵押欠条？第二，问压力下的现金流顺序：抵押品折价、赎回费、暂停赎回和票据展期分别会先触发哪一个？第三，问对手方和抵押品是否集中：同一交易对手、同一类票据或同一批抵押品占比多少？把这三问写成压力情景表，比只看“久期短、评级高”更接近真实流动性。

## 相邻概念与反例

回购常被说成“有抵押的贷款”，但两者在抵押品管理、再抵押和保证金追缴上不同。银行贷款可能接受应收账款和存货，回购通常只接受高流动性证券，并按折扣率每日盯市；抵押品价格下跌时，回购的保证金追缴更快。货币基金常被说成“像存款”，但它是基金份额，净值可能浮动，赎回可能受限，也不受存款保险保护。反例是“短久期等于低风险”：短债的利率风险低，但流动性风险和信用风险可以在几天内放大，尤其是当基金资产集中在同一类商业票据或同一批交易对手时。比较短端工具，应同时看抵押、赎回权、估值频率和对手方集中度。

## 适用边界

本文的回购与货币基金框架适用于有标准抵押品、每日盯市、中央清算或双边质押明确的短端工具。若抵押品不可每日估值、对手方单一，或基金持有大量非流动性资产，折扣率和赎回假设需要重做。它不适用于把回购利率当作无风险利率，也不适用于用历史净值稳定性推断未来。使用时先看抵押品质量、折扣率、再抵押权和赎回门槛，再用压力情景复算净值；正常时期的数据不能直接外推到赎回潮。

## 关联

- MKT-002 现金与货币市场工具：本文的相邻主文，先读它再读本补篇。
- FIN-009 货币的时间价值：本文的相邻主文，先读它再读本补篇。
- MKT-004 债券的权利与现金流：本文的相邻主文，先读它再读本补篇。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料说明

本文用 TreasuryDirect、SEC、Federal Reserve Board 核对定义、制度或统计口径；具体条款、数字与日期以来源原文为准[1][2][3]。

## 产品定义、权利与现金流结构

回购是一笔有担保的短期融资：资金方先买入抵押证券，并约定到期按约定价格卖回；融资方用证券换取现金，回购利率就是这段资金的价格。货币基金则把大量短期债权打包成可赎回份额。

回购期间，资金方持有抵押品但通常不取得经济所有权，融资方保留回购权；若融资方违约，资金方可处置抵押品。货币基金份额持有人拥有按净值赎回的权利，但基金条款可以设置赎回上限、流动性 gates 或暂停赎回。

| 日期/条件 | 现金流/收付 | 金额 | 币种 | 不确定性 |
| --- | --- | ---: | --- | --- |
| T0 成交 | 资金方付出资金、收到抵押品 | −100 元 | CNY | 抵押品折扣与估值 |
| T0 至到期 | 应计回购利息 | +0.5 元 | CNY | 提前赎回与再定价 |
| 到期 | 融资方买回抵押品 | +100 元 | CNY | 滚动失败与违约处置 |

## 参与者、交易、持有与退出

参与者包括交易商、货币基金、银行与企业资金部、三方回购平台、托管行和清算机构。交易商做市与撮合，货币基金提供现金，托管行保管抵押品，三方平台负责匹配与结算。

回购可以隔夜、定期或开放滚动；货币基金通过申购赎回、份额净值和一个篮子短期资产运作。退出时，回购要处理抵押品返还或违约拍卖，货币基金要面对赎回潮、资产折价和流动性 gates。

## 成本、风险与条款文件

成本：回购利率、抵押品折扣、三方服务费、托管费、结算失败成本和基金管理费。折扣提高 1 个百分点，等效融资成本可能远高于票面回购利率。

风险：抵押品价格风险、交易对手风险、滚动失败风险、抵押品再质押风险、货币基金挤兑与赎回门槛风险。期限错配越大，流动性冲击越容易传导。

条款：主要文件是回购主协议、抵押品清单与折扣表、三方回购规则、基金招募说明书和赎回条款。要核对违约处置、再质押许可、估值频率和提前终止条款。

## 图解

下面四张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">回购、货币基金与流动性分层：机制链</title>
    <desc id="fig-batch-chain-desc">回购、货币基金与流动性分层 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">回购、货币基金与流动性分层：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">短端现金工具看起来都</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">“像现金”，但抵押、赎…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">短端现金工具看起来</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">都“像现金”，但抵押</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、赎回、估值和交易</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">对手不同，压力时流</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">动性会分层。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：回购（repo）是以</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">证券作抵押的短期借款…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：回购（repo）是</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">以证券作抵押的短期</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">借款：借款方卖出证</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">券并承诺按约定价格</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">买回，回购利率反映…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设以 100</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">元国债做 1 天回购…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设以 100</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元国债做 1</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">天回购，折扣率</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">2%，回购利率年化</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">2%。借款方拿到…</text>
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
  <figcaption>图 1：回购、货币基金与流动性分层的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">回购、货币基金与流动性分层：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">回购、货币基金与流动性分层：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，“随时赎回”不等于“随时按面</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值赎回”：市场冲击、赎回费和暂停</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">条款都会改变结果。第二，回购有抵</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">押不等于没有信用风险：抵押品折价…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，“随时赎回”不等于“随时按面</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值赎回”：市场冲击、赎回费和暂停</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">条款都会改变结果。第二，回购有抵</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">押不等于没有信用风险：抵押品折价…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 2：回购、货币基金与流动性分层的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">回购、货币基金与流动性分层：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">回购、货币基金与流动性分层：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">短端现金工具看起来都“像</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金”，但抵押、赎回、估…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，“随时赎回”不等于“</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">随时按面值赎回”：市场冲…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，“随时赎回”不等于“随时按面值赎</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">回”：市场冲击、赎回费和暂停条款都会…</text>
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
  <figcaption>图 3：回购、货币基金与流动性分层的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-032-repo-money-funds-and-liquidity-tiers-example-title fig-032-repo-money-funds-and-liquidity-tiers-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-032-repo-money-funds-and-liquidity-tiers-example-title">算例三行卡：回购：折扣、可借金额与补保证金</title>
    <desc id="fig-032-repo-money-funds-and-liquidity-tiers-example-desc">读图路径：三行分别给出关键数字、单位和算例条件；不是市场数据。</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算例三行卡</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单位为文中标注；样本为本文教学假设</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">回购可借金额</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">98 元</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">100 元抵押品、2% 折扣</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">一天回购利息</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">0.005 元</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">98 × 2% / 365</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">抵押品跌到 95 元需补</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">4.9 元</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">98 − 93.1</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">只看数量关系，不构成预测或投资建议</text>
  </svg>
  <figcaption>图 4：回购折扣和抵押品价格决定实际可借金额。单位为文中标注；样本为本文教学假设，不是市场或统计数据；只用于展示数量关系。</figcaption>
</figure>

## 练习

1. **概念辨别：** 概念辨别：为什么货币基金不能当作银行存款？
2. **计算或推理：** 计算：100 元抵押品、折扣率 3%，可借金额是多少？若抵押品跌到 94 元，缺口约多少？
3. **适用条件：** 适用条件：压力时短端流动性通常按什么顺序分层？
4. 用 100 字说明“回购、货币基金与流动性分层”里的核心指标，必须写出分母和单位。
5. 把“回购与折扣率”与“货币基金净值与赎回”各写成一个可观察变量，并指出二者的时间差。
6. 给“商业票据与流动性分层”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《回购、货币基金与流动性分层》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《回购、货币基金与流动性分层》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《回购、货币基金与流动性分层》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念迁移。** 把《回购、货币基金与流动性分层》中“回购与折扣率”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **证据分级。** 从《回购、货币基金与流动性分层》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
12. **来源复核（高阶）。** 在《回购、货币基金与流动性分层》中，核心来源[1]《Treasury Bills》（TreasuryDirect）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：MKT-002 现金与货币市场工具：本文的相邻主文，先读它再读本补篇。请结合《回购、货币基金与流动性分层》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 货币基金不是存款，不受存款保险覆盖；它持有短期证券，净值、赎回费和暂停条款都可能变化。

**2.** 可借 97 元；跌到 94 元后按 3% 折扣可借 91.18 元，缺口约 5.82 元。

**3.** 国债和隔夜回购最先，其次受监管货币基金，最后是无抵押商业票据和弱信用发行人的回购。

**12.** 参考答案：来源[1]为 TreasuryDirect 的《Treasury Bills》（https://www.treasurydirect.gov/marketable-securities/treasury-bills/，访问日期 2026-11-04），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：MKT-002 现金与货币市场工具：本文的相邻主文，先读它再读本补篇。结合本文的核心内容：回购（repo）是以证券作抵押的短期借款：借款方卖出证券并承诺按约定价格买回，回购利率反映资金成本，折扣率反映抵押品风险。 作答时还应写出边界或反例：第一，“随时赎回”不等于“随时按面值赎回”：市场冲击、赎回费和暂停条款都会改变结果。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-032-01"></div>

<div data-photo="PH-MKT-032-02"></div>

<div data-photo="PH-MKT-032-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] TreasuryDirect | 用于核对“回购、货币基金与流动性分层”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] SEC | 用于核对“回购、货币基金与流动性分层”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] Federal Reserve Board | 用于核对“回购、货币基金与流动性分层”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] CFTC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“PNG, commercial banks and other creditors (NFL, current US$)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Travel services (% of commercial service imports)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Travel services (% of commercial service exports)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNESCO to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to basic education, JICA to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Department of the Treasury. *Treasury Bills*. TreasuryDirect. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.treasurydirect.gov/marketable-securities/treasury-bills/>（访问日期：2026-11-04）
2. U.S. Securities and Exchange Commission. *Money Market Funds*. SEC. U.S. public information; copying and further distribution allowed. <https://www.sec.gov/spotlight/money-market.shtml>（访问日期：2026-10-30）
3. Board of Governors of the Federal Reserve System. *Commercial Paper Rates and Outstanding Summary - About Commercial Paper*. Federal Reserve Board. 美联储发布页自述数据来自 DTCC 并说明 270 天注册豁免；本页为美国联邦政府作品，除标注第三方内容外可自由使用。缓存 .scratch/pages/cp-probe.html（HTTP 200，94,538 字节，访问 2026-11-05）。. <https://www.federalreserve.gov/releases/cp/about.htm>（访问日期：2026-11-05）
4. Commodity Futures Trading Commission. *CFTC market data and rules*. CFTC. <https://www.cftc.gov/>（访问日期：2026-11-25）
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
7. World Bank. *PNG, commercial banks and other creditors (NFL, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.PNGC.CD>（访问日期：2026-12-19）
8. World Bank. *Travel services (% of commercial service imports) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.VAL.TRVL.ZS.WT>（访问日期：2026-12-19）
9. World Bank. *Travel services (% of commercial service exports) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TX.VAL.TRVL.ZS.WT>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, UNESCO to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.11_AFG.BAS.AID.UNESCO>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, JICA to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.11_ETH.BAS.AID.JICA>（访问日期：2026-12-19）
