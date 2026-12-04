# 每日 AI 要闻

日期：2026-12-04
覆盖范围：过去 24 小时
版本：人工审定发布版

## 先说结论

- DeepSeek 公布按风险决定是否开放权重的内部政策，MiniMax 的 M4 则先开放服务，权重留待安全评估后发布。两家公司都把能否调用模型与能否下载权重分开处理。
- 美国参议院银行委员会质询英伟达芯片出口合规并通过条件性传唤授权。美国司法部另就 AI 相关案件说明检察官如何评估企业的权限管理和操作记录。
- Cognition 获超 30 亿美元融资，押注智能体承担持续工程职责。PaddleOCR 更新复杂文档解析，实际收益仍要用自己的文档样本检验。

## 今日最值得关注的 5 件事

本期经核查选入5条主新闻。

### 1. DeepSeek 公布系统性风险政策，为开放权重设分级条件

- 来源：DeepSeek、路透社、界面新闻
- 链接：[DeepSeek · 系统性风险管理政策摘要](https://fe-static.deepseek.com/chat/transparency/b1175a43248a48eecf814aea5f31a97ee12a229b3f11fc782d68e3d89424752e.pdf#page=1)、[路透社 · DeepSeek 为开放模型设限](https://www.investing.com/news/economy-news/chinas-deepseek-sets-limits-on-opensource-models-as-global-ai-safety-fears-mount-5064966)、[界面新闻 · DeepSeek 发布 AI 系统性风险管理政策](https://www.jiemian.com/article/15406714.html)
- 核查状态：已核实
- 影响对象：开发者 / 研究者 / 企业
- 重要性评分：10
- 可信度：高

- 发生了什么：DeepSeek 于 12 月 3 日对外披露政策摘要，原件封面仅标 2026 年 12 月。公司针对网络攻击、化学与生物风险、有害操纵和失控逐领域对标，分别评估开放权重与在线服务。

在每个风险领域，L1 低于开源权重参考组最强模型，可上线并开放权重。L2 达到该开源基准但低于前沿参考组，发布前须做红线分析、落实缓解措施并获得批准。拟开放权重还须完成不依赖服务层防护的评测，并考虑分阶段发布。L3 达到或超过该领域的前沿参考组。作出发布决定前须做红线分析，开放权重还须有内部书面证据表明剩余风险与红线之间存在足够安全裕度。L2 及以上的权重开放须经公司人工智能科技伦理委员会批准。

- 为什么重要：自托管团队可以把评估摘要、许可和实际可下载权重列为不同的采购条件。分级政策是 DeepSeek 自行公布的内部发布规则，后续模型的实际审批和权重交付仍有待观察。

### 2. 黄仁勋出席出口管制听证，参议院委员会授权条件性传唤商务部长

- 来源：美国参议院银行委员会、CBS News、Axios
- 链接：[参议院银行委员会 · 听证议程、录像和书面证词入口](https://www.banking.senate.gov/hearings/protecting-americas-ai-advantage-oversight-of-us-export-controls)、[CBS News · 黄仁勋公开听证实录](https://www.cbsnews.com/live-updates/jensen-huang-nvidia-testimony-senate-banking-china-ai-chips/)、[Axios · 条件性传唤授权](https://www.axios.com/2026/12/03/lutnick-subpoena-nvidia-jensen-huang)
- 核查状态：已核实
- 影响对象：AI 芯片厂商 / 云服务商 / 企业采购方
- 重要性评分：9
- 可信度：高

- 发生了什么：12 月 3 日，美国参议院银行委员会就 AI 芯片出口管制举行公开听证，质询英伟达首席执行官黄仁勋。黄仁勋说，他相信有装载英伟达芯片的电脑遭走私，也表示自己不认为 Megaspeed 将芯片转运至中国，英伟达会继续调查并配合政府。他主张美国应优先取得最先进芯片，出口政策由政府决定，企业应遵守规则并与政府合作处理供应链转运问题。有关具体交易和企业责任仍有争议。

此前商务部长霍华德·卢特尼克（Howard Lutnick）已同意出席 12 月 17 日公开听证。本次质询结束后，委员会以口头表决通过动议，授权主席蒂姆·斯科特在卢特尼克届时未自愿出席的情况下发出传票，无需再次取得委员会批准。截至本期截止，确认的是授权通过。传票是否需要发出取决于后续出席情况。

- 为什么重要：监督范围从英伟达如何管理销售与下游风险，扩大到商务部如何执行现行规则。芯片采购方仍应依据现行许可条件判断交付；本次委员会表决本身没有改变出口政策。

### 3. MiniMax 发布 M4，先开放服务，权重等待安全评估

- 来源：MiniMax、VentureBeat
- 链接：[MiniMax · M4 发布说明](https://www.minimax.io/blog/m4)、[VentureBeat · M4 发布、硬件与权重安排](https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come)
- 核查状态：已核实
- 影响对象：开发者 / 创业者 / 企业 / 研究者
- 重要性评分：9
- 可信度：高

- 发生了什么：MiniMax 发布原生多模态模型 M4，官方规格为 2.74 万亿总参数、每个词元激活 660 亿参数及 100 万词元上下文，首批通过 API、M Plan 和 MiniMax Code 提供访问。官方称 68 个注意力层使用共享键值缓存与细粒度块稀疏注意力 MSA2，配合 MFlashKV 将部分长上下文缓存移出高带宽显存。

MiniMax 公布的 API 价格为每百万词元未缓存输入 0.80 美元、输出 3.10 美元、缓存读取 0.05 美元。发布方称在开发评估中发现部分研究性密码方案存在弱点，已收敛面向公众的通用版本的部分网络安全能力，计划完成内部和第三方安全评估后再发布权重。评测结论来自厂商，截止时具体开放日期和许可尚未公布。

MiniMax 报告，在每用户输出速度为每秒 100 词元的比较点，华为 950DT 上的 M4 吞吐量是英伟达 GB300 上 Kimi K3.1 的三倍。Kimi 基线来自 SemiAnalysis，比较同时跨模型、跨芯片。

- 为什么重要：共享缓存和稀疏注意力为长上下文部署提供了降低显存压力的路径。这个吞吐对照可作选型线索，单一芯片的贡献需要控制模型和服务配置后再判断。

### 4. 美国司法部发布企业 AI 合规的检察评估指引

- 来源：美国司法部公共事务办公室、司法部长备忘录、彭博法律
- 链接：[美国司法部公共事务办公室 · 正式公告](https://www.justice.gov/opa/pr/department-justice-super-intelligence-task-force-issues-guidance-corporate-compliance)、[美国司法部 · 备忘录与指引](https://www.justice.gov/opa/media/1475421/dl?inline=#page=1)、[彭博法律 · 12 月 3 日同期报道](https://news.bloomberglaw.com/environment-and-energy/doj-issues-guidance-for-corporate-compliance-with-ai)
- 核查状态：已核实
- 影响对象：开发者 / 创业者 / 企业
- 重要性评分：9
- 可信度：高

- 发生了什么：美国司法部于 12 月 3 日公布面向联邦检察官的指引，补充检察官在调查、起诉和协商处置时，对开发、部署或使用该部门所称 Super Intelligence 系统的企业如何评估合规。文件明确不创设新的法律义务，也不强制采用特定技术、测试方法、记录程序或合规结构。

指引列出授予智能体的权限、监控、人类介入，以及独立人员能否跨系统、工具和第三方还原关键操作与人员参与等评估事项。刑责仍按现行法律、主观要件、行为归属与具体事实分别判断，系统出现意外行为本身不足以成立刑责。

- 为什么重要：当智能体使用第三方工具时，权限记录和操作记录能帮助检察官判断权限是怎样配置的、关键动作由谁批准以及何时有人介入。企业可据风险选择适合自己的记录方法。

### 5. Cognition 宣布融资超 30 亿美元，估值 780 亿美元

- 来源：Cognition、TechCrunch
- 链接：[Cognition · 融资公告与资金用途](https://cognition.com/blog/cognition-at-78b)、[TechCrunch · Cognition 估值升至 780 亿美元](https://techcrunch.com/2026/12/03/cognition-reaches-78b-valuation-just-3-months-after-hitting-48b/)
- 核查状态：已核实
- 影响对象：开发者 / 创业者 / 企业 / 投资者
- 重要性评分：8
- 可信度：高

- 发生了什么：Cognition 公布新一轮融资超 30 亿美元、估值 780 亿美元，由 Founders Fund、General Catalyst、Lightspeed、Khosla Ventures 和 Avenir 领投。Cognition 表示将把新资金投入可持续接手特定软件工程职责的 Devin Bots 和软件安全业务。

TechCrunch 报道，该公司 2026 年 9 月一轮融资筹集 20 亿美元，估值 480 亿美元。Cognition 自报年化收入运行率从 9 月接近 9 亿美元升至超过 14 亿美元。该口径衡量按当前速度年化的收入。

- 为什么重要：若客户愿意为持续维护付费，编程智能体供应商就要长期保证交付质量。可持续承担一个模块的维护责任，需要同时控制推理支出、评审工时和返工。

## 持续关注

- **PaddleOCR 复杂文档解析从模型迭代进入默认产线。** 12 月 3 日 14:06（北京时间），PaddleOCR 3.8.0 的 wheel 上传至 PyPI，版本说明将 PaddleOCR-VL-1.8 纳入默认文档解析产线。0.9B 区域识别模型配合 PP-DocLayoutV4，后者在一次前向推理中预测四边形版面、阅读顺序和页面形变，供可选矫正使用。团队自报 OmniDocBench v1.6 得 97.44%、MDPBench 得 91.02%，在覆盖八种中国少数民族文字的 CMLOCRBench 得 86.8%，比所列最强基线高 16.5 个百分点。后续看实际采用后，弯曲页、多栏版面和长尾文字的识别能否在已有业务样本上复现。已核实 / 高（版本与评测披露）。[PyPI · 发行文件时间](https://pypi.org/pypi/paddleocr/3.8.0/json) · [PaddleOCR · 固定版本说明](https://pypi.org/project/paddleocr/3.8.0/)

## 对普通人的影响

- 在线能用的模型未必有可下载的权重。对不愿上传的资料，先确认应用是否支持本地处理，以及本地版与云端版提供哪些相同功能。
- 用支持新版 PaddleOCR 的工具处理弯曲书页或多栏扫描件时，可以先试几页原稿。尤其要抽查表格数字和段落顺序，再复制到正式文档。

## 对学习者 / 开发者的影响

- 比较 M4 的实际费用时，用同一批长文档记录未缓存输入、缓存读取和输出。比较芯片时，尽量固定模型、服务配置和交互速度。
- 如果智能体能操作第三方系统，安排一位未参与执行的同事复查一条任务。看他能否从记录找出谁授权、工具实际做了什么、何时有人介入。

## 对创业者的影响

- 若产品依赖某款模型自托管，把权重、许可及上线日期分别写入交付条件，并保留替代方案。厂商的风险政策和产品承诺会影响三者能否按时到位。
- 做工程智能体时，先约定可以验收的持续职责。用接受率、审查工时和回滚频次核算毛利，再决定是否扩大权限。

## 我的判断

评估 AI 项目能否扩大部署，可以分三步：先确认团队能以什么方式获得模型，再测清楚推理加人工复核的总成本，最后验证团队能否追溯关键操作。DeepSeek 和 MiniMax 让第一步变得更重要，Cognition 的融资把竞争推向持续交付，听证和司法部指引则给出了两种不同的问责场景。对采购方而言，先把模型可替换、结果可验收、权限可撤回写进试用条件，比仅用峰值跑分或单价做决策更有用。

## 来源链接

1. [DeepSeek · 系统性风险管理政策摘要](https://fe-static.deepseek.com/chat/transparency/b1175a43248a48eecf814aea5f31a97ee12a229b3f11fc782d68e3d89424752e.pdf#page=1)
2. [路透社 · DeepSeek 为开放模型设限](https://www.investing.com/news/economy-news/chinas-deepseek-sets-limits-on-opensource-models-as-global-ai-safety-fears-mount-5064966)
3. [界面新闻 · DeepSeek 发布 AI 系统性风险管理政策](https://www.jiemian.com/article/15406714.html)
4. [参议院银行委员会 · 听证议程、录像和书面证词入口](https://www.banking.senate.gov/hearings/protecting-americas-ai-advantage-oversight-of-us-export-controls)
5. [CBS News · 黄仁勋公开听证实录](https://www.cbsnews.com/live-updates/jensen-huang-nvidia-testimony-senate-banking-china-ai-chips/)
6. [Axios · 条件性传唤授权](https://www.axios.com/2026/12/03/lutnick-subpoena-nvidia-jensen-huang)
7. [MiniMax · M4 发布说明](https://www.minimax.io/blog/m4)
8. [VentureBeat · M4 发布、硬件与权重安排](https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come)
9. [美国司法部公共事务办公室 · 正式公告](https://www.justice.gov/opa/pr/department-justice-super-intelligence-task-force-issues-guidance-corporate-compliance)
10. [美国司法部 · 备忘录与指引](https://www.justice.gov/opa/media/1475421/dl?inline=#page=1)
11. [彭博法律 · 12 月 3 日同期报道](https://news.bloomberglaw.com/environment-and-energy/doj-issues-guidance-for-corporate-compliance-with-ai)
12. [Cognition · 融资公告与资金用途](https://cognition.com/blog/cognition-at-78b)
13. [TechCrunch · Cognition 估值升至 780 亿美元](https://techcrunch.com/2026/12/03/cognition-reaches-78b-valuation-just-3-months-after-hitting-48b/)
14. [PyPI · 发行文件时间](https://pypi.org/pypi/paddleocr/3.8.0/json)
15. [PaddleOCR · 固定版本说明](https://pypi.org/project/paddleocr/3.8.0/)

## 核查说明

本版在自动稿基础上定向补证和修订。窗口固定为北京时间 2026 年 12 月 3 日 08:40 至 12 月 4 日 08:40。公司测试、财务口径和证人发言均注明归属。网页仅显示日期或后来更新时，采用同期报道或带时标的条目核实有关事实，评级适用于正文实际收录的范围。
