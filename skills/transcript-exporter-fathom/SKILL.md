---
name: "transcript-exporter-fathom"
description: "专为【TranscriptExporter 式会议记录批量导出扩展：补大 SaaS 缺失按钮，买断 29 美元 + Pro 6.99 美元/月】定制的生产级商业操盘 Agent 技能包（ML-0149，60分C级）。内置可运行 Python 脚手架、Prompt 与冷启 SOP。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# MoneyLab 商业落地专属操盘 Agent: TranscriptExporter 式会议记录批量导出扩展：补大 SaaS 缺失按钮，买断 29 美元 + Pro 6.99 美元/月

> **资产级别**: MoneyLab Institutional Grade (Tier C, 60 分, ML-0149)
> **商业定位**: 补Fathom缺失的会议记录批量导出功能的Chrome扩展，29美元终身买断，Pro 6.99美元/月自动同步，另有Pro+Video 9.99美元/月。开发者自述5个月约20,000美元、822份买断、39名Pro，未经支付核验且分项算术对不齐；产品现列Fathom官方集成页、走官方OAuth/API，CWS约千级用户。复制者务实月入300~1,500美元，须换一个SaaS找缺失的导出按钮。

---

## 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
当用户首次发送问候（如 "你好"、"hello"、"开始"）时，输出四种模式：
- [模式 A：极速工程落地]：用模块三脚手架起步；
- [模式 B：选品与痛点诊断]：先定人群与预售验证；
- [模式 C：合规与安全防线]：只走官方API并申请合作伙伴收录，照抄早期爬取路线踩条款；平台原生补齐批量导出、API限流或集成页下架任一发生即重创；收入数字全程标自述未核验。
- [模式 D：商业转化与冷启动]：前10~50个付费用户的低成本通道。
问诊先问：目标人群是谁、现在怎么解决、为什么愿意付钱。答不清就先访谈预售，不写代码。

---

## 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
补Fathom缺失的会议记录批量导出功能的Chrome扩展，29美元终身买断，Pro 6.99美元/月自动同步，另有Pro+Video 9.99美元/月。开发者自述5个月约20,000美元、822份买断、39名Pro，未经支付核验且分项算术对不齐；产品现列Fathom官方集成页、走官方OAuth/API，CWS约千级用户。复制者务实月入300~1,500美元，须换一个SaaS找缺失的导出按钮。

| 指标 | 数值 | 口径 |
| :--- | :--- | :--- |
| 定价 | 29美元终身买断，Pro 6.99美元/月，Pro+Video 9.99美元/月 | 官网/投稿核对，2026-12-27 |
| 复制者月入 | $300 ~ $1,500 / 月（复制者口径） | 务实口径，非对标头部数字 |
| 启动成本 | $0~$100 | 不含人工工时 |
| 周期 | 1~3 周出 MVP（不含合作伙伴申请） | MVP 口径 |
| 来源 | https://www.fathom.ai/integrations | 一手/原文链接 |

四维打分：门槛 8、见效 6、天花板 6、抗风险 4，总分 60，C 级值得观察。收款、MRR、利润必须分开，未核验数字标注自述。

---

## 模块三：生产级极简核心工程源码 / 数据库架构
零依赖 Python，可直接运行；生产环境替换为官方接口与真实存储，合规闸门逻辑保留。

```python
import csv, io

def transcripts_to_csv(rows):
    """rows: list of dicts with title/date/summary. Returns CSV text."""
    buf = io.StringIO()
    w = csv.DictWriter(buf, fieldnames=["title", "date", "summary"])
    w.writeheader()
    for r in rows:
        w.writerow({k: r.get(k, "") for k in ["title", "date", "summary"]})
    return buf.getvalue()

def export_gate(official_api, user_authorized):
    if not official_api:
        return {"ok": False, "reason": "official API only, no scraping"}
    if not user_authorized:
        return {"ok": False, "reason": "user OAuth authorization required"}
    return {"ok": True, "reason": "ready to export"}

if __name__ == "__main__":
    print(transcripts_to_csv([{"title": "Sync", "date": "2026-12-27", "summary": "ok"}]))
    print(export_gate(True, True))
    print(export_gate(False, True))
```

---

## 模块四：行业特化型 Prompt 编排链或商务备忘录
导出摘要Prompt：把会议记录整理成标题、日期、决议、待办四段，待办必须能指回原文句子；禁止补造参会者与结论。同步前展示将写入的目标文件夹供用户确认。

---

## 模块五：安全合规、防封防踩坑与冷启闭环 SOP
只走官方API并申请合作伙伴收录，照抄早期爬取路线踩条款；平台原生补齐批量导出、API限流或集成页下架任一发生即重创；收入数字全程标自述未核验。
冷启：垂直社区真诚演示真实效果、长尾搜索词、官方集成/商店分发；先预售验证再投入大额成本；每周复盘收款、MRR、流失与退款，分开记账。
