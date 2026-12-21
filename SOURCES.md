# 2026-12-21 来源与核验记录

## 范围与方法

- 调研时间：2026-12-21（Asia/Shanghai）。
- 本次只读取公开页面、公开配置 / 状态接口、GitHub 数据快照和论坛聚合元数据；未注册、未登录、未充值、未调用模型。
- HTTP 200 只表示本次读取时页面或接口可访问，不代表站点安全、合法、稳定或额度到账。
- 今日优先公益 / 半公益；官方免费 API 的 12-20 核验在 [archive/2026-12-20/SOURCES.md](archive/2026-12-20/SOURCES.md)。
- 所有链接均去掉 `aff`、`ref`、`invite` 等参数；未收录 API Key、邀请码或返利链接。

## 今日 10 个站点的公开接口

| 站点 | 公开接口 / 入口 | 12-21 读取结果 |
| --- | --- | --- |
| VSLLM | https://vsllm.cc/ · https://vsllm.cc/api/status | 首页与状态接口 200。`checkin_enabled=true`、`github_oauth=true`。公告称旧节点 `api.vsllm.cc/v1` 有 524，临时推荐 `https://vsllm.cc/v1`。 |
| COCO API | https://api.cocoapi.top/ · https://api.cocoapi.top/api/status | 首页与状态接口 200。`checkin_enabled=true`、`github_oauth=true`。公告有 GPT 自营号池、反滥用说明。 |
| 无限可能 API | https://api.wuxiankeneng.top/ · https://api.wuxiankeneng.top/api/v1/settings/public | 首页与公开设置 200。`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、仅 @qq.com 白名单；服务条款正文为空。 |
| Redapi | https://redapi.vip/ · https://redapi.vip/api/v1/settings/public | 首页与公开设置 200。`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`；邮箱白名单 QQ / 163 / 126 / Gmail；服务条款正文为空。 |
| KEY RUO | https://www.keyruo.com/ · https://www.keyruo.com/api/v1/settings/public | 首页与公开设置 200。`registration_enabled=true`、`email_verify_enabled=true`、`linuxdo_oauth_enabled=true`、`invitation_code_enabled=false`；服务条款正文为空。 |
| OmniAI | https://sub.omniai.cc/ · https://sub.omniai.cc/api/v1/settings/public | 首页与公开设置 200。`registration_enabled=true`、`invitation_code_enabled=true`、`email_verify_enabled=false`；服务条款正文为空。 |
| RawChat 公益站 | https://new.sharedchat.cc/list/ · https://new.sharedchat.cc/frontend-api/getConfig | 首页与前端配置 200。`siteName=RawChat公益站`、`siteType=codex`、`isAuthCodex=true`。 |
| Prime Relay | https://www.primerelay.online/ · https://www.primerelay.online/api/v1/settings/public | 首页与公开设置 200。`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、仅 @qq.com；服务条款正文为空。 |
| 万家灯火 | https://wjapi.vip/ · https://wjapi.vip/api/v1/settings/public | 首页与公开设置 200。`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`；邮箱白名单 QQ / 126 / Gmail；服务条款正文为空。 |
| YisamaAPI | https://api.yisama.asia/ · https://api.yisama.asia/api/status | 首页与状态接口 200。`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`。首页自述“每天全站共享 1000 万 Token”。 |

## GitHub 快照

以下仓库在 2026-12-21 重新读取；SHA 为本次读取到的 `main` 最新提交。目录包含推广、自动探活或社区投稿，不等于事实背书。

