---
lang: zh-CN
title: 增长核算：资本深化、人力资本与 TFP
slug: growth-accounting-capital-deepening-and-tfp
summary: >-
  增长核算把产出增长拆成资本、劳动、人力资本和全要素生产率四块。它能回答“增长主要来自多投入，还是来自更高效地使用投入”，但不能把 TFP
  残差直接当成技术进步；测量误差、利用率、配置和租金都会混在里面。
---


> 读完这一篇，你能用增长核算式分解一个经济体的产出增长，判断资本深化和 TFP 各自贡献多少，并说明为什么“TFP 上升”不是一句可以随便下的结论。

## 定义

**增长核算**（growth accounting）把产出增长分解为各投入要素的贡献和一个残差项。**资本深化**（capital deepening）指每个劳动者拥有的资本增加。**人力资本**（human capital）指劳动者的教育、技能和健康。**全要素生产率**（total factor productivity, TFP）是产出增长中不能被 measured inputs 解释的部分，常被称为“残差”。

TFP 不是“技术”的同义词。它包含技术变化，也包含组织改进、规模效应、资源配置、产能利用率、测量误差和未观测投入[1]。

## 直觉

假设一个经济体产出增长 5%，资本存量增长 6%，劳动投入增长 1%，资本报酬份额为 0.4。资本贡献是 `0.4 × 6% = 2.4%`，劳动贡献是 `0.6 × 1% = 0.6%`，两者合计 3.0%。剩下的 2.0% 就是 TFP 贡献。

这 2.0% 可能来自更好的设备、更好的管理、劳动力从低生产率部门转移到高生产率部门，也可能只是因为资本利用率从低谷回升，或统计口径改变。增长核算给出的是“来源清单”，不是“因果判决”。

## 正式表达

在简单形式下，产出增长 `g_Y` 可以写成：

`g_Y = α g_K + (1 − α) g_L + g_A`

其中 `α` 是资本报酬份额，`g_K` 是资本增长，`g_L` 是劳动增长，`g_A` 是 TFP 增长。

加入人力资本后：

`g_Y = α g_K + β g_H + (1 − α − β) g_L + g_A`

其中 `g_H` 是人力资本增长，`β` 是人力资本报酬份额。若把每个劳动者的产出写成 `y = Y/L`、资本写成 `k = K/L`，则：

`g_y = α g_k + g_A`

这就是“资本深化”的核算形式：人均产出增长等于资本深化贡献加 TFP 贡献。

## 适用条件

1. **要素份额要能解释成本。** `α` 和 `β` 通常来自国民收入中劳动和资本的报酬份额；自雇收入、隐性租金和折旧处理会改变份额[2]。
2. **投入和产出要同口径。** 资本存量、劳动小时、人力资本质量和产出增加值要覆盖同一部门与时期。
3. **TFP 是残差，不是直接观测。** 未观测投入、测量误差、产能利用率变化都会进入残差[1]。
4. **短期波动要区分利用率。** 衰退期劳动和资本闲置，TFP 可能被低估；复苏期利用率回升，TFP 可能被高估。
5. **不能把核算当因果。** 资本贡献高不等于资本“导致”增长；投资、技术和制度可能同时变化。

## 研究问题

增长核算回答一个可计算的问题：一段时期产出增长中，多少来自资本积累、多少来自劳动和人力资本、多少来自不能由投入解释的 TFP 残差。它不回答“TFP 为什么变化”，后者需要增长理论、制度分析和因果识别。

## 输入与数据要求

需要同一部门、同一期间的产出增加值、资本存量、劳动小时、人力资本指标和要素报酬份额。产出与投入都要做价格调整；资本存量要说明折旧方法；劳动要区分人数与小时；人力资本要说明教育年限、质量或技能口径。数据来源和基期不同，核算结果不能直接比较[2]。

## 假设

标准核算假定要素按边际产品获得报酬、技术短期稳定、残差与投入不高度相关。若存在垄断、补贴、外部性、隐性资本或未观测劳动，要素份额会偏离边际贡献，TFP 残差也会吸收这些因素。核算结果是“在给定份额和口径下的分解”，不是自然定律。

## 步骤

