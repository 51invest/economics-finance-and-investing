---
lang: zh-CN
title: 事件研究基础
slug: event-study-basics
summary: 用市场模型扣除正常收益后，40 家假设公司的三日平均累计异常收益为 1.9%，t 值为 4.8；构造上无事件的对照窗口在这份样本里也读出 0.1%，说明这类估计自带抽样噪声，事件日聚集与模型选择还会进一步改变结论。
---


## 研究问题

40 家假设公司在同一事件日发布消息，事件是否带来异常收益？本文用市场模型估计正常收益，计算三日累计异常收益 CAR[-1,+1]，并用另一个构造上不含注入效应的三日窗口（t = −60 至 −58）作对照。收益序列由仓内脚本生成，共 131 个交易日（t = −125 至 +5），不是真实数据。

## 数据

| 项目 | 数值 |
| --- | ---: |
| 公司数 | 40 |
| 频率与单位 | 日频（交易日）；收益与 AR、CAR 为百分比；t 值无量纲 |
| 模拟序列 | t = −125 至 +5，共 131 个交易日 |
| 估计窗口 | 100 个交易日（事件前，t = -120 至 -21） |
| 事件窗口 | -1 至 +1，共 3 个交易日 |
| 对照窗口 | t = −60 至 −58，共 3 个交易日（落在估计窗口内，构造上无注入） |
| 注入效应 | 仅事件日 +1.5% |
| 平均 CAR | 1.9% |
| 横截面标准差 | 2.5% |
| 横截面 t 值 | 4.8 |
| CAR 为负的公司占比 | 25%（10/40） |
| 对照窗口平均 CAR | 0.1%（t = 0.5） |
| 理论 CAR 标准差 | 2.1%（√3 × 1.2% 残差波动） |
| 实测标准误 | 0.40%（2.5% ÷ √40） |
| 许可 | 模拟数据，无外部许可 |

## 方法与假设

市场模型 r_i,t = α_i + β_i r_m,t + ε_i,t 对每家公司用最小二乘在估计窗口的 100 个交易日上拟合，事件窗口的实际收益减去拟合预测值得到异常收益 AR，累加得到 CAR。这里的正常收益来自一条拟合直线的预测，而数据不会完全落在直线上，预测只是近似（OpenStax，12.3）。估计窗口止于 t = -21，与事件窗口之间留出 t = -20 至 -2 的空档，以降低预期泄漏进入参数估计的可能。估计窗口和事件窗口都应在看到事件结果之前按事先设定的规则选取；事后调整窗口等于多次尝试，会抬高显著性。假设估计窗口不受事件影响、残差独立同分布、事件日不聚集。MacKinlay（1997）的摘要逐字写道："The goal of an event study is to measure the effects of an economic event on the value of firms."，又把方法的前提写成"Event study methods exploit the fact that, given rationality in the marketplace, the effects of an event will be reflected immediately in security prices."，并自称描述了事件研究方法"including some of the potential complications"[1]。本站只取回 RePEc/IDEAS 索引页所载摘要，该页标注全文访问限于 AEA 会员，所以这三处归属止于摘要表述，不扩展到刊内论证。

## 结果

平均 CAR 为 1.9%，横截面标准差 2.5%，t = 4.8；25%（10/40）的公司 CAR 为负。40 家公司共享同一事件日，横截面独立性并不成立，所以这个 t 值按稳健性一节只作上界理解。注入效应为 1.5%，实测均值高出 0.4 个百分点，约合 1.0 个实测标准误（0.40 个百分点），落在抽样误差之内。理论上的三日 CAR 标准差是 √3 × 1.2% = 2.1%，实测 2.5% 更大，因为每家公司的 α̂、β̂ 由 100 个交易日估出，参数估计误差本身也进了 CAR。对照窗口（t = −60 至 −58）在这份样本里读出 0.1%、t = 0.5：它与零无法区分，但并不恰好为零，这就是 40 家公司这一小样本的抽样噪声，而不是事件效应。

