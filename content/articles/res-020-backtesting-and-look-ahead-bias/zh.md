---
lang: zh-CN
title: 回测与前视偏差
slug: backtesting-and-look-ahead-bias
summary: 含当月收益的信号年化 20.8%，只用上月信息为 11.4%；前视抬高的是构造收益而非策略能力，随机策略的最佳样本内结果也无法在样本外延续。
---


## 研究问题

用 240 个月、3 个假设资产的收益，比较两种 12 个月动量信号：截至当月 t（含当月，前视）与截至 t-1（可实施）。前视会把年化收益抬高多少？再从 1000 个随机策略中选最佳，样本外还剩多少？收益由种子 20261033 生成，随机策略由种子 20261034 生成，均不是真实数据。

## 数据

| 项目 | 数值 |
| --- | ---: |
| 样本 | 240 个月；组合收益 228 个月 |
| 频率与单位 | 月度收益；年化百分比；Sharpe 无量纲 |
| 资产 | 3 个假设资产，月度再平衡 |
| 前视动量 | 年化 20.8%（简单口径 23.1%），Sharpe 1.32 |
| 滞后动量 | 年化 11.4%（简单口径 12.0%），Sharpe 0.72 |
| 等权组合 | 年化 9.2%（简单口径 9.6%），Sharpe 0.72 |
| 随机策略 | 1000 个；样本内 120 个月，样本外 108 个月 |
| 最佳样本内 Sharpe | 0.87；其样本外 -0.10 |
| 样本内前 10 名平均样本外 Sharpe | -0.26 |
| 样本内与样本外 Sharpe 相关 | -0.23（1000 个策略全体平均样本外 0.01） |
| 许可 | 模拟数据，无外部许可 |

## 方法与假设

回测每月初按信号建仓并持有到月末；信号只能使用当时可得的数据。前视偏差指使用未来或同期尚未公布的信息，例如用当月收益构造当月持仓。本文的随机策略族是**纯噪声**组合（μ=0），不存在任何真实技巧，因此其样本内最佳值只衡量运气；期望最大值的量级可用 1000 次抽样的极值近似核对，本例实测最佳样本内 0.87，与正态极值量级 0.84 同阶。多重检验问题是只报告挑出的最佳策略、不报告尝试次数（定义与校正方法见《多重检验与数据窥探》）；Bailey 等（2014）证明，尝试的配置越多，回测过拟合的概率越高，而研究者很少报告尝试次数[1]。两个实验使用不同的资产宇宙与各自的种子，模型由仓内脚本 `scripts/simulate-backtesting.mjs` 一次实跑产生（mulberry32 伪随机＋Marsaglia 极坐标正态，同种子两次运行逐字节一致）。前视对照宇宙：3 个假设资产、240 个月，月度均值 μ 分别为 1.0%、0.4%、-0.2%，月度标准差 σ 均为 5.0%，两两相关 ρ=30.0%（种子 20261033）。多重检验宇宙：10 个**纯噪声**资产，μ=0、σ=5.0%、ρ=0（种子 20261036），1000 个策略是各资产 ±1/10 权重的随机多空组合（权重种子 20261034）。年化按月度对数收益均值×12（对数口径），括号内给出等价的简单收益；Sharpe 为月度均值/标准差×√12。 前文提到的隐含月波动为前视 4.5%、滞后 4.6%、等权 3.7%。两项指标都未扣无风险利率和交易成本。

## 结果

前视动量年化 20.8%、Sharpe 1.32；可实施版本年化 11.4%、Sharpe 0.72；等权组合 9.2%、Sharpe 0.72。前视比可实施高 9.4 个百分点，差异主要来自信号含被预测月份的收益。1000 个随机多空策略（纯噪声资产）中，最佳样本内 Sharpe 为 0.87，其样本外为 -0.10；样本内前 10 名平均样本外 -0.26；样本内与样本外 Sharpe 的相关为 -0.23，全体策略的样本外平均为 0.01。挑选出的最佳值没有任何延续性，排名前十的样本外均值甚至已落到零以下。

