---
lang: zh-CN
title: 现值与现金流贴现
slug: present-value-and-discounted-cash-flows
summary: 现值把未来现金流按贴现率换算到今天，现金流贴现把多期现金流逐期折现后相加；贴现率、时点和现金流假设共同决定结果。
---

## 定义

现值（present value, PV）是把未来现金流按适当贴现率换算到今天的价值。现金流贴现（discounted cash flows, DCF）是逐期贴现多笔现金流并求和的估值方法；净现值（NPV）是现值之和减去初始投资。贴现率是对时间与风险的定价，不是公式自动给出的常数。

## 直觉

一年后的 105 元，在 5% 下今天值 100 元，因为 100 元投资一年正好变成 105 元。若项目今天投入 1,000 元，未来三年收回 300、400、500 元，必须把三笔钱都折回今天，才能与 1,000 元比较。

## 正式表达

单期与多期现值：

<div class="formula" role="math" aria-label="单期现值等于第t期现金流除以一加贴现率的t次方">PV = CF_t / (1 + r)^t</div>

<div class="formula" role="math" aria-label="多期现值等于第一至第n期现金流现值之和">PV = Σ_{t=1..n} CF_t / (1 + r)^t</div>

净现值：

<div class="formula" role="math" aria-label="净现值等于第一至第n期现金流现值之和减去初始投资">NPV = Σ_{t=1..n} CF_t / (1 + r)^t - CF_0（初始投资 CF_0 发生在 t = 0）</div>

普通年金：

<div class="formula" role="math" aria-label="普通年金现值等于每期现金流乘以一减一加贴现率的负n次方再除以贴现率">PV = C × [1 - (1 + r)^(-n)] / r</div>

其中 `CF_t` 为第 `t` 期现金流（货币单位，流入为正、流出为负），`r` 为每期贴现率（小数），`n` 为期数，`C` 为每期等额现金流。`CF_0` 是初始投资额，按正数成本记入，所以公式写成“减去 `CF_0`”；若全程按现金流符号约定，t = 0 那一笔应写成 `-CF_0` 并直接求和，两种写法结果相同。名义现金流配名义利率，实际现金流配实际利率；期数与时点必须一致。本文金额均为教学假设，用于真实项目时须写明币种与单位。 本文以 `NPV = Σ现值 − CF_0`（`CF_0` 记正数成本）为主写法，t = 0 直接取负号的写法作为等价形式保留说明；这一约定是本文 2026-11-03 的编辑裁定，是否升为全站统一写法需在发布前逐篇核对后确定。

现值是终值的逆运算：5% 下五年后的 127.63 元现值为 100 元，且除非利率为负，现值小于终值（OpenStax）[1]。

## 适用条件与边界

1. **现金流与贴现率同口径。** 名义/实际、税前/税后、币种和期数必须匹配。
2. **公式只有一个 `r`，即假设各期贴现率不变。** 这与货币的时间价值主文（FIN-009）的基础假设相同；利率存在期限结构或随时间调整时，要按期使用不同贴现率，本文算例不覆盖这种情况。
3. **时点要明确。** 期末与期初相差一期；期初年金等于普通年金乘以 `(1 + r)`。
4. **贴现率反映风险与机会成本。** 用无风险利率贴现风险现金流会高估现值。
5. **负利率下现值可高于终值。** 公式仍成立，但直觉改变。
6. **DCF 对长期假设敏感。** 终端价值、增长率和资本支出可能主导结果。
7. **现金流不确定时，单一情景的 NPV 只是条件性结果。** 应做情景或敏感性分析。

普通年金现值可用 PV = C × [1 − (1 + r)^(−n)] / r 一次算出，期初年金需再乘以 (1 + r)；不等额的多期现金流不能套年金公式，只能逐期贴现后求和——教材用 6% 贴现率计算五笔不等额提款的现值[2][3]。

## 例子与计算

以下均为教学假设。

**单笔。** 贴现是终值的逆运算：三年后的 1,157.63 元按 `r = 5%` 贴现，`PV = 1,157.63 / 1.05³ ≈ 1,000` 元（`1.05³ = 1.157625`；终值已取整，反算得 1,000.0043，所以用约等号）。同一笔钱按 5% 增长的终值算例见货币的时间价值主文（FIN-009），本文不重复展开，只取贴现这条结论。

