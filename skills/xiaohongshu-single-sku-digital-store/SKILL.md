---
name: "xiaohongshu-single-sku-digital-store"
description: "专为【小红书单品虚拟资料店：单品配百篇笔记引流卖原创电子文档】定制的生产级商业操盘 Agent 技能包。内置 100% 契合该商业原型的核心源码脚手架、工业级 Prompt、变现物料与 72 小时 MVP 落地节拍器。"
version: "2.0.0"
category: "国内虚拟电商"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: 小红书单品虚拟资料店：单品配百篇笔记引流卖原创电子文档

> **资产级别**: MoneyLab Institutional Grade (Tier 60-，用户特批入选，原始 50 分)
> **商业定位**: 在小红书只卖一个原创电子文档单品，靠 400 多篇搜索型笔记持续引流成交；经营者自建工作台集中观察竞品选题与写稿，发布仍用手机人工完成。原案各月提现相加约 11 万元、7 月旺季单月接近 3 万元，均为提现口径而非净利润；复制者稳态目标为月入 1,500~6,000 元，抗风险仅 3 分，类目政策风险必须前置对冲。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的该领域全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供该项目核心代码或架构脚手架；
- 🔍 [模式 B：选品与痛点诊断]：剖析该细分领域 2~3 星真实差评与刚需；
- 🛡️ [模式 C：合规与安全防线]：平台规则、接口风控与防封免拒声明；
- 📈 [模式 D：商业转化与冷启动]：提供 1 份针对目标客户的即用破冰成交物料。

唤醒后先问清四件事再动手：准备卖哪一类自己能原创交付的文件（简历模板、办公表格、练字字帖、学习整理资料等）；目标买家是谁、他们在小红书搜什么词；每周能投入多少小时写稿与发布；类目当前是否可经营、文件版权来源是否干净。没有真实成交信号时不扩品类，先用一个单品和首批 30 篇笔记验证。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
一手核实要点：Baiya Lab 生财日报 2026-11-04 解读原帖作者冬青的经营记录——一家店、一个商品，4 月起有收入，7 月单月收入接近 3 万元，各月提现相加约 11 万元；本站明确指出该数字不是扣除时间和各项成本后的净利润，旺季表现不能当作平时水平。作者把竞品观察与写稿集中到自建工作台，发布前仍自己挑选题、检查内容并用手机发布；作者也经历过类目被回收、部分店铺退出。证据等级为作者自述经日报转述，未见原帖账单与第三方支付核实，单品售价未公开。复制者不得把 11 万元提现当利润承诺。

| 漏斗环节 | 复制者务实假设 | 说明 |
| --- | ---: | --- |
| 笔记存量 | 首批 30 篇验证，逐步累积到 200~400 篇 | 每篇只承接一个具体搜索需求 |
| 月搜索触达 | 8,000~25,000 次 | 长尾搜索累积，旺季明显更高 |
| 进店率 | 3%~6% | 笔记内容与商品页承诺一致才进店 |
| 付费转化 | 2%~5%（进店用户） | 只看真实订单，不看收藏数 |
| 客单价 | ¥9.9~¥49，主力约 ¥19.9 | 国内 C 端虚拟商品务实定价带 |
| 退款与扣费 | 退款 2%~5%，平台扣费按类目实际计 | 提现额必须与净利润分开记账 |
| 稳态月净利润 | ¥1,500~¥6,000 | 扣工具成本与人工时间后的单人口径 |
| 旺季提示 | 7 月类旺季可达平时的 2~4 倍 | 原案近 ¥30,000 为旺季提现额，不作稳态承诺 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
下面代码可直接运行：把人工观察到的竞品笔记选题按搜索意图、痛点清晰度、原创可行性与季节性打分排序，把月提现额换算成扣费、退款与人工时间后的净利润估计（并给出旺季与平时中位数的对照），最后为每个选题生成发布前合规清单。它只处理经营者手工记录的数据，不抓取平台、不自动发布，判断与发布始终由人完成。

