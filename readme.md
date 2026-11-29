# ss-rule

个人分流规则仓库，同时支持 **Shadowrocket（小火箭）** 和 **Quantumult X**。

核心思路：Claude、ChatGPT 等指定服务走**住宅 IP**。Google 的翻译脚本和验证主机使用同一个普通代理策略。住宅分组只允许手动选择住宅节点，住宅节点不可用时停止使用。

住宅策略的长期维护约束见 [住宅节点策略约定](docs/residential-policy.md)。

IP125 主站和探测接口共用 Claude 住宅出口，接口清单、更新方法及暂不启用的自动核验方案见 [IP125 住宅出口分流与检测说明](docs/ip125-claude-routing.md)。

Shadowrocket 已恢复本次 DNS 调整前的策略：阿里 / 腾讯 DNS 为主，境外 DoH 备用，直连域名允许系统 DNS；撤销强制本地解析。IPPure 随机探测域名仍归入 Claude 分组，检测原理及回退说明见 [IPPure DNS 检测与分流配置](docs/ippure-dns-routing.md)。

本次故障反馈、回退提交、配置差异和客户端复查步骤见 [2026 年 11 月 11 日 DNS 故障与回退记录](docs/dns-rollback-2026-11-11.md)。

## 目录结构

```
ss.conf                     Shadowrocket 完整配置（含策略组）
quantumultx.conf            Quantumult X 完整配置（不含订阅，需自行添加）
rules/
├── family/                 按服务拆分的住宅IP规则（Shadowrocket/Surge 格式）
│   ├── Claude.list
│   └── ChatGPT.list
├── family_ip.list          其余需要住宅IP的杂项（ping0、fast.com 等）
├── proxy/                  需要走代理的服务（AI.list、YouTube.list）
├── direct/direct_ip.list   直连（lilybearing、aliyun、Tailscale）
└── quantumultx/            上述规则的 Quantumult X 原生格式版本
    ├── ss-rule.list        ⭐ 融合版：全部规则按优先级合并，一条链接搞定
    └── *.list              各服务单独拆分版
docs/                       住宅出口分流说明、DNS 优化与防污染排查笔记
optimize/                   VPS TCP 调优
```

---

## Shadowrocket 使用