1. 计算产出、资本、劳动和人力资本的期间增长率。
2. 取得资本、劳动和人力资本的报酬份额，并检查份额是否稳定。
3. 用份额乘以对应增长率，得到各投入的贡献。
4. 从产出增长中减去投入贡献，得到 TFP 残差。
5. 改变份额、基期和利用率假设，做敏感性检查。

## 结果解读

TFP 贡献高，可能说明技术、组织或配置改善，也可能说明测量残差大。TFP 为负，可能是技术退步，也可能是衰退期利用率下降、资本错配或统计口径变化[1]。资本贡献高，说明资本积累多，不说明资本回报高；要结合边际资本产出和投资回报率读。

## 失败条件

要素份额剧烈变化、投入未观测、产能利用率大幅波动、数据口径改变、价格调整不一致时，核算结果会失真。把两个口径不同的经济体直接比较，也容易得出错误结论。

## 复现与验证

固定数据版本、公式、份额来源和价格基期；公开每一步中间结果；把资本份额上下调 0.05，检查 TFP 贡献排序是否翻转；与官方 TFP 估计对比时，只比较口径相同的部门与期间[1][2]。

## 例子与计算

假设两个经济体，资本份额 `α = 0.4`，劳动份额 0.6（教学假设）：

| 经济体 | 产出增长 | 资本增长 | 劳动增长 | 资本贡献 | 劳动贡献 | TFP 贡献 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 5.0% | 6.0% | 1.0% | 2.4% | 0.6% | 2.0% |
| B | 3.0% | 7.0% | 2.0% | 2.8% | 1.2% | -1.0% |

A 的增长一半以上来自 TFP；B 的资本和劳动贡献合计 4.0%，但 TFP 为 -1.0%，说明投入增加没有完全转化为产出增长。B 可能有产能利用率下降、资本配置低效、测量误差或未观测的负向冲击。不能只说“B 投资不够”；B 的投资很多，但效率在退步。

再看人均形式。若 A 的资本深化 `g_k = 4%`，`α = 0.4`，则资本深化贡献 1.6%；人均产出增长 2.4%，其中 TFP 贡献 0.8%。世界银行的人均 GDP 增长指标也是同一类“人均”口径，可用于对照，但基期和价格调整必须一致[3]。这说明 A 的人均增长更多来自资本深化，而不是 TFP。

