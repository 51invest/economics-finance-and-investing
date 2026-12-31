---
lang: zh-CN
title: "数据版本、管道与复现实验"
slug: data-versioning-pipelines-and-reproducible-experiments
summary: "复现不是把 notebook 再跑一遍，而是固定数据、代码、环境和随机种子，并让每一步都可审计。"
---

## 定义

**数据版本**是对某一时点数据内容和结构的不可变标识，通常用哈希、快照或版本库记录。**管道**（pipeline）是把摄取、验证、转换、建模和输出串起来的可执行流程；**复现实验**指用相同输入、代码、环境和随机种子得到相同或可解释的结果。原始数据应只读保存，清洗和派生数据可以重建，结果要带运行记录。

## 直觉

复现实验像照着菜谱再做一遍同一道菜：食材批次、火候、锅具和操作顺序都要记录，否则味道变了也不知道为什么。数据版本是“食材批次”，代码提交是“火候与步骤”，运行环境是“锅具”，随机种子是“操作顺序”。只保存最终报表，不保存原料和步骤，别人就无法判断结果是配方有效，还是这次恰好成功。可复现不是“再跑一次能出数”，而是“换一个人、换一台机器，按记录能得出同一结论”。

## 机制

最小管道分五步：摄取时记录来源、时间和校验和；验证时检查 schema、缺失、重复、范围和单位；转换时把每一步写成函数并保存中间表；建模时固定随机种子和超参数；输出时保存结果、日志和环境锁文件。CI 可以在每次提交重跑测试和小样本，数据漂移监控比较分布和关键统计。审计记录要能回答“这份结果由哪份数据、哪版代码、在什么环境下产生”[1][2]。

## 例子与计算

假设一份月度销售表有 100 万行，原始文件哈希为 A；清洗后删除 2% 重复、补 0.5% 缺失，得到派生表哈希 B；模型输出为 C。若供应商重发了同一月份文件，哈希变为 A'，但行数只多 3 行，校验和会提示变化。若环境从 Python 3.11 升到 3.12，浮点库版本变化可能让结果在小数末位不同；固定 lock 文件可定位差异。若随机种子未固定，交叉验证分数可能波动 0.3 个百分点，不能判断模型是否真的改进。以上为教学示例。

## 第二个算例：数据版本与指标漂移

假设研究用 2026-09 版数据训练模型，样本 1,000 条，AUC 0.80；2026-10 版新增 100 条，主要是新客户，AUC 降到 0.78。若只看最终报表，会以为模型退化；把数据版本固定后重跑，发现旧版上的 AUC 仍是 0.80，差异来自样本构成，而不是代码。若新增样本中违约率从 5% 升到 8%，而模型阈值不变，召回率会上升、精确率会下降；这不是模型变好或变坏，而是分布变了。记录应包含数据哈希、样本期间、预处理版本、随机种子和评估指标定义；缺少任何一项，0.80 与 0.78 的差异都无法解释。以上为教学假设。

## 边界与误区

第一，能跑通不等于可复现：没有固定数据和环境，换台机器就可能不同。第二，notebook 的隐藏状态会让“从头运行”与当前输出不一致；应按顺序执行或改用脚本。第三，版本控制只存代码不存大数据时，要单独记录数据快照和校验和。第四，数据许可和隐私限制可能阻止共享原始数据，需提供合成样本或访问控制。第五，复现只证明结果可重算，不证明数据正确或方法有效。

## 失败模式

第一种失败是用“最新数据”复现旧结果：数据一更新，样本、特征和标签都变了，结果当然不同。第二种失败是依赖 Notebook 的隐藏状态：单元格执行顺序不同，变量被覆盖，重启后结果就变；应把管道写成可从头运行的脚本。第三种失败是随机种子和环境未固定：同一份代码在不同库版本、不同并行度下可能给出不同结果。第四种失败是数据泄漏：预处理时用了未来信息，或训练集与测试集重叠，指标虚高且无法复现。第五种失败是只记录结果、不记录失败：被删掉的异常值、临时改的参数和未采用的模型，都是理解结果的一部分。

## 三问自检

第一，数据版本是否可用哈希或快照唯一识别，样本期间和预处理是否固定？第二，代码能否从空环境一键重跑，随机种子、依赖版本和并行设置是否记录？第三，评估指标的定义、测试集和基准是否写清，是否检查了数据泄漏？三问都通过，才谈得上“复现”；否则只是“这次跑出来了”。

## 相邻概念与反例

