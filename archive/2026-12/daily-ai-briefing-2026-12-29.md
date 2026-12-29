# 每日 AI 要闻

日期：2026-12-29
新闻窗口：12月28日 08:40 — 12月29日 08:40（北京时间）

## 先说结论

- OpenAI 为 Codex Cloud 加入 iPhone 和 iPad 应用实时预览，符合条件的付费用户可以在手机上边描述需求边试用原型。

- 蚂蚁 inclusionAI 开放 Duo v1.2 权重，生成的角色可以边听边说，并根据用户的画面作答。

- 原力灵机开放约 50 亿参数的机器人模型 DM1-Flash，把任务推理和动作生成放进同一个模型。

## 今日最值得关注的 3 件事

本期经核查选入 3 条主新闻。

### 1. Codex Cloud 上线 iPhone 和 iPad 应用实时预览

- 来源：OpenAI 帮助中心、9to5Mac、IT之家
- 链接：[OpenAI 帮助中心 · Using Codex Cloud](https://help.openai.com/en/articles/20001545-using-codex-cloud)、[9to5Mac · Codex Cloud lets you preview iPhone apps without a Mac](https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/)、[IT之家 · OpenAI 为 Codex Cloud 新增 iPhone 应用实时预览](https://www.ithome.com/1/048/818.htm)
- 核查状态：已核实
- 影响对象：产品人、独立开发者、编程学习者
- 重要性评分：8
- 可信度：高

- 发生了什么：北京时间 12 月 29 日凌晨，OpenAI 为 Codex Cloud 增加了 iPhone 和 iPad 应用实时预览。拥有 Codex Cloud 访问权限的 ChatGPT Plus、Pro 和 Business 用户，可以用自然语言描述应用，在对话旁操作预览，再让 Codex 修改。手机端通过私有链接在浏览器里打开，支持部分 SwiftUI 功能，预览无需配置 Xcode。

- 为什么重要：产品人可以在手机上直接试点按和页面跳转，更早发现交互问题。现阶段的使用范围是浏览器原型，原生功能仍需在真机环境验证。

### 2. 蚂蚁开放 Duo v1.2 权重，生成角色能边听边说

- 来源：蚂蚁 inclusionAI、Hugging Face · inclusionAI
- 链接：[蚂蚁 inclusionAI · Duo: A Reciprocal World Model for Full-Duplex Interaction](https://github.com/inclusionAI/Duo)、[Hugging Face · inclusionAI · Duo-1.2-causal-base](https://huggingface.co/inclusionAI/Duo-1.2-causal-base)、[Hugging Face · inclusionAI · Duo-1.2-distill-quant](https://huggingface.co/inclusionAI/Duo-1.2-distill-quant)
- 核查状态：已核实
- 影响对象：多模态开发者、实时交互产品团队
- 重要性评分：8
- 可信度：高

- 发生了什么：蚂蚁 inclusionAI 在 12 月 28 日的发布条目下列出 Duo v1.2 的基础、蒸馏和量化权重，模型页已可访问。Duo 让生成角色一边接收用户的声音和画面，一边生成自己的语音与视频。团队称新版改善了接话时机和画面问答，并展示了同一次三小时会话的画面样本。基础权重采用 MiniMax H3 社区许可证。

- 为什么重要：视频客服和口语陪练可以用这套权重试验更自然的打断与接话。官方给出的流式配置需要八张 NVIDIA GPU，部署成本仍是产品能否落地的关键。

### 3. 原力灵机开放约 50 亿参数的机器人模型 DM1-Flash

- 来源：原力灵机 Dexmal、Hugging Face · Dexmal
- 链接：[原力灵机 Dexmal · OpenDM 官方仓库与发布记录](https://github.com/dexmal/opendm)、[Hugging Face · Dexmal · DM1-Flash 模型卡](https://huggingface.co/Dexmal/DM1-Flash)
- 核查状态：已核实
- 影响对象：机器人开发者、具身智能产品团队
- 重要性评分：7
- 可信度：高

- 发生了什么：原力灵机在 12 月 28 日的官方发布记录中宣布推出 DM1-Flash，并以 Apache 2.0 开放权重。这个约 50 亿参数的模型基于 Qwen3.5-4B，把视觉、语言指令和机器人动作接在一起，提供显式推理与低延迟两种模式。官方同步公布了 vLLM-Omni 的单 GPU 推理支持，模型卡列出了团队在指定真机与仿真任务上的自测结果。

- 为什么重要：机器人团队有了一个可下载、可修改的模型，可以在同一套系统里权衡多步推理和动作延迟。换用不同机械臂时，仍需验证动作接口和实际任务表现。

## 持续关注

- **摩尔线程披露拟发布 MTT S6000 与配套算力产品**

摩尔线程拟在 MUSA 开发者大会发布面向云端大模型训练和推理的 MTT S6000。新品尚处客户对接阶段，十万卡级集群方案仍待商业验证。

核查状态：已核实；可信度：高

关注大会披露的显存与互联规格、软件适配范围，以及客户交付时间。

## 对普通人的影响

- 做一个 iPhone 应用原型的门槛降低了，有对应订阅的用户可以直接在手机上试用并提出修改。

## 对学习者 / 开发者的影响

- Codex Cloud 预览适合走查 SwiftUI 界面和基本交互，涉及设备能力的功能仍需回到真机验证。

- Duo v1.2 和 DM1-Flash 提供了可下载权重，前者的流式算力需求、后者的机器人动作接口直接决定接入成本。

## 对创业者的影响

- 移动应用可以更早拿可操作原型和用户讨论。实时数字人与机器人项目则需要把推理资源、响应延迟和现场接入计入交付成本。

## 我的判断

今天三条主新闻的共同变化，是模型输出开始进入可以即时试用的循环。手机原型可以点开再改，视频角色需要听懂插话，机器人要根据画面决定下一步动作。手机原型已经有明确的自助入口，后两类产品能否从演示走向日常使用，更取决于持续运行成本，以及遇到意外输入时能否稳住。

## 来源链接

1. [OpenAI 帮助中心 · Using Codex Cloud](https://help.openai.com/en/articles/20001545-using-codex-cloud)
2. [9to5Mac · Codex Cloud lets you preview iPhone apps without a Mac](https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/)
3. [IT之家 · OpenAI 为 Codex Cloud 新增 iPhone 应用实时预览](https://www.ithome.com/1/048/818.htm)
4. [蚂蚁 inclusionAI · Duo: A Reciprocal World Model for Full-Duplex Interaction](https://github.com/inclusionAI/Duo)
5. [Hugging Face · inclusionAI · Duo-1.2-causal-base](https://huggingface.co/inclusionAI/Duo-1.2-causal-base)
6. [Hugging Face · inclusionAI · Duo-1.2-distill-quant](https://huggingface.co/inclusionAI/Duo-1.2-distill-quant)
7. [原力灵机 Dexmal · OpenDM 官方仓库与发布记录](https://github.com/dexmal/opendm)
8. [Hugging Face · Dexmal · DM1-Flash 模型卡](https://huggingface.co/Dexmal/DM1-Flash)
9. [摩尔线程 · 巨潮资讯 · 关于发布新产品的自愿性披露公告](https://static.cninfo.com.cn/finalpage/2026-12-29/1225752532.PDF#page=1)
10. [证券时报·人民财讯 · 摩尔线程：拟发布新产品 尚未形成销售收入](https://www.stcn.com/article/detail/4399081.html)

## 核查说明

按北京时间 2026 年 12 月 28 日 08:40 至 29 日 08:40 核对。Codex 的上线时间由媒体报道交叉印证，功能范围核对了官方帮助页。Duo 与 DM1-Flash 的官方发布记录仅标 12 月 28 日，未公开具体时分。摩尔线程公告落款为 12 月 29 日，证券时报已于 28 日 21:31 报道披露内容。截稿前未查到智元 NORA 的实质新进展。
