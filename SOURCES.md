# 2026-12-23 来源与核验记录

## 范围与方法

- 调研时间：2026-12-23（Asia/Shanghai）。
- 本次只读取公开页面、公开配置 / 状态接口、GitHub 数据快照和论坛聚合元数据；未注册、未登录、未充值、未调用模型。
- HTTP 200 只表示本次读取时页面或接口可访问，不代表站点安全、合法、稳定或额度到账。
- 今日优先公益 / 半公益；历史报告见 [2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 所有链接均去掉 `aff`、`ref`、`invite` 等参数；未收录 API Key、邀请码或返利链接。

## 今日 10 个站点的公开接口

| 站点 | 公开接口 / 入口 | 12-23 读取结果 |
| --- | --- | --- |
| GeminiRent（哈吉米） | https://gemini.rent/ | 首页 200；`/api/status` 404；未找到其他可读公开配置。 |
| iMiss | https://imiss.site/ · https://imiss.site/api/status | 首页、状态接口 200；`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`、GitHub / LinuxDO OAuth 关闭。公告称新用户完成注册并加入指定群聊后可获赠 1 刀；邀请人也得 1 刀。 |
| 756777.xyz | https://756777.xyz/ · https://756777.xyz/api/v1/settings/public | 首页、公开设置 200；`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`promo_code_enabled=false`，邮箱白名单为空；服务条款正文为空。`/api/status` 404。 |
| MengMaAI | https://mengmaai.pro/ | 首页 200，标题 “GPT Image 2 API”；`/api/status` 404。未找到公开额度或签到接口。 |
| A6API | https://a6api.cc/ · https://a6api.ai/ | `a6api.cc` 主站 200（模型广场 / 比价中心）；`a6api.ai` 是跳转入口，页面 200；未找到稳定公开状态接口。 |
| VSLLM（维云模型开放平台） | https://vsllm.cc/ · https://vsllm.cc/api/status | 首页与状态接口 200；`system_name=VSLLM`、`checkin_enabled=true`、`github_oauth=true`。 |
| COCO API | https://api.cocoapi.top/ · https://api.cocoapi.top/api/status | 状态接口 200；`system_name=COCO API`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`github_oauth=true`。 |
| OmniAI | https://sub.omniai.cc/ · https://sub.omniai.cc/api/v1/settings/public | 首页、公开设置 200；`registration_enabled=true`、`invitation_code_enabled=true`、`email_verify_enabled=false`；服务条款正文为空。 |
| NovAI | https://aiapi-pro.com/ · https://aiapi-pro.com/transparency.html | 首页、透明页 200；透明页此前生成于 12-19，列有 $2 / 14 天、5 个免费模型、免费层每天 10 次、5 RPM。 |
| AnyRouter | https://anyrouter.top/ · https://docs.anyrouter.top/ | 首页、文档 200；官方文档写新用户送 $50、邀请双方各得 $50、无需信用卡；`/api/status` 此前直连返回 JS 挑战页。 |

## GitHub 快照

以下仓库在 2026-12-23 重新读取；SHA 为本次读取到的 `main` 最新提交。目录含推广、自动探活或社区投稿，不等于事实背书。

| 仓库 | 本次读取的提交 | 用途 |
| --- | --- | --- |
| [panxunying/ai-coding-welfare](https://github.com/panxunying/ai-coding-welfare) | `bb2eb7a78eb14164d564af31180a86d30a6f2b2e` | 33 个站点及额度/门槛；新增 OpenDesign Router（付费，未列入今日 10 个）；含返利链接。 |
| [liumowan/Free-API](https://github.com/liumowan/Free-API) | `07816d91d219f7f3bd75c275e0bd7f4077cd1ef6` | 每日签到 / 免费分组；12-23 同步，站点数仍为 31。 |
| [jliushi/ai-relay](https://github.com/jliushi/ai-relay) | `6d43a5d7e8737f8f9e17cb4fbd1d07a2614b5341` | 5 个公益站的实测日期和额度。 |
| [boyan0928/ai-welfare-hub](https://github.com/boyan0928/ai-welfare-hub) | `486d8a44e9c0f42bf2aaae0536c2492da37967c3` | 18 个站点的自动探活。 |
| [xiaopeng66/ai-welfare-daily](https://github.com/xiaopeng66/ai-welfare-daily) | `8c9cd2f6569c31f03a64eecff16f86ae1227f88c` | 论坛聚合：775 条 topic、89 条 featured；12-23 当日 35 条主题。 |
| [guihuashaoxiang/FreeLLM-API-KeyHub](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub) | `442a754fe625745aafe820df97cbaeca90dbaeb2` | 12-23 更新，向第三方中转盘点加入 OmniAI 条目；较审慎的交叉核验。 |
| [1sh1ro/ai-api-zhongzhuan](https://github.com/1sh1ro/ai-api-zhongzhuan) | `dc1fe7e4c64bb20ea1bda14bfe840d1340b044ac` | 81 个站点的交叉核验。 |
| [tokenforfree/free-llm](https://github.com/tokenforfree/free-llm) | `5b554fb5408290755103180c74afce3e0e999430` | 旧目录，仅作交叉线索（未更新）。 |
| [bubblevv/ai-api-gongyi-nav](https://github.com/bubblevv/ai-api-gongyi-nav) | `d21f5a881b7145325f07917478db6fb6aed1e369` | 公益中转条目交叉检查。 |

## 论坛线索

- 论坛源与 12-20 / 12-21 / 12-22 相同：Linux.do 福利羊毛 https://linux.do/c/welfare/36 · linux.sb https://linux.sb/ · 白嫖论坛 https://baipiao.org/bbs/ · NodeLoc 福利 https://www.nodeloc.com/c/welfare/12 · 心流 AI 社区补给站 https://vibex.iflow.cn/c/4 · NB 社区 https://www.nextbuf.com/ · 烧饼论坛 AI 区 https://sb.sb/go/ai。
- 12-23 当日新线索：GeminiRent https://linux.sb/topic/41140 ；iMiss https://linux.sb/topic/41081 ；MengMaAI https://linux.do/t/topic/3413543 ；A6API https://linux.do/t/topic/3413577 ；OpenHands 官方 $100 额度 https://linux.do/t/topic/3415040 ；`18283745.xyz` https://linux.do/t/topic/3414465 ；`url.asia`（实际跳转到一个短链服务）https://linux.sb/topic/41005 。
- 12-23 论坛仍有多条帖子推荐 `kz.ci`（Hollow API），例如 https://linux.sb/topic/41118 和 https://linux.sb/topic/41050 。
- 论坛聚合只提供标题、链接和标签；未登录，也没有逐帖打开正文核验。

## 今日变化与排除项

| 项目 | 依据 | 处理 |
| --- | --- | --- |
| Hollow API（kz.ci） | 12-23 请求 `https://kz.ci/`、`/api/status`、`/api/v1/settings/public` 仍全部跳转到 `freedns.my/abuse.php`，返回 200 的滥用举报页。 | 不收录；尽管多条论坛帖继续推荐，也不要付款或调用。 |
| 18283745.xyz / taoye11.cn | 12-23 `18283745.xyz` 出现 TLS EOF；`taoye11.cn` 连接被对端中止。 | 无法核验，不列入。 |
| url.asia | 首页 200 是“免费短链接生成器”；`/api/status` 404。 | 不是 API 站，不能把论坛短链当公益入口。 |
| OpenDesign Router | 12-23 新加入 `panxunying` 列表；公开说明为付费 Go 套餐（首月 $8 起）并在首单后送额度重置卡；`credits` 中没有免费注册额度。 | 不是免费站，不列入。 |
| OpenHands | 12-23 论坛帖称官方 OpenHands 提供 $100 免费额度；官网首页 200。 | 是官方编程智能体活动，不是公益中转，未放进今日 10 个。 |
| ArtBloom | 首页和 `/usage` 可访问，但 `/api/status`、`/api/v1/settings/public` 404，自动探活无结果。 | 暂不列入。 |
| OmniAI 更新 | 12-23 论坛帖称 GPT-6.3 Astra “对所有人开闸”；同一日公开设置仍显示 `invitation_code_enabled=true`。 | 复核列入，但提醒注册仍需邀请码，模型开放范围以站内为准。 |
| OpenMinds / Jarvis | 12-20 已核：公开《服务协议》允许将提示词、代码、输出等用于训练、对外销售、再许可且不另付报酬。 | 不列入公益推荐。 |

## 限制

- 第三方站的注册赠额、签到金额、可用模型和到账状态均未通过注册或调用验证；正文中已标为目录 / 社区说法。
- `站内刀`、积分、算力等不是现金，可能与美元没有公开换算，站方可随时调整；不要因额度数字大就充值或投入生产。
- 公开设置中的服务条款正文为空，顶多说明接口没有返回可读正文，不等同于站点没有条款；使用前仍应在站内确认实际条款和隐私政策。
- “免费模型 / 免费组 / 生图公益”可能只开放指定模型、限时、限并发或只限图片；以登录后控制台与站方公告为准。
