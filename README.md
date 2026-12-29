# AIRuleSet

`ai_rules.qx.list` 是 Quantumult X 分流规则，使用三个策略名：`COPILOT`、`OPENAI`、`CLAUDE`。

- 请在 Quantumult X 中创建同名策略组。
- 订阅本规则时不要设置 `force-policy`，否则三个策略名会被覆盖。

也可以用 `copilot.qx.list`、`openai.qx.list`、`claude.qx.list` 分别订阅（与合并文件二选一）：

```ini
[filter_remote]
https://raw.githubusercontent.com/zxw2026-51/AIRuleSet/main/copilot.qx.list, tag=Copilot, enabled=true
https://raw.githubusercontent.com/zxw2026-51/AIRuleSet/main/openai.qx.list, tag=OpenAI, enabled=true
https://raw.githubusercontent.com/zxw2026-51/AIRuleSet/main/claude.qx.list, tag=Claude, enabled=true
```

- 单独订阅时，可用 `force-policy=策略组名` 改用你自己的策略组。

`ai_rules.clash.yaml` 是 mihomo（Clash Meta）配置片段，包含三个同名策略组和三个内联规则集（`rule-providers`，`type: inline`）。需要 mihomo v1.19.1 或更高版本，不支持原版 Clash。

- 使用前需添加节点（`proxies` 或 `proxy-providers`），或将 `proxy-groups`、`rule-providers` 和 `rules` 合并进已有配置。
- 合并时把 `RULE-SET` 规则放在原有规则之前。
- 修改规则时请同步更新 `ai_rules.qx.list`、`ai_rules.clash.yaml` 和对应的单独规则集（`*.yaml`、`*.surge.list`、`*.qx.list`）。

`copilot.yaml`、`openai.yaml`、`claude.yaml` 是只含 `payload` 的规则集，可在 mihomo 中按 URL 引用：

```yaml
rule-providers:
  copilot:
    type: http
    behavior: classical
    url: https://raw.githubusercontent.com/zxw2026-51/AIRuleSet/main/copilot.yaml
    path: ./ruleset/copilot.yaml
    interval: 86400
  openai:
    type: http
    behavior: classical
    url: https://raw.githubusercontent.com/zxw2026-51/AIRuleSet/main/openai.yaml
    path: ./ruleset/openai.yaml
    interval: 86400
  claude:
    type: http
    behavior: classical
    url: https://raw.githubusercontent.com/zxw2026-51/AIRuleSet/main/claude.yaml
    path: ./ruleset/claude.yaml
    interval: 86400

rules:
  - RULE-SET,copilot,COPILOT
  - RULE-SET,openai,OPENAI
  - RULE-SET,claude,CLAUDE
```

`copilot.surge.list`、`openai.surge.list`、`claude.surge.list` 是 Surge 规则集，可按 URL 引用：

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/zxw2026-51/AIRuleSet/main/copilot.surge.list,COPILOT
RULE-SET,https://raw.githubusercontent.com/zxw2026-51/AIRuleSet/main/openai.surge.list,OPENAI
RULE-SET,https://raw.githubusercontent.com/zxw2026-51/AIRuleSet/main/claude.surge.list,CLAUDE
```

- 第三列是你的策略组名，可按需修改。
- 将 `RULE-SET` 行放在原有规则之前。

部分域名参考 [VPSDance/ai-proxy-rules](https://github.com/VPSDance/ai-proxy-rules)。
