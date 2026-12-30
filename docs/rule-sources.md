# Rule Sources and Maintenance

此文件记录来源、筛选理由和各轮维护快照；配置用法见 [README](../README.md)。

## 规则快照更新（2026-12-30）

本轮复核公开上游分支及官方网络数据源：

- [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community/tree/365e53a8a2b1785bcd0f283f313d48f47a323276)，复核 AI、Claude、Crypto、Telegram、Twitter、Steam、Cloudflare、GitHub 及流媒体变更。
- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat/tree/27b4681be210b4c2fcda963c48c5e8e1dfdead32)（2026-12-24 迁移至 Go 构建器并完成子域去重），同步 YouTube、Google、GitHub、Apple、流媒体、国内／代理兜底及地理 IP 快照。
- [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules/tree/c3a755d47a8760e5a1b767479f5c741a9fbe60c2)，更新 `reject.yaml`（217168 → 222185）。
- [QuixoticHeart/rule-set](https://github.com/QuixoticHeart/rule-set/tree/911fb73c104d9fe40d08d2c11a468d20edf13cdd)，更新 `socialmedia-domain.list`（779 → 707，上游已移除停更来源并清理 Facebook 开源/开发域及 `grok.com`）。
- [VPSDance/ai-proxy-rules](https://github.com/VPSDance/ai-proxy-rules/tree/df8b646fe5ed139c429ef00231a17294308d75f8)，交叉核对 Anthropic、Google AI / Antigravity 与 xAI 端点。
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script/tree/0b6897dc17e0c513d25449c935a9694818e32f0c) 对应分类文件头日期无新变化（2024–2026-10），未引入增量；RIPE AS399358（3 段前缀）、Telegram CIDR（14 段）与 SteamPipe 服务器抽样（100/100 覆盖）均与本地一致。

核心变更与边界说明：

- **直连补充**：按用户要求在 `direct.list` 加入 `DOMAIN-REGEX,^(?:[^.]+\.)*kanju[a-z0-9-]*\.(?:[a-z][a-z]+|(?:com|net|org|co)\.[a-z][a-z])$`，覆盖 `kanju.ai`、`kanju91.com`、`static.kanju93.com` 等各类旋转子域／镜像域名。
- **AI**：补充已核实的海外 AI 端点，包括 Google AI / Antigravity / Stitch（`ai.dev`、`g.ai`、`gemma.ai`、`google.ai`、`antigravity.google.com`、`stitch.google.com`、`stitch.googleapis.com`、`alkalimakersuiteapplets.pa.clients{,6}.google.com`、`aisandbox-pa-webchannel.clients6.google.com`、`antigravity-cli-auto-updater-974169037036.us-central1.run.app`、`jetski-webchannel.googleapis.com`，并将 `ai.google.dev` 调整为后缀匹配）、OpenAI Foundation（`openaifoundation.org`）、Meta AI（`ai.meta.com`、`aidemos.meta.com`、`llama.com`、`metaaiusercontent.com`、`muse.ai`、`vibes.ai`）及 xAI（`grokusercontent.com`、`spacexsi.com`）。共享图片主机 `lh3.googleusercontent.com`、Sentry/Datadog/Qualtrics 遥测、共享 LiveKit 与大陆／地区不明确 AI 服务继续排除。
- **Telegram / Crypto**：`telegram.list` 补入 `stel.com`（v2fly PR #4559，官方 Telegram-iOS 备用域名，解析在 Telegram `149.154.160.0/20` 网段内），TON / Fragment 继续排除；`crypto.yaml` 补入 `nano.org`（v2fly PR #4524），两个随机哈希域名继续排除。`claude.yaml` 已覆盖上游全部官方域名与宣告 IP，无变更；`twitter-domain.yaml` 上游仅新增 `@ads`/`@telemetry` 主机，未采纳。
- **GitHub**：v2fly PR #4537 将 `productionresultssa0..19.blob.core.windows.net` 改为正则，导致 MetaCubeX 的 domain 快照不再输出这 20 条主机。本轮在 `gits-domain.yaml` 的 `localAdditions` 中以单标签通配 `productionresultssa*.blob.core.windows.net` 保留并扩展 GitHub Actions / Copilot 结果存储覆盖，其余 9 条 Copilot allowlist 补充保持不变。
- **地理与兜底快照**：`youtube-domain.yaml`（178 → 194）、`hbo-domain.yaml`（65 → 66，补 CloudFront 主机）、`apple-domain.yaml`（1794 → 1669，新增专用 CDN 后缀并清理旧防伪域）、`google-domain.yaml`（1078 → 984，子域去重并补新域）、`disney-domain.yaml`（224 → 222，子域去重）、`google-ipcidr.yaml`（7979 → 6698）、`proxy-domain.yaml`（27308 → 27013）与 `cn-domain.yaml`（110177 → 108686）同步至 MetaCubeX 最新快照。`cn-ipcidr.yaml` 从 9640 缩减至 5404，系上游 Loyalsoldier/geoip 于 2026-12-11 将 `cn` 切换为 `gaoyifan/china-operator-ip` 的 BGP 宣告前缀（未宣告的 RIR 登记段拆入 `cn-without-bgp`）。`private-ipcidr.yaml` 仍维持本地 18 条，不引入 NAT64 及文档／特殊用途网段。

## 规则快照更新（2026-12-21）

本轮以当前公开分支快照复核：

- [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community/tree/091604b5a3d20aa5793bbb8fc92033f9c9f59208)，更新 AI、Claude、Crypto 和 Steam 的已确认域名。
- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat/tree/35c897fd08a7e79cdc5b75a8a7a8057baa52284f)，用于交叉核对当前 classical provider 内容。
- [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules/tree/b29f9d899d56cb7f1bc5b5009960873cca5cca8c)，更新 `reject.yaml` 广告与跟踪域名快照。

