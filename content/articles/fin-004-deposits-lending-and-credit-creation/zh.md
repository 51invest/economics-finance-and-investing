---
lang: zh-CN
title: 存款贷款与信用创造
slug: deposits-lending-and-credit-creation
summary: 银行发放贷款时在借款人账户记入等额存款，货币由此产生；信用创造受准备金、资本、流动性与借款需求约束，货币乘数只是上限而非精确预测。
---

## 定义

信用创造（credit creation）指银行发放贷款时，在借款人账户记入等额存款，从而增加广义货币的过程。银行不需要先等待等额存款才能放贷；贷款本身创造出可以支付的存款[1]。

## 直觉

银行批准贷款时不搬出现金，只在借款人账户记一笔存款。借款人付给收款人后，这笔钱进入流通；贷款偿还时，存款相应减少，货币随之消失。整个银行体系的存款因此可以数倍于准备金。

## 正式表达

设准备金率为 r，银行体系新增准备金为 R，则存款上限 `D = R ÷ r`，货币乘数 `m = 1 ÷ r`[1]。该式假设公众不额外持有现金、银行不留超额准备金；任一条件不成立时，实际扩张都小于这个上限。r = 10%、R = 100 元时，上限为 1,000 元，逐轮如下：

表 1：逐轮存款扩张（单位：人民币元，教学假设）

| 轮次 | 新增存款 | 留存准备金 | 新增贷款 |
| --- | ---: | ---: | ---: |
| 1 | 100.00 | 10.00 | 90.00 |
| 2 | 90.00 | 9.00 | 81.00 |
| 3 | 81.00 | 8.10 | 72.90 |
| 后续轮次 | 729.00 | 72.90 | 656.10 |
| **合计** | **1,000.00** | **100.00** | **900.00** |

## 适用条件与边界

1. **借款需求与信用标准。** 欧洲央行银行贷款调查同时衡量对企业与家庭贷款的供给和需求[3]；没有合格借款人，准备金不会自动变成信贷。
2. **资本与盈利（本文推演）。** 贷款违约侵蚀权益、资本不足即须收缩资产，是按本篇与 FIN-003 的教学算术得出的关系（资产损失超过权益就资不抵债），不是任何来源的表述：本站取回的 27.4 与美联储准备金页都不出现 capital adequacy／shrink assets 这类承载该主张的短语（脚本在全页超集上断言）。因此本条不挂来源标记，也不当作统计结论。
3. **现金漏损与超额准备金。** 公众多持有现金、银行多留准备金，都会降低实际扩张倍数。
4. **准备金率不是固定闸门。** 美联储对交易账户、非个人定期存款和欧洲货币负债设定准备金率；净交易账户自 2020 年 3 月 26 日为零，非个人定期存款与欧洲货币负债自 1990 年 12 月 27 日起为零[2]；扩张仍受资本、流动性与需求约束。
5. **单家银行受限（结算部分为本文推演）。** 一家银行放贷后要与别的银行结算，缺结算资金时须借款或收缩资产——这一句在本站取回的两页里都没有对应表述（27.4 全页 clearing／settlement funds／must settle 均 0 命中；美联储准备金页 settlement funds／must settle 0 命中，其 settlement 与 Clearinghouse 只出现在支付服务与导航名称里），属本文自身推理。教科书确实单独分析一家银行（逐字"Money Creation by a Single Bank Start with a hypothetical bank called Singleton Bank."[1]），而货币创造的倍数口径写给整个体系：逐字"If all banks loan out their excess reserves, the money supply will expand. In a multi-bank system, institutions determine the amount of money that the system can create by using the money multiplier."[1]。所以"贷款创造存款"讲的是体系整体，不是任意一家银行可以独自成立的说法。

## 例子与计算

R = 100 元、r = 10% 时上限为 1,000 元。若合格借款需求合计只有 600 元，实际新增存款就是 600 元，所需准备金 `600 × 10% = 60` 元，100 元里余下 40 元停留在超额准备金；距表 1 的 1,000 元上限还差 400 元。乘数是上限，不是预测值。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-credit-title fig-credit-desc" viewBox="0 0 420 190" width="100%">
    <title id="fig-credit-title">存款逐轮扩张示意</title>
    <desc id="fig-credit-desc">示意图：准备金率 10%、新增准备金 100 元时，第 1 轮新增存款 100 元，第 2 轮 90 元，第 3 轮 81 元，逐轮递减，合计上限 1,000 元。金额单位为人民币元，均为教学假设。</desc>
    <g fill="var(--accent)">
      <rect x="70" y="35" width="300" height="24" opacity="0.9"></rect>
      <rect x="70" y="75" width="270" height="24" opacity="0.7"></rect>
      <rect x="70" y="115" width="243" height="24" opacity="0.5"></rect>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="70" y="28">第 1 轮 100</text>
      <text x="70" y="68">第 2 轮 90</text>
      <text x="70" y="108">第 3 轮 81</text>
      <text x="70" y="160">余下各轮递减，合计上限 1,000</text>
    </g>
  </svg>
  <figcaption>图 1：准备金率 10% 时的逐轮扩张。柱长按比例绘制，数值见表 1；全部为教学假设。</figcaption>
