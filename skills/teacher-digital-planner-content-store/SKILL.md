---
name: "teacher-digital-planner-content-store"
description: "专为【教师自用数字计划表：小垂类账号卖 27 美元计划表叠加品牌合作】定制的生产级商业操盘 Agent 技能包（ML-0152，60分C级）。内置可运行 Python 脚手架、Prompt 与冷启 SOP。"
version: "2.0.0"
category: "国内虚拟电商"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# MoneyLab 商业落地专属操盘 Agent: 教师自用数字计划表：小垂类账号卖 27 美元计划表叠加品牌合作

> **资产级别**: MoneyLab Institutional Grade (Tier C, 60 分, ML-0152, 原型 D)
> **商业定位**: 六年级教师把自己日常用的 AI 辅助数字计划表做成 27 美元产品，2026-12-04 上架，12-29 累计售出 160+ 份；作者 Substack 自述 12 月总收入 6,385.40 美元，其中店铺（以计划表为主）3,426.22 美元、3 个 Substack 384.18 美元、品牌合作 1,575 美元、包月品牌伙伴 1,000 美元，无第三方支付核验。品牌收入约占四成、单月不可年化，且此前约三年发内容、第一年几乎无收入，另有约 3.1 万粉其他账号。复制者务实月入 500~3,000 美元，关键是本职人群真实自用工具加垂类小账号转化，不是泛模板店。

---

## 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
当用户首次发送问候（如 "你好"、"hello"、"开始"）时，输出四种模式：
- [模式 A：极速工程落地]：用模块三脚手架起步；
- [模式 B：选品与痛点诊断]：先定人群与预售验证；
- [模式 C：合规与安全防线]：收入全为作者自述、无支付核验，汇报与入库必须标注；12 月含节日与上架新鲜感，单月不可年化；品牌合作不可控、占四成时不能当作产品收入；三年内容沉淀与 3.1 万粉其他账号是隐藏成本，复制者先预售验证再投入；计划表内容须原创，勿搬运他人模板与校内资料。
- [模式 D：商业转化与冷启动]：前10~50个付费用户的低成本通道。
问诊先问：目标人群是谁、现在怎么解决、为什么愿意付钱。答不清就先访谈预售，不写代码。

---

## 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
六年级教师把自己日常用的 AI 辅助数字计划表做成 27 美元产品，2026-12-04 上架，12-29 累计售出 160+ 份；作者 Substack 自述 12 月总收入 6,385.40 美元，其中店铺（以计划表为主）3,426.22 美元、3 个 Substack 384.18 美元、品牌合作 1,575 美元、包月品牌伙伴 1,000 美元，无第三方支付核验。品牌收入约占四成、单月不可年化，且此前约三年发内容、第一年几乎无收入，另有约 3.1 万粉其他账号。复制者务实月入 500~3,000 美元，关键是本职人群真实自用工具加垂类小账号转化，不是泛模板店。

| 指标 | 数值 | 口径 |
| :--- | :--- | :--- |
| 定价 | 27美元一次性数字计划表 + 付费通讯 + 品牌合作（品牌收入与自有产品分开记账） | 官网/原文核对，2026-12-30 |
| 复制者月入 | $500 ~ $3,000 / 月（复制者口径） | 务实口径，非对标头部数字 |
| 启动成本 | $0~$100 | 不含人工工时 |
| 周期 | 2~6 周出产品（不含账号沉淀） | MVP 口径 |
| 来源 | https://whatitactuallytakes.substack.com/p/i-made-6385-in-december-heres-the | 一手/原文链接 |

四维打分：门槛 7、见效 5、天花板 6、抗风险 6，总分 60，C 级值得观察。收款、MRR、利润必须分开，未核验或过期数字标注清楚。

---

## 模块三：生产级极简核心工程源码 / 数据库架构
零依赖 Python，可直接运行；生产环境替换为官方接口与真实存储，合规闸门逻辑保留。

```python
import csv, io

def weekly_planner_csv(teacher, week, blocks):
    """blocks: list of (day, period, task). Returns a printable weekly planner CSV."""
    buf = io.StringIO()
    w = csv.writer(buf)
    w.writerow(["teacher", teacher, "week", week])
    w.writerow(["day", "period", "task", "done"])
    for day, period, task in blocks:
        w.writerow([day, period, task, ""])
    return buf.getvalue()

def funnel(price, copies, brand_income, other_income):
    shop = round(price * copies, 2)
    total = round(shop + brand_income + other_income, 2)
    return {"shop_gross": shop, "total": total,
            "brand_share_pct": round(100 * brand_income / total, 1) if total else 0,
            "note": "one-off sales and brand deals must not be annualised as MRR"}

if __name__ == "__main__":
    print(weekly_planner_csv("Ms N", "2026-W01", [("Mon", 1, "Grade quizzes"), ("Tue", 2, "Parent emails")]))
    print(funnel(27, 160, 2575, 384.18))
```

---

## 模块四：行业特化型 Prompt 编排链或商务备忘录
内容选题 Prompt：列出本职人群本周被反复问到的 3 个具体问题，每个问题对应计划表的一页功能，演示视频只展示真实使用画面与结果，不喊口号；文案写清价格、交付形式与不适合谁。

---

## 模块五：安全合规、防封防踩坑与冷启闭环 SOP
收入全为作者自述、无支付核验，汇报与入库必须标注；12 月含节日与上架新鲜感，单月不可年化；品牌合作不可控、占四成时不能当作产品收入；三年内容沉淀与 3.1 万粉其他账号是隐藏成本，复制者先预售验证再投入；计划表内容须原创，勿搬运他人模板与校内资料。
冷启：垂类社区真诚演示真实效果、长尾搜索词、官方目录/集成页分发；先预售验证再投入大额成本；每周复盘收款、MRR、流失与退款，分开记账。
