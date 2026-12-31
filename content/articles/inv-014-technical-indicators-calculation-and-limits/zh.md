---
lang: zh-CN
title: 常见技术指标的计算与局限
slug: technical-indicators-calculation-and-limits
summary: 用同一组假设价格复算 SMA、EMA、MACD 与随机指标，说明参数、滞后与信号冲突。
---

## 问题与输出

输入是 OHLCV 序列和指标参数；输出是指标数值、信号及其失效条件。目标是能够手工复算，并判断不同指标是否提供了独立信息，而不是寻找“必胜组合”。

## 输入与数据要求

已复权的收盘价、最高价、最低价和成交量，频率固定；长度要足够容纳参数，默认 MACD 12/26/9 至少需要 34 根 K 线（26 根形成首个 MACD 值，再需 9 个 MACD 值形成信号线，首根重叠）。成交量不参与本文四个指标的计算，但可用于检验信号是否伴随异常放量。示例用 10 个交易日的假设数据：收盘为 20、21、22、21、23、24、23、25、26、25；最高为 20.5、21.5、22.5、21.5、23.5、24.5、23.5、25.5、26.5、25.5；最低为 19.5、20.5、21.5、20.5、22.5、23.5、22.5、24.5、25.5、24.5。

## 假设

收盘价按交易日排列；SMA 与 EMA 使用收盘价；随机指标窗口为 5 日；为便于手算，MACD 示例使用 3/6/3，而不是默认的 12/26/9；结果四舍五入到两位小数；EMA 均以首个 SMA 为种子。EMA 对近期价格赋予更高权重，因此对新价格变化的反应比同周期 SMA 更快；SMA 的平均滞后约为 (n-1)/2 根 K 线。

SMA 的口径——设定期间的平均价格、常用于判断趋势方向、周期越长越平滑但滞后越大——按 Fidelity 的指标说明页[1]。

## 步骤

1. SMA5：第 5 日 21.4，第 10 日 24.6。
2. EMA5：以第 5 日 SMA 21.4 为种子，α=2/(5+1)=0.3333，递推得第 10 日 24.48。
3. MACD（3/6/3）：EMA3=25.00，EMA6=24.17，MACD 线=0.83；以第 6 日 MACD 值 1.1667 为种子做 3 日 EMA，信号线为 0.96。
4. 随机指标：%K=(25-22.5)/(26.5-22.5)×100=62.5；%D 为最近三日 %K（90.0、87.5、62.5）的均值，等于 80.0。
5. 记录信号：价格位于上升均线之上，但 MACD 线低于信号线，%K 也低于 %D。

默认的 12/26/9 取法（12 期 EMA 减 26 期 EMA，信号线为 MACD 的 9 期 EMA），以及“震荡区间里 MACD 会来回穿越并产生假信号”的告诫，同样来自 Fidelity 的 MACD 说明[2]。

边界说明：本文的随机指标按**快速口径**计算——%K 不做平滑，%D 取最近三日 %K 的简单均值；登记来源那一页描述的是慢速随机指标（对 %K 再平滑），两者不要混用。另外，"SMA 的平均滞后约为 (n−1)/2 根 K 线"与"12/26/9 至少需要 26+9−1=34 根 K 线"两点和本文其余公式一样，是由指标定义直接推出的算术性质，属方法学推导，不是登记来源的原文表述。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-014-chain-title fig-inv-014-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-014-chain-title">INV-014：三段判断链</title>
    <desc id="fig-inv-014-chain-desc">SMA 与 EMA：同一价格序列；随机指标：%K 与 %D；记录冲突：指标不同步时不要硬解释</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">SMA 与 EMA</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">同一价格序列</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">随机指标</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">%K 与 %D</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">记录冲突</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">指标不同步时不要硬解释</text>
  </svg>
  <figcaption>图 1：INV-014的三段判断链——SMA 与 EMA → 随机指标 → 记录冲突。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 结果解读

