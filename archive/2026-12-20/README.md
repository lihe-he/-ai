# 免费 AI 与公益中转站｜10 个入口速查

> 调研日期：2026-12-20（Asia/Shanghai）  
> 只列 10 个入口；不是排行榜，也不构成安全、合规、稳定性或额度到账的背书。  
> 未注册账号、未登录、未充值、未调用模型 API。本文不收录 API Key、邀请码或返利链接。

## 一眼看懂

| 类型 | 数量 | 入口 |
| --- | ---: | --- |
| 官方免费 API | 4 | Google Gemini API、Groq、智谱 BigModel、腾讯云 TokenHub |
| 第三方公益 / 签到中转 | 5 | AgentRouter、AnyRouter、12ZX API、ChatflowsAI、DoCode |
| 半公益 / 混合模式 | 1 | NovAI |

**优先顺序**：要稳定，先用官方免费层；第三方站只用免费额度做无敏感数据的体验，不要当生产服务。

## 一、官方免费 API（4 个）

| 入口 | 当前官方规则（2026-12-20 读取） | 注意 |
| --- | --- | --- |
| [Google AI Studio / Gemini API](https://aistudio.google.com/) · [定价](https://aistudio.google.com/docs/pricing) · [限流](https://aistudio.google.com/docs/rate-limits) | 有 Free tier。定价页的 Free Tier 列标为 `Free of charge` 的模型包括 Gemini 3.8 Flash、3.6 Flash、3.5 Flash-Lite、3.1 Flash-Lite、4 Hydrogen / Helium、Gemma 4 等；RPM / TPM / RPD 随模型和项目变化。 | 官方定价表把免费层的输入/输出标为可能用于改进 Google 产品；不要提交敏感数据。更强模型可能不在免费层。 |
| [Groq Cloud](https://console.groq.com/) · [限流](https://console.groq.com/docs/rate-limits) | 有 Free Plan。官方表按模型列出 RPM / RPD / TPM / TPD；例如 `openai/gpt-oss-120b` 为 10 RPM、100 RPD、8K TPM、200K TPD。 | 每个模型限额不同；以 Console 的实时表为准，不适合高并发。 |
| [智谱 BigModel](https://bigmodel.cn/) · [模型总览](https://docs.bigmodel.cn/cn/guide/start/model-overview) · [定价](https://docs.bigmodel.cn/cn/guide/start/pricing) | 官方模型总览把 GLM-4.7-Flash、GLM-4.6V-Flash、GLM-4.5-Flash、GLM-4.1V-Thinking-Flash、GLM-4-Flash-250414、GLM-Z1-Flash 等列为免费模型；GLM-4-Flash-250414 的定价表输入/输出均写“免费”。 | 不是所有名字带 Flash 的模型都免费，例如 GLM-5.3-Flash 是付费模型；请使用文档列出的精确模型 ID，并查看并发限制。 |
| [腾讯云 TokenHub 新人免费体验包](https://cloud.tencent.com/document/product/1823/130053) | 官方页（更新于 2026-12-07）写：语言模型提供 100 万 Tokens 免费体验额度，有效期 1 年；同页注明免费额度在主账号维度生效、同账号模型共享额度、每个模型仅可领取一次。本期活动截止 2026-12-31，后续可能延续或调整。 | 免费额度用尽后，若未开启后付费，服务会自动停止。领取入口、资格和最终到账以控制台为准。 |

## 二、第三方公益 / 签到中转（5 个）

以下站点出现在多个 GitHub 导航或中文论坛里，且 2026-12-20 的首页或公开配置可访问。**“注册送多少、签到送多少”主要是第三方目录的说法，不是本次注册实测。** “站内刀 / 积分 / 额度”通常不是现金，也不等于美元。

| 入口 | 目录 / 社区说法（二手） | 本次公开核验（2026-12-20） |
| --- | --- | --- |
| [AgentRouter](https://agentrouter.org/) · [官方备用入口](https://ps.air-outer.com/) · [公开状态](https://agentrouter.org/api/status) | 6 个 GitHub 目录收录；目录多称注册赠额约 $100、每日签到 $25。公开状态显示 GitHub、LinuxDo OAuth 均开启；不同目录对账号年限、邀请额的说法不一致。 | 官网、官方备用域和公开状态 API 均为 200；官方公告称只支持编程客户端，非编程用途可能进入 probation 分组；Claude / GPT 每日分批限量；明确禁止批量注册、自动刷量、转售/共享、虚假邀请。 |
| [AnyRouter](https://anyrouter.top/) · [文档](https://docs.anyrouter.top/) | 官方文档写新用户送 $50、邀请双方各得 $50、无需信用卡；较新的目录在 12-20 复核后写每日签到 $25、无收费计划。旧目录另有 $75–$100 和 LinuxDO 等级门槛等说法。 | 首页 200；文档 200；直连 `/api/status` 返回的是 JS 挑战页，未能自行读出 JSON。签到金额来自第三方目录复核，未登录确认。 |
| [12ZX API](https://api.12zx.net/) | 目录称“完全公益，每天签到送 $100”；论坛 12 月 16–17 日有帖子称 GPT-6.3 Astra 仍可用。 | 首页 200，标题为“12ZX AI中转”；未找到可读的公开条款或签到页，额度未实测。 |
| [ChatflowsAI](https://ai.chatflowsai.com/) | 目录称注册赠 $200、每日签到 $100；另一目录称控制台每日签到 50 站内刀，另有 Telegram 机器人 3 额度/小时、每日 24 次。 | 首页与公开设置 200；公开配置显示开放注册但需要邀请码、LinuxDO 登录可用；公开设置中的服务条款正文为空。注册邀请码需向站方渠道领取，本次未领取。 |
| [DoCode](https://docode.cc/) | 3 个目录收录；目录多称注册送 50 站内刀，填邀请码可再加；没有可靠的每日签到承诺。 | 首页与公开配置 200；公开配置 `checkin_enabled=false`（当前没有每日签到）、需要邮箱验证。**它不是现阶段的签到站**。 |

## 三、半公益 / 混合模式（1 个）

| 入口 | 官方免费层（站点自述，2026-12-19 生成） | 提醒 |
| --- | --- | --- |
| [NovAI](https://aiapi-pro.com/) · [透明页](https://aiapi-pro.com/transparency.html) · [llms.txt](https://aiapi-pro.com/llms.txt) | 注册送 $2，14 天有效、免绑卡；5 个 free-to-call 模型；免费层每天 10 次免费模型调用、5 次/分钟；免费额度在 UTC+8 零点重置。另有可选充值。 | 免费层有限、付费可选，属于混合模式而不是纯公益；免费层也有 5 RPM 限制。未进行付款或实际调用测试。 |

## 避坑提醒（不计入上面的 10 个）

- **不要把 OpenMinds 和 Jarvis 当普通公益站。** 两家公开设置中的《服务协议》写明：用户授权后，站点可对提示词、上下文、代码、附件、模型回复等进行筛选、清洗、标注和加工，用于模型训练、微调、蒸馏、评测、数据产品制作、对外销售及再许可，且不另付报酬。不要向它们提交代码、密钥或任何隐私数据。
- **Happy Code 有地区限制。** 其公开服务条款 / 使用政策明确不向中国大陆、香港、澳门、台湾地区的个人或实体提供服务。不要用代理或其他方式规避。
- **一些“官方免费”信息已经过时。** GitHub Models 已于 2026-07-30 全量退役；Mistral 的 Free 模式只含 Vibe / Studio 额度，API 请求会返回 402；Cerebras 只有 $5、30 天有效的试用，没有永久免费层；Hugging Face 免费用户没有每月 Included Credits。
- **第三方站不是生产服务。** 它们可能随时改规则、限流、删库或关站；目录中“可用 / 到账”只是他人的记录。不要大额预付、不要用主邮箱和复用密码、不要批量注册 / 自动刷签到 / 邀请造假 / 转售或共享账号；发送到中转站的提示词和代码，中转站及其上游都可见。

## 怎么选

- **只想要稳定免费 Token**：优先 Gemini API、Groq、智谱 BigModel、腾讯云 TokenHub。
- **想体验编程类公益额度**：AgentRouter 的公开规则最完整，但限制也最多；AnyRouter 文档写 $50 注册额度；12ZX、ChatflowsAI 的额度主要来自目录说法；DoCode 目前没有签到。
- **想要“每天有一点、付费可选”**：看 NovAI 的免费层，先用完免费额度，不要因为“充值后不限速”就预付。
- **处理私有代码或客户数据**：用官方 API 或本地模型，不要用任何第三方中转。

## 来源与复现

官方文档、公开状态接口、GitHub 目录的提交版本、论坛板块、HTTP 核验结果和排除项都记录在 [SOURCES.md](SOURCES.md)。

本次只读取公开页面 / 公开配置，没有注册、登录、充值或调用模型。HTTP 200 只说明当时页面可访问，不等于安全、稳定、合法或额度到账。第三方站点的注册门槛和额度规则变化很快，使用前请以站方当前页面为准。
