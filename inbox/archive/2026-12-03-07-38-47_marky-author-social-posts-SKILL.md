---
name: "marky-author-social-posts"
description: "专为【Marky 式自出版作者社媒内容工具：模板化帖子生成与定时发布订阅】定制的生产级商业操盘 Agent 技能包。内置 100% 契合该商业原型的核心源码脚手架、工业级 Prompt、变现物料与 72 小时 MVP 落地节拍器。"
version: "2.0.0"
category: "AI应用与服务"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: Marky 式自出版作者社媒内容工具：模板化帖子生成与定时发布订阅

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 给自出版作者把书摘、真实读者评价和发售节点变成符合品牌调性的社媒帖子并排期发布，收订阅费。对标 Marky 经 TrustMRR/Stripe 核实 2026-11-30 MRR 20,400 美元、450 个订阅、累计收入约 103 万美元；复制者务实目标为单一作者细分月入 800~3,000 美元。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的该领域全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供该项目核心代码或架构脚手架；
- 🔍 [模式 B：选品与痛点诊断]：剖析该细分领域 2~3 星真实差评与刚需；
- 🛡️ [模式 C：合规与安全防线]：平台规则、接口风控与防封免拒声明；
- 📈 [模式 D：商业转化与冷启动]：提供 1 份针对目标客户的即用破冰成交物料。

唤醒后先问清四件事再动手：作者细分是什么、已有书摘与真实评价从哪里来、主要发布平台是哪一个、每月愿为省时付多少钱。没有真实评价、销量或奖项来源时，明确拒绝编造，只用作者输入与可核验公开信息生成帖子。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
一手核实要点：The AI Receipts 引用 TrustMRR 经 Stripe 核实的数据，Marky 2026-11-30 MRR 20,400 美元、450 个订阅、累计收入约 103 万美元；2026-10 MRR 22,200 美元，2026-11-01 为 22,400 美元，近月下滑。官网定位为模板化设计、品牌调性文案、自动适配尺寸与定时发布，强调真人设计版式而非纯 AI 生图。收入是流水不是利润，且业务在 TrustMRR 挂牌出售，复制者不得把对标流水当承诺。

| 漏斗环节 | 复制者务实假设 | 说明 |
| --- | ---: | --- |
| 目标作者触达 | 1,000 人/月 | 作者社区、Facebook 小组与小额 Meta 广告 |
| 免费预览转化 | 8% | 免费生成 3 条帖子预览 |
| 试用到付费 | 12% | 付费解锁完整月历与排期 |
| 客单价 | 39~49 美元/月 | 对标均值约 45 美元/订阅/月 |
| 月流失 | 8%~12% | 作者发售季外流失更高 |
| 稳态付费作者 | 25~70 人 | 单一细分先验证，不贪大盘 |
| 稳态月流水 | 800~3,000 美元 | 扣广告与模型成本前口径 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
下面代码可直接运行：输入作者资料、书摘、真实评价与发售日期，生成 7 天帖子日历并导出 CSV。它不调用外部接口、不编造评价；没有真实评价时自动跳过评价类帖子。生产环境可把 `generate_posts` 的模板文案替换为模型生成，但必须保留来源字段与人工确认状态。