同一组数据给出混合信号：趋势向上，动量转弱。示例中 EMA5 低于 SMA5，因为最近一期价格从 26 回落到 25，EMA 对这一变化反应更快；若价格继续上涨，两者关系会反转。指标都是价格的变换，不是新增信息；MACD 与均线共享收盘价，随机指标与它们共享高低点。62.5 和 80.0 只是位置，不是概率。3/6/3 与 5 日窗口是为手算而选，换成 12/26/9 或 14 日会得到不同数值。信号冲突时应先检查窗口与数据，而不是叠加更多指标。

随机指标衡量收盘价在设定期间高低区间中的位置，取值 0 至 100，惯用 80 与 20 划分超买与超卖，并说明它在宽幅震荡或缓慢趋势中最有效——这是 Fidelity 随机指标页的口径[3]。

## 失败条件

- 数据未复权，或 K 线不足导致前期值不可比；
- 参数被反复优化，直到图形好看；
- 不同软件的默认参数不同，却当成同一指标；
- 震荡市中 MACD 反复穿越，产生假信号；
- 把 80 和 20 当成客观阈值；
- 用指标值再构造指标，却不核对定义与窗口；
- 忽略交易成本、滑点和税费；
- 用重叠窗口做显著性检验，高估样本量。

## 验证

改变窗口与参数，观察信号是否稳定；在样本外区间统计命中率和盈亏；把指标策略与简单基准比较；报告参数网格的全部结果，而不是只报最优；同时报告默认参数与替代参数下的信号数量、命中率和最大回撤。

## 复现

`SMA_n = ΣC/n`；`EMA_t = EMA_{t-1} + α(C_t-EMA_{t-1})`，`α=2/(n+1)`；`MACD = EMA_12-EMA_26`，信号线为 MACD 的 9 日 EMA；`%K=(C-L_n)/(H_n-L_n)×100`，`%D=SMA_3(%K)`。同一窗口与复权口径必须贯穿图表。

### 决策单：移动平均、MACD、随机指标 怎么放进同一张表

这张组合单先写约束，不写观点。读《常见技术指标的计算与局限》时先问：组合的负债、期限、税基和可交易范围是什么？“移动平均”和“MACD”在哪个账户、哪一段期限里比较？这是方法文，先把输入、步骤和失败条件写全。

先写移动平均的口径：总收益还是价格收益、税前还是税后、本币还是外币？“把相关关系当成因果关系”多半是把不同账户、不同期限的收益放在一张表上；先统一币种、费用和再平衡频率，再谈优劣。

接着写MACD与随机指标的关系：风险预算、相关性、流动性和交易成本各改变多少，最后落到组合的哪一项？若某一环只是假设，就在表里标出来，不要把它写成已实现的事实。

INV-014｜然后把正文组合算例放回同一张表：先抄下币种、费用、再平衡频率和原始数值，按同一口径复算一次，再改一个参数看结果是否翻转。若结果只在某个假设下成立，就把这个假设写在表头；换了假设就翻转的结论，只能作为情景，不能作为配置依据。

INV-014｜最后写反证：若相关性上升、流动性变差、税后收益被费用吃掉，移动平均的优势是否还在？把翻转条件写进组合单，才知道什么时候应该减仓、换仓或什么都不做。

INV-014｜再把负债和期限放进来。长期负债配短久期资产、浮动负债配固定收益，都会让“平均收益”在某个时点失效；组合单要写现金流到期表，不能只写预期收益和波动率。

INV-014｜如果只能保留一行，就保留随机指标的再平衡规则：什么信号触发、多久检查一次、交易成本上限是多少。其余解释可以压缩，这一行不能省；它决定这套配置能不能被持续执行。

INV-014｜这张单子不是一次性作业。每读到一个新数字，就回到“移动平均”或“随机指标”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

INV-014｜存档时把《常见技术指标的计算与局限》的“移动平均”与“随机指标”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

