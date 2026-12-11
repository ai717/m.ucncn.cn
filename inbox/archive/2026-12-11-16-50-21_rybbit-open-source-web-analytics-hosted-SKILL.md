---
name: "rybbit-open-source-web-analytics-hosted"
description: "专为【Rybbit 式开源网站分析托管版】定制的生产级商业操盘 Agent 技能包。内置轻量采集脚本、事件聚合与漏斗分析源码脚手架、按 PV 分级定价物料与冷启 SOP。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: Rybbit 式开源网站分析托管版

> **资产级别**: MoneyLab Institutional Grade (Tier C, 65 分)
> **商业定位**: 开源网站分析工具，代码免费可自托管，付费托管按 PV 分级收费；卖点是“开源 + 托管省维护”，切中小站长不想自己搭 Umami、维护服务器的缝。复制者稳态目标月入 $800~$2,500。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的网站分析与开发者工具全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供轻量采集脚本、事件聚合与漏斗分析源码；
- 🔍 [模式 B：选品与痛点诊断]：剖析中小站长自托管 Umami 的维护痛点与付费意愿；
- 🛡️ [模式 C：合规与安全防线]：访客隐私、数据保留期限、不采集个人身份信息；
- 📈 [模式 D：商业转化与冷启动]：提供对比页文案与 10 个种子站点招募话术。
先问清三件事再动手：服务哪类站长、做哪几块看板（流量、漏斗、回放）、现在有没有真实站点可接入。答不清就不扩功能。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
- 对标 Rybbit：TrustMRR 支付验证 2026-12-10 月营收 $10,134、350 个付费订阅、累计 $119,650（营收非利润，利润率未披露；客单价约 $29/月）。
- 创始人 Bill Yang 自述 110 天建成；2026 年 2 月里程碑约 $5,000 MRR。
- 对标定价（2026-12 核实）：代码免费自托管；付费托管按 PV 分级，年付折合 $13 或 $26/月（10 万 PV 档）。
- 竞品 Umami（开源）、Plausible、Fathom 均为同类网站分析；库内尚无网站分析项目，无撞车。差异化：Rybbit 的卖点是“开源代码免费 + 付费托管省维护”，复制者切中小站长“不想自己搭 Umami、维护服务器”这个缝。
- 获客依赖 Reddit / Hacker News / Product Hunt 的社区曝光，流量不稳定；免费自托管会分流一部分付费用户。

| 漏斗项 | 务实假设（复制者） |
|---|---|
| 免费接入站点 | 200 个 |
| 免费转付费 | 5%~10% |
| 付费用户 | 10~20 个起步，稳态 30~90 个 |
| 客单价 | $13~$26/月（年付折算） |
| 稳态月收入 | $800~$2,500 |
| 主要成本 | 服务器、数据库、带宽、支付手续费约 5%~8% |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
下面是零依赖 Python 标准库实现：解析一段内嵌示例访问日志，输出 Rybbit 风格的分析摘要——PV、独立访客、热门页面、来源、漏斗转化。生产环境把日志换成真实采集事件流、聚合换成 ClickHouse，分析口径不变。

