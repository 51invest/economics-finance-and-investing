---
lang: zh-CN
title: 准备金与流动性
slug: reserves-and-liquidity
summary: 准备金是银行存放在中央银行的余额，流动性是银行按时偿付而不遭受不可接受损失的能力；准备金只是流动性的一层，法定准备金率也不能代替流动性监管。
---

## 定义

准备金（reserves）通常指银行在中央银行的存款余额，用于同业支付和满足准备金要求。合规口径上，美联储的 Regulation D 规定准备金要求先以库存现金（vault cash）满足，不足部分再以在联邦储备银行的账户余额满足[1]；本文后文的“准备金”指这类余额，库存现金是否计入取决于所引规则。流动性（liquidity）是银行在不遭受不可接受损失时，按时偿付债务和应对提款的能力。

## 直觉

一家银行持有 12 亿元人民币准备金，面对 30 亿元人民币存款流出，仍可能周转不灵（本文金额单位为亿元人民币）。准备金是第一层缓冲，但证券变现要打折，贷款难卖，同业融资可能不续作。流动性看可用资金与到期流出的匹配。

## 正式表达

表 1：简化银行资产负债表（单位：亿元人民币，教学假设）

| 资产 | 金额 | 负债与权益 | 金额 |
| --- | ---: | --- | ---: |
| 准备金 | 12 | 存款 | 90 |
| 证券 | 30 | 同业融资 | 10 |
| 贷款 | 66 | **负债合计** | **100** |
|  |  | **权益** | **8** |
| **资产合计** | **108** | **负债与权益合计** | **108** |

巴塞尔框架用两个比率刻画流动性：

<div class="formula" role="math" aria-label="流动性覆盖率等于高质量流动资产HQLA除以三十天净现金流出">流动性覆盖率 = 高质量流动资产（HQLA）÷ 30 天净现金流出 ≥ 100%</div>

<div class="formula" role="math" aria-label="净稳定资金比率等于可用稳定资金除以所需稳定资金">净稳定资金比率 = 可用稳定资金 ÷ 所需稳定资金 ≥ 100%</div>

前者要求持有足够无负担的高质量流动资产，覆盖 30 天压力情景下的净现金流出[2]；后者要求在一年期限内，相对资产和表外活动维持稳定的资金来源[3]。适用范围与细则由各辖区规则决定。

## 适用条件与边界

1. **个体与体系不同。** 银行间用准备金付款只转移余额，不改变总量；总量作为中央银行的负债，会随央行自身的资产负债操作与公众通货持有等因素变化。本文不声称这份因素清单已穷尽——央行与银行体系以外部门的往来项目（如政府在央行的存款存取）同样会改变总量，该补充属本文表述，未由上述来源逐句支撑。
2. **准备金要求不是流动性要求。** 美联储的准备金率现行为零，但三类负债归零的时点不同：净交易账户自 2020 年 3 月 26 日，非个人定期存款与欧洲货币负债自 1990 年 12 月 27 日[1]；零比率不等于没有流动性需求。
3. **LCR 是压力指标。** 资产折扣、流出率和融资假设由规则设定，不是预测；跨区比较先看口径。
4. **央行流动性不等于清偿力。** 央行按合格抵押品放款，折扣、额度与污名效应限制使用；资不抵债需资本。
5. **外币流动性单独约束。** 外币负债需外币资产或互换额度，本币流动性不能覆盖错配。

## 例子与计算

沿用表 1（教学假设）。30 天内存款流出 30 亿元，同业融资 10 亿元不续作，净现金流出合计 `30 + 10 = 40` 亿元。准备金 12 亿元可全额动用，证券按 40% 折扣变现 `30 × (1 - 40%) = 18` 亿元，可用的高质量资产合计 `12 + 18 = 30` 亿元。LCR `30 ÷ 40 = 75%`，缺口 `40 - 30 = 10` 亿元。银行需补 10 亿元高质量资产，或把流出压到 30 亿元，才能满足 100%；卖贷款可能折价并侵蚀权益。

## 图表

表 2：30 天压力情景的资金来源与使用（单位：亿元人民币，教学假设）

| 资金使用 | 金额 | 资金来源 | 金额 |
| --- | ---: | --- | ---: |
| 存款流出 | 30 | 准备金 | 12 |
| 同业融资不续作 | 10 | 证券变现（折扣 40%） | 18 |
|  |  | **缺口** | **10** |
| **合计** | **40** | **合计** | **40** |

表 2 把存量转成流量：准备金 12 亿元，证券变现 18 亿元，剩余 10 亿元需新增融资、卖资产或央行工具。数字为假设。

