# 每日 AI 要闻

日期：2026-12-25
新闻窗口：12月24日 08:40 — 12月25日 08:40（北京时间）

## 先说结论

- 特朗普明确表示将签署先进芯片出口管制法案，昨日的跟踪线索升级为主新闻。截至截稿，正式签署仍待确认。

- 智谱公开 GLM-5.4 的两套权重，团队可以自行部署这款此前已通过托管服务提供的旗舰模型。

- OpenAI 开始向付费用户逐步开放项目音频生成，潞晨科技则披露了在昇腾上完成世界模型训练和闭环仿真评测的结果。

## 今日最值得关注的 4 件事

本期经核查选入 4 条主新闻。

### 1. ChatGPT Work 和 Codex 向付费用户逐步开放立体声音频生成

- 来源：OpenAI 帮助中心、OpenAI 开发者社区
- 链接：[OpenAI 帮助中心 · ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)、[OpenAI 开发者社区 · Sound generation in ChatGPT and Codex](https://community.openai.com/t/sound-generation-in-chatgpt-and-codex/1447015)、[OpenAI 帮助中心 · Generating sound in ChatGPT and Codex](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex)
- 核查状态：已核实
- 影响对象：产品人、创作者、游戏开发者
- 重要性评分：7
- 可信度：高

- 发生了什么：OpenAI 在 12 月 23 日的更新日志中宣布，ChatGPT 的 Work 模式和 Codex 可以根据文字描述为项目生成并叠加立体声音效、环境声、器乐配乐和合成语音。开发者社区于 12 月 24 日发布了功能公告，展示了按画面事件安排声音的用法。功能向网页端和桌面端的付费用户逐步开放，ChatGPT 端需要在 Work 中开启较高推理档位，API 暂未开放。

- 为什么重要：做游戏或视频原型时，创作者可以在同一个项目里试声音和画面的配合，省去寻找临时素材再手动对齐的步骤。需要批量生成音频的应用目前还无法通过 API 接入。

### 2. 特朗普明确表示将签署先进芯片出口管制法案

- 来源：CBS News、Axios、中国外交部
- 链接：[CBS News · Trump says he will sign export controls bill into law](https://www.cbsnews.com/news/trump-says-he-will-sign-export-controls-bill-into-law/)、[Axios · Trump says he will sign bill cracking down on chip exports](https://www.axios.com/2026/12/24/trump-chip-export-control-veto-nvidia)、[中国外交部 · 2026年12月24日外交部发言人郭嘉昆主持例行记者会](https://www.mfa.gov.cn/wjdt_674879/fyrbt_674889/202612/t20261224_12085866.shtml)
- 核查状态：已核实
- 影响对象：AI 创业者、芯片与云计算从业者
- 重要性评分：9
- 可信度：高

- 发生了什么：美国当地时间 12 月 24 日，特朗普在接受 NBC News 电话采访时明确表示会签署国会已通过的《出口管制现代化法案》，随后在海湖庄园向记者重申了这一决定。法案将收紧先进 AI 芯片出口，并加强国会对美国商务部出口许可决定的监督。中国外交部同日表示，若法案落地实施，中方将采取反制措施。截至北京时间 25 日 08:40，正式签署仍待确认。

- 为什么重要：签署表态让新增限制落地的可能性上升。对采购先进加速卡的中国团队和相关云服务商，接下来直接影响供货的是生效时间、受限型号和许可执行。

### 3. 智谱公开 GLM-5.4 权重，提供 MXFP8 和 BF16 两版

- 来源：智谱 Hugging Face、vLLM
- 链接：[智谱 Hugging Face · GLM-5.4 模型卡](https://huggingface.co/zai-org/GLM-5.4)、[智谱 Hugging Face · GLM-5.4 权重仓库提交记录](https://huggingface.co/zai-org/GLM-5.4/commits/main)、[智谱 Hugging Face · GLM-5.4-BF16 模型卡](https://huggingface.co/zai-org/GLM-5.4-BF16)、[vLLM · GLM-5.4 on vLLM: Day-0 Support for Large Looped Model](https://vllm.ai/blog/2026-12-23-glm54-day0)
- 核查状态：已核实
- 影响对象：模型开发者、企业 AI 平台团队
- 重要性评分：8
- 可信度：高

- 发生了什么：智谱于 12 月 23 日在 Hugging Face 公开旗舰模型 GLM-5.4 的 MXFP8 和 BF16 权重。这次开放的是此前已通过托管服务提供的模型，按 48 小时规则补录。vLLM 给出的规格是总参数约 7,540 亿，每个词元激活约 320 亿，支持约 100 万词元上下文。模型会复用解码器中间 28 层的权重，逐词元执行两遍。

- 为什么重要：有多卡基础设施的团队可以把模型部署在自己控制的环境里。循环层减少了同等执行深度所需存储的权重，第二遍计算仍会占用推理资源，自托管的成本也要把这部分算进去。

### 4. 潞晨科技披露昇腾世界模型训练与仿真评测结果

- 来源：IT之家、Colossal-AI GitHub
- 链接：[IT之家 · 华为计算：潞晨科技 Colossal-AI 基于昇腾打通世界模型训练到评测全链路](https://m.ithome.com/html/1047237.htm)、[Colossal-AI GitHub · Colossal-AI README：Cosmos3 World Model on Ascend NPU & CUDA](https://github.com/hpcaitech/ColossalAI/blob/main/README.md)
- 核查状态：部分核实
- 影响对象：具身智能团队、训练基础设施开发者
- 重要性评分：7
- 可信度：中

- 发生了什么：据 IT 之家 12 月 24 日援引华为计算公告，潞晨科技用 Colossal-AI 在 6 台服务器、共 48 张昇腾加速卡上训练 Cosmos3-Edge，并在 RoboLab 中做了闭环仿真评测。项目官方仓库确认了 48 卡训练配置。潞晨在同一训练配方下测得端到端算效为所选海外平台官方框架的 1.48 倍，并按测试时的市场租赁价估算，单样本算力成本约低 65%。

- 为什么重要：机器人团队能看到一条从国产集群训练走到仿真评测的具体路径。算效和成本数字来自项目方所选的对照配置，能否迁移到其他模型以及真实机器人任务，还有待验证。

## 对普通人的影响

- 已获得音频生成功能的付费用户做视频、动画或游戏原型时，可以在 ChatGPT Work 或 Codex 里用文字描述音效及其出现时机。

## 对学习者 / 开发者的影响

- GLM-5.4 有了可下载权重和 vLLM 适配，具备多卡条件的团队可以自行部署，并自行决定数据和推理服务放在哪里。

- Colossal-AI 的 48 卡训练配置为评估昇腾上的世界模型微调提供了一个具体参照，仿真结果也给出了可对照的任务表现。

## 对创业者的影响

- 先进芯片法案的签署预期更明确了，依赖进口加速卡或海外云算力的团队，仍需等具体型号和许可细则才能判断采购影响。

- 项目音频生成可以缩短创意原型的制作周期，目前的开放范围适合人工参与的项目流程，批量接入仍取决于 API 开放。

## 我的判断

今天最值得留意的是，AI 能力开放以后，谁能真正用起来，仍由交付条件决定。智谱把部署选择交给了有多卡资源的团队，潞晨给具身智能团队补上了一条国产算力路径，OpenAI 则把音频先交到创作者手里。与此同时，先进芯片的采购边界还在变化。判断这些进展能带来多少价值，得看它们能否进入团队已经在用的那套工具和基础设施。

## 来源链接

1. [OpenAI 帮助中心 · ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
2. [OpenAI 开发者社区 · Sound generation in ChatGPT and Codex](https://community.openai.com/t/sound-generation-in-chatgpt-and-codex/1447015)
3. [OpenAI 帮助中心 · Generating sound in ChatGPT and Codex](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex)
4. [CBS News · Trump says he will sign export controls bill into law](https://www.cbsnews.com/news/trump-says-he-will-sign-export-controls-bill-into-law/)
5. [Axios · Trump says he will sign bill cracking down on chip exports](https://www.axios.com/2026/12/24/trump-chip-export-control-veto-nvidia)
6. [中国外交部 · 2026年12月24日外交部发言人郭嘉昆主持例行记者会](https://www.mfa.gov.cn/wjdt_674879/fyrbt_674889/202612/t20261224_12085866.shtml)
7. [智谱 Hugging Face · GLM-5.4 模型卡](https://huggingface.co/zai-org/GLM-5.4)
8. [智谱 Hugging Face · GLM-5.4 权重仓库提交记录](https://huggingface.co/zai-org/GLM-5.4/commits/main)
9. [智谱 Hugging Face · GLM-5.4-BF16 模型卡](https://huggingface.co/zai-org/GLM-5.4-BF16)
10. [vLLM · GLM-5.4 on vLLM: Day-0 Support for Large Looped Model](https://vllm.ai/blog/2026-12-23-glm54-day0)
11. [IT之家 · 华为计算：潞晨科技 Colossal-AI 基于昇腾打通世界模型训练到评测全链路](https://m.ithome.com/html/1047237.htm)
12. [Colossal-AI GitHub · Colossal-AI README：Cosmos3 World Model on Ascend NPU & CUDA](https://github.com/hpcaitech/ColossalAI/blob/main/README.md)

## 核查说明

截稿时间为北京时间 2026 年 12 月 25 日 08:40。智谱权重按 48 小时规则补录，保留仓库的 12 月 23 日日期。OpenAI 更新日志标注 12 月 23 日，开发者公告标注 12 月 24 日。特朗普表态由 CBS News 和 Axios 交叉核对，中方立场查阅了外交部原文，NBC 采访原页无法打开。潞晨训练配置查阅了官方仓库，算效和成本数据来自 IT 之家转述的公司口径。
