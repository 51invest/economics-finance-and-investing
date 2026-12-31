---
lang: zh-CN
title: 货币的时间价值
slug: time-value-of-money
summary: 不同时点的现金流不能直接相加；复利把今天的价值推向未来，贴现把未来价值拉回今天。
---


## 问题与输出

今天的 1,000 元和三年后的 1,000 元不是同一件事。前者可以立即投资、消费或保留选择权；后者要等待，并承担不确定性。货币的时间价值方法把不同时点的现金流换算到同一时点，用于比较投资、贷款、储蓄和项目。输出通常是一个现值、终值、年金现值或净现值（NPV），而不是一个没有期限和利率背景的“总回报”。

## 输入与数据要求

- 每笔现金流的金额、方向和发生时点；
- 利率或贴现率，以及它是年利率、月利率还是有效年利率；
- 计息频率和复利方式；
- 期限、币种和现金流是否确定；
- 现金流是否有税收、费用、通胀或信用风险调整。

利率必须和现金流频率匹配：年利率配年度现金流，月利率配月度现金流。名义年利率与有效年利率不同，不能混用。

复利使资金在前期已赚利息上继续增长，贴现把未来现金流换算为现值；本文把两者作为同一时间价值关系的两个方向。OpenStax 1.8 分别说明更长时间会带来更多复利、市场价值可用预期未来现金流折现到今天来理解[1]。

## 假设

基础公式假设：利率在期限内不变；现金流按约定时点发生；可以按该利率再投资；没有税收、费用、通胀或违约差异；现金流确定。现实比较中，这些假设需要逐项检查。

## 步骤与公式

终值（future value）：

<div class="formula" role="math" aria-label="终值等于现值乘以一加利率的n次方">FV = PV × (1 + r)^n</div>

现值（present value）：

<div class="formula" role="math" aria-label="现值等于终值除以一加利率的n次方">PV = FV / (1 + r)^n</div>

普通年金现值（每期期末支付 `C`，共 `n` 期）：

<div class="formula" role="math" aria-label="年金现值等于每期现金流乘以一减一加利率的负n次方再除以利率">PV = C × [1 - (1 + r)^(-n)] / r</div>

净现值：

<div class="formula" role="math" aria-label="净现值等于各期现金流现值之和减去初始投资">NPV = Σ_{t=1..n} CF_t / (1 + r)^t - CF_0（初始投资 CF_0 发生在 t = 0）</div>

如果年名义利率为 `r`、每年复利 `m` 次，有效年利率为：

<div class="formula" role="math" aria-label="有效年利率等于一加名义利率除以复利次数的m次方减一">EAR = (1 + r/m)^m - 1</div>

## 例子与计算

**单笔现金流。** 本文所有金额一律以人民币元计（下同），利率除注明外均为年利率。今天投入 1,000 元，年利率 5%，按年复利三年：

`FV = 1,000 × 1.05³ = 1,157.63` 元。

反过来，三年后的 1,157.63 元按 5% 贴现，现值 `1,157.63 / 1.05³ ≈ 1,000.00` 元（实算 1,000.0043）。若先用未取整的终值 1,157.625 反算，则恰好回到 1,000 元；此处的约等号只来自终值已四舍五入到分，不是公式误差。

<figure>
  <svg role="img" aria-labelledby="fig-tvm-title fig-tvm-desc" viewBox="0 0 520 200" width="100%">
    <title id="fig-tvm-title">一千元按百分之五复利三年的终值</title>
    <desc id="fig-tvm-desc">时间轴从第零年到第三年，金额依次为一千元、一千零五十元、一千一百零二点五零元和一千一百五十七点六三元。</desc>
    <line x1="60" y1="140" x2="470" y2="140" stroke="var(--border)" stroke-width="2"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="55" y="165">0</text>
      <text x="180" y="165">1</text>
      <text x="305" y="165">2</text>
      <text x="430" y="165">3 年</text>
    </g>
    <g stroke="var(--accent)" stroke-width="2">
      <line x1="60" y1="135" x2="60" y2="100"></line>
      <line x1="185" y1="135" x2="185" y2="100"></line>
      <line x1="310" y1="135" x2="310" y2="100"></line>
      <line x1="435" y1="135" x2="435" y2="100"></line>
    </g>
    <g fill="var(--accent)" font-size="11" font-family="inherit">
      <text x="30" y="88">1,000.00</text>
      <text x="155" y="88">1,050.00</text>
      <text x="280" y="88">1,102.50</text>
      <text x="405" y="88">1,157.63</text>
    </g>
  </svg>
  <figcaption>图 1：1,000 元按 5% 年复利三年的增长路径。时间轴上的数额单位为人民币元。图只表示复利假设，不表示实际投资收益或通胀。</figcaption>
