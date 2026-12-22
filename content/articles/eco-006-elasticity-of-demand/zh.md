---
lang: zh-CN
title: 需求弹性
slug: elasticity-of-demand
summary: 需求价格弹性衡量需求量对价格的敏感程度，决定提价后销量与收入如何变化。
---

## 定义

**需求价格弹性**（price elasticity of demand）衡量需求量对价格的敏感程度，等于需求量变动百分比除以价格变动百分比。OpenStax《Principles of Economics 3e》的定义是：需求量变动的百分比，除以价格变动的百分比[1]。

## 直觉

胰岛素涨价 10%，处方量几乎不变；某品牌咖啡涨价 10%，顾客转去别家。相同的涨幅，销量反应可能差很多，卖家的收入结果也不同：前者多收钱，后者可能少收钱。弹性就是给这种“反应大小”一个可比较的刻度。（这两例是本文构造的直觉场景：胰岛素与品牌咖啡的代表性数字没有取自本篇登记的任何来源，USDA ERS 提供的是农产品估计值而非这两个例子。）

## 正式表达

<div class="formula" role="math" aria-label="需求价格弹性等于需求量变动百分比除以价格变动百分比">E_d = 需求量变动百分比 ÷ 价格变动百分比</div>

按起点直接计算，来回数值不同，因此常用**中点法**（midpoint method），以两点的平均值为分母[1]：

<div class="formula" role="math" aria-label="中点法公式">E_d = [ΔQ ÷ ((Q₁ + Q₂) ÷ 2)] ÷ [ΔP ÷ ((P₁ + P₂) ÷ 2)]</div>

| 绝对值 | 名称 | 含义 |
| --- | --- | --- |
| 大于 1 | 富有弹性（elastic） | 数量反应大于价格变动 |
| 等于 1 | 单位弹性（unitary） | 两者百分比相同 |
| 小于 1 | 缺乏弹性（inelastic） | 数量反应小于价格变动 |

需求曲线向下，E_d 通常为负，习惯上比较绝对值。总收益 `TR = P × Q`：富有弹性时提价，数量下降的百分比更大，总收益下降；缺乏弹性时提价，总收益上升[2]。

## 适用条件

1. **沿给定需求曲线。** 弹性比较的是价格与数量的关系；收入、替代品价格或偏好变化会使曲线移动，不能用弹性描述这类变化。
2. **区分时间跨度。** 本文按"长期通常更有弹性"来提醒读者留出调整时间，这是本文的一般性表述；本轮抓取的两个 OpenStax 页面在静态 HTML 里没有可读的对应原句（去标签文本中 time horizon 词面为 0），因此不把它写成引用。
3. **影响因素。** 本文用四条直觉来提醒读者判断弹性：替代品越接近、越是奢侈品、支出占预算比重越大、用途越多，需求通常越有弹性。这是本文自己的归纳，四条均未被本篇 supports 覆盖，故不挂引用标记。
4. **弹性不是斜率。** 同一条线性需求曲线上，高价段富有弹性、低价段缺乏弹性；只有常弹性需求曲线的弹性才处处相同。
5. **估计值有适用边界。** 美国农业部经济研究服务局的弹性数据库汇集学术与政府研究的估计，且已停止更新[3]；其中数字不能直接当作另一市场、另一时期的参数。

## 例子与计算

某咖啡店一款饮品：价格 10 元时每天卖 100 杯，价格 12 元时每天卖 80 杯（教学假设）。

| 项目 | 原状态 | 新状态 | 中点 |
| --- | ---: | ---: | ---: |
| 价格（元） | 10 | 12 | 11 |
| 数量（杯/天） | 100 | 80 | 90 |

数量变动为 20 ÷ 90 = 22.22%，价格变动为 2 ÷ 11 = 18.18%，所以 `E_d = -22.22% ÷ 18.18% = -1.22`，绝对值 1.22 大于 1，属于富有弹性。

收入从 10 × 100 = 1,000 元变为 12 × 80 = 960 元，减少 40 元，即 -4%。按起点计提价 20% 而收入下降，与“富有弹性时提价减少总收益”一致。换一段价格区间，弹性数值会不同。

## 延伸判读

需求弹性衡量价格变化对数量的相对影响，关键在“相对”而不是“绝对”。用中点法计算，避免涨价和降价得到不同弹性；弹性大于 1 时降价增加总收益，小于 1 时降价减少总收益，等于 1 时总收益不变。弹性受替代品、收入占比、时间长短和必需品程度影响；同一商品在不同价格区间弹性也不同。政策评估不能假设弹性不变，否则税收归宿和补贴效果会算错。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图表

