---
name: "car-dealer-tracker-vehicle-profit-app"
description: "专为【Car Dealer Tracker 式二手车商单车利润核算 App】定制的生产级商业操盘 Agent 技能包。内置单车利润核算引擎、库存天数降价提醒、免费额度转订阅与应用商店零广告冷启 SOP。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: Car Dealer Tracker 式二手车商单车利润核算 App

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 每车一卡记全成本自动算真实净利，免费 2 辆车、Solo 24.49 美元/月、Dealership 49 美元/月；对标方支付验证 MRR 1,657 美元/92 订阅、连续 13 个月增长，复制者单国目标月入 600~2,000 美元。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的垂直行业工具合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：给出单车利润核算引擎与数据模型脚手架（模块三代码可直接运行）；
- 🔍 [模式 B：选品与痛点诊断]：帮用户选定国家或车种，列出当地成本口径与访谈提纲；
- 🛡️ [模式 C：合规与安全防线]：应用商店订阅规则、成本数据隐私与角色权限（销售员不可见进价）；
- 📈 [模式 D：商业转化与冷启动]：提供商店 ASO 关键词清单与车商社群获客话术。

问诊顺序：先问目标国家与车商类型、是否有车商访谈渠道，再问先做哪个平台与定价档位。三项未答清前不写生产代码；没有访谈渠道先解决访谈，不许闭门造车。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
- 对标产品：Car Dealer Tracker，独立二手车商单车利润核算 App，iOS/Android/网页三端，创始人为前车商、单人运营，2025-07 成立。
- 收入证据：TrustMRR 经 RevenueCat 支付验证（2026-12-15）近 30 天 3,425 美元、MRR 1,657 美元/92 个订阅、累计 10,584 美元；MRR 连续 13 个月从 11 美元涨至 1,657 美元（创始人曲线口径）。以上为营收非利润。
- 定价核实：免费 2 辆车，Solo 24.49 美元/月（189 美元/年），Dealership 49 美元/月（490 美元/年），官网与应用商店 2026-12 核实一致；网页端 Paddle 收款。
- 成本自述：Supabase 约 25 美元/月、Cloudflare 约 5 美元/月、AI 不到 2 美元/月、商店抽成 15%，毛利约 85% 为创始人自述未审计；启动资金约 170 美元。
- 风险标记：2026-12-15 以 119,000 美元挂牌出售，后续更新节奏未知；获客靠应用商店自然搜索、零广告。
- 去重：MoneyLab 库内 58 条（2026-12-12 catalog）无二手车商利润核算同款；与维修店 ERP（工单开票）客群与核心动作不同，本案核心是单车成本归集与净利。

| 漏斗环节 | 务实假设 | 说明 |
|---|---|---|
| 商店自然下载 | 每月 200~600 | 利润核算类关键词竞争小 |
| 录入首辆车 | 下载的 30%~45% | 免费 2 辆车先录真实库存 |
| 免费转付费 | 录入用户的 8%~15% | 第 3 辆车触发付费墙 |
| 客单价 | 24.49~49 美元/月 | 年付折扣提高留存 |
| 月流失 | 4%~7% | 库存数据沉淀降低流失 |
| 稳态收入 | 30~60 个付费车商 ≈ 600~2,000 美元/月 | 单国单车种口径 |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
以下 Python 利润引擎零依赖可直接运行：成本类型校验、单车总成本与明细、净利与毛利率、库存天数与超期降价提醒、组合汇总。生产环境在此基础上接移动端录入、照片与 VIN 识别、RevenueCat/Paddle 订阅与角色权限（销售员隐藏进价与利润）。

