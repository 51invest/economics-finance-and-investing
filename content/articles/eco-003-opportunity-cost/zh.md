---
lang: zh-CN
title: 机会成本与沉没成本
slug: opportunity-cost
summary: 机会成本衡量选择时放弃的次优替代方案；沉没成本已经无法收回，不应继续左右下一步决策。
---


> 读完这一篇，你能判断一项选择的真实代价，分清会计利润与经济利润，并在“已经投入”面前做出向前看的决定。

## 定义

**机会成本**（opportunity cost）是做出一种选择时，所放弃的次优替代方案的价值。它不等于已经付出的货币，也不一定出现在会计账上。OpenStax 的《Principles of Economics 3e》对机会成本给出的也是同一口径的定义（此处为转述，不是逐字引用）；Econlib 的条目则强调，资源按它最佳的其他用途计价。

与机会成本相对，**沉没成本**（sunk cost）是已经发生、无法收回的支出。无论接下来继续还是停止，这笔支出都不会改变，因此它不应成为下一步边际决策的理由。

## 直觉

假设周五晚上有两个小时，可以复习统计，也可以代班。代班收入是 200 元。选择复习，机会成本包括放弃的 200 元收入，也可能包括少睡的休息；选择代班，机会成本包括复习带来的长期收益。两项选择都不是“免费”的，区别只在于放弃了什么。

这个例子也说明，机会成本不只包含钱。时间、注意力、自有房屋和自有资金都有其他用途；把这些用途的价值计入，才能比较方案的真实代价。

## 正式表达

- 显性成本：实际支付给外部主体的货币。
- 隐性成本：使用自有资源而放弃的收益，例如自有房屋的租金或所有者时间的工资。
- 经济成本 = 显性成本 + 隐性成本。
- 经济利润 = 总收入 - 经济成本。
- 会计利润 = 总收入 - 显性成本。

因此：

<div class="formula" role="math" aria-label="经济利润等于总收入减显性成本减隐性成本">经济利润 = 总收入 - 显性成本 - 隐性成本</div>

预算约束可以用一个简单模型表示。假设一周可支配 40 小时，市场工资为每小时 100 元，工作小时数为 `h_w`，学习小时数为 `h_s`：

<div class="formula" role="math" aria-label="工作小时加学习小时不超过四十，收入等于一百乘以工作小时">h_w + h_s ≤ 40，收入 = 100 × h_w</div>

在这个简化模型里，多学习 1 小时的机会成本是 100 元工资；但学习带来的长期收益、风险和偏好没有被计入，需要另行说明。

## 适用条件

1. **只取次优替代方案。** 机会成本不是把所有未选方案的价值相加。若有多个替代用途，通常取价值最高的那个。
2. **只比较受选择影响的未来增量。** 已经发生且无法收回的支出不随当前选择改变，属于沉没成本。
3. **非货币收益不能默认等于零。** 健康、学习、风险和闲暇都有价值；无法货币化时要说明比较口径，而不是假装它们不存在。
4. **市场价格不总是可得。** 自有资产、受管制价格或缺少交易的市场，需要用租金、影子价格或替代成本估计，并标明假设。

## 例子与计算

一家小店使用自有商铺经营。假设商铺若出租，每月可得租金 8,000 元；自营月收入 30,000 元，显性成本 20,000 元。

| 项目 | 金额（元/月） |
| --- | ---: |
| 自营收入 | 30,000 |
| 显性成本 | 20,000 |
| 放弃的租金（隐性成本） | 8,000 |
| 会计利润 | 10,000 |
| 经济利润 | 2,000 |

会计利润是 `30,000 - 20,000 = 10,000` 元；经济利润是 `30,000 - 20,000 - 8,000 = 2,000` 元。若附近同类商铺租金是 15,000 元，经济利润就变为 `-5,000` 元，自营在会计上仍盈利，但从经济成本看不如出租。

