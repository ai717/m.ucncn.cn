---
name: "vectosolve-craft-vector-converter"
description: "专为【VectoSolve 式手工卖家矢量转换工具】定制的生产级商业操盘 Agent 技能包。内置 100% 契合该商业原型的核心源码脚手架、工业级 Prompt、变现物料与 72 小时 MVP 落地节拍器。"
version: "2.0.0"
category: "跨境与电商"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: VectoSolve 式手工卖家矢量转换工具

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 给 Cricut、激光雕刻与刺绣小卖家把位图转成机器可读的分层 SVG，按转换量收费；复制者稳态目标月入 $600~$1,800（单类机器口径）。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的手工电商工具全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供位图转分层 SVG 的核心流水线代码与额度计费实现；
- 🔍 [模式 B：选品与痛点诊断]：剖析目标机型用户描图失败的真实样本与刚需；
- 🛡️ [模式 C：合规与安全防线]：图案版权责任划分、商用授权条款与防薅额度规则；
- 📈 [模式 D：商业转化与冷启动]：提供机型长尾落地页结构与卖家社群发帖物料。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
一手信源：对标 VectoSolve 官网定价页与 TrustMRR/Stripe 核实读数（2026-11-24：MRR $1,617、262 个订阅、近 30 天收入 $2,669、累计约 $24,020）。定价为单文件 $6.99、Starter $7.99/月 25 次、Pro $14.99/月 100 次、年付 $49/$129，免费水印预览、失败退额度。

| 漏斗环节 | 务实假设 | 说明 |
| --- | --- | --- |
| 机型长尾页月访问 | 3,000~10,000 | 单机型加材料组合页矩阵 |
| 预览转化率 | 15%~25% | 免注册预览是关键摩擦点 |
| 付费转化率 | 2%~4% | 单文件买断承接偶发需求 |
| 客单价 | $6.99 单次 / $7.99~$14.99 订阅 | 订阅额度约 $0.15~$0.32/文件 |
| 单文件后端成本 | 约 $0.01~$0.05 | 矢量化接口或自研描图算力 |
| 月流失率 | 8%~12% | 卖家出货有季节性 |
| 毛利率 | 75%~90% | 扣支付手续费与接口成本后 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
核心流水线：颜色量化到上限、按颜色分层、行程合并成矩形路径、输出一色一层的可切 SVG，并带额度计价。纯标准库实现，可直接运行。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""位图转分层 SVG 核心流水线: 颜色量化 + 行程合并 + 一色一层导出 + 额度计价。"""
from collections import Counter

PLANS = {
    "single": {"price": 6.99, "conversions": 1},
    "starter": {"price": 7.99, "conversions": 25},
    "pro": {"price": 14.99, "conversions": 100},
}

def quantize(pixels, max_colors=4):
    """pixels: list[list[(r,g,b)]]; 返回量化后的像素矩阵与颜色表。"""
    flat = [px for row in pixels for px in row]
    counts = Counter(flat)
    palette = [c for c, _ in counts.most_common(max_colors)]
    def nearest(px):
        return min(palette, key=lambda c: sum((a - b) ** 2 for a, b in zip(px, c)))
    return [[nearest(px) for px in row] for row in pixels], palette

def trace_layers(pixels):
    """按颜色做水平行程合并, 返回 {color: [(x, y, w, 1), ...]}。"""
    layers = {}
    for y, row in enumerate(pixels):
        x = 0
        while x < len(row):
            color = row[x]
            start = x
            while x < len(row) and row[x] == color:
                x += 1
            layers.setdefault(color, []).append((start, y, x - start, 1))
    return layers

def to_svg(pixels, scale=10):
    """输出一色一层的 SVG, 每层对应一张乙烯基贴膜。"""
    height = len(pixels)
    width = len(pixels[0]) if height else 0
    layers = trace_layers(pixels)
    parts = [f'<svg xmlns="http://www.w3.org/2000/svg" width="{width*scale}" height="{height*scale}">']
    for i, (color, rects) in enumerate(sorted(layers.items())):
        hex_color = "#%02x%02x%02x" % color
        parts.append(f'<g id="layer-{i}" fill="{hex_color}">')
        for (x, y, w, h) in rects:
            parts.append(f'<rect x="{x*scale}" y="{y*scale}" width="{w*scale}" height="{h*scale}"/>')
        parts.append("</g>")
    parts.append("</svg>")
    return "\n".join(parts), layers

def cost_per_file(plan_name):
    plan = PLANS[plan_name]
    return round(plan["price"] / plan["conversions"], 4)

def convert(pixels, max_colors=4):
    q_pixels, palette = quantize(pixels, max_colors=max_colors)
    svg, layers = to_svg(q_pixels)
    return {"svg": svg, "palette": palette, "layer_count": len(layers)}

if __name__ == "__main__":
    red, green, blue, white = (220, 30, 30), (30, 180, 60), (40, 80, 220), (255, 255, 255)
    demo = [
        [red, red, white, white],
        [red, red, white, blue],
        [white, green, green, blue],
    ]
    result = convert(demo, max_colors=4)
    assert result["layer_count"] == 4, result["layer_count"]
    assert result["svg"].count("<g id=") == 4
    assert cost_per_file("starter") == 0.3196
    assert cost_per_file("pro") == 0.1499
    print("OK layers:", result["layer_count"], "palette:", result["palette"])
    print(result["svg"][:200])
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
机型落地页生成 Prompt（每机型一份，禁止只换机型名充数）：

```text
你是手工电商 SEO 编辑。为【机型名】写一页转换工具落地页，要求：
1. 标题包含机型名与目标材料（如乙烯基、亚克力、刺绣布）；
2. 正文写清该机型读 SVG 的具体限制：颜色层数上限、最小线宽、软件导入步骤；
3. 给一个真实失败案例：免费描图出的碎线条进该机型软件后要清理多久；
4. 定价区写明单文件价、订阅额度与失败退额度规则；
5. 禁止承诺转换质量适用于照片类复杂图，须提示先免费预览确认。
```

卖家社群冷启帖模板：贴一张客户 JPG 原图与转换后分层预览图，写明机型、材料、耗时对比，文末只留免费预览入口，不留购买链接。

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
- 版权：上传页与条款明示用户须自备图案商用权利，平台只做格式转换；收到侵权投诉 48 小时内下架并封存记录。
- 质量预期：复杂照片描图天然有限，免费水印预览必须先于付费展示，失败自动退额度并写入账本。
- 防薅：免费预览每日限次，订阅额度设月上限与单文件大小上限，异常批量账号人工复核。
- 冷启：先做 10 个机型加材料组合页，逐页用真实样本图填充；在目标机型卖家社群发前后对比帖，收集失败样本每周迭代描图参数；首批 30 名付费卖家达成后再扩第二类机器。