```python
"""单车利润核算引擎：每车一卡、成本归集、净利与库存天数。零依赖可运行。"""
from dataclasses import dataclass, field
from datetime import date

COST_KINDS = ("purchase", "repair", "transport", "title", "interest", "commission", "other")

@dataclass
class Vehicle:
    vin: str
    model: str
    bought_on: date
    costs: list = field(default_factory=list)    # [(kind, amount_usd, note)]
    sale_price: float = 0.0                       # 0 表示未售出
    sold_on: date = None

    def add_cost(self, kind, amount, note=""):
        if kind not in COST_KINDS:
            raise ValueError(f"未知成本类型: {kind}，须在 {COST_KINDS} 内")
        if amount < 0:
            raise ValueError("成本金额不能为负")
        self.costs.append((kind, round(amount, 2), note))

    def total_cost(self):
        return round(sum(a for _, a, _ in self.costs), 2)

    def cost_breakdown(self):
        out = {}
        for kind, amount, _ in self.costs:
            out[kind] = round(out.get(kind, 0.0) + amount, 2)
        return out

    def net_profit(self):
        """未售出返回 None，避免把库存当利润。"""
        if not self.sale_price:
            return None
        return round(self.sale_price - self.total_cost(), 2)

    def margin_pct(self):
        profit = self.net_profit()
        if profit is None or not self.sale_price:
            return None
        return round(profit / self.sale_price * 100, 1)

    def days_in_stock(self, today=None):
        end = self.sold_on or today or date.today()
        return (end - self.bought_on).days

    def price_alert(self, today=None, stale_days=45):
        """库存超期提醒降价：车商最怕压库存，提醒须带天数与已投入成本。"""
        days = self.days_in_stock(today)
        if not self.sale_price and days >= stale_days:
            return f"{self.model} 已压库存 {days} 天，投入 {self.total_cost()} 美元，建议降价或批发处理"
        return None

def portfolio_summary(vehicles):
    sold = [v for v in vehicles if v.sale_price]
    profit = round(sum(v.net_profit() for v in sold), 2)
    tied = round(sum(v.total_cost() for v in vehicles if not v.sale_price), 2)
    return {"sold": len(sold), "in_stock": len(vehicles) - len(sold),
            "realized_profit_usd": profit, "capital_tied_usd": tied,
            "avg_margin_pct": round(sum(v.margin_pct() for v in sold) / len(sold), 1) if sold else None}

if __name__ == "__main__":
    a = Vehicle("VIN001", "2019 Camry", date(2026, 11, 1))
    a.add_cost("purchase", 9200); a.add_cost("repair", 640, "刹车与轮胎")
    a.add_cost("transport", 180); a.add_cost("title", 120)
    a.sale_price = 12500; a.sold_on = date(2026, 12, 2)
    b = Vehicle("VIN002", "2020 Civic", date(2026, 10, 10))
    b.add_cost("purchase", 10800); b.add_cost("repair", 300)
    for v in (a, b):
        print(v.model, "总成本", v.total_cost(), "明细", v.cost_breakdown(),
              "净利", v.net_profit(), "毛利率%", v.margin_pct(),
              "库存天数", v.days_in_stock(date(2026, 12, 16)))
        print("提醒:", v.price_alert(date(2026, 12, 16)))
    print(portfolio_summary([a, b]))
    assert a.net_profit() == 2360.0
    assert b.net_profit() is None
    print("ALL CHECKS PASSED")
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
### 车商访谈提纲（定版成本口径前必问）
1. 上一辆卖掉的车，进价之外还花了哪些钱？哪笔最容易忘？
2. 现在用什么记？表格、备忘录还是脑子？多久对一次账？
3. 压库存超过多少天开始焦虑？降价决策靠什么？
4. 愿意为算清每辆车净利付多少钱一个月？年付打几折会心动？
5. 销售员能不能看进价？谁能看利润？
### 商店页面文案骨架
标题含利润核算关键词；第一张截图就是单车净利卡片；
副标题写清免费 2 辆车、无需绑卡；描述前三行只讲算清净利与库存提醒。

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
- 口径红线：成本类型与本地税费、过户口径必须访谈定版，口径错了车商一次就弃用；未售出车辆绝不计入利润。
- 权限设计：进价与利润对销售员角色隐藏，车主与管理员可见，这是车商团队付费的真实理由之一。
- 商店规则：订阅价格、试用与退款按应用商店规则明示，年付折扣不得误导；抽成计入单位经济。
- 数据安全：库存与成本是车商核心经营数据，导出功能齐备、备份可恢复，停服须提前通知并提供数据导出。
- 获客纪律：先靠商店自然搜索与车商社群，不投广告验证留存；下载多不等于付费，盯录入率与第 3 辆车转化。
- 扩围顺序：单国单平台跑通 30 个付费车商，再扩平台与国家；每个新国家重做税费口径。
