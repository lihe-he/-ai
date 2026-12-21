# 来源与核验记录

## 范围与方法

- 调研时间：2026-12-20（Asia/Shanghai）。
- 方法：直接读取官方文档、官网首页、公开配置 / 状态 API、GitHub 目录与论坛聚合数据。
- 未做：账号注册、登录、充值、调用模型、提交提示词。
- HTTP 200 只表示当时页面或接口可访问；不代表站点安全、合法、稳定或赠额到账。
- 第三方目录大量使用 `aff` / `ref` 返利链接。本报告全部改为不带参数的首页或官方文档链接；没有收录任何邀请码。

## 官方来源

| 用途 | 链接 | 读取到的关键信息 |
| --- | --- | --- |
| Gemini 免费层模型 | https://aistudio.google.com/docs/pricing | Free Tier 列标有 `Free of charge` 的模型包括 Gemini 3.8 Flash、3.6 Flash、3.5 Flash-Lite、3.1 Flash-Lite、4 Hydrogen / Helium、Gemma 4 等；部分模型无免费层。 |
| Gemini 限流 | https://aistudio.google.com/docs/rate-limits | 限流按项目生效，维度包括 RPM、TPM、RPD，具体数值随模型和项目变化。 |
| Groq Free Plan | https://console.groq.com/docs/rate-limits | 官方表区分 Free Plan / Developer Plan；样例 `openai/gpt-oss-120b`：10 RPM、100 RPD、8K TPM、200K TPD。 |
| 智谱免费模型清单 | https://docs.bigmodel.cn/cn/guide/start/model-overview | 总览把 GLM-4.7-Flash、GLM-4.6V-Flash、GLM-4.5-Flash、GLM-4.1V-Thinking-Flash、GLM-4-Flash-250414、GLM-Z1-Flash 等列为免费模型。 |
| 智谱定价 | https://docs.bigmodel.cn/cn/guide/start/pricing | 定价表显示 GLM-4-Flash-250414、GLM-Z1-Flash 的输入/输出为“免费”；GLM-5.3-Flash 等为付费。 |
| 腾讯云 TokenHub 新人免费体验包 | https://cloud.tencent.com/document/product/1823/130053 | 页面更新于 2026-12-07；语言模型 100 万 Tokens、1 年；同页注明主账号维度、模型共享额度、每个模型一次；本期活动截止 2026-12-31。 |
| NovAI 透明页 | https://aiapi-pro.com/transparency.html | 页面生成于 2026-12-19 19:10 UTC；$2 注册额度、14 天、免绑卡；5 个免费模型；免费层每天 10 次免费模型调用、5 次/分钟；UTC+8 零点重置。 |
| NovAI llms.txt | https://aiapi-pro.com/llms.txt | 标注 Canonical facts as of 2026-12-04；与透明页一致，并写明可选充值。 |

## 第三方入口的公开核验

| 站点 | 入口 / 公开接口 | 本次看到的内容 |
| --- | --- | --- |
| AgentRouter | https://agentrouter.org/ · https://ps.air-outer.com/ · https://agentrouter.org/api/status | 官网、官方备用域和公开状态 API 均为 200。公告写明只支持编程客户端、部分模型分批限量、禁止批量注册 / 自动刷量 / 转售共享 / 虚假邀请，并给出备用域名。 |
| AnyRouter | https://anyrouter.top/ · https://docs.anyrouter.top/ | 首页 200；文档 200，写新用户送 $50、邀请双方各得 $50、无需信用卡；直连 `/api/status` 返回 JS 挑战页。目录 `guihuashaoxiang/FreeLLM-API-KeyHub` 于 12-20 复核称签到 $25、无收费计划。 |
| 12ZX API | https://api.12zx.net/ | 首页 200，标题“12ZX AI中转”；额度数字只见于目录 `jliushi/ai-relay`，论坛聚合数据在 12-16 / 12-17 有相关帖子。 |
| ChatflowsAI | https://ai.chatflowsai.com/ · https://ai.chatflowsai.com/api/v1/settings/public | 首页与公开设置 200；配置显示 `registration_enabled=true`、`invitation_code_enabled=true`、`linuxdo_oauth_enabled=true`；公开设置里的服务条款正文为空。 |
| DoCode | https://docode.cc/ · https://docode.cc/api/status | 首页与公开状态 200；配置显示 `checkin_enabled=false`、`password_register_enabled=true`、`email_verification=true`、`register_enabled=true`。 |
| NovAI | https://aiapi-pro.com/ | 首页 200；透明页、llms.txt 均可读（见上）。 |

## GitHub 目录与数据快照

下列仓库在 2026-12-20 读取；提交 SHA 是本次读取到的 `main` 最新提交。它们含推广链接、自动探活或社区投稿，**均不作为事实背书**。

