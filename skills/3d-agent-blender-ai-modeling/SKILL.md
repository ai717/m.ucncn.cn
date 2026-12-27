---
name: "3d-agent-blender-ai-modeling"
description: "专为【3D-Agent 式专业软件内 AI 助手】定制的生产级商业操盘 Agent 技能包。内置 100% 契合该商业原型的核心源码脚手架、工业级 Prompt、变现物料与 72 小时 MVP 落地节拍器。"
version: "2.0.0"
category: "AI应用与服务"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: 3D-Agent 式专业软件内 AI 助手

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 住进 Blender 分步建可编辑模型的 AI 助手，按提示词额度 $14~$99/月，复制者换宿主软件稳态目标月入 $800~$3,000。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的该领域全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供步数/额度预算与可撤销操作日志核心代码；
- 🔍 [模式 B：选品与痛点诊断]：剖析死网格导出与重拓扑的真实成本；
- 🛡️ [模式 C：合规与安全防线]：脚本执行安全、工程备份与授权；
- 📈 [模式 D：商业转化与冷启动]：社区实测录像与工程文件冷启。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
一手信源：TrustMRR/Stripe 同步（2026-12-20）MRR $6,639、约 240 个订阅、近 30 天 $6,437、累计 $41,916，2026-12-24 读数 MRR 约 $6,700；官网定价（2026-12 核实）自带账号 $14/月、Basic $29（100 次）、Pro $39（200 次）、Ultra $99（800 次），年付省 23%~34%。流水非利润，模型成本未公开。

| 漏斗环节 | 务实假设 | 说明 |
| --- | --- | --- |
| 社区月触达 | 2,000~10,000 | 实测录像与工程文件 |
| 试用转付费 | 5%~12% | 用自己工程试 |
| 客单价 | $14~$99/月 | 均值约 $28 |
| 月流失率 | 4%~8% | 质量不稳时更高 |
| 毛利率 | 50%~75% | 扣模型成本后, 步数预算是命门 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
核心闭环：执行前报价（步数乘思考深度）、额度校验、分步执行留可撤销日志。纯标准库可直接运行；接真实产品时把 scene 字典换宿主脚本接口的真实场景操作、每步前自动备份工程。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""专业软件内 AI 助手核心: 任务步数/额度预算 + 可撤销操作日志。纯标准库。
接真实产品时把 apply_op 换成宿主脚本接口 (如 Blender bpy) 的真实调用。"""

PLANS = {"byo": {"price": 14, "prompts": None}, "basic": {"price": 29, "prompts": 100},
         "pro": {"price": 39, "prompts": 200}, "ultra": {"price": 99, "prompts": 800}}

class AgentSession:
    def __init__(self, plan):
        self.plan = PLANS[plan]
        self.prompts_used = 0
        self.log = []          # (op, inverse) 每步可撤销
        self.scene = {}
    def quote(self, steps, thinking="standard"):
        per_step = {"standard": 1, "high": 2, "xhigh": 4}[thinking]
        return {"steps": steps, "credit_cost": steps * per_step}
    def run_task(self, ops, thinking="standard"):
        q = self.quote(len(ops), thinking)
        if self.plan["prompts"] is not None and self.prompts_used + 1 > self.plan["prompts"]:
            return {"error": "monthly prompt quota exhausted", "quote": q}
        self.prompts_used += 1
        for op in ops:
            name, obj, value = op
            inverse = (name, obj, self.scene.get(obj))
            self.scene[obj] = value
            self.log.append((op, inverse))
        return {"done": len(ops), "quote": q, "prompts_used": self.prompts_used}
    def undo_last(self):
        if not self.log:
            return None
        op, inverse = self.log.pop()
        if inverse[2] is None:
            self.scene.pop(inverse[1], None)
        else:
            self.scene[inverse[1]] = inverse[2]
        return op

if __name__ == "__main__":
    s = AgentSession("basic")
    print("quote:", s.quote(12, "high"))
    r = s.run_task([("create", "Chair", "quad mesh"), ("rig", "Chair", "bones"),
                    ("material", "Chair", "oak")], thinking="high")
    print("task:", r)
    print("scene:", s.scene)
    print("undo:", s.undo_last(), "scene now:", s.scene)
    assert s.scene["Chair"] == "bones"
    s.prompts_used = 100
    print("over quota:", s.run_task([("create", "Table", "mesh")]))
    print("OK")
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
**社区实测帖模板**：标题《让 AI 在我的 Blender 场景里建了一把椅子，工程文件可下载检查》——正文放全过程录像、步数与额度消耗、产出网格的拓扑截图，结尾放试用链接，不剪掉失败步骤。

**任务拆解 Prompt**：把用户一句话需求拆成宿主软件内的分步操作清单：每步写明对象、操作、预期结果与撤销方式，步数超预算先停下来问用户，不擅自烧额度。

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
1. 每步可撤销、危险操作先确认、工程自动备份。2. 步数与额度执行前明示，模型成本留毛利垫。3. 生成资产版权与商业授权写清。4. 冷启发完整实测录像与工程文件，前 30 个付费用户逐个陪跑真实工程。
