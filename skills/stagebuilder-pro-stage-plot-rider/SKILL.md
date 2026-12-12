---
name: "stagebuilder-pro-stage-plot-rider"
description: "专为【StageBuilder Pro 式舞台图工具】定制的生产级商业操盘 Agent 技能包。内置 100% 契合该商业原型的核心源码脚手架、工业级 Prompt、变现物料与 72 小时 MVP 落地节拍器。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: StageBuilder Pro 式舞台图工具

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 浏览器摆舞台自动出舞台图、输入表与技术骑手 PDF；免费档引流、$10/$20 月订阅加 $400 买断，复制者稳态目标月入 $400~$1,500（单一乐队细分口径）。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的现场演出文档工具全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供舞台摆位模型、输入表生成与骑手导出代码；
- 🔍 [模式 B：选品与痛点诊断]：剖析目标乐队人群骑手沟通的真实痛点；
- 🛡️ [模式 C：合规与安全防线]：设备商标避让与免费档口碑边界；
- 📈 [模式 D：商业转化与冷启动]：提供替代词对比页与乐手社群冷启物料。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
一手信源：对标 StageBuilder Pro 经 TrustMRR/Stripe 核实读数（2026-11-02：MRR $1,398、177 个订阅、近 30 天 $2,043、累计 $13,696）；BizPeel 2026-12-11 公开渠道读数 MRR 约 $1,730、189 个订阅，仅作趋势参考。官网定价免费档 1 张云端图、Pro $10/月（$100/年）、Elite $20/月（$200/年）、Lifetime $400。收入为流水非利润。

| 漏斗环节 | 务实假设 | 说明 |
| --- | --- | --- |
| 对比页与模板页月访问 | 2,000~10,000 | 承接老工具替代搜索 |
| 注册转化率 | 8%~15% | 免费档免绑卡直接画 |
| 免费转付费 | 4%~8% | 第 2 张图与品牌导出是付费点 |
| 客单价 | $10~$20/月或 $400 买断 | 年付给两个月优惠 |
| 月流失率 | 5%~9% | 演出淡季流失升高 |
| 毛利率 | 85%~92% | 扣支付与存储成本后 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
核心闭环：舞台摆位数据模型 + 输入通道自动编号 + 输入表生成 + 骑手文本导出。纯标准库实现，可直接运行；前端拖放编辑器只需读写同一份摆位数据。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""舞台图核心: 摆位模型 + 输入通道编号 + 输入表与骑手导出。"""
GEAR_INPUTS = {"vocal_mic": 1, "guitar_amp": 1, "keys_stereo": 2, "drum_kit": 8, "bass_di": 1, "playback_stereo": 2}

class StagePlot:
    def __init__(self, band, stage_width_m=10.0, stage_depth_m=6.0):
        self.band = band
        self.stage_width_m = stage_width_m
        self.stage_depth_m = stage_depth_m
        self.items = []

    def add(self, gear, label, x_m, y_m, monitor_mix=None):
        if gear not in GEAR_INPUTS:
            raise ValueError("unknown gear: " + gear)
        if not (0 <= x_m <= self.stage_width_m and 0 <= y_m <= self.stage_depth_m):
            raise ValueError("position off stage: " + label)
        self.items.append({"gear": gear, "label": label, "x": x_m, "y": y_m, "monitor": monitor_mix})
        return self

    def input_list(self):
        rows = []
        channel = 1
        for item in self.items:
            count = GEAR_INPUTS[item["gear"]]
            for i in range(count):
                suffix = "" if count == 1 else " " + str(i + 1)
                rows.append({"channel": channel, "source": item["label"] + suffix, "gear": item["gear"]})
                channel += 1
        return rows

    def monitor_mixes(self):
        mixes = {}
        for item in self.items:
            if item["monitor"]:
                mixes.setdefault(item["monitor"], []).append(item["label"])
        return mixes

    def export_rider(self):
        lines = ["TECH RIDER - " + self.band,
                 "Stage: %.1fm x %.1fm" % (self.stage_width_m, self.stage_depth_m), "", "INPUT LIST"]
        for row in self.input_list():
            lines.append("CH%02d  %s" % (row["channel"], row["source"]))
        lines.append("")
        lines.append("MONITOR MIXES")
        for mix, labels in sorted(self.monitor_mixes().items()):
            lines.append("%s: %s" % (mix, ", ".join(labels)))
        lines.append("")
        lines.append("STAGE POSITIONS (x from stage left, y from front edge, meters)")
        for item in self.items:
            lines.append("%s at (%.1f, %.1f)" % (item["label"], item["x"], item["y"]))
        return "\n".join(lines)

if __name__ == "__main__":
    plot = StagePlot("The Night Owls")
    plot.add("drum_kit", "Drums", 5.0, 4.5, monitor_mix="Mix 3")
    plot.add("bass_di", "Bass DI", 7.5, 3.0, monitor_mix="Mix 2")
    plot.add("guitar_amp", "Guitar Amp", 2.5, 3.0, monitor_mix="Mix 2")
    plot.add("keys_stereo", "Keys", 8.5, 2.0, monitor_mix="Mix 2")
    plot.add("vocal_mic", "Lead Vocal", 5.0, 1.0, monitor_mix="Mix 1")
    rider = plot.export_rider()
    print(rider)
    assert len(plot.input_list()) == 13
    assert "CH13" in rider and "Mix 1: Lead Vocal" in rider
    print("stage plot core ok")
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
### 骑手沟通与对比页文案 Prompt
```text
你是现场演出制作顾问。目标人群：{人群，如婚礼乐队}。请输出：1) 该人群给场地方发骑手时最常被追问的 5 个问题；2) 一页对比文案骨架：用幻灯片拼图 vs 专用舞台图工具，只比文档完整度与沟通次数，不贬低对手；3) 社群发帖文案 150 字，附真实骑手前后对比的讲述顺序。禁止编造用户数与收入。
```

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
合规：设备图标用通用图形，品牌名只作文字标注避商标风险；免费导出不加破坏性水印。防踩坑：演出淡旺季明显，年付折扣要能覆盖淡季流失；输入表编号规则要与音响师习惯一致，发布前找真音响师过一遍。冷启：做老牌工具替代与对比页承接搜索，在乐手社群发骑手前后对比，设备库缺失反馈 48 小时内补齐。72 小时节拍：第 1 天收骑手样本定字段，第 2 天跑通摆位到导出，第 3 天上线免费档并发出对比页。
