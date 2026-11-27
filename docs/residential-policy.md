# 住宅节点策略约定

确认日期为 2026-10-22，节点名称筛选最后更新于 2026-11-20。来源为仓库维护者明确要求。

## 核心原则

> 宁可用户无法使用，也不要使用普通代理或低质量节点。

`住宅IP`、`ChatGPT`、`Claude`、`Google` 属于住宅策略，只允许手动选择指定住宅节点。不得为提高可用性添加 `代理IP`、`PROXY`、`DIRECT`、普通机场节点或其他普通代理分组作为候选或兜底，也不得通过嵌套分组间接引入这些出口。

所有住宅节点不可用时，应排查或恢复住宅线路，不能改走普通代理。此约束适用于配置文件、示例、生成模板及使用说明；后续维护必须保留。

## 支持的节点名称

名称包含「静态住宅节点」「静态住宅Ip」或「真实公寓家庭宽带」的现有节点可加入候选，不限制前后缀或线路编号。其中 `Ip` 按大写 I、小写 p 书写。2026-11-20 按维护者确认加入「真实公寓家庭宽带」。可匹配的示例包括：

- `专属纯净静态住宅节点`
- `专属纯净静态住宅Ip-连接线路1`
- `专属纯净静态住宅Ip-连接线路2`
- `专属纯净静态住宅Ip-连接线路3`
- `专属纯净静态住宅Ip-连接线路4`
- `专属纯净静态住宅Ip-连接线路5`
- `专属纯净静态住宅Ip-本地线路`
- `美国加州-真实公寓家庭宽带 · CN2 线路 1`

这些名称是配置兼容约定，不代表仅凭节点名称就能验证出口的住宅属性或质量。使用者应确认实际出口符合要求。

## Shadowrocket 配置

`ss.conf` 中各住宅分组使用相同的名称包含匹配正则，仅从客户端现有节点中筛选候选：

```ini
[Proxy Group]
住宅IP = select,select=0,policy-regex-filter=静态住宅(节点|Ip)|真实公寓家庭宽带
```

`ChatGPT`、`Claude`、`Google` 分组采用同样写法。

- 不静态列出候选名称，也不用 `policy-select-name` 固定旧名称，避免引用不存在的节点。
- 正则匹配包含完整关键词的节点名称。「住宅」「静态」「家宽」「CN2」和「ISP」单独出现时均不会加入候选。
- `select=0` 默认选择首个匹配的住宅节点。匹配顺序跟随客户端节点列表，正则分支的书写顺序不代表节点优先级，也不按线路编号排序。
- 2026-10-31 用户要求移除「住宅节点缺失-禁止连接」：配置不再创建本地阻断节点，也不再将它加入筛选候选，避免有住宅节点时误选阻断项。
- 没有匹配住宅节点时，应修复订阅或节点名称后再使用；当前配置没有实现经验证的空组自动阻断，不能保证无匹配时不会回退首页节点。
- 保持 `select` 手动选择，不运行测速，不因连接失败自动更换住宅出口。节点存在但不可用时，需手动换另一条住宅线路或等待修复。

### 2026-10-22 排查记录

原配置虽然移除了普通代理候选，但仍默认选择旧名称「专属纯净静态住宅节点」。客户端订阅已有线路1～4，规则测试却显示 `ip125.com → 住宅IP → 🚀【极速专线】洛杉矶CN2-线路3`，与首页选中节点一致。

因此不能把“静态候选列表里只有住宅名称”等同于“缺失节点就会拒绝连接”。当时改为筛选实际存在的节点，并加入本地阻断候选；该候选随后因误选问题按用户要求移除。导入后应再次检查客户端规则测试及实际连接日志，尤其是更新前已有缓存选择的设备。

以下为 2026-10-22 的历史规则测试结果，不代表移除阻断候选后的空组行为：

| 场景 | 测试结果 |
|---|---|
| 当前订阅有线路1～4，旧名称不存在 | `ip125.com → 住宅IP → 专属纯净静态住宅Ip-连接线路1` |
| 临时分组只匹配本地阻断候选，模拟全部住宅节点缺失 | `住宅空组验证 → 住宅节点缺失-禁止连接` |

临时测试分组和测试域名规则验证后移除。上述是规则解析验证，不是出口 IP 检测。

## Quantumult X 与普通代理策略

Quantumult X 的住宅策略同样只允许指定住宅节点。`quantumultx.conf` 的「住宅节点」和「Google」使用 `server-tag-regex=静态住宅(节点|Ip)|真实公寓家庭宽带`，与 Shadowrocket 使用相同的名称筛选范围，保持手动选择。需核对筛选出的节点及实际出口。

普通代理和住宅代理按域名规则分流，候选分开管理：

```ini
代理IP = select,PROXY,policy-select-name=PROXY
```

普通代理分组不混入住宅节点。`PROXY` 跟随小火箭首页选中的节点，首页应选择普通专线（如极速专线），全局路由使用「配置」。如果首页改选住宅节点，普通代理规则也会跟随住宅出口，因此这条简化配置依赖正确的首页选择。

- 住宅域名规则 → `住宅IP` / `ChatGPT` / `Claude` / `Google` → 指定住宅节点。
- 普通代理域名规则 → `代理IP` 或 `PROXY` → 首页选择的普通节点。
- 直连域名规则 → `DIRECT`。

