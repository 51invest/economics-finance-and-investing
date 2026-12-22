---
lang: zh-CN
title: 建立投资研究流程
slug: investment-research-process
summary: 把“看法”变成可追溯、可证伪的研究档案：先写问题与反证条件，再按 10-K、8-K 与 EDGAR 核对原始文件；示例数字均为假设。
---

## 问题与输出

研究流程要在有限时间里把零散信息变成能被复核、也能被自己推翻的记录。输入是目标与约束、公开申报文件与时间预算；输出是一份研究档案，含研究问题、假设、证据出处、反证条件、更新触发条件和结论分区。它不保证判断正确，只保证过程可追溯。

## 输入与数据要求

- 投资目标、期限与约束（见 INV-001），决定研究深度；
- 公司申报文件：10-K 年报、10-Q 季报、8-K 当前报告，以及“/A”修订版；
- 经审计财务报表与管理层讨论与分析（MD&A）；
- 行业与宏观数据，注明口径与发布日期；
- 估值参数及其来源；
- 时间预算与复盘日期。

## 假设

示例假设：每月投入 8 小时，只覆盖 1 家公司；只用免费公开申报文件；结论期限 12 个月；情景收益 +20%、+3%、-35% 为教学假设；阈值（收入增速 5%、净负债/EBITDA 3.0 倍）为示例，不是行业标准。

## 步骤

1. **写研究问题与决策。** 先写要回答什么、结论会改变哪个决定，避免漫无目的地读材料。
2. **建立年报基线。** 按 10-K 结构读：Business 了解业务，Risk Factors 看公司自认的重大风险（该页原话是 "includes information about significant risks that the company faces, generally listed in order of importance"），Selected Financial Data（原话 "provides certain financial information about the company for the last five years"）与 MD&A 看趋势和管理层解释，最后核对经审计报表 [1]。
3. **设置事件监控。** 多数 8-K 项目须在触发后四个工作日内披露，用于在下一份定期报告前捕捉重大变化——该页原话为 "Companies must file 8-Ks promptly, rather than waiting until their next periodic report" 与 "make most 8-K disclosures within four business days of the triggering event and in some cases even earlier" [2]。
4. **回到原始文件。** 用 EDGAR 按表格类型检索并下载原文（该页原话 "EDGAR presents search results in chronological order and identifies the filings by form types"），区分 10-K、10-Q、8-K 与带"/A"的修订版（原话 "Filings with “/A” appended to the form type code indicate an amendment"），不依赖摘要 [3]。
5. **写假设与反证条件。** 每条结论配一个可观察的推翻条件，例如收入增速连续两季低于 5%，或经营现金流连续两季为负。
6. **做情景与估值。** 至少三种情景，每个关键参数标注来源和取数日期。
7. **分区记录结论。** 事实、推断、观点分栏写，标注文件页码或链接。
8. **按季度复盘。** 对照预测与实际，只追加记录，不改写旧记录。

## 延伸判读

研究流程的价值在于把“观点”变成“可复核的记录”。从 10-K 和 8-K 建立事实底稿，区分管理层叙述与可验证数字；写出核心假设、反证条件和估值区间；每次更新都记录日期、来源和变化原因。流程不保证判断正确，但能防止事后改故事。一个可复现的研究记录，应让另一个人在相同资料下重建你的结论和错误边界。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-005-chain-title fig-inv-005-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-005-chain-title">建立投资研究流程：三段判断链</title>
    <desc id="fig-inv-005-chain-desc">写问题：结论会改变哪个决定；写反证：可观察的推翻条件；分区记录：事实、推断、观点分开</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">写问题</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">结论会改变哪个决定</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">写反证</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">可观察的推翻条件</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">分区记录</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">事实、推断、观点分开</text>
  </svg>
  <figcaption>图 1：建立投资研究流程的三段判断链——写问题 → 写反证 → 分区记录。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 示例

