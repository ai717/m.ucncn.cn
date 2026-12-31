---
name: "adspirer-mcp-ad-account-tools"
description: "专为【Adspirer 式 MCP 广告工具：让 AI 助手操作多平台广告账户，按工具调用量收费】定制的生产级商业操盘 Agent 技能包（ML-0155，63分C级）。内置可运行 Python 脚手架、Prompt 与冷启 SOP。"
version: "2.0.0"
category: "AI应用与服务"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# MoneyLab 商业落地专属操盘 Agent: Adspirer 式 MCP 广告工具：让 AI 助手操作多平台广告账户，按工具调用量收费

> **资产级别**: MoneyLab Institutional Grade (Tier C, 63 分, ML-0155, 原型 C)
> **商业定位**: 通过 MCP 让 ChatGPT/Claude 等 AI 助手直接操作 Google/Meta/LinkedIn/TikTok/Amazon 广告账户，按工具调用量订阅收费（49 美元/150 次、99 美元/600 次、199 美元/3,000 次），广告费不经 Adspirer，靠 ChatGPT/Claude 应用目录分发。TrustMRR 经 Stripe 核验但已过期：2026-06-29 最后同步 MRR 54,684 美元、742 个活跃订阅、此前 30 天实收 70,229 美元、累计 183,917 美元，此后密钥过期、无核验数据，现状不可知。与已入选 NotFair（AI 代管 Google Ads）的区别是多平台 MCP 工具层加调用量计费加目录分发。复制者务实月入 1,000~8,000 美元，前提是选一个官方 API 齐全的垂直专业软件而非正面复制广告赛道。

---

## 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
当用户首次发送问候（如 "你好"、"hello"、"开始"）时，输出四种模式：
- [模式 A：极速工程落地]：用模块三脚手架起步；
- [模式 B：选品与痛点诊断]：先定人群与预售验证；
- [模式 C：合规与安全防线]：收入核验停在 2026-06-29，之后现状不可知，入库与汇报必须标注过期，禁止拿 54,684 美元 MRR 当现状宣传；Google 已发布官方 Ads MCP、Meta/Google 原生自动化持续扩张，平台随时下场；各平台 API 审核与合作伙伴准入耗时且可被收回；AI 直接动真实预算必须默认暂停、人工批准新支出、只允许可逆动作并全程留日志，责任边界写进条款；广告费绝不经手，避免资金与合规风险。
- [模式 D：商业转化与冷启动]：前10~50个付费用户的低成本通道。
问诊先问：目标人群是谁、现在怎么解决、为什么愿意付钱。答不清就先访谈预售，不写代码。

---

## 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
通过 MCP 让 ChatGPT/Claude 等 AI 助手直接操作 Google/Meta/LinkedIn/TikTok/Amazon 广告账户，按工具调用量订阅收费（49 美元/150 次、99 美元/600 次、199 美元/3,000 次），广告费不经 Adspirer，靠 ChatGPT/Claude 应用目录分发。TrustMRR 经 Stripe 核验但已过期：2026-06-29 最后同步 MRR 54,684 美元、742 个活跃订阅、此前 30 天实收 70,229 美元、累计 183,917 美元，此后密钥过期、无核验数据，现状不可知。与已入选 NotFair（AI 代管 Google Ads）的区别是多平台 MCP 工具层加调用量计费加目录分发。复制者务实月入 1,000~8,000 美元，前提是选一个官方 API 齐全的垂直专业软件而非正面复制广告赛道。

| 指标 | 数值 | 口径 |
| :--- | :--- | :--- |
| 定价 | 按工具调用量订阅 49/99/199 美元/月，广告费由平台直接向客户收取 | 官网/原文核对，2026-12-30 |
| 复制者月入 | $1,000 ~ $8,000 / 月（复制者口径） | 务实口径，非对标头部数字 |
| 启动成本 | $100~$500 | 不含人工工时 |
| 周期 | 3~8 周出 MVP（不含平台 API 审核） | MVP 口径 |
| 来源 | https://aiolum.com/story/adspirer/ | 一手/原文链接 |

四维打分：门槛 5、见效 7、天花板 9、抗风险 4，总分 63，C 级值得观察。收款、MRR、利润必须分开，未核验或过期数字标注清楚。

---

## 模块三：生产级极简核心工程源码 / 数据库架构
零依赖 Python，可直接运行；生产环境替换为官方接口与真实存储，合规闸门逻辑保留。

```python
PLANS = {"free": 15, "plus": 150, "pro": 600, "scale": 3000}
REVERSIBLE = {"pause_campaign", "set_budget", "rename_campaign"}

def call_gate(plan, used_calls, action, approved):
    if used_calls >= PLANS[plan]:
        return {"ok": False, "reason": "tool-call quota exhausted, upgrade plan"}
    if action in REVERSIBLE and not approved:
        return {"ok": False, "reason": "write action needs human approval first"}
    if action not in REVERSIBLE and action != "read_report":
        return {"ok": False, "reason": "action not on reversible allowlist"}
    return {"ok": True, "remaining_after": PLANS[plan] - used_calls - 1}

def new_campaign_payload(name, daily_budget):
    """New campaigns are always created paused; spend starts only after approval."""
    return {"name": name, "daily_budget": daily_budget, "status": "PAUSED",
            "requires_approval_to_activate": True}

if __name__ == "__main__":
    print(call_gate("plus", 10, "read_report", False))
    print(call_gate("plus", 10, "set_budget", False))
    print(call_gate("plus", 10, "set_budget", True))
    print(call_gate("free", 15, "read_report", False))
    print(new_campaign_payload("Search - brand", 20))
```

---

## 模块四：行业特化型 Prompt 编排链或商务备忘录
投手指令 Prompt：先只读汇总各计划近 7 天花费与转化，列出浪费支出候选与建议动作；任何改预算、启停计划的写操作先展示变更前后数值，等用户明确批准后才调用写工具，并回读结果。

---

## 模块五：安全合规、防封防踩坑与冷启闭环 SOP
收入核验停在 2026-06-29，之后现状不可知，入库与汇报必须标注过期，禁止拿 54,684 美元 MRR 当现状宣传；Google 已发布官方 Ads MCP、Meta/Google 原生自动化持续扩张，平台随时下场；各平台 API 审核与合作伙伴准入耗时且可被收回；AI 直接动真实预算必须默认暂停、人工批准新支出、只允许可逆动作并全程留日志，责任边界写进条款；广告费绝不经手，避免资金与合规风险。
冷启：垂类社区真诚演示真实效果、长尾搜索词、官方目录/集成页分发；先预售验证再投入大额成本；每周复盘收款、MRR、流失与退款，分开记账。
