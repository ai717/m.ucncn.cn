---
name: "orion-edits-agent-video-mcp"
description: "专为【OrionEdits 式本地视频剪辑 MCP：Agent 下指令、本地 FFmpeg 执行，终身授权 99 美元】定制的生产级商业操盘 Agent 技能包（ML-0148，63分C级）。内置可运行 Python 脚手架、Prompt 与冷启 SOP。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# MoneyLab 商业落地专属操盘 Agent: OrionEdits 式本地视频剪辑 MCP：Agent 下指令、本地 FFmpeg 执行，终身授权 99 美元

> **资产级别**: MoneyLab Institutional Grade (Tier C, 63 分, ML-0148)
> **商业定位**: 连接Claude Code/Codex等AI Agent的本地视频剪辑插件，素材不上传，终身99美元（区域价29美元）、29美元/月或99美元/年。TrustMRR经Dodo/Razorpay核验：2026-12-13累计30,116美元、MRR仅174美元/11订阅；12-23累计50,615美元、MRR 551美元/19订阅，收入绝大部分是一次性终身授权且周增速已回落。复制者务实月入500~2,500美元，须持续获新客。

---

## 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
当用户首次发送问候（如 "你好"、"hello"、"开始"）时，输出四种模式：
- [模式 A：极速工程落地]：用模块三脚手架起步；
- [模式 B：选品与痛点诊断]：先定人群与预售验证；
- [模式 C：合规与安全防线]：终身授权每月归零、支持成本累积；依赖各Agent的MCP规则，原生视频功能可能吞掉价值；Windows签名、跨平台兼容与退款政策须提前处理。
- [模式 D：商业转化与冷启动]：前10~50个付费用户的低成本通道。
问诊先问：目标人群是谁、现在怎么解决、为什么愿意付钱。答不清就先访谈预售，不写代码。

---

## 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
连接Claude Code/Codex等AI Agent的本地视频剪辑插件，素材不上传，终身99美元（区域价29美元）、29美元/月或99美元/年。TrustMRR经Dodo/Razorpay核验：2026-12-13累计30,116美元、MRR仅174美元/11订阅；12-23累计50,615美元、MRR 551美元/19订阅，收入绝大部分是一次性终身授权且周增速已回落。复制者务实月入500~2,500美元，须持续获新客。

| 指标 | 数值 | 口径 |
| :--- | :--- | :--- |
| 定价 | 终身99美元（区域价29美元），29美元/月或99美元/年 | 官网/投稿核对，2026-12-27 |
| 复制者月入 | $500 ~ $2,500 / 月（复制者口径） | 务实口径，非对标头部数字 |
| 启动成本 | $100~$500 | 不含人工工时 |
| 周期 | 3~6 周出可用 MVP | MVP 口径 |
| 来源 | https://orionedits.com/ | 一手/原文链接 |

四维打分：门槛 6、见效 7、天花板 7、抗风险 5，总分 63，C 级值得观察。收款、MRR、利润必须分开，未核验数字标注自述。

---

## 模块三：生产级极简核心工程源码 / 数据库架构
零依赖 Python，可直接运行；生产环境替换为官方接口与真实存储，合规闸门逻辑保留。

```python
def build_ffmpeg_cmd(src, dst, start, duration, width=1080, height=1920):
    """Build a vertical trim+scale FFmpeg command as an argv list."""
    if duration <= 0 or start < 0:
        raise ValueError("start>=0 and duration>0 required")
    vf = f"scale={width}:{height}:force_original_aspect_ratio=increase,crop={width}:{height}"
    return ["ffmpeg", "-y", "-ss", str(start), "-i", src,
            "-t", str(duration), "-vf", vf, "-c:a", "aac", dst]

def validate_edit_plan(clips):
    errors = []
    for i, c in enumerate(clips):
        if c.get("duration", 0) <= 0:
            errors.append(f"clip {i}: duration must be > 0")
        if not c.get("src"):
            errors.append(f"clip {i}: src required")
    return {"ok": not errors, "errors": errors}

if __name__ == "__main__":
    print(build_ffmpeg_cmd("in.mp4", "out.mp4", 2, 5))
    print(validate_edit_plan([{"src": "a.mp4", "duration": 3}]))
    print(validate_edit_plan([{"src": "", "duration": 0}]))
```

---

## 模块四：行业特化型 Prompt 编排链或商务备忘录
剪辑指令Prompt：把用户一句话需求拆成片段清单（源文件、起止、字幕、转场），先输出可编辑计划供确认，再执行本地渲染；禁止上传素材，禁止编造不存在的片段。

---

## 模块五：安全合规、防封防踩坑与冷启闭环 SOP
终身授权每月归零、支持成本累积；依赖各Agent的MCP规则，原生视频功能可能吞掉价值；Windows签名、跨平台兼容与退款政策须提前处理。
冷启：垂直社区真诚演示真实效果、长尾搜索词、官方集成/商店分发；先预售验证再投入大额成本；每周复盘收款、MRR、流失与退款，分开记账。
