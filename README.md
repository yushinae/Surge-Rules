# Surge Rules

## 跨机场模块：Airport Portable

`Airport-Portable.sgmodule` 是 `AmyTelecom` 的替代模块，保留其域名判断、优先顺序和直连设置，但把具体节点换成固定的地区策略组。

| 用途示例 | 出口组 |
| --- | --- |
| X、Grok、Hyperliquid | `Exit-JP`（日本） |
| Bybit、Deribit | `Exit-TW`（台湾） |
| OpenAI、anthropic.com | `Exit-US`（美国） |
| Polymarket | `Exit-HK`（香港） |

### 第一次配置

1. 如果正在用机场的只读托管配置，在 Surge 里创建关联配置（Linked Profile），保留原配置作为回退。让 `[Proxy]` 继续跟随机场订阅，但让 `[Proxy Group]` 保存在可编辑的本地配置中。保留原有策略组和规则。
2. 把 [`Airport-Groups.dconf`](Airport-Groups.dconf) 中的四条 `Exit-*` 追加到关联配置已有的 `[Proxy Group]` 段，不要替换整个段。先到 Surge 的策略组界面确认每组出现了正确地区的节点，并选中一个。没有合适的节点时，保持 `REJECT`，不要用 `DIRECT` 假装地区出口。
3. 把 [`Airport-Portable.sgmodule`](Airport-Portable.sgmodule) 的 Raw 地址添加到 Surge 的「模块」，启用新模块，停用旧 `AmyTelecom`。不要同时启用两个模块。
4. `Nostr的Rules` 仍然作为外部规则集使用，现有出口留在 Surge 的规则里设置；它不需要导入为模块。

换机场时，保留这份关联配置和 `Exit-*` 的组名，只调整本地节点来源，再检查各地区组的选中节点。新机场如果只用编号命名，需调整本地组的筛选或手动指定节点，模块规则不需要改。真实订阅地址只存放在 Surge，不提交到仓库。
