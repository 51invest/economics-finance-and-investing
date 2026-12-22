---
title: 人工智能与任务替代：生产率、租金与分配
slug: ai-task-replacement-productivity-rents-distribution
summary: AI 先改变任务，再改变岗位。把“可编码、判断、关系”三类任务分开，才能看清生产率、劳动份额和租金分配在哪一段发生变化。
lang: zh-CN
---

## 问题与范围

讨论人工智能对就业的影响，最常见的单位是“职业”：会计师会不会被替代，程序员会不会失业，客服还剩多少人。这个单位太粗。技术通常先进入任务，而不是一次替换整个职业。一个会计岗位里，发票录入、科目匹配、异常解释、客户沟通和签字责任是五种不同任务；生成式模型可能先改变前两项，对第三项提供草稿，对后两项仍然需要人承担判断和关系。

本文用“任务账”拆开这段变化：先区分可编码任务、判断任务和关系任务；再看採用曲线为什么先慢后快；最后用一个 100 人教学算例，把生产率、劳动份额和租金分配放在同一张表上。全文数字都是教学假设，不是对任何国家、企业或职业的预测。AI 暴露的官方估计见 IMF、ILO 与OECD 的入口[1][2][3]；企业采用率的调查口径见美国人口普查局[5]。

## 任务账：三种任务，不是三种职业

**可编码任务**有清楚的输入、输出和验收标准。发票金额、合同条款、代码报错、表格格式，都可以写成规则或示例。模型只要能稳定复现，替代的边际成本就低。这里的“替代”不一定是裁人，也可能是同样的人处理更多单据，或者把初级岗位的入口收窄。

**判断任务**要求在冲突目标之间做选择：这笔支出资本化还是费用化，这个客户风险接受还是拒绝，这个模型输出能不能签字。判断的难点不是生成答案，而是承担后果。AI 可以给出候选、列出证据、模拟反方，但责任仍要落到一个可被问责的主体上。

**关系任务**依赖信任、授权、安抚和长期记忆。医生告诉家属坏消息，经理处理团队冲突，销售维护多年客户，这些任务的产出不是一段文本，而是对方愿不愿意继续合作。关系任务可以被工具重构，但很难被一次性替代。

<figure>
  <svg role="img" aria-labelledby="fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-1-title fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-1-title">任务暴露矩阵：可编码程度与判断责任</title>
    <desc id="fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-1-desc">横轴为可编码程度，纵轴为判断责任。四格分别为自动化、增强、专家判断和人际协作。图为教学分类，不是职业预测。</desc>
    <text x="230" y="24" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">任务暴露矩阵</text>
    <line x1="86" y1="250" x2="430" y2="250" stroke="currentColor" stroke-width="1.2"></line>
    <line x1="86" y1="46" x2="86" y2="250" stroke="currentColor" stroke-width="1.2"></line>
    <text x="258" y="278" font-size="10" fill="var(--muted)" text-anchor="middle" font-family="inherit">可编码程度 →</text>
    <text x="24" y="150" font-size="10" fill="var(--muted)" text-anchor="middle" transform="rotate(-90 24 150)" font-family="inherit">判断责任 →</text>
    <rect x="96" y="56" width="154" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="260" y="56" width="160" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="96" y="152" width="154" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="260" y="152" width="160" height="86" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="110" y="82" font-size="10.4" font-weight="650" fill="var(--text)" font-family="inherit">专家判断</text>
    <text x="110" y="102" font-size="9.2" fill="var(--muted)" font-family="inherit">低可编码、高责任</text>
    <text x="110" y="120" font-size="9.2" fill="var(--muted)" font-family="inherit">AI 提供证据，人签字</text>
    <text x="274" y="82" font-size="10.4" font-weight="650" fill="var(--text)" font-family="inherit">增强</text>
    <text x="274" y="102" font-size="9.2" fill="var(--muted)" font-family="inherit">高可编码、高责任</text>
    <text x="274" y="120" font-size="9.2" fill="var(--muted)" font-family="inherit">草稿加速，复核不消失</text>
    <text x="110" y="178" font-size="10.4" font-weight="650" fill="var(--text)" font-family="inherit">人际协作</text>
    <text x="110" y="198" font-size="9.2" fill="var(--muted)" font-family="inherit">低可编码、低责任</text>
    <text x="110" y="216" font-size="9.2" fill="var(--muted)" font-family="inherit">信任与关系为主</text>
    <text x="274" y="178" font-size="10.4" font-weight="650" fill="var(--text)" font-family="inherit">自动化</text>
    <text x="274" y="198" font-size="9.2" fill="var(--muted)" font-family="inherit">高可编码、低责任</text>
    <text x="274" y="216" font-size="9.2" fill="var(--muted)" font-family="inherit">边际成本最低</text>
  </svg>
  <figcaption>图 1：任务暴露矩阵。横轴为可编码程度，纵轴为判断责任；四格是教学分类，不是职业预测。单位：定性分类。</figcaption>
