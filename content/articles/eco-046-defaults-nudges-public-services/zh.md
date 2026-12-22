---
lang: zh-CN
title: 默认选项、助推与公共服务：行为干预的效应与边界
slug: defaults-nudges-public-services
summary: >-
  默认选项和提醒能提高公共服务参与率，但试验里的效应不等于规模化后的效应。把平均处理效应、单位成本、样本量、持续性和外溢放在同一张账上，才能判断一项行为干预是值得推广，还是只在一个小场景里有效。
---


## 定义

**选择架构**（choice architecture）指选项的呈现方式：默认、顺序、措辞、截止日期和办理流程都会影响选择，即使没有改变选项本身。**默认选项**（default）是用户不主动选择时自动生效的选项；**助推**（nudge）是以低成本、不限制选择自由的方式改变行为[1][2]。**随机对照试验**（randomized controlled trial, RCT）把对象随机分到处理组和对照组，用结果差异估计因果效应；**平均处理效应**（average treatment effect, ATE）是处理组与对照组结果均值之差；**条件平均处理效应**（CATE）是按群体、地区或情境拆分的效应[1][3]。

行为干预的评估不能只看“参与率提高了多少”。还要看：提高的参与者是不是本来就会参加的人、单位新增参与者成本、效应能否持续、是否挤出了其他行为、在别的地区是否同样有效。

## 直觉

人不是每件事都精算。面对表格、排队和复杂选项，很多人会沿用预设、拖到最后一刻，或干脆不办。默认把“不行动”的结果从“未参加”改成“参加”，所以能快速提高参与率；提醒信把事项重新放回注意力中，所以对拖延有效。

但默认和提醒不是魔法。默认可能把不合适的人带入计划，提醒可能只对本来就有意愿的人有效；小规模试验里的工作人员更用心、对象更同质、污染更少，规模化后效应常会缩小。更关键的是，参与率只是中间结果：公共服务最终要看实际待遇、错误率和成本，而不是表格提交量。

## 正式表达

设 \(Y_i(1)\) 和 \(Y_i(0)\) 分别表示对象 \(i\) 在处理和对照条件下的结果。平均处理效应为：

\[
ATE=E[Y_i(1)-Y_i(0)]
\]

在随机试验中，可用两组均值差估计：

\[
\widehat{ATE}=\bar Y_T-\bar Y_C
\]

若结果是参与率 \(p\)，处理组为 \(p_1\)、对照组为 \(p_0\)，则参与率增量为：

\[
\Delta p=p_1-p_0
\]

单位新增参与者成本为：

\[
\text{Cost per extra participant}=\frac{C}{N\Delta p}
\]

其中 \(C\) 是干预总成本，\(N\) 是符合条件的对象数。这个指标比“每户成本”更接近决策者真正关心的问题：多花这笔钱，换来了多少额外参与者。

两臂 RCT 中，若希望检测到效应 \(\delta\)、结果标准差为 \(\sigma\)，在常规显著性水平与功效下，每组所需样本量近似为：

\[
n_{\text{per arm}}\approx\frac{16\sigma^2}{\delta^2}
\]

这里的 16 来自 \(2(1.96+0.84)^2\approx15.7\) 的近似；它只是规划起点，实际还要考虑 attrition、聚类和多重比较（本文判断）。

## 适用条件

1. 随机化必须可信：若对象可以自选处理、工作人员知道分组并区别对待，估计会有选择偏差[1]。
2. 结果指标要预先定义，不能事后挑一个好看的指标；参与率、完成率、实际待遇和错误率可能指向不同结论[1][3]。
3. 规模化会改变实施质量、对象构成和成本；试验效应不能直接当作推广后的效应[2]。
4. 默认效应可能随时间衰减，也可能在取消默认后反转；持续性需要单独检验[2][3]。
5. 干预可能有外溢：提醒一个人可能带动家庭成员，也可能挤占工作人员时间；分析单位要和溢出范围匹配[3]。
6. 伦理与同意不能忽略：默认自动加入、利用认知偏差、对脆弱群体推送，都需要透明和可退出机制[1][2]。

## 例子与计算

假设某公共服务有 10,000 名符合条件的居民。若采用“主动选择加入”（opt-in），参与率为 40%，即 4,000 人；若改为“默认加入、可退出”（opt-out），参与率为 80%，即 8,000 人。增量参与者为：

\[
8{,}000-4{,}000=4{,}000\text{ 人}
\]