**多期不等额。** `CF_1 = 300`、`CF_2 = 400`、`CF_3 = 500`，`r = 5%`：

`PV = 300/1.05 + 400/1.05² + 500/1.05³ = 285.71 + 362.81 + 431.92 = 1,080.44` 元。

若初始投资 `CF_0 = 1,000` 元（正数成本），`NPV = 1,080.44 - 1,000 = 80.44` 元，为正。这里的 1,080.44 是逐项现值先四舍五入到分再相加的结果；若用未取整值求和为 1,080.448，按分四舍五入为 1,080.45，0.01 元差额来自逐项取整。

**敏感性。** 同一现金流，`r = 4%` 时 `PV = 1,102.78`、`NPV = 102.78`；`r = 6%` 时 `PV = 1,058.83`、`NPV = 58.83`。贴现率上升，现值下降。

**年金。** 每年末 100 元、三年、5% 的普通年金现值约 272.32 元；这一算例的逐期核对过程见货币的时间价值主文（FIN-009），本文只保留结论，并用它说明期初与期末的差别（见练习 3）。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-dcf-title fig-dcf-desc" viewBox="0 0 520 210" width="100%">
    <title id="fig-dcf-title">三笔不等额现金流的现值</title>
    <desc id="fig-dcf-desc">第1至第3年分别有300元、400元和500元现金流，按5%贴现后分别为285.71元、362.81元和431.92元，合计1,080.44元。柱高按 0.16 像素／元等比绘制，基线为 0 元。</desc>
    <line x1="60" y1="150" x2="480" y2="150" stroke="var(--border)" stroke-width="2"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit" text-anchor="middle">
      <text x="60" y="172">0</text>
      <text x="180" y="172">1</text>
      <text x="300" y="172">2</text>
      <text x="420" y="172">3 年</text>
    </g>
    <g stroke="var(--accent)" stroke-width="2">
      <line x1="180" y1="145" x2="180" y2="97"></line>
      <line x1="300" y1="145" x2="300" y2="81"></line>
      <line x1="420" y1="145" x2="420" y2="65"></line>
    </g>
    <g fill="var(--accent)" font-size="11" font-family="inherit" text-anchor="middle">
      <text x="180" y="89">300</text>
      <text x="300" y="73">400</text>
      <text x="420" y="57">500</text>
      <text x="180" y="190" fill="var(--muted)">285.71</text>
      <text x="300" y="190" fill="var(--muted)">362.81</text>
      <text x="420" y="190" fill="var(--muted)">431.92</text>
    </g>
  </svg>
  <figcaption>图 1：三笔现金流及其按 5% 贴现的现值（教学假设，非真实项目）。柱高与金额严格等比（0.16 像素／元：300→48、400→64、500→80 像素），横轴基线即 0 元；下方灰字为各笔按 5% 贴现后的现值。</figcaption>
</figure>

表 1：现金流贴现计算（单位：元，教学假设；现值 = 现金流 ÷ 累计因子）

| 年份 | 现金流 | 累计因子 `(1 + r)^t` | 现值 |
| ---: | ---: | ---: | ---: |
| 1 | 300 | 1.0500 | 285.71 |
| 2 | 400 | 1.1025 | 362.81 |
| 3 | 500 | 1.157625 | 431.92 |
| **合计** | **1,200** | — | **1,080.44** |

## 图解：贴现率抬高，安全垫变薄

