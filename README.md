# 免费 AI 与公益中转站｜2026-12-23

> 调研日期：2026-12-23（Asia/Shanghai）
>
> 今日 10 个 = 5 个新线索 + 5 个复核，仍优先公益 / 半公益。昨日报告在 [2026-12-22 存档](archive/2026-12-22/README.md)，更早见 [2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
>
> 只读取公开页面和公开配置；未注册、未登录、未充值、未调用模型。链接全部去掉返利参数，不含 API Key 或邀请码。

## 今日新线索（5 个）

| # | 入口 | 目录 / 论坛规则（二手或站方自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 1 | [GeminiRent（哈吉米）](https://gemini.rent/) | 论坛 12-23 称纯 Gemini 中转，注册送 $3，拉满 4 人解锁每日签到 $1。 | 首页 200；`/api/status` 404，未找到其他公开配置。单一论坛帖来源，未登录实测。 |
| 2 | [iMiss](https://imiss.site/) | 论坛称 GPT 0.05x / Claude 0.8x；站内公告称新用户注册并加入指定群聊可获赠 1 刀。 | 首页、`/api/status` 200；`checkin_enabled=false`、开放密码注册；公告说明活动规则以群内最新说明为准。 |
| 3 | [756777.xyz](https://756777.xyz/) | 论坛 12-22 / 12-23 称公益注册送 $20、充值 1:10，可用最新模型。 | 首页、公开设置 200：开放注册、邮箱验证开启、无邀请码、无邮箱白名单；服务条款正文为空。`/api/status` 404。 |
| 4 | [MengMaAI](https://mengmaai.pro/) | 论坛 12-23 称公益生图站，切换新程序、总池并发高，支持 API、画廊与创意广场。 | 首页 200，标题 “GPT Image 2 API”；`/api/status` 404。只有生图用途与单帖来源，免费额度未核验。 |
| 5 | [A6API](https://a6api.cc/) | 论坛 12-21 / 12-23 称注册送 1000 万 tokens、回帖再送 1000 万；站方页面是模型比价 / Token 市场。 | 主站 `a6api.cc` 200；`a6api.ai` 是跳转入口，未找到稳定公开状态接口。属于第三方 Token 交易 / 比价市场，注意共享、转售和来源不明额度风险。 |

## 今日复核（5 个）

| # | 入口 | 目录 / 站方规则（二手或自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 6 | [VSLLM（维云模型开放平台）](https://vsllm.cc/) | 目录称每日签到 / 任务领额度，覆盖 69+ 模型；上次公告称旧 API 节点 `api.vsllm.cc/v1` 有 524，临时用 `https://vsllm.cc/v1`。 | 12-23 首页、`/api/status` 200；`checkin_enabled=true`、`github_oauth=true`。签到额度数值未公开。 |
| 7 | [COCO API](https://api.cocoapi.top/) | 目录称注册送 ¥0.5、每日签到，375 个模型，覆盖 Claude / GPT / Gemini / DeepSeek / Grok / Kimi 等。 | 12-23 `/api/status` 200；`checkin_enabled=true`、`register_enabled=true`、`github_oauth=true`。公开公告有 GPT 自营号池和反滥用规则。 |
| 8 | [OmniAI](https://sub.omniai.cc/) | 论坛 12-23 称 GPT-6.3 Astra 对所有人开闸；目录称 GPT-6 系列免费公益站，注册需要 Telegram 机器人邀请码。 | 首页与公开设置 200：`registration_enabled=true`、`invitation_code_enabled=true`、`email_verify_enabled=false`；服务条款正文为空，具体模型与额度未登录确认。 |
| 9 | [NovAI](https://aiapi-pro.com/) | 透明页此前生成于 12-19：注册送 $2、14 天有效、免绑卡；5 个 free-to-call 模型；免费层每天 10 次免费模型调用、5 次/分钟。 | 12-23 首页与透明页 200；可选充值，免费层有限。最新规则以实时透明页为准。 |
| 10 | [AnyRouter](https://anyrouter.top/) | 官方文档写新用户送 $50、邀请双方各得 $50、无需信用卡；较新的目录 12-20 复核称每日签到 $25、无收费计划。 | 12-23 首页、文档 200；直连 `/api/status` 仍返回 JS 挑战页。每日签到金额来自目录说法，未登录确认。 |

## 今日变化 / 排除项

- **Hollow API（kz.ci）仍不可用**：12-23 虽有多个论坛帖子继续推荐，但 `kz.ci`、`/api/status`、`/api/v1/settings/public` 仍全部跳转到 `freedns.my/abuse.php`。不要按其帖子付款或调用。
- **新线索中未能核验的站点**：`18283745.xyz` 本次 HTTPS 连接失败；`taoye11.cn` 仍被对端中止；`url.asia` 实际是短链接生成器，`/api/status` 404，不是 API 站。
- **OpenDesign Router 不是免费站**：12-23 新进 GitHub 目录的 OpenDesign Router 是首单付费赠额度重置卡，Go 套餐首月 $8 起，无免费注册赠额，今日不列入。
- **OpenHands 的 $100 免费额度不是公益中转**：论坛 12-23 提到官方 OpenHands 免费额度；这是官方编程智能体的活动，不是第三方公益 API 站，未放进今日 10 个。
- **ArtBloom 仍暂不列入**：首页可打开，但没有可核验的公开状态接口，自动探活无结果。
- **隐私红线仍在**：OpenMinds、Jarvis 的公开协议允许将提示词、上下文、代码和模型输出用于训练、对外销售和再许可，且不另付报酬。
- **共性风险**：第三方站的“站内刀 / 积分 / 额度”通常不是现金，可能与美元没有公开换算；随时会限流、改规则或关站。不要大额预付、不要用主邮箱和复用密码、不要批量注册 / 自动刷签到 / 邀请造假 / 转售或共享账号；提示词和代码会经过中转站及其上游。

## 来源与存档

- 今日公开接口核验、GitHub 提交版本、论坛帖和排除记录见 [SOURCES.md](SOURCES.md)。
- 昨日 10 个入口见 [2026-12-22 存档](archive/2026-12-22/README.md)；更早见 [2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 今日没有注册、登录、充值或调用模型；额度数字主要来自第三方目录和社区帖子，不能视为到账或稳定性保证。HTTP 200 只表示本次读取时页面可访问。