若改版与运营成本为 200,000 元，则单位新增参与者成本为：

\[
\frac{200{,}000}{4{,}000}=50\text{ 元/人}
\]

若改用提醒信：每户成本 5 元，参与率提高 4 个百分点，即 \(10{,}000\times0.04=400\) 人；总成本 50,000 元，单位新增参与者成本为 \(50{,}000\div400=125\) 元/人。以上为教学假设，不是实际项目数据。

若计划做 RCT，基线参与率 40%，希望检测到 4 个百分点的提升（\(\delta=0.04\)），结果标准差 \(\sigma=0.5\)，每组约需：

\[
n\approx\frac{16\times0.5^2}{0.04^2}=\frac{4}{0.0016}=2{,}500\text{ 人}
\]

两组合计约 5,000 人。若在 20 个服务点、每点 5,000 户做聚类试验，总样本 100,000 户，但有效样本量会因组内相关性而下降，不能按 100,000 直接算功效（本文判断）。

持续性方面，假设默认效应第一年把参与率从 40% 提高到 80%，即 +40 个百分点；三年后只比对照高 20 个百分点，说明效应减半。异质性方面，假设两个等规模群体中，群体 A 的效应为 +8 个百分点、群体 B 为 0，则平均效应为 +4 个百分点。这两个数字提醒读者：平均效应不是每个群体都能拿到的效应。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-nudge-mech-title fig-nudge-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-nudge-mech-title">默认选项的作用机制</title>
    <desc id="fig-nudge-mech-desc">默认把不行动的结果设为参加，降低表格与决策成本；注意力与拖延影响行动；参与率上升后又受实际待遇和持续性约束。教学机制图。</desc>
    <rect x="14" y="46" width="128" height="82" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">默认设置</text>
    <text x="26" y="92" font-size="10" fill="var(--muted)" font-family="inherit">不行动 = 参加</text>
    <text x="26" y="110" font-size="10" fill="var(--muted)" font-family="inherit">表格与步骤简化</text>
    <rect x="166" y="46" width="128" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="178" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">决策成本下降</text>
    <text x="178" y="92" font-size="10" fill="var(--muted)" font-family="inherit">少一步选择</text>
    <text x="178" y="110" font-size="10" fill="var(--muted)" font-family="inherit">少一次来回确认</text>
    <rect x="318" y="46" width="128" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="330" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">参与率上升</text>
    <text x="330" y="92" font-size="10" fill="var(--muted)" font-family="inherit">40% → 80%</text>
    <text x="330" y="110" font-size="10" fill="var(--muted)" font-family="inherit">增量 4,000 人</text>
    <line x1="142" y1="87" x2="166" y2="87" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="294" y1="87" x2="318" y2="87" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="156" width="432" height="52" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="180" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">但参与率只是中间结果</text>
    <text x="28" y="199" font-size="10" fill="var(--muted)" font-family="inherit">还要看实际待遇、错误率、谁被带入、以及取消默认后的反转。</text>
    <rect x="14" y="226" width="432" height="50" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="28" y="249" font-size="10.5" fill="var(--text)" font-family="inherit">机制链：默认改变不行动的后果，再改变参与</text>
    <text x="28" y="267" font-size="10" fill="var(--muted)" font-family="inherit">不是“说服”每个人，而是让默认路径更容易走。</text>
  </svg>
  <figcaption>图 1：默认选项的作用机制。默认把“不行动”的结果从“未参加”改为“参加”，降低决策成本，参与率从 40% 升到 80%；但参与率只是中间结果，还要看待遇、错误率和持续性。教学机制图，数字为假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-nudge-example-title fig-nudge-example-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-nudge-example-title">默认加入与提醒信的算例</title>
    <desc id="fig-nudge-example-desc">10,000 名居民中，opt-in 参与 4,000 人，opt-out 参与 8,000 人，增量 4,000 人；改版成本 200,000 元，单位新增参与者 50 元；提醒信成本 5 元/户、提升 4 个百分点即 400 人，单位新增 125 元。单位为户、人、元，教学算例。</desc>
    <rect x="14" y="34" width="432" height="46" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="53" font-size="10.2" fill="var(--text)" font-family="inherit">起点：10,000 名符合条件的居民</text>
    <text x="28" y="70" font-size="9.8" fill="var(--muted)" font-family="inherit">opt-in 40% = 4,000 人；opt-out 80% = 8,000 人</text>
    <rect x="14" y="92" width="204" height="126" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="116" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">默认加入（opt-out）</text>
    <text x="28" y="140" font-size="10" fill="var(--muted)" font-family="inherit">参与 8,000 人（80%）</text>
    <text x="28" y="162" font-size="10" fill="var(--muted)" font-family="inherit">增量 4,000 人</text>
    <text x="28" y="184" font-size="10" fill="var(--muted)" font-family="inherit">成本 200,000 元</text>
    <text x="28" y="204" font-size="10" fill="var(--muted)" font-family="inherit">50 元/新增参与者</text>
    <rect x="242" y="92" width="204" height="126" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="116" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">提醒信</text>
    <text x="256" y="140" font-size="10" fill="var(--muted)" font-family="inherit">参与率 +4 个百分点</text>
    <text x="256" y="162" font-size="10" fill="var(--muted)" font-family="inherit">增量 400 人</text>
    <text x="256" y="184" font-size="10" fill="var(--muted)" font-family="inherit">成本 5 元/户，共 50,000 元</text>
    <text x="256" y="204" font-size="10" fill="var(--muted)" font-family="inherit">125 元/新增参与者</text>
    <text x="72" y="248" font-size="10" fill="var(--muted)" font-family="inherit">同样 10,000 人，两种工具的单位新增参与者成本分别为 50 元和 125 元。</text>
    <text x="72" y="274" font-size="10" fill="var(--muted)" font-family="inherit">单位：户、人、元；教学假设，不是实际项目数据。</text>
  </svg>
  <figcaption>图 2：默认加入与提醒信的算例。10,000 名居民中，opt-in 参与 4,000 人、opt-out 参与 8,000 人，增量 4,000 人；改版成本 200,000 元，单位新增参与者 50 元；提醒信每户 5 元、提升 4 个百分点即 400 人，单位新增 125 元。单位为户、人、元，数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-nudge-compare-title fig-nudge-compare-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-nudge-compare-title">试验效应、规模化效应与三年后效应的对比</title>
    <desc id="fig-nudge-compare-desc">小规模 RCT 中默认效应为 +40 个百分点；规模化后可能降到 +20 个百分点；三年后进一步降到 +10 个百分点。教学对比图，展示效应随规模和时间的衰减。</desc>
    <rect x="14" y="38" width="432" height="48" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="67" font-size="10.5" fill="var(--text)" font-family="inherit">同一默认干预在不同阶段的效应，不是同一个数字</text>
    <rect x="48" y="118" width="72" height="112" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="184" y="146" width="72" height="84" fill="var(--accent)" opacity="0.55"></rect>
    <rect x="320" y="174" width="72" height="56" fill="var(--accent)" opacity="0.35"></rect>
    <line x1="40" y1="230" x2="420" y2="230" stroke="var(--border)" stroke-width="1"></line>
    <text x="84" y="109" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">+40pp</text>
    <text x="220" y="137" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">+30pp</text>
    <text x="356" y="165" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">+20pp</text>
    <text x="84" y="250" font-size="9.6" text-anchor="middle" fill="var(--muted)" font-family="inherit">小规模 RCT</text>
    <text x="220" y="250" font-size="9.6" text-anchor="middle" fill="var(--muted)" font-family="inherit">规模化</text>
    <text x="356" y="250" font-size="9.6" text-anchor="middle" fill="var(--muted)" font-family="inherit">三年后</text>
    <rect x="14" y="272" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="296" font-size="10" fill="var(--muted)" font-family="inherit">效应衰减不自动等于失败；要区分实施质量下降、对象变化和真实持续效应。</text>
  </svg>
  <figcaption>图 3：试验效应、规模化效应与三年后效应的对比。小规模 RCT 的默认效应为 +40 个百分点，规模化后可能为 +30，三年后为 +20；效应随规模和时间衰减。教学对比图，数字为假设，不代表任何具体项目。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-nudge-boundary-title fig-nudge-boundary-desc" viewBox="0 0 460 340" width="100%">
    <title id="fig-nudge-boundary-title">行为干预的六个适用边界</title>
    <desc id="fig-nudge-boundary-desc">检查外部有效性、实施保真度、结果指标、持续性与外溢、发表偏差、伦理与同意；任一项改变，试验效应和推广价值都会变。教学边界清单。</desc>
    <rect x="14" y="34" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="58" font-size="10.3" fill="var(--text)" font-family="inherit">1. 外部有效性：对象、地区、服务流程不同，效应可能不复制</text>
    <rect x="14" y="80" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="104" font-size="10.3" fill="var(--text)" font-family="inherit">2. 实施保真度：规模化后人员、培训和监督是否跟得上</text>
    <rect x="14" y="126" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="150" font-size="10.3" fill="var(--text)" font-family="inherit">3. 结果指标：参与率上升不等于待遇改善或错误率下降</text>
    <rect x="14" y="172" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="196" font-size="10.3" fill="var(--text)" font-family="inherit">4. 持续性与外溢：效应会衰减吗？会挤占他人时间或带动家庭吗？</text>
    <rect x="14" y="218" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="242" font-size="10.3" fill="var(--text)" font-family="inherit">5. 发表偏差：只发表显著结果，会把平均效应抬高</text>
    <rect x="14" y="264" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="288" font-size="10.3" fill="var(--text)" font-family="inherit">6. 伦理与同意：默认加入、认知偏差利用与脆弱群体保护</text>
    <text x="28" y="326" font-size="10" fill="var(--muted)" font-family="inherit">六项都改变结论；统计显著不等于值得推广。</text>
  </svg>
  <figcaption>图 4：行为干预的六个适用边界。外部有效性、实施保真度、结果指标、持续性与外溢、发表偏差、伦理与同意会改变试验效应和推广价值；教学边界清单，不是伦理审查或政策模板。</figcaption>
