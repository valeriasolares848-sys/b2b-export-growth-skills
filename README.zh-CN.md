# 外贸独立站增长技能包

> English version: [README.md](README.md)

## 这是什么

一套给 AI 助手用的技能（Skills），来自一家中国外贸工厂做 B2B 独立站和海外客户开发的实战总结。不是理论清单：每条规则基本都对应一个真实踩过的坑——比如三语站的 hreflang 标记写错一位、整站语言版本被搜索引擎忽略；比如把「产品像不像」和「客户会不会买」混为一谈，开发了一堆没购买力的公司。

技能是给 AI 助手读的操作手册：把技能文件放进支持 Skills 的 AI 工具（Claude Code 等），然后用自然语言下指令，AI 会按手册里的流程和红线干活。

## 4 个技能各解决什么问题

| 技能 | 解决什么问题 |
|------|-------------|
| [seo-audit](skills/seo-audit/SKILL.md)（SEO 体检） | 独立站为什么没流量、页面为什么排不上去。按「能不能被抓取收录 → 技术地基 → 页面优化 → 内容质量 → 外链权威」的顺序体检，含多语言站的 hreflang / canonical 专项。 |
| [ai-seo](skills/ai-seo/SKILL.md)（AI 搜索可见度） | ChatGPT、Perplexity、Google AI 概览回答买家问题时，为什么引用竞品不引用你。含 AI 可见度审计流程、答案块写法、llms.txt 要点。 |
| [competitor-profiling](skills/competitor-profiling/SKILL.md)（竞品画像） | 把一家竞品研究成一份带日期、可对比的画像：定位、产品线、市场、SEO、社媒。核心纪律是事实、推断、含义三层分开，没看到不等于没有。 |
| [prospect-verification](skills/prospect-verification/SKILL.md)（客户核实） | 海外潜在客户值不值得开发，先核实再打分。证据优先：五源核查、证据分级、产品匹配和购买可能性分开评，避免把时间花在没购买力的公司身上。 |

## 适合谁

- 做外贸独立站（B2B 询盘站，不在线卖货）的工厂和贸易商
- 站是多语言的（比如英文 + 目标市场语言），靠 Google 和 AI 搜索拿询盘
- 在主动开发海外批发商、进口商、经销商、工程采购商
- 预算有限，只用免费工具（这套技能全程只用免费工具和免费额度）

不适合：纯 C 端电商、靠平台流量（亚马逊、阿里国际站）为主的卖家。

## 怎么用

1. 把 `skills/` 下需要的技能文件夹放进你的 AI 工具的技能目录（具体路径看工具文档）。
2. 先把技能里标了「换成你的实际情况」的地方改掉：你的产品线、目标市场、起订量和交期的真实说法、你有没有认证（没有就明说没有，绝不编）。
3. 用自然语言下指令，例如：「按 seo-audit 给我的站做一次体检」「查一下 AI 回答『XX 产品批发商』时有没有引用我们」「把这家公司核实一遍，值不值得开发」。

一条贯穿全部技能的红线：**不编造**。不编认证、不编价格、不编客户案例、不编规格。AI 查不到的就写「没查到」，这是这套方法能长期用的前提。

## 许可证

MIT 许可证：可以自由使用、修改、再分发，包括商用，保留版权声明即可。

其中 seo-audit、ai-seo、competitor-profiling 三个技能改编自
[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)（MIT 许可证），
按外贸 B2B 独立站的场景重写，特此致谢。prospect-verification 为原创框架。

## 关于

这套技能来自 [VANSELI LIGHTING](https://vanselilighting.com) 做 B2B 独立站和海外客户开发的实战总结，脱敏后开源。技能正文目前为中文，英文版在路上。