<figure>
  <svg role="img" aria-labelledby="fig-liq-title fig-liq-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-liq-title">资金使用与可用资金来源的堆叠对比</title>
    <desc id="fig-liq-desc">两根零基线堆叠柱，比例每金额单位三像素。左柱为资金使用：存款流出三十（高九十像素）加同业融资不续作十（高三十像素），合计四十。右柱为可用资金来源：准备金十二（高三十六像素）加证券变现十八（高五十四像素）加缺口十（金色，高三十像素），合计同样四十。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="110" y="90" width="70" height="90" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="110" y="60" width="70" height="30" fill="var(--accent)" opacity="0.5"></rect>
    <rect x="250" y="144" width="70" height="36" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="250" y="90" width="70" height="54" fill="var(--accent)" opacity="0.5"></rect>
    <rect x="250" y="60" width="70" height="30" fill="var(--gold)"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">金额（与表内同一口径，零基线，每 1 单位 = 3 像素）</text>
      <text x="116" y="82">同业不续 10</text>
      <text x="116" y="136">存款流出 30</text>
      <text x="330" y="82">缺口 10</text>
      <text x="330" y="122">证券变现 18</text>
      <text x="330" y="166">准备金 12</text>
      <text x="104" y="200">资金使用合计 40</text>
      <text x="244" y="200">资金来源 30 ＋ 缺口 10</text>
    </g>
  </svg>
  <figcaption>图 1：压力场景的资金使用（存款流出 30 ＋ 同业不续作 10 = 40）与可用来源（准备金 12 ＋ 折价后证券变现 18 = 30）之间的缺口为 10，两柱等高是因为右侧把缺口计入合计。每单位 3 像素、零基线，段高与表内金额严格成比例；金额为教学假设。</figcaption>
</figure>

## 常见误解

- **准备金多就没有流动性风险。** 准备金只覆盖部分流出，融资中断和折价会耗尽缓冲。
- **准备金率为零就不需要准备金。** 支付清算仍需余额，流动性监管仍在。
- **流动性等于资本。** 资本吸收损失，流动性解决支付时点，不能互相替代。
- **央行能提供无限流动性。** 放款需合格抵押品，且不解决资不抵债。

### 决策单：准备金、流动性、流动性覆盖率 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《准备金与流动性》时先问：现金流发生在哪一天，谁承担哪一段风险，“准备金”和“流动性”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写准备金：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？“准备金多就没有流动性风险”往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写流动性与流动性覆盖率的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-006｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-006｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-006｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-006｜如果只能保留一行，就保留流动性覆盖率的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-006｜这张单子不是一次性作业。每读到一个新数字，就回到“准备金”或“流动性覆盖率”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-006｜存档时把《准备金与流动性》的“准备金”与“流动性覆盖率”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-006｜来源怎么用：完整出处见文末来源。这条来自Board of Governors of the Federal Reserve System，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 边界算例：同样的准备金，不同的流动性缺口

30 天内存款流出 30 亿元、同业融资 10 亿元不续作，净流出 40 亿元。准备金 12 亿元，证券 30 亿元按 40% 折扣变现为 18 亿元，高质量流动性资产合计 30 亿元，LCR 为 75%，缺口 10 亿元。若证券折扣升到 60%，可变现 12 亿元，高质量流动性资产 24 亿元，LCR 为 60%，缺口 16 亿元；若流出压到 25 亿元，LCR 为 120%，同一资产组合就达标。

反转条件是“流出期限拉长”：如果 30 亿元存款是 90 天后到期，30 天窗口的净流出只有 10 亿元，LCR 会显著改善。边界在于，准备金是存量，流动性是压力期内的现金流匹配；用法定准备金率判断流动性安全，会漏掉折扣、期限和融资集中度。

以上数字均为教学假设，不是银行报表。

## 关联


- 先修：银行资产负债表（FIN-003）、中央银行资产负债表（FIN-005）。
- 后续：支付清算与结算（FIN-007）。
- 相关：存款贷款与信用创造（FIN-004）、现金与货币市场工具（MKT-002）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">准备金与流动性：机制链</title>
    <desc id="fig-batch-chain-desc">准备金与流动性 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">准备金与流动性：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">准备金是银行存放在中</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">央银行的余额，流动性…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">准备金是银行存放在</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">中央银行的余额，流</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">动性是银行按时偿付</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">而不遭受不可接受损</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">失的能力；准备金只…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：准备金（reserv</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">es）通常指银行在中央…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：准备金（reser</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ves）通常指银行在</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">中央银行的存款余额</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，用于同业支付和满</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">足准备金要求。合规…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">沿用表 1（教学假设）</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">。30 天内存款流出…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">沿用表 1（教学假设</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">）。30 天内存款流</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">出 30 亿元，同业融</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资 10 亿元不续作，</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">净现金流出合计…</text>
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
  <figcaption>图 2：准备金与流动性的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">准备金与流动性：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">准备金与流动性：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个体与体系不同。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">准备金多就没有流动性风险。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：准备金与流动性的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">准备金与流动性：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">准备金与流动性：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">准备金是银行存放在中央银</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行的余额，流动性是银行按…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个体与体系不同。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">准备金多就没有流动性风险。</text>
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
  <figcaption>图 4：准备金与流动性的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别。** 下列哪项是流动性要求而非资本要求？A. 核心一级资本充足率；B. 流动性覆盖率；C. 杠杆率；D. 大额风险暴露限额。
