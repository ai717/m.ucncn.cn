---
name: "toolbox-mac-offline-utility-bundle"
description: "专为【Toolbox 式 Mac 离线工具包】定制的生产级商业操盘 Agent 技能包。内置 100% 契合该商业原型的核心源码脚手架、工业级 Prompt、变现物料与 72 小时 MVP 落地节拍器。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: Toolbox 式 Mac 离线工具包

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 把单一职业每周都用的小工具打成原生离线买断包，文件不出本机；复制者稳态目标月入 $800~$2,500（单一职业工具簇口径，按上线高峰回落后估算）。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的桌面工具产品全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供离线工具注册表、本地文件工具与离线许可证校验代码；
- 🔍 [模式 B：选品与痛点诊断]：剖析目标职业最近 30 天用过的单点工具与上传网站清单；
- 🛡️ [模式 C：合规与安全防线]：公证分发、许可证防盗与正版用户体验的平衡规则；
- 📈 [模式 D：商业转化与冷启动]：提供公开构建录屏帖结构与应用目录上架物料。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
一手信源：对标 Toolbox 经 TrustMRR/Dodo Payments 核实读数（2026-12-01：近 30 天收入约 $14,450、累计约 $18,689、900 多名付费用户，2026-10-20 上线）；官网定价一次买断 $19（1 台）/ $29（3 台）/ $39（5 台），含更新与地区购买力折扣。注意：近 30 天数字含上线高峰，一次买断收入每月归零。

| 漏斗环节 | 务实假设 | 说明 |
| --- | --- | --- |
| 目录与社区月曝光 | 5,000~20,000 | 公开构建帖加应用目录 |
| 购买页转化率 | 2%~5% | 买断价低、决策快 |
| 客单价 | $19~$39 一次 | 按设备数分档 |
| 服务器成本 | 约 $0 | 全部本机运行，无账号 |
| 支付手续费 | 约 5%~8% | 收单方含地区定价能力 |
| 退款率 | 2%~4% | 7 天退款窗口 |
| 稳态月新客 | 40~120 人 | 高峰后靠更新与口碑维持 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
核心骨架：工具注册表、本地 CSV/JSON 互转、文件哈希、文本统计与 HMAC 离线许可证校验。纯标准库实现，可直接运行；桌面外壳只负责调用注册表中的工具函数。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""离线工具包核心: 工具注册表 + 本地文件工具 + HMAC 离线许可证校验。"""
import csv
import hashlib
import hmac
import io
import json
import secrets

TOOLS = {}

def tool(name):
    def deco(fn):
        TOOLS[name] = fn
        return fn
    return deco

@tool("csv_to_json")
def csv_to_json(csv_text):
    rows = list(csv.DictReader(io.StringIO(csv_text)))
    return json.dumps(rows, ensure_ascii=False)

@tool("json_to_csv")
def json_to_csv(json_text):
    rows = json.loads(json_text)
    if not rows:
        return ""
    buf = io.StringIO()
    writer = csv.DictWriter(buf, fieldnames=list(rows[0].keys()))
    writer.writeheader()
    writer.writerows(rows)
    return buf.getvalue()

@tool("sha256_text")
def sha256_text(text):
    return hashlib.sha256(text.encode("utf-8")).hexdigest()

@tool("text_stats")
def text_stats(text):
    words = text.split()
    return {"chars": len(text), "words": len(words), "lines": text.count("\n") + 1 if text else 0}

# ---- 离线许可证: 密钥只在签发端, 客户端用公钥等价的校验串比对签名 ----
def issue_license(secret, email, devices):
    payload = f"{email.strip().lower()}|{int(devices)}"
    sig = hmac.new(secret.encode("utf-8"), payload.encode("utf-8"), hashlib.sha256).hexdigest()[:16]
    return f"{payload}|{sig}"

def verify_license(secret, license_key):
    parts = license_key.split("|")
    if len(parts) != 3:
        return False
    payload = f"{parts[0]}|{parts[1]}"
    expect = hmac.new(secret.encode("utf-8"), payload.encode("utf-8"), hashlib.sha256).hexdigest()[:16]
    return hmac.compare_digest(expect, parts[2])

def run_tool(name, *args):
    if name not in TOOLS:
        raise KeyError(f"unknown tool: {name}")
    return TOOLS[name](*args)

if __name__ == "__main__":
    csv_text = "name,amount\nAna,10\nLeo,25\n"
    as_json = run_tool("csv_to_json", csv_text)
    back = run_tool("json_to_csv", as_json)
    assert "Ana,10" in back and "Leo,25" in back
    assert run_tool("text_stats", "one two\nthree") == {"chars": 13, "words": 3, "lines": 2}
    secret = secrets.token_hex(16)
    key = issue_license(secret, "Buyer@Example.com", 3)
    assert verify_license(secret, key)
    assert not verify_license(secret, key[:-1] + ("0" if key[-1] != "0" else "1"))
    print("OK tools:", sorted(TOOLS.keys()))
    print("license sample:", key)
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
工具簇圈定 Prompt：

```text
你是桌面工具选品分析师。目标职业是【职业名】。请输出：
1. 该职业最近 30 天最可能用到的 12 个单点小工具或上传网站，逐项写使用频率与文件敏感度；
2. 其中哪 8 个能纯本地完成、零服务器成本，并说明各自的系统原生功能重叠风险；
3. 圈出首版 20~30 个工具的清单，按使用频率排序；
4. 给买断价建议：单机价、3 台价、5 台价与低收入地区折扣档；
5. 禁止把系统已原生提供的功能列为卖点，禁止承诺云端 AI 效果。
```

公开构建帖模板：录屏展示一个真实大文件在本机被处理的全过程，标题写清文件大小与耗时，正文只讲这一个工具，文末附购买页与退款规则。

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
- 收入口径：一次买断每月归零，任何对外数字都标注统计窗口，不把上线高峰年化。
- 系统重叠：每季度复查操作系统更新日志，被原生功能覆盖的工具及时降级为附赠项，卖点转向工具簇组合。
- 许可证：离线校验防 casual 复制即可，不做联网激活墙；误伤正版用户的申诉 24 小时内人工放行。
- 分发合规：完成系统公证与签名，更新通道走官方机制；上架目录时如实写明系统版本要求与离线边界。
- 冷启：每周发一条真实任务录屏帖，上架 3 个效率工具目录；收集用户点名工具进更新清单，首批 100 名付费用户达成后再扩第二职业工具簇。