</figure>

这张矩阵不能直接回答“哪些职业会消失”。同一个职业的不同任务落在不同格子里：初级律师大量时间在检索和格式，资深合伙人大量时间在判断和客户关系；客服一线在标准问答，升级团队在例外处理和安抚。把职业放进一个格子，会把内部差异抹掉。

## 採用曲线：先慢、后快、再分化

AI 的企业采用不是“模型发布即扩散”。它要经过数据准备、流程改造、权限设置、员工培训和责任划分。最初几个月，企业投入增加、产出未必增加，形成一段 J 形曲线；当流程稳定、模型嵌入系统、员工知道何时使用，产出才抬升。图 2 是教学示意，不是统计估计。

<figure>
  <svg role="img" aria-labelledby="fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-2-title fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-2-title">AI 采用的 J 形生产率路径（教学示意）</title>
    <desc id="fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-2-desc">横轴为采用时间，纵轴为生产率指数。曲线先下降，再上升，最后分化。数字为教学假设。</desc>
    <text x="230" y="24" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">採用时间与生产率</text>
    <line x1="66" y1="246" x2="430" y2="246" stroke="currentColor" stroke-width="1.2"></line>
    <line x1="66" y1="56" x2="66" y2="246" stroke="currentColor" stroke-width="1.2"></line>
    <text x="248" y="274" font-size="10" fill="var(--muted)" text-anchor="middle" font-family="inherit">时间（月）</text>
    <text x="28" y="150" font-size="10" fill="var(--muted)" text-anchor="middle" transform="rotate(-90 28 150)" font-family="inherit">生产率指数</text>
    <text x="54" y="238" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">90</text>
    <text x="54" y="192" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">95</text>
    <text x="54" y="146" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">100</text>
    <text x="54" y="100" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">105</text>
    <text x="54" y="60" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">110</text>
    <line x1="66" y1="238" x2="430" y2="238" stroke="var(--border)" stroke-dasharray="3 4"></line>
    <path d="M78 146 C120 146 132 180 170 184 C214 190 236 186 270 156 C310 120 350 96 416 72" fill="none" stroke="currentColor" stroke-width="2.2"></path>
    <circle cx="78" cy="146" r="3.4" fill="currentColor"></circle>
    <circle cx="170" cy="184" r="3.4" fill="currentColor"></circle>
    <circle cx="270" cy="156" r="3.4" fill="currentColor"></circle>
    <circle cx="416" cy="72" r="3.4" fill="currentColor"></circle>
    <text x="170" y="206" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">整合成本</text>
    <text x="270" y="146" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">流程稳定</text>
    <text x="398" y="62" font-size="8.8" fill="var(--muted)" text-anchor="end" font-family="inherit">规模化</text>
  </svg>
  <figcaption>图 2：AI 采用的 J 形生产率路径。横轴为采用时间，纵轴为生产率指数（100 为采用前基线）；先降后升是教学示意，数字为假设，不代替企业实测。</figcaption>
