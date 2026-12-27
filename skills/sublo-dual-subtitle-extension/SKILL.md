---
name: "sublo-dual-subtitle-extension"
description: "专为【Sublo 式双语字幕插件】定制的生产级商业操盘 Agent 技能包。内置 100% 契合该商业原型的核心源码脚手架、工业级 Prompt、变现物料与 72 小时 MVP 落地节拍器。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: Sublo 式双语字幕插件

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 流媒体双语字幕插件，免费每日限量分钟、Pro €2.89/月年付，复制者单语言对稳态目标月入 $400~$1,500。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的该领域全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供字幕行去重、翻译缓存与分钟额度核心代码；
- 🔍 [模式 B：选品与痛点诊断]：剖析切字幕、暂停查词与平台空白；
- 🛡️ [模式 C：合规与安全防线]：只译已显示字幕、不碰 DRM 与商店审核；
- 📈 [模式 D：商业转化与冷启动]：商店搜索与平台覆盖对比页。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
一手信源：TrustMRR/Stripe 同步（2026-12-19）MRR $2,445；BizPeel 2026-12-20 统计近 30 天收入 $3,913、环比 +47%、30 天天天有收入、单订户月均约 $4；官网（2026-12 核实）覆盖 12 个流媒体平台，免费每日限量分钟无需账号，Pro €2.89/月年付或 €3.89 月付、激活码开通。流水非利润。

| 漏斗环节 | 务实假设 | 说明 |
| --- | --- | --- |
| 商店月安装 | 1,000~5,000 | 长尾词与对比页 |
| 安装转付费 | 3%~8% | 额度在剧情中途用完 |
| 客单价 | €2.89~€3.89/月 | 年付锚定 |
| 月流失率 | 5%~9% | 低价 C 端订阅 |
| 毛利率 | 75%~90% | 扣翻译接口后, 缓存是关键 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
核心闭环：字幕行去重、逐行翻译缓存、每日免费分钟计量、额度用完弹付费墙、激活码开通 Pro。纯标准库可直接运行；接真实产品时把 translate 换大模型接口、把计量存插件本地存储即可。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""双语字幕插件核心: 字幕行去重 + 逐行翻译缓存 + 每日免费分钟计量。纯标准库。"""
import time

class DualSubtitle:
    def __init__(self, translate, free_minutes_per_day=12):
        self.translate = translate          # translate(text, target_lang) -> str
        self.cache = {}
        self.free_seconds = free_minutes_per_day * 60
        self.used_seconds = 0
        self.last_line = None
        self.is_pro = False
    def on_subtitle(self, text, target_lang, shown_seconds=3):
        text = text.strip()
        if not text or text == self.last_line:
            return None                     # 同一行重复触发, 不重复翻译不重复计量
        self.last_line = text
        if not self.is_pro and self.used_seconds >= self.free_seconds:
            return {"paywall": True}        # 额度用完, 在剧情中途弹付费
        self.used_seconds += shown_seconds
        key = (text, target_lang)
        if key not in self.cache:
            self.cache[key] = self.translate(text, target_lang)
        return {"original": text, "translated": self.cache[key],
                "remaining_free_min": max(0, (self.free_seconds - self.used_seconds) // 60)}
    def activate_pro(self, license_key):
        self.is_pro = len(license_key.strip()) >= 8
        return self.is_pro

if __name__ == "__main__":
    calls = []
    def fake_translate(text, lang):
        calls.append(text)
        return f"[{lang}] {text}"
    d = DualSubtitle(fake_translate, free_minutes_per_day=1)
    print(d.on_subtitle("We need to leave now.", "zh"))
    print("repeat line:", d.on_subtitle("We need to leave now.", "zh"))
    for i in range(25):
        r = d.on_subtitle(f"Line number {i}.", "zh")
    print("after free minutes:", r)
    assert r == {"paywall": True}
    print("activate pro:", d.activate_pro("ABCD-1234-EFGH"))
    print(d.on_subtitle("One more line.", "zh"))
    print("translate calls (cache works):", len(calls))
    print("OK")
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
**商店标题模板**：《[平台] 双语字幕 - [母语]翻译叠加 | 学[目标语言]追剧》——描述前三行写清覆盖平台、免费分钟数、无需账号，附与头部插件的平台覆盖对比表。

**对比页 Prompt**：根据目标语言对与平台，生成一页对比文：头部插件覆盖不到的平台清单、本插件免费额度与价格、真实用户场景，不贬损竞品、不编造评分。

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
1. 只翻译播放器已显示的字幕行，不破解 DRM、不分发字幕文件、不绕付费墙。2. 平台改版快速适配，权限用途在商店写清，不收集观看记录。3. 翻译逐行缓存、免费额度防刷。4. 冷启只做一个语言对或平台空白，商店长尾词加对比页承接搜索。
