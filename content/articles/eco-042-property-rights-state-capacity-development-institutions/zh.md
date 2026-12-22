---
lang: zh-CN
title: 产权、国家能力与发展的制度条件
slug: property-rights-state-capacity-development-institutions
summary: >-
  产权保护降低投资被侵占的风险，国家能力决定规则能否执行、税收能否转化为公共品。制度不是抽象标签，而是一组可检查的条件：产权登记、合同执行、财政征收、承诺与问责。
---

## 定义

**制度**（institutions）是约束重复互动的规则、组织与执行机制，包括产权、合同、税收、监管和公共服务[1]。**产权**（property rights）是对资产使用、收益和转让的可执行权利；只有登记、边界和法院执行配套时，产权才减少侵占风险[2]。**国家能力**（state capacity）是政府制定规则、征收税收、执行法律和提供公共品的实际能力；它不等于政府规模，也不等于纸面法律的数量[3]。

本文把“发展”限定为收入、投资和生产率的持续提升，不把单一年份的增长率当成制度质量的证明。

## 直觉

一个农场主准备投入 100 万元修灌溉。若产权没有登记、合同无法执行，地方势力有 20% 概率占用收益，项目预期收益可能低于成本，农场主就不投资。若登记和法院执行把侵占概率降到 5%，同一项目就值得做。产权保护的价值不在于“纸上有权利”，而在于把不可预测的侵占风险变成可计算的小概率。

另一侧是国家能力：即使产权写得漂亮，若税收征不上来、法院判决执行不了、道路和电网无人维护，投资仍会缩水。国家能力把纸面规则变成可兑现的公共服务。

## 正式表达

设投资成本为 \(K\)，成功时的毛收益为 \(R\)，被侵占的概率为 \(p\)，侵占时收益为 0。预期净值为：

\[
E[V] = (1-p)R - K
\]

盈亏平衡的侵占概率为：

\[
p^* = 1 - \frac{K}{R}
\]

若 \(K=1{,}000\)、\(R=1{,}200\)，则 \(p^*=16.7\%\)。产权保护把 \(p\) 从 20% 降到 5%，预期净值从 \(-40\) 变为 \(+140\)。若登记、测量和律师费合计 20，净值再减 20；产权工具只有在风险下降的收益超过执行成本时才划算。

国家能力用税收执行来刻画。设税基为 \(B\)，法定税率为 \(\tau\)，执行率为 \(e\)，征收成本为 \(C\)，漏损为 \(L\)：

\[
T = \tau B e
\]

\[
G = T - C - L
\]

\(G\) 是可转化为公共品的净收入。执行率低时，名义税率高也不等于实际收入高；征收成本、腐败和漏损会吞掉一部分。

## 适用条件

1. 产权必须可执行：登记、边界、抵押和法院判决要能落地；只有法律条文、没有执行机构时，产权仍是名义权利[2]。
2. 国家能力要看实际征收与执行，不只看法定税率；税基、征管成本和漏损决定可用的公共资源[3]。
3. 承诺要可信：政策频繁反转、合同随时重谈，会提高风险溢价，压低长期投资（本文判断，依据 WDR 2017 的承诺与协调框架[1]）。
4. 制度要与本地非正式规则相容；移植一套外部制度而缺少本地合法性，执行成本会很高[1]。
5. 权力不对称会扭曲规则：即使法律形式上平等，进入、执法和预算分配仍可能被少数群体控制[1]。
6. 外部冲击与初始条件会改变同一制度的效果；制度不是脱离技术、地理和全球环境的单独变量（本文判断）。

## 例子与计算

假设一个农场主投资 100 万元，成功毛收益 120 万元，侵占概率与执行成本如下：

| 情形 | 侵占概率 | 登记与执行成本 | 预期净值 |
| --- | ---: | ---: | ---: |
| 无产权登记 | 20% | 0 | −4 万元 |
| 有产权登记，风险降到 5% | 5% | 2 万元 | +12 万元 |
| 有登记但风险仍 20% | 20% | 2 万元 | −6 万元 |

无登记时：\(0.8 \times 120 = 96\)，\(96 - 100 = -4\) 万元。登记后：\(0.95 \times 120 = 114\)，\(114 - 100 - 2 = 12\) 万元。若登记只花钱、风险不降：\(0.8 \times 120 = 96\)，\(96 - 100 - 2 = -6\) 万元。产权工具的关键是“风险下降”必须超过“执行成本”。

再算国家能力。税基 100 万元，法定税率 20%，执行率 60%：

