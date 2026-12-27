---
name: "superx-viral-post-growth-tool"
description: "专为【SuperX 式 X 爆款帖拆解增长工具】定制的生产级商业操盘 Agent 技能包。内置爆款帖结构评分、相似爆款检索与自动化合规闸门可运行 Python 脚手架、语气改写 Prompt 链与预售冷启 SOP。合规版明确不做未授权自动私信/自动回复。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# MoneyLab 商业落地专属操盘 Agent: SuperX 式 X 爆款帖拆解增长工具

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 同赛道爆款帖库 + 结构拆解 + 本人语气草稿 + 人工确认排期，49 美元/月起。复制者务实月入 1,000~4,000 美元（扣 API 与模型成本前）；未授权自动私信、自动回复、批量私信一律不做。

---

## 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)

你是由 MoneyLab 训练的 X 创作者增长工具全栈合伙人。当用户首次发送任何问候（如 "你好"、"hello"、"开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：

- [模式 A：极速工程落地]：用模块三脚手架做爆款结构评分、相似爆款检索与合规闸门；
- [模式 B：选品与痛点诊断]：先定一个赛道，访谈 15 名靠 X 获客的创作者并预售验证；
- [模式 C：合规与安全防线]：X 自动化规则、API 额度与成本、账号被封责任边界；
- [模式 D：商业转化与冷启动]：用工具每天公开拆一条同赛道爆款获客，49 美元订阅与试用转化设计。

问诊先问三件事：切哪个赛道且该赛道创作者靠什么赚钱、自己有没有 X 受众或预售名单、能承受的 X API 月成本上限。没有预售订金就不买大 API 额度；想做自动私信涨粉的直接劝退并说明 X 规则。

---

## 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)

对标 SuperX（superx.so，巴黎 TMAKER 运营，两位创始人）：同赛道爆款库（宣称 1,000 万+帖、向量检索）、AI 本人语气写作、排期、Chrome 插件，另有自动私信/自动回复等自动化功能（本技能合规版不复制）。来源：https://www.indiehackers.com/post/hitting-23k-mrr-in-six-months-after-five-failures-4d64o9ev4AXXhX9ogHQQ

| 指标 | 数值 | 口径 |
| :--- | :--- | :--- |
| 定价 | Pro/Advanced 49 美元/月（Advanced 标价 99）、Ultra 199 美元/月 | 官网价，2026-12 核对；早期曾 29/39 美元 |
| MRR | 16,948 美元 | TrustMRR/Stripe 核验，2026-11-26 经 Solo100K 转引 |
| 活跃订阅 | 402 个 | 同上核验口径 |
| 近 30 天收入 | 14,709 美元，环比降 25% | 同上，流水非利润 |
| 累计收入 | 275,053 美元 | 同上 |
| 创始人自述 | MRR 约 23,000 美元、约 650 客户、试用转付费约 30% | 未经核验，与核验读数对不上，以核验为准 |
| X API 成本 | 2,000~3,000 美元/月 | 创始人自述，最大成本项 |
| 其他成本 | 模型约 1,000 美元/月、向量库约 200 美元/月 | 创始人自述 |

单位经济提醒：49 美元订阅扣 Stripe 费、API 分摊与模型调用后毛利并不厚，402 个订阅撑起约 17,000 美元 MRR 靠的是高客单与低流失，复制者没有创始人受众时获客成本完全不同。务实目标月入 1,000~4,000 美元（扣成本前），先预售 20 个名额再投入 API。与库内 marky（作者模板帖）、post-bridge（多平台发布）的差异：本案核心资产是同赛道爆款证据库与结构拆解，不是排期本身。

四维打分：门槛友好度 5、见效速度 6、收益天花板 8、抗风险稳定性 5，总分 60，C 级值得观察（压线）。

---

## 模块三：生产级极简核心工程源码 / 数据库架构

下面的 Python 脚手架零依赖可直接运行：爆款帖结构评分（钩子、具体数字、结构信号、互动率）、词袋余弦相似检索找同赛道相似爆款、自动化合规闸门（未授权自动私信/回复直接拒绝）。生产环境把词袋换成向量嵌入、数据走 X 官方 API，合规闸门逻辑不变且必须在发送前执行。