AI 只新增明确属于海外服务的 Google AI、OpenAI、Grok、Comfy Registry、ElevenLabs、Lovable、Suno、v0、Bolt 和 Undetectable 端点。Qwen、Kling 等大陆可用或地区状态不明确的服务没有并入。原有的 Kimi、Moonshot、MiniMax、Coze、MarsCode、Trae 也从海外 AI provider 移除，避免把大陆服务送入代理。Claude 只补入 `ant.dev` 和 `claudeacademy.com`，共享 LiveKit、Qualtrics、未确认的 ChatGPT 镜像域名继续排除。Crypto 新增 `bybit.eu`、`bybit.kz`、`bybit.org`、`blockchair.net`、`delets.cash` 和 `wsot2022.com`；两个随机哈希域名没有采纳。Steam 补入 `steamos.cloud` 和 `dota2.com`，下载 CDN 继续与商店规则分离。

Telegram 当前上游新增的 `fragment.com`、`ton.org` 和 `toncenter.com` 属于 TON / Fragment 业务，继续留在加密货币边界之外。v2fly 的游戏平台下载分类包含 Riot、Epic、Xbox、Ubisoft、EA 等大量平台，不能直接并入 Steam 下载分类，本轮没有扩大现有下载策略范围。所有生成文件通过 `mise run build` 更新，规则冲突检查使用三个最终输出。

## 规则源 403 备用读取（2026-11-15）

新增构建产物 `artifact-manifest.json`，记录 catalog 中全部 82 个规则文件的 Git blob SHA-1 和字节数。`mise run build` 同时生成，`mise run check` 检查陈旧或不一致索引。索引不包含自身，避免哈希循环；文件下载仍固定到同一 Git 提交并校验内容，不依赖第三方镜像或额外凭据。

框架遇到 GitHub API 403 / 429 时，通过公开 Git smart-HTTP 读取确切的 `refs/heads/main`，再取得固定提交中的 catalog 与文件索引。若 commit 查询成功而 tree 查询受限，则使用已经确定的提交，不重新选择版本。上游错误同时记录接口、配额和可取得的重置时间，避免将所有 403 混为文件删除或本地认证错误。原生 Workerd 模拟 GitHub API 403 的 82 文件检查、下载、分类迁移、验证、发布及闲置清理流程通过。

## Claude 域名、DNS 与 IP 复核（2026-11-14）

对照用户提供的 Net.Coffee 域名页及稳定使用指南，并核对 Claude 官方网络要求、ARIN、RIPE 和 NTP 标准。页面完整配置中的 17 条域名规则均已覆盖；本轮增加 AS399358 当前宣告的 IPv4 `/23` 及两个 IPv6 `/48`，`claude` 从 73 增至 76 条。ARIN 证实更大的 `/21`、`/32` 分配归属，但未据此扩大到所有分配地址，亦未新增 ASN 数据库依赖。

框架为有效 Claude 分组补入专用 DNS 路径：Mihomo 使用 `#Claude`，Sing-Box 使用 `claude-dns` 的 `detour: claude` 及连接前显式解析；保留自定义解析器、镜像和 MagicDNS 例外。没有加入全局 NTP、泛关键词，或对 TLS 指纹、住宅 IP、并发限制做账号安全保证。页面正文的两个额外 KYC 主机未获得通用运行依赖证据，保留原策略。完整说明见 [Claude 网络核对](claude-network-review.md)。本轮不新增分类，现有 `claude` 文件仍需通过规则缓存发布新内容，DNS 逻辑需更新 Worker。

## Tailscale 内网兼容补充（2026-11-14）

框架在已有 IPv4 / IPv6、域名、进程、MagicDNS 和 Clash TUN 绕行的基础上，为 Sing-Box 增加 `*.ts.net` 连接时的指定解析器 `resolve`，并给已有 TUN 入站合并 mesh 地址排除。两个内核均补充 UDP 源端口 41641 直连，保留已有目标端口规则；官方说明指出 NAT 后的目标端口不一定相同。个人子网、解析器和网卡选项保留，不猜测实际 LAN 网段或创建 TUN。此处属于框架 DNS / TUN 集成，不新增远程分类。

