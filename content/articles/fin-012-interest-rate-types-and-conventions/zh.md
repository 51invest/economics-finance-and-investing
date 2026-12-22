---
lang: zh-CN
title: 利率种类与口径
slug: interest-rate-types-and-conventions
summary: 同一个利率数字可能对应不同计息、年化和风险口径；先统一口径，再比较资金价格。
---


## 定义

利率是借用资金的价格。利率口径（interest-rate convention）是把报价转换为可比较结果的一组约定，包括名义或实际、单利或复利、年化方式、计息频率、期限、基准、固定或浮动、税前或税后。口径不同，同一个百分数代表的现金流不同。

## 直觉

两个产品都写年利率 5%：一个每年付息一次，一个每月复利。后者把利息继续计息，有效年利率高于 5%。若同期通胀为 2%，5% 的名义利率只带来约 3% 的实际购买力增长。报价没有说明口径时，不能直接排序。

## 正式表达

名义利率（nominal interest rate）是报价利率；实际利率（real interest rate）扣除通胀率 `π`，教材把两者关系写成“实际利率 = 名义利率 − 通胀率”[1]：

<div class="formula" role="math" aria-label="实际利率约等于名义利率减通胀率">r_real ≈ r_nom - π</div>

精确关系为 `(1 + r_nom) = (1 + r_real)(1 + π)`，可整理为 `r_real = (r_nom - π) / (1 + π)`；近似式丢掉的是交叉项 `r_real × π`，所以只在通胀较低时接近精确值。5% 与 2% 的例子中，交叉项约 0.06 个百分点，正好等于 3.00% 与 2.94% 的差。

若名义年利率为 `r`、每年复利 `m` 次，有效年利率（effective annual rate, EAR）为：

<div class="formula" role="math" aria-label="有效年利率等于一加名义利率除以复利次数的m次方减一">EAR = (1 + r/m)^m - 1</div>

年化百分率（annual percentage rate, APR）在常见用法中把期间利率按年化报价，但不一定反映年内复利；EAR 则反映[2]。美国监管口径下，APR 是“按年计的信贷成本度量”[4]；就受房地产或住宅担保的按揭贷款而言，披露的 APR 若由已披露的 finance charge 推得，且该 finance charge 依 §1026.18(d)(1) 或 §1026.38(o)(2)（或撤销权相关条款）被视为准确，则在一般容忍度之外也可视为准确[4]。finance charge 是消费者信贷的美元成本；除 §1026.4(a) 对“可比现金交易中同类费用”的排除及 (c)–(e) 列明的除外项外，它包括作为授信附带条件或条件向消费者直接或间接收取的费用[5]——这正是“APR 可能含费用、报价利率不含”的法域含义；其他法域的披露范围不同，本文不作推断。单利与复利的终值公式以单利与复利主文（FIN-010）为准，本文只保留口径结论：利率与计息期数必须是同一时间单位，`FV = P × (1 + r × t)` 中 `t` 以年计、`r` 用年利率；`FV = P × (1 + r)^n` 中 `r` 是每期利率、`n` 是期数，只有按年复利时 `n` 才等于年数。

## 适用条件

- 利率频率与现金流频率一致：年利率配年度现金流，月利率配月度现金流。
- 名义与实际不能混用；通胀指标、期限和币种要与现金流匹配。
- 税前与税后要区分：教材把利息征税列为影响债券收益率的因素之一[8]；税后收益按报价利率乘 (1 − 税率) 折减是本文自身的算术口径，该页没有给出这个式子。
- 报价可能包含信用、期限、流动性和可赎回条款的补偿[8]，比较时应找同风险、同期限的基准（"期权"在教材中即以 call risk／可赎回条款表述）。
- 计息天数、贴现基础和年化天数因市场而异；360 天与 365 天、贴现报价与附息报价不能直接相减，官方利率统计就用脚注区分这些口径[3]。
- 期限结构是不同到期期限收益率的排列[6]；官方统计用"恒定到期"插值给出 1、3、6 个月与 1、2、3、5、7、10、20、30 年的收益率，即使市场上没有恰好剩余该期限的证券[3]。比较两条收益率前要先确认它们是同一到期口径。
- 固定利率与浮动利率不同：浮动票据的利率随基准利率变动[7]，本文因此要求比较时同时看基准、重置频率与上下限——其中重置频率与上下限是本文的检查清单，教材该段未讨论 cap／floor。

