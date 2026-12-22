---
lang: zh-CN
title: 回购与分红：同是返还现金，信号不同
slug: buyback-vs-dividend-payout-signal-eps
summary: >-
  分红是稳定的现金承诺，回购是灵活的资本配置；两者都减少公司现金，但回购还能改变股本和每股指标。看回购不能只看 EPS
  增厚，要看回购价格、资金来源和是否掩盖了股权激励的稀释。
---


## 定义与直觉

**分红（dividend）**是公司按股数向股东支付现金，通常按季度或年度进行，市场把它视为稳定承诺；减少分红往往被解读为现金流恶化。**回购**是公司在二级市场买回自己的股票，买回的股票成为库存股，流通股本减少。

两者都返还现金，但信号不同：分红是“持续支付能力”的信号，回购是“股价相对内在价值”的信号。回购更灵活，可以随时开始或停止；分红一旦削减，市场反应通常更负面。

回购还会改变每股指标：净利润不变、股本减少，EPS 上升。但 EPS 上升不等于价值创造；如果回购价格高于内在价值，剩余股东的每股价值反而下降[1][2]。

## 正式表达与示例

某公司净利润 1,000 万元，流通股 1,000 万股，EPS 1 元，股价 20 元，市值 2 亿元。公司用 2,000 万元回购 100 万股，股本降到 900 万股，EPS 变为 `1,000/900=1.11 元`，增厚 11%。

若回购价 20 元等于内在价值，剩余股东没有损失；若内在价值只有 15 元，公司用 20 元买回高估股票，剩余股东每股价值从 20 元降到约 19.4 元，回购摧毁价值。

若公司同时每年给员工 50 万股股权激励，回购 100 万股中有 50 万股只是抵消稀释，真实净减少只有 50 万股；看回购要看“净股本变化”，不是回购公告金额。以上数字均为教学假设。

## 三个判断

**判断一：回购价格。** 低于内在价值的回购创造价值，高于内在价值的回购摧毁价值；要比较回购均价与估值区间。

**判断二：资金来源。** 用自由现金流回购是健康的；用发债或消耗现金缓冲回购，会增加财务风险，尤其在利率上升期。

**判断三：稀释抵消。** 回购是否只是抵消股权激励？若净股本没有下降，EPS 增厚有限，回购的信号意义也弱。

