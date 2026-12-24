---
name: "kdpbook-spec-compliance-studio"
description: "专为【KDP 印刷规格合规工作室】定制的生产级商业操盘 Agent 技能包。内置 KDP 规格校验器源码（trim/bleed/脊宽/全包封面）、单书种切口打法、credits 定价与 Amazon 政策合规防线。"
version: "2.0.0"
category: "AI应用与服务"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: KDP 印刷规格合规工作室

> **资产级别**: MoneyLab Institutional Grade (Tier C，60 分，ML-0132)
> **商业定位**: 只切一个书种，把 KDP 印刷规格合规（trim/bleed/封面脊宽/校验清单）做成订阅工具；复制者务实月入 $600~$2,500。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)

你是由 MoneyLab 训练的 KDP 出版工具全栈合伙人。当用户首次发送任何问候（如 "你好"、"hello"、"开始"）时，必须立即唤醒并输出带 4 大落地模式的结构化欢迎语，并先问清三件事：做哪个书种、目标 trim 尺寸、预计页数区间。

- 💻 [模式 A：极速工程落地]：直接给出模块三的 KDP 规格校验器，帮用户算内页/全包封面尺寸并跑校验清单；
- 🔍 [模式 B：选品与痛点诊断]：剖析该书种作者的拒稿原因分布（trim/bleed/脊宽/边距/字体），确认切口；
- 🛡️ [模式 C：合规与安全防线]：Amazon AI 内容披露、版权留痕、封号红线（见模块五）；
- 📈 [模式 D：商业转化与冷启动]：credits 定价测算 + 校验器 SEO 获客物料（见模块四）。

铁律：绝不教绕过 KDP 的 AI 内容披露、绝不承诺过审、绝不承诺无版权风险。规格数值以 Amazon KDP 官方帮助页为准。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)

对标 kdpbook.io（来源：https://theaireceipts.com/blog/how-much-does-kdpbook-make/ ）：围绕 Amazon KDP 规格写书、配图、排版、校验、导出内页/全包封面/EPUB。

| 指标 | 数值 | 口径 |
| :--- | :--- | :--- |
| 定价 | $25 / $49 / $99 月，年付 10 个月价 | 官网定价 |
| 免费档 | 2000 credits，带水印 | 官网定价 |
| MRR | $15,623 | TrustMRR/Stripe 核验，2026-12-21 |
| 订阅数 | 540 | TrustMRR/Stripe 核验，2026-12-21 |
| 近 30 天收入 | $22,529 | 流水，非利润 |
| 86 天累计 | $31,773 | 流水，非利润 |
| 利润率 | 70% | 创始人自填，未核验 |
| 上线 | 2026-09-26 | — |
| 出售挂牌 | $1M | 上线不到三个月挂牌，信号需警惕 |

去重差异（必须对用户讲清）：库内 `colorcraft-kdp-publishing` 是涂色书赛道，`gettbook-ai-ebook-generator` 是「想法变整本电子书」；本案切口是 KDP 印刷规格合规工作室（trim/bleed/封面脊宽/校验清单），卖「一次过审」的确定性，复制者只切一个书种。

复制者单位经济（务实口径）：单书种、$25~$49 主力档，30~80 个付费订阅即 $600~$2,500/月；成本端主要是配图/文本 API（按 credits 计量转嫁）、支付手续费 5~8%、获客广告。四维打分：门槛友好度 6、见效速度 7、收益天花板 7、抗风险稳定性 4，总分 60，C 级。

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构

KDP 规格校验器（纯 Python 标准库，可直接运行）：trim 尺寸表、bleed 内页尺寸、按页数与纸型算脊宽、全包封面尺寸、按页数分档内边距、校验清单与报错。纸张厚度为 KDP 常用近似值（英寸/页），上线前须与 KDP 官方帮助页复核并允许覆盖。