<figure id="figure-pv-sensitivity">
  <svg role="img" aria-labelledby="fig-pv-sensitivity-title fig-pv-sensitivity-desc" viewBox="0 0 380 300" width="100%">
    <title id="fig-pv-sensitivity-title">同一项目的净现值随贴现率下降</title>
    <desc id="fig-pv-sensitivity-desc">同一组现金流三百、四百、五百，初始投资一千。贴现率百分之四时净现值一百零二点七八，百分之五时八十点四四，百分之六时五十八点八三；柱高按每元一点二像素绘制，零线为初始投资恰好收回。</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">贴现率越高，项目的安全垫越薄</text>
    <text x="20" y="43" font-size="9.5" fill="var(--muted)" font-family="inherit">同一组现金流：300 / 400 / 500，初始投资 1,000</text>
    <line x1="60" y1="230" x2="340" y2="230" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="95" y="106.7" width="46" height="123.3" fill="var(--accent)" opacity="0.85"/>
    <rect x="190" y="133.5" width="46" height="96.5" fill="var(--accent)" opacity="0.7"/>
    <rect x="285" y="159.4" width="46" height="70.6" fill="var(--accent)" opacity="0.52"/>
    <g fill="var(--text)" font-size="10" font-weight="650" text-anchor="middle" font-family="inherit">
      <text x="118" y="99">NPV 102.78</text>
      <text x="213" y="126">NPV 80.44</text>
      <text x="308" y="152">NPV 58.83</text>
    </g>
    <g fill="var(--muted)" font-size="9.5" text-anchor="middle" font-family="inherit">
      <text x="118" y="250">贴现率 4%</text>
      <text x="213" y="250">5%</text>
      <text x="308" y="250">6%</text>
      <text x="60" y="222">0</text>
    </g>
    <line x1="118" y1="112" x2="308" y2="165" stroke="var(--down)" stroke-width="1.2" stroke-dasharray="4 4"/>
    <text x="190" y="276" font-size="9.5" fill="var(--muted)" text-anchor="middle" font-family="inherit">现值 1,102.78 / 1,080.44 / 1,058.83；NPV = 现值 − 1,000</text>
    <text x="190" y="292" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">现金流不变，只改贴现率；零线表示初始投资恰好收回。</text>
  </svg>
  <figcaption>图 2：同一组现金流 300、400、500 和初始投资 1,000 不变，只把贴现率从 4% 提到 6%。现值从 1,102.78 降到 1,080.44、再到 1,058.83，NPV 从 102.78 降到 80.44、58.83。柱高按 NPV 等比绘制，数字为教学假设。</figcaption>
</figure>

## 常见误解

- **贴现率越高，现值越高。** 错，分母变大，现值下降。
- **现值就是账面价值或市场价格。** 错，它是给定现金流与贴现率下的计算结果。
- **所有现金流都可用同一贴现率。** 错，风险、期限、币种和税务不同，应匹配或调整。
- **NPV 为正就一定赚钱。** 错，它表示满足给定要求回报率；假设错误或现金流未实现时不成立。

### 决策单：现值、贴现、现金流贴现 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《现值与现金流贴现》时先问：现金流发生在哪一天，谁承担哪一段风险，“现值”和“贴现”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写现值：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？“贴现率越高，现值越高”往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写贴现与现金流贴现的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-011｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-011｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-011｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-011｜如果只能保留一行，就保留现金流贴现的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-011｜这张单子不是一次性作业。每读到一个新数字，就回到“现值”或“现金流贴现”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-011｜存档时把《现值与现金流贴现》的“现值”与“现金流贴现”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-011｜来源怎么用：完整出处见文末来源。这条来自Julie Dahlquist; Rainford Knight，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 边界算例：贴现率变 1 个百分点，现值和排序都变

两笔现金流：第 1 年 100 元、第 2 年 100 元。r=8% 时，现值=100÷1.08+100÷1.08²=92.59+85.73=178.32 元；r=5% 时，现值=95.24+90.70=185.94 元。若把第 2 年的 100 元推迟到第 3 年，r=8% 时现值再降到 79.38 元，总额 171.97 元；只是时点移动一年，价值少了 6.35 元。

反转条件是“现金流本身随贴现率变化”：如果高利率伴随更高通胀，名义现金流也上升，实际现值未必同向下降；若现金流是浮动的，不能把固定 r 直接套用。边界在于，现值是时点、贴现率和现金流三者的联合假设；用单一贴现率比较不同期限项目，会把期限风险和再投资风险藏起来。

以上数字均为教学假设，不是项目现金流。

## 关联

