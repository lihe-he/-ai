# 免费 AI 与公益中转站｜2026-12-22

> 调研日期：2026-12-22（Asia/Shanghai）
>
> 今日仍只列 10 个，优先公益 / 半公益；其中 9 个此前未进入主榜，另复核老牌 AgentRouter。昨日报告在 [2026-12-21 存档](archive/2026-12-21/README.md)，更早在 [2026-12-20 存档](archive/2026-12-20/README.md)。
>
> 只读取公开页面和公开配置；未注册、未登录、未充值、未调用模型。链接全部去掉返利参数，不含 API Key 或邀请码。

## 签到 / 积分 / 免费组（6 个）

| # | 入口 | 目录 / 站方规则（二手或自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 1 | [AgentRouter（老牌复核）](https://agentrouter.org/) | 目录称注册约 $100、每日签到 $25；需 GitHub / LinuxDo 登录，部分目录对账号年限要求说法冲突。 | 首页、`/api/status`、官方备用域 200。官方公告仍称只支持编程客户端、Claude / GPT 分批限量，并禁止批量注册、自动刷量、转售共享和虚假邀请。 |
| 2 | [FlushAPI](https://flushapi.fun/) | 目录称注册送 $15、支持 GitHub OAuth，16 个模型与价格公开。 | 首页、`/api/status`、`/api/pricing` 均 200；`checkin_enabled=true`、`github_oauth=true`，密码注册关闭。赠额和签到金额未实测。 |
| 3 | [KKtoken AI](https://kktoken.cc/) | 目录称注册送 $75、每日签到 $20，按输入/输出各 $1 / 百万 tokens 计价；Anthropic 和 OpenAI 双协议。 | 首页、`/api/status` 200；`checkin_enabled=true`、`github_oauth=true`、密码注册关闭。未登录确认额度。 |
| 4 | [CheapCodex](https://api.cheapcodex.online/) | 目录称通过邀请链接注册送 $20、每日签到 $20，支持 OpenAI / Anthropic / Codex 三种协议。 | 首页、公开设置 200；公开设置显示开放注册、邮箱验证、邀请码字段关闭，邮箱仅接受 QQ / Gmail；服务条款正文为空。每日签到金额只见于目录。 |
| 5 | [NOFX](https://nofxone.com/zh-CN) | 官方页面称签到、做 APP 体验任务可领 API 积分；目录称每日签到 +5 积分、Discord +5、邀请 +5、发 X 过审 +20；无需密码、无需绑卡。 | 旧域名 `nofx.one/zh-CN` 跳转到 `nofxone.com/zh-CN`，页面 200 并显示“签到、完成 APP 体验任务”说明；具体积分数字未登录复核。 |
| 6 | [Penguin Go](https://go.penguin.ooo/) | 目录称注册送 ¥10 通用 + ¥40 Gemini 专用额度（合计 ¥50），每日签到 ¥100；默认走 PenguinHarness，OpenAI / Anthropic 直连协议需 VIP 或申请。 | 首页、`/api/health` 12-22 均 200（12-21 首页曾出现 503）；只有单一 GitHub 目录来源，额度未实测。 |

## 注册赠额 / 免费组 / 官方试用（4 个）

| # | 入口 | 目录 / 站方规则（二手或自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 7 | [Matrix](https://matrix.mzsjai.com/) | 目录称邀请注册送 600 积分，个人实名再送 2000 积分；统一 API 网关 + 开源应用商店，无每日签到。 | 首页、`/api/health` 200；积分数字来自目录，未注册或实名实测。 |
| 8 | [Claude Agent](https://claudeagent.com.cn/) | 目录称限时“福利组”可体验 DeepSeek、GLM、MiniMax 的 Flash 模型；Claude 官转按量计费。 | 首页、`/api/status` 200；`checkin_enabled=false`、开放注册。免费组模型和期限以站内公告为准。 |
| 9 | [Codex Relay](https://codex-relay.codes/) | 目录称注册可获得 $10 API 额度；无每日签到。 | 首页、`/api/status` 200；`checkin_enabled=false`、开放注册、LinuxDO OAuth（等级 1）可用、邮箱验证关闭。公开设置显示隐私政策和用户协议开关均关闭。 |
| 10 | [蚂蚁数科 MaaS（DTMaaS）](https://maas.antdigital.com/) | 官方公开规格：Token Plan for Agent 免费版为 ¥0 / 月，含 1,000 积分；不是签到型公益站。 | 首页、`https://maas.antdigital.com/api/v1/agent-credit/specs` 200，返回 Free 计划 1,000 积分、¥0。模型调用仍需登录后创建对应 API Key，未实测。 |

## 今日变化 / 排除项

- **今日论坛的新公益线索大多暂时不可用**：Hollow API（`kz.ci`）已跳转到 `freedns.my/abuse.php`；羊驼公益（`yt8.top`）、`apichatgpt.org`、`huarun.online` 本次 TLS 连接失败；`taoye11.cn` 连接被中止。均未进入今日 10 个。
- **纯付费站点不收录**：12-22 新增的川行 PicklePort 被较审慎目录核实为纯商业预付费、无免费额度或免费模型，因此不列入公益清单。
- **Penguin Go 恢复访问**：12-21 首页曾 503，12-22 首页和健康接口恢复 200；但规则仅单一目录来源，仍需自行核实到账和可用模型。
- **ArtBloom 暂不列入**：首页能打开，但公开状态接口缺失、自动探活无结果；没有足够证据确认当前赠额。
- **隐私红线仍在**：OpenMinds、Jarvis 的公开协议允许将提示词、上下文、代码和模型输出用于训练、对外销售和再许可，且不另付报酬；不要当普通公益站。
- **共性风险**：第三方站的“站内刀 / 积分 / 额度”通常不是现金，可能与美元没有公开换算；随时会限流、改规则或关站。不要大额预付、不要用主邮箱和复用密码、不要批量注册 / 自动刷签到 / 邀请造假 / 转售或共享账号；提示词和代码会经过中转站及其上游。

## 来源与存档

- 今日公开接口核验、GitHub 提交版本、论坛帖和排除记录见 [SOURCES.md](SOURCES.md)。
- 昨日 10 个入口见 [2026-12-21 存档](archive/2026-12-21/README.md)；最初含官方免费 API 的版本见 [2026-12-20 存档](archive/2026-12-20/README.md)。
- 今日没有注册、登录、充值或调用模型；额度数字主要来自第三方目录和社区帖子，不能视为到账或稳定性保证。HTTP 200 只表示本次读取时页面可访问。