</figure>

**年金。** 每年年末收到 100 元，连续三年，贴现率 5%：

`PV = 100 × [1 - 1.05⁻³] / 0.05 ≈ 272.32` 元。也就是说，未来三年每年年末收到的 100 元，在 5% 贴现率下相当于今天 272.32 元；名义总额 300 元与现值 272.32 元的差额 27.68 元就是等待的贴现成本。

**净现值。** 初始投入 1,000 元，之后三年每年年末收到 400 元，贴现率 5%：

`NPV = -1,000 + 400/1.05 + 400/1.05² + 400/1.05³ ≈ 89.30` 元（本文统一以支出为负、收入为正的记号；下文“支付”指流出、“收到”指流入，不表示两套口径）。

正的 NPV 表示按 5% 的要求回报率，项目带来的现值超过初始成本；这不等于项目没有风险，也不等于实际收益一定是 5%。

**计息频率。** 名义年利率 12%、按月复利，有效年利率为 `(1 + 0.12/12)^12 - 1 ≈ 12.68%`，高于名义 12%。比较产品时必须统一口径；不同计息频率的完整对照见利率种类与口径主文（FIN-012）。

本文把计算当作工具而非答案：OpenStax 说明财务工具帮助人们做一致且可重复的决策[2]；把这一工具用于时间、风险与价值的比较，是本文的框架。

## 结果解读

- 现值随贴现率上升而下降；期限越长，对贴现率越敏感。
- 终值随利率和期限上升；复利频率越高，有效年利率通常越高。
- NPV 为正表示在给定贴现率和现金流假设下，项目增加价值；NPV 为负表示不满足要求回报率。
- 不能只比较名义现金流总和；必须把时点、风险和融资成本纳入。

## 失败条件

- 现金流不确定或依赖未来决策时，单一贴现率可能掩盖风险差异；教材给出的做法是把用于贴现的利率按项目现金流的风险上下调整[3]。
- 贴现率与现金流风险不匹配，会高估或低估价值。
- 比较期限、规模或风险不同的项目时，只看 NPV 绝对值可能误导；需要补充收益率、回收期或风险调整。
- 内部收益率（IRR）可能没有唯一解：教材的条件是负现金流出现在不止一期，此时 NPV 曲线两次穿过横轴、对应两个使 NPV 为零的利率[4]；IRR 又把现金流化成百分比、忽略项目规模差异，所以不能直接据此比较规模不同的项目[4]。
- 负利率下公式仍可计算，但“钱随时间必然增长”的直觉不成立。
- 忽略税收、费用、通胀、流动性和再投资风险，会改变结论。

## 验证与复现

1. 写出每笔现金流的时点和符号。
2. 统一利率和现金流频率，明确名义/有效口径。
3. 用公式计算，并用时间轴或表格核对。
4. 改变贴现率、期限或增长率，检查结论是否稳健。
5. 报告假设、单位、币种和不确定性；不要只给最终数字。

<!-- kp-supplement:start -->
## 知识点精读

### 单利复利

**定义**：单利只对本金计息，复利把已产生利息并入本金继续计息。

**机制**：复利下终值按本金乘以 1 加利率的期数次方增长；频率越高，实际年利率越高。

**例子**：例如 100 元按 5% 单利两年得 110 元，按年复利得 110.25 元；期限越长差距越大。

**边界**：复利不是自然法则；负利率、税收、费用和现金流时点会改变结果，高频复利在短期限内的增量有限。

### 现值终值

