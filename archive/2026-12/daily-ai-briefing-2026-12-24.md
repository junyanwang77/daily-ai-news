# 每日 AI 要闻

日期：2026-12-24
新闻窗口：12月23日 08:40 — 12月24日 08:40（北京时间）

## 先说结论

- 商汤开源轻量多模态决策模型，可直接输出候选项概率、图像坐标和视频时间区间。

- Figure 让 400 台人形机器人轮班式持续练习厨房任务，用真实操作数据更新整支机队。

- 上海公布 AI 微型企业扶持政策，词元补贴每月最高 5000 元、每家累计最高 5 万元。

- OpenAI 升级金融版 ChatGPT，加入自然语言筛选公司和新的金融数据源。

## 今日最值得关注的 4 件事

本期经核查选入 4 条主新闻。

### 1. 商汤开源 SenseNova Decision 4B，直接输出分类和定位结果

- 来源：商汤 SenseNova、IT之家
- 链接：[商汤 SenseNova · SenseNova-Decision-4B 模型卡](https://huggingface.co/sensenova/SenseNova-Decision-4B)、[IT之家 · 商汤发布 SenseNova Decision 4B 轻量级开源全模态决策与定位模型](https://www.ithome.com/1/046/560.htm)
- 核查状态：已核实
- 影响对象：AI 应用开发者、产品团队
- 重要性评分：8
- 可信度：高

- 发生了什么：商汤在 12 月 23 日的模型卡发布公告中公开了 SenseNova Decision 4B 的权重和推理代码，采用 Apache 2.0 许可证。模型接收文本、图片或视频，可在一次前向计算中给出候选项概率、图片中的目标坐标或视频事件的起止时间。商汤还把 8 位量化版标为 12 月 24 日发布，预计显存占用略高于 6 GB。

- 为什么重要：工具路由、图片定位和视频片段检索都有明确的输出格式。模型直接返回这些结果，应用可以省去从生成文本中提取答案的一步，也多了一个本地部署选项。

### 2. Figure 启用 The Loop，让 400 台人形机器人共享训练数据

- 来源：Figure、TechRadar
- 链接：[Figure · Introducing The Loop: Real-World Reinforcement Learning at Fleet Scale](https://www.figure.ai/news/introducing-the-loop-real-world-reinforcement-learning-at-fleet-scale)、[TechRadar · Figure AI has 400 robots loading dishwashers and none of them are doing it well...yet](https://www.techradar.com/science/robotics/figure-ai-has-400-robots-loading-dishwashers-and-none-of-them-are-doing-it-well-yet)
- 核查状态：已核实
- 影响对象：机器人团队、AI 产品人
- 重要性评分：8
- 可信度：高

- 发生了什么：Figure 于美国当地 12 月 22 日公布研究设施 The Loop，把 400 台 Figure 03 放在仿家用厨房工位，持续练习洗餐具、装填洗碗机。按公司披露，机器人每五分钟上传一次成功和失败的操作记录，团队用汇总数据微调模型，再把更新后的控制策略下发给机队。

- 为什么重要：同一场地的数百台机器人可以分组比较训练方法，把真实操作中的失误变成下一轮训练数据。研究目前集中在受控工位，能否迁移到布局和餐具各异的家庭，仍待验证。

### 3. 上海公布 AI 微型企业扶持政策，词元补贴每月最高 5000 元

- 来源：上海市人民政府办公厅
- 链接：[上海市人民政府办公厅 · 上海市关于加快人工智能驱动创新创业生态建设的实施意见](https://www.shanghai.gov.cn/nw12344/20261223/57b7e1f7214842e1b39cb06ede790937.html)、[上海市人民政府办公厅 · 《上海市关于加快人工智能驱动创新创业生态建设的实施意见》解读](https://www.shanghai.gov.cn/wzjd/20261223/341d97cee5394d2fa93bb7235572850a.html)
- 核查状态：已核实
- 影响对象：上海创业者、小型 AI 产品团队
- 重要性评分：7
- 可信度：高

- 发生了什么：上海市政府办公厅 12 月 23 日公开实施意见，支持以 AI 驱动经营的初创微型企业，文件称这类企业为 OPC。市区两级将依托 OPC 社区，通过市级平台发放词元补贴额度。官方解读明确，每家企业每月基础额度最高 5000 元，累计最高 5 万元。政策还提出支持社区工位登记，并组织企业与首批应用场景和订单对接。

- 为什么重要：模型调用补贴能减轻小团队做原型和试运营的支出。能否通过社区接触到首批客户和真实业务场景，将决定扶持能走多远。

### 4. OpenAI 升级金融版 ChatGPT，加入自然语言公司筛选

- 来源：OpenAI
- 链接：[OpenAI · The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra](https://openai.com/index/chatgpt-financial-services-updates/)
- 核查状态：已核实
- 影响对象：金融从业者、企业 AI 产品团队
- 重要性评分：7
- 可信度：高

- 发生了什么：OpenAI 在标注美国当地 12 月 22 日的公告中，为金融版 ChatGPT 接入 GPT‑6.3 Astra，加入自然语言公司筛选并改进金融文档搜索。同时接入 LSEG I/B/E/S 的市场一致预期数据和 Grata Intelligence 的非上市公司数据。更新面向银行、资管机构和投资公司等金融机构，现有 ChatGPT Enterprise 客户可通过客户团队申请开通。

- 为什么重要：研究人员可以在同一界面筛公司、查财报，再把实际业绩与市场预期对照。金融助手的实用性也因此更依赖数据覆盖和出处是否便于追溯。

## 持续关注

- **特朗普就 AI 芯片出口案提出更窄的限制范围**

路透报道，特朗普于美国当地 12 月 23 日凌晨表示，建议限制英伟达 Blackwell 及未来顶级芯片对华销售，同时允许其他芯片继续出售。是否签署国会通过的法案仍待明确。

核查状态：已核实；可信度：高

关注白宫是否宣布签署或否决 S. 6088，以及后续官方文件如何界定受限芯片和远程算力。

## 对普通人的影响

- 人形机器人练习洗碗的最新进展发生在研究设施，真实家庭里的稳定性还得靠更多场景验证。

## 对学习者 / 开发者的影响

- 对分类、工具选择或视觉定位这类输出明确的任务，商汤开放权重让开发者可以把这一步放在本地运行。

## 对创业者的影响

- 上海的扶持覆盖模型调用和场景对接。对已经找到垂直需求的小团队，首批试用客户尤其值得关注。

- 金融版 ChatGPT 把公司筛选、数据授权和原文检索做进同一工作流，这些是垂直 AI 产品可以具体比较的能力。

## 我的判断

今天最值得留意的是 AI 开始接手更多有明确输入和结果的工作。商汤把输出收窄到分类和定位，OpenAI 把金融推理接到实际数据源，Figure 则把实体训练从单机演示推进到可分组比较的机队实验。三者的价值最终都要在各自的使用场景里兑现，尤其要看结果出了差错时，团队能否迅速找到原因并纠正。

## 来源链接

1. [商汤 SenseNova · SenseNova-Decision-4B 模型卡](https://huggingface.co/sensenova/SenseNova-Decision-4B)
2. [IT之家 · 商汤发布 SenseNova Decision 4B 轻量级开源全模态决策与定位模型](https://www.ithome.com/1/046/560.htm)
3. [Figure · Introducing The Loop: Real-World Reinforcement Learning at Fleet Scale](https://www.figure.ai/news/introducing-the-loop-real-world-reinforcement-learning-at-fleet-scale)
4. [TechRadar · Figure AI has 400 robots loading dishwashers and none of them are doing it well...yet](https://www.techradar.com/science/robotics/figure-ai-has-400-robots-loading-dishwashers-and-none-of-them-are-doing-it-well-yet)
5. [上海市人民政府办公厅 · 上海市关于加快人工智能驱动创新创业生态建设的实施意见](https://www.shanghai.gov.cn/nw12344/20261223/57b7e1f7214842e1b39cb06ede790937.html)
6. [上海市人民政府办公厅 · 《上海市关于加快人工智能驱动创新创业生态建设的实施意见》解读](https://www.shanghai.gov.cn/wzjd/20261223/341d97cee5394d2fa93bb7235572850a.html)
7. [OpenAI · The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra](https://openai.com/index/chatgpt-financial-services-updates/)
8. [Reuters，经 Investing.com 刊载 · Trump says, ‘We’ll see’ when asked if he will sign AI chips export control bill](https://www.investing.com/news/stock-market-news/trump-says-well-see-when-asked-if-he-will-sign-ai-chips-export-control-bill-5101530)
9. [美国政府出版局 · S. 6088 (ENR) — Export Controls Modernization Act of 2026](https://www.govinfo.gov/app/details/BILLS-119s6088enr)

## 核查说明

本期核对截至北京时间 2026 年 12 月 24 日 08:40。Figure 与 OpenAI 的官方原文均标注美国当地 12 月 22 日，按跨时区的 48 小时规则补录。商汤 Hugging Face 模型卡标注 12 月 23 日，GitHub 仓库记为 12 月 22 日，正文采用模型卡日期，具体首发时刻未确认。上海政策按政府网页的公开日期计入。昨日英特尔线索未查到新的正式订单确认。
