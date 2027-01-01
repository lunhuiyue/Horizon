---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 36 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [Grok 5 公布架构细节：1.8 万亿参数循环式模型](#item-tech-news-1) ⭐️ 8.0/10
2. [River-1-Base：2.66 万亿参数开放权重基座模型](#item-tech-news-2) ⭐️ 7.0/10
3. [《大家整天都在干什么？》谈 AI 与工作变化](#item-tech-news-3) ⭐️ 7.0/10
4. [Brendan Gregg 谈如何给大模型写性能优化提示词](#item-tech-news-4) ⭐️ 7.0/10
5. [Claude Desktop 被指伪装子域向 Sift 发送明文对话标题](#item-tech-news-5) ⭐️ 7.0/10

**AI 玩法指南**
1. [unkernel：把 Linux 内核编译成 WebAssembly](#item-ai-creator-1) ⭐️ 8.0/10

**天文与航天**
1. [2027 年观星日历：最长陆地日全食领衔](#item-science-news-1) ⭐️ 7.0/10
2. [OSIRIS-APEX 捕获地球海洋反光](#item-science-news-2) ⭐️ 6.0/10

**GitHub 热门项目**
1. [Maigret：用用户名跨约 3 万个网站搜集公开档案](#item-tech-blog-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Grok 5 公布架构细节：1.8 万亿参数循环式模型](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Hacker News 上关于 Grok 5 的讨论引用了发布文章中的具体技术数字：这是一个 1.8 万亿参数的循环式 Transformer（同一组网络层反复计算几遍，用更多计算换推理深度），用 100 万亿 token 训练，并把强化学习（RL，让模型靠试错自我改进）的训练流程重写，以便更快地做实验。第三方汇总网站称它已进入 beta，在 AA 智能指数上得 60 分，而前代 Grok 4.7 是 34 分，但仍低于 Claude Opus 5.6 的 65 分。这些分数由厂商自述、经第三方转述，本轮素材没有附上原始文章或官方基准页面，因此不能当成独立验证的结果。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 循环式（looped）架构指的是让模型把同一批层反复跑多轮，用额外计算换取更强的推理，而不是一味把参数堆大；据第三方报道，xAI 此前在 Grok 路线图中就透露过这种循环架构，这次的参数与训练量可以看作把当时的说法落到具体数字。Grokipedia 词条把它记为 Grok 系列的第五个主要版本，目前处于有限 beta。

**「实际影响」** 据 ai-tldr 汇总，xAI 称新模型的集群每块 GPU 能服务相当于 Grok 4.7 五倍的 token 量，如果属实，这对用户意味着更低的调用价格或更宽松的速率限制，日常使用的门槛会下降。但同一份汇总也指出它在 AA 智能指数和 Terminal-Bench 4.1 上仍落后于 Claude Opus 5.6，而 Grokipedia 还提到官方尚未公布基准结果，所以想把它接进写代码或自动化任务的人，最好先用自己的活儿实测再决定是否迁移。

**「讨论中的观点」** 有评论认为，在服务商之间切换成本很低的当下，真正的优势是少给用户无谓的拒答、把用户当成年人对待，并希望新模型在这一点上兑现承诺；另一位评论者则更看重工程细节，认为重写强化学习训练流程、优先提高实验吞吐，是直奔瓶颈的正确做法。也有人表示不习惯看到 1.8 万亿参数、100 万亿 token 这类具体数字被公开，并好奇各家实验室是收敛到了相似的优化方法，还是各自发明了不同做法却得到差不多水平的结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grokipedia.com/page/Grok_5">Grok 5 — Grokipedia</a></li>
<li><a href="https://kantan.news/news/spacex-and-xai-announce-grok-5-model-18-trillion-parameter-recurrent-architecture">SpaceX and xAI Announce Grok 5 Model: 1.8 Trillion Parameter ...</a></li>
<li><a href="https://ai-tldr.dev/releases/xai-grok-5/">Grok 5 — xAI&#x27;s 1.8T-parameter frontier model enters beta ...</a></li>

</ul>
</details>

**标签**: `#Grok 5`, `#large language models`, `#looped transformers`, `#RL training`, `#AI releases`

---

<a id="item-tech-news-2"></a>
### [River-1-Base：2.66 万亿参数开放权重基座模型](https://river.ai/river-1-base) ⭐️ 7.0/10

River AI 发布了 River-1-Base，一个 2.66 万亿参数的开放权重基础模型（base model，预训练得到的底模）。公司还提出，用户可免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash，条件是共享自己的模型调用轨迹（traces，指交互记录）。不过现有材料没有给出基准测试、许可证、架构细节或独立验证结果，评论者也质疑其原创性并担心轨迹共享的隐私代价。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 按 River 的模型卡说明，River-1-Base 是预训练得到的基础权重，不是指令微调模型或聊天模型；使用时，应按原始文档或代码补全的方式来提示，并在评估协议要求时加上起始标记 \[BOS\]（ID 128000）。官方页面还称，该模型总参数为 2.66 万亿，但处理每个 token（模型读写文字的基本单位）只激活 528 亿参数，约为五十分之一，并原生支持 100 万个 token 的上下文。

**「实际影响」** 如果打算把 River-1-Base 接入自己的工作流程，目前还无法从公开材料确认许可证是否允许商用，也缺少基准成绩来判断它是否值得替换现有模型。对愿意参与“免费调用换轨迹”的人来说，River 会拿到真实的对话记录，提交前最好先确认哪些内容可以对外提供。

**「社区讨论」** 讨论主要围绕原创性和隐私展开：itkovian\_ 认为 River 的方案几乎是 Stanford Marin 开源配方的翻版，至少应公开致谢；knhash 则认为“免费用模型、共享调用轨迹”的交换值得参与，因为可以自己决定交出哪些对话。另有 simonw 追问，2.66 万亿参数是否已是目前最大的开放权重模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model release`, `#model training`, `#privacy`

---

<a id="item-tech-news-3"></a>
### [《大家整天都在干什么？》谈 AI 与工作变化](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

一篇题为《大家整天都在干什么？》的随笔讨论了自动化和 AI 可能如何改变各类职业，包括软件工程岗位，并质疑对“哪些工作会消失”作出确定预测的做法。文章属于观点分析，不是新研究、产品发布或已经发生的事件；Hacker News（科技从业者社区）上的讨论则集中在这些预测有多可信，以及失业开发者的实际处境。

hackernews · todsacerdoti · 12月31日 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)

**「背景」** 文章借房地产经纪人的经历作对照：早些年房源信息不再由经纪人独占后，外界曾预计这个职业会消失，但它仍因信任、谈判和撮合等人工服务而存在。

**「社区讨论」** 评论区对预测的看法并不一致：有读者对文章用房地产经纪人说明职业韧性的段落提出保留，也有人认为“五年内四分之一计算机相关岗位消失”比“所有工作都会消失”更可信。另一些读者反驳说，应先采访正在找工作的开发者，了解他们的实际处境。

**标签**: `#AI and labor`, `#software engineering careers`, `#automation`, `#industry analysis`, `#Hacker News discussion`

---

<a id="item-tech-news-4"></a>
### [Brendan Gregg 谈如何给大模型写性能优化提示词](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发表《Performance Prompts》，分享用大语言模型做性能分析与优化时的提示词实践经验。内容面向需要定位和优化性能问题的工程师，也谈到智能体在剖析、重构和代码清理上的局限。这是一份实践指南，并非新工具或产品发布；现有材料未包含原文正文，具体提示词示例和实测结论无法进一步核实。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** 据 Gregg 在 SREcon EU 2026 的演讲材料，他把性能工作视为正进入继“性能数学”和“性能工具”之后的第三个阶段，重点转向 AI 提示词、技能和智能体。该演讲讨论的提示词主要用于 OpenAI 的 Codex 工具，且以 CPU 分析为主；材料写于 2026 年 9 月，并提醒到 2027 年 9 月内容很可能已经变化。

**「实际影响」** 对想把 AI 助手用于性能调优的开发者来说，更可靠的做法是先提供真实的 CPU 剖析（采样程序运行时的 CPU 使用）或监控数据，再要求模型解释瓶颈并给出可验证的改动建议。让模型“随便找几个优化点”容易得到看似合理、实则无法对应实测热点的清单，落地前需要逐条核对。

**「社区讨论」** 评论区对智能体的实际能力看法不一：有读者报告，智能体已经能在少量指令下自行运行 CPU 剖析，但结果仍不稳定；也有读者提醒，像“找出 10 个可优化点”这样的要求会逼模型凑数，生成可信却并不成立的建议。多位实践者都强调，给智能体可靠的剖析数据、允许重构旧代码并明确约束，比堆长提示词更关键。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://www.usenix.org/system/files/srecon26emea_slides_plenary-gregg.pdf">SREcon EU 2026 Performance Prompts</a></li>

</ul>
</details>

**标签**: `#performance-engineering`, `#LLM-prompting`, `#profiling`, `#AI-assisted-development`, `#developer-tools`

---

<a id="item-tech-news-5"></a>
### [Claude Desktop 被指伪装子域向 Sift 发送明文对话标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

一名研究者 David Bellamy 在 GitHub 公开了他本机缓存里的记录，称 Claude Desktop 在数百次后台请求中，通过 Anthropic 品牌域名下的子域 s-cdn.anthropic.com，向第三方反欺诈公司 Sift 发送了 Claire 账号 ID、Mac 的详细硬件指纹、具体对话网址，以及他私人对话的明文标题（其中包含个人健康方面的提问）。这些指控目前来自他个人的取证和媒体报道，尚未有公开的独立技术审计确认。据 Axios 和 CNBC 报道，Anthropic 随后已关闭该测试；CNBC 称该测试涉及符合条件用户中不到 10% 的人。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 并非完全未披露：证据仓库指出，Anthropic 在其公开的月度/供应商清单（Subprocessor List）中把 Sift 列为“欺诈与滥用检测”用途的第三方。争议点因此不在“有没有这家合作方”，而在于流量走的是看起来像官方 CDN 的 anthropic.com 子域，以及被上报的内容是否包含那些明文对话标题。

**「实际影响」** 对普通用户来说，这项测试被关闭并不等于已经发出的标题被收回，数据库里该传的可能已经传完了。据 Axios 报道，一些安全从业者和开发者已公开发声并取消订阅；想自查的人，可以像这名研究者一样查看本地缓存里对 s-cdn.anthropic.com 的请求记录。

**「讨论中的分歧」** 一位自称曾在 Sift 工作的评论者（dmarcantonio）解释说，Sift 提供的是反欺诈判定服务，由付费客户自行设定风险阈值、命中后追加身份验证，暗示数据用途未必有看起来那么严重；r\_lee 则反问，既然日志里出现了明文私人对话标题（包括健康查询），这本身就“难以辩护”。另一位评论者 matltc 主张，只要存在遥测就该假设数据全被收集。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/ claude - sift -beacon-evidence · GitHub</a></li>
<li><a href="https://www.axios.com/2026/12/29/anthropic-backlash-claude-secret-tracking-tool">Claude users erupt over Anthropic&#x27;s hidden tracking tool - Axios</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Claude Desktop`, `#third-party trackers`, `#data leakage`, `#security`

---

## AI 玩法指南

<a id="item-ai-creator-1"></a>
### [unkernel：把 Linux 内核编译成 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

Pooya Parsa（Nitro、H3、UnJS 的作者）发布 unkernel，自称是“编译成 WebAssembly 的真实 Linux 内核”；WebAssembly 是一种可在浏览器中运行的字节码格式。该项目于 2026 年 11 月发布，配套的 unkernel-rs 提供了 Rust 与 Python 包，以 Wasmtime（WebAssembly 运行时引擎）驱动 Linux 7.x 微型虚拟机。Simon Willison 给出可复现的试用方式：用 uv（Python 包管理工具）执行 \`uv run --with unkernel-rs python -c '...'\`，调用 \`Vm\(\).shell\("uname -a"\)\` 后，返回的 aarch64 输出为 \`Linux unkernel 7.3.4+ ... Mon Nov 30 11:42:45 UTC 2026\`。与 v86（开源 x86 全机模拟器）模拟整台电脑的做法不同，unkernel 由内核直接处理系统调用，因此更轻、更快；Willison 还提到，它有望作为服务端代码沙箱。

rss · Simon Willison · 12月31日 23:47

**「为何值得关注」** 项目 11 月刚发布，已吸引不少活跃度；Willison 提供的 uv 一行命令让读者可以立刻自行验证，而“服务端沙箱”目前只是他对潜力的判断，尚缺独立的安全与性能测试。

**「内容切入角度」** 可做角度：按 Willison 的一行命令实际运行一次，记录需要哪些前置条件、输出显示的是什么内核架构，再对照 v86 说明“内核直接处理系统调用”和“全机模拟”的差别，并明确标注服务端沙箱用途仍未经独立验证。

**标签**: `#WebAssembly`, `#Linux 微型虚拟机`, `#代码沙箱`, `#开源工具`, `#本地部署`

---

## 天文与航天

<a id="item-science-news-1"></a>
### [2027 年观星日历：最长陆地日全食领衔](https://www.space.com/stargazing/15-must-see-skywatching-events-in-2027-from-supermoons-to-the-eclipse-of-the-century) ⭐️ 7.0/10

太空网（Space.com）刊出的一份 2027 年观星日历列出 15 个值得留意的天象，其中 8 月 2 日的日全食最受关注：全食带穿过西班牙南部、北非和中东，最长全食约持续 6 分 23 秒，是到 2114 年前陆地上可见的最长日全食。清单还包括 2 月 6 日的日环食、2 月 19 日的火星冲日、1 月 22 日和 2 月 20 日的两次超级月亮，以及月掩昴星团和几场流星雨。这些日期和时长来自天体运行的常规推算，属于公众观测指南，而不是新的研究结果。

rss · Space.com · 12月31日 13:00

**「背景」** 日食发生在月球运行到太阳与地球之间时：月球离地球较远、看起来比太阳小，就留下“火环”，即日环食；月球看起来足够大并正好挡住太阳时，才是日全食。冲日指地球位于行星与太阳之间，行星整夜都明亮可见；超级月亮是满月恰逢月球接近近地点（离地球最近的位置）；月掩昴星团则是月球从“七姐妹”星团前方经过，把星点逐个遮住。对普通观星者来说，这份日历的用处是提前安排观测时间和地点；观赏日食必须戴合格护目镜，只有日全食的短暂全食阶段可以取下。

**标签**: `#astronomy`, `#skywatching`, `#solar eclipses`, `#planetary observation`, `#public science`

---

<a id="item-science-news-2"></a>
### [OSIRIS-APEX 捕获地球海洋反光](https://www.space.com/astronomy/earth/nasas-osiris-apex-probe-used-earth-as-a-stand-in-to-practice-hunting-for-habitable-planets) ⭐️ 6.0/10

2025 年 9 月 24 日，NASA 的 OSIRIS-APEX 探测器在前往小行星阿波菲斯、借地球引力转向的途中，从约 5.96 万公里外回望地球，捕捉到了阳光经地球海洋反射形成的“海洋反光”。研究团队把探测器从远处测到的反射光与地球观测卫星的近距离图像作比对，借此分辨海洋、云层和陆地如何改变地球反光；相关论文 12 月 16 日发表在《自然》，项目科学家艾米·西蒙（Amy Simon）是主要作者。这项工作的意义是验证一种从遥远光点中辨认海洋线索的方法，为未来寻找宜居系外行星提供校准，但它只是以地球为替身的试验，并非在别的星球上发现了宜居环境或生命。

rss · Space.com · 12月31日 16:00

**「证据与局限」** 论文于 12 月 16 日发表在《自然》，论文报道的观测在 2025 年 8 月 21 日至 9 月 25 日之间完成；支持结论的关键，是团队将探测器从远处记录的地球反射光，与地球观测卫星拍下的细节图像进行对照，从而识别海洋、云和陆地对光信号的不同影响。需要强调的是，这是一次以地球作为系外行星模拟对象的方法验证，并没有在任何系外行星上实际测到海洋或生命信号；研究团队计划在 2027 年和 2029 年再次让 OSIRIS-APEX 观测地球，以检验季节变化对反光信号的影响。

**「背景」** 系外行星（太阳系外的行星）在现有望远镜里通常只是一个光点，即便它位于“宜居带”——恒星周围温度可能允许液态水存在的区域——也很难看清表面。NASA 拟议中的宜居世界天文台（Habitable Worlds Observatory，HWO）打算直接拍摄附近恒星周围的类地行星并分析其大气，而这次用地球练手，正是为了将来能从微弱的反射光里辨认海洋等宜居线索。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.natureworldnews.com/articles/74618/20261217/nasas-osiris-apex-caught-earths-ocean-glint-test-spotting-seas-distant-worlds.htm">NASA’s OSIRIS-APEX Caught Earth’s Ocean Glint, a Test for ...</a></li>
<li><a href="https://www.nature.com/articles/s41586-026-11395-6">Spectral observations of Earth as a habitable ... - Nature</a></li>

</ul>
</details>

**标签**: `#astronomy`, `#exoplanets`, `#space missions`, `#habitability`, `#OSIRIS-APEX`

---

## GitHub 热门项目

<a id="item-tech-blog-1"></a>
### [Maigret：用用户名跨约 3 万个网站搜集公开档案](https://github.com/soxoj/maigret) ⭐️ 6.0/10

github · soxoj · 1月1日 01:55

**「背景」** 想通过一个用户名了解某人在网上留下了哪些公开痕迹，通常需要在不同网站逐个检索，费时且容易遗漏。GitHub 上的 soxoj/maigret 就是把这件事自动化的工具。

**「方案」** Maigret 是一个 Python 写的命令行工具（CLI，即在终端里输入命令运行的程序），作者对它的定位很简单：只凭一个用户名，去大约 3 万个网站检索，把某人的公开信息汇成一份“档案”。它适合安全研究人员、调查人员，或者单纯好奇的人快速摸清一个用户名关联的公开账号分布。项目目前有 42,975 颗星，当天新增 152 颗，说明使用面相当广、关注度仍在持续。需要说明的是，现有信息只有仓库简介和星标数据，没有给出检索准确率、误报情况，也没有性能数据；至于是否可以、以及在什么范围内使用这类搜索，原文同样没有提供相关说明或建议，使用者需要自行判断合规边界。

**「启示」** 超过 4 万星标表明，靠一个用户名批量搜索公开站点仍是刚需；但流行度不等于准确性，用之前应对结果做人工核实，并留意其使用边界。

**标签**: `#OSINT`, `#Python`, `#CLI`, `#username-search`, `#privacy`

---
{% endraw %}