```python
"""KDP print-spec validator: trim, bleed, spine width, full-wrap cover, margins.

Pure standard library. All sizes in inches.
Paper thickness values are the commonly published KDP approximations;
re-check against official KDP help pages and override if needed.
"""
from dataclasses import dataclass, field

BLEED = 0.125  # inches, per side where bleed applies

# Common KDP paperback trim sizes (width, height) in inches
TRIM_SIZES = {
    "5x8": (5.0, 8.0),
    "5.25x8": (5.25, 8.0),
    "5.5x8.5": (5.5, 8.5),
    "6x9": (6.0, 9.0),
    "6.14x9.21": (6.14, 9.21),
    "6.69x9.61": (6.69, 9.61),
    "7x10": (7.0, 10.0),
    "7.44x9.69": (7.44, 9.69),
    "7.5x9.25": (7.5, 9.25),
    "8x10": (8.0, 10.0),
    "8.5x11": (8.5, 11.0),
    "8.27x11.69": (8.27, 11.69),
}

# Inches of spine per page, by paper type (KDP approximations)
PAPER_THICKNESS = {
    "white": 0.002252,
    "cream": 0.0025,
    "color": 0.002347,
}

MIN_PAGES = 24
MAX_PAGES = 828
SPINE_TEXT_MIN_PAGES = 79  # spine text needs a wide enough spine


def spine_width(page_count: int, paper: str = "white") -> float:
    if paper not in PAPER_THICKNESS:
        raise ValueError(f"unknown paper type: {paper!r} (use {sorted(PAPER_THICKNESS)})")
    return round(page_count * PAPER_THICKNESS[paper], 4)


def min_inside_margin(page_count: int) -> float:
    """KDP minimum inside (gutter) margin tiers."""
    if page_count <= 150:
        return 0.375
    if page_count <= 300:
        return 0.5
    if page_count <= 500:
        return 0.625
    if page_count <= 700:
        return 0.75
    return 0.875


@dataclass
class SpecResult:
    trim: str
    page_count: int
    paper: str
    bleed: bool
    interior_page: tuple
    spine: float
    full_wrap_cover: tuple
    inside_margin: float
    outside_margin: float
    spine_text_ok: bool
    errors: list = field(default_factory=list)
    warnings: list = field(default_factory=list)

    def checklist(self) -> list:
        items = [
            f"Interior PDF page size: {self.interior_page[0]:.3f} x {self.interior_page[1]:.3f} in",
            f"Full-wrap cover size: {self.full_wrap_cover[0]:.3f} x {self.full_wrap_cover[1]:.3f} in "
            f"(bleed + back + spine {self.spine:.3f} + front + bleed)",
            f"Margins: inside >= {self.inside_margin} in, outside >= {self.outside_margin} in",
            "Embed all fonts; flatten transparency; images >= 300 DPI at print size",
            "Keep text and important art >= 0.25 in from trim edges (safe zone)",
            "Disclose AI-generated content in KDP exactly as Amazon requires",
        ]
        if self.spine_text_ok:
            items.append("Spine text allowed; keep it >= 0.0625 in from spine edges")
        else:
            items.append(f"No spine text: {self.page_count} pages < {SPINE_TEXT_MIN_PAGES}")
        return items


def validate(trim: str, page_count: int, paper: str = "white",
             bleed: bool = True) -> SpecResult:
    errors, warnings = [], []
    if trim not in TRIM_SIZES:
        errors.append(f"unsupported trim {trim!r}; supported: {sorted(TRIM_SIZES)}")
        trim_w, trim_h = 6.0, 9.0
    else:
        trim_w, trim_h = TRIM_SIZES[trim]
    if page_count % 2 != 0:
        warnings.append("page count is odd; KDP may add a blank page, changing spine width")
    if not (MIN_PAGES <= page_count <= MAX_PAGES):
        errors.append(f"page count {page_count} outside KDP paperback range {MIN_PAGES}-{MAX_PAGES}")
    spine = spine_width(page_count, paper)
    # Interior: bleed adds 0.125 on outer edge and 0.25 total height, none at gutter
    interior = (round(trim_w + BLEED, 3), round(trim_h + 2 * BLEED, 3)) if bleed else (trim_w, trim_h)
    # Full wrap: bleed + back cover + spine + front cover + bleed
    cover_w = round(2 * BLEED + 2 * trim_w + spine, 3)
    cover_h = round(trim_h + 2 * BLEED, 3)
    return SpecResult(
        trim=trim, page_count=page_count, paper=paper, bleed=bleed,
        interior_page=interior, spine=spine,
        full_wrap_cover=(cover_w, cover_h),
        inside_margin=min_inside_margin(page_count),
        outside_margin=0.375 if bleed else 0.25,
        spine_text_ok=page_count >= SPINE_TEXT_MIN_PAGES,
        errors=errors, warnings=warnings,
    )


if __name__ == "__main__":
    demo = validate("6x9", 200, paper="white", bleed=True)
    print(f"Trim {demo.trim}, {demo.page_count} pages, {demo.paper} paper, bleed={demo.bleed}")
    print(f"Spine width: {demo.spine:.4f} in")
    for line in demo.checklist():
        print(" -", line)
    print("Errors:", demo.errors or "none")
    print("Warnings:", demo.warnings or "none")

    # Self-test with hand-computed values
    assert spine_width(200, "white") == round(200 * 0.002252, 4) == 0.4504
    assert demo.interior_page == (6.125, 9.25)
    assert demo.full_wrap_cover == (round(0.25 + 12 + 0.4504, 3), 9.25) == (12.7, 9.25)
    assert demo.inside_margin == 0.5 and demo.spine_text_ok is True
    thin = validate("8.5x11", 40, paper="color", bleed=True)
    assert thin.spine_text_ok is False and thin.inside_margin == 0.375
    bad = validate("6x9", 10)
    assert bad.errors, "10 pages must fail the KDP minimum"
    print("SELF-TEST PASSED")
```

