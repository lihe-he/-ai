# 2026-12-25 来源与核验记录

## 范围与方法

- 调研时间：2026-12-25（Asia/Shanghai）；接口状态为当日晚间最后复查。
- 本次只读取公开页面、公开配置 / 状态接口、GitHub 数据快照和论坛聚合元数据；未注册、未登录、未充值、未调用模型。
- HTTP 200 只表示本次读取时页面或接口可访问，不代表站点安全、合法、稳定或额度到账。
- 今日优先公益 / 半公益；历史报告见 [2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 所有链接均去掉 `aff`、`ref`、`invite` 等参数；未收录 API Key、邀请码或返利链接。

## 今日 10 个站点的公开接口

| 站点 | 公开接口 / 入口 | 12-25 读取结果 |
| --- | --- | --- |
| 深龙 AI | https://shenlongapi.com/ · https://shenlongapi.com/api/status | 首页、状态接口 200；`system_name=深龙 AI - 连接你的模型入口`、`version=v0.0.159`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`、`linuxdo_oauth=true`；公告 11 条。 |
| 极速AI中枢 | https://api-fast.com/ · https://api-fast.com/api/v1/settings/public | 首页、公开设置 200；`site_name=极速AI中枢`、`version=0.2.32`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`；`/api/status` 404，签到开关未公开。 |
| OpenLux | https://www.openlux.ai/ · https://www.openlux.ai/api/status | 首页、状态接口 200；`system_name=OpenLux`、`version=20261225-225838`、`checkin_enabled=false`、`github_oauth=true`、`linuxdo_oauth=true`；`/api/v1/settings/public` 404。`openlux.ai` 跳转到 `www.openlux.ai`。 |
| 崇澈 API | https://chongcheapi.com/ · https://chongcheapi.com/api/status | 首页、状态接口 200；`system_name=崇澈`、`version=v1.0.0-rc.47-219-ga699174395c-20261224`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`、`linuxdo_oauth=true`；公告 5 条。 |
| Xoras AI | https://aixoras.com/ · https://aixoras.com/api/status | 首页、状态接口 200；`system_name=Xoras`、`version=20261222-hk-media-2049`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`、`linuxdo_oauth=true`；公告 0 条。 |
| AnyRouter | https://anyrouter.top/ · https://docs.anyrouter.top/ · https://anyrouter.top/api/status | 首页、官方文档 200。状态接口 200 但返回 JS 挑战页（HTML，非 JSON），公开开关未读出。文档称注册送 $50、邀请双方各得 $50、无需信用卡。 |
| OmniAI | https://sub.omniai.cc/ · https://sub.omniai.cc/api/v1/settings/public | 首页、公开设置 200；`site_name=OmniAi`、`version=0.2.18-upstreamhdr-keylimit`、`registration_enabled=true`、`invitation_code_enabled=true`、`email_verify_enabled=false`；服务条款正文为空。 |
| NovAI | https://aiapi-pro.com/ · https://aiapi-pro.com/transparency.html | 首页、透明页 200（页面标注生成于 2026-12-24 19:10 UTC）。注册送 $2、免绑卡；5 个免费模型（glm-4.7-flash、glm-4.6v-flash、glm-4.1v-thinking-flash、cogview-3-flash、cogvideox-flash）；免费层 10 次/日、免费视频 5 次/日、充值前 5 RPM；119 个 live models。 |
| YisamaAPI | https://api.yisama.asia/ · https://api.yisama.asia/api/status | 首页、状态接口 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.52-yisama`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`；公告 19 条。首页称每天全站共享 1000 万 Token，先到先得。 |
| VSLLM | https://vsllm.cc/ · https://vsllm.cc/api/status | 首页、状态接口 200；`system_name=VSLLM`、`checkin_enabled=true`、`github_oauth=true`；公告 20 条。旧公告称 `api.vsllm.cc/v1` 曾 524，临时基址 `https://vsllm.cc/v1`（需鉴权；裸 GET 404 属正常）；未调用模型验证。 |

## GitHub 快照

以下仓库在 2026-12-25 重新读取；SHA 为本次读取到的 `main` 最新提交。目录含推广、自动探活或社区投稿，不等于事实背书。

| 仓库 | 本次读取的提交 | 用途 |
| --- | --- | --- |
| [panxunying/ai-coding-welfare](https://github.com/panxunying/ai-coding-welfare) | `31460b8a7261666a857e5071b28119d57e87fda7` | 34 个站点；较 12-24 仅新增 Pirten，其余站点额度字段未变，live 仅新增 Pirten。 |
| [liumowan/Free-API](https://github.com/liumowan/Free-API) | `0d54bfe48b2fba53c36c2fae0bdeb00e53d5ed02` | 自动同步站点数据与同步报告。 |
| [jliushi/ai-relay](https://github.com/jliushi/ai-relay) | `6d43a5d7e8737f8f9e17cb4fbd1d07a2614b5341` | 5 个公益站的实测日期和额度。 |
| [boyan0928/ai-welfare-hub](https://github.com/boyan0928/ai-welfare-hub) | `607783021b41b6ad444dcea9ba7bf8b340640cc2` | 18 个站点的自动探活。 |
| [xiaopeng66/ai-welfare-daily](https://github.com/xiaopeng66/ai-welfare-daily) | `676386c939af4e624a07f1ac1847381f78d44be0` | 论坛聚合：766 条 topic、91 条 featured；12-25 当日 62 条主题。 |
| [guihuashaoxiang/FreeLLM-API-KeyHub](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub) | `2eff04d32d90c16e74c11a274f5672ea5043e13a` | 较审慎的第三方核验；本次未见新提交。 |
| [1sh1ro/ai-api-zhongzhuan](https://github.com/1sh1ro/ai-api-zhongzhuan) | `b2eb214893c134b9d5976032855a2bc2c8ba2138` | 81 个站点的交叉核验；本次更新 LinkAGI 计费说明、Pro 系列报价和活动入口。 |
| [tokenforfree/free-llm](https://github.com/tokenforfree/free-llm) | `5b554fb5408290755103180c74afce3e0e999430` | 旧目录，仅作交叉线索（未更新）。 |
| [bubblevv/ai-api-gongyi-nav](https://github.com/bubblevv/ai-api-gongyi-nav) | `d21f5a881b7145325f07917478db6fb6aed1e369` | 公益中转条目交叉检查（未更新）。 |

## 论坛线索

- 论坛源与 12-20 至 12-24 相同：Linux.do 福利羊毛 https://linux.do/c/welfare/36 · linux.sb https://linux.sb/ · 白嫖论坛 https://baipiao.org/bbs/ · 心流 AI 社区补给站 https://vibex.iflow.cn/c/4 · NB 社区 https://www.nextbuf.com/ · 烧饼论坛 AI 区 https://sb.sb/go/ai。
- 12-25 当日新线索：深龙 AI https://linux.sb/topic/41514 、https://linux.sb/topic/41467 ；极速AI中枢 https://linux.sb/topic/41409 ；OpenLux https://linux.do/t/topic/3426724 ；崇澈 API https://linux.do/t/topic/3426744 ；Xoras AI https://linux.do/t/topic/3428313 、https://linux.do/t/topic/3422024 。
- 12-25 其他被提及的站点：OmniAI 开闸帖 https://linux.sb/topic/41040 、https://linux.sb/topic/41005 ；Pirten https://linux.sb/topic/41521 、https://linux.sb/topic/41462 、https://linux.sb/topic/41452 、https://linux.sb/topic/41438 ；`ccwu.cc`（“哈吉喵”） https://linux.sb/topic/41501 ；`pipiwangcom.com` https://linux.do/t/topic/3427027 ；`552500.xyz` https://linux.do/t/topic/3429316 ；`cssmapi.fun` https://linux.sb/topic/41476 ；Hollow API https://linux.sb/topic/40911 。
- 论坛聚合只提供标题、链接和标签；未登录，也没有逐帖打开正文核验。部分站点（如深龙 AI、极速AI中枢、OpenLux、崇澈 API）的兑换码 / 赠额规则只来自论坛帖，未登录确认。

## 今日变化与排除项

| 项目 | 依据 | 处理 |
| --- | --- | --- |
| Pirten 开发者计划 | 12-25 论坛多帖以“公益站”宣传；公开站说明为“商业编程对话数据授权合作模式，非公益服务”，仅 QQ 邮箱、18+，须签署编程对话录制与第三方有偿许可；公开设置 200。 | 不列入；列为数据换额度风险红线，不要提交代码或敏感数据。 |
| FlushAPI | 早间 `/api/status` TLS 失败；晚间复查 200：`system_name=FlushAPI`、`checkin_enabled=true`、`register_enabled=true`、`github_oauth=true`。 | 截稿前恢复，未替换今日 10 个；列为明日优先复核。 |
| Hollow API | 12-25 首页、`/api/status` 200；`system_name=Hollow API`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`；旧 `kz.ci` 仍跳 `freedns.my/abuse.php`。 | 新域名仍在线，今日未重复占 10 个名额；提醒不要使用旧域名。 |
| ccwu.cc / 哈吉喵 | 12-25 返回 DNSHE “Public Domain Name Registration Service” 页面。 | 不是 AI 中转，不列入。 |
| pipiwangcom.com / 552500.xyz / huarun.online | 12-25 TLS 连接失败。 | 无法核验，不列入。 |
| cssmapi.fun | 12-25 首页 200；`/api/status` 404。 | 没有可核的公开状态配置，不列入。 |
| 极速AI中枢 | `/api/status` 404，`/api/v1/settings/public` 200；签到 / 兑换码只见于论坛帖。 | 列入，但签到和兑换规则未登录确认。 |
| OpenLux | 官网首页写新用户注册送 $0.5（需符合条件），论坛帖称留 ID 送 3.5 元；`checkin_enabled=false`。 | 列入，两个口径不同，均未登录确认。 |
| AnyRouter | `/api/status` 200 但返回 JS 挑战页非 JSON。 | 列入复核，公开配置未读出。 |
| OpenMinds / Jarvis | 12-20 已核：公开协议允许将提示词、代码、输出等用于训练、对外销售、再许可且不另付报酬。 | 不列入公益推荐。 |

## 限制

- 第三方站的注册赠额、签到金额、可用模型和到账状态均未通过注册或调用验证；正文中已标为目录 / 社区 / 站方说法。
- `站内刀`、积分、算力等不是现金，可能与美元没有公开换算，站方可随时调整；不要因额度数字大就充值或投入生产。
- 公开设置中的服务条款正文为空，顶多说明接口没有返回可读正文，不等同于站点没有条款；使用前仍应在站内确认实际条款和隐私政策。
- “免费模型 / 免费组 / 生图公益”可能只开放指定模型、限时、限并发或只限图片；以登录后控制台与站方公告为准。
- FlushAPI 等站点的 TLS 连接在本机代理环境下会间歇失败；状态以最后一次成功读取为准，公开接口恢复不等于服务长期稳定。
