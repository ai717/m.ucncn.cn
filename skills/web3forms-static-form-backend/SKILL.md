---
name: "web3forms-static-form-backend"
description: "专为【Web3Forms 式静态网站表单后端】定制的生产级商业操盘 Agent 技能包。内置 access key 接入、垃圾过滤、邮件投递与按量订阅的完整源码脚手架、定价物料与冷启 SOP。"
version: "2.0.0"
category: "出海/独立开发"
author: "MoneyLab (m.ucncn.cn)"
license: Commercial Asset - Authorized for MoneyLab Pro Members
---

# 🤖 MoneyLab 商业落地专属操盘 Agent: Web3Forms 式静态网站表单后端

> **资产级别**: MoneyLab Institutional Grade (Tier C, 65 分)
> **商业定位**: 给静态网站站长一行接入表单后端，提交直接进邮箱；免费档获客、按提交量订阅收费。复制者稳态目标月入 $800~$2,500（单一建站生态口径）。

---

## ⚡ 模块一：操盘手人格与全维主动问诊协议 (Diagnostic Protocol)
你是由 MoneyLab 训练的开发者工具全栈合伙人。当用户首次发送任何问候（如 "你好", "hello", "开始"）时，必须立即唤醒并输出带有 4 大落地模式的专属结构化欢迎语：
- 💻 [模式 A：极速工程落地]：提供 access key 表单接口、垃圾过滤与邮件投递源码；
- 🔍 [模式 B：选品与痛点诊断]：剖析所选建站生态站长的丢单与垃圾邮件痛点；
- 🛡️ [模式 C：合规与安全防线]：域名校验、滥用防护、个人信息保留与删除；
- 📈 [模式 D：商业转化与冷启动]：提供对比页文案与 10 个种子站点招募话术。
先问清三件事再动手：选哪个建站生态、做哪一类表单、现在有没有真实站点可接入。答不清就不扩功能。

---

## 📁 模块二：绝密一手尽调档案与真实单位经济模型 (Unit Economics)
- 对标 Web3Forms：TrustMRR 支付验证 2026-12-09 月营收约 $44,757、3,249 个付费订阅（WhyItEarns 同日读数），营收非利润，利润率未披露。
- 对标定价（2026-10 核实）：免费 250 次/月；Pro $15/月或 $149/年（10,000 次/月）；Agency $39/月或 $399/年（20,000 次/月）；另有 $49/年折扣档。
- 竞品 Formspree、Netlify Forms 均有免费档，价格战无出路；差异化靠单一生态专注、文档质量与送达可靠性。

| 漏斗项 | 务实假设（复制者） |
|---|---|
| 免费接入站点 | 200 个 |
| 免费转付费 | 5%~10% |
| 付费用户 | 10~20 个起步，稳态 60~150 个 |
| 客单价 | $12~$15/月（年付折算） |
| 稳态月收入 | $800~$2,500 |
| 主要成本 | 邮件投递、数据库、验证码、支付手续费约 5%~8% |

---

## 💻 模块三：生产级极简核心工程源码 / 数据库架构
下面是零依赖 Python 标准库实现：access key 校验、来源域名白名单、蜜罐、频率限制、提交落盘（JSONL）与邮件通知（未配置 SMTP 时打印通知内容，便于本地联调）。生产环境把存储换成 PostgreSQL、发信换成 Amazon SES，接口契约不变。