## 例子与计算

以下数字均为教学假设；金额按同一未指明的币种书写（本文用“元”表示），实际应用要写明币种，并在同一算例内保持单位一致；利率一律按百分数（每年）报价。

**有效年利率。** 名义年利率 12%，按月复利：`EAR = (1 + 0.12/12)^12 - 1 = 12.6825%`，约 12.68%，高于名义 12%。若按年复利，EAR 就是 12%。

**实际利率。** 名义利率 5%，通胀 2%：近似实际利率 `5%-2% = 3.00%`；精确值 `(1.05/1.02) - 1 = (0.05-0.02)/1.02 = 2.94%`。两者差距来自近似式忽略交叉项。

**计息频率。** 本金 1,000 元、名义年利率 12%、期限一年：按年计息（单利与按年复利在一年期内结果相同）为 1,120 元；按月复利为 `1,000 × (1 + 0.12/12)^12 = 1,126.83` 元，多 6.83 元。这一差额只来自年化口径，不来自单利与复利的机制差别——后者的对照见单利与复利主文（FIN-010）。

## 图表

表 1：名义年利率 12% 在不同复利频率下的有效年利率（单位：百分数，每年；教学假设，非真实报价）

| 每年复利次数 | 有效年利率 |
| ---: | ---: |
| 1 | 12.0000% |
| 2 | 12.3600% |
| 4 | 12.5509% |
| 12 | 12.6825% |
| 365 | 12.7475% |

频率越高，有效年利率越高。

<figure>
  <svg role="img" aria-labelledby="fig-ear-title fig-ear-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-ear-title">名义年利率百分之十二在不同复利频率下的有效年利率</title>
    <desc id="fig-ear-desc">五根零基线柱，类别轴上依次为每年复利一次、两次、四次、十二次和三百六十五次，有效年利率分别为百分之十二点零零零零、十二点三六零零、十二点五五零九、十二点六八二五与十二点七四七五。最高柱与最矮柱的像素差不足十。</desc>
    <line x1="60" y1="180" x2="402" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="70" y="41.5" width="52" height="138.5" fill="var(--accent)" opacity="0.55"></rect>
    <rect x="140" y="37.4" width="52" height="142.6" fill="var(--accent)" opacity="0.65"></rect>
    <rect x="210" y="35.2" width="52" height="144.8" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="280" y="33.6" width="52" height="146.4" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="350" y="32.9" width="52" height="147.1" fill="var(--gold)" opacity="0.9"></rect>
    <g fill="var(--muted)" font-size="10" font-family="inherit">
      <text x="60" y="20">有效年利率（%，零基线，每 1 个百分点 = 11.538 像素）</text>
      <text x="74" y="37">12.0000</text>
      <text x="144" y="33">12.3600</text>
      <text x="214" y="31">12.5509</text>
      <text x="284" y="29">12.6825</text>
      <text x="354" y="28">12.7475</text>
      <text x="76" y="198">1 次</text>
      <text x="146" y="198">2 次</text>
      <text x="216" y="198">4 次</text>
      <text x="282" y="198">12 次</text>
      <text x="348" y="198">365 次</text>
    </g>
  </svg>
  <figcaption>图 1：名义年利率 12% 在每年复利 1、2、4、12、365 次时的有效年利率 12.0000%、12.3600%、12.5509%、12.6825%、12.7475%。横轴是类别轴（复利次数不等距于数值大小），纵轴从 0 起算，因此五根柱的差别不足 10 像素——频率提高的收益递减，从 12 次到 365 次只多 0.065 个百分点。；样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 图解：同一个 5%，两种读法