<figure>
  <svg role="img" aria-labelledby="fig-win-title fig-win-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-win-title">事件研究的时间窗安排</title>
    <desc id="fig-win-desc">一条交易日数轴从负一百二十五到正五，共一百三十一个交易日，映射到三百二十像素，每交易日二点四六一五行。数轴上方第一条深色带是估计窗，负一百二十至负二十一，一百个交易日，宽二百四十六点一五像素；紧接其右的浅色带是空窗，负二十至负二，十九个交易日，宽四十六点七七像素；再右边的金色窄带是事件窗，负一至正一，三个交易日，宽七点三八像素。数轴下方另有一条浅金窄带表示对照窗，负六十至负五十八，同为三个交易日，横向位置落在估计窗之内。图中不画累计异常收益曲线，因为逐日路径未在正文给出。</desc>
    <line x1="60" y1="122" x2="380" y2="122" stroke="var(--border)" stroke-width="2"></line>
    <rect x="71.08" y="96" width="246.15" height="24" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="317.23" y="96" width="46.77" height="24" fill="var(--accent)" opacity="0.22"></rect>
    <rect x="364" y="96" width="7.38" height="24" fill="var(--gold)"></rect>
    <rect x="218.77" y="142" width="7.38" height="16" fill="var(--gold)" opacity="0.45"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="18">交易日数轴（每 1 日 = 2.4615 像素）</text>
      <text x="150" y="112">估计窗 100 日</text>
      <text x="322" y="112">空窗</text>
      <text x="286" y="88" font-size="10">事件窗 −1 至 +1</text>
      <text x="230" y="155" font-size="10">对照窗 −60 至 −58</text>
      <text x="66" y="136" font-size="10">−120</text>
      <text x="310" y="136" font-size="10">−21</text>
      <text x="364" y="136" font-size="10">0</text>
      <text x="374" y="136" font-size="10">+5</text>
      <text x="60" y="180" font-size="10">事件日注入 +1.5% ⇒ 平均 CAR 1.9%、横截面 SD 2.5%、t = 4.8</text>
      <text x="60" y="197" font-size="10">对照窗口实测 +0.1%（t = 0.5）；10/40 家公司事件窗 CAR 为负</text>
    </g>
  </svg>
  <figcaption>图 1：教学假设的事件研究窗口布局，数轴按注明比例绘制——131 个交易日映射到 320 像素，每 1 交易日 2.4615 像素。估计窗 t = −120 至 −21 共 100 日（宽 246.15 像素），空窗 −20 至 −2 共 19 日（46.77 像素），事件窗 −1 至 +1 共 3 日（金色窄带，7.38 像素）。数轴下方的浅金带是对照窗 t = −60 至 −58，同样 3 日，横向落在估计窗之内。实跑给出平均 CAR 1.9%、横截面标准差 2.5%、t = 4.8，对照窗口 0.1%（t = 0.5）。图中不画逐日累计曲线，因为该路径未在正文给出，画出来就是虚构。</figcaption>
</figure>

## 图解：1.9% 的误差棒

