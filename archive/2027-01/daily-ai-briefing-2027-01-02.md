# 每日 AI 要闻

日期：2027-01-02
新闻窗口：1月1日 08:40 — 1月2日 08:40（北京时间）

## 先说结论

- 中国《人工智能法（草案）》公开征求意见，拟对智能体明确授权提示义务，并对关键人工智能设置更高的安全要求。

- 纽约州前沿 AI 安全法于当地时间元旦生效。受规管的大型开发者认定发生法定关键安全事件后，须在 72 小时内报告。

- River 开放超大基座模型权重，Vercel 元旦上线托管接口。Arcee 同日开放两款基座模型，披露了用重复计算换取模型深度的做法。

## 今日最值得关注的 4 件事

本期经核查选入 4 条主新闻。

### 1. 中国人工智能法草案公开征求意见，拟对关键 AI 分级治理

- 来源：NPC Observer 托管、财新、NPC Observer
- 链接：[NPC Observer 托管 · 中华人民共和国人工智能法（草案）全文](https://npcobserver.com/wp-content/uploads/2026/12/Artificial-Intelligence-Law-Draft.pdf#page=1)、[财新 · 人工智能法草案亮相 确保AI始终处于人类控制之下](https://china.caixin.com/2027-01-01/102521315.html)、[NPC Observer · China Solicits Public Comment on Draft Artificial Intelligence Law](https://npcobserver.com/2026/12/31/china-ai-law-draft-npc/)
- 核查状态：已核实
- 影响对象：中国 AI 产品团队、开发者与公众
- 重要性评分：9
- 可信度：高

- 发生了什么：全国人大常委会初次审议后，《人工智能法（草案）》于 2026 年 12 月 31 日在中国人大网公开，征求意见至 2027 年 1 月 29 日。草案共 6 章 81 条，拟要求智能体提供者清晰提示授权范围和风险，并把关键人工智能分为通用性和行业性两类。被认定为关键人工智能的服务，拟承担更严格的义务，包括建立人类监督和干预机制，以及在上线前或重大变更时开展安全测试和影响评估。

- 为什么重要：草案把「人能否看清授权、能否介入」写进了智能体治理。对能代用户执行操作的产品，权限界面和人工接管将直接关系到提供者如何履行拟议义务。

### 2. 纽约州前沿 AI 安全法生效，受规管的大型开发者须在确认关键安全事件后 72 小时内报告

- 来源：纽约州总检察长办公室、纽约州州长办公室、路透社，经 Investing.com 刊载
- 链接：[纽约州总检察长办公室 · Attorney General James Announces Creation of AI Safety, Standards, Enforcement, and Transparency Unit](https://ag.ny.gov/press-release/2026/attorney-general-james-announces-creation-ai-safety-standards-enforcement-and)、[纽约州州长办公室 · Governor Hochul Signs Nation-Leading Legislation to Require AI Frameworks for AI Frontier Models](https://www.governor.ny.gov/news/governor-hochul-signs-nation-leading-legislation-require-ai-frameworks-ai-frontier-models)、[路透社，经 Investing.com 刊载 · New York’s AI safety law takes effect, requiring developers to report critical incidents within 72 hours](https://www.investing.com/news/stock-market-news/new-yorks-ai-safety-law-takes-effect-requiring-developers-to-report-critical-incidents-within-72-hours-5109675)
- 核查状态：已核实
- 影响对象：前沿模型厂商、企业 AI 采购与安全团队
- 重要性评分：8
- 可信度：高

- 发生了什么：纽约州《负责任人工智能安全与教育法》（RAISE Act）于当地时间 1 月 1 日生效。在纽约州运营、属于法案规管范围的大型前沿模型开发者，须公开安全措施，在发布新模型或有实质差异的版本时公布透明度报告，并在认定发生法定关键安全事件后 72 小时内向州监管方报告。

- 为什么重要：模型上线和事故处置都有了可执行的监管义务。对企业客户而言，公开的安全措施和版本透明度报告也为比较供应商提供了依据。

### 3. River 开放 2.66 万亿参数基座权重，Vercel 上线托管接口

- 来源：River AI、Vercel、IT之家
- 链接：[River AI · Introducing River-1-Base: Beyond Frontier Efficiency](https://river.ai/river-1-base)、[Vercel · River-1-Base now available on AI Gateway](https://vercel.com/changelog/river-1-base-now-available-on-ai-gateway)、[IT之家 · 4 人 60 天训出 2.66T 开源 AI 基座：River-1-Base 登场](https://www.ithome.com/1/050/790.htm)
- 核查状态：已核实
- 影响对象：模型研究者、后训练与推理团队
- 重要性评分：8
- 可信度：高

- 发生了什么：River AI 在标注 2026 年 12 月 31 日的公告中开放了 River-1-Base 权重，Vercel 于 1 月 1 日宣布将它接入 AI Gateway。这个预训练基座采用混合专家架构，总参数量 2.66 万亿，每个 token 激活 528 亿参数，原生支持 100 万 token 上下文。River 按示例市场租价估算训练算力约值 750 万美元，这一数字来自公司测算。

- 为什么重要：完整权重面向有算力做后训练的团队，托管接口则让更多开发者可以直接试用。模型每次只激活部分参数，但自部署仍要考虑完整权重的存储以及多卡部署所需资源。

### 4. Arcee 开放两款 Neo 基座，Flash 重复使用中间层加深模型

- 来源：Arcee AI、Arcee AI，Hugging Face
- 链接：[Arcee AI · Neo-Flash & Neo-Lite: Looped, Ultra-Sparse MoEs](https://www.arcee.ai/blog/introducing-neo-flash-base-and-neo-lite-base)、[Arcee AI，Hugging Face · Neo-Flash-Base 模型卡](https://huggingface.co/arcee-ai/Neo-Flash-Base)、[Arcee AI，Hugging Face · Neo-Lite-Base 模型卡](https://huggingface.co/arcee-ai/Neo-Lite-Base)
- 核查状态：已核实
- 影响对象：模型工程师、研究者与推理框架开发者
- 重要性评分：7
- 可信度：高

- 发生了什么：Arcee AI 于 1 月 1 日开放 Neo-Flash-Base 和 Neo-Lite-Base 的预训练权重，总参数量分别为 4260 亿和 2060 亿。Flash 把中间 24 层重复执行三遍，将有效计算深度从 48 层增至 96 层。两款模型均使用 OpenMDW 1.1 许可，Arcee 表示后训练版本将在之后发布。

- 为什么重要：重复使用同一组权重可以增加计算深度，同时控制参数规模。公开权重让第三方可以检验这条路线在推理表现、延迟和吞吐之间的取舍。

## 对普通人的影响

- 中国草案仍在征求意见。对普通用户，最直接的拟议变化是智能体应清楚告知自己获得了哪些授权，以及代办任务可能带来什么风险。

## 对学习者 / 开发者的影响

- River 和 Arcee 发布的都是预训练基座，更适合继续训练或研究架构。做交互产品时，还需要评估指令遵循、工具调用和多轮对话表现。

- 授权提示和人工干预与智能体能执行的动作直接相关，尤其是涉及交易、资料提交或外部系统写入的功能。

## 对创业者的影响

- 采用开放权重会把部分成本转向后训练、托管和运行维护。River 的托管接口让团队可以先验证业务价值，再决定是否承担部署成本。

- 涉及受规管前沿模型的采购，可以把版本透明度报告和安全事故通报安排纳入供应商评估。

## 我的判断

开年的几条消息把 AI 上线前后的两笔账摆到了桌面上。River 和 Arcee 正用更稀疏的激活或重复使用模型层来改变训练和推理的成本结构。中国草案和纽约新法则把人的控制权、模型发布和事故报告写进具体条款。随着可选模型变多，产品团队的差距会更多体现在能否以可持续的成本部署模型，并在系统出问题时及时发现、介入和处置。

## 来源链接

1. [NPC Observer 托管 · 中华人民共和国人工智能法（草案）全文](https://npcobserver.com/wp-content/uploads/2026/12/Artificial-Intelligence-Law-Draft.pdf#page=1)
2. [财新 · 人工智能法草案亮相 确保AI始终处于人类控制之下](https://china.caixin.com/2027-01-01/102521315.html)
3. [NPC Observer · China Solicits Public Comment on Draft Artificial Intelligence Law](https://npcobserver.com/2026/12/31/china-ai-law-draft-npc/)
4. [纽约州总检察长办公室 · Attorney General James Announces Creation of AI Safety, Standards, Enforcement, and Transparency Unit](https://ag.ny.gov/press-release/2026/attorney-general-james-announces-creation-ai-safety-standards-enforcement-and)
5. [纽约州州长办公室 · Governor Hochul Signs Nation-Leading Legislation to Require AI Frameworks for AI Frontier Models](https://www.governor.ny.gov/news/governor-hochul-signs-nation-leading-legislation-require-ai-frameworks-ai-frontier-models)
6. [路透社，经 Investing.com 刊载 · New York’s AI safety law takes effect, requiring developers to report critical incidents within 72 hours](https://www.investing.com/news/stock-market-news/new-yorks-ai-safety-law-takes-effect-requiring-developers-to-report-critical-incidents-within-72-hours-5109675)
7. [River AI · Introducing River-1-Base: Beyond Frontier Efficiency](https://river.ai/river-1-base)
8. [Vercel · River-1-Base now available on AI Gateway](https://vercel.com/changelog/river-1-base-now-available-on-ai-gateway)
9. [IT之家 · 4 人 60 天训出 2.66T 开源 AI 基座：River-1-Base 登场](https://www.ithome.com/1/050/790.htm)
10. [Arcee AI · Neo-Flash & Neo-Lite: Looped, Ultra-Sparse MoEs](https://www.arcee.ai/blog/introducing-neo-flash-base-and-neo-lite-base)
11. [Arcee AI，Hugging Face · Neo-Flash-Base 模型卡](https://huggingface.co/arcee-ai/Neo-Flash-Base)
12. [Arcee AI，Hugging Face · Neo-Lite-Base 模型卡](https://huggingface.co/arcee-ai/Neo-Lite-Base)

## 核查说明

按北京时间 2027 年 1 月 1 日 08:40 至 1 月 2 日 08:40 筛选，并与近五天选题比对。中国草案原于 2026 年 12 月 31 日公开，因属 48 小时内的重大立法进展且有窗口内的财新报道而补录。中国人大网相关页面未能直接打开，条款以已打开的草案全文副本核对。River 原公告标注 12 月 31 日，窗口内新增 Vercel 托管。模型公告所列训练成本与性能数据采用发布方口径。