假设某公司研究档案记录：12 个月结论期限；三种情景期末收益 +20%、+3%、-35%；反证条件为“收入增速低于 5% 或经营现金流连续两季为负”。三个月后公司以 8-K 披露更换审计师，触发复核；复核只追加记录并标注“待核实”，不删除旧记录。若当初没写反证条件，这次变更很容易被解释成“短期噪音”而忽略。

## 结果解读

流程的价值在于可追溯与可证伪，而不是预测准确率。本文认为，10-K 的章节顺序可当作一种阅读方法：先理解业务和风险，再看数字，最后看管理层如何解释数字 [1]。定期报告有滞后，8-K 补上重大事件的及时披露 [2]；EDGAR 的表格类型与“/A”标记决定你读到的是不是最新版本 [3]。把事实、推断、观点分开，复盘时能看清错误出在哪一层。

## 失败条件

- 只读新闻稿或二手解读，不核对原始文件；
- 忽略“/A”修订版，或把已修订数字当最终数字；
- 把管理层叙述当事实，不区分解释与报表数据；
- 没有反证条件，结论随价格和叙事漂移；
- 标的过多、时间不足，档案停在半成品；
- 复盘时改写历史记录，使偏差无法被发现；
- 用同一份材料同时支持相反结论。

## 验证

1. 请第二人只凭档案复算关键数字。
2. 用上一期结论对照实际结果，记录偏差原因。
3. 抽查三条结论，确认每条都能指向具体文件与章节。
4. 检查数据版本与取数日期是否过期。

## 复现

研究档案模板至少包含：标的与日期、研究问题、决策关联、关键假设、证据清单（表格类型、提交日期、链接）、反证条件与阈值、情景与参数、结论分区、下次复核日期。他人应能按清单重建推理链。

### 决策单：投资研究流程、年度报告 10-K、重大事件披露 8-K 怎么放进同一张表

这张组合单先写约束，不写观点。读《建立投资研究流程》时先问：组合的负债、期限、税基和可交易范围是什么？“投资研究流程”和“年度报告 10-K”在哪个账户、哪一段期限里比较？这是方法文，先把输入、步骤和失败条件写全。

先写投资研究流程的口径：总收益还是价格收益、税前还是税后、本币还是外币？“把相关关系当成因果关系”多半是把不同账户、不同期限的收益放在一张表上；先统一币种、费用和再平衡频率，再谈优劣。

接着写年度报告 10-K与重大事件披露 8-K的关系：风险预算、相关性、流动性和交易成本各改变多少，最后落到组合的哪一项？若某一环只是假设，就在表里标出来，不要把它写成已实现的事实。

INV-005｜然后把正文组合算例放回同一张表：先抄下币种、费用、再平衡频率和原始数值，按同一口径复算一次，再改一个参数看结果是否翻转。若结果只在某个假设下成立，就把这个假设写在表头；换了假设就翻转的结论，只能作为情景，不能作为配置依据。

INV-005｜最后写反证：若相关性上升、流动性变差、税后收益被费用吃掉，投资研究流程的优势是否还在？把翻转条件写进组合单，才知道什么时候应该减仓、换仓或什么都不做。

INV-005｜再把负债和期限放进来。长期负债配短久期资产、浮动负债配固定收益，都会让“平均收益”在某个时点失效；组合单要写现金流到期表，不能只写预期收益和波动率。

INV-005｜如果只能保留一行，就保留重大事件披露 8-K的再平衡规则：什么信号触发、多久检查一次、交易成本上限是多少。其余解释可以压缩，这一行不能省；它决定这套配置能不能被持续执行。

INV-005｜这张单子不是一次性作业。每读到一个新数字，就回到“投资研究流程”或“重大事件披露 8-K”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

INV-005｜存档时把《建立投资研究流程》的“投资研究流程”与“重大事件披露 8-K”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

INV-005｜来源怎么用：完整出处见文末来源。这条来自U.S. Securities and Exchange Commission，只支撑方法或口径，不构成投资建议。引用时把作者、标题、年份和访问日期写全，别把历史示例当成未来收益。

## 边界算例：一份 10-K 风险因素，能不能推翻研究假设