<figure id="figure-event-ci">
  <svg role="img" aria-labelledby="fig-event-ci-title fig-event-ci-desc" viewBox="0 0 380 300" width="100%">
    <title id="fig-event-ci-title">平均 CAR 1.9% 的 95% 区间与注入效应 1.5% 的位置</title>
    <desc id="fig-event-ci-desc">数轴从负一到三：注入效应 1.5 在 225 像素处，实测均值 1.9 在 253 像素处，误差棒从 1.12 到 2.68；1.5 落在区间内，零在区间外。</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">1.9% 的误差棒有多宽</text>
    <text x="20" y="42" font-size="9.5" fill="var(--muted)" font-family="inherit">40 家假设公司｜三日 CAR｜市场模型</text>
    <text x="225" y="76" font-size="9.5" font-weight="600" fill="var(--gold)" text-anchor="middle" font-family="inherit">注入 1.5%</text>
    <text x="263" y="108" font-size="10" font-weight="650" fill="var(--text)" text-anchor="start" font-family="inherit">实测 1.9%</text>
    <line x1="225" y1="84" x2="225" y2="190" stroke="var(--gold)" stroke-width="1.5"/>
    <rect x="198" y="125" width="110" height="20" fill="var(--accent)" opacity="0.12"/>
    <line x1="198" y1="135" x2="308" y2="135" stroke="var(--accent)" stroke-width="1.5"/>
    <line x1="198" y1="129" x2="198" y2="141" stroke="var(--accent)" stroke-width="1.5"/>
    <line x1="308" y1="129" x2="308" y2="141" stroke="var(--accent)" stroke-width="1.5"/>
    <circle cx="253" cy="135" r="4" fill="var(--accent)"/>
    <text x="236" y="160" font-size="9" fill="var(--secondary)" text-anchor="start" font-family="inherit">95% 区间 ≈ 1.12–2.68</text>
    <line x1="50" y1="190" x2="330" y2="190" stroke="var(--border)" stroke-width="1.5"/>
    <line x1="120" y1="84" x2="120" y2="190" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 4"/>
    <g fill="var(--muted)" font-size="9" text-anchor="middle" font-family="inherit">
      <text x="50" y="208">−1%</text>
      <text x="120" y="208">0</text>
      <text x="190" y="208">1%</text>
      <text x="260" y="208">2%</text>
      <text x="330" y="208">3%</text>
    </g>
    <text x="40" y="230" font-size="9.5" fill="var(--accent)" font-family="inherit">对 0：t = 4.8，区间不跨 0</text>
    <text x="40" y="248" font-size="9.2" fill="var(--muted)" font-family="inherit">与 1.5 的差：0.4 个百分点 ≈ 1 个标准误，落在区间内</text>
    <text x="40" y="270" font-size="9" fill="var(--muted)" font-family="inherit">误差棒按 1.96×0.40 正态近似；40 家共享同一事件日，</text>
    <text x="40" y="286" font-size="9" fill="var(--muted)" font-family="inherit">t 值只作上界理解，不能当成独立样本的精确显著性。</text>
  </svg>
  <figcaption>图 2：平均 CAR 1.9%、实测标准误 0.40 个百分点，按 ±1.96×0.40 的正态近似给出约 1.12–2.68 的 95% 区间。注入效应 1.5% 落在区间内，说明 1.9 与 1.5 的 0.4 个百分点差在抽样误差内；零在区间外，t=4.8 只是对零的粗略上界。40 家公司同一天，横截面独立性不成立。；样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 稳健性

- 改用市场调整模型，或加入规模、价值等因子，点估计会变化；应同时报告基准模型与替代基准。
- 事件日聚集时，横截面 t 会高估显著性，应按日聚合并使用聚类稳健标准误；本模拟 40 家公司集中在同一事件日，横截面独立性在构造上就不成立，单日也给不出按日聚合所需的自由度。
- 对照窗口取在估计窗口之内，它的"无注入"是构造性的，因此只能演示"检验不会凭空造出显著性"，不是独立的经验安慰剂；要当作后者，需要一段既不参与拟合也不参与事件计量的区间。
- 市场模型是否充分要靠残差判断，单一拟合统计量不能替代验证（NIST/SEMATECH，4.4.4）；残差的函数形式误设、异方差和相关都会改变标准误。
- 检查 CAR 分布与离群公司，避免均值由少数公司驱动，并报告事件日是否有信息泄露。

## 局限

模拟只有一个干净事件日；真实事件存在日期不确定、信息泄露、同期其他消息和交易成本。市场模型可能遗漏风险因子，40 家公司的小样本使 t 值依赖近似正态。结果描述平均异常收益，不解释机制，也不等于因果。

## 复现

1. 用固定种子生成 131 个交易日的市场收益和 40 家公司的收益。
2. 对每家公司在估计窗口（100 个交易日）用最小二乘拟合 α̂、β̂。
3. 在事件窗口 t = −1 至 +1 计算 AR 与 CAR。
4. 计算横截面均值、标准差、标准误和 t 值。
5. 在 t = −60 至 −58 的三日窗口重复第 3、4 步作为对照。