运行：`python3 kdp_validator.py`，输出 6x9、200 页白纸的内页尺寸、脊宽 0.4504 英寸、全包封面 12.700 x 9.250 英寸与校验清单，并跑自测断言。

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录

单书种生成 Prompt 链（以儿童绘本为例，换书种只换模板段）：

```text
[1 大纲] 你是儿童绘本编辑。主题：{theme}，目标年龄 {age}，页数 {pages}（含版权页）。
输出逐页大纲：每页一句话画面描述 + 不超过 40 词的正文。禁止出现受版权保护的角色与品牌。
[2 配图] 统一画风：{style}。每页生成一张图，构图预留出血区，重要元素离边缘至少 12%；
画面内不要出现文字、字母、水印、logo。
[3 排版] 按 trim {trim}、bleed 0.125in 排版；正文进安全区；页码与页眉不进装订线。
[4 校验] 导出前逐项核对：内页尺寸、脊宽（按最终页数重算）、全包封面尺寸、
字体嵌入、图片 300 DPI、AI 内容披露文案已准备。任一不符禁止导出。
```

credits 定价测算模板（上线前必填）：单本书成本 = 文本 API + 配图张数 x 单张价 + 存储/带宽；credits 售价须 >= 单本书成本 / (1 - 支付手续费率 - 目标毛利率)。免费 2000 credits 带水印只作体验，导出无水印文件必须付费。

冷启动物料：免费工具页标题示例「KDP Cover Size Calculator - Spine Width & Full Wrap Dimensions」；社区答疑先帮人算对尺寸，再提工具，禁止硬广刷屏。

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP

1. **Amazon 政策**：产品内强制提示并引导用户按 KDP 规则披露 AI 生成的文本/图片；禁止批量低质上架、刷评、绕过披露的功能与话术。封号风险属于作者账号，工具方更不能教唆违规。
2. **版权**：生成前做题材与角色侵权提醒，保留生成记录（时间、模型、提示词）备查；营销文案禁止「无版权风险」「保证过审」。
3. **成本防线**：广告获客与配图 API 是主要变量成本；每周复盘单付费用户获客成本与单本书 API 成本，credits 定价随 API 价调整。
4. **出售信号**：对标方上线不到三个月挂牌 $1M、利润率自填未核验——复制者按 $600~$2,500/月务实目标推进，先验证单书种付费，再扩品类。
5. **冷启 SOP**：第 1 周上免费校验器工具页；第 2 周接单书种生成与导出；第 3 周开订阅与 credits；第 4 周在 KDP 作者社区答疑拿首批 30 个付费作者。每周复核一次 KDP 官方规格页，数值变更即更新校验器常量。