<figure>
  <svg role="img" aria-labelledby="fig-la-title fig-la-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-la-title">前视动量、滞后动量与等权基准</title>
    <desc id="fig-la-desc">三根零基线柱，每百分点五像素。前视动量年化 20.8%（高 104 像素，Sharpe 1.32）；滞后动量 11.4%（57 像素，Sharpe 0.72）；等权组合 9.2%（46 像素，Sharpe 0.72）。第一根明显高于其余两根。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="76" width="60" height="104" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="190" y="123" width="60" height="57" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="290" y="134" width="60" height="46" fill="var(--accent)" opacity="0.55"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">年化收益（%，零基线，每 1 个百分点 = 5 像素）</text>
      <text x="96" y="72">20.8</text>
      <text x="196" y="119">11.4</text>
      <text x="296" y="130">9.2</text>
      <text x="72" y="200">前视动量 S 1.32</text>
      <text x="176" y="200">滞后动量 S 0.72</text>
      <text x="278" y="200">等权组合 S 0.72</text>
      <text x="60" y="36">前视与滞后的差 9.4 个百分点主要来自“用当天信息交易当天”</text>
    </g>
  </svg>
  <figcaption>图 1：三种设定的年化收益（零基线，每百分点 5 像素，对数口径）与 Sharpe：前视动量 20.8%/1.32、按规则滞后一个月的动量 11.4%/0.72、等权组合 9.2%/0.72。差值 9.4 个百分点来自取用了当时还不可得的信息，不是策略 alpha。滞后动量的年化高于等权基准，但两者的 Sharpe 几乎相同（0.716 对 0.723），说明&quot;更复杂&quot;与&quot;更高收益&quot;都不等于风险调整后更好；本例两者的差异小于这套教学样本能分辨的精度。数值为本文定义模型的实跑结果。</figcaption>
</figure>

## 稳健性

- 改用 6 或 9 个月动量、季度再平衡，前视信号仍会包含被预测月份的信息，数值会变但方向不变。
- 比较时应扣除交易成本、换手和借券费；两个版本都会被成本压低，而前视与可实施的差距来自信息的时点，不是成本假设。
- 换用不同的样本外切分，最佳策略的样本外结果会变，但样本内排名不稳定这一点不变。

## 局限

模拟资产和随机策略是教学设定，不代表真实市场；未计交易成本、借券费用、流动性和容量。多重检验只覆盖一种策略族；真实研究还有数据窥探、幸存者偏差和参数搜索，其中幸存者偏差与费用处理见《幸存者偏差与交易成本》。样本内的高 Sharpe 只是一个拟合统计量，单靠它不能证明模型拟合充分（NIST/SEMATECH，4.4.4）。样本外也不是最终检验，策略发布后仍可能失效。前视回测的高收益不能作为业绩证据。

## 复现

1. 运行 `scripts/simulate-backtesting.mjs`：用种子 20261033 生成 3 个趋势资产 240 个月的收益（μ 1.0%、0.4%、-0.2%、σ 5.0%、ρ=30.0%）。
2. 分别用含当月和滞后一月的 12 个月收益选资产。
3. 计算 228 个月的年化收益与 Sharpe。
4. 在种子 20261036 生成的 10 个纯噪声资产上，用权重种子 20261034 生成 1000 个随机多空策略，前 120 个月选最佳，后 108 个月评估。
5. 报告尝试次数、全部结果和成本假设；改动参数请用 `node scripts/simulate-backtesting.mjs --selftest` 与 `node scripts/simulate-backtesting.mjs --check` 复跑，不要手填数字。

```text
universe_A (look-ahead): assets = 3; mu_month = 1.0%、0.4%、-0.2%; sigma_month = 5.0%; rho = 30.0%; seed = 20261033
universe_B (multiple testing): assets = 10; mu = 0; sigma = 5.0%; rho = 0; seed = 20261036
months = 240; portfolio months = 228
signal_ahead = sum(log(1+r[a,t-11..t]))
signal_lagged = sum(log(1+r[a,t-12..t-1]))
Sharpe = mean/sd*sqrt(12); annualised = mean(log)*12
1000 random long/short strategies (weight seed 20261034); IS 120, OOS 108
best_IS = 0.87; its_OOS = -0.10; top10_mean_OOS = -0.26; corr(IS,OOS) = -0.23
```

## 结论强度

前视版本的高收益是构造产物，不是策略能力；随机策略的最佳样本内结果不能外推，OpenStax 指出，超出观测范围的预测即使方程能算出数值也不可靠。结论支持“回测必须使用当时可得信息并报告尝试次数”，不支持真实策略的收益预测。

<!-- kp-supplement:start -->
## 知识点精读

### 前视

**定义**：前视偏差是回测使用了当时不可得的信息，如未来财报、修订后数据或收盘后价格。

**机制**：前视来自数据时点错配、公告延迟和复权；会让策略看起来过度优秀，实盘无法复制。

**例子**：例如用当天收盘价决定当天开盘买入，或用最终修订 GDP 回测实时策略。

**边界**：前视不是只有明显错误；发布时间、时区、数据供应商覆盖和 point-in-time 缺失都会造成，修复需按信息可得时点重建数据。

### 幸存者

**定义**：幸存者偏差是只使用存活到今天的公司、基金或资产，忽略已退市、破产或关闭者。

