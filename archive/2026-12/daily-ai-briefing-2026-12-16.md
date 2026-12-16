# 每日 AI 要闻

日期：2026-12-16
新闻窗口：2026年12月15日08:40至12月16日08:40（北京时间）

## 先说结论

- Anthropic披露多智能体实验，英伟达开放决策模型权重，谷歌扩大新闻授权。

- 智能体团队的响应速度受任务能否并行、协调开销多大影响。

- 开发者可用同一批任务比较不同团队规模的完成时间和输出质量。

## 今日最值得关注的 5 件事

本期经核查选入5条主新闻。

### 1. Anthropic 披露多智能体实验，总智能体工时相同时百智能体团队更快达标

- 来源：Anthropic Institute、TechCrunch
- 链接：[Anthropic Institute · Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)、[TechCrunch · AI agents are running into a busywork problem](https://techcrunch.com/2026/12/15/ai-agents-are-running-into-a-busywork-problem/)
- 核查状态：已核实
- 影响对象：开发者 / 企业 / 研究者
- 重要性评分：9
- 可信度：高

- 发生了什么：Anthropic Institute 报告称，其最常用的内部智能体平台在 2026 年 10 月约有 4.3 万个智能体同时运行，8 月约为 3 万个，两项数字均为同一内部平台的并发统计。

Anthropic 报告称，14 项内部受控测试为 10、30 和 100 个智能体的团队分配相同的总智能体运行时间，以 100 个智能体团队最终成绩的 95% 为目标，100 个智能体的团队用时约为 10 个智能体团队的十分之一，输出 token 用量约为后者的 1.14 倍。

- 为什么重要：这组实验以百智能体团队最终成绩的 95% 为共同目标，衡量并行执行能缩短多少等待时间。输出 token 用量和协调案例说明，团队规模还会影响资源消耗和日常请求的响应。

- 备注：Anthropic 的报告记录了一个智能体团队因内部协调事务增加而拖慢日常请求的案例。

### 2. 英伟达开放 Nemotron 3.5 Decision 权重，为预设选项打分

- 来源：NVIDIA
- 链接：[NVIDIA · NVIDIA Nemotron 3.5 Decision Brings Fast, Accurate Decisions to AI Agents](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/)、[NVIDIA · 模型卡 · NVIDIA-Nemotron-3.5-Decision-8B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16)
- 核查状态：已核实
- 影响对象：AI 学习者 / 开发者 / 创业者 / 企业
- 重要性评分：8
- 可信度：高

- 发生了什么：英伟达发布开放权重的 Nemotron 3.5 Decision，并在 Hugging Face 的 BF16 模型卡中列出 84.9 亿总参数及 OpenMDW 1.1 许可。

Nemotron 3.5 Decision 默认读取任务证据、问题和预设候选答案，对每次读取以一次前向计算给候选答案打分，并向应用返回选项概率。

Nemotron 3.5 Decision 的模型卡要求应用自行设置概率阈值并执行放行、拦截或人工复核，专用安全防护仍依赖独立的防护系统。

- 为什么重要：如果工单分流等流程能预先定义选项，团队就可以把这一步交给可自行部署的评分模型，再按业务规则处理各选项的概率。适用性取决于选项能否覆盖实际情况以及阈值设置。

### 3. 《纽约时报》与 Google 扩大 AI 内容授权合作

- 来源：TheWrap、The Washington Post
- 链接：[TheWrap · New York Times Strikes AI Content Licensing Deal With Google](https://www.thewrap.com/media-platforms/journalism/new-york-times-google-ai-content-licensing-deal/)、[The Washington Post · N.Y. Times strikes AI deal with Google as it fights copyright battles in court](https://www.washingtonpost.com/business/2026/12/15/new-york-times-signs-deal-let-google-use-its-content-ai-products/)
- 核查状态：部分核实
- 影响对象：普通用户 / 创业者 / 企业 / 投资者
- 重要性评分：8
- 可信度：中

- 发生了什么：《纽约时报》宣布与 Google 扩大既有商业合作，授权内容将用于 Google 的 AI 产品和服务。Google 发言人向 TheWrap 确认双方达成协议。

据 TheWrap 引述的一名了解协议的人士，这是一份多年期协议，授权范围包括展示《纽约时报》的实时摘要和短摘录，以及用其文字内容训练 Google 的基础模型。

《华盛顿邮报》报道，《纽约时报》和 Google 未披露这项新授权协议的财务条款。

- 为什么重要：既有合作扩展到 AI 产品与服务，为出版商与平台建立了新的授权安排。如果报道所述用途得到确认，内容如何展示和能否用于模型训练都将成为授权谈判的具体条款。

### 4. 韩国政府支持的公众 AI 服务上线，提供免订阅费入口

- 来源：韩国政策简报、TJB
- 链接：[韩国政策简报 · 구독료 없는 전국민의 AI '모두의 AI' 출시](https://www.korea.kr/multi/visualNewsView.do?newsId=148977972)、[TJB · '모두의 AI' 출시 첫날 한때 오류…KT·카카오 "접속 몰려"](https://www.tjb.co.kr/news05/bodo/view/id/107282/version/1)
- 核查状态：已核实
- 影响对象：普通用户 / 企业 / 创业者
- 重要性评分：7
- 可信度：高

- 发生了什么：韩国政府支持的 모두의 AI 于 12 月 15 日韩国时间 10 时正式上线，由 SK Telecom、KT 和 Kakao 三个联合体分别提供服务，面向公众的服务入口免订阅费。

三项服务的接入方式各有不同，韩国政府列出的渠道包括应用、网页、电话和电视。

TJB 在上线后的测试中观察到 KT 助手一度无法生成回答、Kakao 助手部分搜索受限，并报道两项服务在韩国时间约 10 时 30 分恢复答复。

- 为什么重要：电话和电视让用户多了熟悉的接入方式。首日已有媒体测到短时答复异常，入口多样性和实际答复体验都关系到公众能否把服务用起来。

### 5. 美国议员提议按用电量对大型 AI 数据中心征税

- 来源：Elizabeth Warren 办公室
- 链接：[Elizabeth Warren 办公室 · Warren, Blunt Rochester, Schneider Introduce Bill to Tax AI Data Centers](https://www.warren.senate.gov/newsroom/press-releases/warren-blunt-rochester-schneider-introduce-bill-to-tax-ai-data-centers/)
- 核查状态：已核实
- 影响对象：企业 / 投资者 / 创业者
- 重要性评分：7
- 可信度：高

- 发生了什么：美国参议员 Elizabeth Warren、Lisa Blunt Rochester 和众议员 Brad Schneider 提出 Tax AI Data Centers Act，拟按大型 AI 数据中心耗用的每千瓦时电量征收联邦消费税。

对提案覆盖的数据中心，峰值用电在 20 至 500 兆瓦（含 500）的设施适用每千瓦时 0.10 美元档，超过 500 兆瓦的适用每千瓦时 0.20 美元档。

- 为什么重要：如果按现有条款成为法律，对纳入征税范围的设施，峰值用电将决定适用税档，实际耗电量将决定税负。设施规模和用电效率都会进入运营成本测算。

## 持续关注

- **OpenAI 的 AI 监管机构倡议披露检查权与安全门槛**

据 Axios 和美联社报道，Sam Altman 于美国当地时间 12 月 14 日在 G20 场边推介监管构想，Altman 和 Greg Brockman 计划于 12 月 15 日在华盛顿推介联邦 AI 机构及配套国际机构方案。

美联社引述的 12 月 15 日 OpenAI 公司备忘录建议赋予拟议联邦机构检查 AI 开发的权力，并建议开发者在跨越设定的能力门槛前通过安全检查。

核查状态：部分核实；可信度：中

如果倡议进入立法讨论，值得关注能力门槛由谁制定，以及拟议机构如何行使检查权，这两项安排将影响开发者在何时接受审查。

- **日本国家网络安全统括室与 OpenAI 签署防御合作备忘录**

日本国家网络安全统括室与 OpenAI 于日本时间 12 月 15 日签署合作备忘录，拟开展防御信息交流、从业者培训和合作试点。

备忘录设定不具法律约束力的合作框架，模型和服务接入、费用及采购等安排须由双方按具体活动另行确定。

核查状态：已核实；可信度：高

合作能否进入政府实际应用，要看双方能否就具体试点、模型接入和采购条件达成安排。

- **据快科技报道，行元智能 Duet 将现场接管数据用于后续训练**

据快科技 12 月 15 日报道，行元智能发布 Duet 部署系统，在自动恢复失败时请求接管员介入，并把筛选后的现场纠正数据用于后续模仿学习。

快科技转述行元智能称，公司已验证一名接管员同时看护六台不同类型机器人的运行方式，该比例来自企业测试。

核查状态：部分核实；可信度：中

目前主要依据单一媒体报道，尚未看到官方原文确认。如果后续部署公布接管频率和等待时间，才有依据判断企业测试中的看护比例能否延伸到不同现场。

## 对普通人的影响

- 在韩国，公众可以免订阅费使用这项 AI 服务，部分入口还可通过电话或电视接入。上线首日，媒体测到两项服务短暂出现回答或搜索异常，试用时可以先从日常查询开始。

- 如果报道提到的展示安排得到确认，用户可能会在 Google 的 AI 回答里直接看到《纽约时报》的新闻摘要或短摘录。

## 对学习者 / 开发者的影响

- 为可拆分任务做一次总智能体工时相同的对照实验。用同一质量门槛比较小团队和大团队的达标耗时、输出 token 用量，并记录协调请求占用了多少时间。

- 用 Nemotron 3.5 Decision 试做工单分类。在标注样本里加入选项歧义和证据不足的案例，据此设定自动分流与人工复核阈值，保留独立的安全防护。

- 如果助手同时提供网页和电话入口，分别测试请求拥堵时的答复成功率，并在用户所在的渠道给出明确的重试提示。

## 对创业者的影响

- 如果产品高度依赖新闻内容，可以把训练、摘要展示和摘录的授权分别纳入合同谈判和成本预算。这份协议的财务条款未公开，定价仍要靠自己的询价验证。

- 如果目标用户平时更多用电话或电视，先在熟悉的渠道验证使用需求，并把答复成功率与用户回访一起看。免订阅费降低了试用门槛，稳定性会影响用户是否继续使用。

- 如果计划自建大型 AI 数据中心，可用拟议的税档做情景测算，同时保留现行成本基线，等立法结果明确后再调整投资假设。

## 我的判断

我更看好能把复杂任务拆开交付的智能体产品。如果任务可以并行处理、质量目标清晰，增加智能体有望缩短交付时间。遇到反复沟通的环节，协调开销就可能拖慢日常请求。英伟达把预设选项的评分交给专用模型，让团队可以单独部署和调整这个环节。平台层的竞争还取决于能把什么内容带给用户，《纽约时报》与 Google 的协议让内容授权成为产品设计的一部分。工作流的优势要用真实任务验证，内容产品的机会则取决于团队最终能取得哪些使用权。

## 来源链接

1. [Anthropic Institute · Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)
2. [NVIDIA · NVIDIA Nemotron 3.5 Decision Brings Fast, Accurate Decisions to AI Agents](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/)
3. [NVIDIA · 模型卡 · NVIDIA-Nemotron-3.5-Decision-8B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16)
4. [TheWrap · New York Times Strikes AI Content Licensing Deal With Google](https://www.thewrap.com/media-platforms/journalism/new-york-times-google-ai-content-licensing-deal/)
5. [The Washington Post · N.Y. Times strikes AI deal with Google as it fights copyright battles in court](https://www.washingtonpost.com/business/2026/12/15/new-york-times-signs-deal-let-google-use-its-content-ai-products/)
6. [TechCrunch · AI agents are running into a busywork problem](https://techcrunch.com/2026/12/15/ai-agents-are-running-into-a-busywork-problem/)
7. [韩国政策简报 · 구독료 없는 전국민의 AI '모두의 AI' 출시](https://www.korea.kr/multi/visualNewsView.do?newsId=148977972)
8. [TJB · '모두의 AI' 출시 첫날 한때 오류…KT·카카오 "접속 몰려"](https://www.tjb.co.kr/news05/bodo/view/id/107282/version/1)
9. [Elizabeth Warren 办公室 · Warren, Blunt Rochester, Schneider Introduce Bill to Tax AI Data Centers](https://www.warren.senate.gov/newsroom/press-releases/warren-blunt-rochester-schneider-introduce-bill-to-tax-ai-data-centers/)
10. [Axios · Exclusive: OpenAI pitches new federal, global AI agencies](https://www.axios.com/2026/12/15/exclusive-openai-pitches-new-federal-global-ai-agencies)
11. [The Washington Post · OpenAI's leaders are pushing for a new federal agency to regulate AI tech](https://www.washingtonpost.com/business/2026/12/15/ai-regulation-trump-congress-openai/d481478a-f89b-11f1-bec4-04625276562d_story.html)
12. [日本国家网络安全统括室 · OpenAI との MoC について](https://www.cyber.go.jp/pdf/press/MoC_between_NCO_and_OpenAI.pdf#page=1)
13. [快科技 · 4天上岗 10天完成部署交接 行元智能发布“人机共驾”部署系统 Duet](https://news.mydrivers.com/1/1173/1173551.htm)
14. [同期公开上界：techcrunch.com](https://techcrunch.com/2026/12/15/nvidia-is-latest-to-challenge-jev-with-its-first-open-weight-decision-model/)
15. [同期公开上界：www.engadget.com](https://www.engadget.com/2347115/new-york-times-enters-ai-content-partnership-with-google/)
16. [同期公开上界：news.bloomberglaw.com](https://news.bloomberglaw.com/daily-tax-report/ai-data-center-tax-pushed-by-progressive-moderate-democrats-1)
17. [同期公开上界：www.itmedia.co.jp](https://www.itmedia.co.jp/aiplus/article/2612/16/2000004059/)

## 核查说明

独立核查阶段依据已留存原文、风险复核和补充搜索审定事实；转载同一上游不视为独立交叉证实。固定窗口：2026-12-15T08:40:00+08:00 至 2026-12-16T08:40:00+08:00。定稿与语义审查禁用网页检索，模型推理通过在线服务完成。仅日期或未知时间的来源按结构化证据保留不确定性，同期公开上界链接已列于来源表。
