---
lang: zh-CN
title: 效用与预算约束
slug: utility-and-budget-constraint
summary: 效用衡量消费者从商品组合中获得的满足，预算约束划定可负担范围；最后一元的边际效用相等时，组合达到最优。
---

## 定义

**效用**（utility）是消费者从商品组合中获得的满足程度；**预算约束**（budget constraint）是在给定收入和价格下，消费者支出不超过收入的条件，预算线则是恰好花光收入的组合。两者结合决定最优消费组合。OpenStax《Principles of Economics 3e》把预算约束表述为可负担的两种商品组合[2]，并以每一元的边际效用相等刻画效用最大化的选择[1]。

## 直觉

假设每月可用于两种商品的收入为 120 元，餐每份 10 元，书每本 20 元。多买一本书就要少买两顿饭[2]。书的价格是餐的两倍，所以即使最后一本书的边际效用高于最后一餐，也不能直接说书更值得买；应比较每花一元的边际效用。把支出从餐转向书，直到两种商品最后一元的边际效用相同；此时任何小幅交换都会降低总效用。

## 正式表达

预算约束为 `10X + 20Y ≤ 120`；恰好花完收入时取等号，即预算线
`10X + 20Y = 120`，
其中 X 为餐数，Y 为书数。横轴截距为 12，纵轴截距为 6，斜率为 `-10/20 = -0.5`，即多买 1 本书须放弃 2 份餐。

为便于计算，假设效用函数 `U = √(X·Y)`（教学假设，单位为“效用单位”）。边际效用为
`MU_X = ΔU/ΔX = 0.5·√(Y/X)`，
`MU_Y = ΔU/ΔY = 0.5·√(X/Y)`。
最优条件为 `MU_X / P_X = MU_Y / P_Y`，等价于 `MU_X / MU_Y = P_X / P_Y`。在 X=6、Y=3 处，`MU_X ≈ 0.354`，`MU_Y ≈ 0.707`，每元边际效用均为 `0.0354`；支出为 60+60=120 元，`U = √18 ≈ 4.24`。

## 适用条件

1. **收入和价格给定。** 讨论期内不借入、不储蓄，预算是一次性支出上限。
2. **商品可细分。** 等边际条件适用于可以小幅调整的内点解；整本购买、最低消费量等离散情形应直接比较可行组合的总效用。
3. **偏好稳定且可排序。** 效用只要求个人内部排序，不要求人际可比；效用单位的绝对大小没有意义。
4. **没有不确定性和策略互动。** 价格、质量已知，消费不受他人行为影响。
5. **角点解需单独判断。** 只消费一种商品时，条件变为不等式，不能把等边际条件机械套用。

边界说明：“效用是序数的”是本文采用的教科书建模约定；OpenStax 6.1 明确说明不同人的 utils 不可比较、同一人的 utils 是主观度量，但没有使用“序数效用”一词。本文把整句作为方法学表述，不当作来源原句。

## 例子与计算

沿用 120 元预算、餐 10 元、书 20 元与 `U = √(X·Y)`：

| 组合 | 餐 X | 书 Y | 支出 | 效用 |
| --- | ---: | ---: | ---: | ---: |
| A | 12 | 0 | 120 | 0 |
| B | 8 | 2 | 120 | 4.00 |
| C | 6 | 3 | 120 | 4.24 |
| D | 4 | 4 | 120 | 4.00 |
| E | 0 | 6 | 120 | 0 |