**定义**：现值把未来现金流按贴现率折算到今天，终值把今天资金按复利推到未来。

**机制**：现值和终值互为逆运算；贴现率反映机会成本、风险和通胀，现金流时点必须与利率口径匹配。

**例子**：例如 105 元一年后、贴现率 5%，现值约 100 元；若风险更高，贴现率上升、现值下降。

**边界**：现值不是确定价格；贴现率选择含主观风险判断，远期现金流对贴现率高度敏感，税收和流动性也会改变。

### 年金

**定义**：年金是一系列等额、等间隔的现金流，分为普通年金、先付年金、永续年金和增长年金。

**机制**：普通年金现值等于每期现金流乘以年金因子；永续年金现值为现金流除以贴现率，增长永续再加增长率。

**例子**：例如每年末收 100 元、持续 3 年、贴现率 5%，现值约 272.32 元。

**边界**：年金公式假设现金流固定、间隔规则且贴现率不变；增长永续假设增长率低于贴现率，否则现值发散。

### 现金流贴现和利率转换

**定义**：现金流贴现是把不同时点的现金流按统一利率折现并加总，用于估值和资本预算。

**机制**：利率转换把名义、实际、有效和连续利率统一口径；净现值等于现值减初始投资，内部收益率使净现值为零。

**例子**：例如项目投入 100 元、一年后回收 110 元，贴现率 8%，净现值约 1.85 元。

**边界**：DCF 对预测期、终值和贴现率敏感；内部收益率有再投资假设和多解问题，利率转换也要匹配现金流频率。
### 数据与制度核对：货币的时间价值

把“货币的时间价值”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“复利”时尤其要写明基期和折算方法。

第三是制度边界。现值与贴现在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：货币的时间价值

学习“货币的时间价值”最容易停在定义。真正要练的是把它和“复利”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“现值与贴现”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，货币的时间价值的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，复利的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“货币的时间价值”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“复利”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：货币的时间价值

1. 用一句话说明“货币的时间价值”的分子、分母和单位，再说明它与“复利”不是同一个指标。
2. 给出一个“现值与贴现”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：单利复利、现值终值、年金

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 单利复利 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 现值终值 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 年金 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |

### 复核题

把「单利复利」「现值终值」「年金」分别交给两个不熟悉该主题的人，请他们各自写出一个可观察指标和一个反例。若两人的指标指向不同对象，说明定义还没有落到可操作层面；若两人都写不出反例，说明边界还没有被真正理解。复核不是投票，而是看结论能否被独立重建。


### 知识点逐项互查（FIN-M08）

本模块登记了 4 个知识点：单利复利、现值终值、年金、现金流贴现和利率转换。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 单利复利（关联主文：FIN-009、FIN-010、FIN-011）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 现值终值（关联主文：FIN-009、FIN-010、FIN-011）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 年金（关联主文：FIN-009、FIN-010、FIN-011）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 现金流贴现和利率转换（关联主文：FIN-009、FIN-010、FIN-011）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：时间价值：“单利复利”与“现值终值”的进阶专题（FIN-066）。
现值与现金流贴现的基础公式见《现值与现金流贴现》（FIN-011）；名义利率与实际利率的换算见《单利与复利》（FIN-010）；利率的名义与实际、税前与税后、年化与计息频率口径见《利率种类与口径》（FIN-012）。三篇与本文共用同一组教学假设口径。
- 背景资料：[5] CFA Institute，只用于核对概念来源与制度口径，不替代正文数字。
- 背景入口：[6][7] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">货币的时间价值：机制链</title>
    <desc id="fig-batch-chain-desc">货币的时间价值 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">货币的时间价值：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不同时点的现金流不能</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">直接相加；复利把今天…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">不同时点的现金流不</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">能直接相加；复利把</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">今天的价值推向未来</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，贴现把未来价值拉</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">回今天。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：今天的</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">1,000 元和三年后的…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：今天的</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 1,000 元和三年后</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的 1,000</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元不是同一件事。前</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">者可以立即投资、消…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">每笔现金流的金额、方</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">向和发生时点…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">每笔现金流的金额、</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">方向和发生时点；</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">利率或贴现率，以及</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">它是年利率、月利率</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">还是有效年利率…</text>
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
  <figcaption>图 2：货币的时间价值的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">货币的时间价值：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">货币的时间价值：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金流不确定或依赖未来决策时，单</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一贴现率可能掩盖风险差异；教材给</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">出的做法是把用于贴现的利率按项目</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金流的风险上下调整。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现值与现金流贴现的基础公式见《现</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值与现金流贴现》（FIN-011）；名义</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">利率与实际利率的换算见《单利与复</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">利》（FIN-010）；利率的名义与实际…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：货币的时间价值的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">货币的时间价值：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">货币的时间价值：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">不同时点的现金流不能直接</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相加；复利把今天的价值推…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金流不确定或依赖未来决</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">策时，单一贴现率可能掩盖…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现值与现金流贴现的基础公式见《现值与</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金流贴现》（FIN-011）；名义利率与实…</text>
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
  <figcaption>图 4：货币的时间价值的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **现值。** 三年后的 1,157.63 元，按 5% 年贴现率，现值是多少？
