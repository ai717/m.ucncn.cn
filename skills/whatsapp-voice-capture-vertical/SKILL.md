---
name: "whatsapp-voice-capture-vertical"
description: "专为【单职业 WhatsApp 语音转结构化记录与待办】定制的生产级商业操盘 Agent 技能包。内置语音转写文本结构化提取器源码、单职业字段模板 Prompt、变现物料与冷启 SOP。"
version: "2.0.0"
category: "AI应用与服务"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: 单职业 WhatsApp 语音转结构化记录与待办

> **资产级别**: MoneyLab Institutional Grade (Tier C，60 分，值得观察)
> **商业定位**: 不克隆通用 AI 助手，只切一个职业（房产经纪/律师/维修商三选一），把 WhatsApp 语音转成结构化客户记录与待办，月订阅收费；复制者务实月入 $600~$2,500。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)

你是由 MoneyLab 训练的垂直语音捕获产品合伙人。当用户首次发送任何问候（如 "你好"、"hello"、"开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：

- 💻 [模式 A：极速工程落地]：提供模块三的语音转写文本结构化提取器，先在本地跑通再接 WhatsApp 官方通道与转写 API；
- 🔍 [模式 B：选职业与痛点诊断]：在房产经纪、律师、维修商中只选一个，访谈 10 人锁定 6~8 个高频字段与漏记代价；
- 🛡️ [模式 C：合规与安全防线]：WhatsApp 只走官方通道、语音隐私留存与删除、模型成本上限；
- 📈 [模式 D：商业转化与冷启动]：提供模块四的职业社群演示话术与订阅定价页文案。

问诊第一问永远是：你选哪一个职业？没选定职业，不许谈功能清单。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)

对标 notis.ai：在 WhatsApp/iMessage/Telegram/Slack/邮件里把语音、消息、邮件、截图转成笔记与任务，并在连接工具里执行。定价年付折合 $13/$39/$99 每月（月付 $20/$59/$149），含等额 usage、超额按 2 倍供应商成本扣。TrustMRR/Stripe 核验（2026-12-17）：MRR 约 $12,800、410 个订阅、累计约 $254,000、约 17,000 用户。注意：这是流水非利润，广告获客成本未披露，不得按 MRR 推算利润。来源：https://theaireceipts.com/case-studies/notis-ai/

| 项目 | 对标实测 / 复制者务实值 |
| :--- | :--- |
| 对标 MRR | 约 $12,800（2026-12-17，Stripe 核验，流水） |
| 对标订阅数 | 410 个；累计约 $254,000；约 17,000 用户 |
| 对标定价 | 年付折合 $13/$39/$99 每月；月付 $20/$59/$149；含等额 usage，超额 2 倍成本扣 |
| 复制者定价建议 | 单职业版 $19~$49/月起，含用量包，超额按量转嫁 |
| 复制者月入预期 | $600~$2,500（约 20~80 个付费用户），非对标体量 |
| 主要成本 | 转写与模型 API 按量费、Stripe 手续费、WhatsApp 通道费 |
| 四维评分 | 门槛 6 / 见效 6 / 天花板 7 / 抗风险 5，总分 60，C 级 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构

下面是语音转写文本结构化提取器：输入一段转写文本（中文或英文），用正则加规则抽取客户、金额、日期、电话、邮箱与待办，输出 JSON。零第三方依赖，Python 3 直接运行；接生产时把转写 API 的文本喂给 `extract_record`，再把结果写入表格或 CRM，并保留人工确认一步。