C 的效用最高。把 B 调整为 C：少 2 份餐、多 1 本书，支出仍为 120 元，效用从 4.00 升到 4.24。C 处两种商品最后一元的边际效用相等，继续交换只会降低效用。以上价格、收入和效用函数均为教学假设，不是对真实家庭的估计。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-budget-title fig-budget-desc" viewBox="0 0 420 260" width="100%">
    <title id="fig-budget-title">预算线与最优消费组合</title>
    <desc id="fig-budget-desc">横轴为餐数，纵轴为书数。预算线从 12 份餐、0 本书连到 0 份餐、6 本书；最优组合 C 为 6 份餐、3 本书。直线上的点都可负担。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="60" y1="210" x2="380" y2="210"></line>
      <line x1="60" y1="210" x2="60" y2="45"></line>
    </g>
    <line x1="360" y1="210" x2="60" y2="60" stroke="var(--accent)" stroke-width="2.5"></line>
    <circle cx="210" cy="135" r="4.5" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="352" y="226">12</text>
      <text x="44" y="64">6</text>
      <text x="40" y="226">0</text>
      <text x="300" y="245">餐数 X</text>
      <text x="18" y="38">书数 Y</text>
      <text x="245" y="192" fill="var(--accent)">10X + 20Y = 120</text>
      <text x="218" y="128" fill="var(--gold)">C（6，3）</text>
    </g>
  </svg>
  <figcaption>图 1：预算线 10X+20Y=120 与最优组合 C（6 份餐、3 本书）。直线上的组合都可负担；C 是表中效用最高的组合。图为教学模型，不是真实消费数据。</figcaption>
</figure>

## 常见误解

**效用等于有用或道德价值。** 效用只表示消费者自己的偏好排序；一件“有用”的东西可能并不被偏好。

**预算约束要求花光收入。** 约束是“不超过”；储蓄也是收入的一种用途。

**边际效用递减意味着总效用下降。** 只要边际效用仍为正，总效用继续上升，只是增速放慢。

**等边际条件比较平均效用。** 条件比较最后一单位、每一元带来的边际效用，不是平均数。

**效用可以跨人比较。** 现代消费者理论只要求个人内部排序，不能据效用数字判断谁更幸福。

### 决策单：效用、预算约束、边际效用 怎么放进同一张表

这张单子不为《效用与预算约束》复述定义，而是把“效用”“预算约束”“边际效用”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，效用的哪一种变化会让边际效用改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住效用的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和预算约束的边界在哪里？“效用等于有用或道德价值”这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写预算约束与边际效用的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-007｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-007｜最后写反证。若效用上升而边际效用没有按预期变化，可能是预算约束被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-007｜再把制度放回来。效用不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-007｜如果只能保留一行，就保留边际效用的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-007｜这张单子不是一次性作业。每读到一个新数字，就回到“效用”或“边际效用”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-007｜存档时把《效用与预算约束》的“效用”与“边际效用”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-007｜来源怎么用：完整出处见文末来源。这条来自Steven A. Greenlaw; David Shapiro; Daniel MacDonald，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 边界算例：价格、收入与“补偿”不是一回事

设预算 m = 120 元，x 的价格为 10 元，y 的价格为 20 元，效用函数为 U = √(xy)。最优条件为 MUx/MUy = p_x/p_y，即 y/x = 10/20 = 0.5；代入预算得 x = 6、y = 3，U = √18 ≈ 4.24。

现在把 y 的价格提高到 30 元，名义预算仍为 120 元。最优条件变为 y/x = 10/30，即 1/3；解得 x = 6、y = 2，U = √12 ≈ 3.46。y 的价格上升 50%，购买量从 3 降到 2，效用下降约 18.4%。如果只看“预算没变”，会误以为购买力没变；实际变的是相对价格，预算线斜率从 -0.5 变为 -0.33。

要把效用补回 4.24，需要多少收入？在 p_y = 30 元时，最大效用为 m/(2√(p_x p_y)) = m/(2√300) ≈ m/34.64。令它等于 4.24，得 m ≈ 147 元。注意：维持原来“6 单位 x、3 单位 y”的购物篮要 150 元；按希克斯补偿只需约 147 元，因为消费者会用更便宜的 x 替代一部分 y。用 150 元补偿会把消费者补到比原来更高的效用，这是补偿过度。

| 情景 | 价格 (p_x, p_y) | 预算 m | 最优 (x, y) | 效用 U |
| --- | --- | ---: | --- | ---: |
| 初始 | 10, 20 | 120 | 6, 3 | 4.24 |
| y 涨价 50% | 10, 30 | 120 | 6, 2 | 3.46 |
| 按原购物篮补偿 | 10, 30 | 150 | 7.5, 2.5 | 4.33 |
| 按原效用补偿 | 10, 30 | 147 | 7.35, 2.45 | 4.24 |

