# 每日 AI 要闻

日期：2026-12-06
新闻窗口：12月5日 08:40 — 12月6日 08:40（北京时间）
版本：人工审定发布版

## 先说结论

- OpenAI 与 Anthropic 计划提前后量子密码迁移，目标是 2027 年上半年完成各自系统的迁移。

- MiniMax 金融智能体评测计入硬性红线后，短指令均分从 49.8 降至 27.6。榜单反映模型与执行框架的组合表现。

- OpenClaw 稳定版把 Codex MCP 一次性授权限制为一次调用，预发布版加入单会话邀请。

## 今日最值得关注的 3 件事

### 1. OpenAI 与 Anthropic 计划将各自系统的后量子密码迁移提前至 2027 年上半年

- 来源：Anthropic、OpenAI
- 链接：[Anthropic 联合声明](https://www.anthropic.com/news/joint-statement-cryptography)、[OpenAI 联合声明](https://openai.com/index/joint-statement-recent-advances-cryptography/)
- 核查状态：部分核实
- 影响对象：企业 / 开发者 / 研究者
- 重要性评分：9
- 可信度：中

- 发生了什么：OpenAI 与 Anthropic 在12月5日的联合声明中称，两家公司近几个月测试未发布模型时分别发现部分现有互联网密码技术的数学弱点，随后向美国政府报告。

两家公司计划提前后量子密码迁移，把各自系统的迁移目标从数年后改为 2027 年上半年，关键系统计划更早完成。

联合声明称，这些发现不影响 NIST 的后量子密码标准，目前没有对公众构成直接、紧迫的威胁。两家公司已限制对发现的访问，并暂缓公开方法和具体发现时间线。技术发现本身尚缺少可供外部独立验证的细节。

- 为什么重要：两家公司给出了自身关键系统优先迁移的计划。依赖这些平台的企业有了一个兼容性规划节点，具体影响仍取决于各服务的实施安排。

### 2. MiniMax 发布金融智能体评测，计入硬性红线后短指令均分下降

- 来源：MiniMax
- 链接：[MiniMax · MiniMax Research: Finance Last Exam — Can Frontier AI Survive an MD’s Final Sign-Off?](https://www.minimax.io/blog/finance-last-exam)、[MiniMax · v1.0 榜单与方法](https://github.com/MiniMax-AI/Finance-Last-Exam)
- 核查状态：部分核实
- 影响对象：开发者 / 创业者 / 企业 / 研究者
- 重要性评分：8
- 可信度：中

- 发生了什么：MiniMax 公开了 Finance Last Exam v1.0 的评测方法、28项任务的脱敏概要和完整榜单，原始可执行任务包保留在受控的私有评测集中。

据 MiniMax 披露，约40位资深从业者参与设计，28项长周期工作流覆盖5个金融领域，每项任务提供主管式简短指令和详细操作指引两套提示，评测设1,335项二元检查和89条硬性红线，任一适用红线失守会将对应评委的本次评分归零。

MiniMax 公布的八模型榜单显示，计入硬性红线后，Claude Opus 5.5 的短指令得分38.3分居首，详细指引得分62.1分，GPT-6.2 Astra 以 36.7 分列短指令第二。MiniMax 自家唯一参评模型是 M4 的内部预览检查点，短指令 18.4 分、详细指引 39.3 分、综合 28.9 分，三项均列八个参评模型中的第六，在报告并列比较的三款中国／开放权重模型中得分最高。八模型短指令均分由执行红线前的 49.8 分降至 27.6 分。

MiniMax 对各模型统一设置100万 token 上下文和最长12小时的容器时限，每种提示运行三次，并关闭联网、向用户澄清和启动子智能体的能力。执行框架（Agent Harness）仍有差异。GPT-6.2 使用原生 Codex CLI，其余模型通常使用 Claude Code。Gemini-4 在资管与风险任务中改用 Codex CLI，容器工具链相同。

MiniMax 在保险任务中以 Claude Opus 5.5 的29次有效运行计分，该模型共完成36次运行，未计分的工作簿无法在离线沙箱中重新计算。

- 为什么重要：同一批金融任务分别使用简短指令和详细指引，可以对照模型在不同指导程度下的表现。短指令均分从执行红线前的 49.8 分降至 27.6 分，显示验收规则会显著改变得分。实际选型应复测拟部署的模型、执行框架和工具配置。榜单衡量的是整套系统在给定环境中的交付表现，无法单独归因于底座模型。

### 3. OpenClaw 稳定版收紧 Codex MCP 单次授权，预发布版加入单会话邀请

- 来源：OpenClaw
- 链接：[OpenClaw · 代码仓库 · OpenClaw 2026.12.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.3)、[OpenClaw · 代码仓库 · OpenClaw 2026.12.6-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.1)
- 核查状态：已核实
- 影响对象：开发者 / 企业 / 普通用户
- 重要性评分：7
- 可信度：高

- 发生了什么：按 GitHub 固定版本发行记录，北京时间 12 月 5 日 10:39 发布 2026.12.3 稳定版，11:15 发布 2026.12.6-beta.1 预发布版。稳定版将 Codex MCP 的一次授权限制为一次调用，相同调用并行发起时也适用这一规则。

OpenClaw 2026.12.3 的稳定版说明称，当允许名单没有可用条目时，WhatsApp 和 Matrix 会拒绝受相应准入规则约束的消息。

OpenClaw 2026.12.6-beta.1 是预发布版本，支持在受邀人原有角色权限范围内，为单一会话授予阅读、建议或发送权限。

- 为什么重要：Codex MCP 的一次性授权只覆盖一次调用，并行发起相同调用时也按次计算。单会话邀请如果进入稳定版，团队可在受邀人原有角色权限内，按协作需要分别开放阅读、建议或发送权限。

## 持续关注

- **OpenAI 四维球面反例主张取得外部 Lean 构建回执**

OpenAI 将六篇关于奇异四维球面的稿件及配套 Lean 材料合并到公开仓库，作者主张存在与标准四维球面同胚而不同微分同胚的光滑四维流形。

OpenAI 的合并说明将 Lean Comparator 的目标限定为四维光滑庞加莱猜想的否定，目标范围之外包括精确 Yamabe 不变量、无限多个反例及其他稿件主张。

独立站点 Is It Solved 于北京时间 12 月 5 日 11:20:32 完成对 OpenAI 提交 231fff3 的源码构建，11:30 公开确认结果。Lean 4.34.1 接受了指定命题 `OAI.Geometry.SmoothPoincare.smooth_dimension_four_false`，即该形式化定义下四维光滑庞加莱猜想的否定。

核查状态：部分核实；可信度：中

这份回执记录了单一命题的机器验证。形式化定义与经典猜想的对应关系仍需专家审读，超出回执范围的论文主张仍待独立验证。

## 对普通人的影响

- 联合声明称，已披露的研究发现目前没有对公众构成直接、紧迫的威胁，也不影响 NIST 后量子密码标准。普通用户可关注所用服务的具体更新通知。

- 使用 OpenClaw 助手时，如果为 Codex MCP 选择一次性授权，这次同意只覆盖一次调用。即使助手并行发起相同调用，每次也要遵守这项限制。

## 对学习者 / 开发者的影响

- 评估金融智能体时，可用同一项业务任务分别测试短指令和详细操作指引，把模型版本、执行框架和工具权限一并记录下来，并明确哪些合规或交付规则一旦失守就必须退回结果。

- 维护 OpenClaw 部署时，可在升级测试中覆盖并行发起相同 Codex MCP 调用和允许名单无可用条目两个场景，确认授权次数及 WhatsApp、Matrix 的消息准入符合预期。

- 学习形式化验证时，可在回执指定的提交中找到 Lean 接受的那一个命题，对照其定义与经典猜想的表述。阅读稿件时，可标出超出此次验证目标的主张，包括精确 Yamabe 不变量、无限多个反例及其他稿件主张。

## 对创业者的影响

- 金融智能体若主要靠详细流程指引提高得分，交付成本就应计入编写和维护这些指引的人工投入，并用自己的代表性任务和实际部署环境验证成本和效果。

- 如果产品依赖 OpenAI 或 Anthropic 的服务，可先把供应商迁移目标纳入依赖清单，再按具体服务安排验证兼容性。

- 如果客户希望外部协作者只参与特定会话，可先用 OpenClaw 预发布版验证角色和会话权限能否覆盖试点需求，再据此评估交付承诺。

## 我的判断

最值得关注的是模型能力能否转化为企业付得起、也能验收的交付结果。MiniMax 公布的分差表明，流程指引和硬性红线都会改变任务得分。选型时，企业应在实际执行框架中复测，同时把编写流程和审核结果的人工投入算进总成本。OpenClaw 则给出了可直接验收的权限规则，一次性授权覆盖一次调用。OpenAI 与 Anthropic 计划提前后量子密码迁移，给依赖其服务的团队提供了兼容性规划节点，实际切换仍要看服务级时间表。四维球面的外部构建同样说明，验证结论应落到可复查的具体命题上。

## 来源链接

1. [Anthropic · 密码学联合声明](https://www.anthropic.com/news/joint-statement-cryptography)
2. [OpenAI · 密码学联合声明](https://openai.com/index/joint-statement-recent-advances-cryptography/)
3. [Axios · 联合声明同期报道](https://www.axios.com/2026/12/05/openai-anthropic-odni-ai-encryption-fears)
4. [路透社 / The Guardian · 迁移计划同期报道](https://www.theguardian.com/us-news/2026/dec/05/anthropic-openai-encryption-safeguards)
5. [MiniMax · Finance Last Exam 研究公告](https://www.minimax.io/blog/finance-last-exam)
6. [MiniMax · Finance Last Exam v1.0 榜单与方法](https://github.com/MiniMax-AI/Finance-Last-Exam)
7. [OpenClaw · 2026.12.3 稳定版](https://github.com/openclaw/openclaw/releases/tag/v2026.12.3)
8. [OpenClaw · 2026.12.6-beta.1 预发布版](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.1)
9. [OpenAI · 四维球面 PR #7](https://github.com/openai/math/pull/7)
10. [Is It Solved · Lean 构建回执 d02985e9d68f](https://isitsolved.com/lean/receipts/d02985e9d68f)
11. [Is It Solved · 带时间戳的 JSON 原始回执](https://isitsolved.com/stamps/3fed6b616896826f6c7f41697e144c4ff936630a97dc83d866af78c46a113d8b.json)
12. [Is It Solved · 回执公开时间记录](https://isitsolved.com/changelog)

## 核查说明

本期按北京时间 2026 年 12 月 5 日 08:40 至 12 月 6 日 08:40 审定。企业声明与厂商评测按原始公开材料归因，信息的公开时间与技术结论的独立验证分别核对。仅给出日期的来源结合发布记录或同期报道判定公开时间，不推定精确首发时刻。
