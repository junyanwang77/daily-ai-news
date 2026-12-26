# 每日 AI 要闻

日期：2026-12-26
新闻窗口：12月25日 08:40 — 12月26日 08:40（北京时间）

## 先说结论

- 蚂蚁 inclusionAI 开放 Ling-3.3-flash 权重，支持在百万词元上下文中处理文字、图片和视频。

- 日本选定 Sakana AI 承担面向机器人等实体设备的 AI 研发项目，计划从预训练做起，并让智能体参与模型研发。

- 阿姆斯特丹法院下令 Meta 在荷兰停售智能眼镜。印度则就前沿模型是否应在上线前接受强制安全评估征求意见。

## 今日最值得关注的 4 件事

本期经核查选入 4 条主新闻。

### 1. 蚂蚁开放 Ling-3.3-flash 权重，支持百万词元多模态输入

- 来源：蚂蚁 inclusionAI、Hugging Face
- 链接：[蚂蚁 inclusionAI · Ling-3.3-flash 官方模型卡](https://huggingface.co/inclusionAI/Ling-3.3-flash)、[Hugging Face · Ling-3.3-flash 仓库提交记录](https://huggingface.co/inclusionAI/Ling-3.3-flash/commits/main)
- 核查状态：已核实
- 影响对象：模型部署团队、开发者
- 重要性评分：8
- 可信度：高

- 发生了什么：蚂蚁 inclusionAI 在 12 月 24 日将 Ling-3.3-flash 权重上传至 Hugging Face，25 日继续更新模型卡与部署说明。权重采用 MIT 许可证。模型支持文字、图片和视频输入，上下文最长 100 万词元，总参数 5600 亿，每个词元激活 250 亿参数。团队在模型卡中披露，新版在同一版本的 Artificial Analysis 智能指数上从前代的 30 分升至 41 分。

- 为什么重要：需要在自有环境里处理长文档、图表或视频的团队多了一个可部署的选择。官方百万词元配置示例使用 8 张 H200 或 B200，自托管仍有较高的显存和算力门槛。

### 2. 日本选定 Sakana AI 从头研发语言模型和世界模型

- 来源：日本新能源产业技术综合开发机构（NEDO）、Sakana AI
- 链接：[日本新能源产业技术综合开发机构（NEDO） · 面向物理 AI 的模型研发项目实施方公告](https://www.nedo.go.jp/koubo/CD3_100447.html)、[Sakana AI · 入选日本经济产业省与 NEDO 研发项目的公告](https://sakana.ai/nedo-sawara/)
- 核查状态：已核实
- 影响对象：机器人团队、AI 研究人员、创始人
- 重要性评分：8
- 可信度：高

- 发生了什么：12 月 25 日，日本 NEDO 公布评审结果，从五份申请中选定 Sakana AI，项目覆盖 2026 至 2028 财年。Sakana AI 计划从预训练开始开发两类模型，一类是供智能体使用的语言模型，另一类从真实世界数据学习物理行为。团队还会让智能体参与研发，先在中小模型上验证训练和评估方法，再逐步扩大规模。

- 为什么重要：日本把世界模型与 AI 辅助研发放进了同一个公共项目。项目能否缩短实验周期，以及小模型上验证的方法能否扩展到大模型，将决定这条路线能在多大程度上降低机器人模型的研发成本。

### 3. 阿姆斯特丹法院下令 Meta 在荷兰停售智能眼镜

- 来源：阿姆斯特丹地区法院
- 链接：[阿姆斯特丹地区法院 · Verkoop Meta-bril in Nederland verboden](https://www.rechtspraak.nl/organisatie-en-contact/organisatie/rechtbanken/rechtbank-amsterdam/nieuws/2026/12/verkoop-meta-bril-in-nederland-verboden)
- 核查状态：已核实
- 影响对象：智能硬件产品团队、消费者
- 重要性评分：8
- 可信度：高

- 发生了什么：阿姆斯特丹地区法院于当地时间 12 月 24 日公布临时裁决，要求 Meta 立即停止在荷兰销售相关智能眼镜，并停止处理眼镜录下的荷兰居民影像及将其用于 AI 训练。法院认为，设备对旁观者的隐私保护不足，Meta 也未说明处理相关个人数据的合法依据。若 Meta 自 2027 年 1 月 18 日起仍未遵守禁令，将面临每日 10 万欧元、累计最高 1000 万欧元的罚款。

- 为什么重要：戴眼镜的人可以同意产品条款，被拍到的人却可能根本不知道自己进入了镜头。法院把旁观者保护以及影像进入 AI 系统后的处理方式，都纳入了产品能否继续销售的判断。

### 4. 印度就前沿 AI 模型上线前强制安全评估征求意见

- 来源：印度电子和信息技术部（MeitY）、ThePrint
- 链接：[印度电子和信息技术部（MeitY） · Regulatory Framework for Artificial Intelligence in India](https://www.meity.gov.in/static/uploads/2026/12/39be1989d4b9e7bbf5232c02ea4886ee.pdf#page=1)、[ThePrint · Under MeitY’s proposed framework, AI models may face mandatory safety tests before India release](https://theprint.in/tech/under-meitys-proposed-framework-ai-models-may-face-mandatory-safety-tests-before-india-release/3135912/)
- 核查状态：已核实
- 影响对象：出海产品团队、模型提供商
- 重要性评分：7
- 可信度：高

- 发生了什么：印度电子和信息技术部于当地时间 12 月 24 日发布 AI 监管框架征求意见稿。草案询问，是否应按能力、规模、算力或覆盖范围设定门槛，要求通用或前沿模型在印度发布或部署前接受强制安全评估。它也征求如何在原始开发者与微调、改造或再分发模型的团队之间分配责任。相关要求仍处于公开征询阶段。

- 为什么重要：如果上线前评估进入正式规则，印度市场的发布安排就可能取决于模型能力和部署方式。使用第三方开放权重的团队，也可能因改造或再分发而承担相应义务。

## 持续关注

- **摩尔线程预热下一代训练 GPU 与桌面显卡**

IT之家 12 月 25 日报道，摩尔线程为 12 月 29 至 30 日的开发者大会发布了两张产品预热海报，分别指向大型模型训练与推理、桌面图形与端侧 AI 推理。报道将训练产品指向 S6000，并称其瞄准十万卡集群。

核查状态：部分核实；可信度：中

关注大会是否公布正式型号、显存配置、集群实测和交付时间。

## 对普通人的影响

- 智能眼镜的隐私问题也关系到路人。荷兰裁决同时约束了设备销售和 Meta 对相关录制影像的后续处理。

## 对学习者 / 开发者的影响

- Ling-3.3-flash 可用于自托管的长文档和视频分析，但部署预算要按完整权重和实际上下文长度估算，每词元激活参数量只反映其中一部分开销。

## 对创业者的影响

- 在印度提供前沿模型或基于此类模型做二次分发的团队，可能面临新的上市条件。草案中直接影响发布安排的是评估门槛，以及原始开发者和下游团队各自承担的义务。

## 我的判断

开放权重让更多团队可以把模型部署到自己的环境，Sakana 的项目则试图把 AI 带进模型研发本身。越往下走，决定产品能否落地的条件越具体。长视频能否在现有算力上跑得起，眼镜拍到的路人数据能否合法处理，以及模型进入新市场前要经过哪些评估，都会直接影响产品能做什么、在哪里推出。

## 来源链接

1. [蚂蚁 inclusionAI · Ling-3.3-flash 官方模型卡](https://huggingface.co/inclusionAI/Ling-3.3-flash)
2. [Hugging Face · Ling-3.3-flash 仓库提交记录](https://huggingface.co/inclusionAI/Ling-3.3-flash/commits/main)
3. [日本新能源产业技术综合开发机构（NEDO） · 面向物理 AI 的模型研发项目实施方公告](https://www.nedo.go.jp/koubo/CD3_100447.html)
4. [Sakana AI · 入选日本经济产业省与 NEDO 研发项目的公告](https://sakana.ai/nedo-sawara/)
5. [阿姆斯特丹地区法院 · Verkoop Meta-bril in Nederland verboden](https://www.rechtspraak.nl/organisatie-en-contact/organisatie/rechtbanken/rechtbank-amsterdam/nieuws/2026/12/verkoop-meta-bril-in-nederland-verboden)
6. [印度电子和信息技术部（MeitY） · Regulatory Framework for Artificial Intelligence in India](https://www.meity.gov.in/static/uploads/2026/12/39be1989d4b9e7bbf5232c02ea4886ee.pdf#page=1)
7. [ThePrint · Under MeitY’s proposed framework, AI models may face mandatory safety tests before India release](https://theprint.in/tech/under-meitys-proposed-framework-ai-models-may-face-mandatory-safety-tests-before-india-release/3135912/)
8. [IT之家 · 国内首款光追显卡来了！摩尔线程 MDC 2026 将发布下一代桌面 GPU](https://m.ithome.com/html/1047448.htm)

## 核查说明

本期对照近五天归档去重。Ling 权重上传、荷兰法院公告和印度征求意见稿均标注原始日期，按 48 小时规则补录。Ling 的首次公开可见时刻未能从仓库精确确定，评测数字沿用发布方口径。
