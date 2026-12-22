# 2026-12-22 来源与核验记录

## 范围与方法

- 调研时间：2026-12-22（Asia/Shanghai）。
- 本次只读取公开页面、公开配置 / 状态接口、GitHub 数据快照和论坛聚合元数据；未注册、未登录、未充值、未调用模型。
- HTTP 200 只表示本次读取时页面或接口可访问，不代表站点安全、合法、稳定或额度到账。
- 今日优先公益 / 半公益；历史报告见 [2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 所有链接均去掉 `aff`、`ref`、`invite` 等参数；未收录 API Key、邀请码或返利链接。

## 今日 10 个站点的公开接口

| 站点 | 公开接口 / 入口 | 12-22 读取结果 |
| --- | --- | --- |
| AgentRouter | https://agentrouter.org/ · https://agentrouter.org/api/status · https://ps.air-outer.com/ | 三处均 200；`system_name=Agent Router`、版本 `init-20261216-54e56f1d`，公告 19 条；公告仍包含仅支持编程客户端、分批限量、禁止批量注册 / 自动刷量 / 转售共享 / 虚假邀请。 |
| FlushAPI | https://flushapi.fun/ · https://flushapi.fun/api/status · https://flushapi.fun/api/pricing | 首页、状态、价格接口均 200；`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`。 |
| KKtoken AI | https://kktoken.cc/ · https://kktoken.cc/api/status | 首页与状态接口 200；`system_name=KKtoken AI`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`。 |
| CheapCodex | https://api.cheapcodex.online/ · https://api.cheapcodex.online/api/v1/settings/public | 首页与公开设置 200。`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`promo_code_enabled=false`，邮箱白名单 QQ / Gmail；服务条款正文为空。`/api/status` 404，`/v1/models` 401。 |
| NOFX | https://nofx.one/zh-CN · https://nofxone.com/zh-CN | 旧域名跳转到 nofxone.com，页面 200；页面自述签到、完成 APP 体验任务可领 API 积分、无需绑卡。没有公开状态接口可核对具体积分数。 |
| Penguin Go | https://go.penguin.ooo/ · https://go.penguin.ooo/api/health | 12-22 首页与健康接口 200；12-21 首页曾 503。`panxunying` 12-22 自动探活为 online；规则数字只来自目录。 |
| Matrix | https://matrix.mzsjai.com/ · https://matrix.mzsjai.com/api/health | 首页与健康接口 200。积分、实名奖励与邀请规则来自目录；未找到可公开读取的额度接口。 |
| Claude Agent | https://claudeagent.com.cn/ · https://claudeagent.com.cn/api/status | 首页与状态接口 200；`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`。 |
| Codex Relay | https://codex-relay.codes/ · https://codex-relay.codes/api/status | 首页与状态接口 200；`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`、`linuxdo_oauth=true`（最低等级 1）、`email_verification=false`、`privacy_policy_enabled=false`、`user_agreement_enabled=false`。 |
| 蚂蚁数科 MaaS | https://maas.antdigital.com/ · https://maas.antdigital.com/api/v1/agent-credit/specs | 首页与公开规格接口 200。返回的 `Free` 计划 `creditAmount=1000.0`、`priceMonthly=0`、`currency=CNY`。模型调用需登录并创建 API Key，本次未调用。 |

## GitHub 快照

以下仓库在 2026-12-22 重新读取；SHA 为本次读取到的 `main` 最新提交。目录含推广、自动探活或社区投稿，不等于事实背书。

| 仓库 | 本次读取的提交 | 用途 |
| --- | --- | --- |
| [panxunying/ai-coding-welfare](https://github.com/panxunying/ai-coding-welfare) | `aa1f78504eb0b599f888a0f53c5db66e1d338f5b` | 32 个站点及额度/门槛；自动探活刷新于 2026-12-22 00:53 UTC。 |
| [liumowan/Free-API](https://github.com/liumowan/Free-API) | `f65fd3868b44cc241b89ca59c7eec6e3161731ff` | 每日签到 / 免费分组；与 12-21 相同，未新增。 |
| [jliushi/ai-relay](https://github.com/jliushi/ai-relay) | `6d43a5d7e8737f8f9e17cb4fbd1d07a2614b5341` | 5 个公益站的实测日期和额度。 |
| [boyan0928/ai-welfare-hub](https://github.com/boyan0928/ai-welfare-hub) | `a406551ff054769a9a13ddc05d112c3620f9caa1` | 18 个站点的自动探活。 |
| [xiaopeng66/ai-welfare-daily](https://github.com/xiaopeng66/ai-welfare-daily) | `5313c08fb28e42e23408ab92b1bdca934d11cf01` | 论坛聚合：794 条 topic、93 条 featured；12-22 当日 47 条主题。 |
| [guihuashaoxiang/FreeLLM-API-KeyHub](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub) | `fc6b605a67ea4a087d74be099ff75aadc0645f7e` | 较审慎的第三方核验；12-22 新增 PicklePort 条目（纯付费、不收录）。 |
| [1sh1ro/ai-api-zhongzhuan](https://github.com/1sh1ro/ai-api-zhongzhuan) | `dc1fe7e4c64bb20ea1bda14bfe840d1340b044ac` | 81 个站点的交叉核验。 |
| [tokenforfree/free-llm](https://github.com/tokenforfree/free-llm) | `5b554fb5408290755103180c74afce3e0e999430` | 旧目录，仅作交叉线索（未更新）。 |
| [bubblevv/ai-api-gongyi-nav](https://github.com/bubblevv/ai-api-gongyi-nav) | `d21f5a881b7145325f07917478db6fb6aed1e369` | 公益中转条目交叉检查。 |

## 论坛线索

- 论坛源与 12-20 / 12-21 相同：Linux.do 福利羊毛 https://linux.do/c/welfare/36 · linux.sb https://linux.sb/ · 白嫖论坛 https://baipiao.org/bbs/ · NodeLoc 福利 https://www.nodeloc.com/c/welfare/12 · 心流 AI 社区补给站 https://vibex.iflow.cn/c/4 · NB 社区 https://www.nextbuf.com/ · 烧饼论坛 AI 区 https://sb.sb/go/ai。
- 12-22 当日新增线索：Hollow API https://linux.sb/topic/40911 、https://linux.sb/topic/40852 ；羊驼公益 https://linux.sb/topic/40910 、https://linux.sb/topic/40871 、https://linux.sb/topic/40862 ；`apichatgpt.org` https://linux.sb/topic/40900 ；野桃 API https://linux.sb/topic/40933 ；`huarun.online` https://linux.sb/topic/40925 。
- 12-21 的公开目录帖“我把饼站里的白嫖公益站汇总成了网站”对应 https://linux.sb/topic/40710 和 https://loeotaa.cv/ ；该页标注 2026-12-22 更新，含 AI 公益站资料库，但未作为今日推荐。
- 论坛聚合只提供标题、链接和标签；未登录，也没有逐帖打开正文核验。

## 今日变化与排除项

| 项目 | 依据 | 处理 |
| --- | --- | --- |
| Hollow API（kz.ci） | 12-22 请求 `https://kz.ci/`、`/api/status`、`/api/v1/settings/public` 都跳转到 `freedns.my/abuse.php`，返回 200 的滥用举报页，而非 API 站。 | 不收录，不视为可用公益站。 |
| 羊驼公益（yt8.top）/ apichatgpt.org / huarun.online | 12-22 HTTPS 连接出现 SSL EOF；taoye11.cn 连接被中止。 | 只记为论坛线索，待站点恢复后再核验。 |
| 川行 PicklePort（pickleportapi.com） | 12-22 较审慎目录复核：纯商业预付费、无免费额度或免费模型，站主明确不申请免费榜。 | 不列入公益清单。 |
| Penguin Go | 12-21 首页曾 503，12-22 首页与 `/api/health` 恢复 200；panxunying 自动探活 online。 | 重新列入，但标注规则仅单一目录来源。 |
| ArtBloom | 首页和 `/usage` 200，但 `/api/status`、`/api/v1/settings/public` 404，自动探活无结果。 | 暂不列入。 |
| OpenMinds / Jarvis | 12-20 已核：公开《服务协议》允许将提示词、代码、输出等用于训练、对外销售、再许可且不另付报酬。 | 不列入公益推荐。 |
| CheapCodex | 首页、公开设置 200；`/api/status` 404、`/v1/models` 401；服务条款正文为空。 | 列入但明确签到/赠额只有目录说法。 |
| NOFX | 旧域名已跳转到 `nofxone.com`；页面自述签到/任务；无公开状态接口。 | 列入但明确积分数字未独立确认。 |

## 限制

- 第三方站的注册赠额、签到金额、可用模型和到账状态均未通过注册或调用验证；正文中已标为目录 / 社区说法。
- `站内刀`、积分、算力等不是现金，可能与美元没有公开换算，站方可随时调整；不要因额度数字大就充值或投入生产。
- 公开设置中的服务条款正文为空，顶多说明接口没有返回可读正文，不等同于站点没有条款；使用前仍应在站内确认实际条款和隐私政策。
- “免费模型 / 免费组”可能只开放指定模型、限时或限并发；以登录后控制台与站方公告为准。
