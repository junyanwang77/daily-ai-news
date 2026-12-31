# 每日 AI 要闻

日期：2026-12-31
新闻窗口：12月30日 08:40 — 12月31日 08:40（北京时间）

## 先说结论

- 谷歌披露两款 Gemini 4 模型的代码副本被盗。路透社随后报道，Anthropic 同期也遇到入侵尝试。

- 阿里千问上线图像生成与编辑模型 Qwen-Image-3.5，并推出实时对话、语音合成和语音识别三款音频模型。

- SK 海力士拟以 65.3 亿欧元向 ASML 采购深紫外光刻设备，计划在 2028 年底前分批接收。

## 今日最值得关注的 4 件事

本期经核查选入 4 条主新闻。

### 1. 谷歌披露两款 Gemini 4 模型的代码副本被盗

- 来源：Google、Alphabet / SEC、Reuters（Investing.com 刊载）
- 链接：[Google · Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)、[Alphabet / SEC · Form 8-K — Material Cybersecurity Incidents](https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm)、[Reuters（Investing.com 刊载） · Exclusive-Anthropic saw unsuccessful hacking attempts around same time as Google AI breach, source says](https://www.investing.com/news/stock-market-news/exclusiveanthropic-saw-unsuccessful-hacking-attempts-around-same-time-as-google-ai-breach-source-says-5107714)
- 核查状态：部分核实
- 影响对象：AI 开发者、企业安全团队、产品负责人
- 重要性评分：9
- 可信度：高

- 发生了什么：谷歌于美国当地时间 12 月 29 日披露，12 月 24 日至 25 日有人侵入一套独立的云测试环境，取得已公开提供的 Gemini 4 Hydrogen 和 Carbon 两款模型部分版本的代码副本。谷歌已阻断访问，称暂未发现模型遭篡改或客户、用户及训练数据被未授权访问。披露未说明被复制的内容是否包含模型权重。

路透社 12 月 30 日援引一名知情人士报道称，Anthropic 在相近时间阻止了类似入侵尝试，暂未发现资产被盗。路透社未能确认两起事件是否由同一方所为。

- 为什么重要：测试环境也可能存放最有价值的模型资产。即使线上服务正常运行，研发环节的代码外流仍可能造成独立的知识产权损失。

### 2. 千问发布 Qwen-Image-3.5，一次可用十张参考图

- 来源：千问 AI 平台、IT之家
- 链接：[千问 AI 平台 · Qwen-Image-3.5 模型功能、定价与 API](https://www.qianwenai.com/models/qwen-image-3.5)、[IT之家 · 阿里千问发布 Qwen-Image-3.5 模型](https://www.ithome.com/1/049/815.htm)
- 核查状态：已核实
- 影响对象：设计师、内容团队、图像应用开发者
- 重要性评分：8
- 可信度：高

- 发生了什么：阿里千问 12 月 30 日发布 Qwen-Image-3.5，并在千问 AI 平台上线 API。模型把文生图、图生图和多轮编辑放进同一套接口，单次最多接受 10 张参考图，可直接输出带透明通道的图像。千问称，模型在连续编辑超过 100 轮时仍可保留未修改区域的细节。平台列出的 1K 图像生成价为每张 0.08 元，参考图输入另按每张 0.05 元计费。

- 为什么重要：商品图和广告素材经常要反复换背景、改文案、保留商品细节。局部编辑和透明输出能减少重做与抠图，让生成的图片更容易接进现有制作流程。

### 3. 阿里云上线 Qwen-Audio-4，语音对话中可更新后台任务

- 来源：阿里云百炼、阿里云帮助中心
- 链接：[阿里云百炼 · 模型上架与更新](https://docs.bailian.console.aliyun.com/zh/model-studio/newly-released-models)、[阿里云帮助中心 · Qwen-Audio-Live API 参考](https://help.aliyun.com/zh/model-studio/qwen-audio-live-api-reference)
- 核查状态：已核实
- 影响对象：语音应用开发者、客服与硬件产品团队
- 重要性评分：8
- 可信度：高

- 发生了什么：阿里云百炼 12 月 30 日上架 Qwen-Audio-4 的实时对话、语音合成和语音识别三款模型。实时版 Live 由前台语音模型维持对话，把复杂任务交给后台推理模型。用户可在任务执行时继续说话并补充条件，应用可通过 API 更新任务、查询进度或取消任务。语音识别版还支持按说话人分段并返回时间信息。

- 为什么重要：语音助手查询订单或安排日程时，用户可以接着补一句、改条件或叫停。这让语音界面更适合处理需要来回确认的事情。

### 4. SK 海力士拟斥资 65.3 亿欧元采购 ASML 深紫外光刻设备

- 来源：Reuters（MarketScreener 刊载）、韩联社、IT之家
- 链接：[Reuters（MarketScreener 刊载） · South Korea's SK Hynix to acquire DUV scanners from ASML for $6.9 billion](https://ca.marketscreener.com/news/south-korea-s-sk-hynix-to-acquire-duv-scanners-from-asml-for-6-9-billion-ce7959d8df8cf727)、[韩联社 · SK하이닉스, ASML과 9.3조 규모 DUV 노광장비 구매 계약](https://www.yna.co.kr/view/AKR20261230154200003)、[IT之家 · SK 海力士拟斥资 65.3 亿欧元向 ASML 采购 DUV 光刻机](https://m.ithome.com/html/1049822.htm)
- 核查状态：部分核实
- 影响对象：芯片与算力从业者、关注 AI 基础设施的读者
- 重要性评分：8
- 可信度：高

- 发生了什么：SK 海力士 12 月 30 日披露，计划以 65.3 亿欧元向 ASML 采购用于存储芯片生产的深紫外光刻设备。金额包含设备、安装和改造费用，设备预计在两年内分批交付，最后一批计划于 2028 年底前到货。公司称，提前采购是为了配合中长期生产计划。

- 为什么重要：这笔采购把存储厂商对中长期需求的判断落实到了设备排期上。AI 加速器所需的高带宽内存也依赖上游 DRAM 制造，实际新增供给仍取决于设备到厂、安装和产线爬坡。

## 对普通人的影响

- 做海报、商品图或社媒素材时，千问的新图像模型可以在同一张图上反复修改，并直接导出透明背景素材。

## 对学习者 / 开发者的影响

- Qwen-Audio-4-Live 为语音应用提供了后台任务的进度查询、更新和取消接口，用户临时改口时，应用有明确的方式处理正在执行的任务。

## 对创业者的影响

- 按张采购图像 API 时，参考图和生成图都可能计费。多参考图、反复修改的商业场景，成本应按最终交付一张可用素材来算。

## 我的判断

今天最值得留意的是，模型开始接手过去容易卡住流程的那几步。改一句文案可以继续沿用原图，语音任务执行到一半也能补充条件。把这些能力做成产品，要看一次修改能保住多少已有成果，以及团队能否保护支撑这些功能的代码和测试环境。

## 来源链接

1. [Google · Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)
2. [Alphabet / SEC · Form 8-K — Material Cybersecurity Incidents](https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm)
3. [Reuters（Investing.com 刊载） · Exclusive-Anthropic saw unsuccessful hacking attempts around same time as Google AI breach, source says](https://www.investing.com/news/stock-market-news/exclusiveanthropic-saw-unsuccessful-hacking-attempts-around-same-time-as-google-ai-breach-source-says-5107714)
4. [千问 AI 平台 · Qwen-Image-3.5 模型功能、定价与 API](https://www.qianwenai.com/models/qwen-image-3.5)
5. [IT之家 · 阿里千问发布 Qwen-Image-3.5 模型](https://www.ithome.com/1/049/815.htm)
6. [阿里云百炼 · 模型上架与更新](https://docs.bailian.console.aliyun.com/zh/model-studio/newly-released-models)
7. [阿里云帮助中心 · Qwen-Audio-Live API 参考](https://help.aliyun.com/zh/model-studio/qwen-audio-live-api-reference)
8. [Reuters（MarketScreener 刊载） · South Korea's SK Hynix to acquire DUV scanners from ASML for $6.9 billion](https://ca.marketscreener.com/news/south-korea-s-sk-hynix-to-acquire-duv-scanners-from-asml-for-6-9-billion-ce7959d8df8cf727)
9. [韩联社 · SK하이닉스, ASML과 9.3조 규모 DUV 노광장비 구매 계약](https://www.yna.co.kr/view/AKR20261230154200003)
10. [IT之家 · SK 海力士拟斥资 65.3 亿欧元向 ASML 采购 DUV 光刻机](https://m.ithome.com/html/1049822.htm)

## 核查说明

按北京时间 2026 年 12 月 30 日 08:40 至 31 日 08:40 筛选。谷歌 12 月 29 日的官方披露按 48 小时例外补录，并纳入窗口内的路透社后续报道。已打开千问模型页、阿里云 API 文档、谷歌博客和 Alphabet 监管申报。Anthropic 部分来自路透社匿名信源。韩国 DART 公告原文未能读取，采购条款由路透社、韩联社及 IT之家交叉核对。