正文全部数值由 `scripts/simulate-event-study.mjs` 一次实跑产生：不带参数打印模型参数与结果，`--selftest` 断言结构与 200 次重复的校准，`--check` 把本文表格与实跑值逐条比对。

```text
seed = 20261032; firms = 40; days t = -125..+5 (131)
beta = 1.0 + N(0,0.2); alpha = N(0,0.001)
r[i,t] = alpha + beta*rm[t] + N(0,0.012)
rm[t] = N(0.006,0.04)
event day 0: +0.015
estimation: t = -120..-21 (OLS per firm)
event CAR: t = -1..+1; control CAR: t = -60..-58
```

## 结论强度

模拟中事件窗口存在显著为正的异常收益；对照窗口在这份样本里读出 0.1%（t = 0.5），与零不可区分但并不恰好为零，因此它支持的是"检验不会凭空造出显著性"，而不是"无事件窗口一定等于零"。单一事件、40 家公司和三日窗口不足以推断真实公告的市场反应，也不能把平均 CAR 解释为因果机制。

<!-- kp-supplement:start -->
## 知识点精读

### 收益

**定义**：收益是资产价格或价值的变化率，简单收益是期末减期初除以期初，对数收益是价格对数差。

**机制**：简单收益可跨资产加权，对数收益可时间相加；分红、拆股和费用需纳入，频率影响年化。

**例子**：例如价格从 100 到 110，简单收益 10%，对数收益约 9.53%。

**边界**：收益不是价格；不同频率不可直接平均，简单与对数收益在大幅变动时差异大，复权和现金流处理错误会产生虚假收益。

### 复权

**定义**：复权是调整历史价格以反映拆股、分红、配股等公司行为，使收益序列连续可比。

**机制**：前复权把历史价格按当前基准调整，后复权保持历史基准；分红调整把股息加入或调整价格。

**例子**：例如 2 拆 1 后价格减半，复权后历史价格也减半，避免虚假下跌。

**边界**：复权不是真实成交价；前复权和后复权数值不同，分红税和配股规则影响调整，复权方法不一致会导致回测和比较错误。

### 总回报

**定义**：总回报是价格变化加分红、利息和票息再投资后的总收益，反映投资者实际持有回报。

**机制**：总回报指数假设现金流再投资；价格回报忽略分红，净回报扣除税费，币种和费用也影响。

**例子**：例如股票分红 2%、价格上涨 5%，总回报约 7%（再投资时略高）。

**边界**：总回报不是价格回报；再投资假设、税费和汇率会改变，分红时点和 withholding 也影响，比较高分红资产必须用总回报。

### 基准

**定义**：基准是评价策略的参照，可是市场指数、同业组、负债或现金，需与策略范围和风险匹配。

**机制**：基准影响超额收益、归因和激励；币种、费用和再平衡口径必须一致。

**例子**：例如中国股票策略用沪深 300 总回报指数，而非价格指数。

**边界**：基准不是越低越好；不匹配会制造虚假 alpha，基准成分和权重变化也会影响比较，生存偏差和费用常被忽略。

### 换月

**定义**：换月是把临近到期期货合约平仓并转入远月，构建连续价格序列时需处理换月跳跃。

**机制**：换月收益取决于曲线结构；连续合约有拼接、比率和 Panamax 等方法，不同方法产生不同历史收益。

**例子**：例如原油期货每月换月，远月升水时多头展期承担成本。

**边界**：换月不是无成本；曲线、流动性和交割规则造成展期损益，连续合约方法可夸大或掩盖收益，回测必须说明换月规则。

### 交易日历

**定义**：交易日历定义市场开市、闭市、半日和节假日，影响数据对齐、收益计算和回测。

**机制**：不同市场日历、时区和结算周期造成缺口；跨市场策略需对齐时间戳，避免错位和虚假收益。

**例子**：例如中美节假日不同，跨市场组合在同一天可能只有一方有价格。