这里的租金数字是用于说明的假设，不是某地实际市场数据。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-budget-title fig-budget-desc" viewBox="0 0 420 260" width="100%">
    <title id="fig-budget-title">预算约束下的学习与工作时间组合</title>
    <desc id="fig-budget-desc">横轴为每周学习小时数，纵轴为每周工作小时数，总时间四十小时。组合 A 为学习十小时、工作三十小时；组合 B 为学习二十小时、工作二十小时。从 A 到 B 多学习十小时，少工作十小时。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="60" y1="210" x2="380" y2="210"></line>
      <line x1="60" y1="30" x2="60" y2="210"></line>
      <line x1="60" y1="165" x2="380" y2="165" stroke-dasharray="3 4"></line>
      <line x1="60" y1="120" x2="380" y2="120" stroke-dasharray="3 4"></line>
      <line x1="60" y1="75" x2="380" y2="75" stroke-dasharray="3 4"></line>
      <line x1="140" y1="30" x2="140" y2="210" stroke-dasharray="3 4"></line>
      <line x1="220" y1="30" x2="220" y2="210" stroke-dasharray="3 4"></line>
      <line x1="300" y1="30" x2="300" y2="210" stroke-dasharray="3 4"></line>
    </g>
    <line x1="60" y1="30" x2="380" y2="210" stroke="var(--accent)" stroke-width="2.5"></line>
    <circle cx="140" cy="75" r="4" fill="var(--accent)"></circle>
    <circle cx="220" cy="120" r="4" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="52" y="225">0</text>
      <text x="136" y="225">10</text>
      <text x="216" y="225">20</text>
      <text x="296" y="225">30</text>
      <text x="376" y="225">40</text>
      <text x="195" y="245">每周学习小时数</text>
      <text x="18" y="125" transform="rotate(-90 18 125)">每周工作小时数</text>
      <text x="150" y="66">A（10，30）</text>
      <text x="230" y="112">B（20，20）</text>
    </g>
  </svg>
  <figcaption>图 1：在总时间 40 小时的简化预算约束下，学习与工作的组合。图只表示时间约束，不代表工资、偏好或学习收益的现实估计。</figcaption>
</figure>

数据表：

| 组合 | 学习小时 | 工作小时 | 工作工资（元） |
| --- | ---: | ---: | ---: |
| A | 10 | 30 | 3,000 |
| B | 20 | 20 | 2,000 |
| A → B 的变化 | +10 | -10 | -1,000 |

表中列的是各组合下**挣到**的工资，不是放弃的工资。从 A 到 B 多学 10 小时，工资由 3,000 元降到 2,000 元，少挣的 1,000 元才是这 10 小时学习在本例中放弃的收入，即机会成本。

## 常见误解

**“免费”的东西没有成本。** 免费活动仍消耗时间、注意力和排队机会；这些资源本可用于其他目的。

**沉没成本也是机会成本。** 不是。已经支付且不可退的电影票不会因为继续看完而改变。是否看完应比较剩余 90 分钟在“看完”和“离开做别的事”之间的价值。Arkes 与 Blumer 的研究表明，人们常因已经投入的资源而继续一项选择，即使投入已无法收回[3]；这被称为沉没成本效应。

**会计利润为正就值得继续。** 会计利润没有扣除自有资源的机会成本。经济利润为正，才说明这项用途至少不劣于次优用途。

**机会成本越大越糟。** 机会成本是选择的代价，不是损失本身；关键是比较不同选择的净收益，而不是只盯着某个成本数字。

## 图解：把机会成本走成一条决策链

下面三张图不重复定义，而是把正文里的三个判断拆开：钱是怎样一层层被扣掉的、沉没成本为什么不该进入下一步、会计利润和经济利润差在哪。