</figure>

图 1 是逐轮扩张的柱形。图 2 换一张简化 T 账户，把“贷款创造存款”落在银行自己的资产和负债上：放贷 90 元时，资产端多一笔贷款，负债端多一笔存款；借款人支付后，存款转到收款行，银行 A 留下准备金和贷款。

<figure id="figure-t-account">
  <svg role="img" aria-labelledby="fig-taccount-title fig-taccount-desc" viewBox="0 0 380 300" width="100%">
    <title id="fig-taccount-title">一笔 90 元贷款怎样改变银行 A 的 T 账户</title>
    <desc id="fig-taccount-desc">放贷前，银行 A 资产端有准备金一百元，负债端有存款一百元。发放九十元贷款并支付给另一家银行的客户后，资产端变为准备金十元和贷款九十元，负债端仍为存款一百元；两边合计都是一百元。收款行因此收到九十元存款，进入下一轮。</desc>
    <g font-family="inherit">
      <rect x="6" y="44" width="170" height="190" rx="10" fill="var(--surface-2)" stroke="var(--border)"/>
      <rect x="204" y="44" width="170" height="190" rx="10" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="91" y="32" font-size="11.2" font-weight="650" fill="var(--secondary)" text-anchor="middle">放贷前</text>
      <text x="289" y="32" font-size="11.2" font-weight="650" fill="var(--secondary)" text-anchor="middle">贷款支付后</text>
      <line x1="6" y1="70" x2="176" y2="70" stroke="var(--border)"/>
      <line x1="91" y1="44" x2="91" y2="234" stroke="var(--border)"/>
      <line x1="6" y1="206" x2="176" y2="206" stroke="var(--border)"/>
      <line x1="204" y1="70" x2="374" y2="70" stroke="var(--border)"/>
      <line x1="289" y1="44" x2="289" y2="234" stroke="var(--border)"/>
      <line x1="204" y1="206" x2="374" y2="206" stroke="var(--border)"/>
      <g font-size="10.2" fill="var(--muted)">
        <text x="14" y="62">资产</text>
        <text x="99" y="62">负债</text>
        <text x="212" y="62">资产</text>
        <text x="297" y="62">负债</text>
      </g>
      <g font-size="10.8" fill="var(--text)">
        <text x="14" y="94">准备金 100</text>
        <text x="99" y="94">存款 100</text>
        <text x="14" y="224">合计 100</text>
        <text x="99" y="224">合计 100</text>
        <text x="212" y="94">准备金 10</text>
        <text x="212" y="122">贷款 90</text>
        <text x="297" y="94">存款 100</text>
        <text x="212" y="224">合计 100</text>
        <text x="297" y="224">合计 100</text>
      </g>
      <g font-size="9.8" fill="var(--muted)" text-anchor="middle">
        <text x="91" y="158">资产 = 负债（简化）</text>
        <text x="289" y="158">贷款支付，准备金减少</text>
      </g>
      <line x1="180" y1="140" x2="194" y2="140" stroke="var(--muted)" stroke-width="1.5"/>
      <path d="M194 136 L204 140 L194 144 z" fill="var(--muted)"/>
      <rect x="6" y="244" width="368" height="46" rx="8" fill="var(--accent-soft)" stroke="var(--border)"/>
      <text x="18" y="264" font-size="10.5" fill="var(--text)">10 准备金 + 90 贷款 = 100 存款；收款行获 90，进入下一轮。</text>
      <text x="18" y="282" font-size="9.8" fill="var(--muted)">贷款留在银行 A，存款付给收款人；未显示资本、利息与风险加权。</text>
    </g>
  </svg>
  <figcaption>图 2：单一银行在 100 元初始存款、10% 准备金率下的简化 T 账户。发放 90 元贷款并全部支付给另一家银行的客户后，银行 A 保留 10 元准备金和 90 元贷款，存款仍是 100 元；收款行收到 90 元存款，进入表 1 的下一轮。数字为教学假设。</figcaption>
</figure>

