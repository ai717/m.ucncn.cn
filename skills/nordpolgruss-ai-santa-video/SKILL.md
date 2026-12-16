---
name: "nordpolgruss-ai-santa-video"
description: "专为【Nordpolgruß 式 AI 圣诞老人念名视频】定制的生产级商业操盘 Agent 技能包。内置订单定价与加购引擎、家长同意与儿童数据到期删除门禁、节点扩围日历与节前广告冷启 SOP。"
version: "2.0.0"
category: "AI应用与服务"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: Nordpolgruß 式 AI 圣诞老人念名视频

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 家长填孩子姓名与夸奖点，付款前听发音预览，AI 几分钟生成圣诞老人念名视频邮件交付，19.90 欧元/条加购放大客单；对标方支付验证近 30 天 8,131 美元（12-15 读数约 13,200 美元），复制者单季目标 3,000~10,000 美元流水并扩到生日等全年节点。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的节日个性化视频合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：给出订单引擎与生成流水线脚手架（模块三代码可直接运行）；
- 🔍 [模式 B：选品与痛点诊断]：帮用户选定国家、语言与首个节点，核对当地竞品价格带；
- 🛡️ [模式 C：合规与安全防线]：家长同意、儿童数据最小化、到期删除与 AI 生成标识红线；
- 📈 [模式 D：商业转化与冷启动]：提供节前广告素材清单与单均获客成本放量线。

问诊顺序：先问目标国家与语言、距离目标节点还有几周，再问角色素材来源（自有拍摄/授权素材/生成素材）与广告测试预算。三项未答清前不写生产代码；距离圣诞不足 4 周时直接建议改做生日版起步。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
- 对标产品：Nordpolgruß，德国单人运营，2026-11-17 上线；家长填姓名、成就、宠物、愿望，AI 生成圣诞老人念名夸奖视频邮件交付。
- 收入证据：TrustMRR 经 Stripe 支付验证，至 2026-12-08 近 30 天 8,131 美元、近 7 天 6,224 美元；12-15 读数近 30 天约 13,200 美元。MRR 为 0、全是一次性收入。以上为营收非利润，Meta 广告与 AI API 成本未公开。
- 口径纠正：早期累计 12,493 美元含产品上线前（8~10 月）来源不明收入，不计入本产品，只认近 30 天口径。
- 定价（条款 2026-12 核实）：首个孩子 19.90 欧元、每多一个兄弟姐妹 6.99 欧元（上限 3 个孩子）、圣诞歌曲 19.90 欧元、照片入册约 4.90 欧元（买歌曲免费）；上线初期曾为 9.99 欧元后涨价。
- 流水线：Next.js 表单，OpenAI 写台词，ElevenLabs 语音与歌曲，fal.ai 口型同步，Stripe 收款，邮件交付；获客靠 Meta 广告，域名权重为 0、非搜索流量。
- 去重：MoneyLab 库内 58 条（2026-12-12 catalog）无节日个性化视频同款；与无脸短视频自动化客群与交付形态不同。

| 漏斗环节 | 务实假设 | 说明 |
|---|---|---|
| 广告点击到表单完成 | 8%~15% | 发音预览是关键转化点 |
| 表单到付款 | 25%~40% | 价格锚点 19.90 欧元一顿快餐钱 |
| 加购率 | 20%~35% | 兄弟姐妹与歌曲拉高客单 |
| 平均客单 | 24~30 欧元 | 含加购口径 |
| 单均获客成本红线 | 不超过客单价 30% | 超线立即停投改素材 |
| 单季流水 | 3,000~10,000 美元 | 节前 4~6 周集中，利润另扣广告与 API |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
以下 Python 订单引擎零依赖可直接运行：定价与加购、家长同意与发音预览双门禁、台词骨架生成、儿童资料到期删除日期与单位经济测算。生产环境在此基础上接 Stripe 收款、文案/语音/口型同步 API 与邮件交付；删除任务按 deletion_due 清单定时执行。