**机制**：幸存者使历史收益被高估、风险被低估；基金数据库和指数成分尤其常见。

**例子**：例如只用当前上市公司回测，破产和退市公司被排除，组合收益虚高。

**边界**：幸存者不是小问题；退市、并购和清盘会改变样本，指数历史成分和基金数据库也有 backfill，需使用 point-in-time universe。

### 数据窥探

**定义**：数据窥探是反复查看同一数据、尝试许多模型或参数，直到找到显著结果。

**机制**：数据窥探利用偶然模式，产生假发现；多重检验、样本外和预注册可缓解。

**例子**：例如测试上百个因子，总有几个看起来显著，但样本外失效。

**边界**：数据窥探不是故意作弊；研究者可能无意识选择，发表偏差和 HARKing 放大问题，校正会降低功效但必要。

### 过拟合

**定义**：过拟合是模型过度贴合训练样本的噪声，导致样本外泛化差。

**机制**：过拟合来自参数过多、特征过多、样本少和反复调参；正则化、简化、交叉验证和更多数据可缓解。

**例子**：例如复杂模型在训练集准确率 99%，测试集只有 55%。

**边界**：过拟合不是模型越复杂越差；简单模型也会欠拟合，正则化和验证也有偏差，经济意义和稳定性比训练精度更重要。

### 样本外

**定义**：样本外检验是在未参与训练和调参的数据上评估模型，检验泛化能力。

**机制**：严格样本外需时间切分、锁定模型和一次性测试；滚动样本外可模拟实时更新。

**例子**：例如用 2010—2018 训练，2019—2022 完全不接触地测试。

**边界**：样本外不是绝对保证；多次样本外测试会变成样本内，分布漂移使历史失效，样本外通过也可能因成本、容量和执行不可行。

### 交易成本

**定义**：交易成本是买卖产生的费用和摩擦，包括佣金、价差、冲击、滑点、融资和税。

**机制**：成本随规模、流动性、波动和频率上升；回测应扣除现实成本，净收益和容量才可信。

**例子**：例如高换手策略毛收益 10%，扣除价差和冲击后净收益可能只有 3%。

**边界**：成本不是固定假设；市场状态、订单规模和执行方式会改变，回测常用过低成本，容量估计也会过于乐观。

### 稳健性与敏感性

**定义**：稳健性是结果对合理变化不敏感，敏感性是结果随参数、样本、时期和成本变化的程度。

**机制**：稳健性检验包括不同样本、子期、参数、基准和成本；敏感性分析展示关键假设的影响。

**例子**：例如策略在多数子期和成本假设下仍有效，才算稳健。

**边界**：稳健不是重复得到同一结果；过多次检验会数据窥探，稳健也可能只是共同偏差，敏感性范围选择可操纵，需预先设定。
### 数据与制度核对：回测

把“回测”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“前视偏差”时尤其要写明基期和折算方法。

第三是制度边界。过拟合在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：回测

学习“回测”最容易停在定义。真正要练的是把它和“前视偏差”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“过拟合”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，回测的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，前视偏差的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“回测”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“前视偏差”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：前视、幸存者、数据窥探

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 前视 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 幸存者 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 数据窥探 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（RES-M11）

本模块登记了 7 个知识点：前视、幸存者、数据窥探、过拟合、样本外、交易成本、稳健性与敏感性。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 前视（关联主文：RES-020、RES-021、RES-022）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 幸存者（关联主文：RES-020、RES-021、RES-022）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 数据窥探（关联主文：RES-020、RES-021、RES-022）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 过拟合（关联主文：RES-020、RES-021、RES-022）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 样本外（关联主文：RES-020、RES-021、RES-022）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 交易成本（关联主文：RES-020、RES-021、RES-022）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 稳健性与敏感性（关联主文：RES-020、RES-021、RES-022）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：滚动前推优化与参数稳定性：回测如何减少事后拟合（RES-073）、多重检验、去偏夏普比率与错误发现（RES-074）。
- 必需先修：滚动分析与结构变化（RES-018）。
- 相关与推荐阅读：领先滞后与预测（RES-017）、滚动分析与结构变化（RES-018）、可复现研究流程（RES-008）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">回测与前视偏差：机制链</title>
    <desc id="fig-batch-chain-desc">回测与前视偏差 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">回测与前视偏差：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">含当月收益的信号年化</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> 20.8%，只用上月信息…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">含当月收益的信号年</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">化 20.8%，只用上月</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">信息为 11.4%；前视</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">抬高的是构造收益而</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">非策略能力，随机策…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：用 240</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">个月、3 个假设资产…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：用 240</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个月、3 个假设资</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产的收益，区分两种</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 12 个月动量信号：</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">截至当月 t（含当月…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 | |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">--- | ---: | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 样本 | 240</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个月；组合收益</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">228 个月 | |…</text>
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
  <figcaption>图 2：回测与前视偏差的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">回测与前视偏差：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">回测与前视偏差：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">模拟资产和随机策略是教学设定，不</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">代表真实市场；未计交易成本、借券</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">费用、流动性和容量。多重检验只覆</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">盖一种策略族；真实研究还有数据窥…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：滚动分析与结构变化（RES</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-018）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：回测与前视偏差的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">回测与前视偏差：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">回测与前视偏差：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">含当月收益的信号年化</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">20.8%，只用上月信息为…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">模拟资产和随机策略是教学</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">设定，不代表真实市场；未…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：滚动分析与结构变化（RES-01</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">8）。</text>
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
  <figcaption>图 4：回测与前视偏差的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 什么情况下用当月收益构造信号属于前视偏差？
