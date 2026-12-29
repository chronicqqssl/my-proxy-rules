# my-proxy-rules

公开的个人代理分流规则仓库，提供永久 Raw 直链免 Token 订阅。仅存放通用分流规则，不包含任何客户端全局配置段头、节点、IP、Token 或订阅信息。

> **隐私提醒**：本仓库为 **PUBLIC（完全公开）** 仓库，任何提交记录均对外可见。**个人域名与自建服务域名请仅保留在各设备本地配置中，严禁提交到此公开仓库。**

## 文件分工

| 文件 | 用途 | 规则格式 | 是否可直接远程订阅 |
| --- | --- | --- | --- |
| `AI.list` | AI 专属分流规则集 | 纯匹配项（不含策略名后缀、无 `RULE-SET` / `FINAL`） | **是**（直接用 Raw 链接订阅） |
| `rules.list` | 通用完整规则参考母本 | 含策略名（`AI` / `DIRECT` / `Proxy`） | **否**（仅作集中存档与查阅） |
| `handoff.md` | 维护与 AI 交接文档 | Markdown | — |

## 客户端订阅示例（`AI.list`）

Raw 直链：

```text
https://raw.githubusercontent.com/chronicqqssl/my-proxy-rules/main/AI.list
```

> **顺序约束（重要）**：在任何客户端配置中，**`AI.list` 必须排在 `Microsoft.list` 之前**（例如 `copilot.microsoft.com` 若排在 `Microsoft.list` 之后，会被后者抢先命中直连）。

### Surge

在规则段中按以下顺序添加（将 `AI` 替换为你本地的 AI 策略组名）：

```ini
RULE-SET,https://raw.githubusercontent.com/chronicqqssl/my-proxy-rules/main/AI.list,AI
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/Apple/Apple.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/Microsoft/Microsoft.list,DIRECT
```

### Loon

在远程规则配置中添加（同样确保排在 `Microsoft.list` 之前）：

```ini
https://raw.githubusercontent.com/chronicqqssl/my-proxy-rules/main/AI.list, policy=AI, tag=AI, enabled=true
```

### Shadowrocket

在规则配置中添加 `RULE-SET` 订阅，URL 填写上述 `AI.list` Raw 直链，策略选择 `AI`，并确保排序位于 `Microsoft.list` 之前。