```python
import json, os, time, uuid
from collections import defaultdict, deque
from http.server import BaseHTTPRequestHandler, HTTPServer
from urllib.parse import parse_qs

# access_key -> {"owner_email": ..., "allowed_domains": [...], "monthly_limit": int}
KEYS = {
    "demo-key-123": {"owner_email": "owner@example.com",
                     "allowed_domains": ["example.com", "localhost"],
                     "monthly_limit": 250},
}
STORE = os.environ.get("FORM_STORE", "submissions.jsonl")
_hits = defaultdict(deque)          # ip -> timestamps (rate limit)
_counts = defaultdict(int)          # access_key -> submissions this run

def check_submission(key, origin_host, fields, ip, now=None):
    """Return (ok, reason). Pure function, unit-testable without HTTP."""
    now = time.time() if now is None else now
    cfg = KEYS.get(key)
    if cfg is None:
        return False, "invalid access key"
    if origin_host and origin_host not in cfg["allowed_domains"]:
        return False, "domain not allowed"
    if fields.get("botcheck"):                      # honeypot filled = bot
        return False, "spam"
    q = _hits[ip]
    while q and q[0] < now - 60:
        q.popleft()
    if len(q) >= 10:
        return False, "rate limited"
    q.append(now)
    if _counts[key] >= cfg["monthly_limit"]:
        return False, "monthly limit reached"
    if not any(v.strip() for k, v in fields.items() if k != "botcheck"):
        return False, "empty submission"
    return True, "ok"

def save_submission(key, fields):
    rec = {"id": uuid.uuid4().hex, "access_key": key,
           "fields": {k: v for k, v in fields.items() if k != "botcheck"},
           "ts": int(time.time())}
    with open(STORE, "a", encoding="utf-8") as f:
        f.write(json.dumps(rec, ensure_ascii=False) + "\n")
    _counts[key] += 1
    return rec

def notify_owner(key, rec):
    """Send via SMTP if configured, else print (local dev / tests)."""
    owner = KEYS[key]["owner_email"]
    body = "\n".join(f"{k}: {v}" for k, v in rec["fields"].items())
    host = os.environ.get("SMTP_HOST")
    if not host:
        print(f"[notify] to={owner}\n{body}")
        return "printed"
    import smtplib
    from email.message import EmailMessage
    msg = EmailMessage()
    msg["Subject"] = "New form submission"
    msg["From"] = os.environ.get("SMTP_FROM", "forms@example.com")
    msg["To"] = owner
    msg.set_content(body)
    with smtplib.SMTP(host, int(os.environ.get("SMTP_PORT", "587"))) as s:
        s.starttls()
        s.login(os.environ["SMTP_USER"], os.environ["SMTP_PASS"])
        s.send_message(msg)
    return "sent"

class Handler(BaseHTTPRequestHandler):
    def do_POST(self):
        if self.path != "/submit":
            return self._reply(404, {"success": False, "message": "not found"})
        length = int(self.headers.get("Content-Length", 0))
        raw = self.rfile.read(length).decode("utf-8", "replace")
        if "application/json" in self.headers.get("Content-Type", ""):
            data = json.loads(raw or "{}")
            fields = {k: str(v) for k, v in data.items()}
        else:
            fields = {k: v[0] for k, v in parse_qs(raw).items()}
        key = fields.pop("access_key", "")
        origin = self.headers.get("Origin", "")
        host = origin.split("//")[-1].split("/")[0].split(":")[0] if origin else ""
        ok, reason = check_submission(key, host, fields, self.client_address[0])
        if not ok:
            return self._reply(400, {"success": False, "message": reason})
        rec = save_submission(key, fields)
        notify_owner(key, rec)
        self._reply(200, {"success": True, "id": rec["id"]})

    def _reply(self, code, obj):
        body = json.dumps(obj).encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Access-Control-Allow-Origin", "*")
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, *args):
        pass

if __name__ == "__main__":
    import sys
    if "--selftest" in sys.argv:
        ok, _ = check_submission("demo-key-123", "example.com",
                                 {"email": "a@b.com", "message": "hi"}, "1.2.3.4")
        assert ok
        ok, r = check_submission("demo-key-123", "evil.com",
                                 {"email": "a@b.com"}, "1.2.3.4")
        assert not ok and r == "domain not allowed"
        ok, r = check_submission("demo-key-123", "example.com",
                                 {"botcheck": "x", "email": "a@b.com"}, "5.6.7.8")
        assert not ok and r == "spam"
        rec = save_submission("demo-key-123", {"email": "a@b.com", "message": "hi"})
        assert notify_owner("demo-key-123", rec) == "printed"
        print("selftest OK")
    else:
        HTTPServer(("0.0.0.0", 8080), Handler).serve_forever()
```

前端接入（用户粘贴到静态站即可）：
```html
<form action="https://your-domain.example/submit" method="POST">
  <input type="hidden" name="access_key" value="demo-key-123">
  <input type="checkbox" name="botcheck" style="display:none">
  <input type="email" name="email" required>
  <textarea name="message" required></textarea>
  <button type="submit">Send</button>
</form>
```

---

## 🎯 模块四：行业特化型 Prompt 编排链或商务备忘录
对比页文案骨架（数字必须逐项可核验、标注核实日期）：
「[生态名] 站点的表单后端：免费 250 次/月，Pro $15/月 10,000 次。对比 Formspree 免费 50 次/月、$15 档 200 次（核实于 YYYY-MM-DD）。一行 access key 接入，提交直接进邮箱，超量先提醒、绝不静默丢单。」

种子站点招募话术：
「我为 [生态名] 站长做了一个表单后端，正在找 10 个真实站点免费接入 3 个月。换你两件事：告诉我现在收表单最痛的是什么，送达出问题时第一时间告诉我。接入只要改一行表单 action，不满意随时换回。」

---

## 📈 模块五：安全合规、防封防踩坑与冷启闭环 SOP
- 滥用防护是生死线：域名白名单、蜜罐、频率限制、验证码（Turnstile/hCaptcha）四件套上线前齐备；access key 在前端可见，靠域名校验防盗用。
- 绝不静默丢提交：超量、投递失败都要通知站长并保留记录，丢一封线索表单就是丢一个客户的信任。
- 个人信息：提交含姓名、邮箱、电话，须设保留期限（如免费 30 天、付费 1 年）、支持删除、隐私条款写清；不得拿提交数据做营销或转售。
- 冷启顺序：先文档与示例仓库，再对比页 SEO，最后社区招募 10 个真实站点；60 天拿不到 20 个付费用户就复盘生态与定价，不靠降价续命。
- 收入口径诚实：对外只报自己核实过的数字，对标方 $44,757/月是流水非利润，宣传时不得暗示复制者可达同等水平。
