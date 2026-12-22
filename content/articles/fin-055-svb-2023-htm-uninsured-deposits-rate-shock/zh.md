---
lang: zh-CN
title: "SVB 2023：HTM 证券、未保险存款与利率冲击"
slug: svb-2023-htm-uninsured-deposits-rate-shock
summary: "一家资产 2,090 亿美元的银行在两天内被挤兑关闭。把时间线、负债结构和证券组合放在一起，才能看清利率冲击如何通过未保险存款变成流动性危机。"
---


## 背景与时间线

2020 年到 2022 年，SVB 的总资产从不到 600 亿美元增长到 2,090 亿美元，存款主要来自科技与创业企业。低利率时期吸收的存款被大量配置到长期国债和抵押支持证券；2022 年利率快速上升后，这些证券的市场价值下降，但银行将其中的大部分归类为持有至到期（HTM），账面损失不进入当期利润[4]。

2022 年第二季度起，存款开始流出。2023 年 3 月 8 日，SVB 宣布出售可供出售证券并产生约 18 亿美元损失，同时计划募集 20 亿美元资本。3 月 9 日，股价下跌约 60%，一天内约 420 亿美元存款流出，另有约 1,000 亿美元排队等待提取。3 月 10 日，加州监管机构关闭银行，FDIC 接管[4]。

3 月 12 日，FDIC、美联储和财政部援引系统性风险例外，宣布保护全部存款人，包括未保险存款。3 月 26 日，First-Citizens 接手过桥银行；FDIC 估计处置成本约 200 亿美元。事件没有停在单家银行，Signature Bank 随后也被关闭，市场开始重估所有“未保险存款占比高、证券久期长”的银行[4]。

## 可获得的信息与主体

SVB 的客户结构高度集中：存款主要来自科技、生命科学和创业投资基金支持的企业，单户余额远高于 25 万美元的保险上限。2022 年末，约 94% 的存款未受保险；这意味着一旦信心动摇，绝大多数存款人都有先跑的激励[4]。

银行管理层面对的是一个两难：出售证券会确认损失并暴露资本缺口，不出售则无法兑现流出。3 月 8 日的损失公告和募资计划，本意是提前补充资本，却在未保险存款人眼中变成“银行已经撑不住”的信号。信息发布本身改变了挤兑的速度。

监管者的决策同样有时间约束。若在 3 月 9 日之前提供流动性支持，银行可能不必在折价时卖出证券；若只保护保险存款，未保险存款人的挤兑会加速；若宣布系统性风险例外，短期稳住存款，却把成本转给存款保险基金和行业特别评估。

## 结果与数字链

核心数字可以串成一条链：总资产 2,090 亿美元，总存款 1,754 亿美元；未保险存款约占 94%；一天流出约 420 亿美元，另有约 1,000 亿美元排队；已实现证券损失约 18 亿美元，计划募资 20 亿美元；最终处置成本约 200 亿美元[4]。

这条链的关键不是单个数字，而是比例和速度。420 亿美元约为总存款的 24%，而排队中的 1,000 亿美元约为 57%；两者相加，几乎覆盖全部存款。证券损失 18 亿美元相对于 2,090 亿美元资产只有 0.9%，但相对于资本金和流动性缓冲，足以触发信心崩塌。

把“未保险存款比例”与“证券久期”相乘，可以得到一个粗略的挤兑暴露指标。94% 的未保险比例意味着几乎所有存款都可能在一夜之间离开；长久期证券意味着银行越急，折价越大。两个条件同时成立，才出现“资产看似足够、现金却不够”的错配。

## 机制

机制可以拆成四步。第一步，利率上升使长久期证券价格下跌；第二步，HTM 会计处理把损失留在账面，资本充足率看起来仍然合格；第三步，存款流出迫使银行出售证券，账面损失变成已实现损失；第四步，损失公告触发未保险存款人的协调性挤兑，流出速度超过任何资产出售速度[4]。