以上数字均为教学假设，不是真实经济体数据。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-growth-waterfall-title fig-growth-waterfall-desc" viewBox="0 0 440 300" width="100%">
    <title id="fig-growth-waterfall-title">增长核算的分解机制：5% 产出增长从哪里来</title>
    <desc id="fig-growth-waterfall-desc">资本增长 6% 乘资本份额 0.4，贡献 2.4 个百分点；劳动增长 1% 乘劳动份额 0.6，贡献 0.6 个百分点；两者合计 3.0 个百分点，剩余 2.0 个百分点为 TFP。数值为教学假设。</desc>
    <line x1="58" y1="230" x2="410" y2="230" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="78" y="112" width="54" height="118" rx="4" fill="var(--accent)" opacity="0.82"></rect>
    <rect x="152" y="200" width="54" height="30" rx="4" fill="var(--accent)" opacity="0.6"></rect>
    <rect x="226" y="82" width="54" height="148" rx="4" fill="var(--gold)" opacity="0.8"></rect>
    <text x="105" y="104" text-anchor="middle" font-size="10.5" fill="var(--text)" font-family="inherit">2.4%</text>
    <text x="179" y="192" text-anchor="middle" font-size="10.5" fill="var(--text)" font-family="inherit">0.6%</text>
    <text x="253" y="74" text-anchor="middle" font-size="10.5" fill="var(--text)" font-family="inherit">2.0%</text>
    <g fill="var(--muted)" font-size="10.5" font-family="inherit" text-anchor="middle">
      <text x="105" y="248">资本</text>
      <text x="105" y="264">6% × 0.4</text>
      <text x="179" y="248">劳动</text>
      <text x="179" y="264">1% × 0.6</text>
      <text x="253" y="248">TFP</text>
      <text x="253" y="264">残差</text>
    </g>
    <text x="20" y="28" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit">产出增长 5.0% = 2.4% + 0.6% + 2.0%</text>
    <text x="310" y="154" font-size="11" fill="var(--gold)" font-family="inherit">合计 5.0%</text>
    <line x1="300" y1="168" x2="300" y2="230" stroke="var(--border)" stroke-width="1"></line>
  </svg>
  <figcaption>图 1：增长核算的分解机制。资本贡献 2.4 个百分点、劳动贡献 0.6 个百分点、TFP 残差 2.0 个百分点；教学假设，单位为百分点。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-growth-compare-title fig-growth-compare-desc" viewBox="0 0 440 300" width="100%">
    <title id="fig-growth-compare-title">A 与 B 的增长来源对照</title>
    <desc id="fig-growth-compare-desc">A 的产出增长 5.0%，其中资本 2.4、劳动 0.6、TFP 2.0 个百分点；B 的产出增长 3.0%，资本 2.8、劳动 1.2、TFP −1.0 个百分点。两条堆叠柱展示投入与效率的差异；数值为教学假设。</desc>
    <line x1="70" y1="220" x2="410" y2="220" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="108" y="112" width="70" height="108" rx="4" fill="var(--accent)" opacity="0.82"></rect>
    <rect x="108" y="193" width="70" height="27" rx="4" fill="var(--accent)" opacity="0.55"></rect>
    <rect x="108" y="84" width="70" height="28" rx="4" fill="var(--gold)" opacity="0.82"></rect>
    <rect x="274" y="94" width="70" height="126" rx="4" fill="var(--accent)" opacity="0.82"></rect>
    <rect x="274" y="166" width="70" height="54" rx="4" fill="var(--accent)" opacity="0.55"></rect>
    <rect x="274" y="220" width="70" height="45" rx="4" fill="var(--critical)" opacity="0.55"></rect>
    <g fill="var(--text)" font-size="10.5" font-family="inherit" text-anchor="middle">
      <text x="143" y="76">TFP 2.0</text>
      <text x="143" y="106">资本 2.4</text>
      <text x="143" y="188">劳动 0.6</text>
      <text x="309" y="88">资本 2.8</text>
      <text x="309" y="160">劳动 1.2</text>
      <text x="309" y="210">TFP −1.0</text>
      <text x="143" y="242">A：5.0%</text>
      <text x="309" y="242">B：3.0%</text>
    </g>
    <text x="20" y="28" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit">同样多投入，不等于同样多产出</text>
    <text x="70" y="268" font-size="10" fill="var(--muted)" font-family="inherit">堆叠柱单位：百分点；TFP 为残差；教学假设</text>
  </svg>
  <figcaption>图 2：A 与 B 的增长来源对照。A 的 TFP 贡献 2.0 个百分点，B 为 −1.0 个百分点；B 投入更多但效率下降。教学假设，单位为百分点。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-capital-depth-title fig-capital-depth-desc" viewBox="0 0 440 280" width="100%">
    <title id="fig-capital-depth-title">资本深化的边际递减机制</title>
    <desc id="fig-capital-depth-desc">横轴为人均资本，纵轴为人均产出。曲线斜率随人均资本上升而下降，说明同样一笔新增资本在较低资本存量时带来更大产出增量。曲线为教学示意，不含真实数据。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="62" y1="220" x2="400" y2="220"></line>
      <line x1="62" y1="220" x2="62" y2="44"></line>
    </g>
    <path d="M 82 180 C 140 120, 210 88, 290 72 C 340 64, 370 62, 392 61" fill="none" stroke="var(--accent)" stroke-width="2.6"></path>
    <line x1="150" y1="114" x2="150" y2="220" stroke="var(--gold)" stroke-width="1" stroke-dasharray="4 4"></line>
    <line x1="300" y1="70" x2="300" y2="220" stroke="var(--gold)" stroke-width="1" stroke-dasharray="4 4"></line>
    <text x="156" y="130" font-size="10" fill="var(--gold)" font-family="inherit">同样 +1 单位资本</text>
    <text x="156" y="146" font-size="10" fill="var(--gold)" font-family="inherit">带来较大增量</text>
    <text x="306" y="88" font-size="10" fill="var(--gold)" font-family="inherit">增量变小</text>
    <g fill="var(--muted)" font-size="10.5" font-family="inherit">
      <text x="48" y="224">0</text>
      <text x="140" y="238">k1</text>
      <text x="290" y="238">k2</text>
      <text x="340" y="258">人均资本 k</text>
      <text x="12" y="46">人均产出 y</text>
    </g>
  </svg>
  <figcaption>图 3：资本深化的边际递减机制。人均资本从 k1 增到 k2 时，同样一单位新增资本带来的产出增量变小；曲线为教学示意，不含真实数据。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-tfp-boundary-title fig-tfp-boundary-desc" viewBox="0 0 440 310" width="100%">
    <title id="fig-tfp-boundary-title">TFP 残差的适用边界</title>
    <desc id="fig-tfp-boundary-desc">TFP 残差包含至少四类内容：技术变化、组织与配置、产能利用率、测量误差与未观测投入。把残差全部写成“技术进步”会高估技术作用，也会漏掉制度和统计问题。教学示意，不是完整分解。</desc>
    <rect x="20" y="42" width="190" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="66" font-size="11" fill="var(--text)" font-family="inherit">技术变化</text>
    <text x="34" y="86" font-size="10" fill="var(--muted)" font-family="inherit">新产品、工艺、软件</text>
    <text x="34" y="102" font-size="10" fill="var(--muted)" font-family="inherit">—— 只是其中一块</text>
    <rect x="230" y="42" width="190" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="244" y="66" font-size="11" fill="var(--text)" font-family="inherit">组织与配置</text>
    <text x="244" y="86" font-size="10" fill="var(--muted)" font-family="inherit">管理、分工、要素流动</text>
    <text x="244" y="102" font-size="10" fill="var(--muted)" font-family="inherit">—— 也会进入残差</text>
    <rect x="20" y="130" width="190" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="154" font-size="11" fill="var(--text)" font-family="inherit">产能利用率</text>
    <text x="34" y="174" font-size="10" fill="var(--muted)" font-family="inherit">衰退闲置、复苏回升</text>
    <text x="34" y="190" font-size="10" fill="var(--muted)" font-family="inherit">—— 短期波动会被误读</text>
    <rect x="230" y="130" width="190" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="244" y="154" font-size="11" fill="var(--text)" font-family="inherit">测量误差</text>
    <text x="244" y="174" font-size="10" fill="var(--muted)" font-family="inherit">口径、折旧、隐性投入</text>
    <text x="244" y="190" font-size="10" fill="var(--muted)" font-family="inherit">—— 残差不是“纯技术”</text>
    <text x="20" y="236" font-size="10.5" fill="var(--muted)" font-family="inherit">因此：TFP 上升 ≠ 技术突破；TFP 下降 ≠ 技术退步。</text>
    <text x="20" y="260" font-size="10.5" fill="var(--muted)" font-family="inherit">教学示意：4 类残差来源，不构成完整增长核算。</text>
  </svg>
  <figcaption>图 4：TFP 残差的适用边界。技术、组织、利用率和测量误差四类来源都会进入残差；教学示意（4 类），不能把 TFP 直接等同于技术进步。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-037-gfcf-5-zh-t wbf-eco-037-gfcf-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-037-gfcf-5-zh-t">固定资本形成总额占 GDP 比重（1990—2024）</title>
