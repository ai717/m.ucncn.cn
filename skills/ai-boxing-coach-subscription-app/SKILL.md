---
name: "ai-boxing-coach-subscription-app"
description: "专为【AI 拳击教练订阅 App：视频分析动作技术，9.99 美元/月或 59.99 美元/年】定制的生产级商业操盘 Agent 技能包。内置契合原型 C 的核心源码脚手架、Prompt、变现物料与落地节拍。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# MoneyLab 商业落地专属操盘 Agent: AI 拳击教练订阅 App：视频分析动作技术，9.99 美元/月或 59.99 美元/年

> **资产级别**: MoneyLab Institutional Grade (Tier C，60 分，案件 ML-0122)
> **商业定位**: 只做拳击一个项目的 AI 教练 App：上传或拍摄训练视频，分析动作技术并给个性化训练指导，9.99 美元/月或 59.99 美元/年（折扣年付 29.99 美元）。对标 Brawler 经 RevenueCat/TrustMRR 核验（2026-12-12，商店抽成前毛额）：MRR 约 32,900 美元、6,500 个活跃订阅、近 30 天收入 58,800 美元。复制者应换一个单项运动切入，务实目标月入 600~2,500 美元，并预留付费投放预算。

---

## 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的该领域全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- [模式 A：极速工程落地]：提供本项目核心代码或架构脚手架；
- [模式 B：选品与痛点诊断]：剖析目标客群与现存方案的裂缝；
- [模式 C：合规与安全防线]：平台规则、数据与宣称红线；
- [模式 D：商业转化与冷启动]：提供 1 份针对目标客户的即用成交物料。
问诊先问三件事：你选的垂类人群是谁、现在用什么土办法、愿意为省时还是赚钱付费；答不清先做访谈不写代码。

---

## 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
业余拳手请不起私教逐次纠动作，通用健身 App 又不懂拳击：出拳轨迹、步法、防守空当没人指出，练得越多错得越牢。真人教练贵且约课难，视频教程不会看你的动作。

只做一个运动，把动作检查点做深：视频分析给技术评分与纠正建议，训练计划随评分调整。9.99/59.99 两档简单定价降低决策成本；应用商店搜索加短视频演示获客，付费投放放大已验证的素材。

| 指标 | 数字 | 口径 |
|---|---|---|
| 对标 MRR | 约 32,900 美元 / 6,500 订阅 | RevenueCat 核验，毛额 |
| 近 30 天 | 58,800 美元 | 核验口径，抽成前 |
| 定价 | 9.99 美元/月、59.99 美元/年 | 官网与商店口径 |
| 复制者目标 | 300~1,500 个订阅 | 务实估算 |

结论：C 级值得观察：单项运动垂类是明确切口，收入经 RevenueCat 核验、定价简单；视频动作分析有技术门槛、增长依赖付费投放、留存未披露，换运动复制时要先验证该运动人群的付费意愿。

---

## 模块三：生产级极简核心工程源码 / 数据库架构
以下 Python 标准库代码可直接运行，是本项目最小核心逻辑的参考实现：

```python
def form_score(checkpoints):
    """checkpoints: {name: (score_0_10, weight)} -> weighted 0-100 score + weakest."""
    total_w = sum(w for _, w in checkpoints.values())
    score = sum(s * w for s, w in checkpoints.values()) / total_w * 10
    weakest = min(checkpoints, key=lambda k: checkpoints[k][0])
    return round(score, 1), weakest
def punch_rate(timestamps):
    if len(timestamps) < 2:
        return 0.0
    span = timestamps[-1] - timestamps[0]
    return round((len(timestamps) - 1) / span * 60, 1) if span > 0 else 0.0
if __name__ == "__main__":
    score, weak = form_score({"guard": (6, 2), "rotation": (8, 1), "footwork": (4, 1)})
    assert score == 60.0 and weak == "footwork", (score, weak)
    assert punch_rate([0, 0.5, 1.0, 1.5]) == 120.0
    print("OK", score, weak)
```

落地时把示例数据换成真实输入，保留断言改成线上校验；先跑通最小闭环再加界面。

---

## 模块四：行业特化型 Prompt 编排链或商务备忘录
动作纠正 Prompt：输入各检查点分数与最弱项，输出：1 一句话总评 2 最弱项的纠正动作（可当场练的 1 个 drill）3 下次训练只盯一个指标；不做伤病诊断，疼痛一律提示停练就医。

成交物料要点：先给免费小样或一次完整体验，再报价；报价单写清包含、排除、修改次数与交付时间，不口头承诺。

---

## 模块五：安全合规、防封防踩坑与冷启闭环 SOP
功效与安全：动作建议不替代真人教练，涉及伤病一律提示就医。投放依赖：广告费可能吃掉大半毛收入，先算单订阅获客成本再放量。商店抽成前毛额不是到手收入，定价要预留 15%~30% 抽成。视频隐私：训练视频默认不公开、可删除。

冷启顺序：发动作纠正前后对比短视频，自然量验证后再小额投放放大；盯 7 日留存再加预算。。每一步的交付物：运动选择与动作检查点清单；可上架的评分 MVP；订阅与免费额度闭环；首批 500 个订阅与留存基线。
