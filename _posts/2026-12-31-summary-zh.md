---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 45 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [直观理解大语言模型：How LLMs work 图文指南](#item-tech-news-1) ⭐️ 8.0/10
2. [NIST 项目页列出淘汰 RSA 与 ECC 的后量子迁移时间表](#item-tech-news-2) ⭐️ 7.0/10
3. [USB-C 兼容性陷阱与排查工具](#item-tech-news-3) ⭐️ 7.0/10
4. [Ladybird 浏览器引擎推出 Windows 版 alpha](#item-tech-news-4) ⭐️ 7.0/10
5. [Terminal Graphics Kit：在终端里渲染动态图形](#item-tech-news-5) ⭐️ 7.0/10
6. [40C3 演讲：终端模拟器可被转义序列指纹识别](#item-tech-news-6) ⭐️ 7.0/10

**GitHub 热门项目**
1. [nv-uefi-unlocker：Rust 写的 NVIDIA 显卡 UEFI 解锁工具](#item-tech-blog-1) ⭐️ 6.0/10

**天文与航天**
1. [2026 年太空望远镜盘点：哈勃 20 万圈、罗曼首图](#item-science-news-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [直观理解大语言模型：How LLMs work 图文指南](https://www.jonathanlhuang.com/llms/) ⭐️ 8.0/10

Jonathan Huang 发布的图文指南《How LLMs work》用直观、可视化的方式解释大语言模型（LLM，能生成文字的 AI 模型）如何根据输入文本生成回答。它面向想建立整体直觉的普通读者，而不是研究报告；Hacker News 上的讨论既肯定了它的呈现方式，也指出它对推理模型、工具调用和计算类问题的解释仍然有限。

hackernews · jonathanhuang · 12月30日 16:38 · [社区讨论](https://news.ycombinator.com/item?id=51120884)

**「背景」** 大语言模型的常见入门解释是“预测下一个词”：模型先在海量文本上训练出一组权重（可以理解为大量可调的数值），运行时再根据前文判断最可能接上的词。按这个框架，输入“法国的首都是”会得到“巴黎”，但更复杂的推理和计算并不能只靠这个比喻说清。

**「实际影响」** 对普通读者和自学者来说，这篇指南适合用来建立“模型为什么会接话”的基本直觉，但不应把它当成覆盖推理和工具调用的完整教材。若想弄懂模型如何完成多步计算或调用外部工具，还需要补充其他材料。

**「社区讨论」** 评论者一方面称赞它的排版和可视呈现，另一方面也指出解释深度有限：有人追问模型如何回答“多少小苏打和醋能产生 456 毫升二氧化碳”这类需要计算的题，有人不认同“在提示词末尾重复指令可提高准确率”的说法，认为推理模型生成的中间推理步骤已能起到类似作用。还有人推荐 Stephen Wolfram 2023 年的《What Is ChatGPT Doing… and Why Does It Work?》，并希望后续补充工具调用与推理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jonathanlhuang.com/llms/">How LLMs work · Jonathan Huang</a></li>

</ul>
</details>

**标签**: `#LLM explainer`, `#technical education`, `#visualization`, `#machine learning`, `#Hacker News discussion`

---

<a id="item-tech-news-2"></a>
### [NIST 项目页列出淘汰 RSA 与 ECC 的后量子迁移时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST 的“加密算法迁移”项目页列出了从 RSA 和椭圆曲线加密（ECC，当前最常用的两类公钥加密）转向后量子算法（能抵抗量子计算机破解的新算法）的时间表；页面写明，2028 年 12 月 31 日之后，RSA 与 P-384 及以上曲线的 ECC 都会被列为“弃用”（deprecated，即不再建议使用，但尚未禁用）。该页面是持续更新的标准进度跟踪页，并非发布了新算法；有评论者指出，与上个月相比没有太多新内容，比较显眼的是要求彻底转向后量子，而不只是更换更长的曲线，而且时间表相当激进。页面底部还提供了 JSON 数据链接（一种便于程序读取的格式），方便定期检查变化。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST 的 IR 8547 报告为此前已给出总体安排：RSA 和 ECC 大约在 2030 年后弃用、2035 年后禁用；项目页则把不同算法的节点拆开列出，其中 RSA 和 P-384 及以上曲线的弃用时间更早，定在 2028 年底。

**「实际影响」** NIST 已于 2024 年 8 月定稿首批三个后量子标准，美国联邦机构则把 2035 年作为完成迁移的目标，因此现在要做的更多是替换，而不是继续等待。对于有合规要求或需要长期保存敏感数据的机构，这意味着要在 2030—2035 年窗口内换掉 RSA/ECC，并让加密模块可以替换（crypto agility，即随时更换算法的能力），以便跟上后续标准变动。

**「社区讨论」** 评论者意见不一：有人质疑 2028 年这个期限太长，认为在风险迫近的背景下，把时间表定在两年之后已经不现实；也有人认为页面基本只是重复已公开的信息，真正的新点是要求彻底后量子化，而不只是使用更大的曲线。一位自称非加密专业的评论者直接问，现在生成 SSH 密钥和 JWT 应该用什么算法；另一位评论者则建议把页面底部的 JSON 链接当作定期检查变化的“哨兵”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://quantumgate.ae/blog/nist-ir-8547-final-pqc-migration/">NIST IR 8547 Final: PQC Deadlines and What Changed</a></li>
<li><a href="https://openssl-corporation.org/blog/post-quantum-cryptography-now-has-deadlines.html">Post - Quantum Cryptography Now Has Deadlines · OpenSSL...</a></li>
<li><a href="https://www.amerisourcecon.com/post/post-quantum-cryptography-migration-preparing-enterprise-infrastructure-for-the-quantum-era">Post - Quantum Cryptography Migration : Preparing Enterprise...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity`, `#cryptographic migration`, `#opensource-adjacent infrastructure`

---

<a id="item-tech-news-3"></a>
### [USB-C 兼容性陷阱与排查工具](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇长文梳理 USB-C 的兼容性陷阱和难排查的故障，重点不是新标准或新产品，而是接口统一后为什么仍会出现充不上电、表现不符预期却难以定位是线、端口还是设备的问题。评论区补充了廉价 USB-C 设备不兼容合规 PD 充电器的实例，并推荐 whatcable、usbeehive 等用于查看线缆和端口能力的工具。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景知识」** USB-C 设备接入充电器后，要先通过 CC（配置通道，负责判断供电方向与电流）引脚完成握手；受电设备通常靠 CC1、CC2 上的 5.1 kΩ 电阻表明身份，充电器才会按合规流程供电。缺少这两枚电阻的“哑”设备就可能无法让合规 USB-C PD（供电协商协议）充电器正常输出。

**「实际影响」** 对普通用户和折腾党而言，直接后果是同一套线材和充电头未必能覆盖所有 USB-C 设备，故障时也缺少明确提示。若手头有这类不合规设备，评论区给出的低成本办法是备一根 USB-A 转 USB-C 短线，从 USB-A 口充电。

**「社区讨论」** 有评论者认为 USB-C 把物理不兼容换成了更难定位的静默失败，也有人分享廉价设备因缺少两枚电阻而无法用合规 PD 充电器充电，只能改用 USB-A 转 USB-C 线。另一位评论者则相反，认为真正统一到 USB-C 后只带一套充电器和线材很省心，还有人推荐 whatcable、usbeehive 这类查线工具并呼吁建立合规查询表。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.slashgear.com/2080896/plugging-these-devices-into-wrong-usb-port-can-damage-them/">Plugging These 5 Devices Into The Wrong USB Port Can Damage Them</a></li>
<li><a href="https://heyvector.co/blog/usb-c-cc-resistors">USB - C power for your board: the 5.1 kΩ CC resistors and why they...</a></li>

</ul>
</details>

**标签**: `#USB-C`, `#hardware interoperability`, `#USB Power Delivery`, `#open-source diagnostics`

---

<a id="item-tech-news-4"></a>
### [Ladybird 浏览器引擎推出 Windows 版 alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 的 Windows 版 alpha（早期测试版）构建现已开放下载，这个独立、非 Chromium（Chrome 背后的开源引擎）的浏览器引擎由此把支持范围扩大到 Windows。它主要面向愿意尝鲜的用户；由于仍处于 alpha 阶段，功能和稳定性都还不完整。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** 据项目官网说明，此次发布的 Windows 版 alpha 版本号为 2026.53.0，与 macOS、Linux 版本并列提供；团队表示原本打算更晚才支持 Windows。Ladybird 是由非营利组织支持的从零开发浏览器引擎，这也是它被视为 Chromium 之外一个独立选项的原因。

**「实际影响」** 对普通用户和爱折腾的人来说，现在可以在 Windows 上直接试用一个不基于 Chromium 的浏览器；但官方也提醒这是 alpha 软件，部分网站会无法正常使用，浏览器有时会崩溃，遇到问题可以在浏览器内报告。现阶段它更适合当作备用浏览器或试验平台，而不是唯一的主力浏览器。

**「社区讨论」** 有用户认为 Ladybird 很适合嵌入其他程序，并预期会出现基于它的 Electron/Tauri（打包桌面应用的工具）类项目；也有人实测在 macOS 上，canvas（网页绘图区）密集型网站比 Chrome 略慢，一个 Wasm（网页里运行的编译程序）乐器应用延迟多约 50–100 毫秒，但对其从零开发的完成度评价很高。另有用户报告，首次空白启动约占 112MB，打开 5–6 个重站点约占 1.5GB，关闭后马上回落到约 180MB；还有人注意到它启动后没有立刻发出网络请求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ ladybird : Truly independent web browser</a></li>

</ul>
</details>

**标签**: `#browsers`, `#open-source`, `#web-engines`, `#windows`, `#ladybird`

---

<a id="item-tech-news-5"></a>
### [Terminal Graphics Kit：在终端里渲染动态图形](https://www.tgk.dev/) ⭐️ 7.0/10

Terminal Graphics Kit（简称 tgk）是一个让终端或终端编码代理（在命令行里帮着写代码的 AI 工具）直接显示动态图形和网页内容的开源框架。开发者 Rezo 在 Hacker News 介绍，它目前有两条渲染管线：一条用 Ladybird（独立浏览器引擎）在独立进程中渲染网页、WebGL/WebGPU、图片和视频；另一条用 wgpu（GPU 图形接口）做图形与文字混排，甚至把图形画在终端文字下方。按他的说法，这两条管线已经实现，但现有页面和讨论没有交代安装方式、支持的终端或性能数据。

hackernews · Rezo · 12月30日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51123381)

**「背景」** TGK 借用的 Ladybird 是从零开发的独立浏览器引擎，由非营利组织支持，目前已有 Windows、macOS 和 Linux 的 Alpha 版本。

**「实际影响」** 对想把应用预览或图形控件放进终端工作流的开发者来说，wgpu 管线提供了文字与图形混排、图形画在文字下方的做法；但现有介绍和讨论没有给出终端兼容列表，实际能否在常用终端里稳定显示仍需先验证。

**「社区讨论」** 评论区有人质疑何必把图形塞回文本界面，认为普通 GUI 或通过 SSH（远程登录协议）端口转发已能解决；也有人认为现在 GUI 越来越像终端、终端越来越像 GUI，值得探索这种中间形态。还有评论提到另一个目标相近的项目 Pixel，并看好让编码代理自动生成 TGK 适配器来显示应用预览的用法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser, backed by a non-profit.</a></li>

</ul>
</details>

**标签**: `#terminal graphics`, `#rendering`, `#WebGPU`, `#open source`, `#developer tools`

---

<a id="item-tech-news-6"></a>
### [40C3 演讲：终端模拟器可被转义序列指纹识别](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

在 40C3 会议上，一场题为《Fingerprinting the Terminally Online: Lies, Damned Lies, and TERM=xterm-256color》的演讲展示了如何向终端模拟器发送数 KB 精心构造的转义序列（终端控制指令），再根据其自动回复识别终端软件。演讲还涉及读取字体信息和“客户端泄露”演示，说明这种识别并非纯理论问题。由于目前只有演讲介绍和社区讨论、没有公开讲稿或独立测试，具体可识别范围和成功率无法从现有材料核实。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器负责把命令行程序的输出显示成文字和颜色，操作系统中的 TERM 环境变量（告诉程序终端能力的设置）常被设为 xterm-256color。除了显示文字，终端还会按程序要求自动回复光标位置等查询，这些回复的内容和快慢就可能成为识别线索。

**「实际影响」** 经常用 SSH（远程登录协议）连接陌生主机的用户要意识到，对方可能仅凭终端对查询指令的自动回复，就能猜出你使用的终端软件；终端开发者若在意这类泄露，需要检查哪些自动回复会暴露软件差异。

**「社区讨论」** 参与者 jquast 称，自己多年研究显示 Unicode 字符宽度测量和光标位置报告（CPR）的回复延迟都能区分终端软件；另一位参与者 nuc1e0n 则认为，依赖这种自动探测并不可靠，还可能侵犯隐私。也有人提到字体检测能让 ASCII 艺术编辑器更准确地导出图片，以及希望公开演讲中的指纹识别代码。

**标签**: `#terminal-emulators`, `#fingerprinting`, `#security`, `#privacy`, `#escape-sequences`

---

## GitHub 热门项目

<a id="item-tech-blog-1"></a>
### [nv-uefi-unlocker：Rust 写的 NVIDIA 显卡 UEFI 解锁工具](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 6.0/10

github · physicsdolphin · 12月31日 03:47

**「背景」** 部分 NVIDIA 消费级显卡的功能在默认状态下被限制或关闭，而开启它们往往要改动显卡固件、在系统启动早期插手 UEFI 预驱动阶段，对普通用户来说门槛很高。

**「方案」** 作者 physicsdolphin 发布了一个用 Rust 编写的工具，目标就是在 UEFI 预驱动阶段解锁 NVIDIA 显卡功能，据称可用于 Windows、Linux、Hackintosh 以及其他支持 EFI 启动的系统。仓库简介给出的流程是：先用 SEC2 scrubber 处理（原文未解释其具体作用），再经过 FWSEC/WPR2，然后加载签名过的 Booter，最后交给一个通用型、可执行任意 PLM 攻击的 falcgen-payload。可解锁的项目包括 SS、Resizable BAR（可调整大小的内存映射窗口，用于改善 CPU 访问显存）以及 GPC/TPC 等，其中 SS 的具体含义原文并未展开。作者称该工具已在大多数 RTX 20、30、40 系列和 GTX 16 系列显卡上验证过。该仓库登上 GitHub 每日趋势榜，当时约有 6,167 颗星、单日新增 1,170 颗。不过目前仅有一行简介，没有 README、实现细节、测试方法和风险说明，也没有社区讨论可供参考，因此其实际效果与安全性无法从现有信息中判断。

**「启示」** 作者的设想是把显卡功能解锁统一放到 UEFI 预驱动阶段，但就目前公开的信息而言，这仍是一个面向熟悉 UEFI 与固件改动的进阶用户的小众工具，在补齐文档、测试依据和风险说明之前，普通用户不宜轻易尝试。

**标签**: `#UEFI`, `#NVIDIA GPU`, `#firmware modding`, `#Rust`, `#resizable BAR`

---

## 天文与航天

<a id="item-science-news-1"></a>
### [2026 年太空望远镜盘点：哈勃 20 万圈、罗曼首图](https://www.space.com/astronomy/from-hubble-to-roman-to-webb-2026-was-the-year-of-the-space-telescope) ⭐️ 6.0/10

太空新闻网站 Space.com 在 12 月 30 日发布的年度盘点中，把 2026 年概括为太空望远镜的里程碑之年：哈勃空间望远镜在升空 36 年后、于秋季完成第 20 万圈绕地飞行；罗曼空间望远镜（新一代宽视场巡天望远镜）8 月发射、12 月 7 日公布首批图像；欧几里得望远镜 11 月发布首个大型数据集；盖亚任务则公开了 28 亿颗恒星的数据。盘点还提到，詹姆斯·韦布空间望远镜在圣诞节迎来升空五周年；尼尔·盖伦斯·斯威夫特天文台（专门快速追踪伽马射线暴）的抬轨尝试因推进系统和姿态控制装置出问题而失败，该天文台于 11 月初再入大气层。这些事件的看点主要是新观测能力、数据规模和任务寿命，而不是某一项单独的科学结论。

rss · Space.com · 12月30日 11:00

**「背景」** 空间望远镜各有分工：哈勃以高分辨率见长，罗曼则靠大视场（一次拍下更大片天空）做巡天，两者可以互补；韦布主要观测红外波段，能看得更远、更早。欧几里得用海量星系数据构建三维宇宙地图，帮助研究暗能量（推动宇宙加速膨胀的未知成分）；盖亚在 2025 年结束观测后继续处理数据，精确测量银河系恒星的位置和运动。斯威夫特的设计目标是快速转向伽马射线暴（宇宙中最剧烈的短时高能爆发）等短暂事件，在轨二十多年后轨道衰减加快，才有了这次少见的在轨抬轨尝试。

**标签**: `#astronomy`, `#space telescopes`, `#Hubble Space Telescope`, `#Nancy Grace Roman Space Telescope`, `#Euclid Space Telescope`

---
{% endraw %}
