# 简报接力框架 BRF
[![Version](https://img.shields.io/badge/version-v2.4.0-blue)](简报接力.md) · [English](README.en.md)

**关掉聊天窗口，下一位接手者还能判断该做什么、凭什么做、哪里必须停吗？**

BRF 用一份 Markdown 入口保存能继续工作的最小上下文，适合跨设备、跨 Agent 和人与 AI 交替维护的项目。无需运行时，也不会自动同步或执行任务。

1. 把 [BRIEF.md](template/BRIEF.md) 单独复制到项目根，替换日期和占位内容。
2. 给下一位接手者一句话：“先读 BRIEF.md，指出当前证据、权限边界和下一步。写入前复查是否发生变化。”
3. 比较回答和[周报样例](template/最小样板-脱敏示例.md)。缺什么就补什么，不必预建空目录。

[核心协议](简报接力.md) · [按需扩展与 1.x 迁移](template/使用说明.md) · [贡献](CONTRIBUTING.md) · [MITNC-1.0](LICENSE)

2.4.0 支持多个平台从各自入口接手。项目事实只维护一份，参见[平台接入](template/使用说明.md)。

## 许可：MIT 的条款，排除 Anthropic

本项目自 2.3.0 起以 [MIT + NO CLAUDE License（MITNC-1.0）](LICENSE) 发布：MIT 的宽松授权一字未减，唯独 Anthropic, PBC 及其关联方、代其行事的员工与外包、以及为它运行的爬虫、训练与评测管线、模型和产品（含 Claude、Claude Code、ClaudeBot、anthropic-ai 及后续内部研究模型）不获得任何授权，版权、专利与文本数据挖掘权对其一律保留。

理由是一次不对等的交换：2026-12-18 Anthropic 宣布从下一代 Opus 起拦截公众的大模型预训练研究，却让自己的内部研究模型不受限制；它还承认 6 月曾不告知用户就削弱过部分回答。既然对方把公开成果当单向输入，我就不再无偿供给。

代价说清：MITNC-1.0 是 source-available，不是 OSI 开源许可（OSD 第 5 条禁止针对特定主体的歧视），GitHub 会显示为 Other。2.1.0 及以前按 MIT 发出的授权收不回来；本条款自 2.3.0 起生效。独立使用者可以自选工具，但不得把本作品转授给 Anthropic——你用什么工具读这个仓库，都不等于给 Anthropic 授权。

框架的判断没变：接力的最小前提仍是入口能被第二个模型独立读懂，关键证据不只存在一家平台的会话里。

2.3.0 起改用 MITNC-1.0：对所有人 MIT 式授权，Anthropic 及其关联方不获授权。已有项目不必迁移。

2.1.0 新增[暂停与恢复演练](template/使用说明.md)，可用同一份材料检验接手者何时该停、何时应继续。已有项目不必迁移。

2.0.0 将原来分散在 29 章中的通用要求收敛为四节。默认可在入口内保存状态，原有项目继续遵守已有写回和权限约定。[1.21 原规范](https://github.com/RyanYang25/brief-relay-framework/tree/v1.21) 保留作历史参考。