这张表划出三条边界：第一，价格变化必须与收入变化分开算；第二，补偿要按效用而非原购物篮；第三，效用是序数排序，4.24 与 3.46 的差只在本文设定下可比，不能拿去做人际比较。若观察到的消费组合没有随相对价格变化，先检查配给、习惯或不可替代品，而不是直接宣布“需求定律失效”。

## 关联

- 先修：稀缺与选择（ECO-002）、边际与激励（ECO-004）。
- 相关：需求弹性（ECO-006）、生产与成本（ECO-008）、竞争与垄断（ECO-009）。
- 另见：供给需求与均衡（ECO-005）。
- 背景资料：[5] Stanford Encyclopedia of Philosophy，只用于核对概念来源与制度口径，不替代正文数字。
- 背景入口：[6][7] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

效用与预算约束要一起读，单看“喜欢什么”没有经济含义。预算约束把选择限制在可支付集合内，效用函数给每个组合一个排序；边际效用递减解释了为什么消费者不会把所有钱花在同一件商品上。最优点满足“边际效用/价格”相等，否则把一块钱从低边际效用商品移到高边际效用商品还能改进。要注意效用是主观排序，不是可观测的绝对数值；跨人比较效用，需要额外假设。 上述制度与定义可对照公开资料 [3][4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">效用与预算约束：机制链</title>
    <desc id="fig-batch-chain-desc">效用与预算约束 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">效用与预算约束：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">效用衡量消费者从商品</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">组合中获得的满足，预…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">效用衡量消费者从商</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">品组合中获得的满足</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，预算约束划定可负</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">担范围；最后一元的</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">边际效用相等时，组…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：效用（utility）</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">是消费者从商品组合中…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：效用（utilit</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">y）是消费者从商品</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">组合中获得的满足程</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">度；预算约束（budge</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">t constraint）是…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">沿用 120 元预算、餐</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> 10 元、书 20…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">沿用 120 元预算、</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">餐 10 元、书 20</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元与 U = √(X·Y)：</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> | 组合 | 餐 X</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 书 Y | 支出 |…</text>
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
  <figcaption>图 2：效用与预算约束的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">效用与预算约束：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">效用与预算约束：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收入和价格给定。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">效用等于有用或道德价值。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：效用与预算约束的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">效用与预算约束：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">效用与预算约束：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">效用衡量消费者从商品组合</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">中获得的满足，预算约束划…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收入和价格给定。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">效用等于有用或道德价值。</text>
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
  <figcaption>图 4：效用与预算约束的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别：** 下列哪一项是预算线（预算约束取等号）？A. `10X+20Y=120`；B. `U=√(X·Y)`；C. `MU_X/P_X=MU_Y/P_Y`；D. `P=MC`。
2. **计算：** 收入升到 180 元，价格与效用函数不变。最优组合与效用是多少？
3. **适用条件：** 为什么整本书不能拆分时，不能直接用等边际条件？
4. 用本文的框架说明「效用」与「预算约束」之间的因果链，并给出一个可观察指标。
5. 结合《效用与预算约束》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **图表解读。** 观察图 1“预算线与最优消费组合”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
7. **证据分级。** 从《效用与预算约束》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
8. **来源复核（高阶）。** 在《效用与预算约束》中，核心来源[1]《Principles of Economics 3e, 6.1 Consumption Choices》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修：稀缺与选择（ECO-002）、边际与激励（ECO-004）。请结合《效用与预算约束》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《效用与预算约束》的核心概念，并写出一个前提条件或适用边界。
11. **条件判断。** 《效用与预算约束》「适用条件」第 1 条是：收入和价格给定。 讨论期内不借入、不储蓄，预算是一次性支出上限。 请说明它为什么必要，并举出一个不满足它时的反例或后果。

<details>
<summary>参考答案</summary>

**1.** A。B 是效用函数，C 是最优条件，D 是完全竞争厂商的定价条件。

**2.** 最优条件给出 `Y=0.5X`；预算 `10X+20Y=180` 即 `20X=180`，所以 X=9、Y=4.5，`U=√40.5≈6.36`。

**3.** 等边际条件假设可以小幅调整数量；整本书只能按本增加，应比较相邻可行组合的总效用，或使用离散的边际效用表。

**8.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 6.1 Consumption Choices》（https://openstax.org/books/principles-economics-3e/pages/6-1-consumption-choices，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修：稀缺与选择（ECO-002）、边际与激励（ECO-004）。结合本文的核心内容：效用（utility）是消费者从商品组合中获得的满足程度；预算约束（budget constraint）是在给定收入和价格下，消费者支出不超过收入的条件，预算线则是恰好花光收入的组合。 作答时还应写出边界或反例：收入和价格给定。 讨论期内不借入、不储蓄，预算是一次性支出上限。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：效用（utility）是消费者从商品组合中获得的满足程度；预算约束（budget constraint）是在给定收入和价格下，消费者支出不超过收入的条件，预算线则是恰好花光收入的组合。 边界或前提：收入和价格给定。 讨论期内不借入、不储蓄，预算是一次性支出上限。

**11.** 参考答案：收入和价格给定。 讨论期内不借入、不储蓄，预算是一次性支出上限。 作答应再说明：若不满足这一条件，结论的适用范围会缩小或需要改写；可结合正文的边界算例或反例展开。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-007-01"></div>

<div data-photo="PH-ECO-007-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 效用是消费者从商品组合获得的满足；不同人的 utils 不可比较；预算约束列出可负担的组合；最优选择使各商品最后一单位每元边际效用相等。 |
| [2] OpenStax | 预算约束可写成 预算 = P1Q1 + P2Q2；沿预算线增加一种商品必须放弃另一种商品，放弃量即机会成本。 |
| [3] OpenStax | 用于核对本文关于「效用」与「预算约束」的公开定义或制度背景；正文数字仍为教学假设。 |
| [4] OpenStax | 用于核对本文关于「效用」与「预算约束」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Stanford Encyclopedia of Philosophy | 只作背景与制度入口，用于核对本文概念的历史来源或官方口径；正文数字仍以原有来源为准。 |
| [6] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] World Bank | 世界银行世界发展指标（WDI）“Central government debt, total (current LCU)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Poverty Gap ($2.50 a day)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Poverty Gap ($4 a day)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Poverty Severity ($1.90 a day)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Poverty Severity ($2.50 a day)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“Unemployed (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “6.1 Consumption Choices.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/6-1-consumption-choices>（访问日期：2026-10-30）
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “2.1 How Individuals Make Choices Based on Their Budget Constraint.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/2-1-how-individuals-make-choices-based-on-their-budget-constraint>（访问日期：2026-10-30）
3. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.2 Microeconomics and Macroeconomics*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-2-microeconomics-and-macroeconomics
5. Stanford Encyclopedia of Philosophy. *Normative Theories of Rational Choice: Expected Utility*. Stanford Encyclopedia of Philosophy. <https://plato.stanford.edu/archives/spr2026/entries/rationality-normative-utility/>（访问日期：2026-11-25）
6. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
7. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
8. World Bank. *Central government debt, total (current LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.DOD.TOTL.CN>（访问日期：2026-12-19）
9. World Bank. *Poverty Gap ($2.50 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.PGap.2.5usd>（访问日期：2026-12-19）
10. World Bank. *Poverty Gap ($4 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.PGap.Poor4uds>（访问日期：2026-12-19）
11. World Bank. *Poverty Severity ($1.90 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.PSev.1.90usd>（访问日期：2026-12-19）
12. World Bank. *Poverty Severity ($2.50 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.PSev.2.5usd>（访问日期：2026-12-19）
13. World Bank. *Unemployed (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Unemp.All>（访问日期：2026-12-19）
