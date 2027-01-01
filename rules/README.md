# rules 目录说明

本目录存放自定义 Clash/Mihomo 规则列表，格式为 Clash classical text，一行一条规则。

## 文件说明
- AI.list：AI 手工规则、自动同步的 Claude 社区域名区块，以及由官方 `chatgpt-voice.json` 自动生成的语音 IP 区块。更新方式见 `../scripts/README.md` 的 `update_ai_rules.py` / `update_chatgpt_voice.py`；不要手工修改 auto 区块。
- CN.txt：用于 iKuai 的自定义运营商 IP 分流，内容为国内 IP。
- Direct.list：直连规则。
- GameDownload.list：游戏下载/更新相关规则。
- QXRewriteDirect.list：仅供 Quantumult X 使用的重写直连例外，让 12306、高德的指定广告接口先进入重写处理；必须位于广告屏蔽规则之前，不用于 Mihomo。
- Custom_Port_Direct.yaml：旧非 80/443 端口直连规则，保留供已有消费者兼容使用；主 `mihomo.yaml` 已改用常见 Web 端口与漏网之鱼兜底，不再订阅此清单。
- JP.list：日本相关规则；其中 `unity.com`、`unity3d.com` 须留存 `JP.list` 走日本出口，避免经香港节点触发 Akamai 302 重定向至 `download.unitychina.cn`（返回 404）。
- Rules.list：通用补充规则。
- US.list：美国相关规则。

## 格式约定
- 规则关键字示例：DOMAIN、DOMAIN-SUFFIX、DOMAIN-KEYWORD、IP-CIDR、IP-CIDR6（可选 ,no-resolve）。
- 每行只写一条规则，避免空行和多余空格。

## Claude / Claude Code

Claude 域名由现有 `AIMerged.yml` 工作流每天北京时间 09:00 从 [MetaCubeX 的 Anthropic 列表](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/anthropic.list) 同步到 `AI.list` 的 `Claude START/END (auto)` 区块，同时加入根目录 `AIMerged.list`。这份规则来自持续维护的社区域名数据；[v2fly 上游](https://github.com/v2fly/domain-list-community/commits/master/data/anthropic) 在 2026-10-02 新增了 `claude.dev`。不要手工编辑该区块；下载或校验失败时保留旧清单。

`AI.list` 保留区块外的官方服务 IP、辅助服务及兼容补充项，统一通过 `mihomo.yaml` 的 `Custom_AI` 分流到 `🤖 AI节点`。`anthropic.com` 已覆盖 API、`statsig.anthropic.com` 和 `mcp-proxy.anthropic.com` 等子域名；`claude.com` 覆盖 `platform.claude.com` 的 OAuth 令牌交换与刷新。

`mihomo.yaml` 同时通过 `nameserver-policy` 的 `rule-set:Custom_AI` 复用本清单中的域名规则，使用指定 `#🤖 AI节点` 的独立 DoH。连接规则优先于广告屏蔽和服务大类，保留 Android Play Store 的进程特例；IP 规则只用于连接分流，不参与 DNS 匹配。AI 组不可用时，该解析策略不回退国内 DNS。客户端覆写或外层 DNS 转发仍需核对实际运行配置。

补充清单核对日期：2026-10-06。

| 范围 | 规则目标 |
| --- | --- |
| Claude 产品及内容域名 | `claude.ai`、`anthropic.com`、`claude.com`、`claude.dev`、`claudeusercontent.com`、`claudemcpclient.com`、`claudemcpcontent.com`、`clau.de` |
| 官网 CDN | `servd-anthropic-website.b-cdn.net` |
| 功能开关、分析与遥测 | `cdn.growthbook.io`、`cdn.usefathom.com`、`http-intake.logs.us5.datadoghq.com` |
| 更新与插件元数据 | `downloads.claude.ai`（已由域名后缀规则覆盖）、`storage.googleapis.com` |
| 官方服务接入 IP | `160.79.104.0/23`、`2607:6bc0::/48`，作为直接连接 IP 时的补充 |

Google Cloud Storage 是共享服务，`storage.googleapis.com` 规则会将这个主机的所有连接交给 AI 节点；域名规则无法按存储桶路径区分 Claude 下载。Anthropic 的 `160.79.104.0/21` 是服务端发起工具调用等请求的出口范围，本清单使用官方公布的接入范围 `/23`。

来源：[MetaCubeX Anthropic 规则](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/anthropic.list)、[Claude Code 官方网络清单](https://code.claude.com/docs/en/network-config#network-access-requirements)、[官方 IP 地址](https://platform.claude.com/docs/en/api/ip-addresses)、[v2fly 社区 Anthropic 域名](https://github.com/v2fly/domain-list-community/blob/master/data/anthropic)、[blackmatrix7 Claude 规则](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Clash/Claude/Claude.list)、[社区扩展规则](https://github.com/xiaolai/anthropic-claude-surge-rules-set/blob/main/domains.yaml)。`cdn.growthbook.io` 和 Datadog 的具体主机也核对过 Claude Code 2.1.220 的二进制域名字符串。ACL4SSR 的 Claude 清单核对时仅有两个基础域名；blackmatrix7 的清单有三个目标，作为辅助服务参考。

首次切换需要更新配置订阅以移除原来直接订阅社区 MRS 的 `Claude_Community` 提供器；此后只需刷新 Clash 的 `Custom_AI`，客户端默认每 86400 秒更新，无需重启 TUN。第三方 API 网关不属于这些官方域名，需要按实际网关另行设置规则；这份清单覆盖网络分流，无法保证服务端的账号或地区判定结果。
