# AIRuleSet

`ai_rules.qx.list` 是 Quantumult X 分流规则，使用三个策略名：`COPILOT`、`OPENAI`、`CLAUDE`。

- 请在 Quantumult X 中创建同名策略组。
- 订阅本规则时不要设置 `force-policy`，否则三个策略名会被覆盖。

`ai_rules.clash.yaml` 是 mihomo（Clash Meta）配置片段，包含三个同名策略组和三个内联规则集（`rule-providers`，`type: inline`）。需要 mihomo v1.19.1 或更高版本，不支持原版 Clash。

- 使用前需添加节点（`proxies` 或 `proxy-providers`），或将 `proxy-groups`、`rule-providers` 和 `rules` 合并进已有配置。
- 合并时把 `RULE-SET` 规则放在原有规则之前。
- 修改规则时请同步更新两个文件。

部分域名参考 [VPSDance/ai-proxy-rules](https://github.com/VPSDance/ai-proxy-rules)。
