---
name: "autoprintemail-order-email-auto-print"
description: "专为【AutoPrintEmail 式订单邮件自动打印】定制的生产级商业操盘 Agent 技能包。内置 100% 契合该商业原型的核心源码脚手架、工业级 Prompt、变现物料与 72 小时 MVP 落地节拍器。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: AutoPrintEmail 式订单邮件自动打印

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 盯住订单/发票/传真邮箱，来信自动打到指定打印机；按台 $29/月或 $499 买断，复制者稳态目标月入 $500~$1,800（单一纸面行业口径）。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的小商家纸面流程自动化全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供邮箱监听、过滤去重与打印队列核心代码；
- 🔍 [模式 B：选品与痛点诊断]：剖析目标行业漏单与守邮箱的真实成本；
- 🛡️ [模式 C：合规与安全防线]：OAuth 授权、本地处理与打印日志审计；
- 📈 [模式 D：商业转化与冷启动]：提供行业长尾页与应用市场上架物料。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
一手信源：对标 AutoPrintEmail 经 TrustMRR/Stripe 核实读数（2026-11-21：MRR 约 $615、31 个订阅、累计 $26,320，主要现金来自 $499 终身授权，普通周月现金约 $1,200~$1,700，累计打印 9 万多封）；官网定价 3 天免费试用、$29/月/台或 $499 一次买断/台，不限邮箱数，支持 Gmail、Outlook、Microsoft 365 与 IMAP。收入为流水非利润。

| 漏斗环节 | 务实假设 | 说明 |
| --- | --- | --- |
| 行业长尾页月访问 | 1,000~5,000 | 按行业加场景承接搜索 |
| 试用转化率 | 5%~10% | 3 天免绑卡，装上即见效 |
| 试用转付费 | 25%~40% | 试用期内打对第一单是关键 |
| 客单价 | $29/月或 $499 买断/台 | 买断把现金前置 |
| 服务器成本 | 近零 | 本地打印，内容不上服务器 |
| 月流失率 | 3%~6% | 装进流程后粘性强 |
| 毛利率 | 85%~95% | 扣支付与支持成本后 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
核心闭环：规则过滤（发件人/主题/附件）+ 消息指纹去重防重复打印 + 打印队列失败重试 + 全量日志。纯标准库实现，可直接运行；接真实邮箱时把 poll 返回换成 IMAP 拉取、把 print_job 换成系统打印命令即可。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""订单邮件自动打印核心: 规则过滤 + 指纹去重 + 打印队列重试 + 日志。"""
import hashlib
import time

class PrintRule:
    def __init__(self, name, sender_contains="", subject_contains="", attachments_only=False, printer="default"):
        self.name = name
        self.sender_contains = sender_contains.lower()
        self.subject_contains = subject_contains.lower()
        self.attachments_only = attachments_only
        self.printer = printer

    def matches(self, msg):
        if self.sender_contains and self.sender_contains not in msg["from"].lower():
            return False
        if self.subject_contains and self.subject_contains not in msg["subject"].lower():
            return False
        if self.attachments_only and not msg.get("attachments"):
            return False
        return True

class AutoPrinter:
    def __init__(self, rules, max_retries=3):
        self.rules = rules
        self.max_retries = max_retries
        self.printed_fingerprints = set()
        self.log = []

    @staticmethod
    def fingerprint(msg):
        raw = msg.get("message_id") or (msg["from"] + "|" + msg["subject"] + "|" + msg.get("date", ""))
        return hashlib.sha256(raw.encode("utf-8")).hexdigest()

    def process(self, messages, print_fn):
        """处理一批新邮件; 返回 (打印数, 跳过数, 失败数)。print_fn(printer, msg) 失败时抛异常。"""
        printed = skipped = failed = 0
        for msg in messages:
            fp = self.fingerprint(msg)
            if fp in self.printed_fingerprints:
                skipped += 1
                self.log.append(("skip-duplicate", msg["subject"]))
                continue
            rule = next((r for r in self.rules if r.matches(msg)), None)
            if rule is None:
                skipped += 1
                self.log.append(("skip-no-rule", msg["subject"]))
                continue
            ok = False
            for attempt in range(1, self.max_retries + 1):
                try:
                    print_fn(rule.printer, msg)
                    ok = True
                    break
                except Exception as exc:
                    self.log.append(("retry", msg["subject"], attempt, str(exc)))
            if ok:
                self.printed_fingerprints.add(fp)
                printed += 1
                self.log.append(("printed", rule.name, rule.printer, msg["subject"]))
            else:
                failed += 1
                self.log.append(("failed-alert", msg["subject"]))
        return printed, skipped, failed

if __name__ == "__main__":
    rules = [
        PrintRule("orders", sender_contains="shopify", printer="warehouse-1"),
        PrintRule("fax", subject_contains="fax", attachments_only=True, printer="front-desk"),
    ]
    inbox = [
        {"message_id": "m1", "from": "orders@shopify.com", "subject": "New order #1001", "attachments": ["slip.pdf"]},
        {"message_id": "m1", "from": "orders@shopify.com", "subject": "New order #1001", "attachments": ["slip.pdf"]},
        {"message_id": "m2", "from": "efax@example.com", "subject": "Fax received", "attachments": ["rx.pdf"]},
        {"message_id": "m3", "from": "news@example.com", "subject": "Weekly digest", "attachments": []},
    ]
    printer = AutoPrinter(rules)
    result = printer.process(inbox, lambda p, m: print("PRINT", p, m["subject"]))
    print("result printed/skipped/failed:", result)
    assert result == (2, 2, 0)
    print("autoprint core ok")
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
### 行业冷启访谈与落地页文案 Prompt
```text
你是一名小商家流程顾问。目标行业：{行业，如药房}。请输出：1) 该行业每天靠人工守邮箱打印的单据清单与漏打后果；2) 一封发给店主的 120 字私信，先讲漏单损失再讲自动打印，不提 AI；3) 落地页首屏标题与三条卖点，卖点必须落到省时间、不漏单、内容不出本机。禁止夸大收入与效果数字。
```

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
合规：邮箱授权走 OAuth 或应用专用密码，绝不保存明文密码；邮件内容只在本机处理，隐私政策写明不上传。防踩坑：重复打印与漏打必须有日志，打印失败立即告警；终身授权写清更新范围。冷启：先上架 Shopify 应用市场与 Microsoft Store，再按行业加场景做长尾页，在行业社群用漏单故事获客，前 20 台付费电脑逐个电话回访装机体验。72 小时节拍：第 1 天访谈定行业，第 2 天跑通监听打印闭环，第 3 天上架应用市场并发出首批私信。