回购公告的规模不等于实际执行；要看实际回购股数、均价、剩余授权和后续注销安排[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-buyback-vs-dividend-payout-signal-eps-1-title fig-buyback-vs-dividend-payout-signal-eps-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-buyback-vs-dividend-payout-signal-eps-1-title">回购如何改变每股指标</title>
<desc id="fig-buyback-vs-dividend-payout-signal-eps-1-desc">四步：净利润、回购金额、股本、EPS。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">回购的传导链</text>
<text x="24" y="54" font-size="11" text-anchor="start">净利润、回购、股本、EPS 四步。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">净利润</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">1000 万</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">回购</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">2000 万</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">股本</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">900 万股</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">EPS</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">1.11 元</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：回购如何改变每股指标；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-buyback-vs-dividend-payout-signal-eps-2-title fig-buyback-vs-dividend-payout-signal-eps-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-buyback-vs-dividend-payout-signal-eps-2-title">EPS 与股本变化</title>
<desc id="fig-buyback-vs-dividend-payout-signal-eps-2-desc">回购前后对比 EPS 与股本两项。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">回购前后的 EPS 与股本</text>
<text x="24" y="54" font-size="11" text-anchor="start">回购前 EPS 1.00、股本 1000 万；回购后 EPS 1.1</text>
<text x="24" y="68" font-size="11" text-anchor="start">1、股本 900 万。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">EPS 前</text>
<rect x="178" y="78" width="8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">1.00</text>
<text x="20" y="145" font-size="12">EPS 后</text>
<rect x="178" y="126" width="8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">1.11</text>
<text x="20" y="193" font-size="12">股本 前</text>
<rect x="178" y="174" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">1000</text>
<text x="20" y="241" font-size="12">股本 后</text>
<rect x="178" y="222" width="324" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">900</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：元与万股。</text>
</g>
</svg>
<figcaption>图 2：EPS 与股本变化；教学假设。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-buyback-vs-dividend-payout-signal-eps-3-title fig-buyback-vs-dividend-payout-signal-eps-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-buyback-vs-dividend-payout-signal-eps-3-title">回购的资本配置矩阵</title>
<desc id="fig-buyback-vs-dividend-payout-signal-eps-3-desc">两轴：回购价格高低、内在价值高低；四象限对应创造、中性、摧毁和观望。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">回购价格与内在价值的四类组合</text>
<text x="24" y="54" font-size="11" text-anchor="start">低于内在价值回购创造价值；高于内在价值回购摧毁价值。</text>
<text x="40" y="68" font-size="11">价格高</text>
<text x="40" y="286" font-size="11">价格低</text>
<text x="110" y="314" font-size="11" text-anchor="middle">内在价值低</text>
<text x="500" y="314" font-size="11" text-anchor="middle">内在价值高</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">摧毁价值</text>
<text x="108" y="130" font-size="11" text-anchor="start">价格高、价值低</text>
<text x="108" y="170" font-size="11" font-weight="700">避免</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">中性</text>
<text x="350" y="130" font-size="11" text-anchor="start">价格高、价值高</text>
<text x="350" y="170" font-size="11" font-weight="700">合理</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">观望</text>
<text x="108" y="244" font-size="11" text-anchor="start">价格低、价值低</text>
<text x="108" y="284" font-size="11" font-weight="700">不回购</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">创造价值</text>
<text x="350" y="244" font-size="11" text-anchor="start">价格低、价值高</text>
<text x="350" y="284" font-size="11" font-weight="700">最佳</text>
</g>
</svg>
<figcaption>图 3：回购的资本配置矩阵；对比分类示意。</figcaption>
</figure>

图 1 把净利润、回购、股本和 EPS 串成一条链；图 2 比较回购前后 EPS 与净股本；图 3 用“回购价格—内在价值”两轴划出四类资本配置。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：回购不保证股价上涨。** 回购减少供给，但股价由盈利、利率和风险偏好决定；回购只是资本配置工具。

**边界二：库存股不等于注销。** 回购后股票可能用于股权激励或可转债，未必减少长期股本；要看注销和净股本变化。

**边界三：税制影响。** 分红和回购的税务处理不同，投资者结构会影响公司选择；不能只看税前回报。

**误解一：EPS 增厚就是价值创造。** EPS 是每股净利润，不是每股价值；高估时回购会降低剩余股东价值。

**误解二：回购一定比分红好。** 回购灵活但信号弱，分红稳定但承诺强；选择取决于现金流稳定性和估值。

## 深化：回购的EPS账、税与信号

**回购的 EPS 增厚不是线性的**。假设公司市值 100 亿元、净利润 6 亿元、股本 10 亿股，EPS 0.6 元，P/E 约 16.7 倍。回购 5 亿元、按市价买回 5,000 万股，股本降到 9.5 亿股，净利润不变时 EPS 升到 0.632 元，增厚约 5.3%。但若回购靠 5% 利率的债务融资，税后成本约 3.5%，利息支出增加 1,750 万元，净利润降到 5.825 亿元，EPS 约 0.613 元，增厚只剩 2.2%。

**估值的数学**：回购收益率（回购金额/市值）为 5%，盈利收益率为 6%，EPS 增厚约 `5%×6%/(1−5%)≈0.32%` 的近似并不准确；更直接的是股本减少比例 5%，净利润因利息下降，增厚取决于回购资金成本与盈利收益率的比较。若资金成本高于盈利收益率，回购反而稀释 EPS。

**税**：股利通常按股息所得税纳税，回购带来的资本利得在卖出时才纳税，且许多市场对长期资本利得有优惠。对应税投资者，回购的税后优势明显；对免税机构，两者差异缩小。税收是回购流行的重要原因，但不是唯一原因。

**信号**：股利是“粘性”承诺，削减股利会被视为负面；回购更灵活，可以按年调整，因此回购公告的信号强度通常弱于同等金额的股利。真正强的信号是“在估值低位、用自由现金流、持续回购并注销”，而不是“借债回购托股价”。

**会计与股本**：回购的股票可以注销（减少股本）或作为库存股（减少权益但不减少股本）。注销提高 EPS；库存股在后续再发行时可能重新稀释。看 EPS 增厚要区分“股本减少”与“净利润变化”，不能只看每股数字。

**风险**：高位借债回购会削弱资产负债表；若回购只是为了抵消股票薪酬稀释，净效果可能是股本不变；若公司同时削减资本开支和研发，回购可能是“投资不足”的伪装。

**监管与披露**：美国 SEC 的 Rule 10b-18 对回购的时间、价格和数量设有限制；许多市场要求披露回购计划、执行进度和注销情况。投资者应看实际执行，而不是只看公告。

**比较框架**：先看自由现金流是否覆盖股利和回购；再看回购资金来自现金、债务还是资产出售；最后看回购后的股本变化和每股指标。三步都过关，回购才是真正的股东回报，而不是财务工程。

## 算例：借债回购的临界点

假设公司市值 100 亿元、净利润 6 亿元、股本 10 亿股，P/E 16.7 倍，盈利收益率 6%。回购 5 亿元。若用自有现金（假设现金收益 2%），放弃的利息收入 1,000 万元，净利润降到 5.9 亿元，股本降到 9.5 亿股，EPS 从 0.60 升到 0.621，增厚 3.5%。

若用 5% 债务，税后成本 3.5%，利息增加 1,750 万元，净利润 5.825 亿元，EPS 0.613，增厚 2.2%。若债务成本升到 7%，税后 4.9%，利息 2,450 万元，净利润 5.755 亿元，EPS 0.606，增厚只剩 1%。**临界点**是税后债务成本等于盈利收益率 6%：低于 6% 增厚，高于 6% 稀释。

**但 EPS 增厚不等于价值创造**。若回购价格高于内在价值，留下来的股东用 1 元买回价值 0.8 元的股票，EPS 上升但每股价值下降。判断标准是回购收益率与投资回报率的比较，而不是 EPS 数字。

**股利算例**：同样 5 亿元，若做股利，股本不变，EPS 仍 0.60；股东拿到现金后自行再投资。对税负高的投资者，股利当场纳税；回购的资本利得可递延。税后差异可能达到 10—20 个百分点。

**结论**：回购的吸引力来自税、灵活性和信号，但只有在价格合理、现金流覆盖、不削弱投资能力时才创造价值。借债回购的 EPS 增厚有临界点，超过就是财务工程。

## 回购判读清单

看到“回购提升 EPS”或“回购返还股东”，先按六项拆：

1. **回购资金来自哪里？** 自由现金流、借债、资产出售还是减少投资；借债回购在利率上升时会反噬。
2. **回购价格相对内在价值如何？** 低于内在价值的回购增厚剩余股东价值；高于内在价值则摧毁价值，EPS 上升只是股本缩水。
3. **税负差异有多大？** 分红通常按股息征税，回购通过资本利得和股本减少实现；不同投资者税档决定偏好。
4. **信号是否被夸大？** 管理层可以在短期用回购支撑股价；要看回购授权、实际执行和后续取消。
5. **是否牺牲了投资或缓冲？** 回购提高杠杆、压缩研发或降低流动性缓冲，长期风险可能上升。
6. **每股指标是否可比？** EPS 上升可能来自股本减少、一次性收益或会计变化；要同时看净利润、ROIC 和每股现金流。

回购不是“返还股东的免费午餐”，而是一项资本配置决策；价格、资金成本和替代用途决定它是否创造价值。

## 反证条件

回购与分红的判断依赖资金来源和信号可信度：

1. **回购靠资产出售。** 若回购由一次性资产出售支撑，EPS 增厚不可持续。
2. **税制变化。** 若股息税或资本利得税调整，投资者对回购的偏好会改变。
3. **管理层薪酬挂钩 EPS。** 若奖金以 EPS 为目标，回购可能被用来管理指标而非创造价值。
4. **回购授权未执行。** 若公告授权但实际不买，信号意义大于现金返还。

**实践含义：** 判断回购是否创造价值，要同时看价格、资金来源和替代投资；EPS 增厚只是股本缩水的算术结果。

<figure>
  <svg role="img" aria-labelledby="fin-046-zh-fig4-title fin-046-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-046-zh-fig4-title">边界条件判断卡</title>
    <desc id="fin-046-zh-fig4-desc">四个条件分别检查股东回报、回购与每股指标、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">股东回报</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">回购与每股指标</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查股东回报、回购与每股指标、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

## 练习

1. 区分分红与回购的现金流和信号。
2. 净利润 1,000 万元、股本 1,000 万股，EPS 多少？
3. 回购 100 万股后 EPS 多少？
4. 回购价 20 元、内在价值 15 元，剩余股东价值如何变化？
5. 股权激励 50 万股如何影响回购的净效果？
6. 为什么发债回购会增加风险？
7. 判断：EPS 增厚一定创造价值吗？说明理由。
8. 回购 5% 股本、用 5% 债务融资，EPS 增厚为什么会小于股本降幅？
9. 为什么同等金额下，回购的信号通常弱于股利？
10. 借债回购的 EPS 临界点由什么决定？
11. 为什么 EPS 增厚不等于股东价值增加？
12. **回源核对。** 回到来源[1]《Dividend》，找出正文关于“股东回报”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《回购与分红：同是返还现金，信号不同》中哪一个结论需要重写。
13. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“股东回报”相关来源是否真的支持原句，一项查反事实是否可证伪。
14. **来源复核（高阶）。** 在《回购与分红：同是返还现金，信号不同》中，核心来源[1]《Dividend》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
15. **跨文综合（高阶）。** 本文「关联」指出：先修 FIN-022；对照 FIN-023；相邻 FIN-026、FIN-036。请结合《回购与分红：同是返还现金，信号不同》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**14.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Dividend》（https://www.investor.gov/introduction-investing/investing-basics/glossary/dividend，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**15.** 参考答案：先修 FIN-022；对照 FIN-023；相邻 FIN-026、FIN-036。结合本文的核心内容：分红（dividend）是公司按股数向股东支付现金，通常按季度或年度进行，市场把它视为稳定承诺；减少分红往往被解读为现金流恶化。 作答时还应写出边界或反例：边界三：税制影响。 分红和回购的税务处理不同，投资者结构会影响公司选择；不能只看税前回报。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

先修 FIN-022；对照 FIN-023；相邻 FIN-026、FIN-036。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-046-01"></div>

<div data-photo="PH-FIN-046-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 支持分红定义、支付流程与投资者关系。 |
| [2] OpenStax | 支持股东与管理层关系、股东权利与资本返还。 |
| [3] OpenStax | 支持股利折现模型与分红估值。 |
| [4] SEC | 支持美国回购披露规则与回购规模、价格信息。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“1102100:ALCOHOLIC BEVERAGES”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“110220:TOBACCO”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“1102200:TOBACCO”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“110300:CLOTHING AND FOOTWEAR”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission, Investor.gov, *Dividend*. U.S. Securities and Exchange Commission, accessed 2026-10-30. <https://www.investor.gov/introduction-investing/investing-basics/glossary/dividend>
2. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 2.2 Relationship between Shareholders and Company Management*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-finance-2e/pages/2-2-relationship-between-shareholders-and-company-management>
3. OpenStax, *Principles of Finance 2e, 11.2 Dividend Discount Models (DDMs)*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-finance-2e/pages/11-2-dividend-discount-models-ddms>
4. U.S. Securities and Exchange Commission, *SEC Adopts Amendments to Modernize Share Repurchase Disclosure*. SEC, accessed 2026-11-24. <https://www.sec.gov/newsroom/press-releases/2023-85>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *1102100:ALCOHOLIC BEVERAGES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1102100>（访问日期：2026-12-19）
8. World Bank. *110220:TOBACCO — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110220>（访问日期：2026-12-19）
9. World Bank. *1102200:TOBACCO — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1102200>（访问日期：2026-12-19）
10. World Bank. *110300:CLOTHING AND FOOTWEAR — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110300>（访问日期：2026-12-19）