<desc id="wbf-eco-037-gfcf-5-zh-d">世界银行固定资本形成总额占 GDP 比重年度序列；1990—2024 年五国完整年度观测，共 35 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,180.7 53.2,167.8 64.4,139.6 75.5,98.3 86.7,114.4 97.9,127.2 109.1,131.6 120.2,135.7 131.4,124.5 142.6,126.9 153.8,127.1 164.9,122.1 176.1,112.6 187.3,93.6 198.5,85.8 209.6,86.3 220.8,90.9 232.0,96.1 243.2,89.2 254.4,60.8 265.5,60.1 276.7,60.1 287.9,57.9 299.1,56.7 310.2,61.0 321.4,71.8 332.6,75.1 343.8,73.1 354.9,67.1 366.1,67.9 377.3,70.4 388.5,73.5 399.6,74.2 410.8,79.0 422.0,83.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,197.0 53.2,204.2 64.4,206.0 75.5,204.4 86.7,202.4 97.9,199.6 109.1,196.8 120.2,195.2 131.4,191.0 142.6,187.8 153.8,185.6 164.9,189.3 176.1,195.4 187.3,194.9 198.5,191.8 209.6,186.9 220.8,186.2 232.0,190.6 243.2,197.3 254.4,212.3 265.5,215.3 276.7,212.7 287.9,207.9 299.1,206.4 310.2,202.3 321.4,200.9 332.6,200.7 343.8,198.8 354.9,196.9 366.1,196.7 377.3,195.2 388.5,197.0 399.6,196.7 410.8,196.5 422.0,196.6"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,167.5 53.2,176.7 64.4,173.6 75.5,182.3 86.7,184.2 97.9,173.3 109.1,177.1 120.2,172.0 131.4,171.3 142.6,158.5 153.8,167.9 164.9,143.8 176.1,153.6 187.3,153.6 198.5,139.0 209.6,126.4 220.8,121.3 232.0,107.6 243.2,114.3 254.4,119.0 265.5,123.5 276.7,116.8 287.9,122.2 299.1,135.4 310.2,142.9 321.4,151.2 332.6,154.5 343.8,154.6 354.9,146.7 366.1,152.9 377.3,159.8 388.5,146.0 399.6,129.2 410.8,132.3 422.0,133.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,102.3 53.2,106.0 64.4,114.9 75.5,122.0 86.7,129.4 97.9,131.1 109.1,124.5 120.2,130.3 131.4,140.9 142.6,143.5 153.8,145.1 164.9,149.6 176.1,158.4 187.3,162.8 198.5,165.7 209.6,162.6 220.8,161.5 232.0,165.2 243.2,165.6 254.4,176.1 265.5,183.0 276.7,178.7 287.9,175.6 299.1,170.9 310.2,165.5 321.4,165.7 332.6,167.2 343.8,165.4 354.9,163.5 366.1,160.7 377.3,161.0 388.5,161.3 399.6,156.7 410.8,156.6 422.0,156.8"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,178.0 53.2,175.1 64.4,174.1 75.5,180.5 86.7,180.1 97.9,183.6 109.1,186.9 120.2,189.1 131.4,188.3 142.6,187.5 153.8,187.2 164.9,195.4 176.1,205.6 187.3,209.5 198.5,212.1 209.6,212.5 220.8,208.2 232.0,206.7 243.2,205.2 254.4,212.1 265.5,209.9 276.7,204.9 287.9,205.2 299.1,207.7 310.2,206.4 321.4,206.8 332.6,205.0 343.8,204.6 354.9,200.5 366.1,198.6 377.3,197.7 388.5,198.7 399.6,195.2 410.8,198.1 422.0,202.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">46.1 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">16.3 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">印度</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">日本</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">德国</text>
</svg>
  <figcaption>图 5：固定资本形成总额占 GDP 比重（1990—2024）。单位：% GDP；样本：1990—2024 年5国完整年度序列，共 35 个年度观测（中国、美国、印度、日本、德国）；数据来源：World Bank Open Data（NE.GDI.FTOT.ZS），见来源[12]；可复算数据表：docs/data-verification/wb-eco-037-gfcf.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-037-gdp-pc-growth-6-zh-t wbf-eco-037-gdp-pc-growth-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-037-gdp-pc-growth-6-zh-t">人均 GDP 年增长率：五国（1961—2025）</title>