```python
import re
from collections import Counter

# 内嵌示例访问日志（Combined Log Format），可直接运行验证分析口径。
LOG = """203.0.113.10 - - [10/Dec/2026:09:12:03 +0000] "GET / HTTP/1.1" 200 5123 "https://news.ycombinator.com/" "Mozilla/5.0"
203.0.113.10 - - [10/Dec/2026:09:12:20 +0000] "GET /features HTTP/1.1" 200 4102 "https://example.com/" "Mozilla/5.0"
203.0.113.10 - - [10/Dec/2026:09:13:01 +0000] "GET /pricing HTTP/1.1" 200 3901 "https://example.com/features" "Mozilla/5.0"
203.0.113.10 - - [10/Dec/2026:09:14:44 +0000] "GET /signup HTTP/1.1" 200 2877 "https://example.com/pricing" "Mozilla/5.0"
198.51.100.23 - - [10/Dec/2026:09:15:10 +0000] "GET / HTTP/1.1" 200 5123 "https://www.reddit.com/" "Mozilla/5.0"
198.51.100.23 - - [10/Dec/2026:09:16:02 +0000] "GET /features HTTP/1.1" 200 4102 "https://example.com/" "Mozilla/5.0"
198.51.100.23 - - [10/Dec/2026:09:17:30 +0000] "GET /pricing HTTP/1.1" 200 3901 "https://example.com/features" "Mozilla/5.0"
192.0.2.55 - - [10/Dec/2026:09:18:11 +0000] "GET / HTTP/1.1" 200 5123 "https://www.google.com/" "Mozilla/5.0"
192.0.2.55 - - [10/Dec/2026:09:19:05 +0000] "GET /pricing HTTP/1.1" 200 3901 "https://example.com/" "Mozilla/5.0"
192.0.2.55 - - [10/Dec/2026:09:20:40 +0000] "GET /signup HTTP/1.1" 200 2877 "https://example.com/pricing" "Mozilla/5.0"
192.0.2.55 - - [10/Dec/2026:09:21:15 +0000] "GET /checkout HTTP/1.1" 200 2100 "https://example.com/signup" "Mozilla/5.0"
203.0.113.77 - - [10/Dec/2026:09:22:00 +0000] "GET /blog/launch HTTP/1.1" 200 6100 "https://news.ycombinator.com/" "Mozilla/5.0"
203.0.113.77 - - [10/Dec/2026:09:23:12 +0000] "GET / HTTP/1.1" 200 5123 "https://example.com/blog/launch" "Mozilla/5.0"
198.51.100.90 - - [10/Dec/2026:09:24:30 +0000] "GET / HTTP/1.1" 200 5123 "-" "Mozilla/5.0"
198.51.100.90 - - [10/Dec/2026:09:25:01 +0000] "GET /features HTTP/1.1" 200 4102 "https://example.com/" "Mozilla/5.0"
"""

LINE_RE = re.compile(
    r'^(?P<ip>\S+) \S+ \S+ \[[^\]]+\] "(?P<method>\S+) (?P<path>\S+) [^"]*" '
    r'(?P<status>\d{3}) \d+ "(?P<referrer>[^"]*)" "[^"]*"$'
)

FUNNEL = ["/", "/features", "/pricing", "/signup", "/checkout"]


def parse_log(text):
    """Parse log lines into a list of visit dicts. Skips malformed lines."""
    visits = []
    for line in text.strip().splitlines():
        m = LINE_RE.match(line.strip())
        if not m:
            continue
        visits.append({
            "ip": m.group("ip"),
            "path": m.group("path"),
            "status": int(m.group("status")),
            "referrer": m.group("referrer"),
        })
    return visits


def summarize(visits):
    """Rybbit-style analytics summary from parsed visits."""
    ok = [v for v in visits if v["status"] == 200]
    pv = len(ok)
    uniques = len({v["ip"] for v in ok})
    top_pages = Counter(v["path"] for v in ok).most_common(5)
    top_referrers = Counter(
        v["referrer"] if v["referrer"] not in ("", "-") else "(direct)"
        for v in ok
    ).most_common(5)
    # Funnel: distinct visitors reaching each step, conversion vs step 1.
    funnel = []
    for step in FUNNEL:
        reached = {v["ip"] for v in ok if v["path"] == step}
        funnel.append((step, len(reached)))
    base = funnel[0][1] if funnel and funnel[0][1] else 1
    funnel_rows = [
        (step, n, round(n / base * 100, 1)) for step, n in funnel
    ]
    return {
        "pv": pv,
        "unique_visitors": uniques,
        "top_pages": top_pages,
        "top_referrers": top_referrers,
        "funnel": funnel_rows,
    }


def main():
    visits = parse_log(LOG)
    s = summarize(visits)
    print("=== Rybbit-style analytics summary ===")
    print(f"PV: {s['pv']}")
    print(f"Unique visitors: {s['unique_visitors']}")
    print("Top pages:")
    for path, n in s["top_pages"]:
        print(f"  {path}: {n}")
    print("Top referrers:")
    for ref, n in s["top_referrers"]:
        print(f"  {ref}: {n}")
    print("Funnel (visitors reaching step, conversion vs landing):")
    for step, n, pct in s["funnel"]:
        print(f"  {step}: {n} ({pct}%)")


if __name__ == "__main__":
    main()
```

运行方式：`python3 rybbit_analytics.py`，输出 PV、独立访客、热门页面、来源与漏斗转化。生产环境把 `LOG` 换成真实采集事件流、聚合换成 ClickHouse，分析口径不变。

采集脚本（用户粘贴到站点即可，事件上报到自有域名）：
```html
<script src="https://analytics.your-domain.example/script.js"
        data-site-id="demo-site-1" defer></script>
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
对比页文案骨架（数字必须逐项可核验、标注核实日期）：
「网站分析三选一：Rybbit 开源免费自托管，托管版年付 $13 或 $26/月（10 万 PV 档，核实于 2026-12-10）；Umami 开源免费但要自己维护服务器；Plausible、Fathom 轻量但闭源按量收费。想省维护、数据自己说了算，选托管版。」

种子站点招募话术：
「我做了一个开源网站分析工具，正在找 10 个真实站点免费接入托管版 3 个月。换你两件事：告诉我现在看数据最痛的是什么，漏斗或回放出问题时第一时间告诉我。接入只要贴一段脚本，不满意随时换回，数据随时可导出删除。」

Product Hunt / Hacker News 发布骨架：
「110 天，我做了个开源网站分析工具：代码免费自托管，托管版 $13/月起。功能：流量与行为分析、漏斗、目标、用户路径、会话回放。对比 Umami/Plausible/Fathom 的表格在评论区，欢迎拍砖。」

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
- 访客隐私是生死线：默认不采集个人身份信息，IP 只做聚合统计不存原始值；数据保留期限写清（如免费 30 天、付费 1 年）、支持一键导出与删除；隐私条款写清数据用途，不得拿访客数据做营销或转售。
- 免费自托管会分流付费用户：托管版必须让省心价值大于自托管成本——写清托管包含服务器、备份、升级与支持，超量先提醒再限流，绝不静默丢数据。
- 获客依赖 Reddit、Hacker News、Product Hunt 的社区曝光：一次上榜不是基本盘，持续发建成故事、对比页与文档 SEO；60 天拿不到 20 个付费用户就复盘定价与获客渠道，不靠降价续命。
- 冷启顺序：先开源代码与接入文档，再对比页 SEO，最后社区发布与 10 个真实站点招募；每批站点记录留存与付费转化。
- 收入口径诚实：对外只报自己核实过的数字，对标方 $10,134/月是流水非利润，宣传时不得暗示复制者可达同等水平。