可复现容易和可重复、可复制混淆。可复现指同一团队用同一数据和代码得到同一结果；可重复指另一团队用新数据或新实验得到一致结论；可复制指独立研究用相同设计得到相同结果。三者的证据强度不同，不能互相替代。反例是“代码能跑就是可复现”：如果数据版本未固定、随机种子未记录、依赖版本漂移，换一台机器结果就会变；能跑一次不等于可复现。另一个反例是“结果相同就是复制成功”：如果两个研究共用同一份有偏数据，结果相同只证明数据一致，不证明结论稳健。比较研究时，应区分数据复现、代码复现和结论复制，并记录失败与偏离。

## 适用边界

本文的数据版本与可复现框架适用于数据可快照、依赖可锁定、随机种子可记录、且运行环境可容器化的研究。若数据受许可限制不能共享、实验依赖专用硬件，或结果依赖实时市场状态，完全复现可能不可行。它不适用于把代码仓库当作数据版本，也不适用于用一次成功运行证明稳健。使用时先固定数据快照和依赖、再记录种子和环境，并用独立目录重跑；可复现不等于结论可复制。

最后，许可受限的数据应至少保留合成样本和校验和，让外部研究者能复现代码路径。

并标注数据许可与版本。

## 关联

- 继续读：预注册、复现包与可复现性检查（RES-081）。
- RES-008 可复现研究流程：本文的相邻主文，先读它再读本补篇。
- RES-003 频率与时间对齐：本文的相邻主文，先读它再读本补篇。
- RES-004 季调与数据修订：本文的相邻主文，先读它再读本补篇。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料说明

本文用 Office for National Statistics (Best Practice and Impact)、National Institute of Standards and Technology、NIST Physical Measurement Laboratory 核对定义、制度或统计口径；具体条款、数字与日期以来源原文为准[1][2][3]。

## 研究问题

数据版本、流水线和可复现实验要回答的是“同一个研究问题，换一台机器、换一天重跑，能不能得到同一结果”。如果不能，结论就不能当成稳定证据。

## 数据

需要原始数据、抓取时间、版本号、清洗规则、缺失值处理、样本筛选和许可信息。数据源修订或口径变化必须留下差异记录，不能覆盖旧版本。

## 方法

把抓取、清洗、特征、建模和评估拆成有输入的步骤；每一步记录参数、随机种子、依赖版本和输出摘要。用内容哈希而不是文件名判断版本。

## 结果

结果要同时报告点估计、区间、样本量和失败运行；只报成功运行会隐藏选择偏差。复现实验应能在干净环境中从原始数据重跑。

## 稳健性与局限

换时间窗、换样本、换参数、换随机种子，检查结论方向和量级是否稳定。若结果对合理改动敏感，只能写成条件性结论。

## 复现检查清单

保留环境锁定文件、数据版本、脚本、参数、随机种子和输出哈希；至少让另一个人或另一台机器按清单重跑一次。

## 图解

下面四张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">数据版本、管道与复现实验：机制链</title>
    <desc id="fig-batch-chain-desc">数据版本、管道与复现实验 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数据版本、管道与复现实验：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">复现不是把 noteboo</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">k 再跑一遍，而是固定…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">复现不是把 notebo</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ok 再跑一遍，而是</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">固定数据、代码、环</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">境和随机种子，并让</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">每一步都可审计。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：数据版本是对某</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">一时点数据内容和结构…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：数据版本是对</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">某一时点数据内容和</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">结构的不可变标识，</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">通常用哈希、快照或</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">版本库记录。管道（…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设一份月度销售表有</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> 100 万行，原始文件…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设一份月度销售表</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">有 100 万行，原始</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">文件哈希为 A；清洗</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">后删除 2%</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">重复、补 0.5%…</text>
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
  <figcaption>图 1：数据版本、管道与复现实验的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">数据版本、管道与复现实验：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数据版本、管道与复现实验：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，能跑通不等于可复现：没有固</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定数据和环境，换台机器就可能不同</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。第二，notebook</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的隐藏状态会让“从头运行”与当前…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，能跑通不等于可复现：没有固</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定数据和环境，换台机器就可能不同</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。第二，notebook</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的隐藏状态会让“从头运行”与当前…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 2：数据版本、管道与复现实验的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">数据版本、管道与复现实验：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数据版本、管道与复现实验：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">复现不是把 notebook</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">再跑一遍，而是固定数据、…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，能跑通不等于可复现</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">：没有固定数据和环境，换…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，能跑通不等于可复现：没有固定数</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">据和环境，换台机器就可能不同。第二，n…</text>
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
  <figcaption>图 3：数据版本、管道与复现实验的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-029-data-versioning-pipelines-and-reproducible-experiments-example-title fig-029-data-versioning-pipelines-and-reproducible-experiments-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-029-data-versioning-pipelines-and-reproducible-experiments-example-title">算例三行卡：数据版本变化：AUC 与样本构成</title>
    <desc id="fig-029-data-versioning-pipelines-and-reproducible-experiments-example-desc">读图路径：三行分别给出关键数字、单位和算例条件；不是市场数据。</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算例三行卡</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单位为文中标注；样本为本文教学假设</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">旧版 AUC</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">0.80</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">2026-09 版，1,000 条</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">新版 AUC</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">0.78</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">2026-10 版，1,100 条</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">样本违约率</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">5% → 8%</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">新增客户改变了分布</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">只看数量关系，不构成预测或投资建议</text>
  </svg>
  <figcaption>图 4：AUC 下降不一定模型退化，先看数据版本和样本构成。单位为文中标注；样本为本文教学假设，不是市场或统计数据；只用于展示数量关系。</figcaption>