懒人配置，含策略组，开箱即用（基于 [LOWERTOP/Shadowrocket](https://github.com/LOWERTOP/Shadowrocket) 懒人配置修改）。

配置地址：<https://raw.githubusercontent.com/zouhuigang/ss-rule/refs/heads/main/ss.conf>

![二维码](https://raw.githubusercontent.com/zouhuigang/ss-rule/refs/heads/main/figure/ss.png)

**导入方法**：
- 方法一：用 Safari 或 Shadowrocket 扫描上方二维码；
- 方法二：Shadowrocket → 配置 → 右上角 ➕ → 粘贴配置地址 → 下载。

导入后在 `ⓘ → 代理分组` 中为 Claude、ChatGPT 和住宅IP 手动选择指定住宅节点。最好断开重连一次让规则生效。

**分流方式说明**：

```
[Proxy Group]
Claude = select,select=0,policy-regex-filter=静态住宅(节点|Ip)|真实公寓家庭宽带
[Rule]
RULE-SET,https://raw.githubusercontent.com/zouhuigang/ss-rule/refs/heads/main/rules/family/Claude.list,Claude
```

名称包含「静态住宅节点」「静态住宅Ip」或「真实公寓家庭宽带」的现有节点可加入候选，不限制前后缀或线路编号。例如「专属纯净静态住宅Ip-本地线路」和「美国加州-真实公寓家庭宽带 · CN2 线路 1」都能匹配。`Ip` 按大写 I、小写 p 书写，节点名称本身不能证明出口的住宅属性。默认选择客户端列表中的首个匹配，可在分组中手动调整。没有匹配时需修复节点名称或订阅，空组自动阻断尚未验证。

普通代理分组使用 `代理IP = select,PROXY,policy-select-name=PROXY`，不混入住宅节点。`PROXY` 跟随小火箭首页选中的节点，因此首页应选择普通专线；住宅网址由住宅分组单独选择出口。全局路由使用「配置」。

Chrome 内置翻译和验证主机同走「谷歌服务」，默认使用首页节点。旧版用户需要更新完整配置，以加载这次策略组变更。

代理节点不支持 UDP 转发时，Shadowrocket 和 Quantumult X 均拒绝该 UDP 连接。该设置位于完整配置的通用设置段，需要更新并启用完整配置。只订阅分流规则的 Quantumult X 用户可在自己的 `[general]` 段设置 `fallback_udp_policy = reject`。

`select` 为纯手动切换（不会自动切走，保证 IP 纯净度可控）；`RULE-SET` 后跟规则文件地址和分组名。

---

## Quantumult X 使用

### 方式一：完整配置（推荐新装）

配置地址：<https://raw.githubusercontent.com/zouhuigang/ss-rule/refs/heads/main/quantumultx.conf>

设置 → 配置文件 → 下载/替换。已内置策略组、DNS（DoH3 防污染）、分流引用，**不含节点订阅**，导入后需要：

1. 添加自己的节点订阅（节点 → 节点资源 → 引用，或编辑 `[server_remote]`）；
2. 指定住宅节点的名称需包含 `静态住宅节点`、`静态住宅Ip` 或 `真实公寓家庭宽带`，「住宅节点」保持手动选择；
3. 首页勾选一个普通代理节点（内置 `proxy` 策略与 `final` 兜底跟随该选择）。

### 方式二：只订阅分流规则（保留自己现有配置）

风车 → 分流 → 引用，添加融合版规则集（**不要设置「策略偏好」**，每行自带策略）：

```
https://raw.githubusercontent.com/zouhuigang/ss-rule/refs/heads/main/rules/quantumultx/ss-rule.list
```

融合版引用「住宅节点」和「代理节点」两个策略组。请在配置文件的 `[policy]` 中使用以下策略名称。`direct`、`proxy` 和 `reject` 为内置策略。

```ini
[policy]
static = 住宅节点, server-tag-regex=静态住宅(节点|Ip)|真实公寓家庭宽带
static = 代理节点, proxy
```

也可以按服务单独订阅 `rules/quantumultx/` 下的拆分版（Claude.list、ChatGPT.list、Google.list、AI.list、YouTube.list、direct_ip.list、family_ip.list）。Google.list 将翻译脚本和验证主机交给「代理节点」。

### ⚠️ 注意事项

- QX 中 `filter_remote` **先于** `filter_local` 匹配，且引用列表**自上而下**依次匹配；
- 若同时订阅了其他通用规则集（如 blackmatrix7 的 Global.list），**本仓库的规则排在通用规则集上面**，让住宅域名优先命中指定住宅分组。
- QX 的策略组无法在图形界面创建，只能写在配置文件 `[policy]` 段中。

---

## 与 Shadowrocket 的差异（QX 版）

| ss.conf (Shadowrocket) | Quantumult X 等价实现 |
|---|---|
| `[Proxy Group]` select / url-test | `[policy]` static / url-latency-benchmark |
| `RULE-SET` 远程规则 | `[filter_remote]` 引用 |
| `[Host]` `server:system` / `always-real-ip` | `[general]` `dns_exclusion_list` |
| `dns-server = h3://...`（DoH3） | `[dns]` `prefer-doh3` + `doh-server` |
| `tun-excluded-routes` | `[general]` `excluded_routes` |
| `udp-policy-not-supported-behaviour = REJECT` | `[general]` `fallback_udp_policy = reject` |
| `PROCESS-NAME` 规则 | 不支持（本身在 iOS 上也无效），Tailscale 靠 CGNAT 网段 IP 规则直连 |

## 参考

- [LOWERTOP/Shadowrocket 懒人配置](https://github.com/LOWERTOP/Shadowrocket)
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)
- [Anthropic 官方 API IP 段](https://docs.anthropic.com/en/api/ip-addresses)
- [Shadowrocket-ADBlock-Rules-Forever](https://johnshall.github.io/Shadowrocket-ADBlock-Rules-Forever/lazy_group.conf)
- 规则自动更新[捷径](https://www.icloud.com/shortcuts/20bd590bc99e4ef0a157d2fe6e8c273d)（Shadowrocket 用）