设研究假设“需求增长带动毛利率上升”，10-K 披露主要客户占收入 40%、单一供应商占采购 60%；若客户砍单 20%，收入降 8%，毛利率因固定成本下降 2 个百分点，原假设被削弱。若 8-K 在季度结束后披露大客户续约，收入只降 2%，假设仍需观察。若只用新闻标题验证，不读原始文件，会把“续约”写成“需求转弱”或反之。

反转条件是“风险披露是模板化清单”：10-K 风险因素按重要性列示，但不保证每一条都量化；必须回到报表、客户集中度和现金流。边界在于，研究流程把看法变成可证伪档案；单条信息不能替代假设、反证条件和更新记录。

以上数字均为教学假设，不是公司披露。

## 关联

- 必需先修：写一份投资目标与约束（INV-001）。
- 相关与推荐阅读：收益风险与成本的取舍（INV-002）、选择投资基准（INV-004）、数据单位与统计口径（RES-001）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">建立投资研究流程：机制链</title>
    <desc id="fig-batch-chain-desc">建立投资研究流程 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">建立投资研究流程：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">把“看法”变成可追溯</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">、可证伪的研究档案…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把“看法”变成可追</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">溯、可证伪的研究档</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">案：先写问题与反证</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">前提，再按 10-K、8</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-K 与 EDGAR…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：研究流程</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">要在有限时间里把零散…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：研究流</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">程要在有限时间里把</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">零散信息变成能被复</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">核、也能被自己推翻</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的记录。输入是目标…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">投资目标、期限与约束</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">（见 INV-001），决定…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">投资目标、期限与约</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">束（见 INV-001），</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">决定研究深度；</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">公司申报文件：10-K</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 年报、10-Q…</text>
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
  <figcaption>图 2：建立投资研究流程的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">建立投资研究流程：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">建立投资研究流程：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">只读新闻稿或二手解读，不核对原始</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">文件； 忽略“/A”修订版，或把已修订</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数字当最终数字； 把管理层叙述当</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">事实，不区分解释与报表数据…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：写一份投资目标与约束（I</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">NV-001）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：建立投资研究流程的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">建立投资研究流程：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">建立投资研究流程：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把“看法”变成可追溯、可</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">证伪的研究档案：先写问题…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">只读新闻稿或二手解读，不</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">核对原始文件； 忽略“/A”…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：写一份投资目标与约束（INV-0</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">01）。</text>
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
  <figcaption>图 4：建立投资研究流程的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **章节定位。** 10-K 中哪一部分最直接列出公司自己认为的重大风险？