<figure id="figure-rate-readings">
  <svg role="img" aria-labelledby="fig-rate-readings-title fig-rate-readings-desc" viewBox="0 0 380 300" width="100%">
    <title id="fig-rate-readings-title">同一个 5%，近似与精确的实际利率</title>
    <desc id="fig-rate-readings-desc">左卡用 5.00 减 2.00 得 3.00，右卡用 1.05 除以 1.02 再减 1 得 2.94；两卡下方标出差 0.06 个百分点，来自被近似式省略的交叉项。</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">同一个 5%，两种实际利率</text>
    <text x="20" y="42" font-size="9.5" fill="var(--muted)" font-family="inherit">名义 5.00%｜通胀 2.00%｜同一算例，不换数据</text>
    <rect x="20" y="64" width="160" height="94" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="34" y="84" font-size="9.5" font-weight="600" fill="var(--muted)" font-family="inherit">近似式：直接相减</text>
    <text x="34" y="118" font-size="24" font-weight="650" fill="var(--gold)" font-family="inherit">3.00%</text>
    <text x="34" y="142" font-size="9.5" fill="var(--secondary)" font-family="inherit">5.00 − 2.00 = 3.00</text>
    <rect x="200" y="64" width="160" height="94" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="214" y="84" font-size="9.5" font-weight="600" fill="var(--muted)" font-family="inherit">精确式：先除后减</text>
    <text x="214" y="118" font-size="24" font-weight="650" fill="var(--accent)" font-family="inherit">2.94%</text>
    <text x="214" y="142" font-size="9.5" fill="var(--secondary)" font-family="inherit">(1.05 ÷ 1.02) − 1</text>
    <rect x="20" y="178" width="340" height="54" rx="8" fill="var(--accent-soft)" stroke="var(--border)"/>
    <text x="34" y="202" font-size="11" font-weight="650" fill="var(--accent)" font-family="inherit">差 0.06 个百分点</text>
    <text x="34" y="220" font-size="9.5" fill="var(--secondary)" font-family="inherit">近似式丢掉的是交叉项 r_real × π；通胀越高，差越大。</text>
    <text x="190" y="258" font-size="10" fill="var(--muted)" text-anchor="middle" font-family="inherit">5.00% − 2.00% = 3.00%　vs　(1.05 ÷ 1.02) − 1 = 2.94%</text>
    <text x="190" y="278" font-size="9.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">名义与实际均按年；2.00% 通胀为教学假设。</text>
  </svg>
  <figcaption>图 2：名义利率 5.00%、通胀 2.00% 时，直接相减得 3.00%，按 (1.05 ÷ 1.02) − 1 得 2.94%。差的 0.06 个百分点正是近似式省略的交叉项；数字取自正文同一算例，不是报价。；样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 常见误解

- **APR 就是 EAR。** 不是。APR 是年化报价；在不含费用、同一报价利率下，若年内多次复利，EAR 会高于 APR，只有年复利一次且无费用时两者相等；若 APR 含费用，两者本来就不是同一口径。
- **名义利率高，实际收益就高。** 不一定。通胀、税收和费用会改变实际结果。
- **票面利率等于到期收益率。** 不是。票面利率按面值计算，到期收益率按市场价格和全部现金流计算；两者的定义与适用假设见债券的权利与现金流主文（MKT-004），本文只保留“口径不同”这一结论。
- **所有 5% 的利率可以直接比较。** 不能。期限、风险、流动性、计息基础和税务口径必须一致。

<!-- kp-supplement:start -->
## 知识点精读

### 名义实际

**定义**：名义利率是合约标明的货币利率，实际利率是扣除通胀后的购买力利率。

