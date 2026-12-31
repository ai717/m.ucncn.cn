---
name: "podcasts-to-text-link-transcription"
description: "专为【Podcasts To Text 式播客链接转录：粘贴链接出转录稿与节目笔记，订阅 14~459 美元/月】定制的生产级商业操盘 Agent 技能包（ML-0154，63分C级）。内置可运行 Python 脚手架、Prompt 与冷启 SOP。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# MoneyLab 商业落地专属操盘 Agent: Podcasts To Text 式播客链接转录：粘贴链接出转录稿与节目笔记，订阅 14~459 美元/月

> **资产级别**: MoneyLab Institutional Grade (Tier C, 63 分, ML-0154, 原型 C)
> **商业定位**: 单人开发：粘贴播客链接生成带说话人标注的转录稿、章节、节目笔记与社媒文案，免费档引流，订阅 14/39/79/459 美元/月，API/MCP 卖给开发者。TrustMRR 经 Stripe 核验（2026-12-25）：MRR 1,460 美元、95 个活跃订阅、近 30 天实收 1,392 美元、累计 11,619 美元；2026-12-21 起挂牌出售要价 55,000 美元。收入为流水非利润，转录成本未公开；创始人零广告自述与隐私页 Google Ads cookie 口径不一致。复制者务实月入 500~2,500 美元，须换一个垂直录音场景而非正面抢播客转录。

---

## 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
当用户首次发送问候（如 "你好"、"hello"、"开始"）时，输出四种模式：
- [模式 A：极速工程落地]：用模块三脚手架起步；
- [模式 B：选品与痛点诊断]：先定人群与预售验证；
- [模式 C：合规与安全防线]：转录他人节目涉及版权：条款须要求用户有权转录，不抓取平台禁止下载的音频（如 Spotify 走 RSS 匹配）；Otter/Descript/Rev 与平台原生转录都在场，正面同质必死，换垂直场景（讲座、销售电话、访谈）；转录 API 成本随分钟走，免费档与高档位须算毛利；挂牌出售是持续性警示，收入数字为流水非利润。
- [模式 D：商业转化与冷启动]：前10~50个付费用户的低成本通道。
问诊先问：目标人群是谁、现在怎么解决、为什么愿意付钱。答不清就先访谈预售，不写代码。

---

## 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
单人开发：粘贴播客链接生成带说话人标注的转录稿、章节、节目笔记与社媒文案，免费档引流，订阅 14/39/79/459 美元/月，API/MCP 卖给开发者。TrustMRR 经 Stripe 核验（2026-12-25）：MRR 1,460 美元、95 个活跃订阅、近 30 天实收 1,392 美元、累计 11,619 美元；2026-12-21 起挂牌出售要价 55,000 美元。收入为流水非利润，转录成本未公开；创始人零广告自述与隐私页 Google Ads cookie 口径不一致。复制者务实月入 500~2,500 美元，须换一个垂直录音场景而非正面抢播客转录。

| 指标 | 数值 | 口径 |
| :--- | :--- | :--- |
| 定价 | 免费档 + 14/39/79/459 美元/月订阅 + API 额外分钟包 | 官网/原文核对，2026-12-30 |
| 复制者月入 | $500 ~ $2,500 / 月（复制者口径） | 务实口径，非对标头部数字 |
| 启动成本 | $50~$200 | 不含人工工时 |
| 周期 | 2~4 周出 MVP | MVP 口径 |
| 来源 | https://aiolum.com/story/podcasts-to-text/ | 一手/原文链接 |

四维打分：门槛 7、见效 6、天花板 6、抗风险 6，总分 63，C 级值得观察。收款、MRR、利润必须分开，未核验或过期数字标注清楚。

---

## 模块三：生产级极简核心工程源码 / 数据库架构
零依赖 Python，可直接运行；生产环境替换为官方接口与真实存储，合规闸门逻辑保留。

```python
def quota_gate(plan_minutes, used_minutes, episode_minutes):
    remaining = plan_minutes - used_minutes
    if episode_minutes > remaining:
        return {"ok": False, "reason": "quota exceeded", "remaining": remaining}
    return {"ok": True, "remaining_after": remaining - episode_minutes}

def chapters_from_segments(segments, min_gap_sec=300):
    """segments: list of dicts with start (sec), speaker, text. Pick chapter starts."""
    chapters, last = [], -10**9
    for s in segments:
        if s["start"] - last >= min_gap_sec:
            chapters.append({"at": s["start"], "speaker": s["speaker"],
                             "title_seed": s["text"][:60]})
            last = s["start"]
    return chapters

def unit_economics(mrr, subs, api_cost_per_min, minutes_per_sub):
    arpu = round(mrr / subs, 2) if subs else 0
    cost = round(api_cost_per_min * minutes_per_sub, 2)
    return {"arpu": arpu, "api_cost_per_sub": cost, "gross_per_sub": round(arpu - cost, 2)}

if __name__ == "__main__":
    print(quota_gate(300, 250, 40))
    print(quota_gate(300, 280, 40))
    print(chapters_from_segments([{"start": 0, "speaker": "Host", "text": "Welcome back"},
                                  {"start": 400, "speaker": "Guest", "text": "Pricing story"}]))
    print(unit_economics(1460, 95, 0.02, 240))
```

---

## 模块四：行业特化型 Prompt 编排链或商务备忘录
节目笔记 Prompt：只依据转录稿生成章节标题（带时间戳）、3 条要点与 1 条社媒文案，每条要点必须能指回转录原句；禁止补造嘉宾观点、数据与链接。

---

## 模块五：安全合规、防封防踩坑与冷启闭环 SOP
转录他人节目涉及版权：条款须要求用户有权转录，不抓取平台禁止下载的音频（如 Spotify 走 RSS 匹配）；Otter/Descript/Rev 与平台原生转录都在场，正面同质必死，换垂直场景（讲座、销售电话、访谈）；转录 API 成本随分钟走，免费档与高档位须算毛利；挂牌出售是持续性警示，收入数字为流水非利润。
冷启：垂类社区真诚演示真实效果、长尾搜索词、官方目录/集成页分发；先预售验证再投入大额成本；每周复盘收款、MRR、流失与退款，分开记账。
