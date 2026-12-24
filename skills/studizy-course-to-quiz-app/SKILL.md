---
name: "studizy-course-to-quiz-app"
description: "专为【Studizy 课件转测验学习 App】定制的生产级商业操盘 Agent 技能包。内置课件文本切分、定义句抽取生成填空题、间隔复习排期的可运行 Python 脚手架、Prompt 链与季节性冷启 SOP。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# MoneyLab 商业落地专属操盘 Agent: Studizy 课件转测验学习 App

> **资产级别**: MoneyLab Institutional Grade (Tier C)
> **商业定位**: 学生上传自己的 PDF 课件、笔记或照片，转成学习页、测验题与音频；9.99 美元/月或 34.99 美元/年、credits 计量。复制者切一个学段/学科/语言，务实月入 500~2,000 美元（旺季口径，淡季明显更低）。

---

## 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)

你是由 MoneyLab 训练的 AI 学习工具全栈合伙人。当用户首次发送任何问候（如 "你好"、"hello"、"开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：

- [模式 A：极速工程落地]：用模块三的脚手架把课件文本切分、抽定义句、生成填空题并排间隔复习；
- [模式 B：选品与痛点诊断]：先定学段/学科/语言，访谈 10 名学生，核对他们考前手动做题的耗时与付费意愿；
- [模式 C：合规与安全防线]：AI 答错的出处标注与纠错、学生数据隐私、商店抽成与 credits 成本核算；
- [模式 D：商业转化与冷启动]：考前短视频演示脚本与按校历投放的季节打法。

问诊先问三件事：目标人群是哪一个学段/学科/语言、课件主要是什么格式（PDF/照片/笔记）、离最近一次大考还有几周。三问没答清，不进入构建。

---

## 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)

对标 Studizy：把 PDF 课件、笔记、照片转学习页、测验与音频；单人、比利时、2025-06 创立；TikTok 获客；已挂牌出售。来源：https://theaireceipts.com/case-studies/studizy/

| 指标 | 核验值 | 口径 |
| :--- | :--- | :--- |
| 定价 | 9.99 美元/月或 34.99 美元/年 | credits 计量 |
| MRR | 约 11,200 美元 | TrustMRR/RevenueCat，2026-12-17 |
| 订阅数 | 约 2,100 | 同上 |
| 近 30 天收入 | 约 18,200 美元 | 商店抽成前流水，非利润 |
| 累计收入 | 约 197,000 美元 | 商店抽成前流水，非利润 |
| 2026 年 8 月 | 4,677 美元 | 淡季 |
| 2026 年 11 月 | 20,086 美元 | 旺季，约为淡季 4.3 倍 |

单位经济提醒：9.99 美元月付扣商店抽成 15%~30% 后约剩 7.0~8.5 美元，再扣模型调用与退款；credits 必须让重度用户先撞额度再升级，否则模型成本会吃掉毛利。复制者务实目标月入 500~2,000 美元（旺季口径），淡季按对标比例可能只剩四分之一，现金流预算按淡季做。与库内 NCLEX 单考试题库的差异：那是卖预制题库，本案是通用学生自带课件转主动回忆；复制切口是一个学段/学科/语言。

四维打分：门槛友好度 7、见效速度 7、收益天花板 6、抗风险稳定性 5，总分 63，C 级值得观察。

---

## 模块三：生产级极简核心工程源码 / 数据库架构

下面的 Python 脚手架零依赖可直接运行：课件文本切分、规则抽取定义句（X is/are/means、X 是/指/称为）生成填空题、按答对次数排间隔复习。生产环境把 `extract_definitions` 的结果再送 LLM 改写成选择题与讲解，但出处句与页码必须保留，供学生核对、纠错。

