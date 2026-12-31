---
lang: zh-CN
title: 研究阅读与写作：问题、证据与复现
slug: research-reading-and-writing-question-evidence-reproduction
summary: 好的研究不是“观点加数据”，而是“问题可回答、证据可核查、结论有边界”。阅读时要先看问题与识别，再结论；写作时要把数据、方法、稳健性和局限写到别人能复现。
---

## 研究问题

一篇研究值得读吗？先看它问的问题是否可回答、证据是否支撑、识别是否可信、结论是否越界。本文给出一套阅读与写作的检查框架，重点不是“结论是否正确”，而是“读者能否判断它在什么条件下成立”[1]。

## 数据

阅读时要记录数据来源、样本、时间、变量定义和缺失处理；写作时要提供同样的信息。数据质量框架（DQAF）强调完整性、准确性、及时性和可访问性；这些维度也适用于研究数据[2]。

## 方法

把研究拆成四步：问题（question）、证据（evidence）、识别（identification）、结论（conclusion）。证据等级可以按研究设计排序：系统综述与随机试验较强，队列与案例较弱；但等级不等于强度，样本、执行和偏差同样重要。GRADE 用确定性评级提醒：证据等级高也可能因偏倚而降级[3]。

## 结果

假设一篇研究用案例说明“某项政策促进增长”，但没有对照、没有时间序列、没有排除外部冲击。结论只能写成“在该案例中观察到改善”，不能写成“政策普遍有效”。若另一篇用随机试验和多个站点复制，结论强度更高，但仍要检查外部有效性。

## 稳健性

阅读时检查：换样本、换控制、换时间窗口、换识别策略，结论是否稳定；写作时报告这些检验。稳健性不是附录，而是结论的一部分。若作者只报告一个显著结果，读者应追问其他设定。

## 局限

第一，问题不可回答；第二，数据不可核查；第三，识别不成立；第四，结论超出样本；第五，证据等级与强度混淆；第六，写作缺少复现信息。出现这些条件时，研究只能作为线索，不能作为定论。

## 复现

写作时提供数据、代码、变量字典、模型设定和稳健性表；阅读时按同样清单检查。复现的目标不是重复作者的结论，而是让第三方能判断结论在何种条件下成立。

## 延伸判读

读一篇研究，先不要把摘要当成结论，而要重建它的“问题—识别—证据—边界”四步。问题是否可回答，识别策略是否排除了主要替代解释，证据是否支持量级而不只是符号，边界是否说明样本、时期和外部有效性。写自己的研究时反过来做：先写问题与可检验预测，再写数据与识别，最后写结论和失败条件。复现不是附录，而是把数据版本、代码、参数和随机种子写进正文的一部分；没有这些，读者无法判断结论是结果还是选择。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图表

