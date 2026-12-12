---
name: "contextbolt-seo-data-mcp"
description: "专为【ContextBolt 式 SEO 数据 MCP 服务】定制的生产级商业操盘 Agent 技能包。内置 100% 契合该商业原型的核心源码脚手架、工业级 Prompt、变现物料与 72 小时 MVP 落地节拍器。"
version: "2.0.0"
category: "AI应用与服务"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: ContextBolt 式 SEO 数据 MCP 服务

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 把实时 SEO 数据以 MCP 形式接进 AI 助手，按月卖额度；复制者稳态目标月入 $500~$1,800（单一垂直数据口径）。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的数据接口零售化全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供 MCP 工具注册表、额度账本与跨会话记忆代码；
- 🔍 [模式 B：选品与痛点诊断]：剖析目标站长查数据的真实成本与频次；
- 🛡️ [模式 C：合规与安全防线]：上游数据条款、估算口径标注与额度防薅；
- 📈 [模式 D：商业转化与冷启动]：提供对比页、免费查询工具与社群案例物料。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
一手信源：对标 ContextBolt 经 TrustMRR/Lemon Squeezy 核实读数（2026-11-27：MRR $970、63 个订阅、近 30 天 $870、累计 $4,270）；官网定价 7 天试用含 100 额度、$35/月含 1,000 额度、额度包 $9 起，底层接 DataForSEO 类上游数据。收入为流水非利润，数据成本未公开。

| 漏斗环节 | 务实假设 | 说明 |
| --- | --- | --- |
| 对比页与免费工具月访问 | 2,000~8,000 | 承接套件替代搜索 |
| 试用转化率 | 4%~8% | 100 额度跑通真实查询 |
| 试用转付费 | 20%~35% | 试用期内查出可用词是关键 |
| 客单价 | $35/月 | 含 1,000 额度，超量加购 |
| 上游数据成本 | 收入的 15%~35% | 随查询结构浮动 |
| 月流失率 | 6%~10% | 早期产品流失偏高 |
| 毛利率 | 55%~75% | 扣数据与支付成本后 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
核心闭环：工具注册表（名称/额度价/处理函数）+ 额度账本（失败不扣）+ 结果缓存 + 跨会话变化记忆。纯标准库实现，可直接运行；上线时把处理函数换成上游数据接口调用，外层套 MCP 协议即可。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""SEO 数据 MCP 核心: 工具注册表 + 额度账本 + 缓存 + 跨会话变化记忆。"""
import time

class CreditLedger:
    def __init__(self, balance):
        self.balance = balance
        self.entries = []

    def charge(self, tool, cost):
        if self.balance < cost:
            raise ValueError("insufficient credits")
        self.balance -= cost
        self.entries.append((tool, -cost, self.balance))

    def refund(self, tool, cost):
        self.balance += cost
        self.entries.append((tool, cost, self.balance))

class DataMCP:
    def __init__(self, ledger):
        self.ledger = ledger
        self.tools = {}
        self.cache = {}
        self.memory = {}

    def register(self, name, credit_cost, handler):
        self.tools[name] = (credit_cost, handler)

    def call(self, name, **kwargs):
        if name not in self.tools:
            raise ValueError("unknown tool: " + name)
        cost, handler = self.tools[name]
        cache_key = (name, tuple(sorted(kwargs.items())))
        if cache_key in self.cache:
            return {"result": self.cache[cache_key], "credits_charged": 0, "cached": True}
        self.ledger.charge(name, cost)
        try:
            result = handler(**kwargs)
        except Exception:
            self.ledger.refund(name, cost)
            raise
        self.cache[cache_key] = result
        return {"result": result, "credits_charged": cost, "cached": False}

    def remember(self, keyword, difficulty, volume):
        prev = self.memory.get(keyword)
        self.memory[keyword] = {"difficulty": difficulty, "volume": volume, "ts": time.time()}
        if prev is None:
            return "first lookup for " + keyword
        return "%s difficulty %s -> %s, volume %s -> %s" % (
            keyword, prev["difficulty"], difficulty, prev["volume"], volume)

if __name__ == "__main__":
    ledger = CreditLedger(100)
    mcp = DataMCP(ledger)
    fake_db = {"email marketing tools": {"difficulty": 49, "volume": 4400}}
    mcp.register("keyword_lookup", 1, lambda keyword: fake_db[keyword])
    mcp.register("backlink_overview", 3, lambda domain: {"domain": domain, "referring_domains": 128})
    first = mcp.call("keyword_lookup", keyword="email marketing tools")
    second = mcp.call("keyword_lookup", keyword="email marketing tools")
    print(first, second)
    assert first["credits_charged"] == 1 and second["cached"] and ledger.balance == 99
    try:
        mcp.call("keyword_lookup", keyword="missing keyword")
    except KeyError:
        pass
    assert ledger.balance == 99
    print(mcp.remember("email marketing tools", 47, 3900))
    print(mcp.remember("email marketing tools", 49, 4400))
    print("data mcp core ok")
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
### 对比页与案例帖文案 Prompt
```text
你是独立开发者工具的增长顾问。目标数据领域：{领域，如本地商家关键词}。请输出：1) 与大套件对比页的骨架：只比单次查询成本、接入方式与记忆功能，价格引用须标注核实日期；2) 一个免费单点查询工具的页面结构；3) 社群案例帖 150 字，讲述一次真实查询如何改变选题决定。禁止编造用户数、收入与排名效果。
```

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
合规：上游数据接口条款先读透，转售与缓存范围以合同为准；所有数据标注估算口径。防踩坑：额度定价预留上游涨价空间，失败查询不扣额度写进页面；大套件自家 MCP 上线后靠垂直领域与记忆功能差异化，不拼全量。冷启：对比页加免费查询工具承接搜索，独立开发社群发真实查询案例，前 40 个付费用户逐个访谈查询习惯。72 小时节拍：第 1 天定领域与上游接口，第 2 天跑通 MCP 与额度账本，第 3 天上线试用并发出对比页。