**边界**：日历不是背景；缺失日、半日和时区错误会产生虚假波动和前视，数据供应商日历也可能过时，必须显式处理。

### 事件和组合数据

**定义**：事件数据记录公司行为、财报、并购、分红、拆股和退市，组合数据记录持仓、权重和交易。

**机制**：事件数据用于复权、因子和回测；组合数据用于归因、风险和容量，时点和版本决定正确性。

**例子**：例如并购完成改变流通股和指数成分，退市会造成幸存者偏差。

**边界**：事件不是公告日就等于生效日；生效、除权和支付时点不同，组合数据也可能滞后或重叠，处理错误会产生前视和虚假收益。
### 数据与制度核对：事件研究

把“事件研究”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“异常收益”时尤其要写明基期和折算方法。

第三是制度边界。市场模型在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：事件研究

学习“事件研究”最容易停在定义。真正要练的是把它和“异常收益”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“市场模型”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，事件研究的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，异常收益的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“事件研究”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“异常收益”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：事件研究

1. 用一句话说明“事件研究”的分子、分母和单位，再说明它与“异常收益”不是同一个指标。
2. 给出一个“市场模型”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->


### 知识点逐项互查（RES-M10）

本模块登记了 7 个知识点：收益、复权、总回报、基准、换月、交易日历、事件和组合数据。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 收益（关联主文：RES-019、RES-030）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 复权（关联主文：RES-019、RES-030）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 总回报（关联主文：RES-019、RES-030）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 基准（关联主文：RES-019、RES-030）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 换月（关联主文：RES-019、RES-030）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 交易日历（关联主文：RES-019、RES-030）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 事件和组合数据（关联主文：RES-019、RES-030）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：事件窗口与泄漏：公告日、漂移与安慰剂（RES-042）、FDA 批准事件研究：窗口与泄漏（RES-047）、事件研究：异常收益、估计窗口与泄漏（RES-071）。
- 必需先修：线性回归入门（RES-013）。
- 相关与推荐阅读：协方差与相关性（RES-010）、线性回归入门（RES-013）、可复现研究流程（RES-008）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">事件研究基础：机制链</title>
    <desc id="fig-batch-chain-desc">事件研究基础 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">事件研究基础：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用市场模型扣除正常收</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">益后，40 家假设公司…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用市场模型扣除正常</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收益后，40</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">家假设公司的三日平</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">均累计异常收益为</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1.9%，t 值为…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：40</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">家假设公司在同一事件…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：40</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">家假设公司在同一事</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">件日发布消息，事件</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">能否带来异常收益？</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本文用市场模型估计…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 | |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">--- | ---: | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 公司数 | 40 |</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 频率与单位 |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">日频（交易日）；收益…</text>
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
  <figcaption>图 3：事件研究基础的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">事件研究基础：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">事件研究基础：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">模拟只有一个干净事件日；真实事件</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">存在日期不确定、信息泄露、同期其</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">他消息和交易成本。市场模型可能遗</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">漏风险因子，40 家公司的小样本使…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：线性回归入门（RES-013）</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：事件研究基础的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">事件研究基础：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">事件研究基础：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用市场模型扣除正常收益后</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，40 家假设公司的三日平…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">模拟只有一个干净事件日；</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">真实事件存在日期不确定、…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：线性回归入门（RES-013）。</text>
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
  <figcaption>图 5：事件研究基础的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 估计窗口为什么不能包含事件窗口？
2. CAR 显著是否等于事件导致收益变化？
3. 事件日聚集为什么会高估 t 值？
4. 用 100 字说明《事件研究基础》里的核心指标，必须写出分母和单位。
5. 把“事件研究”与“异常收益”各写成一个可观察变量，并指出二者的时间差。
6. 给“市场模型”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《事件研究基础》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《事件研究基础》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《事件研究基础》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **回源核对。** 回到来源[1]《Event Studies in Economics and Finance》，找出正文关于“事件研究”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《事件研究基础》中哪一个结论需要重写。
11. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“事件研究”的常见误读，用一个反例或数量级估算说明它为什么不成立。
12. **来源复核（高阶）。** 在《事件研究基础》中，核心来源[1]《Event Studies in Economics and Finance》（Journal of Economic Literature, 35(1),…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：线性回归入门（RES-013）。请结合《事件研究基础》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 事件会污染 α、β 的估计，使部分异常收益被吸收进正常收益。