类型检查与 132 项测试通过；三个输出的 289 个域名策略检查通过。Mihomo 检查主模板完整配置，Sing-Box 检查普通及含 TUN 的配置。本地原生 Sing-Box 验证 2 个 MagicDNS 与 6 个 CDN 请求分别使用专用解析器，未查询默认 Google 解析器。未验证用户真实 tailnet、P2P / DERP 或子网连通性。边界与操作说明见框架的 [Tailscale 专项](https://github.com/ackness/fq-cf-workers/blob/main/TAILSCALE.md)。

## Steam / Apple CDN 专项补充（2026-11-14）

新增 `apple-cdn`（24 条），按 Apple 官方网络要求及现有专用别名收录 App Store 资源／下载、OS 更新／恢复和 Xcode 等内容；不匹配账号、整个 Apple 或共享 CDN。`steam-download` 保留原 21 条并补 5 个明确内容主机。三个输出均显式引用 CDN 分类；主 Clash 的 `苹果CDN` 与 `Steam下载` 默认直连并可手动选出口，保持业务策略独立。Sing-Box 在配置有 `local` DNS 时先定向解析再直连，避免默认海外解析器影响 CDN 调度。

类型检查及 128 项测试通过；295 个域名边界和三个输出的 286 个域名最终策略样例通过。Mihomo 95 个本地模拟出口请求、Sing-Box 配置／规则集检查，以及 Sing-Box 6 个本地 DNS + HTTP 内核请求通过。实际取得 App Store 图片和恢复镜像的 HEAD 200 响应，没有下载恢复镜像。官方来源、主机边界、DNS 处理和验证限制见 [CDN 专项](cdn-routing.md)。当前 41 类，主模板 / Builtin / Sing-Box 分别引用 39 / 23 / 20 个 provider；下方记录保留前一阶段的快照数量。

## 大陆访问、非美出口与镜像更新（2026-11-14）

按用户偏好新增 `crypto-regional`（143 条）和 `twitter-domain`（22 条）；`crypto` 从 450 增至 464 条，保留非美子表的全部规则以兼容现有订阅。新增 Predict.fun、Opinion、Aster、edgeX、Extended、Variational 及官网引用的专用资源主机，保留已有 Hyperliquid、Binance、OKX、GMGN、DeBot、Pump.fun、Axiom 覆盖。未将无法解析的 `axios.trade` 或无法确认的 `ddebot` 推测成新域名。

`crypto-regional` 是“避免默认进入美国服务版本”的出口分类。框架主订阅、Builtin 和 Sing-Box 均使用独立非美手动组，候选只含已识别非美地区的具体节点，无候选时拒绝连接；不引用全局或地区自动组。地区依据节点名称识别，未冒充出口 IP 测量。OKX 当前确有美国实体和地区 API；Polymarket 还对多个非美国地区限制产品，均不能用“美国不可用／非美可用”概括。官方页面、条款日期、新闻发现线索、成功及失败的网络探测见 [地区记录](service-regions.md)。

`download-mirrors` 从 34 增至 64 条。用户的 26 个镜像主机中 3 个已有覆盖，其余 23 个按精确主机补入，包含 SSH；另补 7 个高校、腾讯和 Go proxy 入口。源站、共享云平台及未指定的重定向主机不随镜像扩展。用户清单中的失效或异常入口仍按指定偏好收录，逐站结果见 [镜像记录](mirror-probes-2026-11-14.md)。HF-Mirror API 本轮实际重定向至 Hugging Face 原站，源站不因此加入 DIRECT。

Twitter 与 v2fly 提交 [`777d056afe68b2643c1ef15f80e7bde3dfa149b1`](https://github.com/v2fly/domain-list-community/tree/777d056afe68b2643c1ef15f80e7bde3dfa149b1)（2026-11-12 22:04:38 UTC）比对，并保留原 MIT 许可；独立表排除广告专用域名。另对 MetaCubeX、Loyalsoldier、QuixoticHeart 的当前定时发布版本做逐类比较，更新通用域名、广告和地理 IP 快照，AI 从 173 增至 193 条。GitHub 额外采用官方 Copilot allowlist；保留自定义直连、Claude 及 Cloudflare 的边界。固定提交、差异、未采纳项和冲突处理见 [社区复核](community-review-2026-11-14.md)，当前来源与本地补充哈希记录在 `upstream-snapshots.json`。

验证：40 类 Sing-Box 输出生成与陈旧检查通过；217 个域名正反样例在 Clash 源规则和生成 JSON 上一致，另检查非美子表均存在于 crypto 总表。完整配置的 231 个 TCP/443 域名样例在主 Clash、Builtin、Sing-Box 中均符合预期。Worker 类型检查与 123 项测试通过，含美国／未知／混合标签排除、空候选拒绝、手动节点保留、旧组设置隔离及规则顺序。主模板 38、Builtin 21、Sing-Box 18 个引用与本地目录及格式一致；生产和 beta Wrangler dry-run 打包通过。

Mihomo v1.19.34 检查含 40 个本地 provider 的配置，并实际加载 7 个相关 provider，通过 71 个隔离路由请求；所有出口响应来自本地模拟端点，没有对样例网站发送业务流量。Sing-Box v1.14.4 编译全部 40 个源规则集，并通过含所有 18 个本地 provider 的生成配置检查。平台公网探测仅为当前环境的只读访问，未验证中国大陆多运营商、所有订阅节点、账号登录或交易。未部署、推送或修改线上模板与发布状态。

## 下载镜像独立分类（2026-10-25）

新增 `clash/download-mirrors.yaml`，在 `catalog.json` 登记并生成 `sing-box/download-mirrors.json`。只列明确镜像主机或镜像专用后缀，供 `DIRECT` 使用；不合并原站、下载进程、泛关键词或云平台共享后缀。

- GitHub：[GH-Proxy 文档](https://gh-proxy.com/docs/quick-start)、[ghproxy.net](https://ghproxy.net/)、[ghfast.top](https://ghfast.top/)、[gh.llkk.cc](https://gh.llkk.cc/)、[Akams](https://github.akams.cn/)。`gh-proxy.org` 当前首页跳转到 `.com`，保留两者；`ghproxy.net` 也是框架现有镜像端点。Akams 可能选择其他服务节点，实际节点仍须单独收录。
- Hugging Face：[HF-Mirror 自述](https://hf-mirror.com/)确认 `.com` 镜像端点；没有按名称相似性加入其他顶级域名。原站 HF、Xet 及其共享存储不归入此分类。
- GitHub/npm 内容：[jsDelivr 项目](https://github.com/jsdelivr/jsdelivr)说明 `/gh/`、`/npm/` 用途；列入 `cdn.jsdelivr.net` 和框架已配置的 `testingcf.jsdelivr.net`、`gcore.jsdelivr.net`，没有泛匹配整个 `jsdelivr.net`。
- 高校软件源：[CERNET](https://mirrors.cernet.edu.cn/)、[TUNA](https://mirrors.tuna.tsinghua.edu.cn/)、[TUNA PyPI](https://mirrors.tuna.tsinghua.edu.cn/help/pypi/)、[USTC](https://mirrors.ustc.edu.cn/help/)、[SJTUG](https://mirrors.sjtug.sjtu.edu.cn/)、[BFSU](https://mirrors.bfsu.edu.cn/)、[NJU](https://mirrors.nju.edu.cn/)、[SUSTech](https://mirrors.sustech.edu.cn/)、[SDU](https://mirrors.sdu.edu.cn/)。TUNA/BFSU 的 IPv4、IPv6 主机按首页列出的地址单独加入；学校根域不匹配。
- 云厂商软件源：[阿里云](https://developer.aliyun.com/mirror/)、[Maven](https://maven.aliyun.com/mvn/guide)、[腾讯](https://mirrors.cloud.tencent.com/)、[华为云](https://mirrors.huaweicloud.com/)、[华为仓库](https://repo.huaweicloud.com/)。只匹配镜像服务子域。
- 包仓库：[npmmirror](https://npmmirror.com/)、[RsProxy](https://rsproxy.cn/)、[Goproxy.cn](https://goproxy.cn/)。RsProxy 抽查下载接口返回 307 到 `lf3-static.rsproxy.cn`，由专用 `rsproxy.cn` 后缀覆盖。
- 容器镜像：[DaoCloud 自述](https://github.com/DaoCloud/public-image-mirror)中的 `m.daocloud.io` 及其镜像子域、[毫秒镜像](https://1ms.run/)公开列出的 `docker.1ms.run`；原始 Docker Hub、GHCR、GCR 不归入此分类。

本机禁用显式 HTTP 代理的 HEAD 抽查：`ghfast.top`、`gh-proxy.com`、`github.akams.cn`、`registry.npmmirror.com` 返回 200，`gh-proxy.org` 返回 301；`ghproxy.net`、`gh.llkk.cc` 和 HF-Mirror 请求出现超时，不能据此宣称它们在本机已可直连下载。`ui.ghproxy.cc` 证书过期、`hub.gitmirror.com` 无法解析，本轮未加入；也未按未验证导航站批量导入镜像。HEAD、首页自述和规则匹配各自只能证明对应层面的结果，不代表大文件下载速度或所有节点可用。

验证结果：34 条规则生成 Clash/Sing-Box 一致的域名边界；`mise run build` / `mise run check` 通过。框架相关 16 项测试及类型检查通过，覆盖最终路由顺序、自定义策略覆盖、屏蔽和本地兼容脚本。隔离 Mihomo v1.19.32 分别加载主订阅 36 个 provider、Builtin 17 个 provider，每种配置均通过 60 个镜像命中及 38 个非镜像排除样例，另断言 GitHub / HF 原站仍走原服务规则。测试仅将策略出口替换成本地响应端点，不向样例网站发送业务请求，不改动活动客户端。Sing-Box 已验证生成、源规则匹配及配置结构，未运行其原生内核。

后续维护：从服务方文档或实际下载日志取得主机，核对跳转和归属，再更新该分类并运行 `mise run build` / `mise run check`；不要靠不断放宽关键词解决漏项。

## 腾讯、网易应用与游戏深入补充（2026-10-19）

在下方腾讯自定义规则合并快照的基础上，再核对官方网络清单、网页及 SDK，并交叉参考独立规则集合：

| 文件 | 本轮前 → 本轮后 | 变化 |
|------|----------------:|------|
| cn-apps.yaml | 239 → 297 | 新增 60 条，移除 2 条被网易根域覆盖的音乐子域 |
| cn-games.yaml | 123 → 183 | 新增 60 条，原有规则及 6 条用户游戏进程保留 |
| direct.list | 786 → 823 | 合并尚未覆盖的 37 条，其余已被历史域名或关键字规则覆盖 |

应用新增腾讯 40 条、网易 20 条。腾讯会议依据[官方网络要求](https://meeting.tencent.com/support/topic/1929/)及[官方机读清单](https://cdn.meeting.tencent.com/upload/firewall/domain_ip.json)（2026-07-10，v1.14）补 36 条，涉及信令、SSO、IM、录制、会记、布局资源与更新下载。共享云仅使用列明的主机或桶域，没有向 `cn-apps` 加入整个 `myqcloud.com` 或 `qcloud.com`。网易补邮箱、账号、附件资源、LOFTER、有道及音乐端点；实际查看 [LOFTER](https://www.lofter.com/)、[严选](https://you.163.com/)、[邮箱大师](https://dashi.163.com/) 和[有道云笔记](https://note.youdao.com/) 的资源或下载引用。`hz.netease.com`、`mam.netease.com`、`netease.ugcvideoss.ourdvs.com` 依据独立音乐规则补入，未宣称经过实时客户端流量验证。

游戏新增 8 个游戏域及 52 个账号、SDK、启动器、下载、补丁和资源端点。腾讯依据[官方 Milo SDK](https://game.gtimg.cn/images/js/milo-next/latest/milo.min.js)、[正式环境 MSDK 接口](https://wiki.ssl.msdk.qq.com/Router/server.html)、[DNF 下载](https://dnf.qq.com/web2015/down.shtml)、[CF 下载](https://cf.qq.com/cp/a20241115down/)和[飞车下载](https://speed.qq.com/web202204/download.shtml)，补 QQ / 微信登录、Rail API、安全服务及下载主机。网易依据[梦幻补丁页](https://xyq.163.com/download/patch.html)、[UniSDK](https://xyq.res.netease.com/js/sdk/unisdk2.3.32.js)、[MPay SDK](https://mpay-web.netease.com/h5/p4.2.16/static/js/netease-h5-mpay-sdk.umd.js)、[永劫下载](https://www.yjwujian.cn/download/)、[逆水寒下载](https://n.163.com/download/)及各游戏官网，补 MPay / UniSDK、国内 Loading Bay 启动器及精确资源主机。[第五人格官网](https://id5.163.com/)给出的下载接口通过 HEAD 确认跳转到 `a50.gdl.netease.com` 的安装器；未执行安装器。未扩展为整个 `gdl.netease.com` 或全球游戏 CDN。

独立集合使用 [blackmatrix7 固定提交](https://github.com/blackmatrix7/ios_rule_script/tree/7dd06b44f5093dd5404e1e5f3bca5452d97146ef/rule/Clash)（仓库提交时间 2026-10-17 20:04:20 UTC），实际对比 WeChat、TencentVideo、NetEaseMusic、Tencent、NetEase、GameDownloadCN、TencentLoLMobile。仓库更新不代表这些分类同样新：WeChat / TencentVideo / NetEaseMusic / TencentLoLMobile 文件头日期为 2025-06-06，Tencent 为 2025-10-20，NetEase 为 2025-12-10，GameDownloadCN 为 2024-01-08。结合 [v2fly 固定数据](https://github.com/v2fly/domain-list-community/tree/c16efa599b12a9e4b327949b3ed3f8ffff4b33c3/data)和 [MetaCubeX 网易分类](https://github.com/MetaCubeX/meta-rules-dat/blob/7c782352439ce9ccaba53519ec816f82f52b6285/geo/geosite/netease.yaml)筛选，没有照搬旧 IP / ASN、全球 Riot 域名、海外 VooV、UU 加速器或整组云服务范围。

用户提供的 17 条腾讯例外在分类并集和直连总表中仍全部有效。下文为各轮历史快照，条数和当时的筛选策略不代表当前文件；尤其腾讯自定义例外已经覆盖前一轮对 WeTV / WeChat 的默认限制。`direct.list` 仍保留较宽的历史偏好，例如网易根域，范围大于独立的国服游戏分类。

验证：YAML / 文本解析、重复项、文件命名、README provider 路径及 17 条用户例外覆盖检查通过。Mihomo v1.19.32 在隔离目录实际加载 README 中 19 个 provider，条数一致；使用本机已有 ASN 数据副本满足特殊规则的加载依赖。27 个路由样例通过，顺序为广告拦截、游戏、应用、总直连、兜底，覆盖新登录 / 下载 / 会议主机、腾讯自定义整域例外和海外域名边界。所有样例使用本地 REJECT 出站，没有访问目标服务；未测试真实登录、游戏对局、语音、UDP 或下载速度。本轮未改写用户的 Claude、浏览器和腾讯特殊规则源文件。

## 合并用户腾讯直连例外（2026-10-19）

按用户提供的 `tencent-direct.yaml` 原意合并，不再对其中腾讯整域规则施加国内范围限制：微信的 3 个进程和 8 个域名规则纳入 `cn-apps.yaml`，英雄联盟 / WeGame 的 6 个进程纳入 `cn-games.yaml`；全部 17 条语义同步到 `direct.list`。

QQ 恢复整个 `qq.com` 直连，取消前轮的 WeTV 排除；恢复 `wechat.com` / `tencent-cloud.net` 并补 `weixinbridge.com`。这属于用户明确指定的路由偏好，覆盖前轮默认筛选边界。清理被新根域覆盖的冗余子域后，`cn-apps` 为 239 条、`cn-games` 为 123 条、`direct` 为 786 条。

原 `tencent-direct.yaml` 保留以兼容已有引用；`browser-udp.yaml` 和 `claude.yaml` 未修改。腾讯直连分类应位于浏览器 / AI UDP 限制前，进程规则依赖有效的进程识别。

## 国内软件与国服游戏补充（2026-10-19）

- 新增 `cn-apps.yaml`，254 条，覆盖 QQ / 微信 / 企业微信、腾讯会议文档、钉钉飞书、国内影音音乐、网盘、购物和生活软件。仅使用精确域名和服务后缀，不加入共享云 IP 或进程兜底。
- 新增 `cn-games.yaml`，117 条，覆盖腾讯 / WeGame、网易及暴雪国服、米哈游、库洛、西山居、完美世界、B站游戏和其他已确认国服服务。游戏官网、登录和更新域名不等同于完整的游戏会话、UDP 或纯 IP 连接覆盖。
- 将其中尚未被旧规则覆盖的 111 条软件规则和 51 条游戏规则合并进 `direct.list`。删除 8 条过宽的历史规则后，`direct.list` 从上一轮的 620 条变为 774 条。
- 移除 `battle.net`、`battlenet.com`、`blizzard.com` 的全球整域直连，以国服域名替代；移除 `wechat.com`、共享云根域 `myqcloud.com` / `tencent-cloud.net` 以及泛 `bilibili` / `alipay` 关键词。
- 为保留未知 QQ 客户端通信子域，`direct.list` 使用 AND / NOT 排除已确认的海外入口 `wetv.qq.com`，同时保留其余 `qq.com` 范围。`cn-apps.yaml` 本身只收录明确国内子域；其他未审查的历史直连偏好仍保留，不能把 `direct.list` 当作地理中国白名单。

软件域名主要核对 [v2fly 固定数据目录](https://github.com/v2fly/domain-list-community/tree/c16efa599b12a9e4b327949b3ed3f8ffff4b33c3/data)，实际展开各服务 include，并与 [MetaCubeX 固定 geosite 目录](https://github.com/MetaCubeX/meta-rules-dat/tree/7c782352439ce9ccaba53519ec816f82f52b6285/geo/geosite) 的 Tencent、Feishu、DingTalk、Bilibili、Aliyun Drive、Douyin 分类比对。辅助资料包括 [飞书网络要求](https://www.feishu.cn/hc/en-US/articles/921458789503-ensure-feishu-rooms-runs-smoothly-on-the-company-intranet)、[钉钉网络要求](https://opensource.dingtalk.com/developerpedia/docs/learn/stream/faq/) 和 [腾讯业务域名说明](https://security.tencent.com/index.php/blog/msg/176?from_tab=announcement)。

游戏域名核对 [v2fly category-games-cn](https://github.com/v2fly/domain-list-community/blob/daeeda75932087a3ab3b70f5649414761af10d6f/data/category-games-cn) 及相应服务子表（新提交时间 2026-10-19 04:44 UTC；较前一快照仅变更 Bitrix / 俄语分类，所用游戏表内容相同）。官方补充依据包括 [网易游戏](https://game.163.com/)、[WeGame](https://www.wegame.com.cn/)、[三角洲国服](https://df.qq.com/)、[鸣潮国服](https://mc.kurogames.com/)、[西山居](https://www.xoyo.com/)、[完美世界](https://www.wanmei.com/) 和 [暴雪国服网易账号公告](https://wow.blizzard.cn/news/20250623/40565_1242492.html)。

未整组导入上游企业或游戏分类：软件排除 WeTV、WeChat 国际入口、B站国际、Lark、TikTok、Rednote 等明确海外端点；游戏排除 Riot、全球 Battle.net / Steam、HoYoverse、Gameloop、Proxima Beta、Midasbuy、库洛海外分类及西山居全球厂商域名。归属不明或共享基础设施不作为新增国内服务兜底。

新文件沿用 [MIT 来源许可](../licenses/v2fly-mit.txt)。已静态检查无重复、无父域冗余，并抽查核心登录域名与广告规则之间的冲突。Mihomo v1.19.32 已加载 README 列出的 16 个 provider，条数一致；通过 22 个隔离路由样例，验证国内登录 / 游戏域名、QQ 的 NOT 例外和海外端点的分流边界。样例请求均在本地拒绝，未发送到服务网站，未开展真实客户端登录、对局或下载测速。

## 更新与比对（2026-10-19）

本次以仓库原版本 `79f5b30` 为基线，搜索并比对上游现有数据，再合并本地优化。所有文件都是静态快照，不会自动同步上游；条数减少可能来自去重或收窄匹配，不代表覆盖退步。

| 文件 | 原条数 → 当前条数 | 更新与本地差异 |
|------|------------------:|----------------|
| ai.yaml | 75 → 172 | 补充现代 AI 服务、编码工具与专用网络端点，去掉通用 CDN / API / WebView 匹配 |
| crypto.yaml | 235 → 395 | 覆盖本次 MetaCubeX Crypto 的全部 235 条，并保留本地历史覆盖、补充官方钱包和 RPC 域名 |
| reject.yaml | 152842 → 195302 | 更新 Loyalsoldier 完整 domain 快照，随上游新增和移除旧条目 |
| ad.list | 614 → 575 | 保留本地精确域名，删除全部关键词、共享推送 / CDN / 正常业务误杀项并去重 |
| cloudflare.yaml | 68 → 95 | 合并新域名；按官方 IP 表将旧 `104.16.0.0/12` 收窄为 `/13` 和 `104.24.0.0/14` |
| telegram.list | 12 → 32 | 18 个服务域名与官方 14 个网段，替换过宽 `91.108.0.0/16`；不混入 TON / Fragment |
| steam.yaml | 4 → 28 | 补商店、社区及静态资源；保留与游戏下载分开的分类 |
| steam-download.yaml | 4 → 21 | 补专用下载 CDN，移除关键词；`steamcdn-a.akamaihd.net` 移至 Steam 静态资源 |
| lan.yaml | 19 → 16 | 补 localhost / home.arpa 与精确多播；去掉文档、基准、废弃及保留地址 |
| download.list | 20 → 20 | 移除不支持的 URL-REGEX 和泛关键词，补 qBittorrent / IDM 等精确进程名 |
| direct.list | 627 → 620 | 保留本地直连意图，移除共享 DNS / Crashlytics / `-cn` / 泛 BT 关键词，修正 CIDR 并去重 |
| cn-ip.list | 221 → 221 | 保留历史公司网段，明确不是地理 CN 数据；未将未经核对的新网段并入 |
| analysis.yaml | 1 → 1 | 保留 `googleapis.cn` 本地绕行例外，不冒充通用分析服务分类 |
| cn-analysis.yaml | 6 → 2 | 仅保留 GrowingIO / 神策，移除全球广告归因服务与石墨协作文档 |

命名迁移：`cn_ip.list` → `cn-ip.list`、`LAN.yaml` → `lan.yaml`，provider `cn_ip` → `cn-ip`。发布后，已有订阅需同步修改 URL、缓存路径及对应 `RULE-SET` 名称；GitHub 文件路径区分大小写。

### AI / Crypto 筛选策略

- **AI**：补充 Claude Code / MCP、Cursor、Windsurf、Gemini Code Assist、NotebookLM、Jules、Antigravity、OpenRouter、Manus 等服务及专用 API / CDN 域名。
- **Crypto**：补充交易所 API / CDN、Gate 新域名、HTX、Hyperliquid、Lighter、Polymarket、MetaMask、WalletConnect、OneKey、Base、RPC 和链上数据服务。
- 去掉 AI 中的通用 WebView 进程、整个 Google API / Azure / Cloudflare CDN、通用统计和广告域名匹配；保留可归属到具体服务的域名。共享登录、验证码、支付和语音中继仍由其他规则处理，需要在客户端连接日志中确认出口是否合适。
- Crypto 使用明确域名代替 `binance`、`okx`、`metamask` 等全域名关键词，去掉 `appsflayer.com` 和与分类无关的 `crunchbase.com`，并去重。新镜像域名需要后续补充。
- 保留原有 Crypto 专用客户端进程规则及未逐一复核的历史域名；旧站点或清算入口仍可能需要访问。AI 中原有 Claude IP 段也暂时保留，未重新确认其归属。规则收录不代表对网站安全性或业务状态的背书。
- AI 未照搬上游的通用客服 / 素材平台、共享 LiveKit 中继、广告问卷，以及本轮无法确认归属的 `chatgpt.site`、`crixet.com`、`oystermercury.top` 等域名；用现有 AND 规则覆盖服务专用 Azure 主机，不重复添加上游单个实例。

### 来源与后续维护

| 来源 | 用途 |
|------|------|
| [v2fly AI 分类及服务子表](https://github.com/v2fly/domain-list-community/blob/c16efa599b12a9e4b327949b3ed3f8ffff4b33c3/data/category-ai-!cn) | 本次 AI 域名的主要来源，按服务筛选并转换为 classical 格式 |
| [v2fly Crypto 分类及服务子表](https://github.com/v2fly/domain-list-community/blob/c16efa599b12a9e4b327949b3ed3f8ffff4b33c3/data/category-cryptocurrency) | 本次 Crypto 增量的主要来源，与本仓库历史覆盖合并 |
| [MetaCubeX AI](https://github.com/MetaCubeX/meta-rules-dat/blob/7c782352439ce9ccaba53519ec816f82f52b6285/geo/geosite/classical/category-ai-!cn.yaml) / [Crypto](https://github.com/MetaCubeX/meta-rules-dat/blob/7c782352439ce9ccaba53519ec816f82f52b6285/geo/geosite/classical/category-cryptocurrency.yaml) | 交叉核对分类结果；提供便于 Clash / Mihomo 订阅的格式 |
| [blackmatrix7 Crypto](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Clash/Crypto/Crypto.yaml) | 对照旧规则；本次获取的文件标注更新于 2025-06-06，不能仅靠重新下载它完成更新 |

v2fly 使用 MIT 许可证，原文保留在 [licenses/v2fly-mit.txt](../licenses/v2fly-mit.txt)。来源链接固定到本次核对的提交，后续更新时应检查最新提交及分类中的 `include:` 子表，不能只复制分类文件本身。

另外根据官方资料补充了 [DEX Screener](https://docs.dexscreener.com/api/reference)、[Dune](https://docs.dune.com/api-reference/overview/introduction)、[Jupiter](https://developers.jup.ag/docs/portal/setup)、[Base 浏览器](https://docs.base.org/get-started/connect-to-base) 和 [Helius RPC](https://www.helius.dev/blog/introducing-gettransfersbyaddress) 域名。

第二轮补充参考 [OpenAI 网络要求](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)、[GitHub Copilot allowlist](https://docs.github.com/en/copilot/reference/copilot-allowlist-reference)、[Gate API](https://www.gate.com/docs/developers/apiv4/en/)、[Rabby](https://rabby.io/)、[Solscan](https://docs.solscan.io/)、[Alchemy RPC](https://www.alchemy.com/docs/reference/batch-requests)、[Ankr RPC](https://www.ankr.com/infrastructure/build-on-ethereum/) 和 [QuickNode](https://www.quicknode.com/docs/welcome)，补齐专用服务域名及 API 主机。

其他分类的来源与边界：

- 广告主库：[Loyalsoldier 固定快照](https://github.com/Loyalsoldier/clash-rules/blob/4006d222fa41c7b3321f162d6a513568b5717141/reject.txt)，提交时间 2026-10-18 22:36 UTC。许可依据[主分支固定版本](https://github.com/Loyalsoldier/clash-rules/blob/ab21f1c70d263c683990a0aed446ad3bf09a2961/LICENSE)，保留在 [licenses/loyalsoldier-gpl-3.0.txt](../licenses/loyalsoldier-gpl-3.0.txt)。该许可归属适用于对应上游内容。
- 服务域名：[v2fly Cloudflare](https://github.com/v2fly/domain-list-community/blob/c16efa599b12a9e4b327949b3ed3f8ffff4b33c3/data/cloudflare)、[Steam](https://github.com/v2fly/domain-list-community/blob/c16efa599b12a9e4b327949b3ed3f8ffff4b33c3/data/steam)、[Telegram](https://github.com/v2fly/domain-list-community/blob/c16efa599b12a9e4b327949b3ed3f8ffff4b33c3/data/telegram)，按本地用途筛选，未直接合并整组关联服务。
- 网络范围：[Cloudflare IPv4](https://www.cloudflare.com/ips-v4/) / [IPv6](https://www.cloudflare.com/ips-v6/)、[Telegram CIDR](https://core.telegram.org/resources/cidr.txt)、[IANA 特殊 IPv4 地址](https://www.iana.org/assignments/iana-ipv4-special-registry/)、[home.arpa RFC 8375](https://www.rfc-editor.org/rfc/rfc8375)。Cloudflare IP 是共享边缘地址，可能覆盖其他客户网站，应排在具体服务规则后。
- `cn-ip.list` 保留历史公司分配，包含境外机房；不应替代 `GEOIP,CN`。`direct.list`、`ad.list` 的历史域名并未全部重新审查所有权或可用性。`analysis.yaml` / `cn-analysis.yaml` 是本地策略例外，没有统一上游分类。
- 已实际下载并比对 [ZJU-Rule 原始上游](https://github.com/lizhist/ZJU-Rule/tree/74be46ff89743e73ce673e366785712b06e11b30/Clash)：该仓库最新提交停在 **2022-02-21**。原 `cn-ip` 与 `ChinaCompanyIp.list` 的 221 条、原 `ad` 与 `BanAD.list` 的 613 条、原 `direct` 与 `Apple.list` / `ChinaDomain.list` 并集的 626 条、原 `download` 的 20 条唯一规则完全相同；没有新的上游增量可同步。本次对这些文件做的是本地修正，尤其 `cn-ip` 不能视作 2026 年新网段数据。
- LAN 规则不接管 `198.18.0.0/15`；fake-IP 应由客户端处理。进程规则依赖平台及客户端的进程识别能力。

如果希望省去手动维护，可以直接订阅 MetaCubeX 的最新 [AI classical YAML](https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/classical/category-ai-!cn.yaml) 和 [Crypto classical YAML](https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/classical/category-cryptocurrency.yaml)，继续使用 `behavior: classical`。上游与本仓库的筛选范围不同，替换后不会保留本仓库的全部自定义规则。`interval` 只会定时重新下载指定 URL，不会自动把上游变更合并到本仓库。


### Framework migration and Claude review (2026-10-19)

The migrated Claude baseline includes VPSDance material under the [retained MIT license](../licenses/vpsdance-mit.txt).

- Crypto: 395 to 450 unique rules. Of the framework's 30 inline rules, 5 were present and 25 were missing; another 30 exact rules preserve the active QuixoticHeart baseline. Broad keywords and Crunchbase remain excluded. Cloudflare: removed two unexpanded include: pseudo-domains (95 to 93).
- Claude: migrated the existing 60-rule policy, then added 7 exact Artifact font/library hosts from the [official network requirements](https://code.claude.com/docs/en/network-config#third-party-hosts-for-artifact-fonts-and-libraries), plus 5 [Statsig SDK endpoints](https://docs.statsig.com/infrastructure/statsig_domains) as preventive coverage (72 total). Statsig documents dynamic endpoint rotation; this is not evidence that Claude contacts every endpoint.
- Compared live [VPSDance Anthropic](https://github.com/VPSDance/ai-proxy-rules/blob/main/rules/clash/anthropic.yaml) (50), [v2fly Anthropic](https://github.com/v2fly/domain-list-community/blob/master/data/anthropic) (9), and [blackmatrix7 Claude](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Clash/Claude/Claude.list) (3). All were already covered, including v2fly's exact CDN host. blackmatrix7's file is dated 2025-06-06. The [xiaolai source and notes](https://github.com/xiaolai/anthropic-claude-surge-rules-set) describe binary/network discovery and shared-host side effects; community attribution is not an official ownership guarantee.
- Official Desktop core domains, downloads, OAuth platform, MCP proxy, content frames and Chrome extension bridge are covered by existing suffixes. The official CLI documentation specifically recommends the same egress for bridge.claudeusercontent.com, claude.ai and api.anthropic.com when using organization IP allowlists. This supports consistent routing, not claims about consumer account bans or undocumented IP detection.
- Shared Artifact hosts added: fonts.googleapis.com, fonts.gstatic.com, cdnjs.cloudflare.com, cdn.jsdelivr.net, cdn.tailwindcss.com, code.jquery.com and unpkg.com. Other sites using these hosts will also use Claude's selected node. Github, package registries and the shared cloudflare-dns.com resolver were not globally moved into Claude; CLI subprocesses and remote/WSL sessions require their own proxy configuration.
- Browser policy is the primary WebRTC control; browser-webrtc.yaml is only a two-rule supplement. Native Tencent rules contain 17 entries. Keep Claude's protected route ahead of generic direct/ad/cloud rules and use an explicit node without DIRECT fallback.

### Complete framework source migration (2026-10-19)

Imported 18 missing framework categories from MetaCubeX and QuixoticHeart. See [upstream-snapshots.json](../upstream-snapshots.json) for fixed MetaCubeX commit URLs and hashes; the QuixoticHeart social-media snapshot is identified by URL and hash. The corresponding GPL-3.0 texts are retained in licenses/metacubex-gpl-3.0.txt and licenses/quixoticheart-gpl-3.0.txt. Imported payloads are unchanged; generated Sing-Box files are converted derivatives.

All 37 categories are registered in catalog.json and generated into sing-box/. The ASN expansion records the RIPE API response's announced prefixes for AS399358. Its timestamp is in asn-prefixes.json. This is a snapshot of announced prefixes, not a claim to include every historical or future allocation.

The previous recommendation to keep VPSDance AI in the framework is superseded: the framework now uses this repository's AI policy. Claude and AI routes precede the broader advertisement lists. Geographic China routing uses cn-ipcidr, not cn-ip.list. The old embedded Claude endpoint now redirects to the owned rule file.
