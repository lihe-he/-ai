# 免费 AI 与公益中转站｜2026-12-25

> 调研日期：2026-12-25（Asia/Shanghai）
>
> 今日 10 个 = 5 个新线索 + 5 个复核，仍优先公益 / 半公益。昨日报告在 [2026-12-24 存档](archive/2026-12-24/README.md)，更早见 [2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
>
> 只读取公开页面和公开配置；未注册、未登录、未充值、未调用模型。链接全部去掉返利参数，不含 API Key 或邀请码。

## 今日新线索（5 个）

| # | 入口 | 目录 / 论坛规则（二手或站方自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 1 | [深龙 AI](https://shenlongapi.com/) | 12-25 论坛称“领鸡蛋 5 刀 + 回帖再送 $2”，腾讯云直供、最低 0.12x。 | 首页、`/api/status` 200；`system_name=深龙 AI - 连接你的模型入口`、`version=v0.0.159`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`、`linuxdo_oauth=true`；公告 11 条。领鸡蛋 / 回帖送 $2 是论坛活动，签到开关关闭。 |
| 2 | [极速AI中枢](https://api-fast.com/) | 12-25 站长帖称发兑换码，费率低至 0.04x，每天签到再省一笔。 | 首页、`/api/v1/settings/public` 200；`site_name=极速AI中枢`、`version=0.2.32`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`；`/api/status` 404，签到开关未公开，兑换码 / 签到规则以论坛帖为准。 |
| 3 | [OpenLux](https://www.openlux.ai/) | 12-25 论坛称客户端 GPT-4o 免费用，留 ID 送 3.5 元体验额度。 | 首页、`/api/status` 200；`system_name=OpenLux`、`checkin_enabled=false`、`github_oauth=true`、`linuxdo_oauth=true`；`/api/v1/settings/public` 404。官网首页写新用户注册送 $0.5 额度（需符合条件），与论坛“留 ID 送 3.5 元”口径不同，均未登录确认。 |
| 4 | [崇澈 API（ChongChe API）](https://chongcheapi.com/) | 12-25 论坛称 100+ 模型、0.1x 起，L 站新用户可领体验金，圣诞节充值多送 10%。 | 首页、`/api/status` 200；`system_name=崇澈`、`version=v1.0.0-rc.47-219-ga699174395c-20261224`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`、`linuxdo_oauth=true`；公告 5 条，含圣诞充值活动。体验金与返赠金额未登录确认。 |
| 5 | [Xoras AI](https://aixoras.com/) | 12-24/25 论坛称注册送 $5 额度、GPT-6.3 0.16x；视频模型降价，Seedance 2.6 上线。 | 首页、`/api/status` 200；`system_name=Xoras`、`version=20261222-hk-media-2049`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`、`linuxdo_oauth=true`；公告 0 条。注册送 $5、倍率与视频价格均来自论坛帖，未登录确认。 |

## 今日复核（5 个）

| # | 入口 | 目录 / 站方规则（二手或自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 6 | [AnyRouter](https://anyrouter.top/) · [官方文档](https://docs.anyrouter.top/) | 官方文档 200：新用户注册送 $50、邀请双方各得 $50、无需信用卡；旧目录称每日签到 $25，无收费计划。 | 12-25 首页、官方文档 200；`/api/status` 200 但返回 JS 挑战页（非 JSON），无法读出公开开关；签到、赠额和邀请奖励未登录实测。 |
| 7 | [OmniAI](https://sub.omniai.cc/) | 12-25 论坛仍有“GPT-6.3 开闸”帖；此前目录称公益站，注册需邀请码。 | 首页、`/api/v1/settings/public` 200；`site_name=OmniAi`、`version=0.2.18-upstreamhdr-keylimit`、`registration_enabled=true`、`invitation_code_enabled=true`、`email_verify_enabled=false`；服务条款正文为空。签到开关未读取。 |
| 8 | [NovAI](https://aiapi-pro.com/) · [透明页](https://aiapi-pro.com/transparency.html) | 此前目录称注册送 $2、14 天、免绑卡、5 个免费模型、免费层每日 10 次 / 5 RPM；可选充值。 | 透明页 200（页内标注生成于 2026-12-24 19:10 UTC）：注册送 $2、免绑卡、5 个免费模型（10 次/日，免费视频 5 次/日）、充值前 5 RPM、119 个 live models；未登录确认到账。 |
| 9 | [YisamaAPI](https://api.yisama.asia/) | 首页称每天全站共享 1000 万 Token，先到先得；无需会员、按量付费。 | 首页、`/api/status` 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.52-yisama`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`；公告 19 条。签到额度与共享池到账未登录确认。 |
| 10 | [VSLLM（维云模型开放平台）](https://vsllm.cc/) | 目录称约 69+ 模型，每日签到 / 任务领额度；旧公告称 `api.vsllm.cc/v1` 曾 524，临时基址 `https://vsllm.cc/v1`（需鉴权）。 | 首页、`/api/status` 200；`system_name=VSLLM`、`checkin_enabled=true`、`github_oauth=true`；公告 20 条。签到额度数值未公开；未调用模型验证。 |

## 今日变化 / 排除项

- **Pirten 是数据换额度，不是公益站**：论坛 12-25 多帖以“公益站 / 无限量免费 GPT-6.3-Astra”宣传 [Pirten 开发者计划](https://free.pirten.com/)，但站方写明是“商业编程对话数据授权合作模式，非公益服务”；仅支持 QQ 邮箱、须满 18 岁并签署编程对话录制与第三方有偿许可协议，数据存法国 / 美国 OVH，仅纯文本、仅个人非敏感项目。不要为免费额度提交代码或敏感数据；未放进今日 10 个。
- **FlushAPI 截稿前恢复**：早间 `/api/status` 多次 TLS 失败；晚间最后复查恢复 200，`system_name=FlushAPI`、`checkin_enabled=true`、`register_enabled=true`、`github_oauth=true`。今日 10 个已定稿，暂列候补，明日优先复核。
- **Hollow API 新域名仍在线**：`hollowapi.cv` 12-25 首页、`/api/status` 200，`system_name=Hollow API`、`checkin_enabled=false`、开放密码注册；旧 `kz.ci` 仍跳 `freedns.my/abuse.php`。今日未重复占 10 个名额；仍请先确认归属和条款。
- **域名误判 / 不收录**：论坛“哈吉喵中转”指向 `ccwu.cc`，实际返回 DNSHE 公共域名注册页，不是 AI 中转；`pipiwangcom.com`、`552500.xyz`、`huarun.online` 本次 TLS 连接失败；`cssmapi.fun` 首页 200 但 `/api/status` 404，未找到可核的公开配置。
- **隐私红线仍在**：OpenMinds、Jarvis 的公开协议允许将提示词、上下文、代码和模型输出用于训练、对外销售和再许可，且不另付报酬。
- **共性风险**：第三方站的“站内刀 / 积分 / 额度”通常不是现金，可能与美元没有公开换算；随时会限流、改规则或关站。不要大额预付、不要用主邮箱和复用密码、不要批量注册 / 自动刷签到 / 邀请造假 / 转售或共享账号；提示词和代码会经过中转站及其上游。

## 来源与存档

- 今日公开接口核验、GitHub 提交版本、论坛帖和排除记录见 [SOURCES.md](SOURCES.md)。
- 昨日 10 个入口见 [2026-12-24 存档](archive/2026-12-24/README.md)；更早见 [2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 今日没有注册、登录、充值或调用模型；额度数字主要来自第三方目录、社区帖子和站方公开页，不能视为到账或稳定性保证。HTTP 200 只表示本次读取时页面可访问。