**机制**：费雪方程近似为名义利率等于实际利率加预期通胀；税收按名义利息征收会降低税后实际收益。

**例子**：例如名义利率 5%、通胀 3%，实际利率约 2%；若利息税 20%，税后实际收益更低。

**边界**：名义与实际之分不解决风险溢价；预期通胀、税制和复利口径会使近似失效，负实际利率也可能出现。

### 期限

**定义**：期限是资金占用或合约到期的时间长度，短期、中期和长期利率承担不同的再融资与价格风险。

**机制**：收益率曲线把不同期限利率连起来，正常向上、倒挂或平坦反映增长、通胀和政策预期。

**例子**：例如 10 年期国债利率通常高于 1 年期，因锁定期更长、通胀和利率不确定性更大。

**边界**：期限不是唯一风险维度；信用、流动性和嵌入期权也重要，曲线形状受供需和避险需求影响，不能直接读成预测。

### 基准

**定义**：基准利率是其他利率定价参照的无风险或近似无风险利率，如国债收益率、政策利率和银行间拆借利率。

**机制**：基准通过期限、信用和流动性传导到贷款、债券和衍生品；改革后常用复利 overnight 利率替代LIBOR。

**例子**：例如浮动利率贷款写为基准加 100 个基点，基准上升则借款成本上升。

**边界**：基准不是绝对无风险；不同基准的期限和担保结构不同，操纵、流动性枯竭和替代会影响定价，基准改革也有过渡风险。

### 信用与流动性溢价

**定义**：信用溢价补偿违约损失不确定性，流动性溢价补偿难以及时变现或交易成本。

**机制**：两者随周期、抵押品、发行规模和投资者风险偏好变化；低评级、长久期和场外资产通常溢价更高。

**例子**：例如同期限公司债比国债多 200 个基点，部分补偿违约，部分补偿交易不活跃。

**边界**：溢价不是无风险收益；信用溢价可能低估尾部损失，流动性溢价在压力下骤升，会计估值和被动资金也会扭曲。

### 利率口径

**定义**：利率口径规定计息基数、复利频率、天数计算和费用处理，同一名义利率可能对应不同实际成本。

**机制**：年化百分比、实际年利率和连续复利换算不同；日计数、闰年和提前还款会影响利息。

**例子**：例如信用卡标称月费率 1%，按未偿余额计息的实际年化成本可能远高于 12%。

**边界**：口径不是细节；费用、复利和还款方式会显著改变借款成本，跨市场比较必须先统一，监管披露也不能消除所有误导。
### 数据与制度核对：利率种类

把“利率种类”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“名义与实际利率”时尤其要写明基期和折算方法。

第三是制度边界。有效年利率在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：利率种类

学习“利率种类”最容易停在定义。真正要练的是把它和“名义与实际利率”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“有效年利率”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，利率种类的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，名义与实际利率的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“利率种类”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“名义与实际利率”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：名义实际、期限、基准

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 名义实际 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 期限 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 基准 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（FIN-M07）

