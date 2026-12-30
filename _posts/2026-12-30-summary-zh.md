---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: "zh"
---

{% raw %}
> 从 36 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [glibc 26 年旧漏洞可让本地用户免密提权 root](#item-tech-news-1) ⭐️ 9.0/10
2. [nv-uefi-unlocker：Rust 编写的 UEFI 显卡解锁工具](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP：Linux 默认配置远程内核内存破坏漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [审计发现 Troomi 儿童手机服务存在严重安全缺陷](#item-tech-news-4) ⭐️ 8.0/10
5. [《超级马里奥兄弟》1-2 关代码执行跑进 1 分钟](#item-tech-news-5) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年旧漏洞可让本地用户免密提权 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

一篇研究文章披露，glibc 中一个存在约 26 年的本地提权漏洞可让本地用户绕过密码验证获得 root 权限。其根因包括特权环境变量黑名单遗漏 OUTPUT\_CHARSET、gconv 字符集名称可承载可编程替换规则，以及 NUL 经 UTF-7 编码后造成的长度计算不一致。文章侧重根因分析，评论者指出其未提供 exploit.py，因此公开材料尚不足以验证利用代码是否可用。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是大多数 Linux 发行版依赖的基础 C 库，其 setuid 程序通常依靠清理环境变量和字符集设置来隔离低权限用户。Wakefield 的分析将该漏洞编号为 CVE-2026-136270，并称其潜伏了 26 年；报道提到，测试者在 Debian 12 上设置 LANGUAGE=de 和 OUTPUT\_CHARSET=UTF-7，再用无效参数调用 su，触发了问题路径。

**「影响」** 据公开报道，glibc 2.2 至 2.44 受影响，默认安装的主要 Linux 发行版都可能被本地未授权攻击者用于获取 root，因此环境变量过滤不能被视为 setuid 程序的可靠隔离边界。对仍停留在受影响版本的系统，管理员需要确认发行版修复状态；在补丁可用前，限制本地 shell 访问和非必要 setuid 程序可缩小暴露面。

**「社区讨论」** 评论者 BoppreH 将问题归因于多层不必要的字符串操作，包括黑名单遗漏 OUTPUT\_CHARSET、字符集名称接受可编程替换规则、未知选项被忽略，以及 NUL 分隔列表和 UTF-7 长度计算不一致。tux1968 则指出文章未提供 exploit.py，因而无法自行复现验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26 - Year - Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/linux/26-year-old-linux-glibc-flaw-gives-hackers-root-on-most-distros/">26-year-old Linux glibc flaw gives hackers root on most distros</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261210/cve-2026-136270-glibc-privilege-escalation-via-unsanitized-output-charset-variable">CVE -2026-136270: glibc Privilege Escalation via Unsanitized...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security`, `#linux`, `#privilege-escalation`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [nv-uefi-unlocker：Rust 编写的 UEFI 显卡解锁工具](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

physicsdolphin/nv-uefi-unlocker 登上 GitHub 每日趋势榜，页面显示其总星数为 5,337，当日新增 1,217。这个用 Rust 编写的 UEFI 预驱动工具面向 NVIDIA 显卡，声称可在大多数 RTX 20/30/40 和 GTX 16 系列设备上解锁 SS、ReBAR、TPC 等功能，并适用于 Windows、Linux、Hackintosh 及其他 EFI 可启动系统。其流程依次经过 SEC2 scrubber、FWSEC/WPR2、签名的 Booter，最后由通用 falcgen-payload 执行任意 PLM 攻击；项目材料未给出具体性能提升数值。

github · physicsdolphin · 12月30日 15:18

**「背景」** 这类工具的关键前提是在操作系统加载显卡驱动之前，于 UEFI 阶段完成固件层面的配置或改写，从而不依赖特定系统的驱动接口。第三方项目介绍页面称，该解锁效果是易失的，必须在每次冷启动时重新执行。

**「影响」** 对使用者而言，解锁通过 U 盘启动完成，随后可继续进入 Windows、Linux 或其他系统；实际使用因此需要准备可启动的 U 盘，并在进入目标系统前先运行解锁流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gitnova.dev/en/r/physicsdolphin/nv-uefi-unlocker">physicsdolphin/nv-uefi-unlocker: UEFI pre-driver unlocker for ...</a></li>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/README.en.md">nv- uefi -unlocker/README.en.md at main...</a></li>

</ul>
</details>

**标签**: `#UEFI firmware`, `#NVIDIA GPU`, `#hardware unlocking`, `#Rust`, `#Linux/Hackintosh`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP：Linux 默认配置远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

ConfusedTCP 漏洞被公开披露，影响采用默认配置的 Linux 系统；报告称问题位于 TCP/IP 栈处理 IPv4 与 IPv6 套接字的路径上，可被远程利用造成内核内存破坏。受影响对象是同时处理 IPv4/IPv6 连接的服务器，相关讨论也围绕单套接字双栈处理展开。现有材料未说明修复状态或受影响内核版本，部署影响仍需核对后续公告。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该问题编号为 CVE-2026-157840，属于 Linux TCP/IP 栈中的类型混淆漏洞，受影响的是同时支持 IPv4 和 IPv6 的服务器。根据公开分析，远程触发有三条路径，分别对应任意配置、默认配置和一种特殊情况，且漏洞自 Linux v3.6（2012-09-30）起成为可能。分析还称其无需竞争条件，因此在默认配置下即可由远程攻击者触发。

**「影响」** 对同时启用 IPv4/IPv6 且开放 TCP 端口的服务器（常为默认托管配置），远程未认证攻击者可触发越界读取，并把读到的值当作内核指针进行递增，从而造成内核内存破坏。管理员需要据此核查双栈监听面，而不能只按单一协议栈评估暴露度。

**「社区讨论」** 社区讨论集中在缓解方式和架构选择：有评论者提出，既然漏洞涉及在同一套接字上处理 IPv4 与 IPv6，/proc/sys/net/ipv6/bindv6only 是否能规避，并提到 OpenBSD 已移除在 IPv6 套接字上使用 IPv4 的能力。另有评论者提醒邮件列表归档中的 iptables 规则命令被破坏并给出修正版本，同时指出讨论中提到的 7.4 不受影响，反驳“普遍受影响”的说法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>
<li><a href="https://agus.red/ConfusedTCP">ConfusedTCP (CVE-2026-157840)</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#security vulnerability`, `#TCP/IP`, `#memory corruption`, `#IPv6`

---

<a id="item-tech-news-4"></a>
### [审计发现 Troomi 儿童手机服务存在严重安全缺陷](https://pentester.ca/blog/troomi) ⭐️ 8.0/10

一位安全研究人员对 Troomi 的儿童手机服务进行审计，发现该服务在实际部署中存在严重安全缺陷，与其“军事级安全”的宣传不符。该服务面向儿童手机用户，但现有材料没有披露具体漏洞类型、受影响版本、修复状态或厂商回应。因此，目前只能确认审计对相关宣传提出了实质性质疑，尚无法判断漏洞的影响范围或是否已被修复。

hackernews · usdogu · 12月29日 19:11 · [社区讨论](https://news.ycombinator.com/item?id=51108351)

**「背景」** Troomi 以“军事级安全”作为其儿童手机服务的宣传重点。安全审计通常用于检验这类营销承诺是否对应真实的认证、授权和数据保护措施，而不是仅凭厂商表述作判断。

**「影响」** 在漏洞细节与修复进度未公开的情况下，家长和其他用户不应把“军事级安全”视为经过验证的安全保证；选用该服务前，应向厂商确认相关缺陷是否已经修复。

**「社区讨论」** 评论中，tptacek 批评 OWASP 用 BOLA、BOPLA、BFLA 等新名称替代“IDOR”，认为这种分类反而掩盖了授权失败的本质。krisbolton 则对“安全优先”的产品宣传持怀疑态度，称安全需要高昂成本与专业能力，并建议使用主流厂商服务、自行调整隐私设置并配合 VPN 等措施。

**标签**: `#security research`, `#authentication`, `#consumer devices`, `#privacy`, `#vulnerability disclosure`

---

<a id="item-tech-news-5"></a>
### [《超级马里奥兄弟》1-2 关代码执行跑进 1 分钟](https://0fps.net/2026/12/30/finding-code-execution-in-world-1-2-of-super-mario-bros/) ⭐️ 8.0/10

0fps 的技术文章详细拆解了如何在《超级马里奥兄弟》1-2 关中找到代码执行（code execution），并借此把通关时间压到 1 分钟以内。文章不是停留在操作优化，而是解释了游戏状态、动作队列和状态破坏如何与这一结果相关。评论中引用的文章数据给出的成绩是 3,416 帧，即 56.8 秒。

hackernews · 33a · 12月30日 05:06 · [社区讨论](https://news.ycombinator.com/item?id=51114644)

**「背景」** 速通中的 TAS（工具辅助速通）通过脚本或模拟器逐帧控制游戏，常被用作操作上限的参考；代码执行路线则试图让游戏进入非预期状态，从而执行原本不属于正常流程的逻辑。据 Wikipedia，Niftski 是《超级马里奥兄弟》多项纪录的保持者，包括不使用跳关的纪录，并曾成为首位在该项目跑进 4 分 55 秒的选手。

**「影响」** 对想复现这一成绩的速通者而言，关键工作会落在构造 1-2 关的特定状态并管理动作队列，而不仅是优化常规跳跃；对成绩验证而言，是否触发代码执行也成为需要核对的环节。

**「社区讨论」** 评论者 OscarCunningham 表示，Niftski 等人原本已在接近追平此前的 TAS 成绩，因此看到有人先将纪录推进到 1 分钟以内，既悲哀又好笑。gortok 则称赞文章具体解释了状态破坏为何发生、游戏如何用动作队列处理玩家输入，并认为这种机制令人着迷。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Niftski">Niftski - Wikipedia</a></li>

</ul>
</details>

**标签**: `#game hacking`, `#code execution`, `#speedrunning`, `#software internals`, `#technical deep-dive`

---
{% endraw %}