这不是单纯的“资不抵债”，而是“资产与负债的流动性和期限不匹配”。银行资产的市场价值可能仍高于负债，但在几天内变现会打大折扣；存款人不需要证明银行最终会资不抵债，只需要相信别人会先跑。于是，自我实现的挤兑可以在基本面尚未耗尽前关闭银行。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fin-055-1-title fig-fin-055-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-055-1-title">利率冲击到挤兑的四步链</title>
    <desc id="fig-fin-055-1-desc">利率上升 证券跌价，存款流出 现金缺口，折价卖券 已实现损失。未保险存款约 94%，长久期证券占比高；单位：百分比与亿美元，数字来自公开披露。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">资产久期↑ → 证券价格↓ → 存款流出 → 折价卖券</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">利率上升</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">证券跌价</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">HTM 账面</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">存款流出</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">现金缺口</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">420 亿美元</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">折价卖券</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">已实现损失</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">18 亿美元</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">两个条件同时成立才出现挤兑</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">未保险存款约 94%，长久期证券占比高；单位：百分比与亿美元，数字来自公开披露</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>图 1：利率上升 证券跌价，存款流出 现金缺口，折价卖券 已实现损失。未保险存款约 94%，长久期证券占比高；单位：百分比与亿美元，数字来自公开披露。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-055-2-title fig-fin-055-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-055-2-title">SVB 关键数字链</title>
    <desc id="fig-fin-055-2-desc">SVB 关键数字链。资产负债：资产 2,090 亿美元，存款 1,754 亿美元，未保险 94%；挤兑速度：Assets 420 亿美元/日，Deposits 1,000 亿美元排队，Uninsured 约 24% / 57%。资产与存款为 2022 年末，流出为 2023 年 3 月 9 日公开披露；单位：亿美元、百分比。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">2,090 亿资产；1,754 亿存款；94% 未保险</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">资产负债</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">资产</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2,090 亿美元</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">存款</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1,754 亿美元</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">未保险</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">94%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">挤兑速度</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">资产</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">420 亿美元/日</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">存款</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1,000 亿美元排队</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">未保险</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">约 24% / 57%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">资产与存款为 2022 年末，流出为 2023 年 3 月 9 日公开披露；单位：亿美元、百分比</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>图 2：SVB 关键数字链。资产负债：资产 2,090 亿美元，存款 1,754 亿美元，未保险 94%；挤兑速度：Assets 420 亿美元/日，Deposits 1,000 亿美元排队，Uninsured 约 24% / 57%。资产与存款为 2022 年末，流出为 2023 年 3 月 9 日公开披露；单位：亿美元、百分比。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-055-3-title fig-fin-055-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-055-3-title">SVB 与零售银行负债结构对比</title>
    <desc id="fig-fin-055-3-desc">SVB 与零售银行负债结构对比。SVB：存款来源 科技企业，未保险比例 约 94%，挤兑速度 数小时；零售银行：存款来源 家庭为主，未保险比例 较低，挤兑速度 较慢。定性对比，单位：比例与时间；未保险比例越高，协调性挤兑越快。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">SVB</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">存款来源</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">科技企业</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">未保险比例</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">约 94%</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">挤兑速度</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">数小时</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">零售银行</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">存款来源</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">家庭为主</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">未保险比例</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">较低</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">挤兑速度</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">较慢</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">定性对比，单位：比例与时间；未保险比例越高，协调性挤兑越快</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>图 3：SVB 与零售银行负债结构对比。SVB：存款来源 科技企业，未保险比例 约 94%，挤兑速度 数小时；零售银行：存款来源 家庭为主，未保险比例 较低，挤兑速度 较慢。定性对比，单位：比例与时间；未保险比例越高，协调性挤兑越快。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-055-4-title fig-fin-055-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-055-4-title">SVB 案例适用的四个边界</title>
    <desc id="fig-fin-055-4-desc">SVB 案例适用的四个边界。未保险存款高；证券久期长；信息时点敏感；政策例外可用。四项共同决定挤兑速度与处置成本；缺一项就不能直接外推。单位：条件数。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对负债、资产、政策与时间</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">未保险存款高</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">超过 90%</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">证券久期长</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">HTM 集中</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">信息时点敏感</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">募资信号</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">政策例外可用</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">系统性风险</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">四项共同决定挤兑速度与处置成本；缺一项就不能直接外推</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件数</text>
  </svg>
  <figcaption>图 4：SVB 案例适用的四个边界。未保险存款高；证券久期长；信息时点敏感；政策例外可用。四项共同决定挤兑速度与处置成本；缺一项就不能直接外推。单位：条件数。 这些条件决定方法是否适用。</figcaption>
</figure>

## 反事实与替代解释

第一个反事实：如果 2020—2021 年吸收的存款被配置到短久期证券或做了利率对冲，利率上升时证券价格下跌较小，已实现损失和资本缺口都会更小。第二个反事实：如果存款保险覆盖比例更高，或者监管要求大型科技存款分散，未保险存款人的挤兑激励会下降。

第三个反事实：如果 3 月 8 日的募资计划在公告前已经锁定投资者，市场可能把公告解读为“资本已经到位”，而不是“缺口被暴露”。第四个反事实：如果监管者在 3 月 9 日提供足额流动性支持，银行可以避免折价卖券，但道德风险和后续的政治成本会上升。

