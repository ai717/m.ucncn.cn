---
name: "laper-ai-screenwriting-studio"
description: "专为【Laper 式职业编剧 AI 写作台：剧本格式、结构诊断与制片分解订阅】定制的生产级商业操盘 Agent 技能包。内置 100% 契合该商业原型的核心源码脚手架、工业级 Prompt、变现物料与 72 小时 MVP 落地节拍器。"
version: "2.0.0"
category: "AI应用与服务"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: Laper 式职业编剧 AI 写作台：剧本格式、结构诊断与制片分解订阅

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 给职业编剧、导演与分镜师把剧本自动排成行业标准格式，并做结构诊断与制片分解，收订阅费。对标 Laper 经 TrustMRR/Stripe 核实 2026-12-03 MRR 46,000 美元、1,400 个订阅、近 30 天收入 50,000 美元、累计收入 251,000 美元；复制者务实目标为单一编剧细分月入 1,500~4,000 美元。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的该领域全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供该项目核心代码或架构脚手架；
- 🔍 [模式 B：选品与痛点诊断]：剖析该细分领域 2~3 星真实差评与刚需；
- 🛡️ [模式 C：合规与安全防线]：平台规则、接口风控与防封免拒声明；
- 📈 [模式 D：商业转化与冷启动]：提供 1 份针对目标客户的即用破冰成交物料。

唤醒后先问清四件事再动手：目标细分是电影长片、电视剧集、短剧还是分镜师；现在用什么工具交付（Final Draft、WriterDuet 还是 Word）；交付格式要求是 PDF、FDX 还是纯文本；主要服务哪个语言市场。没有真实交付标准时不做功能，先访谈再开发。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
一手核实要点：The AI Receipts 引用 TrustMRR 经 Stripe 核实的数据，Laper 2026-12-03 MRR 46,000 美元、1,400 个订阅、近 30 天收入 50,000 美元、累计收入 251,000 美元；MRR 曾于 2026-11-12 达 54,000 美元峰值（1,600 订阅）后回落。官网现行定价（2026-12-04 核实）：免费版 + Pro 20 美元/月、Plus 60 美元/月、Max 100 美元/月、Ultra 400 美元/月，年付 192/576/960/3,840 美元。团队 2~5 人、香港、未融资；业务自 2026-08-17 起在 TrustMRR 以 147 万美元挂牌出售。收入是流水不是利润，复制者不得把对标流水当承诺。

| 漏斗环节 | 复制者务实假设 | 说明 |
| --- | ---: | --- |
| 目标触达 | 1,500 人/月 | 对比页 SEO、编剧社区与 X |
| 免费激活 | 10% | 免费编辑器导入第一个剧本 |
| 付费转化 | 4%（激活用户） | 约 6 人/月新增付费 |
| 客单价 | 20~60 美元/月 | 混合 ARPU 约 32 美元 |
| 月流失 | 7% | 项目间歇期流失更高 |
| 稳态付费用户 | 60~110 人 | 单一细分先验证，不贪大盘 |
| 稳态月收入 | 1,500~4,000 美元 | 模型成本随诊断量走，毛利另算 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
下面代码可直接运行：把 Fountain 风格纯文本剧本解析成类型化元素（场景、动作、角色、对白、括号、转场），渲染成行业风格的纯文本格式稿并分页，同时派生制片分解（场景清单、地点、出场角色、幕比例）与复制者稳态订阅测算。生产环境可把解析层接到 Web 编辑器与模型诊断，但必须保留类型化节点结构，诊断只能引用节点范围，不得整稿改写作者声音。