<figure>
  <svg role="img" aria-labelledby="fig-oc-waterfall-title fig-oc-waterfall-desc" viewBox="0 0 440 280" width="100%">
    <title id="fig-oc-waterfall-title">小店从收入到经济利润的瀑布</title>
    <desc id="fig-oc-waterfall-desc">从 30,000 元月收入出发，扣 20,000 元显性成本后余 10,000 元会计利润；再扣 8,000 元放弃的租金，余 2,000 元经济利润。纵轴每 1,000 元约 4 像素，金额为教学假设。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">30,000 元收入，最后只剩 2,000 元经济利润</text>
    <line x1="20" y1="240" x2="420" y2="240" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="50" y="120" width="50" height="120" fill="var(--accent)" opacity="0.85"/>
    <rect x="130" y="120" width="50" height="80" fill="var(--gold)" opacity="0.65"/>
    <rect x="210" y="200" width="50" height="32" fill="var(--gold)" opacity="0.65"/>
    <rect x="290" y="232" width="50" height="8" fill="var(--accent)" opacity="0.85"/>
    <line x1="100" y1="200" x2="130" y2="200" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <line x1="180" y1="232" x2="210" y2="232" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <line x1="260" y1="232" x2="290" y2="232" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <line x1="50" y1="200" x2="290" y2="200" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 4"/>
    <g font-family="inherit" font-size="10.5" fill="var(--text)">
      <text x="75" y="112" text-anchor="middle">30,000</text>
      <text x="155" y="112" text-anchor="middle">−20,000</text>
      <text x="235" y="192" text-anchor="middle">−8,000</text>
      <text x="315" y="224" text-anchor="middle">2,000</text>
    </g>
    <g font-family="inherit" font-size="10" fill="var(--muted)">
      <text x="75" y="258" text-anchor="middle">收入</text>
      <text x="155" y="258" text-anchor="middle">显性成本</text>
      <text x="235" y="258" text-anchor="middle">放弃的租金</text>
      <text x="315" y="258" text-anchor="middle">经济利润</text>
      <text x="300" y="196" fill="var(--secondary)">会计利润 10,000</text>
      <text x="20" y="276" text-anchor="start">单位：元/月；数字为教学假设，不是实际店铺数据。</text>
    </g>
  </svg>
  <figcaption>图 2：同一家小店从 30,000 元收入走到 2,000 元经济利润的成本传导。先扣 20,000 元显性成本，得到会计利润 10,000 元；再扣放弃的 8,000 元租金，得到经济利润 2,000 元。单位为元/月；数字为教学假设，不是实际店铺数据。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-oc-sunk-tree-title fig-oc-sunk-tree-desc" viewBox="0 0 440 250" width="100%">
    <title id="fig-oc-sunk-tree-title">电影票已付：沉没成本不进入下一步</title>
    <desc id="fig-oc-sunk-tree-desc">票款已经支付且不可退，标为沉没成本，放在决策树外。唯一分支是剩余 90 分钟继续看完的价值是否高于离开后做其他事的价值：高于则看完，低于则离开。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">已经付出的票款，不该出现在这个分支里</text>
    <rect x="20" y="40" width="400" height="42" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="36" y="58" font-size="10.5" fill="var(--secondary)" font-family="inherit">票已买、不能退：这笔支出无论走还是留都不会改变。</text>
    <text x="36" y="73" font-size="10.5" font-weight="650" fill="var(--gold)" font-family="inherit">它是沉没成本，不是当前选择的增量成本。</text>
    <line x1="220" y1="82" x2="220" y2="104" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M216 101 L220 105 L224 101" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="50" y="106" width="340" height="42" rx="8" fill="var(--surface)" stroke="var(--border)"/>
    <text x="220" y="124" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">剩余 90 分钟：继续看完的价值 vs 离开做别事的价值</text>
    <text x="220" y="140" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">只比较未来增量，不问“票钱已经花了”。</text>
    <line x1="150" y1="148" x2="110" y2="176" stroke="var(--border)" stroke-width="1.5"/>
    <line x1="290" y1="148" x2="330" y2="176" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="30" y="178" width="160" height="42" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <text x="110" y="196" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">继续看完更值</text>
    <text x="110" y="211" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">留下，不再拿票款当理由</text>
    <rect x="250" y="178" width="160" height="42" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="330" y="196" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">离开更值</text>
    <text x="330" y="211" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">离开，票款照样收不回</text>
    <text x="20" y="242" font-size="9.5" fill="var(--muted)" font-family="inherit" text-anchor="start">图为决策路径示意；90 分钟和票款为日常例子，不是投资建议。</text>
  </svg>
  <figcaption>图 3：票款已经支付且不可退，属于沉没成本，放在决策树外；唯一要比较的是剩余 90 分钟“继续看完”与“离开做别事”的未来价值。图为决策路径示意，时间与票款为日常例子。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-oc-profit-matrix-title fig-oc-profit-matrix-desc" viewBox="0 0 440 250" width="100%">
    <title id="fig-oc-profit-matrix-title">会计利润与经济利润的扣减路径</title>
    <desc id="fig-oc-profit-matrix-desc">左栏会计利润从 30,000 元收入减 20,000 元显性成本，得 10,000 元；右栏经济利润再减 8,000 元放弃的租金，得 2,000 元。两栏相差 8,000 元，单位为元/月，数字为教学假设。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">同一笔生意，两本账差 8,000 元</text>
    <line x1="220" y1="42" x2="220" y2="218" stroke="var(--border)" stroke-width="1"/>
    <text x="110" y="62" font-size="11" font-weight="650" text-anchor="middle" fill="var(--accent)" font-family="inherit">会计利润</text>
    <text x="330" y="62" font-size="11" font-weight="650" text-anchor="middle" fill="var(--accent)" font-family="inherit">经济利润</text>
    <g font-family="inherit" font-size="10" fill="var(--secondary)">
      <text x="30" y="90">收入 30,000</text>
      <text x="30" y="116">− 显性成本 20,000</text>
      <text x="30" y="142">= 10,000</text>
      <text x="250" y="90">收入 30,000</text>
      <text x="250" y="116">− 显性成本 20,000</text>
      <text x="250" y="142">− 隐性成本 8,000</text>
      <text x="250" y="168">= 2,000</text>
    </g>
    <rect x="30" y="154" width="160" height="34" rx="6" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="110" y="175" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">只扣实际付给外部主体的钱</text>
    <rect x="250" y="180" width="160" height="34" rx="6" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <text x="330" y="201" font-size="9.5" text-anchor="middle" fill="var(--text)" font-family="inherit">再扣自有资源的最佳替代用途</text>
    <text x="20" y="240" font-size="9.5" fill="var(--muted)" font-family="inherit" text-anchor="start">单位：元/月；数字为教学假设。</text>
  </svg>
  <figcaption>图 4：同一家小店，会计利润只扣 20,000 元显性成本，得 10,000 元；经济利润再扣 8,000 元放弃的租金，得 2,000 元。两本账相差 8,000 元/月；数字为教学假设。</figcaption>
