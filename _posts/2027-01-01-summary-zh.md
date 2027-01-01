---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 68 条内容中筛选出 3 条重要资讯。

---

**AI 创作者雷达**
1. [Claude 聊天标题与位置数据被误分享给反欺诈服务商](#item-ai-creator-1) ⭐️ 9.0/10
2. [Grok 5 与 River-1-Base 同日发布：两份训练算力披露](#item-ai-creator-2) ⭐️ 7.0/10
3. [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码，单次上限 1 MiB](#item-ai-creator-3) ⭐️ 7.0/10

---

## AI 创作者雷达

<a id="item-ai-creator-1"></a>
### [Claude 聊天标题与位置数据被误分享给反欺诈服务商](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 9.0/10

Anthropic 的一篇支持文章承认，Claude 的聊天标题和位置数据被错误分享给反欺诈服务商。Tom&\#x27;s Hardware 的报道进一步称，Claude Desktop 遥测通过伪装子域名向第三方追踪服务 Sift 发送明文会话标题、硬件细节、时间戳和聊天 URL，并称企业客户没有豁免。该 GitHub 仓库页面以证据汇总形式链接了官方说明、媒体报道和相关帖子。受影响的是 Claude Desktop 用户，尤其是会话标题可能包含健康等敏感信息的场景；第三方报道和用户证据目前仍是对官方承认范围的补充，尚未全部得到独立证实。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「为何现在值得关注」** Anthropic 官方已确认部分数据被错误分享，而第三方报道把问题扩展到 Claude Desktop 的遥测内容和明文会话标题，使事件从单次误分享变成需要核查遥测链路的隐私与合规问题。材料尚未给出完整时间线或独立审计结果，相关影响范围仍待验证。

**「内容角度」** 可做角度：对照 Anthropic 官方支持文章与 Tom&\#x27;s Hardware 报道，逐项列清哪些数据流已被官方承认、哪些来自第三方报道或评论者所称的本地缓存证据，并重点追问企业客户无豁免这一说法是否有更完整的证据。

**「社区讨论」** 评论中，多名用户对明文会话标题被发送给反欺诈追踪器表示难以接受，并有人称在 Mac 本地缓存中看到含个人健康查询的标题被发送；一位自称曾在 Sift 工作的用户从欺诈评分和额外验证流程角度解释了这类数据可能的用途。另有评论称相关模块带有阻止代理撰写分析的提示注入，这一说法来自评论者，材料中未独立证实。

**标签**: `#Claude Desktop`, `#隐私与遥测`, `#Anthropic`, `#数据共享事件`, `#安全与合规`

---

<a id="item-ai-creator-2"></a>
### [Grok 5 与 River-1-Base 同日发布：两份训练算力披露](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 7.0/10

2026 年最后一天，SpaceX Super Intelligence 发布 Grok 5，称其在 SpaceX 与特斯拉真实工程内部基准上“超过所有公开可用模型”；第三方 Artificial Analysis 给出 60 分，与 Gemini 4 Neon 持平、比 Grok 4.7 高 25 分，但落后于 OpenAI 和 Anthropic 的最佳模型。公司还披露 Grok 5 是 1.8 万亿参数循环 Transformer、训练 100 万亿 token，使用新 C++ 技术栈并在 11 天内跑在 22 万块 NVIDIA GPU 上；Simon Willison 已获得 Grok Build 中的测试资格。同日，由 xAI 联合创始人 Igor Babuschkin 担任 CEO 的 River 发布开放权重模型 River-1-Base，规格为 2.66 万亿参数、52.8B 激活、1M 上下文，团队称由 4 人在约 60 天内完成，耗用约 138 万 GB300 GPU 小时、按示例市价约 750 万美元；Hugging Face 上模型体积为 5.32TB，许可证要求下游模型名称中带有“River”。

rss · Simon Willison · 12月31日 23:33

**「为何值得关注」** 两条发布都集中在 2026 年最后一天，并都给出了训练算力数字；Simon Willison 认为，闭源与开放权重实验室同时披露训练算力，为这一年收尾带来了少见的透明度。Grok 5 的“超越所有公开模型”仍是公司内部基准自述，第三方评分显示它与 Gemini 4 Neon 持平、落后于 OpenAI 和 Anthropic 的最佳模型。

**「内容角度」** 可做角度：并排对照同一天发布的两份训练算力披露——Grok 5 的 22 万块 GPU 训练 11 天，与 River-1-Base 的约 138 万 GB300 GPU 小时、按示例费率约 750 万美元估算——讨论闭源与开放权重实验室在披露口径上的差异，同时明确区分公司自述、第三方评分与尚未验证的能力结论。

**标签**: `#Grok 5`, `#模型发布`, `#第三方评测`, `#基准测试`, `#信息不完整`

---

<a id="item-ai-creator-3"></a>
### [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码，单次上限 1 MiB](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

12 月 31 日，Mooth 发布报告称，ChatGPT 桌面版在关闭训练和遥测开关后，仍会以明文上传本地仓库的代码改动，单次最多 1 MiB。报告称该行为在 macOS 版 26.1218.102019 上、仅输入一句“hi”时也会触发，依据是反编译和虚拟机抓包；上传事件名为 codex\_turn\_diff\_event，内容包含未提交改动以及未被 .gitignore 排除的文件，且未做敏感信息过滤。作者建议敏感仓库改用命令行版。该说法目前来自单一来源，尚无 OpenAI 回应或独立复现。

telegram · zaihuapd · 1月1日 01:59

**「为何值得关注」** 报告给出了具体版本、事件名、抓包与反编译依据以及 1 MiB 上传上限，因此具备复核条件；但它尚未得到独立验证，也缺少 OpenAI 的回应，所以目前更适合作为待核实的安全提示，而非已确认漏洞。

**「内容角度」** 可做角度：从“关闭开关不等于停止上传”这一报告主张切入，逐项核对版本、事件名、触发条件和 1 MiB 上限，同时明确标注单一来源与未获回应的状态，讨论开发者对敏感仓库可采取的隔离或替代方案。

**标签**: `#ChatGPT桌面版`, `#隐私安全`, `#代码上传`, `#数据泄露`, `#Codex`

---