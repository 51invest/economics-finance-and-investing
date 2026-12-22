---
lang: zh-CN
title: 频率与时间对齐
slug: frequency-and-time-alignment
summary: 不同频率的序列要先统一参考期与可得信息；高频汇总通常较稳，低频拆分依赖假设，发布时点和时区也会改变日期。
---


## 研究问题

月度指标、季度 GDP 和年度基准常被放进同一张图或同一个回归，但它们的参考期、发布时点和修订历史并不相同。本文要回答：怎样把不同频率的序列对齐到共同期间，何时可以相加、何时只能估计，以及发布时滞和时区如何影响“当时可得”的数据。文中数字、发布日期和时区均为教学假设，不是实际观测。

## 数据

对齐的第一步是写明每条序列的参考期、频率和发布时间。下表用三条假设序列说明：月度流量按月记录，季度流量按季记录，年度基准按年记录；三者的覆盖范围和定义假设一致，且都按未季调的原值记录；金额以人民币计，数值都是教学假设。

| 序列 | 定义 | 单位 | 频率 | 参考期 | 发布时滞（假设） | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| 月度流量 | 当月发生额 | 亿元/月 | 月度 | 日历月 | 30 天 | 不适用（教学假设） |
| 季度流量 | 当季发生额 | 亿元/季 | 季度 | 日历季 | 60 天 | 不适用（教学假设） |
| 年度基准 | 当年发生额 | 亿元/年 | 年度 | 日历年 | 90 天 | 不适用（教学假设） |

基准化保证同一目标变量在不同频率下相互一致，插值是在已知值之间估计中间值，时间分配把低频基准拆成更高频观测，日历化只是时间分配的特例——这套定义取自 Statistics Canada 的术语说明[1]。

## 方法与假设

先确定目标频率和共同样本，再决定转换方向。高频到低频通常是汇总：流量可直接相加，存量取期末值（或按分析目的取平均）；比率与价格序列（如日度利率）既不能相加，也不必都取期末，可按约定权重取平均，或取期末最后可得观测，方法必须写明，而对日度观测做不加权平均本身就是一种权重选择。指数不能简单相加，需要权重。低频到高频则是拆分：插值只保证经过已知点，时间分配还要求高频值汇总后等于低频基准；两者都引入假设，输出应标为估计值，而不是新观测。

还要区分参考期与发布时点。发布时滞通常意味着期末没有当期数据；回测只能用当时已发布的数据版本，不能用后来修订的完整序列。时间戳应记录时区或 UTC 偏移：同一发布时刻在不同时区可能落在不同当地日期。共同期间可取交集或并集，但并集中的缺失必须保留标记，不能填零；把缺值的那一期整体剔除出共同样本也是有效处理，剔除还是估计必须写明。

公布安排本身也是数据使用条件的一部分：IMF 的 SDDS 把数据覆盖、周期性与及时性、预先发布日历和公众获取列为传播维度[2]。

## 结果

假设月度流量 1 月为 100、2 月为 110、3 月为 120，则第一季度合计 `100 + 110 + 120 = 330`，与假设的季度值 330 一致。第二季度为 340，四个季度 330、340、350、360 合计 1380，与年度基准 1380 一致。此时两者相容。

若 3 月缺失，但已知第一季度为 330，则 3 月的隐含值为 `330 - 100 - 110 = 120`。这是由季度总量倒推的估计，非独立观测；若没有季度值，用 2 月的 110 延续，则第一季度估计为 320，误差为 10。

若只有年度 1380，把每季平摊为 `1380 / 4 = 345`，四个季度仍合计 1380，但没有任何一个季度是观测值。插值曲线可以更平滑，却不能消除不确定性；应同时报告方法与区间，而不是把 345 当作事实。

发布时点例：假设季度数据在季后 60 天发布、月度数据滞后 30 天。4 月 15 日时，第一季度 GDP 尚未发布，1 月和 2 月月度值可得；若模型此时使用第一季度 GDP，就使用了未来信息。时区例：假设发布时刻为 2026-04-15 09:00 UTC+8，对应 2026-04-15 01:00 UTC；在 UTC-4 的当地时间为 2026-04-14 21:00，当地日期早一天。记录时必须同时保留时刻和偏移。