## 常见误解

- **银行把储户存款转借出去。** 贷款与存款同时产生，还款时同时消失；银行不是单纯的中介转手。
- **乘数能精确预测货币量。** 乘数只是上限，受需求、漏损、资本与监管影响，实际值通常更低。
- **信用创造等于印钞。** 新存款是银行负债，需要借款人支付利息并归还本金。

### 决策单：存款、银行贷款、信用创造 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《存款贷款与信用创造》时先问：现金流发生在哪一天，谁承担哪一段风险，“存款”和“银行贷款”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写存款：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？“银行把储户存款转借出去”往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写银行贷款与信用创造的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-004｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-004｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-004｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-004｜如果只能保留一行，就保留信用创造的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-004｜这张单子不是一次性作业。每读到一个新数字，就回到“存款”或“信用创造”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-004｜存档时把《存款贷款与信用创造》的“存款”与“信用创造”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-004｜来源怎么用：完整出处见文末来源。这条来自Steven A. Greenlaw; David Shapiro; Daniel MacDonald，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 边界算例：准备金率减半，信用上限并不自动翻倍

R=100 元、r=10% 时上限 1,000 元；合格借款需求只有 600 元时，实际新增存款 600 元、所需准备金 60 元、剩下 40 元是超额准备金。若 r 降到 5%，上限变为 2,000 元；但借款需求仍只有 600 元，实际新增存款仍是 600 元，所需准备金 30 元，多余 70 元停在超额准备金。若银行同时面对 20% 的现金漏出，100 元初始准备金只能支持约 400 元新增存款，乘数从 10 降到 5。

反转条件是“银行资本或流动性先约束”：即使准备金率很低，资本不足、存贷比或融资市场紧张也会让贷款停在上限之下。边界在于，货币乘数是上限，不是预测；把准备金率变化直接当成货币供应变化，会忽略借款需求、漏出和银行风险约束。

以上数字均为教学假设，不是银行数据。

## 关联

- 先修：信用关系（FIN-002）、银行资产负债表（FIN-003）。
- 后续：货币的时间价值（FIN-009）。
- 工具：存量与流量（RES-002）区分存款余额与新增信贷；本主题连接市场站的现金与货币市场工具（MKT-002）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">存款贷款与信用创造：机制链</title>
    <desc id="fig-batch-chain-desc">存款贷款与信用创造 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">存款贷款与信用创造：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">银行发放贷款时在借款</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">人账户记入等额存款…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">银行发放贷款时在借</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">款人账户记入等额存</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">款，货币由此产生；</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">信用创造受准备金、</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资本、流动性与借款…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：信用创造（credi</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">t creation）指银行…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：信用创造（cre</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">dit creation）指</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">银行发放贷款时，在</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">借款人账户记入等额</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">存款，从而增加广义…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">R = 100 元、r =</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">10% 时上限为…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">R = 100 元、r =</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">10% 时上限为</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1,000 元。若合格</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">借款需求合计只有</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">600 元，实际新增存…</text>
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
  <figcaption>图 3：存款贷款与信用创造的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">存款贷款与信用创造：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">存款贷款与信用创造：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">借款需求与信用标准。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">银行把储户存款转借出去。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：存款贷款与信用创造的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">存款贷款与信用创造：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">存款贷款与信用创造：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">银行发放贷款时在借款人账</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">户记入等额存款，货币由此…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">借款需求与信用标准。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">银行把储户存款转借出去。</text>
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
  <figcaption>图 5：存款贷款与信用创造的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-004-broadmoney-growth-6-zh-t wbf-fin-004-broadmoney-growth-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-004-broadmoney-growth-6-zh-t">广义货币年增长率：五国（1978—2021）</title>