</figure>

## 常见误解

**“默认越强越好。”** 默认能提高参与率，但也可能把不合适的人带入计划、增加后续退出成本，甚至侵犯自主选择。默认的合法性取决于透明度、可退出性和实际服务质量[1][2]。

**“RCT 显著就说明可以推广。”** 显著只说明在这个样本、这个实施条件下效应不太可能为零；规模化后的对象构成、实施质量和成本都会变，外部有效性要单独检验[2][3]。

**“参与率提高就是成功。”** 参与只是中间结果。若参与者没有拿到待遇、错误率上升或成本转嫁给基层，参与率上升可能只是把工作从表格前移到柜台后（本文判断）。

**“发表的平均效应就是真实效应。”** 期刊更可能发表显著结果，未发表的无效应试验会让公开平均偏高；评估时要考虑发表偏差和预注册[3]。

### 决策单：默认选项与选择架构、RCT、成本效果与样本量、持续性、异质性与推广边界 怎么放进同一张表

这张单子不为《默认选项、助推与公共服务：行为干预的效应与边界》复述定义，而是把“默认选项与选择架构”“RCT、成本效果与样本量”“持续性、异质性与推广边界”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，默认选项与选择架构的哪一种变化会让持续性、异质性与推广边界改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住默认选项与选择架构的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和RCT、成本效果与样本量的边界在哪里？““默认越强越好。””这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写RCT、成本效果与样本量与持续性、异质性与推广边界的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-046｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-046｜最后写反证。若默认选项与选择架构上升而持续性、异质性与推广边界没有按预期变化，可能是RCT、成本效果与样本量被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-046｜再把制度放回来。默认选项与选择架构不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-046｜如果只能保留一行，就保留持续性、异质性与推广边界的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-046｜这张单子不是一次性作业。每读到一个新数字，就回到“默认选项与选择架构”或“持续性、异质性与推广边界”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-046｜存档时把《默认选项、助推与公共服务：行为干预的效应与边界》的“默认选项与选择架构”与“持续性、异质性与推广边界”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-046｜来源怎么用：完整出处见文末来源。这条来自World Bank，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 关联