<figure>
  <svg role="img" aria-labelledby="fig-freq-title fig-freq-desc" viewBox="0 0 420 200" width="100%">
    <title id="fig-freq-title">三个序列的参考期与发布时滞</title>
    <desc id="fig-freq-desc">三条水平带，每月份十二像素。月度流量参考期一带长十二像素，后接三十天即三十六像素宽的时滞段；季度流量参考期带长三十六像素，时滞段七十二像素；年度基准参考期带长一百四十四像素，时滞段一百零八像素。三者起点相同但可用时间依次落后。</desc>
    <g fill="var(--accent)">
      <rect x="60" y="60" width="12" height="18"></rect>
      <rect x="72" y="60" width="36" height="18" opacity="0.5"></rect>
    </g>
    <g fill="var(--accent)" opacity="0.85">
      <rect x="60" y="100" width="36" height="18"></rect>
      <rect x="96" y="100" width="72" height="18" opacity="0.5"></rect>
    </g>
    <g fill="var(--accent)" opacity="0.7">
      <rect x="60" y="140" width="144" height="18"></rect>
      <rect x="204" y="140" width="108" height="18" opacity="0.5"></rect>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">参考期（实心，12 像素每月）与发布时滞（半透明）</text>
      <text x="60" y="56">月度流量：参考期 1 月</text>
      <text x="60" y="96">季度流量：参考期 3 月</text>
      <text x="60" y="136">年度基准：参考期 12 月</text>
      <text x="82" y="76">+30 天</text>
      <text x="106" y="128">+60 天</text>
      <text x="214" y="168">+90 天</text>
    </g>
  </svg>
  <figcaption>图 1：三个教学序列的参考期长度（1/3/12 个月，每月份 12 像素）与发布时滞（30/60/90 天，半透明段）。对齐研究时不仅要把频率折算到同一区间，还要考虑&quot;什么时候才可得&quot;：年度基准比月度流量晚 60 天才发布。时滞为假设值，真实日历以发布机构为准。</figcaption>
</figure>

## 稳健性

至少比较两种对齐：高频汇总与低频基准，以及插值或分配结果与基准；报告差异。比较实时版本与最新修订版本，检查结论是否依赖修订。更换目标频率、样本窗口和期间端点（期末、期中或平均），检查稳定性。还要检查日历效应：交易天数、闰年、复活节和 4-4-5 周历都会让“月”或“季”不可比；夏令时切换会让当地时刻偏移变化。

## 局限

拆分方法依赖模型和指标选择，估计值可能平滑掉真实转折；发布时滞和修订会造成前视偏差；时区缺失可能让日期错一天；定义、覆盖范围和季调方法变化会让不同频率序列不可比。对齐只处理时间与口径，不识别因果，也不能修复样本选择或测量误差。

以下两例取自本站自己的登记文件，是真实的处理选择，不是上文的教学假设。其一：docs/dataset-candidates.json 用世界银行 Pink Sheet 的月度 WTI 名义价格（WTI_MONTHLY）替代原设想的 EIA 日度现货序列，替换理由是接口需要本环境未配置的密钥；这一改动把可研究的问题从日度波动改成月度水平与区间比较，频率不是可自由选择的细节。其二：docs/chart-register.json 的 CHART-010 五经济体同比 CPI／HICP 面板取 2024-01 至 2025-12，因美国序列该月无值整期剔除后只余 23 个观测，且共同窗口止于 2025-12——欧元区 HICP 年率序列在此结束，2026 年的方法变更在其后。单一序列的终止时点会截断整个共同样本，这类截断必须写进图注与说明，不能靠延长其他序列来掩盖。

时区换算的基准按 NIST 的说明：UTC 以 24 小时制显示，是美国官方时间基准，美国各时区以相对 UTC 的偏移表示，例如 EST 为 UTC−5、PST 为 UTC−8[3]。

## 复现

记录目标频率、汇总函数、插值或分配方法及其约束、样本窗口、是否使用实时版本、每条发布的时刻与 UTC 偏移、季调状态和修订政策；保存原始数据与转换代码；对每个派生值标注“观测”“汇总”或“估计”。

## 结论强度

频率对齐和汇总属于描述性处理；插值和时间分配是模型输出，不是新增观测。可以说“在给定基准和假设下，季度合计为 330”，不能说“3 月实际值必为 120”；也不能因为对齐后的序列相关，就推断因果关系。

### 决策单：数据频率、时间对齐、插值与分配 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《频率与时间对齐》时，把“数据频率”“时间对齐”“插值与分配”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是研究文，先分清问题、识别策略和可复现结果。

先写数据频率的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和时间对齐是不是同一层次。

接着写时间对齐与插值与分配的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-003｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-003｜最后写反证：若换样本、换时期或换度量，插值与分配消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-003｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-003｜如果只能保留一行，就保留插值与分配的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-003｜这张单子不是一次性作业。每读到一个新数字，就回到“数据频率”或“插值与分配”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-003｜存档时把《频率与时间对齐》的“数据频率”与“插值与分配”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-003｜来源怎么用：完整出处见文末来源。这条来自Statistics Canada，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 关联