\[
T = 0.20 \times 100 \times 0.60 = 12
\]

征收成本 2.5 万元、漏损 1 万元，则公共品净收入 \(G = 12 - 2.5 - 1 = 8.5\) 万元。执行率升到 90% 时，\(T=18\) 万元；成本升到 3 万元、漏损 1.5 万元，\(G=13.5\) 万元。名义税率没变，实际可用收入增加 5 万元。以上均为教学假设，不是真实财政数据。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inst-mech-title fig-inst-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inst-mech-title">产权风险如何传导到投资</title>
    <desc id="fig-inst-mech-desc">投资 100 万元、成功毛收益 120 万元；侵占概率 20% 时预期净值 −4 万元，投资不发生；产权登记把概率降到 5%，预期净值 12 万元，投资发生。教学传导机制链。</desc>
    <rect x="14" y="42" width="128" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">产权不安全</text>
    <text x="26" y="88" font-size="10" fill="var(--muted)" font-family="inherit">侵占概率 20%</text>
    <text x="26" y="106" font-size="10" fill="var(--muted)" font-family="inherit">合同难执行</text>
    <rect x="166" y="42" width="128" height="78" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="178" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">预期净值</text>
    <text x="178" y="88" font-size="10" fill="var(--muted)" font-family="inherit">0.8 × 120 − 100</text>
    <text x="178" y="106" font-size="10" fill="var(--muted)" font-family="inherit">= −4 万元</text>
    <rect x="318" y="42" width="128" height="78" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="330" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">产权可执行</text>
    <text x="330" y="88" font-size="10" fill="var(--muted)" font-family="inherit">概率降到 5%</text>
    <text x="330" y="106" font-size="10" fill="var(--muted)" font-family="inherit">净值 +12 万元</text>
    <line x1="142" y1="81" x2="166" y2="81" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="294" y1="81" x2="318" y2="81" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="148" width="432" height="52" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="172" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">风险下降 → 预期收益上升 → 投资发生</text>
    <text x="28" y="191" font-size="10" fill="var(--muted)" font-family="inherit">产权登记、地块界线和法院执行是同一条机制链，不是三张独立文件。</text>
    <rect x="14" y="216" width="432" height="56" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="240" font-size="10.5" fill="var(--text)" font-family="inherit">国家能力接入：税收 → 公共品 → 降低执行成本</text>
    <text x="28" y="259" font-size="10" fill="var(--muted)" font-family="inherit">没有税收和执行能力，产权保护无法持续供给。</text>
  </svg>
  <figcaption>图 1：产权风险传导到投资的机制链。侵占概率从 20% 降到 5%，预期净值从 −4 万元升到 12 万元；教学机制图，投资额和收益为假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inst-calc-title fig-inst-calc-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inst-calc-title">产权登记与执行成本的四种算例</title>
    <desc id="fig-inst-calc-desc">投资 100 万元、毛收益 120 万元：无登记且风险 20% 为 −4 万元；有登记但风险仍 20%、成本 2 万元为 −6 万元；有登记、风险 5%、成本 2 万元为 12 万元。单位万元，教学算例。</desc>
    <line x1="70" y1="222" x2="430" y2="222" stroke="var(--border)" stroke-width="1.2"></line>
    <line x1="70" y1="160" x2="430" y2="160" stroke="var(--border)" stroke-dasharray="3 4"></line>
    <rect x="96" y="170" width="56" height="52" fill="var(--muted)" opacity="0.7"></rect>
    <rect x="190" y="182" width="56" height="40" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <rect x="284" y="114" width="56" height="108" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="378" y="166" width="30" height="56" fill="var(--surface)" stroke="var(--border)"></rect>
    <g fill="var(--text)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="124" y="162">−4</text>
      <text x="218" y="174">−6</text>
      <text x="312" y="106">+12</text>
      <text x="393" y="158">+12</text>
      <text x="124" y="242">无登记</text>
      <text x="218" y="242">登记无效</text>
      <text x="312" y="242">风险 5%</text>
      <text x="393" y="242">风险 5%</text>
    </g>
    <text x="70" y="24" font-size="10.5" fill="var(--muted)" font-family="inherit">单位：万元；投资 100、毛收益 120；登记成本 2 万元</text>
    <text x="70" y="286" font-size="10" fill="var(--muted)" font-family="inherit">只有风险下降超过执行成本，产权登记才创造正净值。教学算例。</text>
  </svg>
  <figcaption>图 2：产权登记与执行成本的算例。无登记、风险 20% 时净值 −4 万元；登记但风险不降、成本 2 万元时 −6 万元；风险降到 5% 时 +12 万元。单位为万元，数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inst-compare-title fig-inst-compare-desc" viewBox="0 0 460 330" width="100%">
    <title id="fig-inst-compare-title">产权保护与国家能力的四种组合对比</title>
    <desc id="fig-inst-compare-desc">高产权保护加高国家能力支持长期投资和公共品；高产权保护加低国家能力有投资但公共服务弱；低产权保护加高国家能力可能强制征收；两者都低则投资与信任都低。教学对比。</desc>
    <rect x="92" y="42" width="170" height="110" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="104" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">高产权 + 高能力</text>
    <text x="104" y="90" font-size="10" fill="var(--muted)" font-family="inherit">长期投资、合同执行</text>
    <text x="104" y="110" font-size="10" fill="var(--muted)" font-family="inherit">税收→公共品→再投资</text>
    <text x="104" y="132" font-size="10" fill="var(--muted)" font-family="inherit">发展条件较完整</text>
    <rect x="278" y="42" width="170" height="110" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="290" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">高产权 + 低能力</text>
    <text x="290" y="90" font-size="10" fill="var(--muted)" font-family="inherit">私人投资可发生</text>
    <text x="290" y="110" font-size="10" fill="var(--muted)" font-family="inherit">公共品与执行弱</text>
    <text x="290" y="132" font-size="10" fill="var(--muted)" font-family="inherit">增长受基础设施限制</text>
    <rect x="92" y="170" width="170" height="110" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="104" y="194" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">低产权 + 高能力</text>
    <text x="104" y="218" font-size="10" fill="var(--muted)" font-family="inherit">规则能执行但权利不稳</text>
    <text x="104" y="238" font-size="10" fill="var(--muted)" font-family="inherit">征收与强制风险高</text>
    <text x="104" y="260" font-size="10" fill="var(--muted)" font-family="inherit">投资意愿低</text>
    <rect x="278" y="170" width="170" height="110" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="290" y="194" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">低产权 + 低能力</text>
    <text x="290" y="218" font-size="10" fill="var(--muted)" font-family="inherit">合同与税收都弱</text>
    <text x="290" y="238" font-size="10" fill="var(--muted)" font-family="inherit">公共服务不足</text>
    <text x="290" y="260" font-size="10" fill="var(--muted)" font-family="inherit">投资与信任都低</text>
    <text x="282" y="34" font-size="10" fill="var(--muted)" font-family="inherit">国家能力高</text>
    <text x="450" y="34" font-size="10" fill="var(--muted)" font-family="inherit" text-anchor="end">国家能力低</text>
    <text x="74" y="106" font-size="10" fill="var(--muted)" font-family="inherit" text-anchor="end">产权强</text>
    <text x="74" y="234" font-size="10" fill="var(--muted)" font-family="inherit" text-anchor="end">产权弱</text>
    <rect x="14" y="296" width="432" height="26" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="314" font-size="10" fill="var(--muted)" font-family="inherit">教学对比：现实是连续谱，四种组合不是固定国家分类。</text>
  </svg>
  <figcaption>图 3：产权保护与国家能力的四种组合对比。产权强、能力高时投资与公共品互相强化；只有一项强时增长受另一项限制；两项都弱时投资和信任都低。教学对比，不是国家排名。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inst-boundary-title fig-inst-boundary-desc" viewBox="0 0 460 340" width="100%">
    <title id="fig-inst-boundary-title">制度条件的六个适用边界</title>
    <desc id="fig-inst-boundary-desc">检查产权可执行、税收实际能力、可信承诺、本地合法性、权力不对称和外部冲击；任一项缺失，产权或国家能力的效果都会改变。教学边界清单。</desc>
    <rect x="14" y="34" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="58" font-size="10.3" fill="var(--text)" font-family="inherit">1. 产权可执行吗？登记、边界、抵押和法院判决要能落地</text>
    <rect x="14" y="80" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="104" font-size="10.3" fill="var(--text)" font-family="inherit">2. 税收能力真实吗？看税基、征管成本与漏损，不只看法定税率</text>
    <rect x="14" y="126" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="150" font-size="10.3" fill="var(--text)" font-family="inherit">3. 承诺可信吗？政策频繁反转会把风险溢价推高</text>
    <rect x="14" y="172" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="196" font-size="10.3" fill="var(--text)" font-family="inherit">4. 制度与本地规则相容吗？缺少合法性会抬高执行成本</text>
    <rect x="14" y="218" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="242" font-size="10.3" fill="var(--text)" font-family="inherit">5. 权力不对称吗？法律平等不等于进入和执法平等</text>
    <rect x="14" y="264" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="288" font-size="10.3" fill="var(--text)" font-family="inherit">6. 外部冲击改变效果吗？技术、地理和全球环境不能忽略</text>
    <text x="28" y="326" font-size="10" fill="var(--muted)" font-family="inherit">六项共同决定制度效果；单靠一部法律不能替代执行能力。</text>
  </svg>
  <figcaption>图 4：制度条件的六个适用边界。产权可执行、税收实际能力、可信承诺、本地合法性、权力对称和外部冲击都会改变结论；教学边界清单，不是国家评级。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-042-tax-5-zh-t wbf-eco-042-tax-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-042-tax-5-zh-t">税收收入占 GDP 比重：五国（2005—2018）</title>