- 与 **ECO-030 行为、实验与公共服务** 的关系：母文给出行为经济学、实验方法和公共服务设计的总体框架；本文把默认效应、成本效果和推广边界写成可计算的评估账。
- 与 **RES-015 研究设计与因果识别** 的关系：RCT 的识别逻辑、样本量和多重比较需要与研究设计规范配合。
- 与 **RES-023 外部有效性与复制** 的关系：试验结果能否推广，取决于对象、实施和情境，而不是只看显著性。
- 与 **ECO-038 外部性、庇古税与总量控制** 的关系：行为干预也可能有外溢和挤出，评估时要看社会净效果，而不只是参与者增量。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 概念辨别：默认选项、提醒信和传统宣传分别改变了选择架构的哪一部分？为什么“参与率提高”不能单独证明干预成功？
2. 计算：某项目 20,000 名符合条件者，opt-in 参与率 30%，opt-out 参与率 55%，改版成本 500,000 元。增量参与者是多少？单位新增参与者成本是多少？若提醒信提升 3 个百分点、每户 4 元，单位新增成本是多少？
3. 适用条件：某地 RCT 显示提醒信提高参与率 5 个百分点，但试点只有 3 个服务点、工作人员由研究团队直接培训。列出三项在推广前必须检验的条件，并说明各自会怎样改变效应。
4. 用 100 字说明“默认选项、助推与公共服务：行为干预的效应与边界”里的核心指标，必须写出分母和单位。
5. 把“默认选项与选择架构”与“RCT、成本效果与样本量”各写成一个可观察变量，并指出二者的时间差。
6. 给“持续性、异质性与推广边界”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《默认选项、助推与公共服务：行为干预的效应与边界》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《默认选项、助推与公共服务：行为干预的效应与边界》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《默认选项、助推与公共服务：行为干预的效应与边界》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **反事实演算。** 从《默认选项、助推与公共服务：行为干预的效应与边界》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
11. **图表解读。** 观察图 1“默认选项的作用机制”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
12. **来源复核（高阶）。** 在《默认选项、助推与公共服务：行为干预的效应与边界》中，核心来源[1]《World Development Report 2015: Mind, Society, and Behavior》（World Bank）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 ECO-030 行为、实验与公共服务 的关系：母文给出行为经济学、实验方法和公共服务设计的总体框架；本文把默认效应、成本效果和推广边界写成可计算的评估账。请结合《默认选项、助推与公共服务：行为干预的效应与边界》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 World Bank 的《World Development Report 2015: Mind, Society, and Behavior》（https://www.worldbank.org/en/publication/wdr2015，访问日期 2026-11-23），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 ECO-030 行为、实验与公共服务 的关系：母文给出行为经济学、实验方法和公共服务设计的总体框架；本文把默认效应、成本效果和推广边界写成可计算的评估账。结合本文的核心内容：选择架构（choice architecture）指选项的呈现方式：默认、顺序、措辞、截止日期和办理流程都会影响选择，即使没有改变选项本身。 作答时还应写出边界或反例：随机化必须可信：若对象可以自选处理、工作人员知道分组并区别对待，估计会有选择偏差[1]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-046-01"></div>