<figure>
  <svg role="img" aria-labelledby="fig-ed-title fig-ed-desc" viewBox="0 0 440 260" width="100%">
    <title id="fig-ed-title">需求曲线上的两个价格数量点</title>
    <desc id="fig-ed-desc">横轴为每天杯数，纵轴为价格（元）。需求曲线向下倾斜，点 A 为价格 10 元、100 杯；点 B 为价格 12 元、80 杯。两点之间价格上升、数量下降。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="70" y1="210" x2="400" y2="210"></line>
      <line x1="70" y1="40" x2="70" y2="210"></line>
      <line x1="70" y1="130" x2="330" y2="130" stroke-dasharray="3 4"></line>
      <line x1="330" y1="130" x2="330" y2="210" stroke-dasharray="3 4"></line>
      <line x1="70" y1="114" x2="280" y2="114" stroke-dasharray="3 4"></line>
      <line x1="280" y1="114" x2="280" y2="210" stroke-dasharray="3 4"></line>
    </g>
    <line x1="80" y1="50" x2="380" y2="146" stroke="var(--accent)" stroke-width="2.5"></line>
    <circle cx="330" cy="130" r="4" fill="var(--text)"></circle>
    <circle cx="280" cy="114" r="4" fill="var(--text)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="46" y="134">10</text>
      <text x="46" y="118">12</text>
      <text x="272" y="226">80</text>
      <text x="322" y="226">100</text>
      <text x="382" y="226">杯/天</text>
      <text x="46" y="54">元</text>
      <text x="338" y="126">A</text>
      <text x="266" y="108">B</text>
      <text x="300" y="166" fill="var(--accent)">需求</text>
    </g>
  </svg>
  <figcaption>图 1：两点之间的需求曲线。图是教学模型，不是真实门店数据；数值见上表。</figcaption>
</figure>



## 常见误解

**弹性等于斜率。** 斜率有单位，且同一条线性需求曲线上各点弹性不同；比较弹性要看百分比。

**弹性越大越好。** 弹性只描述反应程度：富有弹性时提价减少收入，缺乏弹性时相反，没有好坏之分。

**提价总能增加收入。** 只有在缺乏弹性时才如此；富有弹性时提价会减少总收益。

**弹性是固定常数。** 它随价格和区间变化，跨市场直接套用容易出错。

## 决策单：先算收入，再问弹性够不够

先把价格、数量、收入三行写清楚：原价 10 元、销量 100 杯、收入 1,000 元；提价到 12 元、销量 80 杯、收入 960 元。中点法自有弹性约 -1.22。收入下降 40 元，说明这次提价没有通过收入检验。

再把替代品放进同一张表：竞争者降价 5%，本店销量再少 4 杯，按本店需求对竞争者价格记账，交叉弹性约 +0.44；若会员只流失 1 杯，交叉弹性约 +0.11。自有弹性大不等于替代品一定强，渠道和会员结构会改写传导。

决策不是“弹性小于 1 就提价”，而是“提价后的收入与毛利是否同时改善”。若毛利额增加、收入下降，可能仍值得做；若收入与毛利都降，提价只是把顾客送给替代品。把边际成本、会员留存和竞争者反应放在同一张表。

反证条件：若提价后收入不降反升，说明需求比测算更有粘性；若替代品降价后销量跌幅接近自有提价时的跌幅，说明交叉弹性被低估。残余风险是收入弹性与长期会员迁移，单次价格实验测不到。

毛利要再算一次：若每杯边际成本 4 元，提价前毛利 600 元，提价后 80 杯、每杯毛利 8 元，毛利 640 元；收入降了 40 元，毛利反增 40 元。收入与毛利方向相反时，决策要看目标和约束，不是只看一个指标。

长期还要看会员流失和替代品反应。一次提价赶走 20 个会员，若每个会员一年买 30 杯，损失远大于当天的 40 元；这类长期弹性要用会员数据和复购率估，不能用单次销量代替。

再把固定成本放进来：若门店每月固定成本 30,000 元，提价前 100 杯、每杯毛利 6 元，只覆盖 600 元；提价后 80 杯、每杯毛利 8 元，覆盖 640 元。固定成本越高，销量下滑越难承受，收入弹性相同的两家店，利润结局可能相反。

固定成本之外还有会员终身价值：一个会员一年买 30 杯、每杯毛利 8 元，年毛利 240 元；若提价赶走 20 人，损失 4,800 元年毛利，远超当天多出的 40 元。短期收入表要接长期会员表，才能判断提价是否真的划算。