</figure>

### 决策单：机会成本、沉没成本、预算约束 怎么放进同一张表

这张单子不为《机会成本与沉没成本》复述定义，而是把“机会成本”“沉没成本”“预算约束”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，机会成本的哪一种变化会让预算约束改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住机会成本的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和沉没成本的边界在哪里？““免费”的东西没有成本”这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写沉没成本与预算约束的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-003｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-003｜最后写反证。若机会成本上升而预算约束没有按预期变化，可能是沉没成本被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-003｜再把制度放回来。机会成本不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-003｜如果只能保留一行，就保留预算约束的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-003｜这张单子不是一次性作业。每读到一个新数字，就回到“机会成本”或“预算约束”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-003｜存档时把《机会成本与沉没成本》的“机会成本”与“预算约束”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-003｜来源怎么用：完整出处见文末来源。这条来自International Monetary Fund，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 关联

- 经济学分站：[返回经济学分站](../../)
- 继续读：经济学研究什么（ECO-001）、稀缺与选择（ECO-002）、边际与激励（ECO-004）。
- 本主题连接预算约束、生产与成本、经济利润，以及研究方法中的成本口径与比较。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. **概念辨别。** 下列哪些属于机会成本？A. 已支付且不可退的课程费；B. 选择创业而放弃的工资；C. 使用自有办公室而放弃的租金；D. 上月已经花掉的广告费。
2. **计算。** 时薪 80 元，一周可支配 20 小时。选择多学习 5 小时，放弃的收入是多少？如果要判断这个选择是否值得，还需要比较什么？
3. **适用条件。** 为什么沉没成本不应影响“是否继续”的边际决策？请用“未来增量”解释。
4. 用 100 字说明《机会成本与沉没成本》里的核心指标，必须写出分母和单位。
5. 把“机会成本”与“沉没成本”各写成一个可观察变量，并指出二者的时间差。
6. 给“预算约束”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《机会成本与沉没成本》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《机会成本与沉没成本》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《机会成本与沉没成本》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“机会成本”。
11. **反事实演算。** 从《机会成本与沉没成本》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《机会成本与沉没成本》中，核心来源[1]《Principles of Economics 3e, 2.1 How Individuals Make Choices Based on Their Budget…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：继续读：经济学研究什么（ECO-001）、稀缺与选择（ECO-002）、边际与激励（ECO-004）。请结合《机会成本与沉没成本》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** B、C。A 和 D 是已经发生且无法收回的支出，属于沉没成本；它们可能影响心理，但不构成当前选择的次优替代方案价值。