</figure>

J 曲线解释了一个常见矛盾：模型能力提升很快，企业层面的生产率统计却慢。不是模型没用，而是采用需要组织改造。咨询、法律、软件等行业的知识工作更可编码，整合成本也更高；制造业的视觉质检、预测性维护则可能更快。用“模型基准分数”推断宏观生产率，是把能力曲线当成了采用曲线。

## 数值算例：100 人任务账

假设一家企业有 100 名员工，任务结构如下：

| 任务类型 | 人数 | 基线产出 | AI 后产出 | 采用方式 |
| --- | ---: | ---: | ---: | --- |
| 可编码 | 40 | 40 | 40 | 20 人 + AI 完成 |
| 判断 | 35 | 35 | 49 | 35 人 + AI 草稿 |
| 关系 | 25 | 25 | 27.5 | 25 人 + 工具 |
| 合计 | 100 | 100 | 116.5 | — |

可编码任务没有消失，而是从 40 人压缩到 20 人；判断任务在 AI 辅助下产出提高 40%；关系任务提高 10%。如果企业保留全部 100 人，总产出从 100 升到 116.5，劳动生产率提高 16.5%。如果企业只保留 80 人，产出仍可维持 96.5 左右，剩下 20 人面临转岗。两种结果都不是“AI 必然导致失业”，而是“任务重新分配后，企业选择保留多少人”。

再看租金。AI 工具不是免费：模型订阅、算力、数据治理、集成和合规都要成本。假设供应商按产出的 8% 收费，企业的资本与中间投入份额上升；如果这部分成本不能通过价格转嫁，利润被压缩；如果能转嫁，消费者承担。劳动份额的变化不只取决于生产率，还取决于谁拥有模型、数据和分发渠道。

## 劳动份额的三种情景

用基线劳动份额 62%、生产率指数 116.5 做三种工资情景：

- 工资不变：劳动份额 = 62 / 1.165 ≈ 53.2%。
- 工资涨 5%：62 × 1.05 / 1.165 ≈ 55.9%。
- 工资涨 12%：62 × 1.12 / 1.165 ≈ 59.6%。

图 3 把三种情景画成柱形。生产率提高本身会压低劳动份额的分母效应；工资上涨可以部分抵消，但不会自动发生。工资议价、技能稀缺性、劳动市场松紧和制度安排决定结果。把“生产率提高”直接等同于“工资提高”，是分配分析里最常见的跳跃。

<figure>
  <svg role="img" aria-labelledby="fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-3-title fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-3-title">生产率提高后的劳动份额情景</title>
    <desc id="fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-3-desc">三根柱分别为工资不变、工资涨5%、工资涨12%时的劳动份额。基线为62%，生产率为116.5。数字为教学假设。</desc>
    <text x="230" y="24" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">劳动份额情景</text>
    <line x1="60" y1="246" x2="430" y2="246" stroke="currentColor" stroke-width="1.2"></line>
    <line x1="60" y1="56" x2="60" y2="246" stroke="currentColor" stroke-width="1.2"></line>
    <text x="245" y="274" font-size="10" fill="var(--muted)" text-anchor="middle" font-family="inherit">工资情景</text>
    <text x="24" y="150" font-size="10" fill="var(--muted)" text-anchor="middle" transform="rotate(-90 24 150)" font-family="inherit">劳动份额 %</text>
    <text x="48" y="238" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    <text x="48" y="192" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">20</text>
    <text x="48" y="146" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">40</text>
    <text x="48" y="100" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">60</text>
    <text x="48" y="60" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">80</text>
    <rect x="92" y="121" width="64" height="125" rx="3" fill="currentColor" opacity="0.55"></rect>
    <rect x="188" y="114" width="64" height="132" rx="3" fill="currentColor" opacity="0.7"></rect>
    <rect x="284" y="106" width="64" height="140" rx="3" fill="currentColor" opacity="0.85"></rect>
    <text x="124" y="112" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">53.2</text>
    <text x="220" y="105" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">55.9</text>
    <text x="316" y="97" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">59.6</text>
    <text x="124" y="264" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">工资不变</text>
    <text x="220" y="264" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">工资 +5%</text>
    <text x="316" y="264" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">工资 +12%</text>
    <text x="376" y="168" font-size="9" fill="var(--muted)" font-family="inherit">基线 62%</text>
    <line x1="360" y1="176" x2="430" y2="176" stroke="var(--border)" stroke-dasharray="3 4"></line>
  </svg>
  <figcaption>图 3：三种工资路径的对照：生产率指数 116.5 下的劳动份额。纵轴为劳动份额百分比；工资不变、涨 5%、涨 12% 分别对应 53.2%、55.9%、59.6%。数字为教学假设，不含税费与利润分配。</figcaption>