<desc id="wbf-fin-004-broadmoney-growth-6-zh-d">世界银行广义货币年增长率，1978—2021 年五国完整年度观测，共 44 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.5 50.8,212.3 59.7,213.4 68.5,213.8 77.3,214.0 86.2,213.7 95.0,213.1 103.9,213.0 112.7,213.2 121.5,213.5 130.4,213.7 139.2,213.8 148.0,213.3 156.9,213.4 165.7,213.2 174.6,212.4 183.4,213.2 192.2,213.3 201.1,213.5 209.9,213.7 218.7,214.0 227.6,214.0 236.4,214.1 245.3,214.0 254.1,214.1 262.9,213.8 271.8,214.0 280.6,213.9 289.4,213.6 298.3,213.9 307.1,213.8 316.0,213.3 324.8,213.8 333.6,213.8 342.5,214.0 351.3,214.0 360.1,214.2 369.0,214.0 377.8,214.1 386.7,214.3 395.5,214.3 404.3,214.3 413.2,214.2 422.0,214.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,213.7 50.8,213.8 59.7,213.9 68.5,213.8 77.3,213.9 86.2,213.9 95.0,213.8 103.9,213.9 112.7,213.8 121.5,213.9 130.4,213.8 139.2,213.9 148.0,214.0 156.9,213.8 165.7,213.9 174.6,213.9 183.4,213.7 192.2,214.2 201.1,213.8 209.9,213.8 218.7,213.8 227.6,213.9 236.4,214.0 245.3,214.0 254.1,213.9 262.9,214.1 271.8,213.9 280.6,213.9 289.4,213.6 298.3,213.6 307.1,213.7 316.0,213.8 324.8,213.8 333.6,213.9 342.5,214.2 351.3,214.0 360.1,214.2 369.0,214.2 377.8,214.4 386.7,214.2 395.5,214.2 404.3,214.2 413.2,214.1 422.0,214.1"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,212.5 50.8,211.2 59.7,211.7 68.5,210.4 77.3,210.6 86.2,208.1 95.0,201.7 103.9,199.2 112.7,200.8 121.5,204.4 130.4,83.1 139.2,122.9 148.0,183.8 156.9,190.5 165.7,130.4 174.6,56.7 183.4,161.6 192.2,212.6 201.1,213.2 209.9,213.9 218.7,214.1 227.6,213.8 236.4,213.7 245.3,212.8 254.1,214.4 262.9,213.8 271.8,214.0 280.6,213.8 289.4,213.9 298.3,213.6 307.1,213.8 316.0,213.9 324.8,214.0 333.6,213.9 342.5,214.0 351.3,214.2 360.1,214.1 369.0,214.1 377.8,214.1 386.7,214.5 395.5,214.3 404.3,214.3 413.2,213.9 422.0,214.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,213.6 50.8,212.9 59.7,212.3 68.5,213.4 77.3,214.0 86.2,213.1 95.0,213.6 103.9,213.3 112.7,213.7 121.5,213.6 130.4,213.5 139.2,212.8 148.0,212.5 156.9,213.8 165.7,213.7 174.6,213.7 183.4,213.7 192.2,213.4 201.1,213.4 209.9,213.5 218.7,211.7 227.6,214.1 236.4,213.9 245.3,214.1 254.1,214.5 262.9,214.3 271.8,214.2 280.6,213.9 289.4,214.0 298.3,213.8 307.1,214.0 316.0,214.1 324.8,213.9 333.6,213.9 342.5,214.0 351.3,214.1 360.1,214.1 369.0,214.3 377.8,214.2 386.7,214.3 395.5,214.4 404.3,214.4 413.2,214.1 422.0,214.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,213.0 50.8,213.0 59.7,212.8 68.5,212.3 77.3,212.1 86.2,211.6 95.0,211.4 103.9,212.7 112.7,211.3 121.5,207.9 130.4,215.3 139.2,210.1 148.0,210.6 156.9,212.3 165.7,213.5 174.6,213.9 183.4,213.7 192.2,213.1 201.1,213.4 209.9,211.9 218.7,213.8 227.6,213.8 236.4,214.9 245.3,213.8 254.1,214.4 262.9,214.2 271.8,214.1 280.6,214.2 289.4,214.4 298.3,214.2 307.1,214.3 316.0,214.1 324.8,214.1 333.6,214.2 342.5,214.2 351.3,214.3 360.1,214.1 369.0,214.1 377.8,214.1 386.7,214.1 395.5,214.5 404.3,214.5 413.2,214.0 422.0,214.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">3544 %/年</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-276.5 %/年</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1978</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2021</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">印度</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">巴西</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">印度尼西亚</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">墨西哥</text>
</svg>
  <figcaption>图 6：广义货币年增长率：五国（1978—2021）。单位：%/年；样本：1978—2021 年5国完整年度序列，共 44 个年度观测（中国、印度、巴西、印度尼西亚、墨西哥）；数据来源：World Bank Open Data（FM.LBL.BMNY.ZG），见来源[13]；可复算数据表：docs/data-verification/wb-fin-004-broadmoney-growth.csv。</figcaption>
</figure>

## 练习