本模块登记了 5 个知识点：名义实际、期限、基准、信用与流动性溢价、利率口径。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 名义实际（关联主文：FIN-012、FIN-034、FIN-043）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 期限（关联主文：FIN-012、FIN-034、FIN-043）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 基准（关联主文：FIN-012、FIN-034、FIN-043）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 信用与流动性溢价（关联主文：FIN-012、FIN-034、FIN-043）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 利率口径（关联主文：FIN-012、FIN-034、FIN-043）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 先修：货币的时间价值（FIN-009）。
- 应用：单利与复利（FIN-010）、现值与现金流贴现（FIN-011）、风险溢价（FIN-013）、债券的权利与现金流（MKT-004）。
- 场景：存款、贷款、债券报价和项目贴现率。
- 背景入口：[9][10] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">利率种类与口径：机制链</title>
    <desc id="fig-batch-chain-desc">利率种类与口径 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">利率种类与口径：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">同一个利率数字可能对</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">应不同计息、年化和风…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同一个利率数字可能</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">对应不同计息、年化</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">和风险口径；先统一</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">口径，再区分资金价</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">格。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：利率是借用资金</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">的价格。利率口径（in…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：利率是借用资</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金的价格。利率口径</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">（interest-rate</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">convention）是把</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">报价转换为可区分结…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">以下数字均为教学假设</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">；金额按同一未指明的…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">以下数字均为教学假</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">设；金额按同一未指</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">明的币种书写（本文</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用“元”表示），实际</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">应用要写明币种，并…</text>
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
  <figcaption>图 3：利率种类与口径的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">利率种类与口径：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">利率种类与口径：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">利率频率与现金流频率一致：年利率</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">配年度现金流，月利率配月度现金流</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">APR 就是 EAR。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：利率种类与口径的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">利率种类与口径：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">利率种类与口径：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同一个利率数字可能对应不</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同计息、年化和风险口径…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">利率频率与现金流频率一致</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">：年利率配年度现金流，月…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">APR 就是 EAR。</text>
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
  <figcaption>图 5：利率种类与口径的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-012-deposit-rate-6-zh-t wbf-fin-012-deposit-rate-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-012-deposit-rate-6-zh-t">存款利率：五国（1990—2024）</title>
<desc id="wbf-fin-012-deposit-rate-6-zh-d">世界银行存款利率年度序列，1990—2024 年五国完整年度观测，共 35 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,56.7 53.2,199.9 64.4,189.0 75.5,159.7 86.7,127.9 97.9,214.4 109.1,214.9 120.2,214.9 131.4,214.8 142.6,214.9 153.8,215.0 164.9,215.0 176.1,215.0 187.3,214.9 198.5,215.1 209.6,215.0 220.8,215.1 232.0,215.1 243.2,215.1 254.4,215.2 265.5,215.2 276.7,215.1 287.9,215.2 299.1,215.2 310.2,215.2 321.4,215.1 332.6,215.1 343.8,215.2 354.9,215.2 366.1,215.2 377.3,215.3 388.5,215.2 399.6,215.1 410.8,215.1 422.0,215.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,214.6 53.2,214.9 64.4,215.0 75.5,215.0 86.7,215.1 97.9,215.1 109.1,215.1 120.2,215.1 131.4,215.1 142.6,215.2 153.8,215.2 164.9,215.2 176.1,215.3 187.3,215.3 198.5,215.3 209.6,215.3 220.8,215.2 232.0,215.2 243.2,215.2 254.4,215.3 265.5,215.3 276.7,215.2 287.9,215.2 299.1,215.2 310.2,215.3 321.4,215.3 332.6,215.3 343.8,215.3 354.9,215.3 366.1,215.3 377.3,215.3 388.5,215.3 399.6,215.2 410.8,215.1 422.0,215.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,215.2 53.2,215.2 64.4,215.2 75.5,215.1 86.7,215.1 97.9,215.1 109.1,215.2 120.2,215.2 131.4,215.3 142.6,215.3 153.8,215.3 164.9,215.3 176.1,215.3 187.3,215.3 198.5,215.3 209.6,215.3 220.8,215.3 232.0,215.3 243.2,215.3 254.4,215.3 265.5,215.3 276.7,215.3 287.9,215.3 299.1,215.3 310.2,215.3 321.4,215.3 332.6,215.3 343.8,215.3 354.9,215.3 366.1,215.3 377.3,215.3 388.5,215.3 399.6,215.3 410.8,215.3 422.0,215.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,215.0 53.2,214.9 64.4,215.0 75.5,215.1 86.7,215.1 97.9,215.0 109.1,215.0 120.2,215.0 131.4,214.7 142.6,214.9 153.8,215.1 164.9,215.1 176.1,215.1 187.3,215.1 198.5,215.2 209.6,215.2 220.8,215.1 232.0,215.2 243.2,215.2 254.4,215.2 265.5,215.2 276.7,215.2 287.9,215.2 299.1,215.2 310.2,215.2 321.4,215.2 332.6,215.2 343.8,215.2 354.9,215.2 366.1,215.2 377.3,215.2 388.5,215.3 399.6,215.3 410.8,215.2 422.0,215.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,214.8 53.2,215.0 64.4,215.1 75.5,215.0 86.7,215.1 97.9,214.6 109.1,214.9 120.2,215.0 131.4,215.1 142.6,215.1 153.8,215.2 164.9,215.2 176.1,215.3 187.3,215.3 198.5,215.3 209.6,215.3 220.8,215.3 232.0,215.3 243.2,215.3 254.4,215.3 265.5,215.3 276.7,215.3 287.9,215.3 299.1,215.3 310.2,215.3 321.4,215.3 332.6,215.3 343.8,215.3 354.9,215.3 366.1,215.3 377.3,215.3 388.5,215.3 399.6,215.3 410.8,215.2 422.0,215.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">10146 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-750.9 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">巴西</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">智利</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">中国</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">印度尼西亚</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">墨西哥</text>
</svg>
  <figcaption>图 6：存款利率：五国（1990—2024）。单位：%；样本：1990—2024 年5国完整年度序列，共 35 个年度观测（巴西、智利、中国、印度尼西亚、墨西哥）；数据来源：World Bank Open Data（FR.INR.DPST），见来源[17]；可复算数据表：docs/data-verification/wb-fin-012-deposit-rate.csv。</figcaption>
