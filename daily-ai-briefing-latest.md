# 每日 AI 要闻

日期：2026-12-19
新闻窗口：2026年12月18日08:40至12月19日08:40（北京时间）

## 先说结论

- 美国扩大实体清单，Google 推出 Helium，GPT‑Live‑1.2 接管 ChatGPT 手机实时视频。

- 本期两项编程评估都比较了完成同类任务所需的输出量。

- 想边操作边求助，可先确认手机端支持的共享方式。

## 今日最值得关注的 4 件事

本期经核查选入4条主新闻。

### 1. 美国扩大实体清单，部分条目涉及先进计算与远程算力

- 来源：美国商务部工业与安全局
- 链接：[美国商务部工业与安全局 · Additions and Revisions to the Entity List](https://public-inspection.federalregister.gov/2026-26009.pdf?source=email#page=1)
- 核查状态：已核实
- 影响对象：企业 / 创业者 / 投资者
- 重要性评分：9
- 可信度：高

- 发生了什么：美国商务部工业与安全局在实体清单最终规则中新增 47 个实体并修订 3 个既有条目。

规则对列明的印度尼西亚、马来西亚和新加坡相关实体要求就所有受美国《出口管理条例》管辖的物项申请许可证，审查采取推定拒绝，列入理由涉及先进计算物项转移和向受关注的远程最终用户提供算力。

该规则于 12 月 18 日在《联邦公报》公开查阅环节归档，规定于同日生效，计划于 12 月 22 日正式刊登。

- 为什么重要：对涉及列明实体的业务，企业需要把交易主体、物项管辖范围和最终用途放在一起判断。远程算力出现在列入理由中，也使云服务商有必要关注最终用户。

### 2. Google 推出 Gemini Helium，公布 API 定价与上下文规格

- 来源：Google
- 链接：[Google · Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- 核查状态：已核实
- 影响对象：普通用户 / 开发者 / 创业者 / 企业
- 重要性评分：8
- 可信度：高

- 发生了什么：Google 于 12 月 18 日开始在 Gemini API、Google AI Studio、Antigravity、Gemini 商业版和 Gemini 应用推出 Helium，Google 搜索 AI Mode 的 Helium 入口面向 Google AI Pro 和 Ultra 订户。

Google 公告为 Gemini Helium 列出每百万输入 token 1.50 美元和每百万输出 token 7.50 美元的价格，以及约一百万 token 的上下文窗口。

Google 称 Helium 在默认思考设置下达到 Hydrogen 的最高智能评分，同时少用逾 40% 的输出 token，并称其内部实时编程测试中 Helium 在中档思考设置下的估算成本降低了 20% 至 30%。

- 为什么重要：Helium 的输出单价高于输入单价，高频任务如果能缩短输出并维持质量，账单就可能下降。实际节省取决于输入输出比例、思考设置和任务表现。

### 3. GPT‑Live‑1.2 接管 ChatGPT 手机实时视频，并开放双工视频 API

- 来源：OpenAI、OpenAI Developer Community
- 链接：[OpenAI · Introducing GPT‑Live‑1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2/)、[OpenAI Developer Community · Introducing GPT‑Live‑1.2 with full-duplex video](https://community.openai.com/t/1439661.json)
- 核查状态：已核实
- 影响对象：普通用户 / 开发者 / 创业者 / 企业
- 重要性评分：8
- 可信度：高

- 发生了什么：OpenAI 发布 GPT‑Live‑1.2，模型在说话时可继续处理用户语音和已开启的摄像头或手机共享屏幕画面，并随画面变化调整回答。

OpenAI API 已提供 GPT‑Live‑1.2 全双工视频能力，新增 speech_eagerness 参数供开发者调节模型接话时机。

ChatGPT 在 iOS 和 Android 上原由 Advanced Voice 提供的实时视频和手机屏幕共享，现由 GPT‑Live‑1.2 接管，适用于 Plus、Pro、Business 与 Enterprise 用户。Free 和 Go 用户在 ChatGPT 中的默认语音模型为 GPT‑Live‑1.2 Quip。

- 为什么重要：用户可以边操作边求助，模型回应时仍能根据新画面调整。开发者可调节接话积极程度，为需要连续操作的场景留出更多停顿和观察时间。

### 4. Hugging Face 发布面向 Pi 的 Qwen4 适配器，三档共用一套权重

- 来源：Hugging Face、Harness Hub
- 链接：[Hugging Face · The finest Qwen4 harness adapters](https://huggingface.co/blog/qwen4-harness-adapters)、[Harness Hub · 模型卡 · Qwen4-35B-A3B-pi-adapted](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted)
- 核查状态：已核实
- 影响对象：AI 学习者 / 开发者 / 研究者
- 重要性评分：7
- 可信度：高

- 发生了什么：Hugging Face 发布面向 Pi 编程智能体的 Qwen4-35B-A3B 适配器，冻结基座模型后以强化学习训练一套覆盖 low、high 和 xhigh 三档的 LoRA 权重，并提供可用于本地推理的 GGUF。

Hugging Face 作者报告，在 SWE-bench Pro Hard 共同解出的任务上，适配器 high 档每次成功尝试的输出 token 比基座 low 档少 21%，两者同为 high 档时按每题三次尝试计算的平均解题率均为 69.3%。

- 为什么重要：冻结基座、只训练面向 Pi 的适配权重，为优化本地编码智能体提供了一条可复验的路线。作者的输出节省来自跨档比较和共同解出的任务，同档平均解题率持平，推广到其他任务仍需验证。

## 持续关注

- **DeepMind 机制可解释性研究人员宣布将加入 METR**

Google DeepMind 机制可解释性团队负责人之一 Neel Nanda 于 12 月 18 日公开宣布将加入独立评估机构 METR，《卫报》采访报道他的离任发生在前一天。

Nanda 在署名文章中判断利用模型外显推理监测其行为的可靠性可能随模型能力提升而下降，并主张放缓 AI 研发。

核查状态：已核实；可信度：高

可继续关注独立评估能否验证 Nanda 提出的问题，即模型能力提升后，外显推理还能在多大程度上反映实际行为。

- **OpenAI 将 Skydive 扩展至 Windows**

OpenAI 于 12 月 14 日介绍 Skydive 的 macOS 版本，并在 12 月 18 日更新公告，确认 Skydive 已进入 Windows 版 ChatGPT 桌面应用。

核查状态：已核实；可信度：高

符合使用资格的 Windows 用户已有桌面入口，团队可按账户资格安排试用。

## 对普通人的影响

- 手机里找不到某个设置时，支持屏幕共享的用户可以一边点选一边提问，页面变化后也能继续聊。Free 和 Go 用户可使用此次推出的音频版。

## 对学习者 / 开发者的影响

- 评估 Helium 时，固定任务和验收条件，按实际输入、输出用量计算每次合格交付的费用，再比较不同思考设置。

- 在 Pi 中复验 Qwen4 适配器时，先用同档对照检查解题率，再单独计算双方共同解出任务的输出量，保留两组结果各自的分母。

- 给实时视频原型安排一段连续操作，例如用户翻到下一页才说完问题，用接话参数检查模型是否抢答，以及回答能否跟随新画面。

## 对创业者的影响

- 如果产品的主要支出来自反复调用模型，Helium 可进入采购对比。只有节省用量后仍达到交付标准，才有依据调整服务毛利预期。

- 如果移动客服经常需要用户口述正在看的页面，实时共享可能减少来回确认，适合先选一个步骤明确的场景验证。

- 若跨境算力合作涉及规则列明的实体，应把物项管辖和最终用户核查放到签约前，因为许可审查采取推定拒绝。

## 我的判断

最值得关注的是推理成本开始有两条可比较的优化路线。Google 用托管 API 定价和厂商内测向高频应用展示节省空间，Hugging Face 则把一部分优化放到面向 Pi 的适配权重上，让团队能在本地复验。两者的测试任务和比较口径不同，采购和研发都应回到自身能验收的交付结果。如果应用的主要摩擦是用户反复描述屏幕，实时视频可能比压缩输出更能改善体验。对跨境算力业务，实体和物项的许可要求还会先决定哪些交易能够推进。

## 来源链接

1. [美国商务部工业与安全局 · Additions and Revisions to the Entity List](https://public-inspection.federalregister.gov/2026-26009.pdf?source=email#page=1)
2. [Google · Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
3. [OpenAI · Introducing GPT‑Live‑1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2/)
4. [OpenAI Developer Community · Introducing GPT‑Live‑1.2 with full-duplex video](https://community.openai.com/t/1439661.json)
5. [Hugging Face · The finest Qwen4 harness adapters](https://huggingface.co/blog/qwen4-harness-adapters)
6. [Harness Hub · 模型卡 · Qwen4-35B-A3B-pi-adapted](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted)
7. [The Guardian · I’m resigning from Google DeepMind. We must slow AI development – now](https://www.theguardian.com/commentisfree/2026/dec/18/google-deepmind-ai-development)
8. [The Guardian · Leading Google AI researcher resigns, warning of ‘AI Chernobyl’ and calling for slowdown](https://www.theguardian.com/technology/2026/dec/18/google-ai-researcher-resigns-slowdown)
9. [OpenAI · Meet Skydive](https://openai.com/index/meet-skydive/)
10. [同期公开上界：cellcog.ai](https://cellcog.ai/blog/gemini-helium/)
11. [同期公开上界：www.reddit.com](https://www.reddit.com/r/LocalLLaMA/comments/1ynvnb6/releasing_a_powerful_qwen435b_pi_harness_adapter/.json)
12. [同期公开上界：www.reddit.com](https://www.reddit.com/r/Unrouted_AI/comments/1yo7omo/skydive_is_now_available_in_the_chatgpt_desktop/.json)

## 核查说明

独立核查阶段依据已留存原文、风险复核和补充搜索审定事实；转载同一上游不视为独立交叉证实。固定窗口：2026-12-18T08:40:00+08:00 至 2026-12-19T08:40:00+08:00。定稿与语义审查禁用网页检索，模型推理通过在线服务完成。仅日期或未知时间的来源按结构化证据保留不确定性，同期公开上界链接已列于来源表。
