---
lang: zh-CN
title: 责任投资与职业伦理：把偏好写进组合
slug: responsible-investment-and-professional-ethics
summary: 责任投资不是“做好事就能多赚钱”，而是把环境、社会和治理偏好转成可执行的筛选、参与和披露规则。职业伦理则要求把客户利益、利益冲突和适当性放在销售之前。
---

## 定义

**责任投资**（responsible investment）是在投资分析和组合构建中纳入环境、社会和治理因素的方法总称[1]。它至少有 4 种做法：负面筛选（排除烟草、武器等）、正面筛选（选择 ESG 得分高的公司）、主题投资（清洁能源、医疗等）、ESG 整合（把 ESG 风险纳入估值）。**职业伦理**则要求投资顾问把客户利益放在自身佣金之前，披露利益冲突，并确保产品适当。

## 直觉

把责任投资想成点菜：有人不吃辣，有人只吃有机，有人愿意为可持续食材多付一点。组合也一样：排除某些行业会缩小可投资范围，主题投资会集中暴露，ESG 整合则是在同一道菜里换更好的原料。关键是写清“为什么排除、排除多少、代价是什么”，而不是贴一个绿色标签。

## 正式表达

若组合排除市值占比 \(w_e\) 的股票，且被排除部分的波动率为 \(\sigma_e\)，粗略的跟踪误差增量可写成：

$$
TE \approx w_e \times \sigma_e
$$

更严格的做法是用因子模型或历史跟踪误差计算。排除范围越大、被排除部分越集中，跟踪误差越高；责任约束的代价要与此前约定的风险预算比较[2]。

## 适用条件

第一，ESG 数据可核查；第二，排除规则与客户偏好一致；第三，跟踪误差在风险预算内；第四，披露不夸大；第五，费用与流动性可承受；第六，职业伦理与适当性流程到位。缺一项，责任投资就可能变成营销话术。

## 例子

假设组合排除 10% 的市值，被排除部分波动率 20%，粗略跟踪误差增加约 2 个百分点。若客户的风险预算是 4 个百分点，这个约束可接受；若预算是 1 个百分点，则需要更窄的排除范围或更分散的替代。数字为教学假设，实际要用历史数据校验。

## 常见误解

第一，“ESG 一定提高收益”：成本、排除和风格暴露可能拖累收益。第二，“绿色标签等于合规”：需要看披露与底层资产。第三，“责任投资等于不做能源”：参与和转型也可以是被动持有后的主动改进。第四，“伦理只是个人品德”：利益冲突和适当性有明确流程要求[3]。

## 延伸判读

责任投资不是把“好公司”标签贴到组合上，而是把偏好转成可执行的规则并计量代价。排除 10% 的行业会带来跟踪误差；主题集中会提高行业暴露；参与和投票改变公司行为，但时间成本高、效果慢。适当性要求先问客户的目标和约束，再谈产品；利益冲突要求披露谁付钱、谁受益。判断一个 ESG 方案，至少要看筛选范围、基准、跟踪误差、参与资源和退出规则，不能只看宣传口径。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-036-1-title fig-inv-036-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-036-1-title">责任偏好到组合规则的机制链</title>
    <desc id="fig-inv-036-1-desc">客户偏好 排除/主题，筛选规则 范围，跟踪误差 2%。排除 10%、被排除波动率 20% 时粗略跟踪误差约 2 个百分点。单位：百分比，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">TE≈we×σe；10%×20%=2%</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">客户偏好</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">排除/主题</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">价值</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">约束</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">筛选规则</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">范围</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">权重</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">替代</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">跟踪误差</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">2%</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">代价</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">风险预算</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">责任约束有代价，必须写进风险预算</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">排除 10%、被排除波动率 20% 时粗略跟踪误差约 2 个百分点</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 1：客户偏好 排除/主题，筛选规则 范围，跟踪误差 2%。排除 10%、被排除波动率 20% 时粗略跟踪误差约 2 个百分点。单位：百分比，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-036-2-title fig-inv-036-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-036-2-title">责任约束的跟踪误差算例</title>
    <desc id="fig-inv-036-2-desc">责任约束的跟踪误差算例。窄排除：排除权重 10%，波动率 20%，跟踪误差 2%；宽排除：Excluded weight 30%，Volatility 20%，Tracking error 6%。排除范围越宽，跟踪误差越高；要与客户风险预算比较。单位：百分比，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">10%×20%=2%；30%×20%=6%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">窄排除</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">排除权重</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">10%</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">波动率</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">20%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">跟踪误差</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">宽排除</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">排除权重</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">30%</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">波动率</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">20%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">跟踪误差</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">排除范围越宽，跟踪误差越高；要与客户风险预算比较</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 2：责任约束的跟踪误差算例。窄排除：排除权重 10%，波动率 20%，跟踪误差 2%；宽排除：Excluded weight 30%，Volatility 20%，Tracking error 6%。排除范围越宽，跟踪误差越高；要与客户风险预算比较。单位：百分比，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-036-3-title fig-inv-036-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-036-3-title">筛选与参与的路径对比</title>
    <desc id="fig-inv-036-3-desc">筛选与参与的路径对比。筛选：动作 排除/纳入，影响 组合构成，代价 跟踪误差；参与：动作 投票/对话，影响 公司行为，代价 时间成本。筛选改变组合，参与改变公司；两条路可以并用，但代价不同。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">筛选</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">动作</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">排除/纳入</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">影响</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">组合构成</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">代价</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">跟踪误差</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">参与</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">动作</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">投票/对话</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">影响</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">公司行为</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">代价</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">时间成本</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">筛选改变组合，参与改变公司；两条路可以并用，但代价不同</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：筛选与参与的路径对比。筛选：动作 排除/纳入，影响 组合构成，代价 跟踪误差；参与：动作 投票/对话，影响 公司行为，代价 时间成本。筛选改变组合，参与改变公司；两条路可以并用，但代价不同。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-036-4-title fig-inv-036-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-036-4-title">责任投资与职业伦理的 6 个条件</title>
    <desc id="fig-inv-036-4-desc">责任投资与职业伦理的 6 个条件。数据可核查；偏好一致；误差在预算；披露不夸大；费用可承受；适当性到位。6 项缺一，责任投资可能变成漂绿或错配；是否合规取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对数据、偏好、披露与适当性</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">数据可核查</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">ESG 来源</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">偏好一致</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">客户价值观</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">误差在预算</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">跟踪误差</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">披露不夸大</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">标签与底层</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">费用可承受</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">管理+交易</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">适当性到位</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">风险与期限</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，责任投资可能变成漂绿或错配；是否合规取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：责任投资与职业伦理的 6 个条件。数据可核查；偏好一致；误差在预算；披露不夸大；费用可承受；适当性到位。6 项缺一，责任投资可能变成漂绿或错配；是否合规取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

