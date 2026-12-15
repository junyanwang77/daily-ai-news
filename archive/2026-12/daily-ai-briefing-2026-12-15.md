# 每日 AI 要闻

日期：2026-12-15
新闻窗口：2026年12月14日08:40至12月15日08:40（北京时间）

## 先说结论

- DeepSeek 开放新版权重，OpenAI 推送桌面操作，Gemini 扩大免费试用范围。

- 智能体的差异已体现在可代办的任务、接入渠道和使用成本上。

- 试用前先核对设备、账号和额度，再挑一项日常任务验证。

## 今日最值得关注的 5 件事

本期经核查选入5条主新闻。

### 1. DeepSeek 开放 V4.1 Flash 1214 权重，升级并行工具调用

- 来源：DeepSeek
- 链接：[DeepSeek · DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort](https://api-docs.deepseek.com/news/news261214/)、[DeepSeek · DeepSeek API Change Log，DeepSeek-V4.1-Flash-1214 Update](https://api-docs.deepseek.com/updates/)
- 核查状态：已核实
- 影响对象：开发者 / 创业者 / 企业 / 研究者
- 重要性评分：9
- 可信度：高

- 发生了什么：DeepSeek 宣布 V4.1 Flash 1214 已在网页、App 和 API 上线，并在 Hugging Face 和 ModelScope 提供权重。

DeepSeek 的更新日志显示，既有 deepseek-flash 的调用方式和价格保持不变。

DeepSeek 称 1214 在总输出长度相近的情况下并行调用工具，以减少等待并缩短端到端任务时间。

DeepSeek 称 V4.1 Flash 由 NVIDIA 硬件与昇腾 950DT 联合训练，日志未披露两类硬件各自负责的训练阶段或算力占比。

DeepSeek 报告 1214 在 Terminal-Bench 4.1 得到 61.1 分，在 OSWorld V2.1 得到 83.3 分，其编码智能体测试使用 Claude Code 框架，带星号的 OSWorld 分数对应 82 道无需联网的官方离线子集。

DeepSeek 文档称，使用 1214 在后台读取屏幕和操作电脑需要适用的智能体框架、受支持的电脑操作后端、所需权限和明确指令。

- 为什么重要：既有 API 客户可以沿用调用方式和价格，自部署团队也有了可试用的权重。如果任务包含可以同时执行的工具请求，并行调用有望缩短整项任务的等待时间。桌面操作能否落地还取决于框架、后端和权限。

### 2. OpenAI 开始在 macOS 版 ChatGPT 推送 Skydive 桌面操作

- 来源：OpenAI
- 链接：[OpenAI · Meet Skydive](https://openai.com/index/meet-skydive/)
- 核查状态：已核实
- 影响对象：普通用户 / 开发者 / 企业
- 重要性评分：8
- 可信度：高

- 发生了什么：OpenAI 开始在 macOS 版 ChatGPT 推送 Skydive，用户可通过语音或文字发出指令，模型接收连续桌面画面，语音模式另以音频流输入。首批覆盖欧洲经济区、英国和瑞士以外的 Pro 用户，以及全球 Business Premium 用户。

OpenAI 自测以既有 ChatGPT 电脑操作功能的 GPT-6.1 Terra Fast 档为同模型基线，Skydive 默认档的动作响应速度为基线的 17 倍，Fastest 档为 26 倍。公司在 OSWorld 2.1 另外报告相近准确率下任务耗时约由 11 分钟降至 2 分钟。

OpenAI 表示首发用户可使用默认速度，Fastest 档首批仅面向 Pro 500，执行动作或收听语音均占用现有 ChatGPT 与 Codex 额度。

- 为什么重要：连续桌面画面让用户可以围绕正在操作的界面直接下指令。同模型对照把动作响应和整项任务耗时分开衡量。若日常任务涉及频繁的界面操作，能否节省时间仍要结合任务完成情况和额度消耗判断。

### 3. Oracle 季度云基础设施收入达 100 亿美元，自由现金流为负

- 来源：Oracle
- 链接：[Oracle · Oracle announces Strong Q2 Results，Exhibit 99.1](https://www.sec.gov/Archives/edgar/data/1341439/000119312526495937/orcl-ex99_1.htm)
- 核查状态：已核实
- 影响对象：企业 / 投资者 / 创业者
- 重要性评分：8
- 可信度：高

- 发生了什么：Oracle 披露 2027 财年第二季度 IaaS 收入为 100 亿美元，按美元和固定汇率口径均同比增长 146%。

Oracle 披露当季与 Google、Meta 等客户签署合计 420 亿美元的云基础设施合同，该金额是季度签约额，当期 IaaS 已确认收入为 100 亿美元。

Oracle 报告当季自由现金流为负 244 亿美元，并把这项结果与数据中心容量提前交付带来的资本开支前移联系起来。

- 为什么重要：季度签约额反映客户承诺，已确认收入反映当期经营结果。Oracle 将当季现金流表现与提前交付带来的支出前移联系起来。判断扩张能否改善经营，需要继续看容量交付后收入和现金流如何变化。

### 4. Gemini Agent 向四国符合条件的个人用户免费推送

- 来源：Google
- 链接：[Google · Gemini Apps release updates，2026.12.14](https://gemini.google/release-notes/?a289adb9_page=2)
- 核查状态：已核实
- 影响对象：普通用户 / 创业者 / 企业
- 重要性评分：8
- 可信度：高

- 发生了什么：Google 开始向美国、加拿大、澳大利亚和韩国符合语言条件的 18 岁及以上个人账号免费推送 Gemini Agent，用户可在同一对话中委托后台任务。拨打本地商户电话和使用 Google Pay 结账属于美国首发功能。

- 为什么重要：符合条件的用户可以在原有对话里委托后台任务，少一步切换工具的操作。如果用户愿意反复把实际事务交给它，免费入口就有机会转化为分发优势。打电话和结账目前属于美国首发功能。

### 5. 豆包手机助手团队计划下线两款机型的系统级智能体

- 来源：澎湃新闻、21世纪经济报道
- 链接：[澎湃新闻 · 豆包手机重大调整：今日22时下线系统级智能体服务](https://www.thepaper.cn/newsDetail_forward_34694303)、[21世纪经济报道 · 豆包手机助手下架智能体功能，工信部曾发相关规定](https://m.21jingji.com/article/20261214/herald/6af89de593c887b2342c46de74268aea.html)
- 核查状态：部分核实
- 影响对象：普通用户 / 创业者 / 企业
- 重要性评分：7
- 可信度：中

- 发生了什么：据澎湃新闻和 21 世纪经济报道转述的团队公告，豆包手机助手计划于 12 月 14 日 22 时下线包括图形界面自动操作在内的系统级智能体服务，受影响机型为努比亚 M153 和努比亚 NaviX Ultra，豆包 App 和语音助手等基础功能继续可用。

- 为什么重要：如果调整按计划生效，受影响用户仍能用语音助手和豆包 App，原先交给助手在界面里自动完成的步骤则需要改回手动。这也让购机时区分设备功能与持续提供的服务有了现实意义。

## 持续关注

- **英国 CMA 要求 Meta 临时开放 WhatsApp 第三方 AI 助手接入**

英国 CMA 于 2026 年 12 月 9 日启动调查，并在 12 月 14 日下达临时指令，要求 Meta 允许第三方通用 AI 助手和智能体向使用英国 +44 号码的 WhatsApp 用户发送消息。

CMA 指令要求第三方助手适用的条款和费用不得劣于 12 月 8 日 WhatsApp Business Platform 向其他企业提供的条件，Meta 须在指令生效后五个工作日内修改条款，期间不得执行相关限制。

核查状态：已核实；可信度：高

第三方助手能否通过 WhatsApp 触达英国号码用户，也取决于平台实际执行的条款和费用，值得跟进 Meta 改约后的具体接入条件。

- **Cloudflare 公开逾 86 亿美元 AI 客户交易及 CPU 算力交付安排**

Cloudflare 于 12 月 14 日公开与一家未具名美国 AI 公司的逾 86 亿美元交易，包括 12 月 10 日签署的约 79 亿美元 CPU 算力合同，以及超过 7.5 亿美元的云服务承诺。

Cloudflare 的 CPU 算力服务拟于 2027 年分批交付，每批自交付和验收起承诺 84 个月，约 79 亿美元为合同期合计款项，受价格调整、迟延交付折扣及服务抵扣约束。

Cloudflare 预计在 2027 财年第二季度末交付约 45% 的 CPU 容量，在该财年年底完成部署，并估计相关新增资本开支约为 23 亿美元。

核查状态：已核实；可信度：高

这笔交易的主要已披露组成是多年期 CPU 算力服务。分批验收决定各批承诺何时起算，交付延迟还可能影响款项，后续可对照实际部署和资本开支跟踪兑现进度。

- **Meta 诉讼案卷中的实体图书采购规划受到关注**

12 月 14 日的报道披露，至少已于 11 月 25 日提交的 Meta Project Vellum 内部评审材料曾讨论在两周内采购逾 100 万册实体图书的方案，该数字是内部规划。

核查状态：部分核实；可信度：中

这份内部规划给出了追查采购规模的线索。后续若出现采购和使用记录，才能进一步判断规划的执行范围及其与模型训练的关系。

## 对普通人的影响

- 想让助手代办事务，可以先看自己能用哪种入口。符合条件的 Gemini 用户可把任务留在对话里后台处理。Skydive 首批覆盖部分 macOS 版 ChatGPT 用户，通过观察桌面执行指令，也会消耗现有额度。

- 如果你用的是两款受影响的努比亚手机，可以先确认常用的自动操作是否仍可用。按团队公告，豆包 App 和语音助手等基础功能会保留。

## 对学习者 / 开发者的影响

- 接入 DeepSeek 的团队可以用既有 API 跑两组任务，一组包含可同时执行的查询，另一组需要等前一步结果再继续。分别记录整项任务耗时和输出长度，判断并行调用适合哪些流程。

- 复现 DeepSeek 的桌面操作表现时，区分离线子集和需要联网的自有任务，并记录所用框架、桌面后端和权限配置，以便解释实际成功率的差异。

- 如果在评估 Skydive 对办公流程的价值，可以选一项常做的桌面任务，对照人工完成所需时间，同时记录操作是否完成和额度消耗。

## 对创业者的影响

- 如果通用后台代办逐步成为免费入口，独立助手可以优先验证用户是否愿意为某项复杂任务的稳定交付付费。

- 如果业务依靠第三方平台触达用户或执行任务，应把接入范围、费用和权限变化纳入渠道成本，并为核心流程保留用户可以继续使用的入口。

- 如果需要提前锁定算力，预算可按签约、交付验收、业务开始使用三个时间点分别安排，评估付款早于业务收入时需要准备多少现金。

## 我的判断

我最看重的是智能体能否稳定完成用户愿意反复交付的任务。DeepSeek 的并行工具调用与 Skydive 的连续桌面输入分别针对工具等待和界面交互，实际收益取决于任务结构和使用条件。Gemini 的免费入口、英国对 WhatsApp 的临时指令和豆包手机的服务调整，也把竞争推向另一层。用户能从哪里发起任务，助手能调用哪些能力，服务能否持续，都会影响使用意愿。如果团队只能优先押注一件事，我会选一项能持续交付且成本可算清的任务，再判断是否值得扩大接入范围。

## 来源链接

1. [DeepSeek · DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort](https://api-docs.deepseek.com/news/news261214/)
2. [OpenAI · Meet Skydive](https://openai.com/index/meet-skydive/)
3. [Google · Gemini Apps release updates，2026.12.14](https://gemini.google/release-notes/?a289adb9_page=2)
4. [DeepSeek · DeepSeek API Change Log，DeepSeek-V4.1-Flash-1214 Update](https://api-docs.deepseek.com/updates/)
5. [澎湃新闻 · 豆包手机重大调整：今日22时下线系统级智能体服务](https://www.thepaper.cn/newsDetail_forward_34694303)
6. [21世纪经济报道 · 豆包手机助手下架智能体功能，工信部曾发相关规定](https://m.21jingji.com/article/20261214/herald/6af89de593c887b2342c46de74268aea.html)
7. [CMA · Directions made under Section 35 of the Competition Act 1998](https://assets.publishing.service.gov.uk/media/6b202bde78006c37f8f0c960/directions_made_under_section_35_of_the_CA98.pdf#page=1)
8. [Oracle · Oracle announces Strong Q2 Results，Exhibit 99.1](https://www.sec.gov/Archives/edgar/data/1341439/000119312526495937/orcl-ex99_1.htm)
9. [CMA · WhatsApp third-party AI assistants and agents，CMA case 51816](https://www.gov.uk/cma-cases/suspected-abuse-of-a-dominant-position-by-meta-in-relation-to-its-treatment-of-third-party-ai-assistants-and-agents-on-its-whatsapp-platform-in-the-uk)
10. [Cloudflare · Cloudflare Form 8-K，CPU Compute Infrastructure Agreement](https://www.sec.gov/Archives/edgar/data/1477333/000147733326000063/cloud-20261210.htm)
11. [Cloudflare · Cloudflare Announces $8.6+ Billion Agreement with Leading AI Company，Exhibit 99.1](https://www.sec.gov/Archives/edgar/data/1477333/000147733326000063/net8k12142026exhibit991.htm)
12. [美国加州北区联邦地区法院案卷 · Kadrey v. Meta，ECF 889-20，Project Vellum Leadership Review](https://storage.courtlistener.com/recap/gov.uscourts.cand.415175/gov.uscourts.cand.415175.889.20.pdf)
13. [The Next Web · Meta’s Project Vellum eyed 1M books in two weeks, Politico reports](https://thenextweb.com/news/meta-project-vellum-book-scanning-politico)
14. [同期公开上界：www.ithome.com](https://www.ithome.com/1/041/764.htm)
15. [同期公开上界：www.axios.com](https://www.axios.com/2026/12/14/openai-skydive-speech-computing)
16. [同期公开上界：techcrunch.com](https://techcrunch.com/2026/12/14/googles-new-gemini-agent-takes-on-muse-and-instinct/?type=AI)
17. [同期公开上界：zharf.ai](https://zharf.ai/en/blog/deepseek-v4-1-flash-1214-computer-use-release)
18. [同期公开上界：thenextweb.com](https://thenextweb.com/news/cma-orders-meta-whatsapp-rival-ai-agents-interim-measures)
19. [同期公开上界：www.stocktitan.net](https://www.stocktitan.net/news/ORCL/oracle-announces-strong-q2-results-beating-revenue-guidance-by-6g7trb5eb9z1.html)
20. [同期公开上界：www.stocktitan.net](https://www.stocktitan.net/sec-filings/NET/8-k-cloudflare-inc-reports-material-event-a51135788161.html)

## 核查说明

独立核查阶段依据已留存原文、风险复核和补充搜索审定事实；转载同一上游不视为独立交叉证实。固定窗口：2026-12-14T08:40:00+08:00 至 2026-12-15T08:40:00+08:00。定稿与语义审查禁用网页检索，模型推理通过在线服务完成。仅日期或未知时间的来源按结构化证据保留不确定性，同期公开上界链接已列于来源表。
