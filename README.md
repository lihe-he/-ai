# 免费 AI 与公益中转站｜2026-12-24

> 调研日期：2026-12-24（Asia/Shanghai）
>
> 今日 10 个 = 5 个新线索 / 新域名 + 5 个复核，仍优先公益 / 半公益。昨日报告在 [2026-12-23 存档](archive/2026-12-23/README.md)，更早见 [2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
>
> 只读取公开页面和公开配置；未注册、未登录、未充值、未调用模型。链接全部去掉返利参数，不含 API Key 或邀请码。

## 今日新线索 / 新域名（5 个）

| # | 入口 | 目录 / 论坛规则（二手或站方自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 1 | [Hollow API（新域名）](https://hollowapi.cv/) | 12-24 论坛把链接转到 `hollowapi.cv`，仍称公益站、注册并验证 Telegram 得额度；旧 `kz.ci` 仍指向滥用举报页。 | 新域名首页、`/api/status` 200；`system_name=Hollow API`、`checkin_enabled=false`、开放密码注册。`/api/v1/settings/public` 502；TG 绑定、签到与额度规则未登录确认。 |
| 2 | [Agentied API](https://agentied.top/) | 论坛 12-24 称公益站，覆盖国模 + GPT + Gemini + Claude；“半公益池”帖称注册 / 日签有 20+20 元额度。 | 首页、`/api/status` 200；`system_name=Agentied API`、`checkin_enabled=false`、开放密码注册；公告 11 条，12-24 有模型与线路更新。 |
| 3 | [HeyHub](https://heyhub.cn/) | 论坛 12-24 称 DeepSeek 1214 可免费用，签到还能领额度。 | 首页 200；`/api/status` 与 `/api/v1/settings/public` 都返回 401，未能读取公开配置；单一论坛来源，规则未登录确认。 |
| 4 | [SevenAI](https://sevenai.moe/) | 论坛 12-24 称新用户回帖领 $7、充值最高赠 7%，新上线 GPT-6.3 Astra 专用分组（0.1x、高缓存）。 | 首页 200；`/api/status` 404。属于低倍率商业网关的赠额活动，没有公开签到开关可核。 |
| 5 | [AlphaCode](https://alphacode.sh/) | 论坛 12-24 称 Claude / GPT / Gemini 三家额度通用，注册留言送 5 额度、有效反馈送 10–20、深度体验送 50。 | 首页 200；`/api/status` 404，未找到公开配置接口。属于商业网关的试用活动，具体发放条件以站内为准。 |

## 今日复核（5 个）

| # | 入口 | 目录 / 站方规则（二手或自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 6 | [FlushAPI](https://flushapi.fun/) | 目录称注册送 $15、支持 GitHub OAuth，16 个模型与价格公开。 | 12-24 `/api/status` 200：`checkin_enabled=true`、`register_enabled=true`、`github_oauth=true`、密码注册关闭。赠额和签到金额未登录实测。 |
| 7 | [KEY RUO](https://www.keyruo.com/) | 目录称在 Telegram 群领 100 积分兑换码；每日签到 +100，连签满 3 天起每次 +300；无需注册邀请码。 | 12-24 公开设置 200：开放注册、邮箱验证、无邀请码；服务条款正文为空。积分数字未登录确认。 |
| 8 | [Redapi（红联 API）](https://redapi.vip/) | 目录称进 QQ 群绑定注册邮箱后领 50 站内刀订阅 + 0.5 站内刀通用余额；群内可 `/签到`，无需邀请码。 | 12-24 公开设置 200，版本 2.32.1；注册和邮箱验证开启、邀请码关闭；邮箱白名单 QQ / 163 / 126 / Gmail；服务条款正文为空。 |
| 9 | [RawChat 公益站](https://new.sharedchat.cc/list/) | 目录称每日 $50 额度池、0 点自动重置，不用签到、不用充值，专供 Codex；邮箱注册。 | 12-24 首页与前端配置 200；配置中站点名为“RawChat公益站”、类型为 `codex`、`isAuthCodex=true`。每日额度池数字只见于目录。 |
| 10 | [VSLLM（维云模型开放平台）](https://vsllm.cc/) | 目录称每日签到 / 任务领额度，覆盖 Claude、GPT、Gemini、DeepSeek、Qwen、GLM、Kimi 等 69+ 模型；此前公告称旧节点 `api.vsllm.cc/v1` 有 524，临时用 `https://vsllm.cc/v1`。 | 12-24 首页、`/api/status` 200；`checkin_enabled=true`、`github_oauth=true`。签到额度数值未公开。 |

## 今日变化 / 排除项

- **Hollow API 换了地址**：旧域名 `kz.ci` 仍全部跳转到 `freedns.my/abuse.php`；12-24 论坛改用 `hollowapi.cv`，该域名首页和状态接口自报 Hollow API。不要向旧域名付款或调用，新域名也请先在站内确认条款。
- **域名误判**：论坛 12-24 提到的 `us.ci` 实际是 DNSHE 公共域名注册服务，不是 AI 中转；`552500.xyz` 本次 TLS 失败，`moyuhut.top`（NBAPI）返回 525。另 `kuaipao.pro` 的 `/api/status` 显示 `checkin_enabled=false`，只有帖子里的注册赠额，不是每日签到站。
- **复核中掉线**：KKtoken 12-24 `/api/status` 返回 522，今日不再列入 10 个。此前它的 `/api/status` 显示签到开启。
- **OpenOrange 属官方试用**：论坛 12-24 称注册送 $20 AI 额度 + 小机器，需 90 天 GitHub 或 Apple 账号验证；这不是公益中转站，未放进今日 10 个。
- **隐私红线仍在**：OpenMinds、Jarvis 的公开协议允许将提示词、上下文、代码和模型输出用于训练、对外销售和再许可，且不另付报酬。
- **共性风险**：第三方站的“站内刀 / 积分 / 额度”通常不是现金，可能与美元没有公开换算；随时会限流、改规则或关站。不要大额预付、不要用主邮箱和复用密码、不要批量注册 / 自动刷签到 / 邀请造假 / 转售或共享账号；提示词和代码会经过中转站及其上游。

## 来源与存档

- 今日公开接口核验、GitHub 提交版本、论坛帖和排除记录见 [SOURCES.md](SOURCES.md)。
- 昨日 10 个入口见 [2026-12-23 存档](archive/2026-12-23/README.md)；更早见 [2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 今日没有注册、登录、充值或调用模型；额度数字主要来自第三方目录和社区帖子，不能视为到账或稳定性保证。HTTP 200 只表示本次读取时页面可访问。