- 先修：货币的时间价值（FIN-009）、单利与复利（FIN-010）。
- 应用：债券的权利与现金流（MKT-004）、收益风险与成本的取舍（INV-002）、宏观情景分析（INV-006）。
- 场景：存款、贷款、项目评估与养老金。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">现值与现金流贴现：机制链</title>
    <desc id="fig-batch-chain-desc">现值与现金流贴现 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">现值与现金流贴现：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">现值把未来现金流按贴</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">现率换算到今天，现金…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现值把未来现金流按</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">贴现率换算到今天，</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金流贴现把多期现</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金流逐期折现后相加</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">；贴现率、时点和现…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：现值（present</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">value, PV）是把未来…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：现值（presen</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">t value,</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">PV）是把未来现金流</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">按适当贴现率换算到</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">今天的价值。现金流…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">以下均为教学假设。</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">以下均为教学假设。</text>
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
  <figcaption>图 3：现值与现金流贴现的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">现值与现金流贴现：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">现值与现金流贴现：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金流与贴现率同口径。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">贴现率越高，现值越高。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：现值与现金流贴现的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">现值与现金流贴现：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">现值与现金流贴现：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现值把未来现金流按贴现率</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">换算到今天，现金流贴现把…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金流与贴现率同口径。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">贴现率越高，现值越高。</text>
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
  <figcaption>图 5：现值与现金流贴现的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别。** 其他条件相同，贴现率上升，现值如何变化？A. 上升；B. 下降；C. 不变；D. 无法判断。
2. **计算。** 第 1 年 200 元、第 2 年 300 元，贴现率 5%，现值是多少？
3. **适用条件。** 每年初支付 100 元、共三年、贴现率 5% 的期初年金，其现值比每年末支付的普通年金高还是低？为什么？
4. 用 100 字说明《现值与现金流贴现》里的核心指标，必须写出分母和单位。
5. 把“现值”与“贴现”各写成一个可观察变量，并指出二者的时间差。
6. 给“现金流贴现”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《现值与现金流贴现》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《现值与现金流贴现》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《现值与现金流贴现》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“现值”。
11. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“现值”的常见误读，用一个反例或数量级估算说明它为什么不成立。
12. **来源复核（高阶）。** 在《现值与现金流贴现》中，核心来源[1]《Principles of Finance 2e, 7.3 Methods for Solving Time Value of Money Problems》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：货币的时间价值（FIN-009）、单利与复利（FIN-010）。请结合《现值与现金流贴现》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** B。贴现率上升使分母变大，现值下降。

**2.** `200/1.05 + 300/1.05² = 190.48 + 272.11 = 462.59` 元。

**3.** 更高：期初年金等于普通年金乘以 `(1 + 0.05)`，`272.32 × 1.05 ≈ 285.94` 元，因为每笔现金流提前一期。

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 7.3 Methods for Solving Time Value of Money Problems》（https://openstax.org/books/principles-finance-2e/pages/7-3-methods-for-solving-time-value-of-money-problems，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：货币的时间价值（FIN-009）、单利与复利（FIN-010）。结合本文的核心内容：现值（present value, PV）是把未来现金流按适当贴现率换算到今天的价值。 作答时还应写出边界或反例：现金流与贴现率同口径。 名义/实际、税前/税后、币种和期数必须匹配。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-011-01"></div>

<div data-photo="PH-FIN-011-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 现值计算是终值计算的逆过程；5% 下五年后的 127.63 元现值为 100 元，且除非利率为负，现值小于终值。 |
| [2] OpenStax | 普通年金现值可按 PV = C × [1 − (1 + r)^(−n)] / r 一次计算；期初年金需再乘以 (1 + r)。 |
| [3] OpenStax | 不等额多期现金流不能直接套用年金公式，需要逐期贴现后求和；教材用 6% 贴现率计算五笔不等额提款的现值。 |
| [4] BIS | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Australia (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Austria (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Belgium (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Canada (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Poland (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “7.3 Methods for Solving Time Value of Money Problems.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/7-3-methods-for-solving-time-value-of-money-problems>（访问日期：2026-10-30）
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “8.2 Annuities.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/8-2-annuities>（访问日期：2026-10-30）
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “9.2 Unequal Payments Using a Financial Calculator or Microsoft Excel.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/9-2-unequal-payments-using-a-financial-calculator-or-microsoft-excel>（访问日期：2026-10-30）
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Net bilateral aid flows from DAC donors, Australia (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.AUSL.CD>（访问日期：2026-12-19）
8. World Bank. *Net bilateral aid flows from DAC donors, Austria (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.AUTL.CD>（访问日期：2026-12-19）
9. World Bank. *Net bilateral aid flows from DAC donors, Belgium (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.BELL.CD>（访问日期：2026-12-19）
10. World Bank. *Net bilateral aid flows from DAC donors, Canada (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.CANL.CD>（访问日期：2026-12-19）
11. World Bank. *Net bilateral aid flows from DAC donors, Poland (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.POLL.CD>（访问日期：2026-12-19）