</figure>

## 练习

1. **概念辨别。** 名义年利率 6%、按月复利，有效年利率高于、等于还是低于 6%？
2. **计算。** 名义年利率 8%、按季复利，有效年利率是多少？
3. **适用条件。** 某贷款广告写“年利率 5%”，但按月复利并收取费用。比较它和另一笔年复利 5% 的贷款时，还需要哪些信息？
4. **来源复核（高阶）。** 在《利率种类与口径》中，核心来源[1]《Principles of Finance 2e, 3.4 Interest Rates》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：先修：货币的时间价值（FIN-009）。请结合《利率种类与口径》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《利率种类与口径》的「名义实际」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《利率种类与口径》对「名义实际」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《利率种类与口径》的「期限」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《利率种类与口径》对「期限」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《利率种类与口径》的「基准」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《利率种类与口径》对「基准」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** 高于 6%。月复利使利息在年内继续生息：`EAR = (1 + 0.06/12)^12 - 1 ≈ 6.17%`。

**2.** `(1 + 0.08/4)^4 - 1 = 8.2432%`，约 8.24%。

**3.** 需要费用、实际计息天数、还款方式、提前还款条款和税后成本；应比较包含费用的年化成本，而不是只看报价利率。

**4.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 3.4 Interest Rates》（https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：先修：货币的时间价值（FIN-009）。结合本文的核心内容：利率是借用资金的价格。利率口径（interest-rate convention）是把报价转换为可比较结果的一组约定，包括名义或实际、单利或复利、年化方式、计息频率、期限、基准、固定或浮动、税前或税后。 作答时还应写出边界或反例：利率频率与现金流频率一致：年利率配年度现金流，月利率配月度现金流。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：名义利率是合约标明的货币利率，实际利率是扣除通胀后的购买力利率。 机制：费雪方程近似为名义利率等于实际利率加预期通胀；税收按名义利息征收会降低税后实际收益。

**7.** 参考答案：边界：名义与实际之分不解决风险溢价；预期通胀、税制和复利口径会使近似失效，负实际利率也可能出现。 例子：例如名义利率 5%、通胀 3%，实际利率约 2%；若利息税 20%，税后实际收益更低。

**8.** 参考答案：定义：期限是资金占用或合约到期的时间长度，短期、中期和长期利率承担不同的再融资与价格风险。 机制：收益率曲线把不同期限利率连起来，正常向上、倒挂或平坦反映增长、通胀和政策预期。

