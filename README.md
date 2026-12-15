[![Version](https://img.shields.io/badge/version-v1.21-blue)](https://github.com/RyanYang25/brief-relay-framework)
[![License](https://img.shields.io/badge/license-MIT-green)](https://github.com/RyanYang25/brief-relay-framework/blob/main/LICENSE)
[![Language](https://img.shields.io/badge/language-Markdown-lightgrey)](https://github.com/RyanYang25/brief-relay-framework)
[![Platform](https://img.shields.io/badge/platform-agnostic-orange)](https://github.com/RyanYang25/brief-relay-framework)
[![Docs: 中文](https://img.shields.io/badge/docs-中文-blue)](https://github.com/RyanYang25/brief-relay-framework/blob/main/%E7%AE%80%E6%8A%A5%E6%8E%A5%E5%8A%9B.md)
[![Docs: English](https://img.shields.io/badge/docs-English-blue)](https://github.com/RyanYang25/brief-relay-framework/blob/main/Brief-Relay-Framework.md)

# 简报接力框架 · BRIEF Relay Framework (BRF)

> **English** — A platform-agnostic method for **cross-agent / cross-platform project context handoff**. Keep one living *BRIEF* as the single entry point, paired with a three-piece toolkit (contract header + relay pointer + resume protocol), so any AI agent on any platform can pick up exactly where the last one left off — zero-cost onboarding, zero context loss.
>
> **中文** — 用一份持续演进的「项目简报（BRIEF）」作为唯一入口，配合「契约头 + 接力棒 + 恢复协议」三件套，让任何 AI Agent 平台都能零成本接手、跨平台可迁移、项目上下文不丢失。

*Keywords: context management · agent handoff · cross-platform · LLM workflow · prompt methodology · knowledge management · AI agent collaboration · project brief*


---

## 是什么（Overview）

BRF 是一套**领域无关、平台无关**的项目上下文接力方法。它解决一个越来越普遍的问题：

> 当同一个项目在多个 AI Agent、多个平台、多轮会话之间流转时，上下文如何不丢失、不重复、不冲突？

它不绑定任何 IDE 或 Agent 平台，只用纯 Markdown + HTML 注释实现，因此可以被任意工具读取、被任意团队套用、被开源社区共同迭代。

**适用场景**：咨询、写作、研发、运营——一切需要多文件协作与状态跟踪的项目。

---

## 为什么（Why BRF）

- **可迁移性第一约束**：纯 Markdown + HTML 注释，不依赖任何平台的特有能力。把整个文件夹拷到 WorkBuddy / Trae / Qoderwork 等任意平台，新 Agent 读 BRIEF 顶部的契约头即可接手。
- **活的演进引擎**：BRIEF 既是接手入口，也是随项目生长的演进引擎——它不是静态的 `AGENTS.md`，而是会随项目一起更新的活系统。
- **中断安全**：靠「会话恢复协议 + 增量落盘」，最坏情况只丢失一个正在执行的步骤，不会整体失忆。

---

## 与同类方案的区别（Differentiation）

Agent 上下文接力 / 记忆是活跃方向，BRF 与三类常见路线刻意保持不同：

| 路线 | 常见形态 | BRF 的取舍 |
|------|---------|-----------|
| IDE / 平台记忆库 | Memory Bank 系、AGENTS.md 事件钩子自动改写 | 不绑定任何 IDE / 平台，纯 Markdown + 轻量脚本，拷走即用（规范 16.3） |
| 向量记忆 / 知识图谱 | embedding 检索、数据库、运行时服务 | 零运行时、零外部依赖，用目录结构 + 契约头 + 指针代替向量检索 |
| 规格驱动 / 多 Agent 框架 | 重型流程模板或代码编排框架 | 是轻量方法论而非框架：不规定开发流程，只解决"上下文如何在 Agent / 平台 / 会话间不丢、且可被信任" |

**BRF 的生态位**：领域无关、纯 Markdown、平台中立、零依赖——一套"文件怎么组织、交接怎么可信、状态怎么可验证、流程怎么按场景弹性"的约定，可单独使用，也可作为上述任何重型方案的底层上下文层。各版本演进见下方「核心功能」表与规范首部版本说明，历史版本由 git tag 锚定。

---

## 核心功能（Core Features）

| # | 功能 | 作用 |
|---|------|------|
| 1 | **@context 契约头** | 接力的"握把"——声明文件角色、上下游依赖、更新时机 |
| 2 | **接力棒（downstream 字段）** | 显式声明"改完这一步，下一步该动谁"，像接力棒一棒交一棒 |
| 3 | **会话恢复协议** | 跨会话 / 跨平台接手的保险，新 Agent 第一步就能对齐状态 |
| 4 | **增量落盘** | 每步即落盘，上下文随项目生长，不依赖"中断自动同步" |
| 5 | **开箱模板** | 中 / 英文 starter，复制即用，含 BRIEF / current / standards 三件套 |
| 6 | **交接可信化（v1.7）** | 验证声明 + UNKNOWN 账本 + 交接质量五问 + 文档健康门禁，让"做完"可验证、假设不被当事实下传 |
| 7 | **流程弹性（v1.8）** | 接手意图分类 + 任务规模分级 + 接手深度路由 + standards 宪法对齐——大任务不丢深度、小任务不被流程压重 |
| 8 | **多 Agent 并行协作（v1.9）** | 物理副本隔离 + 接力文档单写者 + 认领即声明 + 显式合并 + 标识唯一——多个 Agent 同时改同一项目时不互相覆盖、不污染共识视图 |
| 9 | **规则资产化机制（v1.10）** | 可执行五要素（输入 / 判定 / 输出 / 命名 / 兜底）+ 兜底出口强制 + 规则自迭代——把"怎么做"沉淀为可复用的明文规则文件，避免 Agent 临场猜、强行归类制造脏数据 |
| 10 | **决策路线图与决策留痕（v1.11）** | 决策路线图（待拍板序列规划：分组 · 依赖链 · 逐组状态）+ 决策反转记录（「已推翻（日期+原因）」+ 新决策指针）+ 决策分级（重大 / 常规 / 设计细节分层记录）+ 参考资料版本状态（draft / current / superseded / archived）——补齐"设计密集型"项目：先规划拍板序列、推翻有痕、分级记录、多版本可判 |
| 11 | **外部只读咨询 AI 协作（v1.11）** | 一次性只读咨询与并行写者分流——咨询包（背景 ≤10 行 + 问题 ≤5 个 + 约束红线）+ 回收对比（共识 / 分歧 / 独家）+ 观点隔离纪律，结论经人拍板后才进决策记录 |
| 12 | **环境显式化（v1.12）** | 多环境部署（多机 / 多副本 / 网络同步）下的路径与身份声明——契约头 `environment` 字段 + 环境拓扑表（逻辑名 / 判定方式 / 根路径占位符 / 可访问路径集合 / 写权限，"可访问"≠"可写"）+ 12.5 路径表示规则（逻辑路径优先、裸绝对路径硬性禁入）+ 接手第 0 步先判环境——根治"AI 搞错环境白干一场"，跨环境接手不再靠盘符猜 |
| 13 | **发布脱敏与来源血缘（v1.13）** | 发布闸门新增发布前脱敏核对（凭证 / 内网标识 / 个人隐私 / 裸绝对路径四类清单 + 可逆占位：本地留真值、发布版替换中性占位、映射不进发布版）+ 契约头可选 `origin` 血缘字段（续跑 / 分叉来源，供多 Agent 并行与跨副本接力追溯）——公开分发前不漏密钥隐私，改动来源可追溯 |
| 14 | **部署件留痕（v1.14）** | 工作区外运行侧（常驻服务 / 守护与启动项 / 生成产物）的接手治理——部署台账（跟线走，五列：现场路径 / 作用 / 工作区副本 / 恢复方法 / 是否含凭据 + 「未覆盖」节，所有项目强制）+ 可重建性（现场能跑 ≠ 换机可重建，进验证声明第五段）+ 临时产物三出口 + 凭据禁镜像（内同步维度）——接手者不再拿到"能读不能跑"的项目 |
| 15 | **会话级写回（v1.15）** | 不用人到每个对话框提醒 Agent 更新——更新触发过去按"事件"设计，普通对话不产事件，写回实际押在"人的记性 + 模型长上下文"上。三件不依赖记性的机制：会话流水 journal（`project-context/journal/`，append-only 五行，单次写回约 30 秒）+ 交付末尾写回声明（缺行即未交付，用户零成本验收）+ 门禁陈旧检测（current 时间戳对照项目 mtime / 当日无流水 / 写回断档，只报不写）——漏写回从"不可见"变成"可查" |
| 16 | **体系巡检与项目生命周期（v1.16）** | 从"单项目交接"扩到"多项目体系治理"——体系巡检（一个脚本扫全部项目根输出跨项目健康表，与单项目门禁互补为广度 vs 深度，只报不写）+ 项目准入分级与出生检查（完整 BRF / 轻量档 / 登记变体三档，新项目必填 `brf_version`，模板补字段堵"出生即缺"）+ 入口变体登记（允许 KB-BRIEF.md 等变体，@master 声明 `entry_file`/`journal_dir`，不强制改名）+ 项目关闭与功能迁移（旧根标归档+指针不删除）+ 写回断档判据升级（BRIEF mtime 晚于 journal→WARN，stage 日期反向失真→ERROR）+ 环境复核触发 + "存在但不可读"协议出口 |
| 17 | **可选检查层、发布对账与接力验收（v1.17）** | 把"检查、对账、验收"从自觉变成机制——可选只读检查层（规范不依赖工具、工具不进公开包；脱敏 / 中英一致性 / 发布记录 lint 三项机检只定义检查项，实现自选、只报不写，人工核对仍是基线）+ 发布后对账（远程 tag / main / BRIEF stage / current Resolved / 平台入口五源一致，回读核验是发布动作的组成部分，远程读失败标未验证，CDN 缓存滞后不判失败）+ 接力验收（接手决策图谱四场景 SOP + 空白会话验收五问，与交棒侧五问对应的接收侧门） |
| 18 | **日期判读与路径核验（v1.18）** | 25.4 补「复核顺序」三问（已经发生了什么 / 哪些只是计划 / 新流水改变了状态吗）——日期一致≠新鲜，维护不等于业务进展，期限已过不等于完成，证据不足记 UNKNOWN、不从流水或文件时间倒推进度；26.3 补「路径核验」——声明的 journal_dir 失效报异常、不静默回退其他目录，双 current 布局报歧义、不按修改时间选取；入口模板补「当前状态」写法提示（结果 + 阻塞 + 下一步指针） |
| 19 | **允许切换与漂移复核（v1.19）** | 多设备、多 Agent、多平台可共同维护，设备与厂商不构成独占资格——23.4.1 允许切换、防止无感漂移（静默换机 / 重挂载 / 回退目录先说明再复核；同步副本与同名替代副本按同步关系 / 登记 / 用户指定定来源，可访问、同名、内容相同都不单独证明授权或新鲜度；手机可仅作控制端）+ 接手四查（项目身份 / 新鲜度 / 写权限 / 任务状态）+ 写前复查基线、变化即弃旧方案并保留双方内容 + 冲突不按文件名 / 时间 / 最后写入者择胜 + 无法消除覆盖风险时不写；19.3 单写者改为可按时段交接的职责；不可读分支改为按拓扑定位授权副本并先复核 |
| 20 | **交互式协作与意图演化（v1.20）** | 目标常在试做与反馈中成形，接手不必等需求写全——28.1 先给可判断的成果、再说它还不能说明什么，只在不同答案真会改变下一步时问一个具体问题，五类表达线索（灵感 / 尝试 / 倾向 / 决策 / 反思）允许跳过、并存、修正，不要求用户标注阶段、不按关键词硬判；28.2 事实与理解分开（维护者推测可被推翻，但不代替授权），岔路留返回点、冲突先暂停、明确替代直接调整，演化依据按 14.6 留痕，未采纳探索只进流水、不自动立项；28.3 用 25.2 五行承载检查点，不新增表单、不复制整段聊天、不保存私密推理，也不替代 23.4.1 环境复核；28.4 只给五行做空白接手验收 |
| 21 | **目标校验与结果验证（v1.21）** | 做完不等于有用：29.1 动工前先设想计划已全部完成、用户是否仍会遇到原问题（要解决什么 / 怎么做 / 怎样算完成；目标仍在形成时按第 28 章说明本轮减少哪项不确定性），简单任务直接处理、不逐题询问；29.2 按阶段选证据——探索 / 试做 / 实施与交付三行对照，各自能支撑什么判断、仍不能据此声称什么（样例差异≠用户已选定，注明条件下复现≠全环境适用，导出成功≠目标阅读器可读，主路径通过≠未测的部署与同步也成功）；29.3 三省以 17.1 四段声明收口（已验证 / 部分验证 / 未验证 / 受阻，已测失败直说失败；同一假设两次修复无效即停止原样重试、换证据或路径，修复后按原条件重测失败样本并回归一个正常样本；可能重复扣费 / 外发 / 覆盖时首次异常先核实是否已生效）；29.4 重复疏漏进 25.2 现有流水、提炼检查项经认可后更新清单，给 BRF 自身加规则前先问损失 / 覆盖 / 维护成本；章末刻意不纳入表单化与固定打印模板、以退出码或 dry-run 代替结果验证、未测环境默认成功、无新证据的重复重试 |

---

## 快速开始（Quick Start）

```bash
# 方式一：直接复制开箱模板到你的项目根目录
# 从本仓库 template/ 目录取 BRIEF.md / current.md / standards.md 三个 starter 文件
# 放到你的项目根目录与 project-context/ 下即可

# 方式二：克隆后提取模板
git clone https://github.com/RyanYang25/brief-relay-framework.git
# 进入 template/ 目录，复制所需 starter 到你的项目
```

然后按 `BRIEF.md` 顶部的「更新 SOP」填写你的项目背景，开始使用。

---

## 使用示例（Usage）

`BRIEF.md` 顶部的 `@context-root` 契约头是接力的起点：

```html
<!-- @context-root
role: 项目唯一入口 + 演进引擎
produced_by: 更新 SOP（自动/手动触发）
consumed_by: 所有 Agent 与人类接手者，每次会话开头必读
update_trigger: 任何状态/决策/文件结构变更后
upstream: context/current.md（活跃状态）、context/standards.md（约束）
downstream: context/current.md → context/standards.md → references/
-->
```

每个上下文文件（`current.md` / `standards.md`）也都带有 `@context` 契约头，新 Agent 一"摸"就知道自己该看什么、改什么、改完下一步动谁。

---

## 目录结构（Structure）

本仓库为**方法论开源包**，目录如下：

```
brief-relay-framework/
├── README.md                              ← 本文件
├── README.en.md                           ← 英文 README
├── LICENSE                                ← MIT License
├── CONTRIBUTING.md                        ← 贡献指南
├── template/                              ← 开箱模板（中 / 英文 starter）
│   ├── BRIEF.md / deploy-manifest.md / 使用说明.md / 最小样板-脱敏示例.md
│   ├── context/current.md
│   ├── context/standards.md
│   └── en/                                ← 英文 starter（与中文同步）
└── 方法规范（权威交付物，根目录·去版本后缀）
    ├── 简报接力.md                          ← 方法规范（中文，当前版）
    └── Brief-Relay-Framework.md            ← Method Spec (English, current)
> 历史版本（v1.0–v1.20）已通过 git tag 锚定，不在根目录堆副本；`git checkout v1.20` 可取回。v1.14 未单独发版，其内容随 v1.15 一并上线。
```

---

## 文档（Documentation）

- **方法规范（中文 · 当前 v1.21）**：[简报接力.md](简报接力.md)
- **Method Spec (English · current v1.21)**：[Brief-Relay-Framework.md](Brief-Relay-Framework.md)
- **历史版本（v1.0 – v1.20）**：通过 git tag 锚定，[`git checkout v1.20`](https://github.com/RyanYang25/brief-relay-framework/tags) 可取回，根目录不堆副本（v1.14 未单独发版，内容随 v1.15 一并上线）
- **开箱模板**：[template/](template/)
- **贡献指南**：[CONTRIBUTING.md](CONTRIBUTING.md)

---

## 许可证（License）

[MIT License](LICENSE) —— 自由使用、修改、分发，只需保留版权声明。

## 贡献（Contributing）

欢迎提交 Issue 与 Pull Request，共同完善这套跨平台上下文接力标准。详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

<p align="center">
<sub>BRIEF Relay Framework · 让项目上下文在任何 Agent 之间稳稳接力 🤝</sub>
</p>