<desc id="wbf-eco-037-gdp-pc-growth-6-zh-d">世界银行人均 GDP 年增长率（2015 年不变价），1961—2025 年五国完整年度序列，共 65 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 47.9,140.1 53.9,88.1 59.8,58.9 65.8,63.6 71.7,88.1 77.6,146.9 83.6,141.0 89.5,65.2 95.4,56.7 101.4,101.0 107.3,111.7 113.3,96.6 119.2,115.7 125.1,91.1 131.1,128.0 137.0,93.7 142.9,79.8 148.9,93.5 154.8,92.3 160.8,102.4 166.7,88.8 172.6,82.3 178.6,65.5 184.5,72.2 190.4,89.2 196.4,79.7 202.3,81.3 208.3,106.7 214.2,107.5 220.1,87.1 226.1,68.4 232.0,69.5 237.9,72.5 243.9,79.9 249.8,83.6 255.8,86.0 261.7,90.8 267.6,91.1 273.6,87.7 279.5,88.4 285.4,84.8 291.4,81.4 297.3,81.1 303.3,76.2 309.2,71.6 315.1,66.0 321.1,82.6 327.0,83.5 332.9,79.0 338.9,83.5 344.8,89.9 350.8,90.2 356.7,91.2 362.6,92.8 368.6,93.5 374.5,93.2 380.4,93.2 386.4,95.3 392.3,108.7 398.3,84.9 404.2,104.8 410.1,95.9 416.1,97.5 422.0,97.3"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,114.2 47.9,99.8 53.9,105.6 59.8,100.3 65.8,97.6 71.7,96.8 77.6,111.3 83.6,102.5 89.5,108.7 95.4,120.0 101.4,109.1 107.3,101.1 113.3,99.2 119.2,121.9 125.1,120.9 131.1,100.1 137.0,103.2 142.9,100.0 148.9,108.9 154.8,121.0 160.8,110.8 166.7,126.7 172.6,103.0 178.6,93.0 184.5,104.4 190.4,107.1 196.4,107.0 202.3,104.4 208.3,106.4 214.2,113.7 220.1,121.8 226.1,108.7 232.0,111.2 237.9,106.2 243.9,111.0 249.8,106.9 255.8,104.6 261.7,104.3 267.6,103.1 273.6,105.6 279.5,116.6 285.4,113.6 291.4,109.3 297.3,105.7 303.3,107.0 309.2,109.8 315.1,112.6 321.1,119.6 327.0,129.2 332.9,109.7 338.9,113.6 344.8,111.0 350.8,111.5 356.7,110.1 362.6,108.6 368.6,112.7 374.5,110.0 380.4,107.7 386.4,108.8 392.3,125.7 398.3,94.2 404.2,109.2 410.1,108.7 416.1,109.7 422.0,110.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,75.3 47.9,87.0 53.9,89.0 59.8,77.3 65.8,99.0 71.7,80.6 77.6,79.5 83.6,73.2 89.5,74.9 95.4,119.3 101.4,107.4 107.3,90.8 113.3,92.2 119.2,125.9 125.1,109.8 131.1,105.8 137.0,103.9 142.9,100.4 148.9,99.4 154.8,109.0 160.8,103.6 166.7,106.8 172.6,106.0 178.6,102.2 184.5,99.4 190.4,106.1 196.4,100.7 202.3,92.9 208.3,99.9 214.2,99.5 220.1,105.3 226.1,114.7 232.0,119.6 237.9,113.8 243.9,108.7 249.8,105.9 255.8,112.3 261.7,124.1 267.6,118.5 273.6,106.0 279.5,116.3 285.4,117.0 291.4,112.1 297.3,108.7 303.3,109.6 309.2,111.0 315.1,110.5 321.1,121.0 327.0,138.6 332.9,101.1 338.9,116.5 344.8,109.7 350.8,108.5 356.7,112.6 362.6,109.4 368.6,113.7 374.5,110.1 380.4,112.9 386.4,117.1 392.3,131.4 398.3,101.4 404.2,109.8 410.1,112.0 416.1,115.8 422.0,110.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,103.4 47.9,102.7 53.9,109.8 59.8,94.9 65.8,100.3 71.7,109.2 77.6,119.4 83.6,97.1 89.5,92.0 95.4,98.8 101.4,105.5 107.3,102.3 113.3,99.9 119.2,113.3 125.1,118.3 131.1,96.4 137.0,103.1 142.9,104.9 148.9,101.2 154.8,112.0 160.8,115.1 166.7,117.6 172.6,109.6 178.6,104.6 184.5,107.0 190.4,108.1 196.4,111.8 202.3,104.2 208.3,104.9 214.2,100.3 220.1,100.3 226.1,111.9 232.0,122.6 237.9,108.1 243.9,111.9 249.8,113.7 255.8,110.1 261.7,108.7 267.6,108.8 273.6,106.3 279.5,111.0 285.4,118.0 291.4,118.7 297.3,112.0 303.3,113.0 309.2,101.7 315.1,105.2 321.1,112.4 327.0,136.3 332.9,100.5 338.9,95.2 344.8,115.3 350.8,115.8 356.7,109.7 362.6,113.1 368.6,111.0 374.5,107.1 380.4,113.0 386.4,113.3 392.3,131.8 398.3,101.9 404.2,109.4 410.1,120.7 416.1,117.5 422.0,115.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,111.8 47.9,114.6 53.9,103.3 59.8,98.0 65.8,134.4 71.7,124.6 77.6,95.9 83.6,112.0 89.5,100.4 95.4,105.9 101.4,118.7 107.3,126.6 113.3,112.8 119.2,120.6 125.1,91.9 131.1,119.1 137.0,98.8 142.9,104.2 148.9,144.1 154.8,100.8 160.8,103.3 166.7,112.4 172.6,98.6 178.6,111.2 184.5,105.9 190.4,107.6 196.4,110.4 202.3,89.7 208.3,103.0 214.2,104.5 220.1,120.6 226.1,104.3 232.0,106.9 237.9,99.7 243.9,96.3 249.8,96.3 255.8,108.9 261.7,101.0 267.6,91.2 273.6,109.4 279.5,105.7 285.4,109.3 291.4,94.1 297.3,93.8 303.3,93.5 309.2,92.7 315.1,93.9 321.1,110.5 327.0,93.0 332.9,90.7 338.9,102.5 344.8,101.5 350.8,97.9 356.7,93.9 362.6,91.5 368.6,90.5 374.5,95.8 380.4,96.8 386.4,106.1 392.3,141.4 398.3,83.7 404.2,90.4 410.1,92.7 416.1,93.2 422.0,90.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">19.5 %/年</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-29.9 %/年</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1961</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：人均 GDP 年增长率：五国（1961—2025）。单位：%/年；样本：1961—2025 年5国完整年度序列，共 65 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（NY.GDP.PCAP.KD.ZG），见来源[3]；可复算数据表：docs/data-verification/wb-eco-037-gdp-pc-growth.csv。</figcaption>
</figure>