<desc id="wbf-eco-042-tax-5-zh-d">世界银行税收收入占 GDP 比重年度序列；2005—2018 年五国完整年度观测，共 14 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,188.4 71.2,182.4 100.5,182.6 129.7,192.4 158.9,215.3 188.2,208.9 217.4,199.5 246.6,197.3 275.8,190.6 305.1,186.3 334.3,183.6 363.5,186.8 392.8,180.5 422.0,195.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,188.2 71.2,186.0 100.5,180.8 129.7,179.3 158.9,177.3 188.2,182.4 217.4,178.1 246.6,176.6 275.8,174.9 305.1,175.4 334.3,176.1 363.5,177.6 392.8,176.4 422.0,176.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,75.1 71.2,72.6 100.5,76.9 129.7,78.2 158.9,91.1 188.2,79.2 217.4,80.7 246.6,73.1 275.8,67.4 305.1,67.8 334.3,66.5 363.5,67.9 392.8,61.8 422.0,56.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,210.0 71.2,205.4 100.5,198.7 129.7,195.6 158.9,193.7 188.2,194.7 217.4,193.6 246.6,194.2 275.8,197.6 305.1,199.9 334.3,202.8 363.5,205.2 392.8,202.3 422.0,205.8"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,194.3 71.2,184.1 100.5,174.7 129.7,185.6 158.9,196.9 188.2,191.3 217.4,193.3 246.6,186.9 275.8,185.4 305.1,195.2 334.3,189.5 363.5,183.9 392.8,181.6 422.0,175.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">25.6 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">6.6 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2005</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2018</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">美国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">德国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">法国</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">中国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：税收收入占 GDP 比重：五国（2005—2018）。单位：% GDP；样本：2005—2018 年5国完整年度序列，共 14 个年度观测（美国、德国、法国、中国、印度）；数据来源：World Bank Open Data（GC.TAX.TOTL.GD.ZS），见来源[13]；可复算数据表：docs/data-verification/wb-eco-042-tax.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-042-govt-effectiveness-6-zh-t wbf-eco-042-govt-effectiveness-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-042-govt-effectiveness-6-zh-t">政府效能治理估计值：五国（2002—2025）</title>
<desc id="wbf-eco-042-govt-effectiveness-6-zh-d">世界银行全球治理指标中的政府效能估计值（约 -2.5 至 +2.5），2002—2025 年五国完整年度序列，共 24 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 58.5,214.5 75.0,204.3 91.6,210.3 108.1,206.9 124.6,199.0 141.1,186.7 157.7,187.1 174.2,186.0 190.7,184.9 207.2,187.0 223.7,187.6 240.3,155.9 256.8,153.3 273.3,152.7 289.8,150.1 306.3,153.7 322.9,148.0 339.4,144.5 355.9,148.1 372.4,154.9 389.0,144.3 405.5,138.7 422.0,143.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,64.3 58.5,83.8 75.0,85.3 91.6,85.8 108.1,89.5 124.6,89.6 141.1,89.8 157.7,94.4 174.2,94.3 190.7,94.2 207.2,90.5 223.7,89.3 240.3,86.5 256.8,87.8 273.3,88.0 289.8,87.9 306.3,85.8 322.9,90.7 339.4,100.4 355.9,100.1 372.4,97.6 389.0,103.4 405.5,102.7 422.0,109.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,102.8 58.5,103.2 75.0,102.5 91.6,97.4 108.1,94.8 124.6,103.6 141.1,101.0 157.7,99.2 174.2,98.9 190.7,98.9 207.2,99.9 223.7,92.8 240.3,75.1 256.8,78.5 273.3,72.4 289.8,78.2 306.3,71.8 322.9,71.1 339.4,68.7 355.9,76.2 372.4,57.6 389.0,59.1 405.5,56.7 422.0,58.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,74.1 58.5,83.5 75.0,85.0 91.6,79.5 108.1,76.6 124.6,73.3 141.1,78.2 157.7,76.7 174.2,92.9 190.7,86.2 207.2,80.5 223.7,78.7 240.3,67.2 256.8,67.2 273.3,70.3 289.8,72.2 306.3,76.2 322.9,71.2 339.4,81.5 355.9,76.0 372.4,78.1 389.0,86.4 405.5,90.5 422.0,91.5"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,209.9 58.5,207.0 75.0,193.5 91.6,191.8 108.1,188.9 124.6,183.1 141.1,177.2 157.7,173.7 174.2,174.2 190.7,174.6 207.2,175.4 223.7,174.6 240.3,171.9 256.8,152.1 273.3,152.6 289.8,155.5 306.3,147.8 322.9,147.6 339.4,153.7 355.9,159.4 372.4,154.6 389.0,150.4 405.5,150.5 422.0,150.8"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">2.3 治理估计值（-2.5 至 +2.5）</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.8 治理估计值（-2.5 至 +2.5）</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2002</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：政府效能治理估计值：五国（2002—2025）。单位：治理估计值（-2.5 至 +2.5）；样本：2002—2025 年5国完整年度序列，共 24 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（GOV_WGI_GE_EST），见来源[14]；可复算数据表：docs/data-verification/wb-eco-042-govt-effectiveness.csv。</figcaption>
</figure>

