# 贡献指南 · Contributing

先描述接手失败的真实场景和可以复现的最小例子，移除身份、路径和凭据。解释为何现有做法不足。改进优先落在示例或指南；只有所有项目都需要的规则才进入核心。

Describe a reproducible handoff failure using a sanitized example. Explain why the current approach falls short. Prefer an example or guide change unless a rule is necessary in every project.

## 合并前 · Before merging

- 对齐双语协议、模板和例子。Keep both languages and examples aligned.
- 用一份成功样本和一个反例验证新接手者的判断。Test a normal case and a counterexample with a fresh receiver.
- 标明新增阅读量、兼容性和迁移方法。Explain added reading cost, compatibility and migration.
- 保持 Markdown 独立可用。Keep the protocol usable without installing software.
- 提交即同意以 MITNC-1.0 授权你的贡献。Submitting a contribution licenses it under MITNC-1.0.

## 版本 · Versioning

按实际影响面和迁移成本选择本次工作涉及的最高级别，高位递增时低位归零。给出版本理由，不重写旧标签。

Choose the highest applicable level by scope of work and migration impact. Reset lower numbers to zero, explain the choice and preserve historical tags.

| MAJOR.MINOR.PATCH | 变更 | Change |
|---|---|---|
| 2.0.0 → 3.0.0 | 最小契约不兼容、需要迁移 | Breaking contract or required migration |
| 2.0.0 → 2.1.0 | 兼容的新能力或跨模块流程 | Compatible capability or workflow |
| 2.0.0 → 2.0.1 | 局部修复、澄清或补充测试 | Local fix, clarification or test |

[MITNC-1.0](LICENSE)