```python
"""Xiaohongshu single-SKU workbench (stdlib only).

Scores manually observed note topics, converts monthly withdrawals
into an honest net-profit estimate, and prints a pre-publish
compliance checklist. No scraping, no auto-publishing: every input
is recorded by the operator, every publish action stays manual.
Run without arguments to see the built-in demo.
"""

import argparse
import json
import statistics
from dataclasses import dataclass


@dataclass
class Topic:
    keyword: str          # search term buyers actually type
    angle: str            # the one specific problem this note solves
    saves: int            # saves observed on comparable notes
    comments: int         # comments observed
    inquiries: int        # purchase-intent questions ("how to buy" etc.)
    originality: int      # 1-5, can we write this from our own material
    seasonality: int      # 1-5, 5 = demand concentrated in one season


def score_topic(t):
    """Rank topics by purchase intent, not by vanity saves."""
    intent = min(t.inquiries * 6 + t.comments * 1.5, 45)
    clarity = 20 if len(t.angle) >= 8 else 8
    originality = t.originality * 5
    season_penalty = (t.seasonality - 1) * 2
    save_bonus = min(t.saves / 100.0, 5)
    total = intent + clarity + originality + save_bonus - season_penalty
    return round(max(total, 0), 1)


def rank_topics(topics):
    ranked = sorted(topics, key=score_topic, reverse=True)
    return [(t, score_topic(t)) for t in ranked]


def net_profit(withdrawals, fee_rate=0.06, refund_rate=0.04,
               tool_cost=100.0, labor_hours=40.0, labor_rate=30.0):
    """Convert gross withdrawals into an honest monthly net estimate."""
    if not withdrawals:
        return {"months": 0}
    nets = []
    for gross in withdrawals:
        net = gross * (1 - fee_rate - refund_rate) - tool_cost \
            - labor_hours * labor_rate
        nets.append(round(net, 2))
    peak = max(withdrawals)
    typical = statistics.median(withdrawals)
    return {
        "months": len(withdrawals),
        "gross_total": round(sum(withdrawals), 2),
        "peak_month_gross": peak,
        "typical_month_gross": typical,
        "peak_to_typical": round(peak / typical, 2) if typical else None,
        "monthly_net_estimates": nets,
        "typical_month_net": round(statistics.median(nets), 2),
        "warning": "Withdrawals are gross, not profit; peak months "
                   "must not be quoted as the steady state.",
    }


def publish_checklist(t):
    return [
        f"Topic: {t.keyword} / {t.angle}",
        "[ ] File content is original or licensed; no copied material",
        "[ ] Note text and images written by us; competitor angle only",
        "[ ] Category still open for this product today",
        "[ ] Price, format, and refund terms match the product page",
        "[ ] Published manually by phone after human review",
        "[ ] Orders, refunds, and fees booked separately from saves",
    ]


DEMO_TOPICS = [
    Topic("简历模板", "应届生一页简历排版避坑", 3200, 210, 48, 5, 3),
    Topic("练字字帖", "小学生每日十分钟描红安排", 5400, 160, 22, 4, 5),
    Topic("办公表格", "行政月度汇总表自动统计", 1800, 95, 31, 5, 1),
    Topic("学习资料", "期末复习提纲整理方法", 6100, 240, 12, 3, 5),
]

DEMO_WITHDRAWALS = [4200, 6800, 9100, 29500, 12400, 8600]


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--topics-json", help="JSON list of topic dicts")
    parser.add_argument("--withdrawals", help="comma-separated gross amounts")
    args = parser.parse_args()

    if args.topics_json:
        with open(args.topics_json, encoding="utf-8") as f:
            topics = [Topic(**row) for row in json.load(f)]
    else:
        topics = DEMO_TOPICS

    withdrawals = DEMO_WITHDRAWALS
    if args.withdrawals:
        withdrawals = [float(x) for x in args.withdrawals.split(",")]

    print("=== Ranked topics (purchase intent first) ===")
    for topic, score in rank_topics(topics):
        print(f"{score:5.1f}  {topic.keyword} - {topic.angle}")

    print("\n=== Unit economics ===")
    print(json.dumps(net_profit(withdrawals), indent=2, ensure_ascii=False))

    print("\n=== Pre-publish checklist (top topic) ===")
    top_topic = rank_topics(topics)[0][0]
    for line in publish_checklist(top_topic):
        print(line)


if __name__ == "__main__":
    main()
```

运行方式：直接执行脚本看演示排序与测算；正式使用时把手工观察的选题写成 JSON 列表（字段与 `Topic` 一致）用 `--topics-json` 传入，把店铺后台各月提现额用 `--withdrawals` 传入。分数只用于排发布顺序，最终是否发布由经营者终审。

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
以下 Prompt 全部要求原创输出，竞品笔记只作为选题角度参考，严禁改写他人文案。

1. 选题角度 Prompt：「我卖的原创电子文档是【文件类型】，买家是【具体人群】。请列出 10 个他们会在小红书搜索的具体问题，每个问题对应一篇笔记角度，写清搜索词、痛点场景、文件里哪一页能解决它。不要泛泛的干货标题，只要能带来咨询和订单的问题。」
2. 笔记大纲 Prompt：「围绕搜索词【关键词】写一篇原创笔记大纲：开头一句点明具体场景，中间用我文件里的真实目录和示例页说明解决步骤，结尾自然指向店铺单品。不得引用或改写任何竞品原文，示例必须来自我自己的文件。」
3. 商品页文案 Prompt：「为原创电子文档【文件名】写商品页文案：包含完整目录、文件格式、适用人群、不适用人群、交付方式与退款规则。价格【价格】元。语气平实，不承诺效果，不使用夸大销量话术。」
4. 客服回复 Prompt：「买家问【问题】。请用一句话回答文件是否包含他需要的内容，包含就指出目录位置，不包含就如实说明并给出退款路径。不得承诺文件之外的效果。」

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
合规红线：只卖原创或已获授权的文件，严禁搬运他人资料、盗版题库、代写与考试作弊类内容；竞品观察只学选题角度，不抄文案、图片与排版；发布与回复人工完成，不用违规自动化刷量、刷单。平台类目政策会变，原案已实际发生类目被回收与店铺退出，开店前先确认类目可经营，并把文件、选题台账与客户触达备份到自有渠道，预留迁移方案。账目纪律：提现额、退款、平台扣费、工具成本与人工时间分开记，旺季数字不得当作平时水平对外宣传。

冷启 SOP：先用首批 30 篇笔记验证哪类选题带来真实订单，只有收藏没有订单的角度立即淘汰；跑通下单与自动发货自测后再放量到 200~400 篇存量；旺季前 4~6 周提前备稿，淡季用相邻需求选题对冲季节性；每月用模块三脚本复盘选题分数与真实订单的对应关系，修正打分权重。前 10~50 个付费用户靠搜索长尾自然成交，不买量、不刷单。
