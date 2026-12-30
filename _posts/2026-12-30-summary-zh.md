---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: "zh"
---

{% raw %}
> 从 42 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [26 年旧 glibc 漏洞可无密码取得 root](#item-tech-news-1) ⭐️ 8.0/10

**天文与航天**
1. [NASA 每日天文一图：中国南方的双子座流星雨](#item-science-news-1) ⭐️ 6.0/10
2. [2026 年太空望远镜盘点：罗曼首图、哈勃 20 万圈](#item-science-news-2) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [26 年旧 glibc 漏洞可无密码取得 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

安全研究者披露，glibc 中存在一个约 26 年历史的本地提权漏洞，本机普通用户无需密码就可能取得 root 权限。问题集中在语言环境变量的处理：glibc 的危险变量黑名单漏掉了 OUTPUT\_CHARSET（指定翻译消息字符集的环境变量），而 UTF-7 编码和字符串长度计算又能被利用。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是大多数 Linux 发行版的基础 C 运行库，许多需要临时最高权限的程序（称为 setuid 程序）会依赖它读取语言环境等设置。Wakefield 的页面称该漏洞编号为 CVE-2026-136270，已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现并协助 glibc 修复；The Hacker News 报道 Ubuntu 和 Debian 已提供补丁。

**「实际影响」** 对装有语言翻译包的 Linux 机器，任何本地用户都可能借助 setuid 程序触发该漏洞并取得 root；BleepingComputer 称受影响范围包括 glibc 2.32 或更新版本，以及回移了 2020 年解析器改动的版本，因此这些系统应尽快安装发行版补丁。

**「社区讨论」** BoppreH 认为根因不是单个变量漏网，而是多层字符串处理叠加的结果：危险变量黑名单、可编程的字符集替换规则、对未知选项的忽略，以及 NUL 在 UTF-7 中变成 +AA 后改变长度判断。tux1968 则报告文章没有附 exploit.py，因此无法自行验证该漏洞是否在别处也能复现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://www.bleepingcomputer.com/news/linux/26-year-old-linux-glibc-flaw-gives-hackers-root-on-most-distros/">26-year-old Linux glibc flaw gives hackers root on most distros</a></li>
<li><a href="https://github.com/ul0gic/glibc-cve-2026-136270">GitHub - ul0gic/ glibc - cve -2026-136270: Read-only check for the glibc ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#Linux security`, `#privilege escalation`, `#vulnerability research`, `#open source`

---

## 天文与航天

<a id="item-science-news-1"></a>
### [NASA 每日天文一图：中国南方的双子座流星雨](https://science.nasa.gov/image-article/apod-2026-december-30-geminids-above-the-road-to-a-new-year/) ⭐️ 6.0/10

2026 年 12 月 30 日，美国国家航空航天局（NASA）的“每日天文一图”栏目发布了一张由摄影师林利凯（Likai Lin）拍摄的合成照片，记录了 2026 年 12 月 15 日中国南方上空约 40 分钟内出现的双子座流星雨，画面地平线附近还可见船底座星云和银河。栏目解释说，地球在绕太阳运行时会穿过彗星和小行星留下的尘埃与碎块；双子座流星雨的母体是小行星 3200 法厄同（3200 Phaethon），这些微小颗粒以每秒数十公里的速度闯入地球大气层，加热空气并短暂发光。这是面向公众的天文图片与科普介绍，并非一项新的研究结果。

rss · NASA 官方新闻 · 12月30日 05:05

**「为什么值得一看」** 流星雨通常发生在地球穿过天体遗留的碎屑带时，颗粒在大气中烧蚀发光，形成我们看到的流星；双子座流星雨的特别之处在于，其母体是一颗小行星，而不是常见的彗星。由于照片是约 40 分钟的合成图，多颗流星与地面道路、地平线上的星云和银河被放进同一幅画面，便于直观看出流星雨在天空中的分布。栏目还提示，新年的象限仪座流星雨将在 1 月 3 日前后达到极大，月光干扰较小，适合继续观测。

**标签**: `#天文观测`, `#流星雨`, `#双子座流星雨`, `#3200 Phaethon`, `#天文摄影`

---

<a id="item-science-news-2"></a>
### [2026 年太空望远镜盘点：罗曼首图、哈勃 20 万圈](https://www.space.com/astronomy/from-hubble-to-roman-to-webb-2026-was-the-year-of-the-space-telescope) ⭐️ 6.0/10

据太空网（Space.com）2026 年底的年度盘点，2026 年太空望远镜领域的几个关键节点包括哈勃空间望远镜累计绕地球 20 万圈、詹姆斯·韦布空间望远镜在轨五周年、罗曼空间望远镜发射并发布首批图像、欧几里得空间望远镜发布首批重要数据，以及盖亚发布大规模恒星数据。哈勃自 1990 年发射以来已飞行超过 80 亿公里，完成约 170 万次观测；罗曼 8 月发射，12 月 7 日公布的首批图像中一幅包含约 250 万颗恒星和 13 亿像素。欧几里得 11 月发布的 DR1-Foundation 涵盖 13 个月观测和约 9 亿多个星系，盖亚的数据则覆盖 28 亿颗恒星。雨燕天文台因一次轨道提升尝试失败，于 11 月初再入大气层；这些内容主要是任务进展和数据发布，属于面向大众的年度回顾，而非一项经同行评议的新科学发现。

rss · Space.com · 12月30日 11:00

**「为什么值得关注」** 太空望远镜运行在地球大气层之上，能避开大气抖动和遮挡，在红外等波段获得地面设备难以达到的清晰度或观测范围。哈勃、韦布和罗曼各有分工：哈勃长期稳定观测，韦布擅长红外，罗曼主打大视场巡天（一次拍下大片天空）；欧几里得则用来研究暗能量（推动宇宙加速膨胀的成分）和暗物质（看不见、靠引力显现的物质），盖亚为银河系恒星绘制高精度地图。这些节点之所以受关注，是因为它们决定了未来多年天文学家能拿到多大规模、什么精度的观测数据。

**标签**: `#天文观测`, `#空间望远镜`, `#哈勃空间望远镜`, `#罗曼空间望远镜`, `#欧几里得空间望远镜`

---
{% endraw %}
