# 每日 AI 要闻

日期：2026-12-14
新闻窗口：12月13日 08:40 — 12月14日 08:40（北京时间）

## 先说结论

- 澳方与三家AI企业谈安全合作，Promptfoo更新智能体评测。

- 澳方强调人类控制，Promptfoo把长任务的最终回答纳入评测。

- 使用Promptfoo的团队可在升级前核对OpenAI接口配置。

## 今日最值得关注的 3 件事

本期经核查选入3条主新闻。

### 1. 澳大利亚总理会晤三家AI企业负责人，提出加强安全合作

- 来源：ThePrint、ABC News
- 链接：[ThePrint · Australian prime minister urges human control of AI amid wave of cyberattacks](https://theprint.in/world/australian-prime-minister-urges-human-control-of-ai-amid-wave-of-cyberattacks/3125717/?amp=)、[ABC News · Federal politics live: Albanese says advanced AI models ‘explicitly’ discussed with company bosses](https://www.abc.net.au/news/2026-12-14/federal-politics-live-blog-albanese-openai-meeting/107495226)
- 核查状态：已核实
- 影响对象：普通用户 / 开发者 / 创业者 / 企业
- 重要性评分：8
- 可信度：高

- 发生了什么：澳大利亚总理 Anthony Albanese 在迈阿密 G20 峰会正式开幕前，分别会见了 Anthropic 的 Dario Amodei、OpenAI 的 Sam Altman 和 Google 的 Sundar Pichai。

Albanese 在会后说，他强调 AI 应由人类保持控制，并提出让相关企业与澳大利亚信号局及网络安全办公室加强合作。

据 ABC 直播记录，Albanese 在记者会上称澳大利亚政府将在 2027 年寻求把本国的 AI 标准纳入立法。

- 为什么重要：澳方同时提出安全合作和AI标准立法。若立法推进，平台在澳大利亚的竞争也可能取决于能否按当地规则说明谁有权干预AI系统、出了问题由谁处理。

### 2. Promptfoo新增Claude托管智能体工作流评测，调整OpenAI文本生成简写的默认接口

- 来源：Promptfoo
- 链接：[Promptfoo · 代码仓库 · Promptfoo 0.128.0 release notes](https://github.com/promptfoo/promptfoo/releases/tag/0.128.0)、[Promptfoo · 代码仓库 · feat(providers): add Claude Managed Agents workflows](https://github.com/promptfoo/promptfoo/pull/11550)、[Promptfoo · 代码仓库 · feat(providers): default OpenAI text generation to the Responses API](https://github.com/promptfoo/promptfoo/pull/12829)
- 核查状态：已核实
- 影响对象：AI 学习者 / 开发者 / 企业 / 研究者
- 重要性评分：7
- 可信度：高

- 发生了什么：Promptfoo 0.128.0 新增 Claude Managed Agents 工作流评测，维护者说明该提供方逐次新建会话，等待观察到的工作流结束且会话以 end_turn 回到空闲状态，再把最终回复交给评测。

Promptfoo 0.128.0 将 OpenAI 文本生成简写默认路由到 Responses API，维护者说明仍可显式指定 Chat 或 Responses，迁移后的简写遇到 Chat 专属配置、带名称的消息或低于 16 token 的输出上限时会选用 Chat。

Promptfoo 0.128.0 的命令行工具新增对 ModelAudit 0.3.0 和 SARIF 基线的支持。

维护者将 OpenCode 和 Docker 相关 npm 依赖改为显式启用，并把这项升级列为破坏性变更。

- 为什么重要：团队可以把长任务的最终交付纳入自动回归测试。若升级前后都使用OpenAI文本生成简写，实际调用的接口可能不同，比较分数时应先核对端点。

### 3. 两家美国工会代表呼吁有意竞逐2028年民主党总统提名者保留数据中心建设岗位

- 来源：Axios
- 链接：[Axios · Unions warn Dems weighing 2028 campaigns: Don't ban data centers](https://www.axios.com/2026/12/13/unions-democrats-data-centers)
- 核查状态：部分核实
- 影响对象：普通用户 / 创业者 / 企业 / 投资者
- 重要性评分：6
- 可信度：中

- 发生了什么：Axios 直接采访的美国钣金工人工会与 Iron Workers International 代表要求有意竞逐 2028 年总统提名的民主党人保留数据中心建设岗位，钣金工人工会代表同时主张为开发设立约束。

Axios 在同一篇采访中指出，美国工会对 AI 企业的态度分化，部分其他工会领袖担心会员岗位被替代，并批评数字替身和员工监控等用途。

- 为什么重要：若数据中心开发成为竞选议题，建设岗位可成为项目争取支持的理由，开发约束也可能随之进入谈判。受访报道提到的替岗和监控担忧，则关系到企业部署AI时的劳资沟通。

## 持续关注

- **微软釜山第三座数据中心据报仍待通过电网评估**

Edaily 于 6 月 1 日报道微软拟在釜山建设第三个数据中心，125 MW 是该站的计划规模。

韩国经济新闻援引未具名业界和政府消息称，微软釜山第三站尚未越过电网影响评估关口，并据报在考虑暂缓釜山扩建及将投资转往日本等选项。

核查状态：部分核实；可信度：低

若电网评估继续制约项目，接电进度会影响计划中的算力何时可用。暂缓扩建和将投资转往日本的选项来自匿名消息，项目进度仍待微软或主管部门确认。

## 对普通人的影响

- 如果澳大利亚把人类控制的要求落实到服务规则，用户可以留意自动判断出错后能否找到人工处理渠道。澳方目前提出加强合作，并表示将寻求立法。

- 关心本地就业，可以留意数据中心项目承诺提供哪些建设岗位。关心工作场所里的AI，可以看雇主如何使用数字替身或员工监控工具。工会对这些问题的立场存在分歧，本期依据Axios的采访。

## 对学习者 / 开发者的影响

- 评测Claude托管智能体时，用包含多步工作的用例检查最终交付。可把必需内容是否齐全、是否满足任务约束分别设为通过条件，再用同一批用例比较改动前后的通过率。

- 若要延续历史评测基线，先显式指定原来使用的OpenAI接口，再单独测试迁移。核对带名称的消息、Chat专属配置和低于16 token的输出上限，这些条件会影响简写的路由。

- 升级前盘点持续集成里依赖OpenCode或Docker的评测任务。对确有依赖的任务显式启用相关依赖，再在干净环境中验证安装和调用。

## 对创业者的影响

- 如果产品替客户执行多步工作，付费试点前可先约定哪些交付结果能自动判定、哪些仍需客户复核，以便估算单次交付的人工成本。

- 如果澳大利亚后续规则明确人工干预要求，能说明何时转人工、由谁处理的产品，会更便于采购方评估上线后的运营责任。

- 若增长计划依赖新数据中心，可把接电和交付日期作为容量承诺的前提。若建设岗位与开发约束进入地方谈判，排期也应考虑这些条件。釜山项目去留仍待确认。

## 我的判断

我更看好能把智能体交付质量写进客户验收条件的团队。Promptfoo在工作流结束后评分，为供应商复测同类任务提供了工具。澳方提出让人类保持控制，具体义务仍取决于立法。如果采购方也要求明确谁能干预、谁负责善后，交付质量和人工处理流程就会一起影响选型。扩张也得看实际可用的算力。建设岗位的政治诉求和釜山电网评估的报道提示了两类项目变量。若新增容量尚无确定交付时间，服务规模和成本应先按已能获得的算力估算。

## 来源链接

1. [ThePrint · Australian prime minister urges human control of AI amid wave of cyberattacks](https://theprint.in/world/australian-prime-minister-urges-human-control-of-ai-amid-wave-of-cyberattacks/3125717/?amp=)
2. [ABC News · Federal politics live: Albanese says advanced AI models ‘explicitly’ discussed with company bosses](https://www.abc.net.au/news/2026-12-14/federal-politics-live-blog-albanese-openai-meeting/107495226)
3. [Promptfoo · 代码仓库 · Promptfoo 0.128.0 release notes](https://github.com/promptfoo/promptfoo/releases/tag/0.128.0)
4. [Promptfoo · 代码仓库 · feat(providers): add Claude Managed Agents workflows](https://github.com/promptfoo/promptfoo/pull/11550)
5. [Promptfoo · 代码仓库 · feat(providers): default OpenAI text generation to the Responses API](https://github.com/promptfoo/promptfoo/pull/12829)
6. [Axios · Unions warn Dems weighing 2028 campaigns: Don't ban data centers](https://www.axios.com/2026/12/13/unions-democrats-data-centers)
7. [Edaily · MS, 부산에 125MW급 데이터센터 추진...올해 10월 착공 예정](https://www.edaily.co.kr/News/Read?mediaCodeNo=257&newsId=04785526645477456)
8. [韩国经济新闻 · 수조원 투자 놓칠 판…MS, 한국 대신 일본행 검토](https://www.hankyung.com/article/202612136369i)
9. [同期公开上界：communaute-ia.fr](https://communaute-ia.fr/breves/promptfoo-0-128-0-opencode-et-docker-npm-passent-en-opt-in-a2669f/)

## 核查说明

独立核查阶段依据已留存原文、风险复核和补充搜索审定事实；转载同一上游不视为独立交叉证实。固定窗口：2026-12-13T08:40:00+08:00 至 2026-12-14T08:40:00+08:00。定稿与语义审查禁用网页检索，模型推理通过在线服务完成。仅日期或未知时间的来源按结构化证据保留不确定性，同期公开上界链接已列于来源表。
