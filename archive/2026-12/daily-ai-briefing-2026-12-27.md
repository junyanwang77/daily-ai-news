# 每日 AI 要闻

日期：2026-12-27
新闻窗口：12月26日 08:40 — 12月27日 08:40（北京时间）

## 先说结论

- Qwen Code 0.32.0 上线，网页版可查看多个智能体的任务进度、负责人和阻塞项。

- Kimi K3.2 Flash 新增 OpenRouter 自助 API，月之暗面自有平台仍需联系销售。

- vLLM 0.36.0 把 Qwen4 混合专家模型的部署支持扩展到 NVIDIA、AMD 和英特尔平台。

## 今日最值得关注的 3 件事

本期经核查选入 3 条主新闻。

### 1. Qwen Code 0.32.0 增加多智能体任务面板

- 来源：Qwen Code 官方 GitHub
- 链接：[Qwen Code 官方 GitHub · Release v0.32.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0)、[Qwen Code 官方 GitHub · Qwen Code Desktop v0.32.0](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.32.0)
- 核查状态：已核实
- 影响对象：开发者、研发团队
- 重要性评分：7
- 可信度：高

- 发生了什么：12 月 26 日，Qwen Code 发布命令行与桌面端 0.32.0。网页版新增会话内的智能体团队面板，创建团队后可查看任务进度、负责人和阻塞项。服务端也改为直接从已安装的目录运行技能，保留相对路径导入、权限和钩子的正常行为。这是一项破坏性变更，依赖旧版逐轮复制行为的集成需要适配。

- 为什么重要：多个智能体并行工作时，任务面板把分工和卡点放到同一处，开发者可以直接看出哪一步需要接手。

### 2. Kimi K3.2 Flash 开放 OpenRouter 自助调用

- 来源：OpenRouter、月之暗面
- 链接：[OpenRouter · Kimi K3.2 Flash — API Pricing & Benchmarks](https://openrouter.ai/moonshotai/kimi-k3.2-flash)、[月之暗面 · Kimi API 开放平台模型推理价格说明](https://platform.kimi.com/docs/pricing/chat)
- 核查状态：已核实
- 影响对象：开发者、AI 产品团队
- 重要性评分：8
- 可信度：高

- 发生了什么：OpenRouter 的模型页将 Kimi K3.2 Flash 的上线日期标为 12 月 25 日。开发者现在可以用 OpenRouter 的 API 密钥调用，由月之暗面提供推理服务。价格为每百万词元输入 0.30 美元、输出 1.20 美元，支持约 105 万词元上下文和图像、视频输入。月之暗面的自有 API 文档仍指向销售渠道。OpenRouter 路由始终开启推理，视频须以 Base64 数据提交。

- 为什么重要：已经接入 OpenRouter 的团队可以直接把这款模型用到文档抽取或视频理解原型里，省去单独开通模型厂商账号和接口的等待。

### 3. vLLM 0.36.0 扩大 Qwen4 的跨硬件部署支持

- 来源：vLLM 官方 GitHub、PyPI
- 链接：[vLLM 官方 GitHub · Release v0.36.0](https://github.com/vllm-project/vllm/releases/tag/v0.36.0)、[PyPI · vLLM 0.36.0 发布与安装包](https://pypi.org/project/vllm/0.36.0/)、[PyPI · vLLM 0.36.0 安装包上传时间](https://pypi.org/pypi/vllm/0.36.0/json)
- 核查状态：已核实
- 影响对象：推理基础设施与模型部署团队
- 重要性评分：8
- 可信度：高

- 发生了什么：vLLM 0.36.0 于 12 月 25 日发布，PyPI 安装包于北京时间当天 18 时许上传。新版为 Qwen4 混合专家模型增加了 NVIDIA、AMD ROCm 和英特尔 XPU 支持，并在 NVIDIA Hopper 上加入原生 FP8 键值缓存注意力。项目方报告，针对 GLM-5.3-Flash 的专用解码路径在 Hopper 上把端到端吞吐提高了 11.8% 至 12.0%。

- 为什么重要：拥有不同厂商加速卡的团队可以用同一套推理引擎部署 Qwen4，减少为硬件差异维护多套服务的工作。

## 持续关注

- **软银据报暂缓 SB Energy 上市**

12 月 25 日，彭博据知情人士报道，软银暂缓旗下 SB Energy 上市计划。SB Energy 负责开发 OpenAI 在俄亥俄州的数据中心园区，并向媒体表示首期仍以 2028 年投运为目标。SEC 公开记录仍列有 11 月提交的修订招股书。

核查状态：部分核实；可信度：中

关注 SB Energy 是否更新或撤回上市申请，以及俄亥俄州首期工程融资何时落实。

## 对普通人的影响

- 用 AI 协作写代码时，网页版的任务面板让人能看到不同智能体分别在做什么、卡在哪里。

## 对学习者 / 开发者的影响

- 接入 OpenRouter 版 Kimi K3.2 Flash 时，视频上传需走 Base64，采样参数也要遵循该模型的接口限制。

- 在多种加速卡上部署 Qwen4 的团队，可以用 vLLM 0.36.0 统一服务框架，并按硬件选择对应的安装包。

## 对创业者的影响

- OpenRouter 的自助接入让产品团队能更快验证低价多模态方案，模型厂商直连的采购条件仍需单独确认。

## 我的判断

今天的变化集中在模型怎么用起来。Kimi 多了一条自助接入路线，vLLM 让同一模型能跑在更多硬件上，Qwen Code 则让智能体的分工更容易追踪。对产品团队来说，这些改动分别缩短了接入、部署和人工接手的距离，价值会直接体现在日常工作里。

## 来源链接

1. [Qwen Code 官方 GitHub · Release v0.32.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0)
2. [Qwen Code 官方 GitHub · Qwen Code Desktop v0.32.0](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.32.0)
3. [OpenRouter · Kimi K3.2 Flash — API Pricing & Benchmarks](https://openrouter.ai/moonshotai/kimi-k3.2-flash)
4. [月之暗面 · Kimi API 开放平台模型推理价格说明](https://platform.kimi.com/docs/pricing/chat)
5. [vLLM 官方 GitHub · Release v0.36.0](https://github.com/vllm-project/vllm/releases/tag/v0.36.0)
6. [PyPI · vLLM 0.36.0 发布与安装包](https://pypi.org/project/vllm/0.36.0/)
7. [PyPI · vLLM 0.36.0 安装包上传时间](https://pypi.org/pypi/vllm/0.36.0/json)
8. [美国证券交易委员会 · SB Energy 第三次修订招股书](https://www.sec.gov/Archives/edgar/data/2133037/000162828026075026/sbenergy-sx1a3.htm)

## 核查说明

以北京时间 2026 年 12 月 27 日 08:40 为截点。Qwen Code 落在 24 小时窗口内。Kimi 的新 API 渠道、vLLM 版本和 SB Energy 线索按 48 小时规则补录，均保留了原始发布日期。已核对官方发布页、API 文档和 SEC 文件。SB Energy 暂缓上市的说法见 The Next Web 对彭博的转述，彭博原文未能打开。
