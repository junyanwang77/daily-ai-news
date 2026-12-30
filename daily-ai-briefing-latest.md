# 每日 AI 要闻

日期：2026-12-30
新闻窗口：12月29日 08:40 — 12月30日 08:40（北京时间）

## 先说结论

- 摩尔线程正式发布旗舰 GPU S6000 和 256 卡超节点，十万卡级集群方案仍待商业验证。

- OpenBMB 开放 MiniCPM-o 5.5 权重，开发者可以自行部署能边看、边听、边调用工具的模型。

- 腾讯「小元」上架安卓应用商店，韩国 Kakao 在 KakaoTalk 内启动 Hearts 的小范围测试。

- 美国众议院委员会宣布于 2027 年 2 月举行 AI 听证会，五家科技公司的首席执行官列入证人名单。

## 今日最值得关注的 4 件事

本期经核查选入 4 条主新闻。

### 1. 摩尔线程发布 S6000，推出十万卡级集群方案

- 来源：摩尔线程（新浪财经转载公司公告）、财新
- 链接：[摩尔线程（新浪财经转载公司公告） · 摩尔线程关于发布新产品的自愿性披露公告](https://money.finance.sina.com.cn/corp/view/vCB_AllBulletinDetail.php?id=12788744&stockid=688795)、[财新 · 摩尔线程发布旗舰GPU S6000 推出十万卡级算力集群方案](https://www.caixin.com/2026-12-29/102520082.html)
- 核查状态：已核实
- 影响对象：算力采购团队、基础设施工程师、模型公司
- 重要性评分：9
- 可信度：高

- 发生了什么：摩尔线程把此前预告的新品带到了 12 月 29 日的 MUSA 开发者大会。公司发布了面向大模型训练和推理的旗舰 GPU MTT S6000、配套服务器和支持 256 颗 GPU 高速互联的 C256 超节点，并推出以超节点为扩展单元的十万卡级「夸娥 3.0」集群方案。摩尔线程在会上称，S6000 的 AI 算力达到上一代 S5000 的 3 倍。按公司当日公告，新品仍在与客户进行技术对接和订单沟通，尚未形成销售收入，十万卡方案也有待商业化验证。

- 为什么重要：256 卡超节点让客户有了更具体的系统可评估。大模型训练能否从这个规模继续扩展，取决于跨节点通信、故障恢复和实际训练效率。

### 2. MiniCPM-o 5.5 开放权重，实时对话中可调用工具

- 来源：OpenBMB · GitHub、OpenBMB · Hugging Face
- 链接：[OpenBMB · GitHub · Open-source release of MiniCPM-o 5.5](https://github.com/OpenBMB/MiniCPM-o/pull/1182)、[OpenBMB · Hugging Face · MiniCPM-o 5.5 模型卡与权重](https://huggingface.co/openbmb/MiniCPM-o-5_5)、[OpenBMB · GitHub · MiniCPM-o 5.5 官方部署指南](https://github.com/OpenBMB/MiniCPM-o/blob/main/docs/minicpm_o5dot5_en.md)
- 核查状态：已核实
- 影响对象：语音与视频产品团队、模型部署开发者
- 重要性评分：8
- 可信度：高

- 发生了什么：OpenBMB 于 12 月 29 日以 Apache 2.0 许可开放 MiniCPM-o 5.5 的代码和权重，并公布了原精度 BF16 与多种量化版本的部署文档。这个混合专家模型总计约 350 亿参数，每个词元激活约 30 亿。它可以持续接收麦克风和摄像头输入，在说话的同时调用工具，用户中途插话时也能改变任务。

- 为什么重要：做语音助手或远程操作指导的团队，可以自行部署模型，在同一次交互里处理画面变化、用户插话和工具返回。完整部署的内存需求还取决于权重格式和推理引擎。

### 3. 腾讯「小元」上架安卓，Kakao 在聊天应用内测试 Hearts

- 来源：腾讯 · App Store、IT之家、Kakao、韩联社
- 链接：[腾讯 · App Store · 小元 - 你的个人AI](https://apps.apple.com/cn/app/%E5%B0%8F%E5%85%83-%E4%BD%A0%E7%9A%84%E4%B8%AA%E4%BA%BAai/id6826061699)、[IT之家 · 腾讯推出个人 AI 助手“小元”：一句话点外卖、叫车、订餐厅，已上架苹果 App Store 及安卓应用商店](https://m.ithome.com/html/1049362.htm)、[Kakao · Hearts 官方产品页](https://hearts.kakao.com/)、[韩联社 · Kakao 启动 AI 助手 Hearts 封闭测试，计划明年上半年正式推出](https://www.yna.co.kr/view/AKR20261229089500017?section=industry/technology-science)
- 核查状态：已核实
- 影响对象：消费产品团队、移动开发者、普通用户
- 重要性评分：7
- 可信度：高

- 发生了什么：腾讯元宝团队的独立助手「小元」12 月 25 日先上架苹果 App Store，29 日扩展到小米、华为、vivo 等安卓商店，使用仍需邀请码。它可帮用户点外卖、叫车，也能在获得授权后管理会议，下单和拨打电话前会请用户确认。同一天，韩国 Kakao 开始在 KakaoTalk 内向获选用户测试 Hearts。用户可以用语音或文字请它找聊天记录、发消息或转账，发消息和转账等操作同样设有确认步骤。

- 为什么重要：腾讯用独立应用串起生活服务，Kakao 把助手放进用户已有的聊天和支付流程。两种入口都在试同一件事：用户能否用一句话开始办事，又能在真正下单或转账前看清后果。

### 4. 美国众议院委员会定于明年 2 月向五位科技公司 CEO 问询 AI

- 来源：美国众议院能源与商业委员会民主党办公室、美联社
- 链接：[美国众议院能源与商业委员会民主党办公室 · Pallone Announces February 9 Hearing with AI CEOs](https://democrats-energycommerce.house.gov/media/press-releases/pallone-announces-february-9-hearing-ai-ceos)、[美联社 · AI leaders to testify before Congress as security fears grow](https://apnews.com/article/ai-congress-hearing-amodei-zuckerberg-altman-musk-democrats-b4fd384c4003a33f806ebacef25f53f0)
- 核查状态：已核实
- 影响对象：AI 公司创始人、政策与安全团队
- 重要性评分：8
- 可信度：高

- 发生了什么：美东时间 12 月 29 日，美国众议院能源与商业委员会候任主席弗兰克·帕隆宣布，委员会将于 2027 年 2 月 9 日举行 AI 听证会。官方证人名单包括 Anthropic 的达里奥·阿莫代伊、OpenAI 的萨姆·奥尔特曼、Google 和 Alphabet 的桑达尔·皮查伊、Meta 的马克·扎克伯格，以及 SpaceX 的埃隆·马斯克。帕隆表示，希望国会为 AI 制定可执行的规则，目前公布的是听证安排和证人名单。

- 为什么重要：几家主要模型开发商将在同一场公开听证会上回应国会议员。届时可以看到，哪些安全责任最有可能从企业自愿承诺进入联邦立法讨论。

## 持续关注

- **上海公布「模塑申城」新实施方案**

上海市政府办公厅 12 月 29 日公开方案，将重点领域智能体应用普及率达到 85%、推动 2 万台具身智能机器人进入实景应用、带动 AI 产业规模超过 8500 亿元列为 2028 年目标。

核查状态：已核实；可信度：高

关注各区何时开放首批试点场景，以及智能体应用普及率采用什么统计口径。

## 对普通人的影响

- 个人助手开始接手叫车、发消息和排会议等日常操作。本期两款产品都处于有限开放阶段，涉及下单或转账仍要用户确认。

## 对学习者 / 开发者的影响

- MiniCPM-o 5.5 的权重和部署文档已经公开，实时音视频应用可以把用户插话、画面变化和工具调用放在同一次交互中处理。

## 对创业者的影响

- 腾讯和 Kakao 展示了两条产品路径。独立助手要接通外部服务，内嵌助手可以借助现有的聊天、日程或支付入口。两者都要让用户在执行前看清将要发生什么。

## 我的判断

今天最值得看的是 AI 被交付给用户的方式。MiniCPM-o 把实时交互交给可自行部署的模型，腾讯和 Kakao 则把交互接到订单、消息和支付上。模型可以一边听一边办事，产品团队就得决定它在哪一步停下来等人确认。底层算力也在经历类似的验证，摩尔线程已经拿出了可评估的超节点，下一步要看客户能否把它稳定扩成训练集群。

## 来源链接

1. [摩尔线程（新浪财经转载公司公告） · 摩尔线程关于发布新产品的自愿性披露公告](https://money.finance.sina.com.cn/corp/view/vCB_AllBulletinDetail.php?id=12788744&stockid=688795)
2. [财新 · 摩尔线程发布旗舰GPU S6000 推出十万卡级算力集群方案](https://www.caixin.com/2026-12-29/102520082.html)
3. [OpenBMB · GitHub · Open-source release of MiniCPM-o 5.5](https://github.com/OpenBMB/MiniCPM-o/pull/1182)
4. [OpenBMB · Hugging Face · MiniCPM-o 5.5 模型卡与权重](https://huggingface.co/openbmb/MiniCPM-o-5_5)
5. [OpenBMB · GitHub · MiniCPM-o 5.5 官方部署指南](https://github.com/OpenBMB/MiniCPM-o/blob/main/docs/minicpm_o5dot5_en.md)
6. [腾讯 · App Store · 小元 - 你的个人AI](https://apps.apple.com/cn/app/%E5%B0%8F%E5%85%83-%E4%BD%A0%E7%9A%84%E4%B8%AA%E4%BA%BAai/id6826061699)
7. [IT之家 · 腾讯推出个人 AI 助手“小元”：一句话点外卖、叫车、订餐厅，已上架苹果 App Store 及安卓应用商店](https://m.ithome.com/html/1049362.htm)
8. [Kakao · Hearts 官方产品页](https://hearts.kakao.com/)
9. [韩联社 · Kakao 启动 AI 助手 Hearts 封闭测试，计划明年上半年正式推出](https://www.yna.co.kr/view/AKR20261229089500017?section=industry/technology-science)
10. [美国众议院能源与商业委员会民主党办公室 · Pallone Announces February 9 Hearing with AI CEOs](https://democrats-energycommerce.house.gov/media/press-releases/pallone-announces-february-9-hearing-ai-ceos)
11. [美联社 · AI leaders to testify before Congress as security fears grow](https://apnews.com/article/ai-congress-hearing-amodei-zuckerberg-altman-musk-democrats-b4fd384c4003a33f806ebacef25f53f0)
12. [上海市人民政府 · 上海市关于深入推进“模塑申城”加快智能经济发展的实施方案](https://www.shanghai.gov.cn/nw12344/20261229/05b8f85283d14f2388db7a39b6034ad9.html?siteId=1)

## 核查说明

本期覆盖北京时间 2026 年 12 月 29 日 08:40 至 30 日 08:40，逐条打开所列来源并按提供的近五天归档去重。合并报道了同日推进的两款个人助手。摩尔线程由昨日预告升级为大会正式发布。集群商业化状态取自公司公告，算力倍数来自发布会厂商口径。