| 仓库 | 本次读取的提交 | 用途 |
| --- | --- | --- |
| [panxunying/ai-coding-welfare](https://github.com/panxunying/ai-coding-welfare) | `5872b7cf9173ef00ac6789dd94cfc3f428980cb8` | 32 个站点及额度/门槛说明；自动探活刷新于 2026-12-21 05:43 UTC；含返利链接。 |
| [liumowan/Free-API](https://github.com/liumowan/Free-API) | `f65fd3868b44cc241b89ca59c7eec6e3161731ff` | 每日签到 / 免费分组；12-21 再次同步。 |
| [jliushi/ai-relay](https://github.com/jliushi/ai-relay) | `6d43a5d7e8737f8f9e17cb4fbd1d07a2614b5341` | 5 个公益站的实测日期、额度和工具限制。 |
| [boyan0928/ai-welfare-hub](https://github.com/boyan0928/ai-welfare-hub) | `e0c01a1526293f3980291f4530af490c2e9ceb5e` | 18 个站点的自动探活。 |
| [xiaopeng66/ai-welfare-daily](https://github.com/xiaopeng66/ai-welfare-daily) | `510e8e0a3f825eb718567fbf987175d139abd79d` | 论坛聚合快照：801 条 topic、92 条 featured；12-20 / 12-21 共 84 条近期主题。 |
| [guihuashaoxiang/FreeLLM-API-KeyHub](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub) | `6d6979a593bac73571d3fe745bae3456674098f9` | 官方免费额度和第三方站点的审慎核验；包含 YisamaAPI 的 $1 / 共享池说明。 |
| [1sh1ro/ai-api-zhongzhuan](https://github.com/1sh1ro/ai-api-zhongzhuan) | `0edb21881e1b8ea18c1ee118d89bbdddf5cfd90f` | 12-21 删除 8 个失效站点后剩余 81 个的交叉核验。 |
| [tokenforfree/free-llm](https://github.com/tokenforfree/free-llm) | `5b554fb5408290755103180c74afce3e0e999430` | 6 个站点的注册赠额 / 签到说法（未更新，仅作线索）。 |
| [bubblevv/ai-api-gongyi-nav](https://github.com/bubblevv/ai-api-gongyi-nav) | `d21f5a881b7145325f07917478db6fb6aed1e369` | 公益中转条目的交叉检查。 |

## 论坛线索

- 论坛源（与 12-20 相同）：Linux.do 福利羊毛 https://linux.do/c/welfare/36 · linux.sb https://linux.sb/ · 白嫖论坛 https://baipiao.org/bbs/ · NodeLoc 福利 https://www.nodeloc.com/c/welfare/12 · 心流 AI 社区补给站 https://vibex.iflow.cn/c/4 · NB 社区 https://www.nextbuf.com/ · 烧饼论坛 AI 区 https://sb.sb/go/ai。
- 12-21 的新线索主要来自 linux.sb、linux.do 和 baipiao.org 的福利 / 推广区；`xiaopeng66/ai-welfare-daily` 只提供标题、链接和标签，未登录、未打开所有原帖。
- 与本日核验有关的帖子：TurboRouter https://linux.sb/topic/40607 、https://linux.sb/topic/40615 ；Maxdle https://linux.sb/topic/40724 ；桃叶11 https://linux.sb/topic/40684 ；12ZX https://linux.sb/topic/40660 。

## 今日变化与排除项

| 项目 | 依据 | 处理 |
| --- | --- | --- |
| 12ZX | `panxunying` 12-21 数据 / README：改为“限编程用途”，仅开放 `/v1/responses`；“全站默认收集调用数据”；兑换的公益代币 24 小时过期。 | 保留在昨日存档，不再放进今日 10 个。 |
| 快跑AI | https://kuaipao.ai/api/status 本次返回 `checkin_enabled=false`。 | 不把它列为每日签到站。 |
| Maxdle | https://maxdle.com/api/v1/settings/public 中的《支持的国家和地区》明确不向中国大陆用户提供服务；同页条款禁止规避地区限制。 | 今日不收录；不要用代理或其他方式规避。 |
| TurboRouter | 论坛多帖称其为可签到、限时开放、严禁多号的公益站；本站首页 / 状态接口返回 Cloudflare 403。 | 只列为待核验线索，不进入今日 10 个。 |
| Penguin Go | `https://go.penguin.ooo/api/health` 首次 200，复查时首页 503；目录称其注册送 ¥10 通用 + ¥40 Gemini、每日签到 ¥100。 | 状态波动，未列入今日 10 个。 |
| OpenMinds / Jarvis | 12-20 已核：公开《服务协议》允许将提示词、代码、输出等用于训练、对外销售、再许可且不另付报酬。 | 不列入公益推荐。 |
| NovAI | 12-20 已列；透明页 12-19 生成，官方自述 $2 / 14 天、5 个免费模型、免费层每天 10 次、5 RPM。 | 保留在昨日存档；今日不重复占名额。 |

## 限制

- 第三方站的注册赠额、签到金额、可用模型和到账状态都未通过注册或调用验证；正文中已标为目录 / 社区说法。
- `站内刀`、积分、算力等不是现金，可能与美元没有公开换算，站方可随时调整；不要因额度数字大就充值或投入生产。
- 公开设置中的服务条款正文为空，顶多说明接口没有返回可读正文，不等同于站点没有条款；使用前仍应在站内确认实际条款和隐私政策。