```python
import csv
import json
from dataclasses import dataclass, field
from datetime import date, timedelta
from pathlib import Path


@dataclass
class AuthorProfile:
    author_name: str
    book_title: str
    niche: str
    voice: str
    excerpts: list[str]
    real_reviews: list[str] = field(default_factory=list)
    launch_date: date | None = None
    offer: str = ""


def clean_text(text: str, limit: int = 240) -> str:
    text = " ".join(text.strip().split())
    return text if len(text) <= limit else text[: limit - 1].rstrip() + "…"


def build_post(profile: AuthorProfile, kind: str, source: str, publish_on: date) -> dict:
    templates = {
        "excerpt": "《{book}》里有一句我一直放不下：{source} 这也是我写这本书时最想留给读者的部分。",
        "review": "谢谢读者的这句话：{source} 每一位认真读完的人，都是这本书继续被看见的理由。",
        "behind_scenes": "写《{book}》时，我反复改的是同一个问题：怎样把复杂的事说得简单。{source}",
        "launch": "《{book}》发售倒计时：{source} 如果你正在找一本关于{niche}的书，可以先看看简介。",
        "offer": "本周给新读者一个小入口：{source} 先读简介，合适再买，不合适也不用勉强。",
    }
    text = templates[kind].format(
        book=profile.book_title,
        niche=profile.niche,
        source=clean_text(source),
    )
    return {
        "publish_on": publish_on.isoformat(),
        "kind": kind,
        "text": clean_text(text, 280),
        "source": source,
        "status": "needs_author_review",
        "voice": profile.voice,
    }


def generate_posts(profile: AuthorProfile, start: date, days: int = 7) -> list[dict]:
    if not profile.excerpts:
        raise ValueError("at least one author-provided excerpt is required")
    posts: list[dict] = []
    excerpt_i = 0
    review_i = 0
    for offset in range(days):
        publish_on = start + timedelta(days=offset)
        slot = offset % 5
        if slot == 0:
            posts.append(build_post(profile, "excerpt", profile.excerpts[excerpt_i % len(profile.excerpts)], publish_on))
            excerpt_i += 1
        elif slot == 1 and profile.real_reviews:
            posts.append(build_post(profile, "review", profile.real_reviews[review_i % len(profile.real_reviews)], publish_on))
            review_i += 1
        elif slot == 2:
            posts.append(build_post(profile, "behind_scenes", "今天把一章重读了一遍，删掉所有只为显得聪明的话。", publish_on))
        elif slot == 3 and profile.launch_date:
            left = max((profile.launch_date - publish_on).days, 0)
            posts.append(build_post(profile, "launch", f"距离发售还有 {left} 天。", publish_on))
        elif slot == 4 and profile.offer:
            posts.append(build_post(profile, "offer", profile.offer, publish_on))
        else:
            posts.append(build_post(profile, "excerpt", profile.excerpts[excerpt_i % len(profile.excerpts)], publish_on))
            excerpt_i += 1
    return posts


def export_csv(posts: list[dict], path: Path) -> None:
    with path.open("w", newline="", encoding="utf-8") as fh:
        writer = csv.DictWriter(fh, fieldnames=["publish_on", "kind", "text", "source", "status", "voice"])
        writer.writeheader()
        writer.writerows(posts)


def main() -> None:
    profile = AuthorProfile(
        author_name="示例作者",
        book_title="慢下来的力量",
        niche="个人成长",
        voice="克制、真诚、不喊口号",
        excerpts=["真正的生活不是把日程塞满，而是知道什么值得留下。"],
        real_reviews=["读完后把手机通知关了一半，晚上终于能完整读完一章。"],
        launch_date=date(2026, 12, 20),
        offer="新书发售周电子版限时优惠，详情见简介链接。",
    )
    posts = generate_posts(profile, date(2026, 12, 3), days=7)
    assert len(posts) == 7
    assert all(p["status"] == "needs_author_review" for p in posts)
    assert any(p["kind"] == "review" for p in posts)
    out = Path("marky-author-posts.csv")
    export_csv(posts, out)
    print(json.dumps({"posts": len(posts), "csv": str(out), "first": posts[0]}, ensure_ascii=False, indent=2))


if __name__ == "__main__":
    main()
```

数据库最小表：`authors(id, name, niche, voice)`、`books(id, author_id, title, blurb, launch_date)`、`assets(id, book_id, kind, source_text, source_url, verified)`、`posts(id, book_id, publish_on, kind, text, source_asset_id, status)`。`assets.verified` 为假时不得生成评价、销量、奖项类帖子。

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
生成文案时使用下面提示词链，输出必须保留来源，不得补造事实：

```text
你是自出版作者的社媒编辑。只使用输入中的书摘、真实评价、发售日期和优惠信息。
禁止编造销量、奖项、媒体报道、读者评价和名人推荐。
语气：{voice}
书名：{book_title}
细分：{niche}
素材：{source}
任务：写一条 280 字以内的社媒帖子。先给读者一个具体画面，再自然带出书名；不要喊口号，不要用“爆款”“必读”“全网第一”。
输出 JSON：{"text":"...","source":"原素材","needs_author_review":true}
```

冷启动私信模板：

```text
你好，我在做一个只服务自出版作者的小工具：把你已有的书摘和真实读者评价，整理成一周可发布的社媒帖子。你不用先付费，我可以先用你公开的一段书摘生成 3 条预览，你看语气像不像你本人。不像就不用，不会替你发布，也不会编评价。
```

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
合规底线：不编造评价、销量、奖项与媒体背书；不使用未授权封面、插画和读者头像；不承诺涨粉或销量；自动发布前必须由作者确认；遵守各平台自动化与广告规则，广告素材不得暗示平台背书。

72 小时节拍器：第 1 天锁定一个作者细分并访谈 5 位作者；第 2 天用模块三代码生成 7 天日历并做人工审核；第 3 天招募 10 位种子作者免费试用，记录实际发布率与愿意付费人数。若 30 天内付费作者少于 10 人，先改细分、价格或素材输入方式，不扩功能。
