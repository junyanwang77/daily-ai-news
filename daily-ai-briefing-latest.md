# 每日 AI 要闻

日期：2026-12-11
新闻窗口：12月10日 08:40 — 12月11日 08:40（北京时间）

## 先说结论

- 英国法院裁定模型权重分发案，阿里展示单文件多模态内容。

- 英国判决和安全草案分别厘清权重分发与训练审查的边界。

- 分发模型前按授权条款分别核对训练数据、权重和生成内容。

## 今日最值得关注的 5 件事

本期经核查选入5条主新闻。

### 1. 英国上诉法院驳回 Getty 对 Stability AI 的版权上诉

- 来源：英格兰及威尔士上诉法院
- 链接：[英格兰及威尔士上诉法院 · Getty Images (US) Inc & Ors v Stability AI Limited （2026） EWCA Civ 1599](https://caselaw.nationalarchives.gov.uk/ewca/civ/2026/1599)
- 核查状态：已核实
- 影响对象：开发者 / 创业者 / 企业 / 研究者
- 重要性评分：9
- 可信度：高

- 发生了什么：英格兰及威尔士上诉法院于 12 月 10 日驳回 Getty Images 对 Stability AI 的上诉，维持该案次级版权侵权主张不成立的结果。

上诉法院认为英国《版权、外观设计和专利法》第 22 和 23 条中的物品指有形物，本案传入英国的 Stable Diffusion 权重下载文件不符合这一要件。

法院认定第 27 条下的侵权复制品须构成或含有作品全部或实质部分的复制件，Getty 接受涉案模型没有包含这类复制件。

本案上诉涉及境外训练的模型权重在英国的进口和分发，Getty 在该案中没有主张模型记忆了涉案作品。

- 为什么重要：判决为英国境内分发模型权重的争议提供了具体判断依据。训练数据的授权与生成内容的版权风险仍需分别评估。

### 2. 中国商务部回应美国国防授权法案审议文本中的芯片和 AI 条款

- 来源：新华网
- 链接：[新华网 · 商务部新闻发言人就美国会将相关涉华消极法案纳入《2027财年国防授权法案》审议文本答记者问](https://www.news.cn/world/20261210/bff32d63e0b244e6a151cd8abcc24ff4/c.html)
- 核查状态：已核实
- 影响对象：开发者 / 创业者 / 企业 / 投资者
- 重要性评分：8
- 可信度：高

- 发生了什么：中国商务部发言人回应美国国会公布的 2027 财年国防授权法案审议文本，点名芯片、远程访问及大规模对抗性蒸馏相关条款，并表示若美方继续推进将采取反制措施。

商务部这次答问针对国会审议文本，反制表态附有条件，答问没有给出具体措施或实施日期。

- 为什么重要：如果远程访问条款最终成法，依赖境外云算力的团队也需核对服务适用范围。跨境算力的连续性取决于采购渠道和远程接入条件。

### 3. 英国 AI Security Institute 公开首批前沿 AI 技术实践草案

- 来源：英国 AI Security Institute
- 链接：[英国 AI Security Institute · Towards safer frontier AI development: our first technical best practices](https://www.aisi.gov.uk/blog/towards-safer-frontier-ai-development-our-first-technical-best-practices)
- 核查状态：已核实
- 影响对象：开发者 / 企业 / 研究者
- 重要性评分：8
- 可信度：高

- 发生了什么：英国 AI Security Institute 公开首批三份前沿 AI 技术实践文件，覆盖训练和内部使用中的系统监测、AI 研发自动化透明度以及高风险活动的风险记录。

英国 AI Security Institute 的风险记录文件建议开发方在大型训练等高风险活动启动前记录风险和防护，由独立人员审查，并指定一名高级负责人承担风险接受责任。

英国 AI Security Institute 将首批技术实践文件作为讨论草案征求意见，并说明遵循这些实践本身不会给开发方带来安全认证。

- 为什么重要：草案把高风险训练的审查落到启动之前。按这套办法，团队需留下可供独立审查的风险与防护记录，并明确由谁接受剩余风险。

### 4. 阿里 Qwen 团队展示在单个 SVG 文件中组织图文、动画和声音

- 来源：阿里 Qwen 团队
- 链接：[阿里 Qwen 团队 · 代码仓库 · Qwen-SVG](https://github.com/QwenLM/Qwen-SVG)
- 核查状态：已核实
- 影响对象：普通用户 / AI 学习者 / 开发者 / 研究者
- 重要性评分：7
- 可信度：高

- 发生了什么：阿里 Qwen 团队公开 Qwen-SVG 的研究说明和示例，演示如何在单个 SVG 文件内呈现图像、动画、文字和音频。

Qwen 团队展示的 CodeAudio 用量化余弦系数和低强度噪声信息表达音频，由浏览器中的 JavaScript 解码器重建声音。

Qwen 团队把 Qwen-SVG 定位为初步研究，指出 SVG 的表达能力仍有限，已核对的项目说明提供报告与样例，未提供可下载模型权重。

- 为什么重要：把文字和动画保存在同一个文件里，可为需要反复改稿的内容提供一种编辑方式。音频播放依赖浏览器执行项目展示的解码代码。

### 5. TechCrunch 报道企业软件公司 Conduct 获 1 亿美元融资

- 来源：TechCrunch
- 链接：[TechCrunch · Palantir alums hit $1.35B valuation betting on what AI coding tools miss](https://techcrunch.com/2026/12/10/palantir-alums-hit-1-35b-valuation-betting-on-what-ai-coding-tools-miss/)
- 核查状态：部分核实
- 影响对象：开发者 / 创业者 / 企业 / 投资者
- 重要性评分：6
- 可信度：中

- 发生了什么：TechCrunch 报道 Conduct 获得 Iconiq 领投的 1 亿美元融资，Index Ventures 和 Creandum 参投，投后估值为 13.5 亿美元。

据 TechCrunch 对 Conduct 的采访，该产品连接 SAP、Oracle 或 Salesforce 等现有系统，通过分析代码、配置和文档帮助 IT 团队定位需要改动的系统及其业务依赖。

- 为什么重要：如果工具能准确梳理存量系统间的业务依赖，企业 IT 团队就能在动手改代码前评估影响范围。这个切入点的商业价值取决于依赖分析的准确性。

## 持续关注

- **路透引述知情人士称 DeepSeek 探讨在上海上市**

12 月 10 日，路透社援引两名匿名知情人士报道，DeepSeek 考虑以约 2500 亿美元为目标估值在上海上市，争取在 2027 年 2 月上旬提交申报材料。报道称递件目标为 2 月 6 日，估值和时间表仍可能变化，DeepSeek 未回应路透社的置评请求。

来源：[路透社报道（Devdiscourse 转载，页面标注北京时间 12 月 10 日 17:08）](https://www.devdiscourse.com/article/international/4019257-exclusive-deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say)

核查状态：未完全核实；可信度：低

若公司确认计划或出现正式申报，可据此判断上市筹备所处阶段。现阶段的估值与申报时间均来自匿名消息。

## 对普通人的影响

- Qwen 的样例把画面、字幕和配音装进同一文件。如果这种方式进入常用编辑工具，改动画里的文字时可以先尝试直接编辑文件。

- 英国判决处理的是特定模型文件的进口和分发。要把 AI 生成的图片用于广告或商品，仍应核对具体用途涉及的权利。

## 对学习者 / 开发者的影响

- 在目标浏览器里打开 Qwen-SVG 样例，修改一段文字和一处动画，保存后再试播放，确认自己的交付环境能执行音频解码代码。

- 团队若在准备大型训练，可在启动评审中记录风险、防护和接受风险的负责人，并交给独立人员复核。

- 如果训练或推理依赖远程算力，可先按服务商、算力所在地区和接入方式列出关键依赖，便于在审议条款变化时定位受影响的任务。

## 对创业者的影响

- 如果客户要频繁变更多语言字幕或动画，Qwen-SVG 展示的文件结构可用于验证改稿流程。先用样例评估编辑体验和目标环境的音频播放。

- 如果企业客户经常为梳理系统依赖延迟上线，可以先验证客户是否愿为变更影响分析付费。Conduct 的媒体报道提供了一个具体的产品切入点。

- 如果跨境算力是核心依赖，测算成本时可纳入更换服务商和迁移工作负载的开销。是否启动迁移，应等条款进展并核对适用范围。

## 我的判断

我会把模型分发和算力接入的可持续性放在本期首位。英国判决表明，权重分发争议会落到具体法条和模型是否包含作品实质部分。美国审议文本中的远程访问条款如果推进，算力风险也会沿云服务合同传到使用方。对准备跨境交付的团队，权重来源、算力接入条件和训练风险负责人都值得在签约或启动训练前查清。能提前拿出这些材料的供应商，更有机会降低客户评估和部署的成本。

## 来源链接

1. [英格兰及威尔士上诉法院 · Getty Images (US) Inc & Ors v Stability AI Limited （2026） EWCA Civ 1599](https://caselaw.nationalarchives.gov.uk/ewca/civ/2026/1599)
2. [阿里 Qwen 团队 · 代码仓库 · Qwen-SVG](https://github.com/QwenLM/Qwen-SVG)
3. [英国 AI Security Institute · Towards safer frontier AI development: our first technical best practices](https://www.aisi.gov.uk/blog/towards-safer-frontier-ai-development-our-first-technical-best-practices)
4. [新华网 · 商务部新闻发言人就美国会将相关涉华消极法案纳入《2027财年国防授权法案》审议文本答记者问](https://www.news.cn/world/20261210/bff32d63e0b244e6a151cd8abcc24ff4/c.html)
5. [TechCrunch · Palantir alums hit $1.35B valuation betting on what AI coding tools miss](https://techcrunch.com/2026/12/10/palantir-alums-hit-1-35b-valuation-betting-on-what-ai-coding-tools-miss/)
6. [Devdiscourse · EXCLUSIVE-DeepSeek weighs $250 billion IPO valuation, filing by early February, people say](https://www.devdiscourse.com/article/international/4019257-exclusive-deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say)
7. [The AI Gazette · 12 月 10 日下午版（同期公开线索）](https://luongnv.com/news/reports/2026-12-10-afternoon.html)

## 核查说明

事实和限定条件以条目所列原始资料及报道为依据。同一报道的多处转载只计为一个消息来源。

The AI Gazette 下午版自报刊出时间为北京时间 12 月 10 日 23:13，分别链接并概述了 Qwen-SVG 的研究展示和英国 AI Security Institute 的三份草案，为两项消息提供当日公开的时间线索。两项原始资料的精确首发时刻仍待确认。