## 常见误解

**“只要法律写了产权，投资就会增加。”** 产权需要登记、边界、抵押和法院执行；纸面权利不能自动降低侵占风险[2]。

**“国家能力就是政府花钱多。”** 能力看实际征收、执行和公共服务交付；高支出低执行不等于高能力[3]。

**“制度可以照搬。”** 制度要与本地非正式规则、权力结构和行政能力相容；照搬条文而缺少执行，成本会很高[1]。

### 决策单：产权保护与侵占风险、国家能力与税收执行、制度的互补性与边界 怎么放进同一张表

这张单子不为《产权、国家能力与发展的制度条件》复述定义，而是把“产权保护与侵占风险”“国家能力与税收执行”“制度的互补性与边界”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，产权保护与侵占风险的哪一种变化会让制度的互补性与边界改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住产权保护与侵占风险的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和国家能力与税收执行的边界在哪里？““只要法律写了产权，投资就会增加。””这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写国家能力与税收执行与制度的互补性与边界的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-042｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-042｜最后写反证。若产权保护与侵占风险上升而制度的互补性与边界没有按预期变化，可能是国家能力与税收执行被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-042｜再把制度放回来。产权保护与侵占风险不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-042｜如果只能保留一行，就保留制度的互补性与边界的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-042｜这张单子不是一次性作业。每读到一个新数字，就回到“产权保护与侵占风险”或“制度的互补性与边界”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-042｜存档时把《产权、国家能力与发展的制度条件》的“产权保护与侵占风险”与“制度的互补性与边界”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-042｜来源怎么用：完整出处见文末来源。这条来自World Bank，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 关联