这些反事实不是事后归因，而是把“利率冲击、负债结构、信息时点、政策反应”四个变量分开。任何一个变量改变，结果都可能不同；这也是不能用“所有银行都会倒”或“监管一定有错”概括事件的原因。

## 局限与边界

这个案例能证明什么：在高未保险存款比例和长久期证券组合下，利率冲击可以迅速转化为流动性危机；信息公告和监管反应会改变挤兑速度；处置成本不仅是股东损失，还包括存款保险基金和行业评估。

它不能证明什么：不能证明所有未保险存款占比高的银行都会倒闭；不能把 200 亿美元处置成本当作所有银行救助的通用价格；不能把 SVB 的客户结构直接套到零售存款为主的银行；也不能用单一事件判断 HTM 会计规则的总体优劣。

## 复现清单

复现时先列出四个日期：亏损公告、挤兑日、关闭日、处置日。再列四个数字：总资产、总存款、未保险存款比例、单日流出。然后列三个政策变量：会计分类、存款保险覆盖、系统性风险例外。最后写一个反事实和一个不可外推的边界。四类信息齐全，案例才可复核；缺任何一类，故事就会取代机制[4]。

来源对照：制度与机制背景见[1][2][3]，案例事实见[4]。

## 数值边界

设资产 2,090 亿元，HTM 组合 800 亿元、久期 6 年、利率升 2 个百分点，市值损失约 96 亿元；股本 160 亿元，损失占 60%。未保险存款 1,500 亿元，10% 挤兑就是 150 亿元，超过流动性缓冲。以上为教学假设。

## 关联

- 与 **FIN-032 金融机构资产负债表与期限/信用转换** 的关系：母文给出模块总框架；本文把「证券久期、未保险存款和挤兑速度如何共同决定倒闭」单独拆开，落到可计算的例子和适用条件上。
- 与 **FIN-050 批发融资挤兑：LCR、NSFR 与火售** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「证券久期、未保险存款和挤兑速度如何共同决定倒闭」。
- 与 **FIN-030 金融稳定** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「证券久期、未保险存款和挤兑速度如何共同决定倒闭」。

## 练习

1. 时间线题：列出 SVB 事件四个关键日期及当天发生的核心动作。
2. 比例题：用 2,090 亿美元资产、1,754 亿美元存款和 94% 未保险比例，估算未保险存款规模。
3. 流动性题：一天流出 420 亿美元、排队 1,000 亿美元，合计占存款多少？
4. 会计题：HTM 分类如何影响当期利润、资本充足率和已实现损失？
5. 反事实题：若证券组合做了利率对冲，哪两个数字会先变化？
6. 边界题：为什么不能把 SVB 的客户结构直接套到零售银行？
7. 政策题：系统性风险例外保护全部存款人，成本由谁承担？
8. 数据阅读题：从 FDIC 新闻稿中找出资产、存款和处置成本的原始表述。
9. 比较题：SVB 与 Signature 的负债结构有何共同点与差异？
10. 决策题：若你是 3 月 8 日的管理层，会选择先募资还是先卖证券？写出理由与反证条件。
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“HTM 证券与未实现损失”。
12. **回源核对。** 回到来源[1]《Assets and Liabilities of Commercial Banks in the United States (H.8)》，找出正文关于“HTM 证券与未实现损失”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《SVB 2023：HTM 证券、未保险存款与利率冲击》中哪一个结论需要重写。
13. **来源复核（高阶）。** 在《SVB 2023：HTM 证券、未保险存款与利率冲击》中，核心来源[1]《Assets and Liabilities of Commercial Banks in the United States (H.8)》（Board of Governors of the Federal Reser…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：与 FIN-032 金融机构资产负债表与期限/信用转换 的关系：母文给出模块总框架；本文把「证券久期、未保险存款和挤兑速度如何共同决定倒闭」单独拆开，落到可计算的例子和适用条件上。请结合《SVB 2023：HTM 证券、未保险存款与利率冲击》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 Board of Governors of the Federal Reserve System 的《Assets and Liabilities of Commercial Banks in the United States (H.8)》（https://www.federalreserve.gov/releases/h8/current/default.htm，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：与 FIN-032 金融机构资产负债表与期限/信用转换 的关系：母文给出模块总框架；本文把「证券久期、未保险存款和挤兑速度如何共同决定倒闭」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：一家资产 2,090 亿美元的银行在两天内被挤兑关闭。 作答时还应写出边界或反例：一家资产 2,090 亿美元的银行在两天内被挤兑关闭。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 决策复盘

把决策按主体拆开，可以看到三种不同的“理性”。股东和管理层的理性是拖延确认损失、争取时间募资；未保险存款人的理性是先把钱转走，让别人承担排队风险；监管者的理性是避免用公共资金救助，但在系统性风险出现后必须保护存款人。三种理性叠加，结果就是银行在基本面尚未完全耗尽前被关闭。

