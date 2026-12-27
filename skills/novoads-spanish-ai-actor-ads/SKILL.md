---
name: "novoads-spanish-ai-actor-ads"
description: "专为【novoads 式西语优先 AI 演员广告】定制的生产级商业操盘 Agent 技能包。内置 100% 契合该商业原型的核心源码脚手架、工业级 Prompt、变现物料与 72 小时 MVP 落地节拍器。"
version: "2.0.0"
category: "AI应用与服务"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: novoads 式西语优先 AI 演员广告

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 西语优先 AI 演员 UGC 广告，$1 试用转 $49/月额度订阅，复制者单语言/单类目稳态目标月入 $600~$2,500。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的该领域全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供渲染前额度估算与失败退额度核心代码；
- 🔍 [模式 B：选品与痛点诊断]：剖析真人 UGC 成本与语言空白；
- 🛡️ [模式 C：合规与安全防线]：AI 标注、肖像授权与试用防薅；
- 📈 [模式 D：商业转化与冷启动]：本地卖家社群素材实测冷启。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
一手信源：TrustMRR/Stripe 核验（2026-12-23）MRR $4,660、157 个活跃订阅、累计 $32,580；BizPeel 2026-12-20 统计近 30 天收入 $6,071、环比 +21%、单订户月均约 $29；官网定价（2026-12 核实）$1 三天试用、Plus $49/月含 1,000 额度、Ultra $129/月含 3,000 额度，一条 8 秒广告约 $3 额度。流水非利润，投放与模型成本未公开。

| 漏斗环节 | 务实假设 | 说明 |
| --- | --- | --- |
| 社群/搜索月触达 | 2,000~8,000 | 本地语言内容 |
| 试用转付费 | 8%~18% | $1 试用先出片 |
| 客单价 | $49~$129/月 | 额度分档 |
| 月流失率 | 8%~15% | 广告素材需求波动大 |
| 毛利率 | 40%~65% | 扣视频模型成本后 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
核心闭环：渲染前按秒数与模型估算额度并明示美元价、扣额度渲染、系统失败自动退、脚本钩子先检查。纯标准库可直接运行；接真实产品时把模型单价换供应商实时价、钱包换数据库账本。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""AI 演员广告核心: 渲染前额度估算 + 失败退额度 + 脚本钩子检查。纯标准库。"""

# 每 8 秒 720p 的额度消耗 (按模型), 渲染前明示给用户
MODEL_CREDITS = {"seedance": 36, "kling": 48, "veo": 56}
PLAN_CREDIT_PRICE = {"plus": 0.049, "ultra": 0.043}   # 美元/额度

def estimate(script_seconds, model, plan):
    clips = -(-script_seconds // 8)                    # 向上取整到 8 秒一段
    credits = clips * MODEL_CREDITS[model]
    return {"clips": clips, "credits": credits,
            "usd": round(credits * PLAN_CREDIT_PRICE[plan], 2)}

class CreditWallet:
    def __init__(self, balance):
        self.balance = balance
        self.ledger = []
    def charge_render(self, credits, render_ok):
        if credits > self.balance:
            return {"error": "insufficient credits", "balance": self.balance}
        self.balance -= credits
        self.ledger.append(("charge", -credits))
        if not render_ok:                             # 系统失败自动退额度
            self.balance += credits
            self.ledger.append(("refund", credits))
            return {"refunded": credits, "balance": self.balance}
        return {"charged": credits, "balance": self.balance}

def hook_check(script):
    first = script.strip().split(".")[0]
    issues = []
    if len(first) > 90:
        issues.append("first sentence too long for a 3-second hook")
    if not any(w in first.lower() for w in ["you", "stop", "never", "how", "why", "tu", "nunca"]):
        issues.append("hook does not address the viewer")
    return issues or ["hook ok"]

if __name__ == "__main__":
    est = estimate(24, "seedance", "plus")
    print("estimate 24s seedance on plus:", est)
    assert est["credits"] == 108
    w = CreditWallet(1000)
    print("render ok:", w.charge_render(est["credits"], True))
    print("render failed:", w.charge_render(56, False))
    assert w.balance == 1000 - 108
    print("hook:", hook_check("Stop scrolling. This mug keeps coffee hot for 8 hours."))
    print("ledger:", w.ledger)
    print("OK")
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
**脚本钩子 Prompt**：给[产品]写 5 条[目标语言]15 秒 UGC 广告脚本：前 3 秒必须是痛点或反常识钩子、口语化、每条标注演员类型与场景，不承诺疗效、不冒充真人体验，结尾一句行动号召。

**社群实测帖模板**：同脚本 3 个演员版本并排，附真实投放点击率与单条成本，写清 AI 生成标注方式，结尾放 $1 试用链接。

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
1. 按平台规则标注 AI 生成，不冒充真人代言、不仿名人。2. 演员肖像与声音授权链齐全。3. 额度定价留毛利垫、消耗明示、失败自动退。4. 试用支付验证防薅；冷启在目标语言卖家社群发素材实测帖，前 30 个付费卖家陪跑第一批素材。