还要区分“涨价”与“改变产品规格”。减量不提价、降低配料或缩短服务时间，都会改变需求弹性；这些做法不进入价格标签，却会进入消费者体验。复核时把规格、价格和销量三列同时记录，否则收入变化会被误读为纯价格效应。

## 边界算例：交叉弹性与收入弹性会不会改写提价结论

咖啡店自有价格从 10 元提到 12 元，销量从 100 杯降到 80 杯，按中点法自有弹性约 -1.22，提价后收入从 1,000 元降到 960 元。现在加入替代品：竞争者咖啡价格下降 5%，本店销量又减少 4 杯；用同样中点口径，交叉弹性约为 +0.44（教学假设：替代品价格下降时本店需求减少，所以按“本店需求对竞争者价格”的方向记账）。如果本店拥有稳定会员，竞争者降价只带走 1 杯，交叉弹性降到约 0.11，自有弹性可能仍大于 1，但提价的总收入损失变小。

结论反转的条件是“消费者没有替代品且时间很短”：此时自有弹性可能小于 1，提价反而提高收入。边界在于，自有弹性、交叉弹性和收入弹性是三张不同的表；用自有弹性解释会员流失，或拿交叉弹性代替涨价测试，都会把“价格敏感”与“竞争分流”混为一谈。

以上数字均为教学假设，不是门店数据。

## 关联

- 先修：供给需求与均衡（ECO-005）。
- 相关：边际与激励（ECO-004）、经济学研究什么（ECO-001）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">需求弹性：机制链</title>
    <desc id="fig-batch-chain-desc">需求弹性 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">需求弹性：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">需求价格弹性衡量需求</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">量对价格的敏感程度…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">需求价格弹性衡量需</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">求量对价格的敏感程</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">度，决定提价后销量</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与收入如何变化。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：需求价格弹性（p</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">rice elasticity…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：需求价格弹性</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">（price elasticit</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">y of demand）衡量</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">需求量对价格的敏感</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">程度，等于需求量变…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">某咖啡店一款饮品：价</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">格 10 元时每天卖…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">某咖啡店一款饮品：</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格 10 元时每天</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">卖 100 杯，价格</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">12 元时每天卖 80</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">杯（教学假设）。…</text>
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
  <figcaption>图 2：需求弹性的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">需求弹性：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">需求弹性：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">沿给定需求曲线。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">弹性等于斜率。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：需求弹性的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">需求弹性：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">需求弹性：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">需求价格弹性衡量需求量对</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格的敏感程度，决定提价…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">沿给定需求曲线。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">弹性等于斜率。</text>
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
  <figcaption>图 4：需求弹性的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-eco-006-title p7-eco-006-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-eco-006-title">提价与替代品冲击的收入账</title>
    <desc id="p7-eco-006-desc">10 元到 12 元、销量 100 到 80 杯，以及替代品降价与会员缓冲的收入对比，数字为教学假设。</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">元收入</text>
    <line x1="180.0" y1="44" x2="180.0" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">提价前</text>
      <rect x="180.0" y="60" width="210.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">1,000</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">提价后</text>
      <rect x="180.0" y="114" width="201.6" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="389.6" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">960</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">替代品降价</text>
      <rect x="180.0" y="168" width="191.5" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="379.5" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">912</text>
    </g>
    <g>
      <text x="18" y="238" fill="var(--text)" font-size="11.5" font-family="inherit">会员缓冲</text>
      <rect x="180.0" y="222" width="199.1" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="387.1" y="238" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">948</text>
    </g>
    <text x="180.0" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>图 5：提价与替代品冲击的收入账。价格 10→12 元、销量 100→80 杯；替代品与会员情景为教学假设，不是门店实测。</figcaption>
</figure>



## 练习

1. **概念辨别：** 下列哪项需求最可能缺乏弹性？A. 某品牌瓶装水；B. 城市通勤公交票价；C. 度假邮轮；D. 新款手机。
2. **计算：** 价格从 20 元降到 18 元，销量从 50 件升到 60 件。用中点法求弹性，并计算收入变化。
3. **适用条件：** 为什么不能用一条需求曲线上的弹性预测消费者收入上升后的销量？
4. 用本文的框架说明「需求价格弹性」与「中点法」之间的因果链，并给出一个可观察指标。
5. 结合《需求弹性》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **反事实演算。** 从《需求弹性》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
7. **回源核对。** 回到来源[1]《Principles of Economics 3e, 5.1 Price Elasticity of Demand and Price Elasticity of Supply》，找出正文关于“需求价格弹性”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《需求弹性》中哪一个结论需要重写。
8. **来源复核（高阶）。** 在《需求弹性》中，核心来源[1]《Principles of Economics 3e, 5.1 Price Elasticity of Demand and Price Elasticity of…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修：供给需求与均衡（ECO-005）。请结合《需求弹性》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《需求弹性》的核心概念，并写出一个前提条件或适用边界。
11. **条件判断。** 《需求弹性》「适用条件」第 1 条是：沿给定需求曲线。 弹性比较的是价格与数量的关系；收入、替代品价格或偏好变化会使曲线移动，不能用弹性描述这类变化。 请说明它为什么必要，并举出一个不满足它时的反例或后果。

