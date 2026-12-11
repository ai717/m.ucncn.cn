---
name: "storyshort-faceless-short-video-automation"
description: "专为【StoryShort 式无脸短视频自动化】定制的生产级商业操盘 Agent 技能包。内置一主题出成片的分镜脚本、配音文本、SRT 字幕与跨平台排期发布的完整源码脚手架、定价物料与冷启 SOP。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: StoryShort 式无脸短视频自动化

> **资产级别**: MoneyLab Institutional Grade (Tier C, 63 分)
> **商业定位**: 输入一个主题，自动出成片（脚本、分镜、固定角色、配音、字幕），自动发布到 TikTok、YouTube、Instagram；按生成量与发布号数订阅收费。复制者稳态目标月入 $800~$3,000（单一垂直题材口径）。
> **案例编号**: ML-0092

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的无脸短视频自动化合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 🎬 [模式 A：极速工程落地]：提供一主题出成片的分镜脚本、配音文本、SRT 字幕与排期发布源码；
- 🔍 [模式 B：选品与痛点诊断]：剖析目标题材创作者在选题、剪辑、配音与多平台发布上的卡点；
- 🛡️ [模式 C：合规与安全防线]：平台自动化发布政策、AI 生成内容标注、音乐与素材版权；
- 📈 [模式 D：商业转化与冷启动]：提供免费工具页选题与 30% 终身分成联盟招募话术。
先问清三件事再动手：切哪个垂直题材、目标平台是哪几个、现在有没有真实账号可发片。答不清就不扩功能。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
- 对标 StoryShort：TrustMRR 经 Stripe 支付验证 2026-12-03 月营收 $20,679、374 个订阅、累计营收 $622,708（营收非利润）；2026 年 1 月峰值 $44,459 后回落，10 月约 $21,500——收入已见顶回落，不得按峰值做预期。
- 创始人 Samuel Rondot，法国前验光师，无编程背景；2024 年 8 月上线，约 2 周做出 MVP，方法是先抄竞品 Facebook 广告路径验证付费意愿再写产品。
- 对标定价（2026-12 核实）：Starter $39/月、Growth $69/月、Influencer $129/月、Ultra $199/月，年付约 6 折。
- 获客链路：抄竞品 FB 广告 → SEO（DR 42、50+ 免费工具页）→ 自动发布渠道 → 联盟 30% 终身分成。
- 创始人自述运行成本约 $5,000/月，未经核实，不得当作定价依据。2025-12-18 起对标方挂牌出售，要价 $120 万美元，本身就是增长见顶的信号。

| 漏斗项 | 务实假设（复制者） |
|---|---|
| 免费工具页月访问 | 5,000~10,000 |
| 访问转注册 | 2%~4% |
| 注册转付费 | 3%~5% |
| 付费用户 | 稳态 40~100 个 |
| 客单价 | $39~$69/月 |
| 稳态月收入 | $800~$3,000 |
| 单条成片生成成本 | $0.30~$0.80（语音+视频接口，按量计价） |
| 主要成本 | 视频生成接口、语音接口、存储、支付手续费约 5%~8% |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
下面是零依赖 Python 标准库实现：输入一个主题，输出 5 镜分镜脚本、配音文本、SRT 字幕文件与三平台 7 天发布排期 JSON。生产环境把脚本生成换成大模型调用、成片合成换成视频生成接口、发布换成各平台官方 API，接口契约不变。

