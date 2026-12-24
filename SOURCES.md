# 2026-12-24 来源与核验记录

## 范围与方法

- 调研时间：2026-12-24（Asia/Shanghai）。
- 本次只读取公开页面、公开配置 / 状态接口、GitHub 数据快照和论坛聚合元数据；未注册、未登录、未充值、未调用模型。
- HTTP 200 只表示本次读取时页面或接口可访问，不代表站点安全、合法、稳定或额度到账。
- 今日优先公益 / 半公益；历史报告见 [2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 所有链接均去掉 `aff`、`ref`、`invite` 等参数；未收录 API Key、邀请码或返利链接。

## 今日 10 个站点的公开接口

| 站点 | 公开接口 / 入口 | 12-24 读取结果 |
| --- | --- | --- |
| Hollow API | https://hollowapi.cv/ · https://hollowapi.cv/api/status | 新域名首页、状态接口 200；`system_name=Hollow API`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`。`/api/v1/settings/public` 502。旧 `https://kz.ci/` 仍跳转到 `freedns.my/abuse.php`。 |
| Agentied API | https://agentied.top/ · https://agentied.top/api/status | 首页、状态接口 200；`system_name=Agentied API`、版本 `v1.0.0-rc.45`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`；公告 11 条，12-24 有模型与线路更新。 |
| HeyHub | https://heyhub.cn/ | 首页 200；`/api/status` 与 `/api/v1/settings/public` 均返回 401 JSON，未读取到公开配置。 |
| SevenAI | https://sevenai.moe/ | 首页 200；`/api/status` 返回 404。 |
| AlphaCode | https://alphacode.sh/ | 首页 200；`/api/status` 返回 404。 |
| FlushAPI | https://flushapi.fun/ · https://flushapi.fun/api/status | 状态接口 200；`system_name=FlushAPI`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`。 |
| KEY RUO | https://www.keyruo.com/ · https://www.keyruo.com/api/v1/settings/public | 公开设置 200；`site_name=KEY RUO`、版本 `0.2.30`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`；服务条款正文为空。 |
| Redapi | https://redapi.vip/ · https://redapi.vip/api/v1/settings/public | 公开设置 200；`site_name=红联 API`、版本 `2.32.1`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`；服务条款正文为空。 |
| RawChat 公益站 | https://new.sharedchat.cc/list/ · https://new.sharedchat.cc/frontend-api/getConfig | 首页、前端配置 200；配置中 `siteName=RawChat公益站`、`siteType=codex`、`isAuthCodex=true`。 |
| VSLLM | https://vsllm.cc/ · https://vsllm.cc/api/status | 首页、状态接口 200；`system_name=VSLLM`、`checkin_enabled=true`、`github_oauth=true`。 |

## GitHub 快照

以下仓库在 2026-12-24 重新读取；SHA 为本次读取到的 `main` 最新提交。目录含推广、自动探活或社区投稿，不等于事实背书。

| 仓库 | 本次读取的提交 | 用途 |
| --- | --- | --- |
| [panxunying/ai-coding-welfare](https://github.com/panxunying/ai-coding-welfare) | `3441b62bed91a7de72a1a10012c4b9a0b27c8f01` | 33 个站点及额度 / 门槛；自动探活刷新于 2026-12-24 06:09 UTC。 |
| [liumowan/Free-API](https://github.com/liumowan/Free-API) | `07816d91d219f7f3bd75c275e0bd7f4077cd1ef6` | 每日签到 / 免费分组。 |
| [jliushi/ai-relay](https://github.com/jliushi/ai-relay) | `6d43a5d7e8737f8f9e17cb4fbd1d07a2614b5341` | 5 个公益站的实测日期和额度。 |
| [boyan0928/ai-welfare-hub](https://github.com/boyan0928/ai-welfare-hub) | `c4186788871c53544c25c2d2de96582105219654` | 18 个站点的自动探活。 |
| [xiaopeng66/ai-welfare-daily](https://github.com/xiaopeng66/ai-welfare-daily) | `fd95aa9f774749da9b81d30149da5d7803a0856f` | 论坛聚合：776 条 topic、89 条 featured；12-24 当日 42 条主题。 |
| [guihuashaoxiang/FreeLLM-API-KeyHub](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub) | `2eff04d32d90c16e74c11a274f5672ea5043e13a` | 12-24 新增 BG / bansos.gratis 条目；较审慎的第三方核验。 |
| [1sh1ro/ai-api-zhongzhuan](https://github.com/1sh1ro/ai-api-zhongzhuan) | `dc1fe7e4c64bb20ea1bda14bfe840d1340b044ac` | 81 个站点的交叉核验。 |
| [tokenforfree/free-llm](https://github.com/tokenforfree/free-llm) | `5b554fb5408290755103180c74afce3e0e999430` | 旧目录，仅作交叉线索（未更新）。 |
| [bubblevv/ai-api-gongyi-nav](https://github.com/bubblevv/ai-api-gongyi-nav) | `d21f5a881b7145325f07917478db6fb6aed1e369` | 公益中转条目交叉检查。 |

## 论坛线索

- 论坛源与 12-20 至 12-23 相同：Linux.do 福利羊毛 https://linux.do/c/welfare/36 · linux.sb https://linux.sb/ · 白嫖论坛 https://baipiao.org/bbs/ · NodeLoc 福利 https://www.nodeloc.com/c/welfare/12 · 心流 AI 社区补给站 https://vibex.iflow.cn/c/4 · NB 社区 https://www.nextbuf.com/ · 烧饼论坛 AI 区 https://sb.sb/go/ai。
- 12-24 当日新线索：HeyHub https://linux.sb/topic/41299 ；Agentied API https://linux.sb/topic/41298 、https://linux.sb/topic/41295 、https://sb.sb/t/30826/ ；SevenAI https://linux.do/t/topic/3418568 ；AlphaCode https://linux.do/t/topic/3420715 ；Hollow API 新域名相关帖 https://linux.sb/topic/40911 。
- 12-24 其他被提及的站点：`us.ci` https://linux.do/t/topic/3422315 （实际为 DNSHE 公共域名注册服务）；`552500.xyz` https://linux.do/t/topic/3421274 ；NBAPI / `moyuhut.top` https://linux.do/t/topic/3420605 与 https://linux.do/t/topic/3418789 ；`kuaipao.pro` https://linux.do/t/topic/3421901 ；OpenOrange https://linux.sb/topic/41231 。
- 论坛聚合只提供标题、链接和标签；未登录，也没有逐帖打开正文核验。

## 今日变化与排除项

| 项目 | 依据 | 处理 |
| --- | --- | --- |
| Hollow API 新域名 | 12-24 首页、`/api/status` 200，自报 `Hollow API`；旧 `kz.ci` 仍全部跳至 `freedns.my/abuse.php`。 | 今日列入新域名，但提醒用户先确认归属和规则，不要使用旧域名。 |
| us.ci | 12-24 返回的是 “Public Domain Name Registration Service \| DNSHE” 页面，`/api/status` 404。 | 不是 AI 中转，不列入。 |
| 552500.xyz / moyuhut.top | `552500.xyz` TLS 连接失败；`moyuhut.top` 返回 525 SSL handshake failed。 | 无法核验，不列入。 |
| KKtoken AI | 12-24 `/api/status` 返回 522。 | 复核中掉线，今日移出 10 个。 |
| kuaipao.pro | `/api/status` 200 但 `checkin_enabled=false`；论坛仅有注册赠 $10 帖。 | 不是每日签到站，不列入。 |
| OpenOrange | 首页 200，官方称 Private Computers for AI Agents；论坛称需 90 天 GitHub 或 Apple 验证后送 $20 额度 + 小机器。 | 是官方试用，非公益中转，未列入。 |
| Agentied API | 论坛“半公益池_日签+注册送”帖；公开 `/api/status` 的 `checkin_enabled=false`。 | 列入但明确日签可能走站外渠道，未登录确认。 |
| OpenMinds / Jarvis | 12-20 已核：公开《服务协议》允许将提示词、代码、输出等用于训练、对外销售、再许可且不另付报酬。 | 不列入公益推荐。 |

## 限制

- 第三方站的注册赠额、签到金额、可用模型和到账状态均未通过注册或调用验证；正文中已标为目录 / 社区说法。
- `站内刀`、积分、算力等不是现金，可能与美元没有公开换算，站方可随时调整；不要因额度数字大就充值或投入生产。
- 公开设置中的服务条款正文为空，顶多说明接口没有返回可读正文，不等同于站点没有条款；使用前仍应在站内确认实际条款和隐私政策。
- “免费模型 / 免费组 / 生图公益”可能只开放指定模型、限时、限并发或只限图片；以登录后控制台与站方公告为准。