2. **频率。** 名义年利率 12%、按月复利，有效年利率约为多少？为什么高于 12%？
3. **项目比较。** 两个项目初始投入相同，NPV 分别为 100 元和 200 元，但后者风险更高。能否直接选择后者？还需要什么信息？
4. **来源复核（高阶）。** 在《货币的时间价值》中，核心来源[1]《Principles of Finance 2e, 1.8 Concepts of Time and Value》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：现值与现金流贴现的基础公式见《现值与现金流贴现》（FIN-011）；名义利率与实际利率的换算见《单利与复利》（FIN-010）；利率的名义与实际、税前与税后、年化与计息频率口径见《利率种类与口径》（FIN-012）。三篇与本文共用同一组教学假设口径。请结合《货币的时间价值》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《货币的时间价值》的「单利复利」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《货币的时间价值》对「单利复利」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《货币的时间价值》的「现值终值」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《货币的时间价值》对「现值终值」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《货币的时间价值》的「年金」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《货币的时间价值》对「年金」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** `1,157.63 / 1.05³ ≈ 1,000.00` 元；用未取整的 1,157.625 反算得 1,000 元。

**2.** `(1 + 0.12/12)^12 - 1 ≈ 12.68%`。月复利使利息在年内继续生息，因此有效年利率高于名义利率。

**3.** 不能只看 NPV。还要比较风险、现金流不确定性、期限、融资条件和资本约束；必要时按现金流风险调整贴现率[3]。情景分析是本文补的做法，16.2 与 16.3 均未使用该名。

**4.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 1.8 Concepts of Time and Value》（https://openstax.org/books/principles-finance-2e/pages/1-8-concepts-of-time-and-value，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：现值与现金流贴现的基础公式见《现值与现金流贴现》（FIN-011）；名义利率与实际利率的换算见《单利与复利》（FIN-010）；利率的名义与实际、税前与税后、年化与计息频率口径见《利率种类与口径》（FIN-012）。三篇与本文共用同一组教学假设口径。结合本文的核心内容：例子：例如 100 元按 5% 单利两年得 110 元，按年复利得 110.25 元；期限越长差距越大。 作答时还应写出边界或反例：例子：例如 100 元按 5% 单利两年得 110 元，按年复利得 110.25 元；期限越长差距越大。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：单利只对本金计息，复利把已产生利息并入本金继续计息。 机制：复利下终值按本金乘以 1 加利率的期数次方增长；频率越高，实际年利率越高。

**7.** 参考答案：边界：复利不是自然法则；负利率、税收、费用和现金流时点会改变结果，高频复利在短期限内的增量有限。 例子：例如 100 元按 5% 单利两年得 110 元，按年复利得 110.25 元；期限越长差距越大。

**8.** 参考答案：定义：现值把未来现金流按贴现率折算到今天，终值把今天资金按复利推到未来。 机制：现值和终值互为逆运算；贴现率反映机会成本、风险和通胀，现金流时点必须与利率口径匹配。