## 常见误解

**“TFP 就是技术进步。”** TFP 是残差，包含技术、组织、配置、利用率和测量误差[1]。把它全部归因于技术，会高估技术、低估制度。

**“资本贡献高就是投资驱动成功。”** 如果资本边际效率低，资本贡献高可能只是低回报的投入堆积；还要看 TFP 和回报率。

**“增长核算能证明因果。”** 它是分解，不是识别；投入和 TFP 可能同时受第三因素影响[2]。

**“人均产出增长只靠资本深化。”** 人均增长等于资本深化贡献加 TFP 贡献；长期持续增长主要靠 TFP，但短期资本深化可以很重要。

### 决策单：增长核算公式、资本深化与人力资本、TFP 残差 怎么放进同一张表

这张单子不为《增长核算：资本深化、人力资本与 TFP》复述定义，而是把“增长核算公式”“资本深化与人力资本”“TFP 残差”摆到同一张桌面上。这是方法文，先把输入、步骤和失败条件写全。先写一句可检验的问题：在一个可观察的季度到一年内，增长核算公式的哪一种变化会让TFP 残差改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住增长核算公式的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和资本深化与人力资本的边界在哪里？““TFP 就是技术进步。””这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写资本深化与人力资本与TFP 残差的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-037｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-037｜最后写反证。若增长核算公式上升而TFP 残差没有按预期变化，可能是资本深化与人力资本被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-037｜再把制度放回来。增长核算公式不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-037｜如果只能保留一行，就保留TFP 残差的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-037｜这张单子不是一次性作业。每读到一个新数字，就回到“增长核算公式”或“TFP 残差”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-037｜存档时把《增长核算：资本深化、人力资本与 TFP》的“增长核算公式”与“TFP 残差”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-037｜来源怎么用：完整出处见文末来源。这条来自U.S. Bureau of Labor Statistics，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 关联