**9.** 参考答案：边界：期限不是唯一风险维度；信用、流动性和嵌入期权也重要，曲线形状受供需和避险需求影响，不能直接读成预测。 例子：例如 10 年期国债利率通常高于 1 年期，因锁定期更长、通胀和利率不确定性更大。

**10.** 参考答案：定义：基准利率是其他利率定价参照的无风险或近似无风险利率，如国债收益率、政策利率和银行间拆借利率。 机制：基准通过期限、信用和流动性传导到贷款、债券和衍生品；改革后常用复利 overnight 利率替代LIBOR。

**11.** 参考答案：边界：基准不是绝对无风险；不同基准的期限和担保结构不同，操纵、流动性枯竭和替代会影响定价，基准改革也有过渡风险。 例子：例如浮动利率贷款写为基准加 100 个基点，基准上升则借款成本上升。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-012-01"></div>

<div data-photo="PH-FIN-012-02"></div>

<div data-photo="PH-FIN-012-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 名义利率是报价利率；实际利率等于名义利率减通胀率，是借贷的真实成本与回报尺度；贷款人因承担更高风险而收取风险溢价。 |
| [2] OpenStax | 报价（名义）利率与有效利率不同；月利率 1.5% 按 (1+0.015)^12−1 计算的有效年利率为 19.56%，不是简单乘以 12 得到的 18%。 |
| [3] Board of Governors of the Federal Reserve System | H.15 的脚注说明部分利率按 360 天年化、按贴现基础报价或调整为恒定到期收益率，表明同一利率数字必须连同计息与年化口径阅读。同一页的方法说明逐字为"The constant maturity yield values are read from the yield curve at fixed maturities, currently 1, 3, and 6 months and 1, 2, 3, 5, 7, 10, 20, and 30 years. This method provides a yield for a 10-year maturity, for example, even if no outstanding security has exactly 10 years remaining to maturity"。 |
| [4] eCFR (Electronic Code of Federal Regulations) | APR 的监管定义逐字为"The annual percentage rate is a measure of the cost of credit, expressed as a yearly rate, that relates the amount and timing of value received by the consumer to the amount and timing of payments made."。按揭贷款（由房地产或住宅担保的交易）容忍规则 (a)(4) 在 (a)(2)/(a)(3) 的一般容忍度之外补充：披露的 APR "shall also be considered accurate if: ( i ) The rate results from the disclosed finance charge;"，且该 finance charge 依 §1026.18(d)(1) 或 §1026.38(o)(2)（或撤销权相关条款）被视为准确时，也可视为准确；该规则不适用于所有信贷。该条不规定具体费用清单，费用范围见 §1026.4。 |
| [5] eCFR (Electronic Code of Federal Regulations) | 费用范围逐字为"The finance charge is the cost of consumer credit as a dollar amount. It includes any charge payable directly or indirectly by the consumer and imposed directly or indirectly by the creditor as an incident to or a condition of the extension of credit. It does not include any charge of a type payable in a comparable cash transaction."，即除该页 (a) 对可比现金交易同类费用的排除及 (c)–(e) 列明的除外项外，凡作为授信附带条件或条件向消费者直接或间接收取的应付费用都属 finance charge。 |
| [6] OpenStax | 期限结构的定义逐字为"The expected yields of various bonds across different maturity periods are referred to as the term structure of interest rates"。 |
| [7] OpenStax | 固定与浮动逐字为"A floating-rate note is a form of debt instrument that is similar to a standard fixed-rate bond but has a variable interest rate"，基准逐字为"Rates for floating-rate bonds are typically tied to a benchmark interest rate that exists in the economy. Common benchmark rates include the US Treasury note rate, the Federal Reserve funds rate (federal funds rate), the London Interbank Offered Rate (LIBOR), and the prime rate"。该页在这段浮动票据的讨论中不出现 cap／floor 字样，因此"上下限"不是本来源的结论。 |
| [8] OpenStax | 报价中的补偿项逐字为"Prevailing interest rates are among the most critical of these, but also important are factors such as maturity periods, the taxability of bond interest, the credit standing of bond issuers, and the likelihood of bond call, or issuers paying off their debt early"；期权条款以 call risk 表述："Call risk is the risk of bonds being redeemed or called by the issuing firm before their maturity dates"；流动性风险的原文是"If investors believe that a bond may be difficult to sell, it will likely have a higher yield"。 |
| [9] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [10] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [11] World Bank | 世界银行世界发展指标（WDI）“Interest payments (% of expense)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Access to electricity (% of urban population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“110000:INDIVIDUAL CONSUMPTION EXPENDITURE BY HOUSEHOLDS”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [14] World Bank | 世界银行公开指标“110100:FOOD AND NON-ALCOHOLIC BEVERAGES”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [15] World Bank | 世界银行公开指标“1101000:FOOD AND NON-ALCOHOLIC BEVERAGES”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [16] World Bank | 世界银行公开指标“Self-Employed-Bottom 40 Percent (%), Female”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [17] 世界银行 | 用于展示五国存款利率的长期水平与波动；存款利率是银行挂牌口径，受期限、金额门槛与金融抑制影响，不等于储户实际到手的税后收益。 |

## 来源

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “3.4 Interest Rates.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates>（访问日期：2026-10-30）
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “8.4 Stated versus Effective Rates.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/8-4-stated-versus-effective-rates>（访问日期：2026-10-30）
3. Board of Governors of the Federal Reserve System. “H.15 Selected Interest Rates.” 美国政府作品，17 U.S.C. §105（2026-11-02 依成文法取证；页内嵌入的第三方图表与标识不含在内）。 <https://www.federalreserve.gov/releases/h15/default.htm>（访问日期：2026-10-30）

4. Consumer Financial Protection Bureau. “12 CFR §1026.22 Determination of annual percentage rate.” eCFR. 美国政府作品，17 U.S.C. §105；eCFR 自述非正式法律版本。 <https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-A/section-1026.22>（访问日期：2026-11-03）

5. Consumer Financial Protection Bureau. “12 CFR §1026.4 Finance charge.” eCFR. 美国政府作品，17 U.S.C. §105；eCFR 自述非正式法律版本。 <https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-A/section-1026.4>（访问日期：2026-11-03）

6. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “10.3 Using the Yield Curve.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/10-3-using-the-yield-curve>（访问日期：2026-11-03）

7. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “10.1 Characteristics of Bonds.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/10-1-characteristics-of-bonds>（访问日期：2026-11-03）

8. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “10.4 Risks of Interest Rates and Default.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/10-4-risks-of-interest-rates-and-default>（访问日期：2026-11-03）
9. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
10. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
11. World Bank. *Interest payments (% of expense) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.INTP.ZS>（访问日期：2026-12-19）
12. World Bank. *Access to electricity (% of urban population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.3_ACCESS.ELECTRICITY.URBAN>（访问日期：2026-12-19）
13. World Bank. *110000:INDIVIDUAL CONSUMPTION EXPENDITURE BY HOUSEHOLDS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110000>（访问日期：2026-12-19）
14. World Bank. *110100:FOOD AND NON-ALCOHOLIC BEVERAGES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110100>（访问日期：2026-12-19）
15. World Bank. *1101000:FOOD AND NON-ALCOHOLIC BEVERAGES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101000>（访问日期：2026-12-19）
16. World Bank. *Self-Employed-Bottom 40 Percent (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.SelfEmp.B40>（访问日期：2026-12-19）
17. World Bank. *World Bank Open Data indicator FR.INR.DPST: Deposit interest rate (%)*. World Bank. <https://data.worldbank.org/indicator/FR.INR.DPST>（访问日期：2026-12-21）