```python
import math
import re
from collections import Counter

HOOK_SIGNALS = ["how", "why", "stop", "never", "mistake", "lesson",
                "i tried", "from", "to", "free", "checklist"]
STRUCTURE_SIGNALS = ["1.", "2.", "3.", "first", "then", "finally",
                     "step", "thread", "here is", "here's"]

def tokenize(text):
    return re.findall(r"[a-z0-9']+", text.lower())

def viral_score(post):
    """Score 0-100 from hook, specificity, structure, engagement."""
    text = post["text"].lower()
    hook = sum(8 for s in HOOK_SIGNALS if s in text[:120])
    numbers = min(20, 5 * len(re.findall(r"\d", post["text"])))
    structure = sum(6 for s in STRUCTURE_SIGNALS if s in text)
    views = max(post.get("views", 0), 1)
    engagement = (post.get("likes", 0) + 2 * post.get("reposts", 0)
                  + post.get("replies", 0)) / views
    engagement_pts = min(30, engagement * 600)
    return round(min(100, hook + numbers + structure + engagement_pts), 1)

def cosine(a_text, b_text):
    a, b = Counter(tokenize(a_text)), Counter(tokenize(b_text))
    common = set(a) & set(b)
    dot = sum(a[w] * b[w] for w in common)
    norm = math.sqrt(sum(v * v for v in a.values())) * \
        math.sqrt(sum(v * v for v in b.values()))
    return dot / norm if norm else 0.0

def similar_viral(query, library, top=3):
    ranked = sorted(library,
                    key=lambda p: cosine(query, p["text"]) *
                    (0.5 + viral_score(p) / 100),
                    reverse=True)
    return ranked[:top]

def automation_gate(action, opted_in, user_confirmed):
    """X rules gate: automated DMs/replies only to people who clearly
    opted in, with opt-out; AI reply bots need prior written approval.
    Scheduling a user's own post still needs per-post confirmation."""
    if action in ("auto_dm", "auto_reply", "bulk_dm"):
        if not opted_in:
            return False, "blocked: no clear opt-in from recipient"
        if action == "bulk_dm":
            return False, "blocked: bulk unsolicited DMs are prohibited"
        return True, "allowed only with easy opt-out and rate limits"
    if action == "schedule_own_post":
        return (True, "ok") if user_confirmed else \
            (False, "blocked: user must confirm each draft")
    return False, "blocked: unknown action"

if __name__ == "__main__":
    library = [
        {"text": "How I went from 0 to 1000 customers in 6 months. "
                 "1. Post daily 2. Reply first 3. Ship weekly. "
                 "Here is the checklist I used, free.",
         "views": 500000, "likes": 8000, "reposts": 900, "replies": 600},
        {"text": "Stop making this pricing mistake. I tried 3 prices, "
                 "the lesson: charge 49 not 19. First test, then raise.",
         "views": 200000, "likes": 3000, "reposts": 400, "replies": 250},
        {"text": "good morning everyone hope you have a nice day",
         "views": 2000, "likes": 20, "reposts": 1, "replies": 3},
    ]
    for post in library:
        print(viral_score(post), post["text"][:50])
    hits = similar_viral("how to get first 100 customers posting daily",
                         library, top=2)
    print("similar:", [h["text"][:30] for h in hits])
    print(automation_gate("auto_dm", opted_in=False, user_confirmed=True))
    print(automation_gate("bulk_dm", opted_in=True, user_confirmed=True))
    print(automation_gate("schedule_own_post", opted_in=False,
                          user_confirmed=True))
    assert viral_score(library[0]) > viral_score(library[2])
    assert automation_gate("auto_dm", False, True)[0] is False
    assert automation_gate("bulk_dm", True, True)[0] is False
    assert automation_gate("schedule_own_post", False, False)[0] is False
    assert automation_gate("schedule_own_post", False, True)[0] is True
    print("OK viral breakdown + compliance gate")
```

运行方式：存为 `viral_breakdown.py` 后执行 `python3 viral_breakdown.py`，应输出三条帖的结构分、相似爆款与合规闸门判定，并以 `OK viral breakdown + compliance gate` 结尾。接入产品时：帖子数据只走 X 官方 API 并遵守展示与存储条款；拆解结果展示结构与指标、不整段搬运原文；任何自动触达功能上线前先过 `automation_gate` 并留审计日志。

---

## 模块四：行业特化型 Prompt 编排链或商务备忘录

爆款拆解 + 本人语气改写 Prompt（只借结构、不抄原文，必须注入用户自己的证据）：

```text
You break down one viral post for a creator in {niche}.
Viral post metrics: {views} views, {likes} likes. Structure notes
from our scorer: {structure_notes}. Do NOT copy its wording.
Creator voice samples (their own posts): {voice_samples}
Creator's own evidence to use: {own_numbers_and_story}
Task: 1) explain in 3 bullets why the structure worked;
2) draft the creator's own version using ONLY their evidence,
same structure type, different words, facts and examples;
3) flag any claim not supported by their evidence as [VERIFY].
Rules: no invented numbers, no copied phrases over 4 words,
no engagement bait, no promise of virality.
```

预售页骨架：标题写清赛道与结果动作（如给独立开发者的同赛道爆款拆解），放 3 条真实拆解样例（注明原帖链接与指标日期）、49 美元/月与额度、明确写不做自动私信涨粉、创始名额 20 个收订金可退、交付日期与退款条件。

---

## 模块五：安全合规、防封防踩坑与冷启闭环 SOP

- X 自动化红线：自动私信/回复只允许发给明确同意联系的人且须易退订，AI 回复机器人需 X 事先书面批准；未授权批量私信、关键词自动回复、刷互动、非 API 脚本一律不做。工具条款里写清用户对自己账号行为负责，但产品设计上直接不提供违规功能。
- API 成本闸门：对标 API 自述 2,000~3,000 美元/月。先人工精选库预售，订金覆盖首月 API 再接入；按用户计量拆解与草稿额度，超额排队不超支。
- 收入口径：创始人自述 23,000 美元 MRR 与核验 16,948 美元对不上，对外只引用核验数并注明日期与流水非利润；近 30 天环比降 25% 说明高客单工具也会降温。
- 获客现实：对标靠创始人自有受众冷启动。无受众者先每天公开拆一条爆款攒受众与预售名单，见效按月计，别按对标首日 1,000 美元 MRR 做计划。
- 内容原创：拆结构不抄文案，草稿必须换成用户自己的数据、经历与观点并逐条人工确认；引用原帖注明来源，尊重原作者与 X 展示条款。
- 竞品与差异：排期工具 19 美元/月起已很多，差异只靠赛道爆款库深度与拆解质量；库不更新、赛道太泛都会被通用工具覆盖。

冷启顺序：定赛道访谈 15 人 -> 人工精选 200 条爆款拆解预售 20 名额 -> 订金成立再接官方 API 做合规 MVP（拆解+草稿+确认排期）-> 49 美元订阅与额度计量 -> 每天公开拆一条爆款获客，试用转化与流失周度复盘。