- 与 **ECO-017 增长与生产率** 的关系：那一篇讲增长来源和制度，这一篇给出可计算的分解框架。
- 与 **ECO-011 宏观均衡** 的关系：资本份额、劳动份额和产出缺口会影响核算结果。
- 与 **RES-013 回归与计量** 的关系：增长核算的残差不是因果估计，识别 TFP 变化需要面板、工具变量或自然实验。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 产出增长 4%，资本增长 5%，劳动增长 2%，资本份额 0.35。计算资本贡献、劳动贡献和 TFP 贡献。
2. A 国人均资本增长 3%，资本份额 0.4，人均产出增长 2%。计算资本深化贡献和 TFP 贡献。
3. 衰退期 TFP 从 1.5% 降到 -0.5%，但资本和劳动投入也下降。说明为什么不能直接说“技术退步”。
4. 用 100 字说明“增长核算：资本深化、人力资本与 TFP”里的核心指标，必须写出分母和单位。
5. 把“增长核算公式”与“资本深化与人力资本”各写成一个可观察变量，并指出二者的时间差。
6. 给“TFP 残差”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《增长核算：资本深化、人力资本与 TFP》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《增长核算：资本深化、人力资本与 TFP》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《增长核算：资本深化、人力资本与 TFP》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **回源核对。** 回到来源[1]《Productivity and Costs: Multifactor Productivity》，找出正文关于“增长核算公式”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《增长核算：资本深化、人力资本与 TFP》中哪一个结论需要重写。
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“增长核算公式”。
12. **来源复核（高阶）。** 在《增长核算：资本深化、人力资本与 TFP》中，核心来源[1]《Productivity and Costs: Multifactor Productivity》（U.S. Bureau of Labor Statistics）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 ECO-017 增长与生产率 的关系：那一篇讲增长来源和制度，这一篇给出可计算的分解框架。请结合《增长核算：资本深化、人力资本与 TFP》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 U.S. Bureau of Labor Statistics 的《Productivity and Costs: Multifactor Productivity》（https://www.bls.gov/news.release/prod3.nr0.htm，访问日期 2026-11-23），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 ECO-017 增长与生产率 的关系：那一篇讲增长来源和制度，这一篇给出可计算的分解框架。结合本文的核心内容：增长核算（growth accounting）把产出增长分解为各投入要素的贡献和一个残差项。 作答时还应写出边界或反例：要素份额要能解释成本。 α 和 β 通常来自国民收入中劳动和资本的报酬份额；自雇收入、隐性租金和折旧处理会改变份额[2]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-037-01"></div>

