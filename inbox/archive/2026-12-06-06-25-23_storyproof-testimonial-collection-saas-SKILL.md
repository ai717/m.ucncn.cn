---
name: "storyproof-testimonial-collection-saas"
description: "专为【StoryProof 式客户评价收集 SaaS】定制的生产级商业操盘 Agent 技能包。内置 100% 契合该商业原型的核心源码脚手架、工业级 Prompt、变现物料与 72 小时 MVP 落地节拍器。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: StoryProof 式客户评价收集 SaaS

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 一条品牌链接收集视频与文字评价，审核授权后一行代码贴到网站，按品牌空间收订阅；复制者稳态目标月入 $800~$2,500（单一垂直人群口径）。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的 B2B 社会证明产品全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供评价收集、审核队列与嵌入组件的核心代码；
- 🔍 [模式 B：选品与痛点诊断]：剖析目标垂直人群催评失败的真实原因与授权顾虑；
- 🛡️ [模式 C：合规与安全防线]：评价授权记录、禁止伪造评价与平台导入条款边界；
- 📈 [模式 D：商业转化与冷启动]：提供催评话术库、对比页结构与案例迁移冷启物料。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
一手信源：对标 StoryProof 经 TrustMRR/Stripe 核实读数（2026-12-05：MRR $4,845、38 个订阅、近 30 天收入 $5,617、累计 $9,531）；官网定价 Starter $29/月、Pro $49/月、Agency $149/月，7 天免费试用，按品牌空间分档。

| 漏斗环节 | 务实假设 | 说明 |
| --- | --- | --- |
| 对比页与案例页月访问 | 2,000~8,000 | 搜索承接对手品牌词 |
| 试用转化率 | 3%~6% | 7 天试用免绑卡 |
| 试用转付费 | 20%~35% | 试用期内收到第一条评价是关键 |
| 客单价 | $29~$149/月 | 按品牌空间而非评价条数 |
| 视频存储与带宽成本 | 每商家约 $1~$4/月 | 短视频压缩后存储 |
| 月流失率 | 5%~9% | 评价墙上线后粘性较强 |
| 毛利率 | 80%~90% | 扣支付与存储成本后 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
核心闭环：提交进审核队列、授权记录随评价保存、CSV 导入去重、批准后才渲染评价墙组件。纯标准库实现，可直接运行。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""评价收集核心: 审核队列 + 授权记录 + CSV 导入去重 + 评价墙渲染。"""
import csv
import hashlib
import html
import io
import uuid

class TestimonialStore:
    def __init__(self):
        self.items = {}

    @staticmethod
    def _fingerprint(author, text):
        return hashlib.sha256(f"{author.strip().lower()}|{text.strip()}".encode("utf-8")).hexdigest()

    def submit(self, author, text, rating, consent, source="link"):
        """提交评价; 无授权直接拒绝, 重复指纹直接拒绝。"""
        if not consent:
            raise ValueError("consent required before a testimonial can be stored")
        if not (1 <= int(rating) <= 5):
            raise ValueError("rating must be between 1 and 5")
        fp = self._fingerprint(author, text)
        if any(item["fingerprint"] == fp for item in self.items.values()):
            raise ValueError("duplicate testimonial")
        tid = uuid.uuid4().hex[:12]
        self.items[tid] = {
            "id": tid, "author": author, "text": text, "rating": int(rating),
            "consent": True, "source": source, "status": "pending",
            "fingerprint": fp,
        }
        return tid

    def approve(self, tid):
        self.items[tid]["status"] = "approved"

    def reject(self, tid):
        self.items[tid]["status"] = "rejected"

    def import_csv(self, csv_text):
        """导入已有评价; 返回 (导入数, 跳过数)。CSV 需含 author,text,rating,consent 列。"""
        imported, skipped = 0, 0
        for row in csv.DictReader(io.StringIO(csv_text)):
            try:
                self.submit(row["author"], row["text"], int(row["rating"]),
                            row["consent"].strip().lower() in ("yes", "true", "1"),
                            source="csv-import")
                imported += 1
            except (ValueError, KeyError):
                skipped += 1
        return imported, skipped

    def render_wall(self, brand):
        """只渲染已批准评价; 全部文本转义防注入。"""
        cards = []
        for item in self.items.values():
            if item["status"] != "approved":
                continue
            stars = "★" * item["rating"] + "☆" * (5 - item["rating"])
            cards.append(
                f'<figure class="t-card"><blockquote>{html.escape(item["text"])}</blockquote>'
                f'<figcaption>{html.escape(item["author"])} <span>{stars}</span></figcaption></figure>'
            )
        return f'<section class="wall-of-love" data-brand="{html.escape(brand)}">' + "".join(cards) + "</section>"

    def stats(self):
        by_status = {}
        for item in self.items.values():
            by_status[item["status"]] = by_status.get(item["status"], 0) + 1
        return by_status

if __name__ == "__main__":
    store = TestimonialStore()
    t1 = store.submit("Mia <script>", "Booked twice the calls in a month.", 5, consent=True)
    store.submit("Leo", "Setup took one afternoon.", 4, consent=True)
    store.approve(t1)
    imported, skipped = store.import_csv(
        "author,text,rating,consent\n"
        "Ana,Great support.,5,yes\n"
        "Mia <script>,Booked twice the calls in a month.,5,yes\n"
        "NoConsent,Should be skipped.,5,no\n"
    )
    assert (imported, skipped) == (1, 2), (imported, skipped)
    wall = store.render_wall("DemoBrand")
    assert "Booked twice" in wall and "Setup took" not in wall
    assert "<script>" not in wall
    print("OK stats:", store.stats())
    print(wall[:160])
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
催评邮件 Prompt 链（按垂直人群替换括号内容）：

```text
你是客户成功文案。给刚完成【具体成果，如上完第一节课/完成第一次交付】的客户写一封 90 字内的催评邮件：
1. 第一句点明具体成果，不许用泛泛的感谢支持；
2. 给两个问题引导：之前卡在哪、现在有什么变化；
3. 明确告知评价将公开展示在【展示位置】，并附授权勾选说明；
4. 只给一个链接按钮，不加第二个行动号召；
5. 禁止暗示只想要好评，禁止提供折扣换评价。
```

对比页结构：只比可核查项（定价方式、是否按条收费、视频时长、授权流程、导入平台数），每项标注对手官网核查日期，不写贬损性结论。

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
- 授权：收集表单必须有公开使用授权勾选与撤回入口，授权记录与评价一同保存、不可后补。
- 真实性：禁止伪造评价、禁止以折扣换好评、禁止只展示筛选后的好评误导消费者；审核只过滤违规与垃圾内容。
- 平台条款：导入第三方评论优先用官方导出或 CSV，不做绕过平台限制的抓取同步。
- 冷启：先帮 10 个目标商家免费迁移现有评价换案例授权，案例页标注真实商家名与上线日期；对比页承接对手品牌词搜索；首批 20 个付费商家达成后再扩第二个垂直人群。