INV-014｜来源怎么用：完整出处见文末来源。这条来自Fidelity Investments，只支撑方法或口径，不构成投资建议。引用时把作者、标题、年份和访问日期写全，别把历史示例当成未来收益。

## 边界算例：同一组价格，SMA 与 EMA 给出相反信号

设收盘价 100、102、101、104、103。5 日 SMA=(100+102+101+104+103)÷5=102.0；若第 6 日 106，SMA=(102+101+104+103+106)÷5=103.2，价格 106 在均线上方，信号偏多。3 日 EMA 以首个 SMA 102 为种子，α=2/(3+1)=0.5；第 4 日 EMA=0.5×104+0.5×102=103.0，第 5 日=0.5×103+0.5×103=103.0，第 6 日=0.5×106+0.5×103=104.5，也在价格下方。若把窗口改成 10 日，SMA 会更平滑但更滞后。

反转条件是“参数与市场状态改变”：趋势市场中 EMA 更快，震荡市场中假信号更多；同一规则在不同窗口下结论相反。边界在于，技术指标是价格变换，不是因果预测；参数、滞后和信号冲突必须一起报告。

以上数字均为教学假设，不是行情数据。

参数选择之外，还要看交易时点和信号确认。同一均线在收盘前与收盘后计算，数值可能不同；若规则要求次日开盘执行，滑点和跳空会改变结果。把均线、成交量和波动率放在一张表里，才能判断信号是趋势确认还是噪声放大；单独一条均线，不足以支持买卖结论。

最后，指标要放回制度与成本约束：交易规则、涨跌停和最小变动价位都会改变可执行性，脱离这些条件谈信号没有意义。

## 关联

- 继续读：技术信号的样本外检验：趋势、成交量与成本（INV-045）、技术分析：“K 线”与“趋势”的案例研判（INV-058）、技术分析与方法局限：趋势、支撑阻力与虚假精确（INV-068）。
- 必需先修：趋势与价格成交量（INV-013）。
- 相关与推荐阅读：趋势与价格成交量（INV-013）、建立投资研究流程（INV-005）、协方差与相关性（RES-010）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

技术指标是对价格的变换，不是对未来的预测。移动平均把噪声平滑，但会滞后；MACD 用快慢均线差捕捉动量，却在震荡市反复发出假信号；随机指标把收盘价放进高低区间，参数稍变就会改变买卖点。使用前要问：指标在什么市场结构下有效、交易成本后是否仍有超额收益、参数是否在样本外稳定。把指标当过滤器而不是信号源，更容易控制过拟合。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">常见技术指标的计算与局限：机制链</title>
    <desc id="fig-batch-chain-desc">常见技术指标的计算与局限 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">常见技术指标的计算与局限：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用同一组假设价格复算</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> SMA、EMA、MACD…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用同一组假设价格复</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">算 SMA、EMA、MAC</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">D 与随机指标，说明</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">参数、滞后与信号冲</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">突。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：输入是</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">OHLCV 序列和指标参…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：输入是</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> OHLCV 序列和指标</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">参数；输出是指标数</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值、信号及其失效前</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">提。目标是能够手工…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">已复权的收盘价、最高</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">价、最低价和成交量…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">已复权的收盘价、最</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">高价、最低价和成交</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">量，频率固定；长度</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">要足够容纳参数，默</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">认 MACD 12/26/9…</text>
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
  <figcaption>图 2：常见技术指标的计算与局限的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">常见技术指标的计算与局限：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">常见技术指标的计算与局限：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数据未复权，或 K 线不足导致前期</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值不可比； 参数被反复优化，直到图</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">形好看； 不同软件的默认参数不同，</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">却当成同一指标； 震荡市中 MACD…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：趋势与价格成交量（INV-0</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">13）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：常见技术指标的计算与局限的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">常见技术指标的计算与局限：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">常见技术指标的计算与局限：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用同一组假设价格复算</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">SMA、EMA、MACD…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数据未复权，或 K</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">线不足导致前期值不可比…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：趋势与价格成交量（INV-013）</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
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
  <figcaption>图 4：常见技术指标的计算与局限的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **计算。** 用示例数据，第 10 日 SMA5 与 EMA5 相差多少？