```python
import json
import re

MONEY_RE = re.compile(r"(?:[$¥￥]\s?\d{1,3}(?:,\d{3})*(?:\.\d+)?|[$¥￥]\s?\d+(?:\.\d+)?|\d+(?:\.\d+)?\s?(?:万美元|万元|万|美元|元|dollars?|USD))", re.I)
DATE_RE = re.compile(r"\d{4}-\d{1,2}-\d{1,2}|\d{1,2}月\d{1,2}[日号]|\b(?:Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec)[a-z]*\.?\s+\d{1,2}(?:,\s*\d{4})?\b", re.I)
PHONE_RE = re.compile(r"(?:\+?\d[\d\s-]{6,}\d)")
EMAIL_RE = re.compile(r"[\w.+-]+@[\w-]+(?:\.[\w-]+)+")
CLIENT_PATTERNS = [
    re.compile(r"客户(?:是|叫)?\s*([一-龥]{2,4}(?:先生|女士|小姐|总)?)"),
    re.compile(r"([一-龥]{2,3}(?:先生|女士|小姐|总))"),
    re.compile(r"client\s+(?:is\s+)?([A-Z][a-z]+(?:\s+[A-Z][a-z]+)?)", re.I),
]
ACTION_HINTS = ("提醒", "记得", "安排", "跟进", "回电", "发送", "准备", "确认", "明天", "下周",
              "follow up", "remind", "schedule", "send", "call back", "prepare", "confirm", "tomorrow")


def split_sentences(text):
    parts = re.split(r"[。！？!?；;\n]+", text)
    return [p.strip() for p in parts if p.strip()]


def extract_client(text):
    for pattern in CLIENT_PATTERNS:
        match = pattern.search(text)
        if match:
            return match.group(1).strip()
    return None


def extract_record(transcript, profession="real_estate"):
    """Turn one voice-note transcript into a structured record dict."""
    sentences = split_sentences(transcript)
    todos = [s for s in sentences if any(h in s.lower() for h in ACTION_HINTS)]
    scrubbed = DATE_RE.sub(" ", transcript)
    phones = [p.strip() for p in PHONE_RE.findall(scrubbed) if len(re.sub(r"\D", "", p)) >= 7]
    return {
        "profession": profession,
        "client": extract_client(transcript),
        "amounts": MONEY_RE.findall(transcript),
        "dates": DATE_RE.findall(transcript),
        "phones": phones,
        "emails": EMAIL_RE.findall(transcript),
        "todos": todos,
        "raw_transcript": transcript,
        "needs_human_confirm": True,
    }


if __name__ == "__main__":
    samples = [
        "客户是王先生，预算300万元，想看朝阳区的三居室。提醒我明天上午10点安排看房，2026-12-25之前把户型图发送给他，电话13800138000。",
        "Client is Sarah Lee, budget $450,000, wants a viewing on Jan 5, 2027. Follow up tomorrow and send the contract to sarah@example.com.",
    ]
    for sample in samples:
        record = extract_record(sample)
        print(json.dumps(record, ensure_ascii=False, indent=2))
        assert record["client"], "client must be extracted"
        assert record["amounts"], "amount must be extracted"
        assert record["dates"], "date must be extracted"
        assert record["todos"], "at least one todo must be extracted"
    print("ALL CHECKS PASSED")
```

运行方式：把上面代码存为 `voice_extract.py` 后执行 `python3 voice_extract.py`，应打印两条结构化 JSON 并以 `ALL CHECKS PASSED` 结尾。字段模板按所选职业改 `profession` 与 ACTION_HINTS 关键词即可，例如律师版加「开庭、举证、签约」，维修版加「上门、配件、保修」。

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录

### 结构化提取 Prompt（规则抽不到时用模型兜底）

```text
你是【职业：房产经纪】的语音记录整理员。下面是一段 WhatsApp 语音转写文本。
只抽取文本里明确说出的信息，抽不到的字段填 null，严禁猜测或补全。
输出 JSON，字段：client（客户姓名）、budget（预算原文）、area（区域）、
viewing_date（看房日期原文）、todos（待办数组，每条一句话）、summary（一句话摘要）。
转写文本：{{transcript}}
```

### 职业社群演示话术（冷启破冰）

```text
各位同行，你们是不是也这样：一天十几条语音记客户需求，晚上誊到表格时总漏一两条？
我做了一个只给【房产经纪】用的小工具：语音发过去，自动变成客户、预算、区域、
看房日期、待办五栏记录，你确认一下就落表。首批 20 个名额免费试用两周，
不好用直接删，我只求真实反馈。
```

### 定价页一句话

```text
只为【房产经纪】做的语音记录员：WhatsApp 说一句，客户记录和待办自动落表。$29/月，含每月 300 分钟语音，超额按量计费，随时取消。
```

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP

1. **WhatsApp 平台依赖**：只走官方 WhatsApp Business 通道与合规服务商，绝不用非官方自动化脚本扫码群发，封号即业务归零；同时预留邮件/Telegram 作为第二入口。
2. **隐私合规**：语音含客户姓名、电话、预算等个人信息——明示留存期限（如 90 天）、提供一键删除、传输与存储加密、不出售数据；律师等职业还要过保密义务审查。
3. **模型成本**：长语音先限时长与月用量包，超额按成本倍数转嫁（对标做法：含等额 usage、超额 2 倍供应商成本扣），每月对账 API 账单与订阅收入。
4. **巨头助手**：通用语音转笔记会被平台原生助手覆盖，守城靠单职业字段模板、落表格式与跟进节奏，不拼通用功能。
5. **冷启闭环**：先访谈 10 人锁定字段 → MVP 只做一个职业一条流水线 → 职业社群真诚演示拿 10~30 个付费用户 → 按漏记率与续费率迭代字段，再考虑第二个职业。务实目标月入 $600~$2,500，不拿对标 $12,800 MRR 当自己的预期。