2. 为什么最佳样本内 Sharpe 在样本外接近零？
3. 报告尝试次数为什么重要？
4. 用 100 字说明《回测与前视偏差》里的核心指标，必须写出分母和单位。
5. 把“回测”与“前视偏差”各写成一个可观察变量，并指出二者的时间差。
6. 给“过拟合”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《回测与前视偏差》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《回测与前视偏差》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《回测与前视偏差》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. 结合《回测与前视偏差》：**图表解读。** 观察图 1“图示”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
11. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“回测”相关来源是否真的支持原句，一项查反事实是否可证伪。
12. **来源复核（高阶）。** 在《回测与前视偏差》中，核心来源[1]《Pseudo-mathematics and financial charlatanism: The effects of backtest overfitting…》（Notices of the American Mathematical So…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：滚动分析与结构变化（RES-018）。请结合《回测与前视偏差》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 当月收益在月末才知道；若在月初建仓时使用，就用了当时不可得的信息。

**2.** 从大量随机策略中取最大值，选中的多半是运气；样本外没有同样的运气。

**3.** 尝试越多，最大值越容易被偶然的高值占据；不报告次数，读者无法判断过拟合程度。

**12.** 参考答案：来源[1]为 Notices of the American Mathematical Society, 61(5), 458-471 (author manuscript) 的《Pseudo-mathematics and financial charlatanism: The effects of backtest overfitting on out-of-sample performance》（https://www.davidhbailey.com/dhbpapers/backtest-pseudo.pdf，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：滚动分析与结构变化（RES-018）。结合本文的核心内容：例子：例如用当天收盘价决定当天开盘买入，或用最终修订 GDP 回测实时策略。 作答时还应写出边界或反例：例子：例如用当天收盘价决定当天开盘买入，或用最终修订 GDP 回测实时策略。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-020-01"></div>

<div data-photo="PH-RES-020-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Notices of the American Mathematical Society, 61(5), 458-471 (author manuscript) | 尝试的策略配置越多，回测过拟合的概率越高；分析师很少报告尝试次数，投资者难以评估过拟合程度。 |
| [2] National Institute of Standards and Technology | 高 R² 不保证模型拟合良好；模型验证不能只引用拟合统计量，残差分析能提供拟合充分性的信息。 |
| [3] OpenStax, Rice University | 在观测范围内预测属于内插；超出范围为外推，即使方程能算出数值也不可靠。 |
| [4] World Bank | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Out-of-pocket expenditure per capita, PPP (current international $)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“GNI per capita (2011 $)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“PASEC in Burkina Faso, CP2, French (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“PASEC in Cameroon, grades 2 and 5, French (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Bailey, David H., Jonathan M. Borwein, Marcos López de Prado, and Qiji Jim Zhu. “Pseudo-mathematics and financial charlatanism: The effects of backtest overfitting on out-of-sample performance.” *Notices of the American Mathematical Society* 61, no. 5 (2014): 458–471. 作者保留版权；仅引用（cite-only）。<https://www.davidhbailey.com/dhbpapers/backtest-pseudo.pdf>（访问日期：2026-10-30）
2. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “4.4.4 How can I tell if a model fits my data?” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm>（访问日期：2026-10-30）
3. OpenStax. *Introductory Statistics 2e*, “12.5 Prediction.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Out-of-pocket expenditure per capita, PPP (current international $) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.OOPC.PP.CD>（访问日期：2026-12-19）
8. World Bank. *GNI per capita (2011 $) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/6.0.GNIpc>（访问日期：2026-12-19）
9. World Bank. *PASEC in Burkina Faso, CP2, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_BFA.PASEC.CP2.FR>（访问日期：2026-12-19）
10. World Bank. *PASEC in Cameroon, grades 2 and 5, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_CMR.PASEC.25.FRE>（访问日期：2026-12-19）