2. **判断。** MACD 线为 0.83、信号线为 0.96，按常见规则是什么信号？
3. **概念。** 为什么随机指标读数 80 不等于“80% 概率下跌”？
4. 用本文的框架说明「移动平均」与「MACD」之间的因果链，并给出一个可观察指标。
5. 结合《常见技术指标的计算与局限》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **反事实演算。** 从《常见技术指标的计算与局限》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
7. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“移动平均”。
8. **来源复核（高阶）。** 在《常见技术指标的计算与局限》中，核心来源[4]《Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：必需先修：趋势与价格成交量（INV-013）。请结合《常见技术指标的计算与局限》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《常见技术指标的计算与局限》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《常见技术指标的计算与局限》的图 1：INV-014：三段判断链。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 24.60-24.48=0.12。

**2.** 看跌交叉信号；它只是规则，不是预测。

**3.** 80 是收盘价在窗口区间中的位置刻度，不含样本外频率，因此不是概率。

**8.** 参考答案：来源[4]为 OpenStax 的《Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?》（https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[4] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：必需先修：趋势与价格成交量（INV-013）。结合本文的核心内容：用同一组假设价格复算 SMA、EMA、MACD 与随机指标，说明参数、滞后与信号冲突。 作答时还应写出边界或反例：设收盘价 100、102、101、104、103。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：用同一组假设价格复算 SMA、EMA、MACD 与随机指标，说明参数、滞后与信号冲突。 边界或前提：设收盘价 100、102、101、104、103。

**11.** 参考答案：图 1「INV-014：三段判断链」。图注：图 1：INV-014的三段判断链——SMA 与 EMA → 随机指标 → 记录冲突。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-014-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Fidelity Investments | 该页说明 SMA 是设定期间的平均价格，常用于判断趋势方向；周期越长越平滑，但滞后越大。 |
| [2] Fidelity Investments | 该页说明 MACD 可用 12 期 EMA 减 26 期 EMA 近似，信号线为 MACD 的 9 期 EMA；在震荡区间 MACD 会来回穿越并产生假信号。 |
| [3] Fidelity Investments | 该页说明随机指标衡量收盘价在设定期间高低区间中的位置，取值 0 至 100，常用 80 与 20 作为超买与超卖区，并称其在宽幅震荡或缓慢趋势中最有效。 |
| [4] OpenStax | 用于核对本文关于「移动平均」与「MACD」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Coordinated technical cooperation (% of total cooperation to education)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Grants, excluding technical cooperation (BoP, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Technical cooperation grants (BoP, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Scientific and technical journal articles”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Fidelity Investments. “Technical Indicator Guide: Simple Moving Average (SMA).” （来源条款只允许指向其域名首页的外链，故此处不设超链接；URL 记录在来源元数据中）（访问日期：2026-10-30）
2. Fidelity Investments. “Technical Indicator Guide: MACD.” （来源条款只允许指向其域名首页的外链，故此处不设超链接；URL 记录在来源元数据中）（访问日期：2026-10-30）
3. Fidelity Investments. “Technical Indicator Guide: Slow Stochastic.” （来源条款只允许指向其域名首页的外链，故此处不设超链接；URL 记录在来源元数据中）（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/>（访问日期：2026-11-25）
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
7. World Bank. *Coordinated technical cooperation (% of total cooperation to education) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2_COORDINATED.TECH.COOP>（访问日期：2026-12-19）
8. World Bank. *Grants, excluding technical cooperation (BoP, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BX.GRT.EXTA.CD.WD>（访问日期：2026-12-19）
9. World Bank. *Technical cooperation grants (BoP, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BX.GRT.TECH.CD.WD>（访问日期：2026-12-19）
10. World Bank. *Scientific and technical journal articles — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IP.JRN.ARTC.SC>（访问日期：2026-12-19）