```python
"""Screenplay formatter + breakdown tool (stdlib only).

Parses a Fountain-style plain-text screenplay into typed elements,
renders industry-style formatted text, paginates it, and derives a
production breakdown (scenes, characters, locations, act ratios).
Run without arguments to see the built-in demo.
"""

import json
import re
import sys
import textwrap
from dataclasses import dataclass, field

SCENE_RE = re.compile(r"^(INT\.|EXT\.|INT/EXT\.|I/E\.)\s+(.+)$", re.IGNORECASE)
TRANSITION_RE = re.compile(r"^[A-Z][A-Z ]*TO:$")
CHARACTER_RE = re.compile(r"^[A-Z][A-Z0-9 .'-]{1,30}(\s*\(.*\))?$")
LINES_PER_PAGE = 55


@dataclass
class Element:
    kind: str  # scene, action, character, dialogue, parenthetical, transition
    text: str


@dataclass
class Scene:
    number: int
    heading: str
    setting: str
    location: str
    time_of_day: str
    characters: list = field(default_factory=list)
    dialogue_blocks: int = 0
    start_index: int = 0


def _is_character_cue(lines, i):
    line = lines[i].strip()
    if not CHARACTER_RE.match(line):
        return False
    if SCENE_RE.match(line) or TRANSITION_RE.match(line):
        return False
    return i + 1 < len(lines) and bool(lines[i + 1].strip())


def parse_screenplay(text):
    """Split raw text into typed elements, merging wrapped lines."""
    lines = [ln.rstrip() for ln in text.strip().splitlines()]
    elements = []
    i = 0
    while i < len(lines):
        line = lines[i].strip()
        if not line:
            i += 1
            continue
        if SCENE_RE.match(line):
            elements.append(Element("scene", line.upper()))
            i += 1
            continue
        if TRANSITION_RE.match(line):
            elements.append(Element("transition", line))
            i += 1
            continue
        if _is_character_cue(lines, i):
            elements.append(Element("character", line))
            i += 1
            dialogue_parts = []
            while i < len(lines) and lines[i].strip():
                nxt = lines[i].strip()
                if nxt.startswith("(") and nxt.endswith(")"):
                    if dialogue_parts:
                        elements.append(Element("dialogue", " ".join(dialogue_parts)))
                        dialogue_parts = []
                    elements.append(Element("parenthetical", nxt))
                else:
                    dialogue_parts.append(nxt)
                i += 1
            if dialogue_parts:
                elements.append(Element("dialogue", " ".join(dialogue_parts)))
            continue
        action_parts = [line]
        i += 1
        while i < len(lines) and lines[i].strip():
            nxt = lines[i].strip()
            if SCENE_RE.match(nxt) or TRANSITION_RE.match(nxt) or _is_character_cue(lines, i):
                break
            action_parts.append(nxt)
            i += 1
        elements.append(Element("action", " ".join(action_parts)))
    return elements


def format_elements(elements):
    """Render elements as plain-text screenplay pages. Returns page list."""
    rendered = []
    for el in elements:
        if el.kind == "scene":
            rendered.append(el.text)
        elif el.kind == "character":
            rendered.append(" " * 22 + el.text)
        elif el.kind == "parenthetical":
            rendered.append(" " * 16 + el.text)
        elif el.kind == "dialogue":
            for chunk in textwrap.wrap(el.text, width=34):
                rendered.append(" " * 10 + chunk)
        elif el.kind == "transition":
            rendered.append(el.text.rjust(60))
        else:
            rendered.extend(textwrap.wrap(el.text, width=60))
        rendered.append("")
    pages = []
    for start in range(0, len(rendered), LINES_PER_PAGE):
        pages.append(rendered[start:start + LINES_PER_PAGE])
    return pages or [[]]


def build_breakdown(elements, pages):
    """Derive scenes, characters, locations and act ratios."""
    scenes = []
    current = None
    for idx, el in enumerate(elements):
        if el.kind == "scene":
            m = SCENE_RE.match(el.text)
            rest = m.group(2) if m else el.text
            parts = [p.strip() for p in rest.split(" - ")]
            current = Scene(
                number=len(scenes) + 1,
                heading=el.text,
                setting=m.group(1).upper() if m else "",
                location=parts[0] if parts else "",
                time_of_day=parts[-1] if len(parts) > 1 else "",
                start_index=idx,
            )
            scenes.append(current)
        elif el.kind == "character" and current is not None:
            name = re.sub(r"\s*\(.*\)$", "", el.text).strip()
            if name not in current.characters:
                current.characters.append(name)
        elif el.kind == "dialogue" and current is not None:
            current.dialogue_blocks += 1
    total_pages = len(pages)
    total_elements = max(len(elements), 1)
    acts = {"act_1": 0, "act_2": 0, "act_3": 0}
    for sc in scenes:
        ratio = sc.start_index / total_elements
        if ratio < 0.25:
            acts["act_1"] += 1
        elif ratio < 0.75:
            acts["act_2"] += 1
        else:
            acts["act_3"] += 1
    speakers = {}
    for el in elements:
        if el.kind == "character":
            name = re.sub(r"\s*\(.*\)$", "", el.text).strip()
            speakers[name] = speakers.get(name, 0) + 1
    return {
        "pages": total_pages,
        "estimated_runtime_minutes": total_pages,  # 1 page ~= 1 minute
        "scene_count": len(scenes),
        "scenes": [
            {
                "number": s.number,
                "heading": s.heading,
                "location": s.location,
                "time_of_day": s.time_of_day,
                "characters": s.characters,
                "dialogue_blocks": s.dialogue_blocks,
            }
            for s in scenes
        ],
        "speaking_roles": speakers,
        "locations": sorted({s.location for s in scenes if s.location}),
        "scenes_per_act": acts,
    }


def steady_state_subs(new_paid_per_month, monthly_churn):
    """Subscribers at equilibrium: inflow / churn."""
    if monthly_churn <= 0:
        raise ValueError("churn must be positive")
    return round(new_paid_per_month / monthly_churn)


def projected_mrr(new_paid_per_month, monthly_churn, arpu):
    return round(steady_state_subs(new_paid_per_month, monthly_churn) * arpu)


SAMPLE = """INT. WRITERS ROOM - DAY

A long table. Index cards cover one wall. MAYA (40s) stares at a
blank page on her laptop while JONAH paces.

MAYA
The midpoint still does not turn. She
needs a reason to stay in the room.

JONAH
(beat)
Give her the letter. She reads it,
she cannot leave.

EXT. STUDIO LOT - NIGHT

Rain. Maya crosses the lot with the letter in her coat pocket,
heading for the stage door.

MAYA
Then act two starts tonight.

CUT TO:
"""


def main(argv):
    if len(argv) > 1:
        with open(argv[1], "r", encoding="utf-8") as fh:
            text = fh.read()
    else:
        text = SAMPLE
    elements = parse_screenplay(text)
    pages = format_elements(elements)
    breakdown = build_breakdown(elements, pages)
    print("=== FORMATTED PAGE 1 ===")
    print("\n".join(pages[0]))
    print("=== BREAKDOWN ===")
    print(json.dumps(breakdown, indent=2, ensure_ascii=False))
    print("=== REPLICATOR ECONOMICS CHECK ===")
    print("steady subs (6 new/mo, 7% churn):", steady_state_subs(6, 0.07))
    print("projected MRR at $32 ARPU:", projected_mrr(6, 0.07, 32))
    return 0


if __name__ == "__main__":
    raise SystemExit(main(sys.argv))
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
诊断链分三步，每步只读结构化节点范围，输出可逐条接受或拒绝的修改建议，绝不直接改写对白：

**Prompt A（结构地图）**：输入场景清单与各场景页码位置。任务：按幕比例标出结构转折点与节奏停滞段，逐场给出优先级排序的诊断意见（结构、动机、节奏、场景级问题），每条意见必须引用场景标题作为证据。禁止生成新对白。

**Prompt B（人物声音审计）**：输入每个角色的对白样本。任务：标出声音不一致的台词（用词、句长、口头禅漂移），给出原文例证与不一致原因，只提问题不给改写稿。

**Prompt C（改稿计划）**：输入 A、B 的诊断结果。任务：把意见拆成范围明确的修改任务清单，每项标注涉及场景、预期效果与风险，作者逐项接受或拒绝后才进入编辑器。

冷启动物料要点：与 Final Draft、WriterDuet 的对比页逐项写清价格、格式兼容与 AI 范围并标注核实日期；社区帖先亮明开发者身份，邀请编剧拿一页真实稿件免费试诊断，采用率比注册数更重要。

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
合规红线：用户剧本是其知识产权，默认不用于训练、不公开展示、删除即彻底删除；不得宣称未经实测的 FDX 兼容；不得把 AI 代写包装成作者原创，产品须支持作者标注 AI 使用情况并在导出时附说明；对比页只写可核验事实，不贬损竞品。

冷启动 SOP：先访谈 10 位目标细分编剧确认交付标准；用模块三代码在一周内做出导入、排版与分解报告的 MVP；招募 10 位种子编剧导入真实稿件，记录诊断意见的实际采用率；小额投放只投单一细分。止损线：30 天内付费用户不足 10 人，停止扩功能，复盘细分与价格后再决定是否继续。