```python
"""节日个性化视频订单引擎：定价、加购、家长同意门禁与到期删除清单。零依赖可运行。"""
from dataclasses import dataclass, field
from datetime import date, timedelta

BASE_EUR = 19.90        # 首个孩子
SIBLING_EUR = 6.99      # 每多一个兄弟姐妹（上限 3 个孩子）
SONG_EUR = 19.90        # 圣诞歌曲加购
PHOTO_EUR = 4.90        # 照片入册加购
MAX_CHILDREN = 3
RETENTION_DAYS = 30     # 成片与儿童资料保留天数，到期删除

@dataclass
class Order:
    parent_email: str
    children: list          # [{"name": str, "praise": str}]
    add_song: bool = False
    add_photo: bool = False
    parental_consent: bool = False   # 家长同意勾选，未勾选禁止生成
    name_preview_approved: bool = False  # 家长已听发音预览并确认
    created: date = field(default_factory=date.today)

    def validate(self):
        errors = []
        if not self.parental_consent:
            errors.append("缺少家长同意，禁止收集儿童资料与生成视频")
        if not self.name_preview_approved:
            errors.append("家长未确认姓名发音预览，禁止进入生成")
        if not (1 <= len(self.children) <= MAX_CHILDREN):
            errors.append(f"孩子数量须在 1~{MAX_CHILDREN} 之间")
        for c in self.children:
            if not c.get("name", "").strip():
                errors.append("孩子姓名不能为空")
            if len(c.get("praise", "")) > 200:
                errors.append("夸奖点超过 200 字，须精简后重试")
        if "@" not in self.parent_email:
            errors.append("家长邮箱格式不正确")
        return errors

    def total_eur(self):
        total = BASE_EUR + SIBLING_EUR * (len(self.children) - 1)
        if self.add_song:
            total += SONG_EUR
        if self.add_photo and not self.add_song:
            total += PHOTO_EUR   # 买歌曲时照片入册免费（对标方条款）
        return round(total, 2)

    def deletion_due(self):
        """儿童资料与成片的到期删除日期，合规任务按此清单执行。"""
        return self.created + timedelta(days=RETENTION_DAYS)

def build_script(child, occasion="christmas"):
    """生成台词骨架：只用家长提供的夸奖点，不编造儿童经历。"""
    praise = child.get("praise", "").strip() or "这一年很努力"
    if occasion == "christmas":
        return (f"Ho ho ho! {child['name']}，我在好孩子名册上找到你了。"
                f"听说你{praise}，做得真棒。圣诞快乐！")
    if occasion == "birthday":
        return (f"{child['name']}，生日快乐！听说你{praise}，"
                f"新的一岁也要继续发光。")
    raise ValueError(f"未知节点: {occasion}")

def unit_economics(orders, ad_spend_eur, ai_cost_per_order_eur=1.20):
    """单季单位经济：广告与 AI 成本必须显式输入，禁止用流水冒充利润。"""
    revenue = sum(o.total_eur() for o in orders)
    ai_cost = ai_cost_per_order_eur * len(orders)
    cac = ad_spend_eur / len(orders) if orders else 0.0
    return {
        "orders": len(orders),
        "revenue_eur": round(revenue, 2),
        "avg_order_eur": round(revenue / len(orders), 2) if orders else 0.0,
        "cac_eur": round(cac, 2),
        "cac_ratio": round(cac / (revenue / len(orders)), 3) if orders else 0.0,
        "contribution_eur": round(revenue - ad_spend_eur - ai_cost, 2),
    }

if __name__ == "__main__":
    demo = [
        Order("a@example.com", [{"name": "Mia", "praise": "学会了骑自行车"}],
              add_song=True, parental_consent=True, name_preview_approved=True),
        Order("b@example.com",
              [{"name": "Leo", "praise": "数学考了满分"},
               {"name": "Emma", "praise": "照顾了小猫"}],
              parental_consent=True, name_preview_approved=True),
        Order("c@example.com", [{"name": "Noah", "praise": ""}]),
    ]
    for o in demo:
        errs = o.validate()
        print(o.parent_email, "总价", o.total_eur(), "欧元",
              "校验", errs or "通过", "删除到期", o.deletion_due())
    print(build_script(demo[0].children[0]))
    print(build_script(demo[1].children[0], occasion="birthday"))
    ok = [o for o in demo if not o.validate()]
    print(unit_economics(ok, ad_spend_eur=18.0))
    assert demo[0].total_eur() == 39.80
    assert demo[1].total_eur() == 26.89
    assert demo[2].validate(), "无家长同意必须被拦截"
    print("ALL CHECKS PASSED")
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
### 台词生成 Prompt（只用家长提供的信息，禁止编造）
```text
你为一位圣诞老人角色写 45~60 秒台词。孩子姓名：{name}。
家长提供的夸奖点：{praise}；宠物：{pet}；愿望：{wish}。
规则：只使用上面提供的信息，不编造孩子的经历与家庭情况；
语气温暖具体，先念名打招呼，再夸奖，再送祝福；
不承诺送具体礼物，不提价格与品牌，输出纯台词文本。
```
### 发音预览话术
付款前页面文案：「先听听圣诞老人怎么念孩子的名字，念对了再付款；念错免费重做。」
### 广告素材三件套
1. 家长视角实拍：孩子听到自己名字的反应（须家长书面授权）；
2. 流程演示：填表 30 秒、预览发音、邮箱收到成片；
3. 加购对比：一个孩子与兄弟姐妹同框版本的价格差。

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
- 时间红线：圣诞需求 12 月 25 日硬关闭，提前 6~8 周上线测广告；错过窗口就先做生日版练流水线，不要节前一周仓促跟风。
- 儿童数据：只收姓名、夸奖点等生成必需字段，家长同意必勾选，成片与原始资料 30 天到期自动删除，隐私政策写清处理方与删除方式。
- AI 标识：页面、条款与成片说明中明确视频由 AI 生成，不做真人实时通话式误导；姓名念错免费重做写进条款。
- 利润口径：流水不等于利润，广告与 API 成本逐单记账，单均获客成本超过客单价 30% 立即停投。
- 节点扩围：圣诞后立即上线生日、入学等版本复用流水线与广告账户，全年节点收入占比是这个模式能否成立的验收指标。
- 冷启顺序：单国单语言先跑通 100 单，再扩语言；每个新语言都要重做发音预览与台词模板，不要机翻硬上。