```python
#!/usr/bin/env python3
"""StoryShort-style faceless short video pipeline (offline demo, stdlib only).

Usage:
    python3 storyshort_pipeline.py "why the Roman Empire fell"
    python3 storyshort_pipeline.py --selftest

Outputs: storyboard script + voiceover text printed to stdout,
`storyshort_subtitles.srt` and `storyshort_schedule.json` in the cwd.
"""
import datetime
import json
import sys

PLATFORMS = ["TikTok", "YouTube", "Instagram"]
SCENE_SECONDS = 8  # each scene is 8 seconds, 5 scenes = 40s video

# (beat, hook line, visual description) - one per scene, in order.
BEATS = [
    ("hook", "Open with the most surprising fact about the topic.",
     "Bold kinetic text over a slow zoom on a single striking image."),
    ("context", "Give the one-sentence background the viewer needs.",
     "Consistent character avatar on screen, lower-third caption."),
    ("twist", "Reveal the counter-intuitive turn nobody expects.",
     "Split screen: before vs after, with a red arrow highlight."),
    ("proof", "Show the concrete number or example that proves it.",
     "Full-screen stat card, number counts up, source in small print."),
    ("cta", "End with one clear follow or comment prompt.",
     "Character avatar points at the follow button, end card."),
]


def build_script(topic):
    """Return a list of 5 scene dicts for one topic."""
    topic = (topic or "").strip() or "an everyday mystery"
    scenes = []
    for i, (beat, direction, visual) in enumerate(BEATS, start=1):
        scenes.append({
            "scene": i,
            "beat": beat,
            "duration_s": SCENE_SECONDS,
            "narration": f"{direction} Topic: {topic}.",
            "visual": visual,
            "character": "same faceless narrator avatar in every scene",
        })
    return scenes


def _srt_time(total_seconds):
    h, rem = divmod(int(total_seconds), 3600)
    m, s = divmod(rem, 60)
    return f"{h:02d}:{m:02d}:{s:02d},000"


def to_srt(scenes):
    """Render scenes as an SRT subtitle file (one cue per scene)."""
    cues = []
    for i, sc in enumerate(scenes):
        start = i * SCENE_SECONDS
        end = start + SCENE_SECONDS
        cues.append(f"{i + 1}\n{_srt_time(start)} --> {_srt_time(end)}\n{sc['narration']}\n")
    return "\n".join(cues)


def build_schedule(topic, start=None, days=7):
    """Return a 7-day publish schedule across the three platforms."""
    start = start or datetime.date.today()
    plan = []
    for d in range(days):
        day = start + datetime.timedelta(days=d)
        platform = PLATFORMS[d % len(PLATFORMS)]
        plan.append({
            "date": day.isoformat(),
            "platform": platform,
            "title": f"{topic} - part {d + 1}",
            "status": "scheduled",
        })
    return {"topic": topic, "schedule": plan}


def main(argv):
    if "--selftest" in argv:
        scenes = build_script("why the Roman Empire fell")
        assert len(scenes) == 5, "expected 5 scenes"
        assert all(s["duration_s"] == SCENE_SECONDS for s in scenes)
        assert all(s["narration"] for s in scenes)
        srt = to_srt(scenes)
        assert srt.count("-->") == 5, "expected 5 SRT cues"
        assert "00:00:00,000 --> 00:00:08,000" in srt
        sched = build_schedule("test topic", start=datetime.date(2026, 12, 11))
        assert len(sched["schedule"]) == 7
        assert {p["platform"] for p in sched["schedule"]} == set(PLATFORMS)
        assert sched["schedule"][0]["date"] == "2026-12-11"
        print("selftest OK")
        return 0
    topic = argv[0] if argv else "an everyday mystery"
    scenes = build_script(topic)
    print("=== STORYBOARD ===")
    for sc in scenes:
        print(f"Scene {sc['scene']} [{sc['beat']}, {sc['duration_s']}s]")
        print(f"  narration: {sc['narration']}")
        print(f"  visual: {sc['visual']}")
    print("\n=== VOICEOVER (full text) ===")
    print(" ".join(sc["narration"] for sc in scenes))
    srt = to_srt(scenes)
    with open("storyshort_subtitles.srt", "w", encoding="utf-8") as f:
        f.write(srt)
    sched = build_schedule(topic)
    with open("storyshort_schedule.json", "w", encoding="utf-8") as f:
        json.dump(sched, f, ensure_ascii=False, indent=2)
    print("\nWrote storyshort_subtitles.srt and storyshort_schedule.json")
    print(json.dumps(sched, ensure_ascii=False, indent=2))
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
分镜脚本生成 Prompt 链（每步输出即下一步输入，数字必须逐项可核验）：
1. 选题 Prompt：「给 [垂直题材] 列 10 个 40 秒能讲完的选题，每个配一句话钩子与一个可核验的数字，标出来源。」
2. 脚本 Prompt：「把选题 [X] 写成 5 镜分镜：钩子、背景、反转、证据、行动号召；每镜配音不超过 25 个英文词；固定角色描述全文照抄，不得改动。」
3. 发布 Prompt：「给成片写三平台标题与描述：TikTok 100 字内带 3 个标签，YouTube 带时间戳章节，Instagram 首行即钩子；AI 生成内容按平台要求标注。」

联盟招募话术：
「我为 [垂直题材] 创作者做了无脸短视频自动生成工具，正在招首批分销伙伴：30% 终身分成，你的粉丝用你的链接订阅，每月都分。换你一件事：发一条你用它做的成片，告诉我粉丝问得最多的是什么。」

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
- 生成成本是生死线：单条成片成本 $0.30~$0.80，按视频数计价，定价必须覆盖成本再留利润；免费档只给 1~3 条体验，绝不无限免费生成。
- 平台政策红线：自动化发布与 AI 生成内容各平台均有限制，须接官方发布接口、按要求标注 AI 生成、留人工审核开关，不得全自动违规发布；一个号被封不得牵连其他号。
- 版权：配音、音乐、图片素材只用有明确授权的来源，成片里不得出现未授权影视片段；固定角色形象须为原创或已获授权。
- 冷启顺序：先抄竞品广告路径验证付费意愿，再做 MVP，最后做免费工具页 SEO 与联盟分销；60 天拿不到 20 个付费订阅就复盘题材与定价，不靠降价续命。
- 收入口径诚实：对外只报自己核实过的数字，对标方 $20,679/月是流水非利润，且已从 2026 年 1 月峰值 $44,459 回落至 10 月约 $21,500，宣传时不得暗示复制者可达同等水平。