**9.** 参考答案：边界：现值不是确定价格；贴现率选择含主观风险判断，远期现金流对贴现率高度敏感，税收和流动性也会改变。 例子：例如 105 元一年后、贴现率 5%，现值约 100 元；若风险更高，贴现率上升、现值下降。

**10.** 参考答案：定义：年金是一系列等额、等间隔的现金流，分为普通年金、先付年金、永续年金和增长年金。 机制：普通年金现值等于每期现金流乘以年金因子；永续年金现值为现金流除以贴现率，增长永续再加增长率。

**11.** 参考答案：边界：年金公式假设现金流固定、间隔规则且贴现率不变；增长永续假设增长率低于贴现率，否则现值发散。 例子：例如每年末收 100 元、持续 3 年、贴现率 5%，现值约 272.32 元。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-009-01"></div>

<div data-photo="PH-FIN-009-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 1.8 节说明更长的投资时间会带来更多复利、提高未来价值，并说明市场价值可用预期未来现金流折现到今天来理解；该页没有给出“复利与贴现互为逆运算”的公式化表述，这一层是本文的概括。 |
| [2] OpenStax | 该页说明财务工具帮助人们做一致且可重复的决策；它没有把这一作用限定为“时间、风险与价值”三维，该三维框架是本文的概括。 |
| [3] OpenStax | NPV 判据与风险调整：逐字"the discount rate used to discount future cash flows to the present can be increased or decreased to adjust for the riskiness of the project’s cash flows."；正 NPV 接受、负 NPV 拒绝。该页不出现 risk-adjusted 这一形容词，也不讨论 IRR 的多解或情景分析（scenario）。 |
| [4] OpenStax | IRR 的两项限制：逐字"Another disadvantage of using the IRR method is that there may not be a single mathematical solution to an IRR problem. This can happen when negative cash flows occur in more than one period in the project."，并以 (−350, 950, −620) 百万的算例说明"Because the NPV profile line crosses the horizontal axis twice, there are two IRRs. In other words, there are two interest rates at which NPV equals zero."；规模问题逐字"The IRR converts the cash flows to percentages and ignores differences in the size or scale of projects."。该页不出现 risk-adjusted 字样。 |
| [5] CFA Institute | 只作背景与制度入口，用于核对本文概念的历史来源或官方口径；正文数字仍以原有来源为准。 |
| [6] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] World Bank | 世界银行世界发展指标（WDI）“Broad money (current LCU)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid for total education, disbursed (up to present year) and scheduled (next years), aggregation of reporting donors (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid for basic education, disbursed (up to present year) and scheduled (next years), aggregation of reporting donors (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Present value of external debt (% of exports of goods, services and primary income)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Present value of external debt (% of GNI)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“Self-Employed (%), Female”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “1.8 Concepts of Time and Value.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/1-8-concepts-of-time-and-value>（访问日期：2026-10-30）

2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “1 Why It Matters.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/1-why-it-matters>（访问日期：2026-10-30）

3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “16.2 The Net Present Value (NPV) Method.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/16-2-net-present-value-npv-method>（访问日期：2026-11-03）

4. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “16.3 The Internal Rate of Return (IRR) Method.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/16-3-internal-rate-of-return-irr-method>（访问日期：2026-11-03）
5. CFA Institute. *Time Value of Money*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings/time-value-money>（访问日期：2026-11-25）
6. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
7. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
8. World Bank. *Broad money (current LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FM.LBL.BMNY.CN>（访问日期：2026-12-19）
9. World Bank. *International aid for total education, disbursed (up to present year) and scheduled (next years), aggregation of reporting donors (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1_TOTAL.EDU.AID>（访问日期：2026-12-19）
10. World Bank. *International aid for basic education, disbursed (up to present year) and scheduled (next years), aggregation of reporting donors (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2_BASIC.EDU.AID>（访问日期：2026-12-19）
11. World Bank. *Present value of external debt (% of exports of goods, services and primary income) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.PVLX.EX.ZS>（访问日期：2026-12-19）
12. World Bank. *Present value of external debt (% of GNI) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.PVLX.GN.ZS>（访问日期：2026-12-19）
13. World Bank. *Self-Employed (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.SelfEmp.All>（访问日期：2026-12-19）