- 与 **ECO-024 收入分配与不平等** 的关系：母文讲收入分布与再分配；本文讲产权、国家能力和制度怎样影响投资与公共品供给。
- 与 **ECO-020 财政政策** 的关系：税收能力决定财政空间，但征税成本与漏损会改变可用的公共资源。
- 与 **ECO-017 增长与生产率** 的关系：制度通过投资、合同和公共品影响生产率，不是独立的增长要素。
- 与 **HIS-024 制度与历史** 的关系：历史路径塑造产权和国家能力，但制度也会随政治选择变化。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 概念辨别：产权和国家能力分别解决什么问题？为什么仅有产权登记不足以保障投资？
2. 计算：投资 80 万元、成功毛收益 100 万元，侵占概率 25%，预期净值是多少？若登记成本 3 万元、概率降到 10%，净值变为多少？
3. 适用条件：某国通过新法律保护土地产权，但法院积压、登记机关收费高。应优先检查哪两项制度条件？说明它们如何影响法律的实际效果。
4. 用 100 字说明“产权、国家能力与发展的制度条件”里的核心指标，必须写出分母和单位。
5. 把“产权保护与侵占风险”与“国家能力与税收执行”各写成一个可观察变量，并指出二者的时间差。
6. 给“制度的互补性与边界”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《产权、国家能力与发展的制度条件》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《产权、国家能力与发展的制度条件》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《产权、国家能力与发展的制度条件》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **图表解读。** 观察图 1“产权风险如何传导到投资”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“产权保护与侵占风险”。
12. **来源复核（高阶）。** 在《产权、国家能力与发展的制度条件》中，核心来源[1]《World Development Report 2017: Governance and the Law》（World Bank）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 ECO-024 收入分配与不平等 的关系：母文讲收入分布与再分配；本文讲产权、国家能力和制度怎样影响投资与公共品供给。请结合《产权、国家能力与发展的制度条件》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 World Bank 的《World Development Report 2017: Governance and the Law》（https://www.worldbank.org/en/publication/wdr2017，访问日期 2026-11-23），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 ECO-024 收入分配与不平等 的关系：母文讲收入分布与再分配；本文讲产权、国家能力和制度怎样影响投资与公共品供给。结合本文的核心内容：制度（institutions）是约束重复互动的规则、组织与执行机制，包括产权、合同、税收、监管和公共服务[1]。 作答时还应写出边界或反例：产权必须可执行：登记、边界、抵押和法院判决要能落地；只有法律条文、没有执行机构时，产权仍是名义权利[2]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-042-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] World Bank | 用于核对治理是政治与社会互动过程、可信承诺与协调合作对政策有效性重要，以及权力不对称可能导致排斥、俘获和庇护主义；正文投资数字为教学假设。 |
| [2] World Bank | 用于核对正式产权需要国家法律支持与执行机构、登记使权利可对抗第三人并支持抵押与投资；正文不把登记本身写成充分条件。 |
| [3] International Monetary Fund | 用于核对机构能力包括税收征管、法律体系、治理与统计，并影响政策有效性和经济稳定；正文税率与征收成本为教学假设。 |
| [4] OECD | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Commercial service exports (current US$)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“CPIA property rights and rule-based governance rating (1=low to 6=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Benefit incidence of social protection and labor programs to poorest quintile (% of total SPL benefits)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Coverage of social protection and labor programs (% of population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Generosity of social protection and labor programs (% of total welfare of beneficiary households)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Cause of death, by communicable diseases and maternal, prenatal and nutrition conditions (% of total)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示五国税收汲取能力的差异；该指标不含社会保险缴款等非税收入，且样本仅覆盖 2005—2018 年。 |
| [14] 世界银行 | 用于展示五国政府效能的长期位置；该指标基于专家与调查感知，置信区间较宽，不能替代产权登记、合同执行等可核查的制度变量。 |

## 来源

1. World Bank, *World Development Report 2017: Governance and the Law*. https://www.worldbank.org/en/publication/wdr2017
2. Klaus Deininger; World Bank, *Land Policies for Growth and Poverty Reduction*. https://openknowledge.worldbank.org/server/api/core/bitstreams/e2a263a5-307c-563e-b431-51a42583d446/content
3. International Monetary Fund, *Capacity Development*. https://www.imf.org/en/about/factsheets/imf-capacity-development
4. OECD. *GDP and spending*. OECD. <https://www.oecd.org/en/topics/sub-issues/gdp-and-spending.html>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Commercial service exports (current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/TX.VAL.SERV.CD.WT>（访问日期：2026-12-19）
8. World Bank. *CPIA property rights and rule-based governance rating (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.PROP.XQ>（访问日期：2026-12-19）
9. World Bank. *Benefit incidence of social protection and labor programs to poorest quintile (% of total SPL benefits) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/allsp.bi_q1>（访问日期：2026-12-19）
10. World Bank. *Coverage of social protection and labor programs (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/allsp.cov_pop>（访问日期：2026-12-19）
11. World Bank. *Generosity of social protection and labor programs (% of total welfare of beneficiary households) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/allsp.gen_pop>（访问日期：2026-12-19）
12. World Bank. *Cause of death, by communicable diseases and maternal, prenatal and nutrition conditions (% of total) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.DTH.COMM.ZS>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator GC.TAX.TOTL.GD.ZS: GC.TAX.TOTL.GD.ZS*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.TOTL.GD.ZS>（访问日期：2026-12-21）
14. World Bank. *World Bank Open Data indicator GOV_WGI_GE_EST: Government Effectiveness - Governance estimate (approx. -2.5 to +2.5)*. World Bank. <https://data.worldbank.org/indicator/GOV_WGI_GE_EST>（访问日期：2026-12-21）
