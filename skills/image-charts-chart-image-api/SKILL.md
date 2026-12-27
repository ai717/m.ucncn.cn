---
name: "image-charts-chart-image-api"
description: "专为【Image-Charts 式图表图片 API】定制的生产级商业操盘 Agent 技能包。内置 100% 契合该商业原型的核心源码脚手架、工业级 Prompt、变现物料与 72 小时 MVP 落地节拍器。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: Image-Charts 式图表图片 API

> **资产级别**: MoneyLab Institutional Grade (Tier B)
> **商业定位**: 给邮件、PDF、聊天机器人塞图表的图片 API，免费带水印、Business $99/月去水印，复制者单场景稳态目标月入 $600~$2,500。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的该领域全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供 URL 出图、HMAC 签名与水印分档核心代码；
- 🔍 [模式 B：选品与痛点诊断]：剖析无头浏览器截图与手工做图的真实成本；
- 🛡️ [模式 C：合规与安全防线]：渲染可用性、签名密钥与免费档限速；
- 📈 [模式 D：商业转化与冷启动]：场景模板页吃搜索与 Zapier/Make 集成。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
一手信源：TrustMRR/Stripe 核验（2026-12-14）MRR $6,022、48 个活跃订阅、累计约 $548K，2016 年单人业余项目起步；官网定价（2026-11 核实）免费带水印、Business $99/月（年付 $89）、Enterprise $249/月（年付 $224）加高清与复合图，另有本地部署档。流水非利润。

| 漏斗环节 | 务实假设 | 说明 |
| --- | --- | --- |
| 模板页月访问 | 500~3,000 | 场景长尾搜索 |
| 免费转付费 | 1%~3% | 水印出现在客户面前时转化 |
| 客单价 | $89~$249/月 | 去水印与自有域名 |
| 月流失率 | 2%~4% | 嵌进客户邮件后粘性强 |
| 毛利率 | 80%~90% | 扣渲染与 CDN 后 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
核心闭环：数据进 URL、签名防篡改、服务端渲染 SVG、免费档水印。纯标准库可直接运行；接真实产品时把 SVG 换 PNG 渲染、把 secret 换客户密钥库、前面加 CDN 缓存即可。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""图表图片 API 核心: URL 参数 -> SVG 柱状图 + HMAC 签名防盗刷。纯标准库。"""
import hashlib, hmac
from urllib.parse import urlencode, parse_qsl

def sign(params, secret):
    qs = urlencode(sorted(params.items()))
    sig = hmac.new(secret.encode(), qs.encode(), hashlib.sha256).hexdigest()[:32]
    return qs + "&sig=" + sig

def verify(query, secret):
    pairs = dict(parse_qsl(query))
    sig = pairs.pop("sig", "")
    qs = urlencode(sorted(pairs.items()))
    expect = hmac.new(secret.encode(), qs.encode(), hashlib.sha256).hexdigest()[:32]
    return hmac.compare_digest(sig, expect), pairs

def render_bar_svg(labels, values, width=640, height=320, watermark=True):
    top = max(values) or 1
    bw = width // max(len(values), 1)
    bars = []
    for i, (lab, v) in enumerate(zip(labels, values)):
        h = int((height - 60) * v / top)
        x, y = i * bw + 10, height - 30 - h
        bars.append(f'<rect x="{x}" y="{y}" width="{bw-20}" height="{h}" fill="#2563eb"/>')
        bars.append(f'<text x="{x+(bw-20)//2}" y="{y-6}" text-anchor="middle" font-size="13">{v}</text>')
        bars.append(f'<text x="{x+(bw-20)//2}" y="{height-10}" text-anchor="middle" font-size="12">{lab}</text>')
    wm = '<text x="630" y="18" text-anchor="end" font-size="11" fill="#999">chart.example</text>' if watermark else ""
    return f'<svg xmlns="http://www.w3.org/2000/svg" width="{width}" height="{height}">' + "".join(bars) + wm + "</svg>"

if __name__ == "__main__":
    secret = "demo-secret-change-me"
    q = sign({"labels": "Mon,Tue,Wed", "values": "10,25,18", "plan": "business"}, secret)
    ok, p = verify(q, secret)
    print("signed url query:", q)
    print("verify:", ok)
    assert ok
    bad, _ = verify(q.replace("25", "99"), secret)
    print("tampered verify:", bad)
    assert not bad
    svg = render_bar_svg(p["labels"].split(","), [int(x) for x in p["values"].split(",")],
                         watermark=(p["plan"] == "free"))
    print("svg bytes:", len(svg), "watermark:", "chart.example" in svg)
    assert svg.startswith("<svg") and "chart.example" not in svg
    print("OK")
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
**模板页文案模板**：标题《给[场景]的周报图表，一个 URL 搞定》——正文放可改数字的在线示例、邮件客户端兼容表、与无头浏览器截图的成本对比，结尾免费档直接试。

**试用跟进 Prompt**：根据客户场景与周报发送量，生成 120 字内跟进邮件：点名他嵌的第一张图、提醒水印会出现在收件人面前、给出对应档位与自有域名权益，不夸大可用性承诺。

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
1. 渲染做缓存、限流与多区域兜底，挂图即事故。2. 签名密钥只放服务端、可轮换，免费档按 IP 限速。3. 不承诺无限量不限速。4. 冷启只做一个报表场景，模板页与集成市场承接搜索，前 10 个付费团队逐家陪跑嵌入。