<div data-photo="PH-ECO-037-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Bureau of Labor Statistics | 用于核对全要素生产率的定义、贡献口径与残差性质；BLS 的覆盖范围是企业部门，正文不把它直接等同于全经济。 |
| [2] OpenStax | 用于核对资本深化、人力资本、技术变化与制度对增长的贡献；正文只把这些作为核算分类，不写成单一因果。 |
| [3] World Bank, World Development Indicators | 用于核对人均 GDP 增长指标的公开口径；正文不使用真实国别数值，只说明人均增长可与资本深化和 TFP 分解对照。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Human capital index plus (HCI+): health pillar score, female (scale 0–50)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Human capital index plus (HCI+): health pillar score, male (scale 0–50)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Human capital index plus (HCI+): health pillar score, total (scale 0–50)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Human capital index plus (HCI+): on-the-job learning pillar score, female (scale -30–87)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Employers (%), Male”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国资本形成强度的长期差异；投资占 GDP 比重是流量指标，不直接衡量资本配置效率。 |

## 来源

1. U.S. Bureau of Labor Statistics, *Productivity and Costs: Multifactor Productivity*. https://www.bls.gov/news.release/prod3.nr0.htm
2. OpenStax, *Principles of Economics 3e*, 20.3 Components of Economic Growth. https://openstax.org/books/principles-economics-3e/pages/20-3-components-of-economic-growth
3. World Bank, *GDP per capita growth (annual %)*, World Development Indicators. https://data.worldbank.org/indicator/NY.GDP.PCAP.KD.ZG
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
7. World Bank. *Human capital index plus (HCI+): health pillar score, female (scale 0–50) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_HLTH_FE>（访问日期：2026-12-19）
8. World Bank. *Human capital index plus (HCI+): health pillar score, male (scale 0–50) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_HLTH_MA>（访问日期：2026-12-19）
9. World Bank. *Human capital index plus (HCI+): health pillar score, total (scale 0–50) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_HLTH_TO>（访问日期：2026-12-19）
10. World Bank. *Human capital index plus (HCI+): on-the-job learning pillar score, female (scale -30–87) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_OTJL_FE>（访问日期：2026-12-19）
11. World Bank. *Employers (%), Male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1.Employer.All>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator NE.GDI.FTOT.ZS: Gross fixed capital formation (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.FTOT.ZS>（访问日期：2026-12-21）
