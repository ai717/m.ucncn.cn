# MoneyLab 每周巡逻 2026-12-26 成果包说明

本期入选 4 条（1 条 B 级、3 条 C 级）。英文技能包 SKILL-EN.md 未手写，按 2026-11-22 定版交构建系统自动合成；JSON 内嵌 en 镜像已扫描 0 汉字。

## 入选清单

1. Image-Charts 式图表图片 API（70 分，B 级，原型 C）
   - 分数：门槛 7 / 见效 5 / 天花板 7 / 抗风险 9
   - 模式：数据拼进 URL 返回图表图片塞进邮件报表，免费带水印、Business $99/月去水印、Enterprise $249/月。
   - 核实：TrustMRR/Stripe 2026-12-14 MRR $6,022、48 个订阅、累计约 $548K；官网定价一致。流水非利润。
   - 注意：开发者获客慢，复制者切一个报表场景带模板卖。

2. Sublo 式双语字幕插件（65 分，C 级，原型 B）
   - 分数：门槛 8 / 见效 7 / 天花板 5 / 抗风险 6
   - 模式：流媒体原字幕下叠实时翻译，覆盖 12 个平台，免费每日限量分钟、Pro €2.89/月年付。
   - 核实：TrustMRR/Stripe 2026-12-19 同步 MRR $2,445；BizPeel 2026-12-20 近 30 天 $3,913、环比 +47%。流水非利润。
   - 注意：只译已显示字幕、不碰 DRM；头部竞品约 200 万用户，切语言对或平台空白。

3. 3D-Agent 式专业软件内 AI 助手（65 分，C 级，原型 C）
   - 分数：门槛 6 / 见效 6 / 天花板 7 / 抗风险 7
   - 模式：住进 Blender 分步建可编辑模型，按提示词额度 $14~$99/月。
   - 核实：TrustMRR/Stripe 2026-12-20 同步 MRR $6,639、约 240 个订阅、累计 $41,916；官网定价一致。流水非利润，模型成本未公开。
   - 注意：复制者换一个脚本化专业软件切入，不正面打 Blender。

4. novoads 式西语优先 AI 演员广告（60 分，C 级，原型 C）
   - 分数：门槛 5 / 见效 6 / 天花板 7 / 抗风险 6
   - 模式：贴脚本选演员出 UGC 风视频广告，西语优先、$1 试用、Plus $49/月含 1,000 额度。
   - 核实：TrustMRR/Stripe 2026-12-23 MRR $4,660、157 个订阅、累计 $32,580；BizPeel 2026-12-20 近 30 天 $6,071、环比 +21%。流水非利润。
   - 注意：视频模型与投放双吃毛利，只宜切小语种或单类目小步验证；AI 广告须按平台规则标注。

## 文件清单
- moneylab-2026-12-26-patrol.json（4 项目标准 JSON，含 en 镜像）
- image-charts-chart-image-api-SKILL.md
- sublo-dual-subtitle-extension-SKILL.md
- 3d-agent-blender-ai-modeling-SKILL.md
- novoads-spanish-ai-actor-ads-SKILL.md
- 本 README

四份 SKILL.md 代码均已从成稿抽出实测跑通（见巡逻记录）。

## 本期淘汰要点（详见巡逻记录）
Snowball 与 2026-12-25 刚产出的 SuperX 同属短视频爆款工具同质化；InstantAlert 盯 Vinted 上新自动提醒，与此前 ML-0107 因未经授权操作 Vinted 被合规否决同类风险；TikMonitor 抓 TikTok 直播数据平台风险高；CaptureFlow 只有 7 个客户且与库内社媒发布工具同质化；Podcasts To Text 与库内 Podsqueeze 同属播客转文字且在挂牌出售；Krumzi、Landy AI 挂牌出售中；BulkTranscripts 批量抓 YouTube 字幕合规灰区；Screen Charm 近 30 天仅 $1,210 且与库内 Mac 工具包相邻。
