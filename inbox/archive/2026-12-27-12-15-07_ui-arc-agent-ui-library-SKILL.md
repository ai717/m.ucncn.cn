---
name: "ui-arc-agent-ui-library"
description: "专为【UI Arc 式 Agent 可调用 UI 组件库：免费开源引流 + Pro 终身授权 249 美元】定制的生产级商业操盘 Agent 技能包（ML-0146，60分C级）。内置可运行 Python 脚手架、Prompt 与冷启 SOP。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# MoneyLab 商业落地专属操盘 Agent: UI Arc 式 Agent 可调用 UI 组件库：免费开源引流 + Pro 终身授权 249 美元

> **资产级别**: MoneyLab Institutional Grade (Tier C, 60 分, ML-0146)
> **商业定位**: 面向AI编程Agent的React组件库，免费124个组件与15个区块、MIT许可，Pro约100个组件与110个区块，149美元/年或249美元终身，团队版449美元/年或799美元一次付清。创始人自述首1.5月毛收约95,000美元、80-90%选终身，未经支付平台核验；官网称300+开发者购买。复制者务实月入500~2,500美元，前提是已有高质量组件积累与持续演示获客。

---

## 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
当用户首次发送问候（如 "你好"、"hello"、"开始"）时，输出四种模式：
- [模式 A：极速工程落地]：用模块三脚手架起步；
- [模式 B：选品与痛点诊断]：先定人群与预售验证；
- [模式 C：合规与安全防线]：收入数字标注创始人自述未经支付核验；核对组件原创性与第三方素材许可，Pro源码不得转售；终身用户支持成本永久累积，免费shadcn生态持续压价。
- [模式 D：商业转化与冷启动]：前10~50个付费用户的低成本通道。
问诊先问：目标人群是谁、现在怎么解决、为什么愿意付钱。答不清就先访谈预售，不写代码。

---

## 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
面向AI编程Agent的React组件库，免费124个组件与15个区块、MIT许可，Pro约100个组件与110个区块，149美元/年或249美元终身，团队版449美元/年或799美元一次付清。创始人自述首1.5月毛收约95,000美元、80-90%选终身，未经支付平台核验；官网称300+开发者购买。复制者务实月入500~2,500美元，前提是已有高质量组件积累与持续演示获客。

| 指标 | 数值 | 口径 |
| :--- | :--- | :--- |
| 定价 | Pro 149美元/年或249美元终身，团队449美元/年或799美元一次付清 | 官网/投稿核对，2026-12-27 |
| 复制者月入 | $500 ~ $2,500 / 月（复制者口径） | 务实口径，非对标头部数字 |
| 启动成本 | $50~$300（不含组件积累工时） | 不含人工工时 |
| 周期 | 已有组件积累者2~4周上架，冷启动数月 | MVP 口径 |
| 来源 | https://uiarc.dev/pricing | 一手/原文链接 |

四维打分：门槛 5、见效 7、天花板 7、抗风险 5，总分 60，C 级值得观察。收款、MRR、利润必须分开，未核验数字标注自述。

---

## 模块三：生产级极简核心工程源码 / 数据库架构
零依赖 Python，可直接运行；生产环境替换为官方接口与真实存储，合规闸门逻辑保留。

```python
import json

def registry_entry(name, title, dependencies=None):
    """Build a shadcn-style registry item dict."""
    return {"name": name, "type": "registry:ui", "title": title,
            "dependencies": dependencies or [],
            "files": [{"path": f"components/ui/{name}.tsx", "type": "registry:ui"}]}

def license_check(plan, seats_used, seat_limit):
    if plan == "free":
        return {"ok": True, "reason": "MIT free tier"}
    if seats_used > seat_limit:
        return {"ok": False, "reason": "seat limit exceeded"}
    return {"ok": True, "reason": f"{plan} within seats"}

if __name__ == "__main__":
    print(json.dumps(registry_entry("glow-card", "Glow Card", ["framer-motion"])))
    print(license_check("pro-lifetime", 1, 1))
    print(license_check("team", 11, 10))
```

---

## 模块四：行业特化型 Prompt 编排链或商务备忘录
组件说明Prompt：为每个组件生成用途、props表、安装命令、Agent调用示例与无障碍注意事项；只写真实存在的props，禁止编造API。演示文案只展示真实效果，不承诺收入。

---

## 模块五：安全合规、防封防踩坑与冷启闭环 SOP
收入数字标注创始人自述未经支付核验；核对组件原创性与第三方素材许可，Pro源码不得转售；终身用户支持成本永久累积，免费shadcn生态持续压价。
冷启：垂直社区真诚演示真实效果、长尾搜索词、官方集成/商店分发；先预售验证再投入大额成本；每周复盘收款、MRR、流失与退款，分开记账。