<div data-photo="PH-ECO-046-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] World Bank | 用于核对行为经济学把心理、社会与情境因素带入发展政策，默认、提醒和社会规范可以改变选择，但干预效果受情境与实施影响；正文参与率、成本与样本量为教学假设。 |
| [2] OECD Publishing | 用于核对行为洞察在公共服务中的应用需要试验证据、实施能力与伦理审视，且规模化会改变效果和成本；正文不引用具体国家项目数据。 |
| [3] Behavioural Insights Team | 用于核对 EAST 框架把行为干预分为 Easy、Attractive、Social、Timely 四类，默认与减少步骤属于 Easy，提醒与时机属于 Timely；正文不把框架当成万能清单。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Access to clean fuels and technologies for cooking (% of population)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“HOI: Mathematics Proficiency Level 2, Public schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“HOI: Mathematics Proficiency Level 3, Public schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“HOI: Reading Proficiency Level 2, Public schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“HOI: Reading Proficiency Level 3, Public schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Travel services (% of service exports, BoP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. World Bank, *World Development Report 2015: Mind, Society, and Behavior*. https://www.worldbank.org/en/publication/wdr2015
2. OECD, *Behavioural Insights and Public Policy: Lessons from Around the World*. https://doi.org/10.1787/9789264270480-en
3. Behavioural Insights Team, *EAST: Four Simple Ways to Apply Behavioural Insights*. https://www.bi.team/publications/east-four-simple-ways-to-apply-behavioural-insights/
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Access to clean fuels and technologies for cooking (% of population) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EG.CFT.ACCS.ZS>（访问日期：2026-12-19）
8. World Bank. *HOI: Mathematics Proficiency Level 2, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Math.pl_2.pub>（访问日期：2026-12-19）
9. World Bank. *HOI: Mathematics Proficiency Level 3, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Math.pl_3.pub>（访问日期：2026-12-19）
10. World Bank. *HOI: Reading Proficiency Level 2, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Read.pl_2.pub>（访问日期：2026-12-19）
11. World Bank. *HOI: Reading Proficiency Level 3, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Read.pl_3.pub>（访问日期：2026-12-19）
12. World Bank. *Travel services (% of service exports, BoP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BX.GSR.TRVL.ZS>（访问日期：2026-12-19）