<figure>
  <svg role="img" aria-labelledby="fig-res-034-1-title fig-res-034-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-034-1-title">研究阅读的三步机制链</title>
    <desc id="fig-res-034-1-desc">问题 可回答，证据与识别 可核查，结论 有范围。三个环节任一缺失，结论就应收窄；数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">问题→识别→结论</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">问题</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">可回答</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">范围</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">机制</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">证据与识别</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">可核查</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">数据</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">识别</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">结论</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">有范围</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">样本</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">结论的强度来自证据与识别，不来自语气</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">三个环节任一缺失，结论就应收窄；数字为教学假设</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>图 1：问题 可回答，证据与识别 可核查，结论 有范围。三个环节任一缺失，结论就应收窄；数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-034-2-title fig-res-034-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-034-2-title">证据等级与强度算例</title>
    <desc id="fig-res-034-2-desc">证据等级与强度算例。高等级：设计 随机试验，强度 较高，适用 外部有效性；低等级：Design 案例，Strength 较低，Use 不可推广。等级高不等于强度高；样本、执行和偏差会改变确定性。单位：定性对比，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">RCT＞队列＞案例</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">高等级</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">设计</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">随机试验</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">强度</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">较高</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">适用</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">外部有效性</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">低等级</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">设计</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">案例</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">强度</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">较低</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">适用</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">不可推广</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">等级高不等于强度高；样本、执行和偏差会改变确定性</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 2：证据等级与强度算例。高等级：设计 随机试验，强度 较高，适用 外部有效性；低等级：Design 案例，Strength 较低，Use 不可推广。等级高不等于强度高；样本、执行和偏差会改变确定性。单位：定性对比，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-034-3-title fig-res-034-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-034-3-title">阅读与写作的检查重点对比</title>
    <desc id="fig-res-034-3-desc">阅读与写作的检查重点对比。阅读：先看 问题，再看 识别，最后 结论；写作：先看 问题，再看 数据，最后 复现。阅读先判断问题与识别，写作先交代问题与数据；两者都回到可复现。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">阅读</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">先看</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">问题</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">再看</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">识别</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">最后</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">结论</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">写作</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">先看</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">问题</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">再看</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">数据</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">最后</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">复现</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">阅读先判断问题与识别，写作先交代问题与数据；两者都回到可复现</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：阅读与写作的检查重点对比。阅读：先看 问题，再看 识别，最后 结论；写作：先看 问题，再看 数据，最后 复现。阅读先判断问题与识别，写作先交代问题与数据；两者都回到可复现。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-034-4-title fig-res-034-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-034-4-title">研究写作可复现的 6 个条件</title>
    <desc id="fig-res-034-4-desc">研究写作可复现的 6 个条件。问题可回答；数据可核查；方法可复现；识别可信；稳健性完整；结论有边界。6 项缺一，读者就无法判断结论边界；是否可复现取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对问题、数据、方法与边界</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">问题可回答</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">范围与机制</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">数据可核查</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">来源与许可</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">方法可复现</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">代码与设定</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">识别可信</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">对照/外生</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">稳健性完整</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">替代设定</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">结论有边界</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">样本与条件</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，读者就无法判断结论边界；是否可复现取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：研究写作可复现的 6 个条件。问题可回答；数据可核查；方法可复现；识别可信；稳健性完整；结论有边界。6 项缺一，读者就无法判断结论边界；是否可复现取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-res-034-title p7-res-034-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-res-034-title">案例增幅、全国同期与复制效应</title>
    <desc id="p7-res-034-desc">10%、8%、2 个百分点与 8% 复制均值；教学假设。</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">%</text>
    <line x1="180.0" y1="44" x2="180.0" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">案例增幅</text>
      <rect x="180.0" y="60" width="210.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">10</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">全国同期</text>
      <rect x="180.0" y="114" width="168.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="356.0" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">8</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">差值</text>
      <rect x="180.0" y="168" width="42.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="230.0" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">2</text>
    </g>
    <g>
      <text x="18" y="238" fill="var(--text)" font-size="11.5" font-family="inherit">复制均值</text>
      <rect x="180.0" y="222" width="168.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="356.0" y="238" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">8</text>
    </g>
    <text x="180.0" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>图 5：案例增幅、全国同期与复制效应。10%、8%、2 个百分点与 8% 复制均值；教学算例，不是研究结果。</figcaption>
</figure>



## 判读清单

写作还要让“失败条件”可操作：不要写“样本可能不足”，而要写“样本少于 30 个时，置信区间宽度超过 20%，结论不用于决策”。可操作的边界让读者知道何时停手，也让复现者知道该记录哪些参数。


## 证据强度单：问题、设计、对照、复现

先把四件事分开：问题、证据、识别、复现。某地政策后指标从 100 升到 110，增幅 10%；同期全国从 100 升到 108，差 2 个百分点。没有对照和时间序列，只能写“在该案例中观察到改善”。

若对照组的同期变化只有 1%，效应 9 个百分点更可信；若随机试验在两个站点复制，效应 10% 和 6%，平均 8%，外部有效性仍要看样本。设计决定结论强度，措辞不能替代设计。

写作时把主张降级到证据允许的层级：观察、相关、因果、可推广，各是一层。没有对照，不写“政策有效”；没有复现，不写“普遍成立”；没有机制，不写“因为”。

反证条件：若加入对照后效应消失，原结论降为共同趋势；若复制站点效应方向相反，外部有效性不成立。残余风险是发表偏差和测量误差，读者看不到未发表的失败案例。