### 决策单：筛选、参与、主题与整合、排除范围与跟踪误差、适当性、披露与利益冲突 怎么放进同一张表

这张组合单先写约束，不写观点。读《责任投资与职业伦理：把偏好写进组合》时先问：组合的负债、期限、税基和可交易范围是什么？“筛选、参与、主题与整合”和“排除范围与跟踪误差”在哪个账户、哪一段期限里比较？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写筛选、参与、主题与整合的口径：总收益还是价格收益、税前还是税后、本币还是外币？“把相关关系当成因果关系”多半是把不同账户、不同期限的收益放在一张表上；先统一币种、费用和再平衡频率，再谈优劣。

接着写排除范围与跟踪误差与适当性、披露与利益冲突的关系：风险预算、相关性、流动性和交易成本各改变多少，最后落到组合的哪一项？若某一环只是假设，就在表里标出来，不要把它写成已实现的事实。

INV-036｜然后把正文组合算例放回同一张表：先抄下币种、费用、再平衡频率和原始数值，按同一口径复算一次，再改一个参数看结果是否翻转。若结果只在某个假设下成立，就把这个假设写在表头；换了假设就翻转的结论，只能作为情景，不能作为配置依据。

INV-036｜最后写反证：若相关性上升、流动性变差、税后收益被费用吃掉，筛选、参与、主题与整合的优势是否还在？把翻转条件写进组合单，才知道什么时候应该减仓、换仓或什么都不做。

INV-036｜再把负债和期限放进来。长期负债配短久期资产、浮动负债配固定收益，都会让“平均收益”在某个时点失效；组合单要写现金流到期表，不能只写预期收益和波动率。

INV-036｜如果只能保留一行，就保留适当性、披露与利益冲突的再平衡规则：什么信号触发、多久检查一次、交易成本上限是多少。其余解释可以压缩，这一行不能省；它决定这套配置能不能被持续执行。

INV-036｜这张单子不是一次性作业。每读到一个新数字，就回到“筛选、参与、主题与整合”或“适当性、披露与利益冲突”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

INV-036｜存档时把《责任投资与职业伦理：把偏好写进组合》的“筛选、参与、主题与整合”与“适当性、披露与利益冲突”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

INV-036｜来源怎么用：完整出处见文末来源。这条来自Principles for Responsible Investment，只支撑方法或口径，不构成投资建议。引用时把作者、标题、年份和访问日期写全，别把历史示例当成未来收益。

## 边界算例：排除 10% 市值，跟踪误差增加 2 个百分点

设基准 100 只股票，组合排除 10% 市值；被排除部分波动率 20%，粗略跟踪误差增加约 2 个百分点。若客户风险预算 4 个百分点，排除可接受；若预算 1 个百分点，需把排除范围缩到 5% 或使用更分散的替代，跟踪误差约 1 个百分点。若排除后组合集中到 30 只股票，特异性风险再上升，实际跟踪误差可能超过 2 个百分点。