**2.** 不等于。可能有同期其他消息、选择问题或模型误设；需要对照窗口、替代基准和稳健标准误。

**3.** 同一天的公司收益相关，横截面独立性假设失效，标准误被低估，t 值偏大。

**12.** 参考答案：来源[1]为 Journal of Economic Literature, 35(1), 13-39 的《Event Studies in Economics and Finance》（https://ideas.repec.org/a/aea/jeclit/v35y1997i1p13-39.html，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：线性回归入门（RES-013）。结合本文的核心内容：例子：例如价格从 100 到 110，简单收益 10%，对数收益约 9.53%。 作答时还应写出边界或反例：例子：例如价格从 100 到 110，简单收益 10%，对数收益约 9.53%。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-019-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Journal of Economic Literature, 35(1), 13-39 | 目的、前提与方法范围三处主张由该页摘要逐字承载："The goal of an event study is to measure the effects of an economic event on the value of firms."；"Event study methods exploit the fact that, given rationality in the marketplace, the effects of an event will be reflected immediately in security prices."；"In this paper event study methods are described including some of the potential complications. An example is included to illustrate the approach."。取证方式：curl 返回 200 取回 IDEAS 记录页，剥标签后的摘要文本与两条独立提问的 WebFetch 路径互校一致。同页逐字标注 "Download Restriction: Access to full text is restricted to AEA members."，全文未在本环境取回，故正文的三处归属只到摘要表述，不扩展到刊内论证。对照窗口日期、模拟区间与注入幅度不是该来源的主张，属本文自定义的教学模型设定（由仓内生成器产生）。 |
| [2] OpenStax, Rice University | 最小二乘直线用于由 x 预测 y；数据通常不会完全落在直线上，预测只是近似。 |
| [3] National Institute of Standards and Technology | 高 R² 不保证模型拟合良好；残差分析是模型验证的主要工具，可检查函数形式、异方差和非独立误差。 |
| [4] World Bank | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Educational attainment, at least completed primary, population 25+ years, female (%) (cumulative)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Educational attainment, at least completed primary, population 25+ years, male (%) (cumulative)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Educational attainment, at least completed primary, population 25+ years, total (%) (cumulative)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Educational attainment, at least completed lower secondary, population 25+, female (%) (cumulative)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. MacKinlay, A. Craig. “Event Studies in Economics and Finance.” *Journal of Economic Literature* 35, no. 1 (1997): 13–39. License unknown；本站取回的是 RePEc/IDEAS 索引页所载摘要，页内标注全文访问限于 AEA 会员，因此归属只到摘要表述。 <https://ideas.repec.org/a/aea/jeclit/v35y1997i1p13-39.html>（访问日期：2026-11-03）
2. OpenStax. *Introductory Statistics 2e*, “12.3 The Regression Equation.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-3-the-regression-equation>（访问日期：2026-10-30）
3. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “4.4.4 How can I tell if a model fits my data?” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Educational attainment, at least completed primary, population 25+ years, female (%) (cumulative) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.PRM.CUAT.FE.ZS>（访问日期：2026-12-19）
8. World Bank. *Educational attainment, at least completed primary, population 25+ years, male (%) (cumulative) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.PRM.CUAT.MA.ZS>（访问日期：2026-12-19）
9. World Bank. *Educational attainment, at least completed primary, population 25+ years, total (%) (cumulative) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.PRM.CUAT.ZS>（访问日期：2026-12-19）
10. World Bank. *Educational attainment, at least completed lower secondary, population 25+, female (%) (cumulative) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.CUAT.LO.FE.ZS>（访问日期：2026-12-19）