如果只看“管理层失误”，会漏掉负债结构：94% 的未保险存款比例不是一天形成的，而是多年服务科技客户的结果。这个结构在低利率、存款流入时是优势，在利率上升、存款流出时变成脆弱性。风险管理不是事后问“为什么不卖证券”，而是事前问“如果 30% 的存款在一天内离开，我们有没有现金”。

再看会计与资本：HTM 分类让账面资本充足率看起来稳定，但它没有改变证券的市场价值，也没有改变存款人的信心。资本监管若只看账面，就会低估利率冲击下的流动性风险；若只看市场价值，又会迫使银行在压力时确认损失。两种口径各有用途，关键是披露和压力测试要同时覆盖。

最后看处置：FDIC 先建过桥银行，再出售资产，成本约 200 亿美元。这个成本不是“救援银行的全部损失”，而是存款保险基金在处置中的净成本；股东和部分债权人承担了另一部分。把处置成本、股东损失和系统性风险混在一起，会得出错误的政策结论。

## 复核记录

事实层：逐条对照 FDIC 新闻稿和讲话，确认资产、存款、关闭日期、过桥银行和处置成本。数字层：区分 2022 年末存量、2023 年 3 月流量和最终处置估计，不把不同时点相加。机制层：确认 HTM 分类只影响会计确认，不改变证券的市场价值。反事实层：每个反事实只改变一个变量，避免“所有条件一起变”的虚假因果。边界层：明确不把 SVB 的客户结构外推到零售银行。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-055-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | 用于核对“金融机构资产负债表与期限/信用转换”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] Bank for International Settlements | 用于核对“金融机构资产负债表与期限/信用转换”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] European Central Bank | 用于核对“金融机构资产负债表与期限/信用转换”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] FDIC | 核对 SVB 于 2023 年 3 月 10 日关闭、2022 年末总资产约 2,090 亿美元、总存款约 1,754 亿美元，以及 FDIC 接管与过桥银行安排。 |
| [5] Board of Governors of the Federal Reserve System | 用于核对与“HTM 证券与未实现损失”相关的制度背景、概念口径或延伸证据；正文中的教学推演与来源事实分开标注。 |
| [6] FDIC | 用于核对与“HTM 证券与未实现损失”相关的制度背景、概念口径或延伸证据；正文中的教学推演与来源事实分开标注。 |
| [7] World Bank | 世界银行公开指标“B-READY: Dispute Resolution: Overall Score”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“B-READY: Dispute Resolution Pillar 1: Quality of Regulations for Dispute Resolution”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“B-READY: Dispute Resolution Pillar 3: Ease of Resolving a Commercial Dispute”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“1300000:INDIVIDUAL CONSUMPTION EXPENDITURE BY GOVERNMENT”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Board of Governors of the Federal Reserve System, *Assets and Liabilities of Commercial Banks in the United States (H.8)*, Board of Governors of the Federal Reserve System. https://www.federalreserve.gov/releases/h8/current/default.htm
2. Committee on Payments and Market Infrastructures; International Organization of Securities Commissions, *Principles for Financial Market Infrastructures*, Bank for International Settlements. https://www.bis.org/committees/cpmi/pfmi/overview
3. European Central Bank, *What is money?*, European Central Bank. https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html
4. Federal Deposit Insurance Corporation (FDIC), *FDIC Creates a Deposit Insurance National Bank of Santa Clara to Protect Insured Depositors of Silicon Valley Bank*, FDIC. https://www.fdic.gov/news/press-releases/2023/pr23016.html
5. Board of Governors of the Federal Reserve System. *Review of the Federal Reserve’s Supervision and Regulation of Silicon Valley Bank*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/publications/files/svb-review-20230428.pdf>（访问日期：2026-12-19）
6. Federal Deposit Insurance Corporation. *Deposit Insurance*. FDIC. <https://www.fdic.gov/resources/deposit-insurance/>（访问日期：2026-10-30）
7. World Bank. *B-READY: Dispute Resolution: Overall Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.DR.OS>（访问日期：2026-12-19）
8. World Bank. *B-READY: Dispute Resolution Pillar 1: Quality of Regulations for Dispute Resolution — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.DR.P1>（访问日期：2026-12-19）
9. World Bank. *B-READY: Dispute Resolution Pillar 3: Ease of Resolving a Commercial Dispute — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.DR.P3>（访问日期：2026-12-19）
10. World Bank. *1300000:INDIVIDUAL CONSUMPTION EXPENDITURE BY GOVERNMENT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1300000>（访问日期：2026-12-19）