反转条件是“排除改善长期风险或客户偏好明确”：如果客户要求不持有某行业，跟踪误差是授权成本，不是管理失误；若排除只做表面筛选、持仓不变，就是 greenwashing。边界在于，责任投资要把偏好写成筛选、参与和披露规则；职业伦理要把客户利益、利益冲突和适当性放在销售之前。

以上数字均为教学假设，不是组合风险预算。

责任投资的边界还要写清“谁定义偏好”。客户、受益人和监管者可能有不同价值观；管理人不能把自己的偏好包装成客户要求。筛选、参与和披露都应有授权记录，业绩归因也要区分限制带来的成本与主动选择。

## 关联

- 继续读：尽责管理、代理投票与参与证据：从声明到可验证影响（INV-089）。
- 与 **INV-026 责任投资与职业实践** 的关系：母文给出模块总框架；本文把「ESG 偏好如何变成组合规则，以及伦理如何约束销售」单独拆开，落到可计算的例子和适用条件上。
- 与 **INV-025 投资策略** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「ESG 偏好如何变成组合规则，以及伦理如何约束销售」。
- 与 **INV-033 绩效归因：收益从哪里来** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「ESG 偏好如何变成组合规则，以及伦理如何约束销售」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 方法题：负面筛选、主题投资和 ESG 整合各解决什么问题？请各写一句。
2. 跟踪误差题：排除市值 10%、被排除部分波动率 20%。粗略跟踪误差增量是多少？
3. 伦理题：顾问销售高佣金产品但未披露利益冲突，违反了哪些职业要求？请列三项。
4. 用本文的框架说明「筛选、参与、主题与整合」与「排除范围与跟踪误差」之间的因果链，并给出一个可观察指标。
5. 结合《责任投资与职业伦理：把偏好写进组合》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. 结合《责任投资与职业伦理：把偏好写进组合》：列出至少三项适用边界，并说明其中哪一项最容易被忽略。
7. 结合《责任投资与职业伦理：把偏好写进组合》：构造一个反例，使本文的结论不成立；写清反例需要的条件。
8. 结合《责任投资与职业伦理：把偏好写进组合》：如果只能保留一项检查，你会保留哪一项？说明它如何防止最严重的误判。
9. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“筛选、参与、主题与整合”相关来源是否真的支持原句，一项查反事实是否可证伪。
10. **回源核对。** 回到来源[1]《What is responsible investment?》，找出正文关于“筛选、参与、主题与整合”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《责任投资与职业伦理：把偏好写进组合》中哪一个结论需要重写。
11. **来源复核（高阶）。** 在《责任投资与职业伦理：把偏好写进组合》中，核心来源[1]《What is responsible investment?》（PRI）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：与 INV-026 责任投资与职业实践 的关系：母文给出模块总框架；本文把「ESG 偏好如何变成组合规则，以及伦理如何约束销售」单独拆开，落到可计算的例子和适用条件上。请结合《责任投资与职业伦理：把偏好写进组合》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 PRI 的《What is responsible investment?》（https://www.unpri.org/responsible-investment/intro-guides/what-is-responsible-investment，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：与 INV-026 责任投资与职业实践 的关系：母文给出模块总框架；本文把「ESG 偏好如何变成组合规则，以及伦理如何约束销售」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：责任投资（responsible investment）是在投资分析和组合构建中纳入环境、社会和治理因素的方法总称[1]。 作答时还应写出边界或反例：第一，ESG 数据可核查；第二，排除规则与客户偏好一致；第三，跟踪误差在风险预算内；第四，披露不夸大；第五，费用与流动性可承受；第六，职业伦理与适当性流程到位。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-036-01"></div>

<div data-photo="PH-INV-036-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] PRI | 用于核对本文关于「责任投资与职业伦理」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] TCFD | 用于核对本文关于「责任投资与职业伦理」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] Investor.gov | 用于核对本文关于「责任投资与职业伦理」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] OpenStax | 用于核对本文关于「筛选、参与、主题与整合」与「排除范围与跟踪误差」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to total education, French Embassy to Niger (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, UNICEF to Rwanda (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, GIZ to Sierra Leone (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, DFID to Vietnam (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Principles for Responsible Investment, *What is responsible investment?*, PRI. https://www.unpri.org/responsible-investment/intro-guides/what-is-responsible-investment
2. Task Force on Climate-related Financial Disclosures, *Final Report: Recommendations of the Task Force on Climate-related Financial Disclosures*, TCFD. https://assets.bbhub.io/company/sites/60/2021/10/FINAL-2017-TCFD-Report.pdf
3. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy, *Environmental, Social and Governance (ESG) Funds – Investor Bulletin*, Investor.gov. https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-1
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
7. World Bank. *International aid disbursed to total education, French Embassy to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_NER.TOTA.AID.FR>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, UNICEF to Rwanda (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_RWA.TOTA.AID.UNICEF>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, GIZ to Sierra Leone (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_SLE.TOTA.AID.GIZ>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, DFID to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_VNM.TOTA.AID.DFID>（访问日期：2026-12-19）