**2.** 放弃的收入是 `5 × 80 = 400` 元。还需比较学习带来的未来收益、实现概率、时间成本和不确定性；400 元只是当前的货币机会成本，不是完整结论。

**3.** 因为无论继续还是停止，沉没成本都不会改变。边际决策只比较继续与停止带来的未来增量收益和增量成本；把沉没成本计入，会让已经无法收回的支出影响本应独立判断的选择。

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 2.1 How Individuals Make Choices Based on Their Budget Constraint》（https://openstax.org/books/principles-economics-3e/pages/2-1-how-individuals-make-choices-based-on-their-budget-constraint，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：继续读：经济学研究什么（ECO-001）、稀缺与选择（ECO-002）、边际与激励（ECO-004）。结合本文的核心内容：机会成本（opportunity cost）是做出一种选择时，所放弃的次优替代方案的价值。 作答时还应写出边界或反例：只取次优替代方案。 机会成本不是把所有未选方案的价值相加。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-003-01"></div>

<div data-photo="PH-ECO-003-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 机会成本是次优替代方案的价值；预算约束把选择表示为可承担的组合。 |
| [2] The Concise Encyclopedia of Economics, Liberty Fund (Econlib) | 机会成本按被放弃资源的最佳其他用途计价，决策时应比较替代方案。 |
| [3] Organizational Behavior and Human Decision Processes, 35(1), 124–140 | 人们可能因为已经投入的资源而继续一项选择，即使这些投入已无法收回。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Agriculture, forestry, and fishing, value added (% of GDP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Primary government expenditures as a proportion of original approved budget (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Average transaction cost of sending remittances to a specific country (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Average transaction cost of sending remittances from a specific country (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Middle Class ($10-50 a day) Headcount”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Self-Employed (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. OpenStax. *Principles of Economics 3e*, “2.1 How Individuals Make Choices Based on Their Budget Constraint.” CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/2-1-how-individuals-make-choices-based-on-their-budget-constraint>（访问日期：2026-10-30）
2. Henderson, David R. “Opportunity Cost.” *The Concise Encyclopedia of Economics*, Liberty Fund (Econlib), 2018. <https://www.econlib.org/library/Enc/OpportunityCost.html>（访问日期：2026-10-30）
3. Arkes, Hal R., and Catherine Blumer. “The Psychology of Sunk Cost.” *Organizational Behavior and Human Decision Processes* 35, no. 1 (1985): 124–140. <https://doi.org/10.1016/0749-5978(85)90049-4>（访问日期：2026-10-30）
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Agriculture, forestry, and fishing, value added (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NV.AGR.TOTL.ZS>（访问日期：2026-12-19）
8. World Bank. *Primary government expenditures as a proportion of original approved budget (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GF.XPD.BUDG.ZS>（访问日期：2026-12-19）
9. World Bank. *Average transaction cost of sending remittances to a specific country (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.RMT.COST.IB.ZS>（访问日期：2026-12-19）
10. World Bank. *Average transaction cost of sending remittances from a specific country (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.RMT.COST.OB.ZS>（访问日期：2026-12-19）
11. World Bank. *Middle Class ($10-50 a day) Headcount — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.HCount.Mid10to50>（访问日期：2026-12-19）
12. World Bank. *Self-Employed (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.SelfEmp.All>（访问日期：2026-12-19）