2. **计算。** 高质量流动资产 48 亿元，30 天净流出 60 亿元。LCR 多少？达到 100% 还需补充多少？
3. **适用条件。** 某银行准备金率为零且持有大量准备金，是否就不会有流动性危机？
4. 用 100 字说明《准备金与流动性》里的核心指标，必须写出分母和单位。
5. 把“准备金”与“流动性”各写成一个可观察变量，并指出二者的时间差。
6. 给“流动性覆盖率”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《准备金与流动性》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《准备金与流动性》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《准备金与流动性》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“准备金”。
11. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“准备金”相关来源是否真的支持原句，一项查反事实是否可证伪。
12. **来源复核（高阶）。** 在《准备金与流动性》中，核心来源[1]《Reserve Requirements》（Board of Governors of the Federal Reser…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：银行资产负债表（FIN-003）、中央银行资产负债表（FIN-005）。请结合《准备金与流动性》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** B。其余三项为资本或敞口约束。

**2.** `48 ÷ 60 = 80%`，缺口 `60 - 48 = 12` 亿元；补 12 亿元高质量资产可达 100%。

**3.** 不是。准备金率只影响法定要求；集中提款、融资中断和折价都可能引发危机。

**12.** 参考答案：来源[1]为 Board of Governors of the Federal Reserve System 的《Reserve Requirements》（https://www.federalreserve.gov/monetarypolicy/reservereq.htm，访问日期 2026-11-04），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：银行资产负债表（FIN-003）、中央银行资产负债表（FIN-005）。结合本文的核心内容：准备金（reserves）通常指银行在中央银行的存款余额，用于同业支付和满足准备金要求。 作答时还应写出边界或反例：个体与体系不同。 银行间用准备金付款只转移余额，不改变总量；总量作为中央银行的负债，会随央行自身的资产负债操作与公众通货持有等因素变化。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-006-01"></div>

<div data-photo="PH-FIN-006-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | 美联储对交易账户、非个人定期存款和欧洲货币负债设定准备金要求；净交易账户自 2020-03-26 为零，非个人定期存款与欧洲货币负债自 1990-12-27 为零。逐字登记：库存现金与美联储余额可满足要求；三类负债为交易账户、非个人定期存款和欧洲货币负债；表格三行分别为 0/2020-03-26、0/1990-12-27、0/1990-12-27。 |
| [2] Bank for International Settlements | 流动性覆盖率要求银行持有足够无负担高质量流动资产，以覆盖 30 天压力情景下的净现金流出，提升短期流动性韧性。 |
| [3] Bank for International Settlements | 净稳定资金比率要求银行相对于资产与表外活动维持稳定的资金来源，覆盖一年期限。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Broad money to total reserves ratio”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Coverage: Mobile Phone”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Coverage: Electricity”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Coverage: Finished Primary School”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Coverage: Internet”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Coverage of social safety net programs in richest quintile (% of population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Board of Governors of the Federal Reserve System. “Reserve Requirements.” 许可：Public domain。 <https://www.federalreserve.gov/monetarypolicy/reservereq.htm>（访问日期：2026-10-30）
2. Basel Committee on Banking Supervision. “Basel III: The Liquidity Coverage Ratio and liquidity risk monitoring tools.” Bank for International Settlements, 2013. 许可：BIS terms (attribution, non-commercial)。 <https://www.bis.org/publ/bcbs238.htm>（访问日期：2026-10-30）
3. Basel Committee on Banking Supervision. “Basel III: the net stable funding ratio.” Bank for International Settlements, 2014. 许可：BIS terms (attribution, non-commercial)。 <https://www.bis.org/bcbs/publ/d295.htm>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.sec.gov/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Broad money to total reserves ratio — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FM.LBL.BMNY.IR.ZS>（访问日期：2026-12-19）
8. World Bank. *Coverage: Mobile Phone — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Cel>（访问日期：2026-12-19）
9. World Bank. *Coverage: Electricity — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Ele>（访问日期：2026-12-19）
10. World Bank. *Coverage: Finished Primary School — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.FPS>（访问日期：2026-12-19）
11. World Bank. *Coverage: Internet — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Int>（访问日期：2026-12-19）
12. World Bank. *Coverage of social safety net programs in richest quintile (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/per_sa_allsa.cov_q5_tot>（访问日期：2026-12-19）