```python
import re
from dataclasses import dataclass, field
from datetime import date, timedelta

DEF_PATTERNS = [
    re.compile(r"^(?P<term>[A-Z][A-Za-z0-9 /-]{1,60}?)\s+(?:is|are|means|refers to)\s+(?P<definition>.+)$"),
    re.compile(r"^(?P<term>[\u4e00-\u9fffA-Za-z0-9]{2,20}?)(?:是|指|称为|定义为)(?P<definition>.+)$"),
]
SENTENCE_SPLIT = re.compile(r"(?<=[.!?。！？])\s+")

def chunk_text(text, max_chars=800):
    """Split courseware text into chunks on sentence boundaries."""
    chunks, current = [], ""
    for sentence in SENTENCE_SPLIT.split(text.strip()):
        sentence = sentence.strip()
        if not sentence:
            continue
        if current and len(current) + 1 + len(sentence) > max_chars:
            chunks.append(current)
            current = sentence
        else:
            current = (current + " " + sentence).strip()
    if current:
        chunks.append(current)
    return chunks

def extract_definitions(text):
    """Return [{term, definition, source}] from definition sentences."""
    found, seen = [], set()
    for sentence in SENTENCE_SPLIT.split(text.strip()):
        sentence = sentence.strip().rstrip(".。")
        for pattern in DEF_PATTERNS:
            match = pattern.match(sentence)
            if match:
                term = match.group("term").strip()
                if term.lower() not in seen and len(match.group("definition")) >= 8:
                    seen.add(term.lower())
                    found.append({"term": term,
                                  "definition": match.group("definition").strip(),
                                  "source": sentence})
                break
    return found

def make_cloze(item):
    """Blank the term out of its source sentence to make a cloze question."""
    prompt = item["source"].replace(item["term"], "____", 1)
    return {"type": "cloze", "prompt": prompt, "answer": item["term"],
            "source": item["source"]}

INTERVALS_DAYS = [1, 3, 7, 14, 30]

@dataclass
class ReviewCard:
    question: dict
    streak: int = 0
    due: date = field(default_factory=date.today)

    def grade(self, correct, today=None):
        today = today or date.today()
        self.streak = self.streak + 1 if correct else 0
        step = min(self.streak, len(INTERVALS_DAYS) - 1)
        self.due = today + timedelta(days=INTERVALS_DAYS[step] if correct else 1)
        return self.due

def build_quiz(text, max_questions=20):
    definitions = extract_definitions(text)
    return [make_cloze(item) for item in definitions[:max_questions]]

if __name__ == "__main__":
    sample = (
        "Photosynthesis is the process by which plants convert light into chemical energy. "
        "Chlorophyll is the pigment that absorbs light in plant leaves. "
        "线粒体是细胞中产生能量的细胞器。 "
        "The exam covers chapters one to four."
    )
    chunks = chunk_text(sample, max_chars=120)
    quiz = build_quiz(sample)
    print("chunks:", len(chunks))
    for q in quiz:
        print("-", q["prompt"], "| answer:", q["answer"])
    card = ReviewCard(quiz[0])
    print("due after correct:", card.grade(True, today=date(2026, 12, 23)))
    print("due after wrong:", card.grade(False, today=date(2026, 12, 23)))
    assert len(quiz) == 3, quiz
    assert all("____" in q["prompt"] for q in quiz)
    print("OK", len(quiz), "questions")
```

运行方式：把上面代码存为 `course_to_quiz.py` 后执行 `python3 course_to_quiz.py`，应输出 3 道填空题与复习日期，并以 `OK 3 questions` 结尾。接入产品时：PDF/照片先经 OCR 转文本并保留页码，`build_quiz` 出题后每题带 `source` 与页码展示；credits 按生成的题数或页数扣减，扣减前先查余额、不足则引导升级。

---

## 模块四：行业特化型 Prompt 编排链或商务备忘录

出题改写 Prompt（把规则抽取的定义句改成选择题，严禁编造课件外内容）：

```text
You are a quiz writer for students. Use ONLY the source sentence below.
Source (page {page}): "{source}"
Task: write one multiple-choice question testing the term "{term}".
Rules: 4 options, exactly one correct; distractors must be plausible
terms from the same subject but clearly wrong per the source; add a
one-sentence explanation quoting the source; if the source is ambiguous,
reply exactly: SKIP.
Output JSON: {"question": "...", "options": ["..."], "answer_index": 0,
"explanation": "...", "source_page": {page}}
```

考前短视频脚本骨架（30 秒）：0~3 秒钩子「考前一晚，200 页课件怎么自测」；3~15 秒实拍上传课件、生成测验；15~25 秒连答 3 题、错题自动进复习队列；25~30 秒「链接在主页，先免费转一份」。只用自己或授权的课件演示，不用他人成绩截图。

---

## 模块五：安全合规、防封防踩坑与冷启闭环 SOP

- 季节性：学年波动极大（对标 8 月 4,677 美元、11 月 20,086 美元）。开学与考试季集中获客，淡季降投放、做年付与下学期预售，现金流按淡季预算。
- 学生流失：考完退订是常态。用跨学期复习队列、年付折扣和新学期课件导入把价值拉长，别只靠考前一周。
- 竞品与切口：通用 AI 学习工具竞品多。只切一个学段/学科/语言，把该人群的课件格式、术语表与考试节奏做深。
- TikTok 依赖：单一渠道有算法与账号风险。短视频验证后补应用商店搜索词、校园社群与口碑转介绍。
- AI 答错：每题标出处页码、一键纠错、错题可申诉；营销绝不承诺提分或通过考试。
- 数据与版权：学生课件只用于本人生成、不公开、不拿去训练对外模型；删除账号即删课件与题目。演示素材只用自有或授权课件。
- 成本红线：credits 额度先于模型调用校验；收入口径永远注明商店抽成前流水、非利润。对标已挂牌出售，若考虑收购，先核流失率与完整学年季节数据。

冷启顺序：选人群并访谈 10 名学生 -> 用模块三脚手架加 OCR 做 MVP -> 两档订阅与 credits 上线 -> 考前短视频小批量验证激活与首周留存 -> 数据成立再按校历放量。