| 仓库 | 本次读取的提交 | 用途 |
| --- | --- | --- |
| [panxunying/ai-coding-welfare](https://github.com/panxunying/ai-coding-welfare) | `9407d938ede81a22efd092dba6971ab74e52b25a` | 32 个站点、额度/门槛字段、自动探活数据；含返利链接。 |
| [liumowan/Free-API](https://github.com/liumowan/Free-API) | `86feed08332b0cea0d0354627362bb35b9410762` | 30+ 站点的签到 / 注册赠送分组。 |
| [jliushi/ai-relay](https://github.com/jliushi/ai-relay) | `592f8203391000c7fc7e036e8118106e159805d8` | 5 个站点的实测日期、额度、模型与配置说明。 |
| [boyan0928/ai-welfare-hub](https://github.com/boyan0928/ai-welfare-hub) | `0bb86c8676993e2ad2324dbcd45ae8f9a73ca445` | 18 个站点及自动探活结果。 |
| [bubblevv/ai-api-gongyi-nav](https://github.com/bubblevv/ai-api-gongyi-nav) | `d21f5a881b7145325f07917478db6fb6aed1e369` | 51 个公益中转条目的交叉检查。 |
| [tokenforfree/free-llm](https://github.com/tokenforfree/free-llm) | `5b554fb5408290755103180c74afce3e0e999430` | 6 个站点的注册赠额 / 签到说法。 |
| [xiaopeng66/ai-welfare-daily](https://github.com/xiaopeng66/ai-welfare-daily) | `fb9a6bf189b1fb2009a20477bd8d9e82d72f6ea7` | 7 个中文论坛的福利帖聚合；本次快照含 777 条 topic、92 条 featured。 |
| [guihuashaoxiang/FreeLLM-API-KeyHub](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub) | `6aa1ddff2981a3cd28a2a299d373a98b33d244e9` | 对官方免费额度与第三方站做较审慎的交叉核验；12-20 更新 AnyRouter 条目。 |
| [1sh1ro/ai-api-zhongzhuan](https://github.com/1sh1ro/ai-api-zhongzhuan) | `3ebf0fac029f06b8679290d1c9f5c0a1f17e4791` | 89 个站点的价格、状态与风险标注。 |
| [CYBIRD-D/FREE-LLM-API-Provider](https://github.com/CYBIRD-D/FREE-LLM-API-Provider) | `dbf7c9c8288cc1b2a3abb61e2d8297f6aabe9fc2` | 官方平台的免费额度 / 已取消额度的对照。 |

## 论坛来源

这些论坛的福利 / 推广区有大量活动帖，也有站长自荐和返利内容；只作为线索，不逐帖背书。`xiaopeng66/ai-welfare-daily` 的抓取清单和本次快照覆盖：

- Linux.do 福利羊毛：https://linux.do/c/welfare/36
- linux.sb：https://linux.sb/ （抓取其福利、推广等板块）
- 白嫖论坛：https://baipiao.org/bbs/
- NodeLoc 福利：https://www.nodeloc.com/c/welfare/12
- 心流 AI 社区补给站：https://vibex.iflow.cn/c/4
- NB 社区：https://www.nextbuf.com/
- 烧饼论坛 AI 区：https://sb.sb/go/ai

## 已排除 / 已过时的条目

| 条目 | 2026-12-20 核验 | 结论 |
| --- | --- | --- |
| GitHub Models | https://docs.github.com/en/github-models | 官方写明自 2026-07-30 起全量退役，playground、模型目录、推理 API、BYOK 均不可用。 |
| Mistral API | https://docs.mistral.ai/admin/billing-usage/usage-limits | Free 模式只含 Vibe / Studio 的月度额度，不含 API 使用；API 请求会以 HTTP 402 失败。 |
| Cerebras | https://inference-docs.cerebras.ai/support/rate-limits | 官方 FAQ：没有永久免费层；只有 $5、30 天有效的 Free Trial 额度。 |
| Hugging Face Inference Providers | https://huggingface.co/docs/inference-providers/pricing | 免费用户没有 Included Monthly Credits；PRO 用户为每月 $2。 |
| OpenMinds / Jarvis | https://openminds.one/api/v1/settings/public · https://jarvisai.to/api/v1/settings/public | 公开《服务协议》允许将提示词、上下文、代码、附件、模型输出等用于训练、对外销售和再许可，且不另付报酬；不适合作为普通免费站使用。 |
| Happy Code | https://happycodeai.com/api/v1/settings/public | 公开条款写明不向中国大陆、香港、澳门、台湾地区提供；不要规避地区限制。 |
| 目录中已失效 / 变样的域名 | `onomeo.com` 404；`gorouter.app` 404；`tabitoken.com` 现为 ChatGPT 订阅销售；`mirasim.ai` 跳转到 `mira.pro`；`omnirush.ai` 已不是目录描述的 API 福利站；`justwoker.icu` 522；`pmcat.top` 530；`blockrun.ai` 产品定位已变化。 | 说明导航目录的条目会过期，不能直接照抄。 |

## 限制

- 第三方站的“注册赠额、每日签到金额、可用模型、是否到账”均未通过注册或调用验证；正文已明确标为目录 / 社区说法。
- 官方页面也会更新。使用前请以链接页面和你的控制台为准，并检查是否需要实名、绑定付款方式、地区限制或自动转后付费。
- “站内刀 / 积分 / 额度”不是现金，可能无法提现，也可能被站方调整；不要因为看起来额度很大就充值或投入生产。
