---
name: "mirr-ai-content-agent"
description: "专为【Mirr 式 AI 内容营销闭环：业务描述自动选题、多形态生成与排期发布，19 美元/月起】定制的生产级商业操盘 Agent 技能包（ML-0145，63分C级）。内置可运行 Python 脚手架、Prompt 与冷启 SOP。"
version: "2.0.0"
category: "AI应用与服务"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# MoneyLab 商业落地专属操盘 Agent: Mirr 式 AI 内容营销闭环：业务描述自动选题、多形态生成与排期发布，19 美元/月起

> **资产级别**: MoneyLab Institutional Grade (Tier C, 63 分, ML-0145)
> **商业定位**: 输入业务描述，AI建议选题并生成短视频、图文轮播、博客与社媒帖，排期发布、汇总评论与数据，19/49/99/199美元/月（年付约八折）。2026年11月Stripe+Polar合计收款约59,400美元是当月收款不是MRR、非利润，年付放大当月；唯一公开MRR为Polar口径1,550美元/61订阅（2026-12-14），Stripe MRR未公开。现为两人团队。复制者务实月入800~3,000美元，先切一个垂类做选题到复盘闭环，发布须人工确认。

---

## 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
当用户首次发送问候（如 "你好"、"hello"、"开始"）时，输出四种模式：
- [模式 A：极速工程落地]：用模块三脚手架起步；
- [模式 B：选品与痛点诊断]：先定人群与预售验证；
- [模式 C：合规与安全防线]：只走官方OAuth、人工确认发布、私信只回应主动评论者；收款≠MRR≠利润，年付会透支后续月份；模型与视频生成成本、流失率须自测。
- [模式 D：商业转化与冷启动]：前10~50个付费用户的低成本通道。
问诊先问：目标人群是谁、现在怎么解决、为什么愿意付钱。答不清就先访谈预售，不写代码。

---

## 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
输入业务描述，AI建议选题并生成短视频、图文轮播、博客与社媒帖，排期发布、汇总评论与数据，19/49/99/199美元/月（年付约八折）。2026年11月Stripe+Polar合计收款约59,400美元是当月收款不是MRR、非利润，年付放大当月；唯一公开MRR为Polar口径1,550美元/61订阅（2026-12-14），Stripe MRR未公开。现为两人团队。复制者务实月入800~3,000美元，先切一个垂类做选题到复盘闭环，发布须人工确认。

| 指标 | 数值 | 口径 |
| :--- | :--- | :--- |
| 定价 | 订阅19/49/99/199美元/月，年付约八折 | 官网/投稿核对，2026-12-27 |
| 复制者月入 | $800 ~ $3,000 / 月（复制者口径） | 务实口径，非对标头部数字 |
| 启动成本 | $200~$800 | 不含人工工时 |
| 周期 | 3~6 周出垂类 MVP | MVP 口径 |
| 来源 | https://clownfish101.com/en/chart/articles/mirr-faceless-solo-founder-korea | 一手/原文链接 |

四维打分：门槛 5、见效 6、天花板 8、抗风险 6，总分 63，C 级值得观察。收款、MRR、利润必须分开，未核验数字标注自述。

---

## 模块三：生产级极简核心工程源码 / 数据库架构
零依赖 Python，可直接运行；生产环境替换为官方接口与真实存储，合规闸门逻辑保留。

```python
def topic_score(topic, business_keywords, recent_topics):
    """Score 0-100: relevance minus repetition. Pure stdlib."""
    text = topic.lower()
    hits = sum(1 for k in business_keywords if k.lower() in text)
    repeat = any(text == t.lower() for t in recent_topics)
    score = min(100, 30 + hits * 25)
    if repeat:
        score -= 50
    return max(0, score)

def publish_gate(post, human_approved, official_oauth):
    """Compliance gate: no auto-publish without approval + official OAuth."""
    if not official_oauth:
        return {"ok": False, "reason": "official OAuth required"}
    if not human_approved:
        return {"ok": False, "reason": "human approval required"}
    if not post.get("text", "").strip():
        return {"ok": False, "reason": "empty post"}
    return {"ok": True, "reason": "ready to schedule"}

if __name__ == "__main__":
    print(topic_score("Bakery morning sourdough guide", ["bakery", "sourdough"], []))
    print(publish_gate({"text": "hello"}, True, True))
    print(publish_gate({"text": "hello"}, False, True))
```

---

## 模块四：行业特化型 Prompt 编排链或商务备忘录
选题Prompt：给定业务、客群、近期已发主题，输出10个选题，每条含钩子、目标平台、证据或案例需求、预期行动；禁止编造客户数据与疗效承诺。改写时保留事实，平台版本分别适配长度与格式，发布前人工确认。

---

## 模块五：安全合规、防封防踩坑与冷启闭环 SOP
只走官方OAuth、人工确认发布、私信只回应主动评论者；收款≠MRR≠利润，年付会透支后续月份；模型与视频生成成本、流失率须自测。
冷启：垂直社区真诚演示真实效果、长尾搜索词、官方集成/商店分发；先预售验证再投入大额成本；每周复盘收款、MRR、流失与退款，分开记账。