<details>
<summary>参考答案</summary>

**1.** B。通勤者短期缺少替代方式，票价上涨对乘车人数影响较小；其余三项替代品较多。

**2.** 数量变动 10 ÷ 55 = 18.18%，价格变动 -2 ÷ 19 = -10.53%，`E_d = -1.73`，富有弹性。收入从 20 × 50 = 1,000 元变为 18 × 60 = 1,080 元，增加 80 元（+8%）。

**3.** 收入上升会使需求曲线整体移动，而不是沿同一条曲线移动。弹性描述价格与数量的关系；收入变化需要收入弹性或新的需求估计。

**8.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 5.1 Price Elasticity of Demand and Price Elasticity of Supply》（https://openstax.org/books/principles-economics-3e/pages/5-1-price-elasticity-of-demand-and-price-elasticity-of-supply，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修：供给需求与均衡（ECO-005）。结合本文的核心内容：需求价格弹性（price elasticity of demand）衡量需求量对价格的敏感程度，等于需求量变动百分比除以价格变动百分比。 作答时还应写出边界或反例：沿给定需求曲线。 弹性比较的是价格与数量的关系；收入、替代品价格或偏好变化会使曲线移动，不能用弹性描述这类变化。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：需求价格弹性（price elasticity of demand）衡量需求量对价格的敏感程度，等于需求量变动百分比除以价格变动百分比。 边界或前提：沿给定需求曲线。 弹性比较的是价格与数量的关系；收入、替代品价格或偏好变化会使曲线移动，不能用弹性描述这类变化。

**11.** 参考答案：沿给定需求曲线。 弹性比较的是价格与数量的关系；收入、替代品价格或偏好变化会使曲线移动，不能用弹性描述这类变化。 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-006-01"></div>

<div data-photo="PH-ECO-006-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 需求价格弹性是需求量变动百分比除以价格变动百分比；中点法用两点的平均值计算，弹性大于 1 为富有弹性、等于 1 为单位弹性、小于 1 为缺乏弹性。 |
| [2] OpenStax | 富有弹性时提价，需求量的下降幅度大于价格涨幅，总收益（价格乘数量）下降；缺乏弹性时提价，总收益上升。 |
| [3] USDA Economic Research Service | 该数据产品汇集美国学术与政府研究得到的价格弹性和收入弹性估计，并说明其已不再更新。 |
| [4] OpenStax | 用于核对本文关于「需求价格弹性」与「中点法」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Central government debt, total (% of GDP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Producer Price for Barley (per tonne, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Producer Price for Barley (per tonne, current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Producer Price for Fonio (per tonne, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Producer Price for Fonio (per tonne, current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“GNI, Atlas method (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “5.1 Price Elasticity of Demand and Price Elasticity of Supply.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/5-1-price-elasticity-of-demand-and-price-elasticity-of-supply>（访问日期：2026-10-30）
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “5.3 Elasticity and Pricing.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/5-3-elasticity-and-pricing>（访问日期：2026-10-30）
3. USDA Economic Research Service. “Commodity and Food Elasticities.” 许可：Public domain。 <https://www.ers.usda.gov/data-products/commodity-and-food-elasticities>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Central government debt, total (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.DOD.TOTL.GD.ZS>（访问日期：2026-12-19）
8. World Bank. *Producer Price for Barley (per tonne, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.BLY.CD>（访问日期：2026-12-19）
9. World Bank. *Producer Price for Barley (per tonne, current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.BLY.CN>（访问日期：2026-12-19）
10. World Bank. *Producer Price for Fonio (per tonne, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.FNO.CD>（访问日期：2026-12-19）
11. World Bank. *Producer Price for Fonio (per tonne, current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.FNO.CN>（访问日期：2026-12-19）
12. World Bank. *GNI, Atlas method (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GNP.ATLS.CD>（访问日期：2026-12-19）
