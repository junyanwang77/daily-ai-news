# 每日 AI 要闻

日期：2026-12-02
覆盖范围：过去 24 小时

## 先说结论

- 亚马逊开放 Ergo 权重，企业可按许可自行部署。AWS 限量预览的 Trainium3SR 与英伟达、Cerebras 的合作方案采用了相近思路：把读入提示词和逐步生成答案交给不同芯片。

- DeepSeek 公开了 DeepInfer 在昇腾芯片上的推理实现。公开版本可用于离线推理，要复现线上服务的响应速度，还需要配套的缓存和调度系统。

- 英国 AISI 的封闭测试显示，两款 Astra 模型完成了模拟企业网络中的任务。测试关闭了部署侧防护，模型的起始访问范围也比设计预期更广，成绩不能直接代表公开版本的表现。

## 今日最值得关注的 5 件事

本期经核查选入5条主新闻。

### 1. 亚马逊发布 Ergo 开放权重，限量预览 Trainium3SR

- 来源：Amazon Frontier Model Research、TechCrunch、Amazon、Axios
- 链接：[亚马逊 Ergo 发布说明](https://www.aboutamazon.com/amazon-ergo)、[TechCrunch](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)、[Ergo 模型卡（Hugging Face）](https://huggingface.co/Amazon-FMR/Ergo)、[AWS Trainium3SR 芯片公告](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)、[Axios 关于 Ergo 的报道](https://www.axios.com/2026/12/01/amazon-ai-price-wars-ergo-open-weight-model)
- 核查状态：已核实
- 影响对象：开发者 / 创业者 / 企业 / 投资者
- 重要性评分：9
- 可信度：高

- 发生了什么：亚马逊在 re:Invent 发布面向软件工程和多步骤智能体任务的 Ergo，开放权重采用 Amazon Ergo Open-Weights License，允许符合条款的自托管、微调和商业集成。

发行方列出的 Ergo 混合专家架构规格为 1.1 万亿总参数、每个 token 激活 550 亿参数、100 万 token 上下文及 128K token 最大输出。

AWS 宣布 Trainium3SR 限量预览，由 Trainium3 处理提示预填充，专用 SRAM 芯片负责输出解码，两阶段通过高速网络和软件栈协作。

- 为什么重要：自托管团队多了一个可按许可评估的选择，AWS 则把处理输入和逐步生成输出交给不同芯片。厂商自测里，Ergo 在 DeepSWE 的首次通过率低于同表的 Kimi，另一套内部任务里的平均耗时和成本更低，采购时应分别衡量质量、成本和速度。

- 备注：亚马逊在 DeepSWE 自测中报告 Ergo 的 pass@1 为 74.2%，同表 Kimi K3.1 Pro 为 77.9%。

亚马逊在内部 FMR-Bench 软件工程任务中报告 Ergo 平均每任务 14.3 分钟、1.41 美元，同表 Kimi K3.1 Pro 为 21.7 分钟、1.58 美元。

AWS 报告同一 Ergo 模型单用 Trainium3 时超过每秒 400 个输出 token，搭配 Trainium3SR 后最高达到每秒 2200 个输出 token。

### 2. DeepSeek 更新 DeepInfer，公开昇腾生产推理路径

- 来源：IT之家、DeepSeek、新京报
- 链接：[IT之家](https://www.ithome.com/1/035/314.htm)、[DeepInfer 昇腾更新提交](https://github.com/deepseek-ai/DeepInfer/commit/700814822b63fd04b73146b7deb346380cd90351)、[新京报](https://m.bjnews.com.cn/detail/1792495022129541.html)、[DeepInfer 固定版本 README](https://github.com/deepseek-ai/DeepInfer/blob/700814822b63fd04b73146b7deb346380cd90351/README.md)
- 核查状态：已核实
- 影响对象：开发者 / 创业者 / 企业 / 研究者
- 重要性评分：8
- 可信度：高

- 发生了什么：DeepSeek 12 月 1 日公开 DeepInfer 的昇腾生产推理路径更新，涉及运行时、依赖和底层算子，框架已于 10 月 20 日宣布开源。

DeepInfer 同期提交为昇腾 950DT 增加融合注意力、原生 DeepSelect 和确定性采样等能力，昇腾部署要求 aarch64 主机及 CANN 9.3。

- 为什么重要：固定版本的运行时和算子可直接检查，昇腾团队可以先用离线推理验证兼容性。若要复现线上体验，还需配齐 KV 缓存、分阶段部署和副本负载均衡，并用自己的请求分布分别测首字延迟与单流输出速度。

- 备注：DeepInfer 此次公开版本可运行离线推理，完整在线服务仍需另行提供 KV 缓存系统、视觉编码与预填充及解码的分离部署，以及预填充和解码的数据并行副本负载均衡。

据 IT之家转述，DeepSeek 报告 V4.1 Flash 在华为昇腾 950DT-PC16 UBL128 的线上负载中，平均输入约 9.8 万 token 时中位首字延迟为 277 毫秒，单流输出约每秒 138 token。

### 3. 英伟达与 Cerebras 合作，将预填充和解码交给不同硬件

- 来源：NVIDIA
- 链接：[NVIDIA](https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference)
- 核查状态：已核实
- 影响对象：开发者 / 企业 / 投资者 / 研究者
- 重要性评分：8
- 可信度：高

- 发生了什么：Cerebras 和英伟达宣布多年合作，首套方案以 GB300 NVL72 处理提示预填充、以 Cerebras CS-3 生成 token，由 NVIDIA Dynamo 协调两个阶段，参考架构支持跨系统传递 KV 缓存。

- 为什么重要：GB300 先处理提示词，CS-3 再利用跨系统传递的 KV 缓存继续生成。若要判断混合采购是否划算，需用相同负载比较缓存传输开销、端到端延迟和每次请求的成本。

- 备注：双方称客户数据中心部署已启动，计划在 2026 年内于 Cerebras Cloud 提供该方案，2027 年路线图列有 Vera Rubin NVL72、CS-4 和 CS-5。

### 4. 英国 AISI 公布三款前沿模型的封闭安全测试结果

- 来源：英国 AISI、The Guardian
- 链接：[英国 AISI](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date)、[The Guardian](https://www.theguardian.com/technology/2026/dec/01/openai-frontier-model-cracks-uk-most-sophisticated-cyber-test-five-hours)
- 核查状态：已核实
- 影响对象：开发者 / 企业 / 研究者
- 重要性评分：8
- 可信度：高

- 发生了什么：英国 AISI 报告 GPT-6.2 Astra 在模拟企业网络 Zero Energy 的 12 次测试中全部完成任务，最快一次用时 5 小时 18 分钟，GPT-6 Astra 完成 11 次且另一次因基础设施问题提前结束，GPT-5.6 Sol 在该组测试中均未完成。

- 为什么重要：同一组封闭测试拉开了模型间的完成表现，为部署团队复核安全评估范围提供了依据。比较成绩时需单列因基础设施提前结束的一次测试，并把结论限定在该模拟的环境和防守响应条件内。

- 备注：AISI 在测试时关闭了模型部署侧的网络安全防护。模型起初没有登录凭证，但一处非预期的配置错误使它们从一开始就能接触到比原设计更多的内部系统。靶场也没有安全团队主动监测和响应。这些成绩不能直接代表启用防护的公开部署版本，也不能据此判断模型从真实企业网络外部取得访问的能力。

### 5. AWS 与 OpenAI 扩大 Bedrock 企业安全合作

- 来源：Amazon、OpenAI、GeekWire
- 链接：[AWS 与 OpenAI 合作公告](https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai)、[OpenAI](https://openai.com/index/openai-aws-reinvent-2026/)、[GeekWire](https://www.geekwire.com/2026/sam-altman-makes-aws-cameo-as-amazon-and-openai-expand-cybersecurity-partnership/)
- 核查状态：已核实
- 影响对象：开发者 / 创业者 / 企业
- 重要性评分：7
- 可信度：高

- 发生了什么：AWS 表示 OpenAI 的前沿模型和 Codex 已于 2026 年 6 月进入 Bedrock，12 月新增项目涉及合资格客户的安全模型访问和企业落地支持。

OpenAI 与 AWS 在 re:Invent 宣布扩大合作，合资格 AWS 客户可在 Amazon Bedrock 使用 GPT-6 Cyber，GPT-6.2 Cyber 列为后续供应，双方还宣布提供联合工程支持。

OpenAI 宣布为关键服务行业合资格 AWS 客户提供总计最高 2500 万美元的 AWS 抵扣额度，每家合资格客户可获 5 万美元，限 Bedrock 上符合条件的 Daybreak 模型，2027 年 3 月 31 日到期。

- 为什么重要：既有 Bedrock 合作增加了受限访问、专项抵扣和联合工程支持。若企业符合准入和额度条件，可把抵扣纳入试点预算，并按抵扣到期后的用量估算长期成本。

## 持续关注

- **英国 NCSC 回应 Anthropic 格密码学研究**

美联社称 Anthropic 于美国当地时间 11 月 30 日公布四篇格密码学理论论文，该报道最迟于北京时间 12 月 1 日 08:23:34 已公开。

英国 NCSC 于 12 月 1 日表示 Anthropic 的理论成果目前未对已标准化并部署的 ML-KEM 和 ML-DSA 构成现实威胁。

英国 NCSC 在声明中重申机构应依原定时程推进后量子密码迁移，重点在 2031 年迁移高优先级系统和服务，并应提高切换密码算法及实施安全更新的能力。

对负责密码升级的机构而言，当前可继续按既定时程迁移，并把能否切换算法和及时实施安全更新纳入验收。

- **Axios 报道黄仁勋接受众议院闭门问询**

美国众议院情报委员会于 11 月 17 日公布访谈安排，Axios 报道黄仁勋于 12 月 1 日就先进芯片出口合规争议接受众议院闭门问询。

若后续公开问询记录或正式监管文件，芯片采购方可据此复核出口合规判断。

## 对普通人的影响

- 如果应用采用这些推理方案，用户可以分别观察多久出现第一段回复、之后生成得有多快。现有速度数据对应厂商列明的模型、硬件和测试条件，个人使用体验仍要看具体服务。

## 对学习者 / 开发者的影响

- 如果评估 Ergo，用自己的修复任务记录首次通过率、完成耗时和每次成功修复的成本，并固定测试集与重试预算。

- 如果已有昇腾 950DT，先在 aarch64 与 CANN 9.3 环境用固定版本做离线验证，再单列上线所需的缓存、部署和负载均衡工作。

- 如果试验分阶段推理，在相同提示长度、输出长度和并发下比较首字延迟及生成速度，并记录跨设备缓存传输耗时。

## 对创业者的影响

- 如果客户明确要求自托管，可用 Ergo 做可行性验证，把许可审查、容量规划和运维投入计入报价。

- 如果客户已有昇腾集群，在线缓存和副本调度可作为交付服务评估，先用客户自己的请求验证延迟目标和集成工时。

- 如果符合 Bedrock 试点条件，可将专项抵扣用于验证需求，并分别估算到期后的单位成本与迁移成本，再决定长期采购规模。

## 我的判断

本期最值得跟踪的是推理系统怎样把模型能力转成可交付的服务。AWS 和英伟达与 Cerebras 的方案都把输入处理与逐步生成交给不同芯片，DeepInfer 则让团队能检查昇腾推理路径，也列清了线上服务需要补齐的组件。如果这些方案进入采购评估，我会优先看真实负载下的首字延迟、并发稳定性和每次成功任务的成本。厂商公布的生成速度和任务成绩适合用来挑选试点，是否值得规模部署，还要看接入、缓存传输和运维成本能否被实际收益覆盖。

## 来源链接

1. [亚马逊 Ergo 发布说明](https://www.aboutamazon.com/amazon-ergo)
2. [TechCrunch](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
3. [AWS Trainium3SR 芯片公告](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)
4. [Axios 关于 Ergo 的报道](https://www.axios.com/2026/12/01/amazon-ai-price-wars-ergo-open-weight-model)
5. [Ergo 模型卡（Hugging Face）](https://huggingface.co/Amazon-FMR/Ergo)
6. [IT之家](https://www.ithome.com/1/035/314.htm)
7. [DeepInfer 昇腾更新提交](https://github.com/deepseek-ai/DeepInfer/commit/700814822b63fd04b73146b7deb346380cd90351)
8. [新京报](https://m.bjnews.com.cn/detail/1792495022129541.html)
9. [DeepInfer 固定版本 README](https://github.com/deepseek-ai/DeepInfer/blob/700814822b63fd04b73146b7deb346380cd90351/README.md)
10. [NVIDIA](https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference)
11. [英国 AISI](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date)
12. [The Guardian](https://www.theguardian.com/technology/2026/dec/01/openai-frontier-model-cracks-uk-most-sophisticated-cyber-test-five-hours)
13. [AWS 与 OpenAI 合作公告](https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai)
14. [OpenAI](https://openai.com/index/openai-aws-reinvent-2026/)
15. [GeekWire](https://www.geekwire.com/2026/sam-altman-makes-aws-cameo-as-amazon-and-openai-expand-cybersecurity-partnership/)
16. [Associated Press](https://apnews.com/article/88c9148acb39fb23fc344f0f53cd1596)
17. [英国 NCSC](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research)
18. [美国众议院情报委员会](https://intelligence.house.gov/2026/11/17/jensen-huang-and-nvidia-agree-to-appear-before-congress/)
19. [Axios 闭门问询报道](https://www.axios.com/newsletters/axios-closer-52c2bc49-3116-47ee-8d76-f59ee2b97c61)
20. [Ergo 模型卡公开时间旁证（VentureBeat）](https://venturebeat.com/technology/amazon-debuts-open-weights-ai-model-ergo-running-at-up-to-2-200-tokens-per-second-on-its-trainium-chips)
21. [DeepInfer 更新公开时间旁证（七牛）](https://news.qiniu.com/articles/deepinfer-deepseek-ascend-inference-guide)
22. [联合公告分发时间（GlobeNewswire）](https://www.globenewswire.com/news-release/2026/12/01/3412674/0/en/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference.html)
23. [NCSC 声明转载时间（Defcon Level）](https://www.defconlevel.com/alert/2026-12-01-ncsc-statement-on-recent-post-quantum-cryptography-research)

## 核查说明

独立核查阶段依据已留存原文、风险复核和补充搜索审定事实；转载同一上游不视为独立交叉证实。固定窗口：2026-12-01T08:40:00+08:00 至 2026-12-02T08:40:00+08:00。定稿与语义审查禁用网页检索，模型推理通过在线服务完成。仅日期或未知时间的来源按结构化证据保留不确定性，同期公开上界链接已列于来源表。