</figure>

这张图只算了企业层面的份额，没有算政府转移、消费者价格和资本收益的再投资。真实分配还要经过税收、补贴、竞争政策和所有权结构。一个生产率更高的经济，完全可能同时出现实际工资上涨和劳动份额下降；两者不矛盾，因为分母和分子变了。

## 制度与政策：四步，不是一句“再培训”

政策讨论容易跳到“给失业者再培训”或“发基本收入”。这两项都重要，但都不够。更有用的顺序是：

1. **任务审计**：先列出岗位里的任务、频率、错误成本、责任归属，再判断哪一段可以被模型改变。没有任务审计，培训会培错技能。
2. **小规模试点**：在同一流程里比较“人做”“AI 草稿 + 人复核”“AI 全自动”三种模式的产出、错误率和员工负担；不要只测模型 benchmark。
3. **再培训与转岗**：培训内容要贴着任务账：从录入转到异常处理，从初稿转到客户沟通，从执行转到质量抽检。泛泛的“学习 AI”不解决岗位转换。
4. **分配谈判**：把生产率收益的一部分写进工资、工时、利润分享或公共投资；否则收益会集中在模型、数据和资本的所有者手里。

<figure>
  <svg role="img" aria-labelledby="fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-4-title fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-4-title">AI 采用的制度闭环：审计、试点、转岗、分配</title>
    <desc id="fig-eco-073-ai-task-replacement-productivity-rents-distribution-zh-4-desc">四步闭环：任务审计、试点比较、再培训与转岗、分配谈判。图为教学流程，不是政策承诺。</desc>
    <text x="230" y="24" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">制度闭环</text>
    <rect x="28" y="80" width="92" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="132" y="80" width="92" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="236" y="80" width="92" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="340" y="80" width="92" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="74" y="108" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">任务审计</text>
    <text x="74" y="126" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">频率、错误、责任</text>
    <text x="178" y="108" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">试点比较</text>
    <text x="178" y="126" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">人 / 增强 / 自动</text>
    <text x="282" y="108" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">转岗培训</text>
    <text x="282" y="126" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">贴着任务账</text>
    <text x="386" y="108" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">分配谈判</text>
    <text x="386" y="126" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">工资、工时、利润</text>
    <path d="M120 145 C150 190 186 190 216 145" fill="none" stroke="currentColor" stroke-width="1.4" marker-end="url(#arrow-eco-073)"></path>
    <path d="M224 145 C254 190 290 190 320 145" fill="none" stroke="currentColor" stroke-width="1.4" marker-end="url(#arrow-eco-073)"></path>
    <path d="M328 145 C358 190 394 190 424 145" fill="none" stroke="currentColor" stroke-width="1.4" marker-end="url(#arrow-eco-073)"></path>
    <path d="M386 196 C320 238 140 238 74 196" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4" marker-end="url(#arrow-eco-073)"></path>
    <defs>
      <marker id="arrow-eco-073" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto">
        <path d="M0,0 L8,4 L0,8 Z" fill="currentColor"></path>
      </marker>
    </defs>
    <text x="230" y="256" font-size="9.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">虚线：分配结果回到下一轮任务审计</text>
  </svg>
  <figcaption>图 4：AI 采用的制度闭环。四步为任务审计、试点比较、再培训与转岗、分配谈判；虚线表示分配结果反馈到下一轮审计。图为教学流程，不是政策承诺。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-073-hightech-5-zh-t wbf-eco-073-hightech-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-073-hightech-5-zh-t">高技术产品占制成品出口比重（2010—2024）</title>
<desc id="wbf-eco-073-hightech-5-zh-d">世界银行高技术产品占制成品出口比重年度序列；2010—2024 年五国完整年度观测，共 15 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,88.7 69.1,101.2 96.3,98.4 123.4,93.0 150.6,107.2 177.7,101.7 204.9,103.0 232.0,98.1 259.1,93.3 286.3,98.8 313.4,95.3 340.6,103.3 367.7,121.8 394.9,130.9 422.0,133.1"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,160.7 69.1,175.7 96.3,179.1 123.4,179.0 150.6,176.8 177.7,170.0 204.9,162.2 232.0,186.0 259.1,191.9 286.3,190.4 313.4,184.3 340.6,181.2 367.7,176.1 394.9,166.5 422.0,147.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,203.9 69.1,208.1 96.3,201.4 123.4,200.9 150.6,201.5 177.7,196.9 204.9,194.9 232.0,211.8 259.1,212.6 286.3,207.7 313.4,214.4 340.6,215.3 367.7,199.4 394.9,197.3 422.0,195.9"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,88.8 69.1,118.4 96.3,118.4 123.4,106.3 150.6,104.5 177.7,95.8 204.9,101.0 232.0,85.7 259.1,56.7 286.3,86.8 313.4,62.6 340.6,59.5 367.7,58.8 394.9,102.9 422.0,57.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,187.1 69.1,192.6 96.3,193.8 123.4,197.4 150.6,197.2 177.7,195.2 204.9,198.4 232.0,198.6 259.1,200.9 286.3,202.9 313.4,190.8 340.6,195.5 367.7,193.6 394.9,202.4 422.0,198.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">38.1 % 制成品出口</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">13.7 % 制成品出口</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2010</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">德国</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">韩国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">日本</text>
</svg>
  <figcaption>图 5：高技术产品占制成品出口比重（2010—2024）。单位：% 制成品出口；样本：2010—2024 年5国完整年度序列，共 15 个年度观测（中国、美国、德国、韩国、日本）；数据来源：World Bank Open Data（TX.VAL.TECH.MF.ZS），见来源[13]；可复算数据表：docs/data-verification/wb-eco-073-hightech.csv。</figcaption>
</figure>

## 边界与反例

第一，**暴露不等于采用**。ILO 的暴露指数衡量任务在技术上可被生成式 AI 影响的比例，不表示企业已经采用，也不表示岗位已经消失[2]。把暴露率当失业率，会高估短期冲击。

第二，**采用不等于生产率**。J 曲线的前段可能负产出；整合、复核、错误修复都消耗时间。只有把模型嵌入流程、把责任边界写清，生产率才会显现。

第三，**生产率不等于工资**。工资取决于议价、技能供给、劳动市场松紧和制度。生产率提高而工资不涨，在历史上并不罕见；反过来，工资上涨也可以在没有生产率提高时由通胀或劳动力短缺推动。

第四，**任务替代可能创造新任务**。AI 降低了内容生成成本，可能增加审核、事实核查、版权清理和客户沟通的需求。新任务是否出现、由谁来做，取决于组织和市场，不是模型能力自动决定。

第五，**跨国比较要过口径关**。企业调查的“使用 AI”可能包括试用、嵌入式功能和第三方服务；任务暴露指数可能基于不同职业分类。两个数字放在一起前，先确认样本、问题和时间。

## 一页清单

- 先把岗位拆成任务，再谈替代；任务账要写频率、错误成本、责任归属。
- 区分暴露、采用、生产率和工资四个口径，不跨层推断。
- 用三种模式做试点：人做、AI 草稿加人复核、AI 全自动；同时记录错误率和员工负担。
- 计算劳动份额时同时报告工资情景和资本/中间投入成本，不只报一个百分比。
- 政策顺序是任务审计、试点、转岗、分配谈判；再培训不能替代分配。
- 任何教学数字都标注假设，不冒充官方统计或企业实测。

## 口径表：三个数字不要混用

| 指标 | 回答的问题 | 不能回答的问题 |
| --- | --- | --- |
| 任务暴露率 | 一项工作里有多少任务可被现有技术执行 | 企业是否真的采用，是否裁员 |
| 职业替代率 | 某个职业的完整岗位是否被重新定义 | 新增岗位由谁创造，工资如何变 |
| 就业净变化 | 一段时期内岗位创造与消失的差 | 分配是否改善，区域是否承压 |

任务暴露率来自文本与任务分类，属于“技术可能性”；职业替代率需要企业采用、成本下降和组织重组；就业净变化还要把新岗位、退出和劳动参与率放在同一时间窗。三个数字回答三个问题，不能用一个“AI 会取代多少工作”概括。

把暴露率当成裁员预告，会忽略采用摩擦：系统集成、责任归属、客户接受度和监管都要时间。把职业替代率当成就业净变化，会漏掉新任务和新岗位。把就业净变化当成分配结果，会漏掉收益流向资本、消费者还是特定技能群体。复核时至少问清：统计单位是任务、岗位还是人；时间窗多长；采用率假设是什么。

## 常见误读

误读一：模型 benchmark 高，经济生产率就会立刻提高。benchmark 测的是任务能力，不是组织采用；从能力到产出要经过流程、数据、权限和责任。

误读二：AI 暴露高，岗位就会消失。暴露是“可能受影响”，替代是“企业选择采用”，失业是“劳动市场结果”，三者之间隔着采用、转岗和宏观需求。

误读三：生产率提高必然带来工资上涨。分配是制度问题；没有议价、竞争和公共政策，生产率收益可以停留在资本、模型供应商或消费者价格上。

## 练习

1. 把一个你熟悉的岗位拆成 8 项任务，按“可编码/判断/关系”分类，并给每项写一个错误成本。
2. 用本文 100 人算例，若可编码任务从 40 人压到 15 人、判断任务产出提高 30%、关系任务提高 8%，重算总产出和劳动生产率。
3. 若 AI 工具按产出 10% 收费，本文的利润池还剩多少？分别计算工资不变和工资涨 5% 两种情景。
4. 解释为什么 J 曲线前段可能出现“投入增加、产出下降”，举两个整合成本。
5. 用暴露、采用、生产率、工资四个词，写一段不超过 80 字的因果链，并标出哪一步没有证据。
6. 设计一个企业试点：三种模式、两个指标、一个停止规则。
7. 为什么“再培训”不能替代“分配谈判”？用劳动份额公式解释。
8. 举一个 AI 创造新任务的例子，并说明新任务需要什么技能。
9. 比较企业调查“使用 AI”和任务暴露指数的问题口径，写出两个不可比之处。
10. 写一条针对中小企业的 AI 采用政策建议，明确它作用在任务、采用还是分配层。
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“任务替代”。
12. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《人工智能与任务替代：生产率、租金与分配》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
13. **来源复核（高阶）。** 在《人工智能与任务替代：生产率、租金与分配》中，核心来源[1]《Gen-AI: Artificial Intelligence and the Future of Work》（IMF）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：先修：ECO-064 TFP 残差之争：测量误差、无形资本与增长解释。请结合《人工智能与任务替代：生产率、租金与分配》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 IMF 的《Gen-AI: Artificial Intelligence and the Future of Work》（https://www.imf.org/en/publications/staff-discussion-notes/issues/2024/01/14/gen-ai-artificial-intelligence-and-the-future-of-work-542379，访问日期 2026-11-26），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：先修：ECO-064 TFP 残差之争：测量误差、无形资本与增长解释。结合本文的核心内容：AI 先改变任务，再改变岗位。 作答时还应写出边界或反例：第一，暴露不等于采用。ILO 的暴露指数衡量任务在技术上可被生成式 AI 影响的比例，不表示企业已经采用，也不表示岗位已经消失[2]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

- 先修：ECO-064 TFP 残差之争：测量误差、无形资本与增长解释
- 延伸：FIN-059 担保、优先权与违约回收率

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-073-01"></div>

<div data-photo="PH-ECO-073-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] IMF | 用于核对 AI 暴露、互补性与收入不平等的官方分析框架；正文教学算例不冒充 IMF 预测。 |
| [2] ILO | 用于核对“暴露”是任务层面的潜在受影响比例，不等于实际失业。 |
| [3] OECD | 用于核对各国 AI 政策、采用指标与治理入口。 |
| [4] Stanford HAI | 用于核对 AI 投资、采用与基准表现的年度数据入口。 |
| [5] U.S. Census Bureau | 用于核对企业 AI 使用率的调查口径与行业差异。 |
| [6] Federal Trade Commission | 作为同模块（ECO-M17）的背景延伸来源，用于对照相关制度、统计口径或术语背景；不用于支持本文新增的具体数字或因果结论。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Coal rents (% of GDP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Water productivity, total (constant 2015 US$ GDP per cubic meter of total freshwater withdrawal)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Forest rents (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Mineral rents (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Natural gas rents (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Total natural resources rents (% of GDP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示五国出口结构中高技术产品占比的差异；该指标衡量贸易结构，不直接衡量人工智能或生产率水平。 |

## 来源

1. International Monetary Fund. *Gen-AI: Artificial Intelligence and the Future of Work*. <https://www.imf.org/en/publications/staff-discussion-notes/issues/2024/01/14/gen-ai-artificial-intelligence-and-the-future-of-work-542379>（访问日期：2026-11-26）
2. International Labour Organization. *Generative AI and Jobs: A Refined Global Index of Occupational Exposure*. <https://www.ilo.org/publications/generative-ai-and-jobs-refined-global-index-occupational-exposure>（访问日期：2026-11-26）
3. OECD. *OECD AI Policy Observatory*. <https://oecd.ai/en/>（访问日期：2026-11-26）
4. Stanford Institute for Human-Centered AI. *AI Index Report*. <https://hai.stanford.edu/ai-index>（访问日期：2026-11-26）
5. U.S. Census Bureau. *Business Trends and Outlook Survey: AI use supplement*. <https://www.census.gov/data/experimental-data-products/business-trends-and-outlook-survey.html>（访问日期：2026-11-26）
6. Federal Trade Commission. *The Antitrust Laws*. Federal Trade Commission. <https://www.ftc.gov/advice-guidance/competition-guidance/guide-antitrust-laws/antitrust-laws>（访问日期：2026-11-03）
7. World Bank. *Coal rents (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.COAL.RT.ZS>（访问日期：2026-12-19）
8. World Bank. *Water productivity, total (constant 2015 US$ GDP per cubic meter of total freshwater withdrawal) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ER.GDP.FWTL.M3.KD>（访问日期：2026-12-19）
9. World Bank. *Forest rents (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.FRST.RT.ZS>（访问日期：2026-12-19）
10. World Bank. *Mineral rents (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.MINR.RT.ZS>（访问日期：2026-12-19）
11. World Bank. *Natural gas rents (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.NGAS.RT.ZS>（访问日期：2026-12-19）
12. World Bank. *Total natural resources rents (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.TOTL.RT.ZS>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator TX.VAL.TECH.MF.ZS: High-technology exports (% of manufactured exports)*. World Bank. <https://data.worldbank.org/indicator/TX.VAL.TECH.MF.ZS>（访问日期：2026-12-21）
