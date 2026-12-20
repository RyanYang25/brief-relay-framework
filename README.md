# 简报接力框架 BRF
[![Version](https://img.shields.io/badge/version-v2.1.0-blue)](简报接力.md) · [English](README.en.md)

**关掉聊天窗口，下一位接手者还能判断该做什么、凭什么做、哪里必须停吗？**

BRF 用一份 Markdown 入口保存能继续工作的最小上下文，适合跨设备、跨 Agent 和人与 AI 交替维护的项目。无需运行时，也不会自动同步或执行任务。

1. 把 [BRIEF.md](template/BRIEF.md) 单独复制到项目根，替换日期和占位内容。
2. 给下一位接手者一句话：“先读 BRIEF.md，指出当前证据、权限边界和下一步。写入前复查是否发生变化。”
3. 比较回答和[周报样例](template/最小样板-脱敏示例.md)。缺什么就补什么，不必预建空目录。

[核心协议](简报接力.md) · [按需扩展与 1.x 迁移](template/使用说明.md) · [贡献](CONTRIBUTING.md) · [MIT](LICENSE)

2.1.0 新增[暂停与恢复演练](template/使用说明.md)，可用同一份材料检验接手者何时该停、何时应继续。已有项目不必迁移。

2.0.0 将原来分散在 29 章中的通用要求收敛为四节。默认可在入口内保存状态，原有项目继续遵守已有写回和权限约定。[1.21 原规范](https://github.com/RyanYang25/brief-relay-framework/tree/v1.21) 保留作历史参考。