Quantumult X 的普通代理分组同样仅保留 `proxy`，不嵌套「住宅节点」。

## IP 检测网站分流记录

2026-10-22 按维护者要求，将 `ping0.cc` 与 `ip125.com` 放在同一住宅规则集中，用于通过住宅出口访问。这次规则变更对应提交 `ece5987`。下表及片段记录当时的配置；IP125 当前优先进入 Claude 分组，见下方更新说明。

| 客户端 | 域名及其子域名 | 目标分组 | 维护文件 |
|---|---|---|---|
| Shadowrocket | `ip125.com`、`ping0.cc` | `住宅IP` | [rules/family_ip.list](../rules/family_ip.list) |
| Quantumult X 拆分版 | `ip125.com`、`ping0.cc` | `住宅节点` | [rules/quantumultx/family_ip.list](../rules/quantumultx/family_ip.list) |
| Quantumult X 融合版 | `ip125.com`、`ping0.cc` | `住宅节点` | [rules/quantumultx/ss-rule.list](../rules/quantumultx/ss-rule.list) |

Shadowrocket 规则集中的条目：

```ini
DOMAIN-SUFFIX,ip125.com
DOMAIN-SUFFIX,ping0.cc
```

`ss.conf` 通过以下规则将整个清单交给「住宅IP」分组：

```ini
RULE-SET,https://raw.githubusercontent.com/zouhuigang/ss-rule/refs/heads/main/rules/family_ip.list,住宅IP
```

Quantumult X 两份规则中的对应条目：

```ini
HOST-SUFFIX,ip125.com,住宅节点
HOST-SUFFIX,ping0.cc,住宅节点
```

### 2026-11-11 IP125 优先进入 Claude 分组

`ip125.com` 现同时存在于 `rules/family/Claude.list` 和 `rules/family_ip.list`；`ss.conf` 先引用 Claude 清单，因此主站优先命中 `Claude` 分组。IP125 首页使用的第三方探测及备用接口也纳入 Claude 清单，Quantumult X 拆分版及融合版同步使用「住宅节点」。`ping0.cc` 仍由原有「住宅IP」或「住宅节点」策略处理。

接口清单、主机匹配的影响范围及暂不启用的自动核验方案见 [IP125 住宅出口分流与检测说明](ip125-claude-routing.md)。分流本身不验证 IP 纯净度。

### 更新与检查

1. 更新客户端订阅的远程规则集。Shadowrocket 更新 Claude 清单，并确认 `family_ip.list` 已包含 `ping0.cc`；Quantumult X 更新正在使用的拆分版或融合版引用。
2. Shadowrocket 全局路由保持「配置」，首页选择普通专线；「Claude」和「住宅IP」分组分别手动选择实际存在的指定住宅节点。
3. 在客户端测试 `ip125.com` 及其探测接口命中「Claude」、`ping0.cc` 命中「住宅IP」；Quantumult X 均命中「住宅节点」，并解析到指定住宅节点。
4. 访问两个网站，并结合连接日志核对实际出口。若仍显示普通专线，检查规则缓存、分组当前选择及是否存在更高优先级规则。

2026-10-22 添加 `ping0.cc` 时已检查三份规则文件的内容一致性和差异格式；尚未对 `ping0.cc` 完成客户端规则测试或实际出口验证。其他域名上的第三方请求不因本条后缀规则自动归入住宅分组。

## Google 住宅分流

Google 搜索、账号、Gmail、Drive、翻译和共用 API、静态资源域名由独立的「Google」住宅分组处理。Shadowrocket 维护 [Google.list](../rules/family/Google.list)，Quantumult X 同步维护 [拆分版](../rules/quantumultx/Google.list) 和 [融合版](../rules/quantumultx/ss-rule.list)。新增域名时同步三处。搜索地区域名来自 Google，Chrome 从 `translate.googleapis.com` 下载的翻译脚本由 `googleapis.com` 后缀覆盖。[Google 搜索地区域名](https://www.google.com/supported_domains) · [Chrome 企业版主机清单](https://support.google.com/chrome/a/answer/6334001) · [Chromium 翻译脚本源码](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/translate/core/browser/translate_script.cc)

完整配置中，Gemini 等 AI 服务和 YouTube 的现有专用规则优先匹配，包含这些规则已覆盖的共享主机。Shadowrocket 原有「谷歌服务」继续处理 Google 住宅清单未覆盖且命中第三方 Google 清单的流量。

更新完整客户端配置以载入「Google」分组及规则。Shadowrocket 全局路由使用「配置」，首页选择普通节点，在「Google」手动选择指定住宅节点。Quantumult X 只订阅分流规则的用户先在 `[policy]` 添加「Google」分组，再刷新规则。重新打开英文页面，右键翻译并在连接日志里确认 `translate.googleapis.com` 命中「Google」和选定的节点。手动翻译成功后，可在 `chrome://settings/languages` 将英文加入自动翻译列表。[Chrome 翻译设置](https://support.google.com/chrome/answer/173424?hl=zh-Hans)

## 修改时检查

1. 各住宅分组使用相同的包含匹配正则，覆盖旧名称、本地住宅线路和「真实公寓家庭宽带」线路。
2. 候选及嵌套分组不含普通代理或直连出口。
3. 不引入自动切换到普通代理的策略。
4. README 和配置示例不再指导用户将住宅服务切换到「代理IP」。