2. **时效性。** 8-K 与 10-Q 在披露时点上有什么差别？
3. **反证条件。** 为什么结论必须配一条可观察的推翻条件？
4. 用本文的框架说明「投资研究流程」与「年度报告 10-K」之间的因果链，并给出一个可观察指标。
5. 结合《建立投资研究流程》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“投资研究流程”的常见误读，用一个反例或数量级估算说明它为什么不成立。
7. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“投资研究流程”相关来源是否真的支持原句，一项查反事实是否可证伪。
8. **来源复核（高阶）。** 在《建立投资研究流程》中，核心来源[1]《How to Read a 10-K》（Investor.gov (U.S. Securities and Excha…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：必需先修：写一份投资目标与约束（INV-001）。请结合《建立投资研究流程》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《建立投资研究流程》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《建立投资研究流程》的图 1：建立投资研究流程：三段判断链。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** Risk Factors（风险因素），通常按重要性排列。

**2.** 8-K 针对重大事件，多数须在触发后四个工作日内提交，部分情形更早；10-Q 是季度定期报告。

**3.** 把观点变成可检验的假设，减少事后合理化，也让复盘能判断错误来自假设、证据还是推理。

**8.** 参考答案：来源[1]为 Investor.gov (U.S. Securities and Exchange Commission) 的《How to Read a 10-K》（https://www.investor.gov/introduction-investing/getting-started/researching-investments/how-read-10-k，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：必需先修：写一份投资目标与约束（INV-001）。结合本文的核心内容：把“看法”变成可追溯、可证伪的研究档案：先写问题与反证条件，再按 10-K、8-K 与 EDGAR 核对原始文件；示例数字均为假设。 作答时还应写出边界或反例：设研究假设“需求增长带动毛利率上升”，10-K 披露主要客户占收入 40%、单一供应商占采购 60%；若客户砍单 20%，收入降 8%，毛利率因固定成本下降 2 个百分点，原假设被削弱。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：把“看法”变成可追溯、可证伪的研究档案：先写问题与反证条件，再按 10-K、8-K 与 EDGAR 核对原始文件；示例数字均为假设。 边界或前提：设研究假设“需求增长带动毛利率上升”，10-K 披露主要客户占收入 40%、单一供应商占采购 60%；若客户砍单 20%，收入降 8%，毛利率因固定成本下降 2 个百分点，原假设被削弱。

**11.** 参考答案：图 1「建立投资研究流程：三段判断链」。图注：图 1：建立投资研究流程的三段判断链——写问题 → 写反证 → 分区记录。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-005-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Investor.gov (U.S. Securities and Exchange Commission) | 10-K 的组成与顺序（逐字）：Risk Factors 一节 "includes information about significant risks that the company faces, generally listed in order of importance"，Selected Financial Data 一节 "provides certain financial information about the company for the last five years"。原记录所称"按重要性排列"即页面这句 order of importance；"经审计财务报表"该页另有用语 audited，本节未把 MD&A 的完整标题逐字列出时以页面板块名称为准。 |
| [2] Investor.gov (U.S. Securities and Exchange Commission) | 8-K 的时效（逐字）："Companies must file 8-Ks promptly, rather than waiting until their next periodic report" 与 "Companies are required to make most 8-K disclosures within four business days of the triggering event and in some cases even earlier"。原记录的"四个工作日（部分情形更早）"即这句 four business days and in some cases even earlier；该页同时声明这份 Investor Bulletin 未涵盖全部必须披露事项。 |
| [3] Investor.gov (U.S. Securities and Exchange Commission) | EDGAR 的表格类型标注（逐字）："EDGAR presents search results in chronological order and identifies the filings by form types"，"the form type for the annual report on Form 10-K filed by domestic public companies is “10-K.”"，以及 "Filings with “/A” appended to the form type code indicate an amendment"（例："10-K/A"）。 |
| [4] OpenStax | 用于核对本文关于「投资研究流程」与「年度报告 10-K」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“B-READY: Labor Pillar 3: Operational Efficiency of Labor Regulations and Public Services in Practice”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Methane (CH4) emissions from Building (Energy) (Mt CO2e)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Nitrous oxide (N2O) emissions from Building (Energy) (Mt CO2e)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Firms that introduced a new product/service and process, and spent on R&D”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“CPIA building human resources rating (1=low to 6=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. “How to Read a 10-K.” Investor.gov. <https://www.investor.gov/introduction-investing/getting-started/researching-investments/how-read-10-k>（访问日期：2026-10-30）
2. U.S. Securities and Exchange Commission. “How to Read an 8-K.” Investor.gov. <https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins/how-read-8>（访问日期：2026-10-30）
3. U.S. Securities and Exchange Commission. “Using EDGAR to Research Investments.” Investor.gov. <https://www.investor.gov/introduction-investing/getting-started/researching-investments/using-edgar-research-investments>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
7. World Bank. *B-READY: Labor Pillar 3: Operational Efficiency of Labor Regulations and Public Services in Practice — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.LB.P3>（访问日期：2026-12-19）
8. World Bank. *Methane (CH4) emissions from Building (Energy) (Mt CO2e) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.CH4.BU.MT.CE.AR5>（访问日期：2026-12-19）
9. World Bank. *Nitrous oxide (N2O) emissions from Building (Energy) (Mt CO2e) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.N2O.BU.MT.CE.AR5>（访问日期：2026-12-19）
10. World Bank. *Firms that introduced a new product/service and process, and spent on R&D — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.NPRD.ZS>（访问日期：2026-12-19）
11. World Bank. *CPIA building human resources rating (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.HRES.XQ>（访问日期：2026-12-19）