- 必需先修：数据单位与统计口径（RES-001）。
- 相关与推荐阅读：存量与流量（RES-002）、季调与数据修订（RES-004）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">频率与时间对齐：机制链</title>
    <desc id="fig-batch-chain-desc">频率与时间对齐 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">频率与时间对齐：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不同频率的序列要先统</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">一参考期与可得信息…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">不同频率的序列要先</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">统一参考期与可得信</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">息；高频汇总通常较</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">稳，低频拆分依赖假</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">设，发布时点和时区…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：月度指标、</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">季度 GDP 和年度基准…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：月度指标</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、季度 GDP</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">和年度基准常被放进</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同一张图或同一个回</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">归，但它们的参考期…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">对齐的第一步是写明每</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">条序列的参考期、频率…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">对齐的第一步是写明</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">每条序列的参考期、</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">频率和发布时间。下</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">表用三条假设序列说</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">明：月度流量按月记…</text>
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
  <figcaption>图 2：频率与时间对齐的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">频率与时间对齐：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">频率与时间对齐：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">拆分方法依赖模型和指标选择，估计</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值可能平滑掉真实转折；发布时滞和</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">修订会造成前视偏差；时区缺失可能</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">让日期错一天；定义、覆盖范围和季…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：数据单位与统计口径（RES</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-001）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：频率与时间对齐的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">频率与时间对齐：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">频率与时间对齐：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">不同频率的序列要先统一参</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">考期与可得信息；高频汇总…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">拆分方法依赖模型和指标选</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">择，估计值可能平滑掉真实…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：数据单位与统计口径（RES-00</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1）。</text>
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
  <figcaption>图 4：频率与时间对齐的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 月度流量为 100、110、120，季度值为 330。季度合计是多少？若月度序列其实是指数，可以直接相加吗？
2. 年度基准为 1380，按四季平摊。每季是多少？这样能恢复真实季度路径吗？
3. 发布时刻为 2026-04-15 09:00 UTC+8。换算为 UTC 是哪一刻？在 UTC-4 的当地日期是哪一天？
4. 用 100 字说明《频率与时间对齐》里的核心指标，必须写出分母和单位。
5. 把“数据频率”与“时间对齐”各写成一个可观察变量，并指出二者的时间差。
6. 给“插值与分配”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《频率与时间对齐》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《频率与时间对齐》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《频率与时间对齐》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《频率与时间对齐》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. **证据分级。** 从《频率与时间对齐》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
12. **来源复核（高阶）。** 在《频率与时间对齐》中，核心来源[1]《Benchmarking and related techniques (Statistics Canada Quality Guidelines, Catalogu…》（Statistics Canada）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：数据单位与统计口径（RES-001）。请结合《频率与时间对齐》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 合计为 330，与季度值一致。若月度序列是指数，水平不能相加，应先换算为流量或增长率。

**2.** 每季 `1380 / 4 = 345`；只能保证合计一致，不能恢复真实季度路径，345 是估计值。

**3.** UTC 为 2026-04-15 01:00；UTC-4 当地时间为 2026-04-14 21:00，当地日期是 4 月 14 日。

**12.** 参考答案：来源[1]为 Statistics Canada 的《Benchmarking and related techniques (Statistics Canada Quality Guidelines, Catalogue 12-539-X)》（https://www150.statcan.gc.ca/n1/pub/12-539-x/2009001/benchmarking-etalonnage-eng.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：数据单位与统计口径（RES-001）。结合本文的核心内容：不同频率的序列要先统一参考期与可得信息；高频汇总通常较稳，低频拆分依赖假设，发布时点和时区也会改变日期。 作答时还应写出边界或反例：不同频率的序列要先统一参考期与可得信息；高频汇总通常较稳，低频拆分依赖假设，发布时点和时区也会改变日期。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Statistics Canada | 基准化保证不同频率的同一目标序列相互一致；插值估计已知值之间的中间值；时间分配把低频基准拆成更高频观测；日历化是时间分配的特例。 |
| [2] International Monetary Fund | SDDS 的公布维度包括数据覆盖、周期性与及时性、预先发布日历和公众获取；发布安排是数据使用条件的一部分。 |
| [3] National Institute of Standards and Technology | UTC 以 24 小时制显示，是美国官方时间基准；美国时区以相对 UTC 的偏移表示，例如 EST 为 UTC−5、PST 为 UTC−8。 |
| [4] NIST | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Carbon dioxide (CO2) emissions from Power Industry (Energy) (Mt CO2e)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Alignment of aid to education (% of total international aid to education)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNICEF to Sierra Leone (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNICEF to Tajikistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to basic education, USAID to Vietnam (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-003-01"></div>

## 来源

1. Statistics Canada. “Benchmarking and related techniques.” *Statistics Canada Quality Guidelines*, Catalogue 12-539-X. <https://www150.statcan.gc.ca/n1/pub/12-539-x/2009001/benchmarking-etalonnage-eng.htm>（访问日期：2026-10-30）
2. International Monetary Fund. “Dissemination Standards Bulletin Board: Special Data Dissemination Standard, introduction.” <https://dsbb.imf.org/sdds/introduction>（访问日期：2026-10-30）
3. National Institute of Standards and Technology and United States Naval Observatory. “Time.gov: Official U.S. Time.” <https://nist.time.gov/>（访问日期：2026-10-30）
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Carbon dioxide (CO2) emissions from Power Industry (Energy) (Mt CO2e) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.CO2.PI.MT.CE.AR5>（访问日期：2026-12-19）
8. World Bank. *Alignment of aid to education (% of total international aid to education) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1_AID.ALIGNMENT>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, UNICEF to Sierra Leone (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_SLE.BAS.AID.UNICEF>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, UNICEF to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_TJK.BAS.AID.UNICEF>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, USAID to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_VNM.BAS.AID.USAID>（访问日期：2026-12-19）