预注册和预分析计划能降低事后挑结果的风险。若在收集数据前写下主结果、样本和停时规则，10% 的增幅才有明确的检验对象；若事后换指标、换样本，2 个百分点的差可能只是数据窥探。

外部有效性要看样本与目标人群的差异。一个城市、一个年龄段、一个实施强度的试验，复制到全国时效应会变；写作时把“在该样本中”与“可推广到”分开，不要把局部结果写成普遍规律。

把“效应大小”和“证据等级”分开写：10% 的案例增幅是效应大小，有没有对照、有没有复现是证据等级。效应大但设计弱，只能写“值得进一步研究”；效应小但随机试验复现，才可能写“在该样本中成立”。

复核时至少留三行：原始数据来源、对照或反事实、复现站点。没有对照，就把“政策有效”改成“政策后指标改善”；没有复现，就把“普遍成立”改成“在该案例中成立”。措辞降级不是保守，而是让主张和证据对齐。

把证据链写成四行：问题、数据、识别、复现。第一行写“政策是否提高了指标”，第二行写数据来源和期间，第三行写对照或反事实，第四行写复制站点和效应。四行缺一行，结论就降一级。若只有前后对比，写“政策后改善”；有对照无复现，写“在该案例中有效”；有对照有复现，才写“在该样本中可推广”。这套分级不是文字游戏，而是让读者一眼看到证据强度。

审稿时先查样本是否随机、对照是否同期、指标是否预注册；三项都通过，再看效应大小和置信区间。若样本是方便样本、对照来自其他地区、指标是事后挑选，10% 的增幅只能当线索，不能当结论。

最后把“不知道”写出来：样本外推、未观测混杂、测量误差，各占哪一项。承认边界不会削弱结论，反而让读者知道该在哪里停。

## 边界算例：一个案例观察改善，能写成政策有效吗

设某地实施政策后指标从 100 升到 110，增幅 10%；若同期全国从 100 升到 108，差 2 个百分点，可能只是共同趋势；若没有对照、没有时间序列、没有排除外部冲击，只能写“在该案例中观察到改善”。若随机试验在两个站点复制，效应 10% 和 6%，平均 8%，外部有效性仍需检查。

反转条件是“有对照和预注册”：如果对照组的同期变化只有 1%，效应 9 个百分点更可信；若样本只覆盖一个城市，仍不能推广到全国。边界在于，问题、证据、识别和复现是四件事；结论强度由设计决定，不由措辞决定。

以上数字均为教学假设，不是研究结果。

## 关联

- 继续读：读摘要与复现清单：研究问题、识别、效应量与局限（RES-072）、外部效度、可迁移性与异质性处理效应（RES-082）。
- 与 **RES-024 证据等级与研究报告** 的关系：母文给出模块总框架；本文把「如何判断问题、证据与结论边界，并把写作变成可复现」单独拆开，落到可计算的例子和适用条件上。
- 与 **RES-031 回归与计量：系数、标准误与因果** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「如何判断问题、证据与结论边界，并把写作变成可复现」。
- 与 **RES-033 另类数据与复杂系统：信号、噪声与网络** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「如何判断问题、证据与结论边界，并把写作变成可复现」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 阅读题：一篇研究只有案例、没有对照。结论最多能写到什么程度？
2. 证据题：随机试验、队列研究、案例报告各属于什么证据等级？请排序。
3. 写作题：列出让读者能复现研究的三项必要信息，并说明为什么缺一不可。
4. 用本文的框架说明「问题与识别」与「证据等级与强度」之间的因果链，并给出一个可观察指标。
5. 结合《研究阅读与写作：问题、证据与复现》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. 结合《研究阅读与写作：问题、证据与复现》：列出至少三项适用边界，并说明其中哪一项最容易被忽略。
7. 结合《研究阅读与写作：问题、证据与复现》：构造一个反例，使本文的结论不成立；写清反例需要的条件。
8. 结合《研究阅读与写作：问题、证据与复现》：如果只能保留一项检查，你会保留哪一项？说明它如何防止最严重的误判。
9. **概念迁移。** 把《研究阅读与写作：问题、证据与复现》中“问题与识别”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
10. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“问题与识别”相关来源是否真的支持原句，一项查反事实是否可证伪。
11. **来源复核（高阶）。** 在《研究阅读与写作：问题、证据与复现》中，核心来源[1]《Fifth Review of the Fund's Data Standards Initiatives》（International Monetary Fund）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：与 RES-024 证据等级与研究报告 的关系：母文给出模块总框架；本文把「如何判断问题、证据与结论边界，并把写作变成可复现」单独拆开，落到可计算的例子和适用条件上。请结合《研究阅读与写作：问题、证据与复现》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 International Monetary Fund 的《Fifth Review of the Fund's Data Standards Initiatives》（https://www.imf.org/external/np/sta/dsbb/2003/eng/dqaf.htm，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：与 RES-024 证据等级与研究报告 的关系：母文给出模块总框架；本文把「如何判断问题、证据与结论边界，并把写作变成可复现」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：好的研究不是“观点加数据”，而是“问题可回答、证据可核查、结论有边界”。 作答时还应写出边界或反例：设某地实施政策后指标从 100 升到 110，增幅 10%；若同期全国从 100 升到 108，差 2 个百分点，可能只是共同趋势；若没有对照、没有时间序列、没有排除外部冲击，只能写“在该案例中观察到改善”。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-034-01"></div>