</figure>

## 练习

1. **概念辨别：** 概念辨别：为什么“notebook 能跑”不等于可复现？
2. **计算或推理：** 计算：原始 100 万行，删除 2% 重复、补 0.5% 缺失，清洗后约多少行？
3. **适用条件：** 适用条件：数据许可限制共享时，怎样兼顾复现与隐私？
4. 用 100 字说明“数据版本、管道与复现实验”里的核心指标，必须写出分母和单位。
5. 把“原始、清洗、派生与结果”与“管道与校验”各写成一个可观察变量，并指出二者的时间差。
6. 给“环境、随机种子与审计”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《数据版本、管道与复现实验》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《数据版本、管道与复现实验》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《数据版本、管道与复现实验》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“原始、清洗、派生与结果”相关来源是否真的支持原句，一项查反事实是否可证伪。
11. 结合《数据版本、管道与复现实验》：**来源对比。** 比较来源[1]《Quality assurance of code for analysis and research》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
12. **来源复核（高阶）。** 在《数据版本、管道与复现实验》中，核心来源[1]《Quality assurance of code for analysis and research》（Office for National Statistics (Best Pr…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：RES-008 可复现研究流程：本文的相邻主文，先读它再读本补篇。请结合《数据版本、管道与复现实验》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 因为没有固定数据版本、依赖环境和随机种子；隐藏状态、库版本和机器差异都会改变结果。

**2.** 删除 2 万行后 98 万；缺失补值不改变行数，仍约 98 万行（若缺失行保留）。

**3.** 提供合成样本、访问控制、校验和与远程执行环境；在不泄露原始数据的前提下允许复核代码和结果。

**12.** 参考答案：来源[1]为 Office for National Statistics (Best Practice and Impact) 的《Quality assurance of code for analysis and research》（https://best-practice-and-impact.github.io/qa-of-code-guidance/intro.html，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：RES-008 可复现研究流程：本文的相邻主文，先读它再读本补篇。结合本文的核心内容：数据版本是对某一时点数据内容和结构的不可变标识，通常用哈希、快照或版本库记录。 作答时还应写出边界或反例：第一，能跑通不等于可复现：没有固定数据和环境，换台机器就可能不同。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-029-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Office for National Statistics (Best Practice and Impact) | 用于核对“数据版本、管道与复现实验”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] National Institute of Standards and Technology | 用于核对“数据版本、管道与复现实验”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] NIST Physical Measurement Laboratory | 用于核对“数据版本、管道与复现实验”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] NIST | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Final consumption expenditure (% of GDP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Moldova, grade 9, mean competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“PASEC in Madagascar, CM2, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“SACMEQ in Mozambique, grade 5, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“PASEC in Mauritania, grade 5, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Office for National Statistics. *Quality assurance of code for analysis and research*. Office for National Statistics (Best Practice and Impact). Open Government Licence v3.0. <https://best-practice-and-impact.github.io/qa-of-code-guidance/intro.html>（访问日期：2026-10-30）
2. National Institute of Standards and Technology. *NIST Research Data Framework (RDaF), NIST SP 1500-18r2*. National Institute of Standards and Technology. U.S. Government work (public domain), 17 U.S.C. §105. <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/1500-18/NIST.SP.1500-18r2.html>（访问日期：2026-10-30）
3. National Institute of Standards and Technology. *SI Units*. NIST Physical Measurement Laboratory. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.nist.gov/pml/owm/metric-si/si-units>（访问日期：2026-11-21）
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Final consumption expenditure (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NE.CON.TOTL.ZS>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes in Moldova, grade 9, mean competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_MDA.LEAR.TEST.9.MEAN>（访问日期：2026-12-19）
9. World Bank. *PASEC in Madagascar, CM2, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_MDG.PASEC.CM2.MAT>（访问日期：2026-12-19）
10. World Bank. *SACMEQ in Mozambique, grade 5, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_MOZ.SACMEQ.TEST.6.MAT>（访问日期：2026-12-19）
11. World Bank. *PASEC in Mauritania, grade 5, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_MRT.PASEC.5.MAT>（访问日期：2026-12-19）