1. **概念辨别。** 银行批准 50,000 元贷款并转入借款人账户。银行的资产与负债各如何变化？
2. **计算。** 准备金率 20%，银行体系新增准备金 80 元。货币乘数与存款上限各是多少？
3. **适用条件。** 某国准备金率为零，银行能否无限创造存款？说明理由。
4. 用 100 字说明《存款贷款与信用创造》里的核心指标，必须写出分母和单位。
5. 把“存款”与“银行贷款”各写成一个可观察变量，并指出二者的时间差。
6. 给“信用创造”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《存款贷款与信用创造》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《存款贷款与信用创造》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《存款贷款与信用创造》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《存款贷款与信用创造》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“存款”。
12. **来源复核（高阶）。** 在《存款贷款与信用创造》中，核心来源[1]《Principles of Economics 3e, 27.4 How Banks Create Money》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：信用关系（FIN-002）、银行资产负债表（FIN-003）。请结合《存款贷款与信用创造》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 贷款增加 50,000 元（资产），存款增加 50,000 元（负债），权益不变；货币总量同时增加。

**2.** 乘数 `1 ÷ 0.20 = 5`；上限 `80 × 5 = 400` 元，与 `80 ÷ 0.20 = 400` 一致。

**3.** 不能。零准备金只放宽一个约束；本文所列的其他约束——资本、流动性、结算资金、合格借款需求与信用标准——仍在限制扩张，贷款违约还会消耗权益（这些约束的表述属本文推演，见适用条件 2 与 5）。

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 27.4 How Banks Create Money》（https://openstax.org/books/principles-economics-3e/pages/27-4-how-banks-create-money，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：信用关系（FIN-002）、银行资产负债表（FIN-003）。结合本文的核心内容：信用创造（credit creation）指银行发放贷款时，在借款人账户记入等额存款，从而增加广义货币的过程。 作答时还应写出边界或反例：借款需求与信用标准。 欧洲央行银行贷款调查同时衡量对企业与家庭贷款的供给和需求[3]；没有合格借款人，准备金不会自动变成信贷。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-004-01"></div>

<div data-photo="PH-FIN-004-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 银行通过发放贷款创造货币；货币乘数等于 1 除以法定准备金率，存款扩张受准备金率限制。同页逐字给出三条限制与假设：现金漏损（"If people instead store their cash... banks cannot recirculate the money."）、银行可自主改变持有准备金的意愿（"Banks may decide to vary how much they hold in reserves."）以及乘数公式 "1/Reserve Requirement"。 2026-11-03 重取整页（200）：该节确有单家银行的分析，标题逐字为"Money Creation by a Single Bank Start with a hypothetical bank called Singleton Bank."；体系整体口径逐字为"If all banks loan out their excess reserves, the money supply will expand. In a multi-bank system, institutions determine the amount of money that the system can create by using the money multiplier."。承载结算约束主张的短语——clearing／settlement funds／must settle／capital adequacy／shrink assets——在全页超集（含 CSS 与导航）上均 0 命中，故单家银行的结算与收缩约束不属本来源。 |
| [2] Board of Governors of the Federal Reserve System | 美联储理事会对交易账户、非个人定期存款和欧洲货币负债设定准备金率；净交易账户自 2020-03-26 为零，非个人定期存款与欧洲货币负债自 1990-12-27 为零。 |
| [3] European Central Bank | 欧洲央行银行贷款调查提供企业和家庭贷款供给与需求的信息，并补充贷款条件的数据。 |
| [4] BIS | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Broad money (% of GDP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Mozambique (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Cameroun (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Moldova (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Employers (%), Female”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示五国存款与信用扩张速度的长期差异；广义货币增速高于名义 GDP 增速通常意味着货币化程度上升，但不直接等同于信贷流向实体。 |

## 来源

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “27.4 How Banks Create Money.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/27-4-how-banks-create-money>（访问日期：2026-10-30）
2. Board of Governors of the Federal Reserve System. “Reserve Requirements.” <https://www.federalreserve.gov/monetarypolicy/reservereq.htm>（访问日期：2026-10-30）
3. European Central Bank. “Bank Lending Survey.” <https://www.ecb.europa.eu/stats/ecb_surveys/bank_lending_survey/html/index.en.html>（访问日期：2026-10-30）
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Broad money (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FM.LBL.BMNY.GD.ZS>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, World Bank to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.16_MOZ.TOTA.AID.WB>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, World Bank to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.18_ETH.TOTA.AID.WB>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, World Bank to Cameroun (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_CMR.TOTA.AID.WB>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, World Bank to Moldova (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_MDA.TOTA.AID.WB>（访问日期：2026-12-19）
12. World Bank. *Employers (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.Employer.All>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator FM.LBL.BMNY.ZG: Broad money growth (annual %)*. World Bank. <https://data.worldbank.org/indicator/FM.LBL.BMNY.ZG>（访问日期：2026-12-21）