## 进阶复核提示

作为进阶条目，《RES-034》在复核时应把机制解释与经验证据分开核对：先逐项确认来源（International Monetary Fund、BMJ, 312(7023), 71-72、GRADE Working Group、OpenStax、NIST、OECD）各自支持的主张和统计口径，再对照图表数字与正文表述是否一致，最后检查结论是否越过了样本范围、制度背景和时间窗口的适用边界。复核记录要写明所用来源版本、核对的图表编号以及结论可能失效的条件，便于下一位编辑按同一路径复算；若任一来源或图表更新，应同步修改相应段落并刷新内容摘要。

## 学习目标与复核路径

下面把本条目登记的学习目标集中列出，供复习和复核时逐条对照正文、图表与来源；每条目标都应当能在正文中找到对应的解释、例子或数据支撑，而不是只停留在术语记忆。

- 用问题、证据、识别、结论四步阅读一篇研究。
- 区分证据等级与证据强度，避免把案例当成普遍规律。
- 列出研究写作的 6 个条件，让读者能复现和判断边界。

复核时可按“目标—正文段落—图表或来源”的顺序逐项打勾，遇到无法对应的目标，应回到相应章节补足解释或收窄表述。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] International Monetary Fund | 用于核对本文关于「研究阅读与写作」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] BMJ, 312(7023), 71-72 | 用于核对本文关于「研究阅读与写作」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] GRADE Working Group | 用于核对本文关于「研究阅读与写作」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] OpenStax | 用于核对本文关于「问题与识别」与「证据等级与强度」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Child employment in services, female (% of female economically active children ages 7-14)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 3, scores in indicated level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 4, scores in indicated level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 5, scores in indicated level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 6, scores in indicated level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. International Monetary Fund, *Fifth Review of the Fund's Data Standards Initiatives*, International Monetary Fund. https://www.imf.org/external/np/sta/dsbb/2003/eng/dqaf.htm
2. David L. Sackett; William M. C. Rosenberg; J. A. Muir Gray; R. Brian Haynes; W. Scott Richardson, *Evidence based medicine: what it is and what it isn't*, BMJ, 312(7023), 71-72. https://pmc.ncbi.nlm.nih.gov/articles/PMC2349778/
3. GRADE Working Group, *GRADE home*, GRADE Working Group. https://www.gradeworkinggroup.org/
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Child employment in services, female (% of female economically active children ages 7-14) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SL.SRV.0714.FE.ZS>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 3, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.3_VNM.LEAR.TEST.5.READ3>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 4, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.4_VNM.LEAR.TEST.5.READ4>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 5, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.5_VNM.LEAR.TEST.5.READ5>（访问日期：2026-12-19）
11. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 6, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_VNM.LEAR.TEST.5.READ6>（访问日期：2026-12-19）
