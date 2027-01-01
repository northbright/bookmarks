# AI

## Articles
* [AI、模型、Agent 与智能体——从能力到系统形态的一次性讲清](https://zhuanlan.zhihu.com/p/2001280618865116711)
* [Hermes、Codex、Claude Code、OpenClaw 深度对比：四大终端 AI Agent 完整选型指南](https://segmentfault.com/a/1190000047758441)
* [继OpenClaw养虾爆火后](https://baijiahao.baidu.com/s?id=1866964379132575190)
* [OpenAI 工程师教你指导 AI 智能体：开发复杂项目用“五步法”逐步推进](https://m.ithome.com/html/1042569.htm)
  * 推荐的一套使用智能体开发复杂项目的流程，其中认为最好的办法是“分五步走”。
    * 写一份详细的需求说明书，让模型向你提问，厘清需求。
    * 用 HTML 制作交互式原型，涵盖核心操作流程、界面设计等内容，反复调整直至满意。
    * 把上述背景信息交给智能体，拆分任务，逐项开发。
    * 视需要继续调整。
    * 如果最后发现偏离预期太远，就推倒重来，用上从中获得的新信息。
* [曝字节跳动前AI负责人吴永辉即将离职，理由为「个人原因」，为何选择在此时离职？可能将由谁接替他>的职位？](https://www.zhihu.com/question/2119545259558564985)
* [2027，当 AI 再快十倍，我想聊聊普通人应该做什么？](https://www.bilibili.com/video/BV1oB2xzNESk)
  * 遇到要做的东西，问一下自己: 下一代AI出来后，它是更值钱还是更不值钱？
    * 提示词，AI课程 -> 不值钱
    * 信的客户，你踩过的坑，练出来的眼光 -> 值钱（每天给他们留点时间）
    * 工业时代，体力被机器取代。AI 时代，智利又被 AI 取代。人剩下的最值钱的只有“信任”
* [2026年，国产大模型经历了什么？](https://www.bilibili.com/video/BV1rk2CzxEEZ)

## 本地部署
* [花1000亿Token雇神替我打工365天后……](https://www.bilibili.com/video/BV1WTUrz8E1i/)
  * UP 写了一个网页键盘驱动网站：<https://letmedrive.cn/>
  * 开源了 [SymHost · 个人 AI 系统开源套件](https://github.com/Mukicheung/SymHost)
  * 04:31 提到 Google 高级工程师 Philipp Schmid 的[博客](https://www.philschmid.de/superhuman-bash) 写到把 agent harness 包装外围都删掉(90%)，只保留 bash 和看图工具。干活准确率保持一致，Token 使用量少了一半。
  * Dalwin: 确实是，玩 AI 最重要的就是搭建脱离模型能力的舒适圈生态，也就是各种本地的软件小工具、小脚本
* [Mac Studio + MiniMax H3 + AI Agent 搭建视频制作工坊：我在睡觉，AI 在通宵拍片！](https://www.bilibili.com/video/BV1z3UjzSEbo)
  * Up 最后开源了 3 个 Agent Skill 和工具
    * [mv-video-production](https://github.com/tanjishengwu001/mv-video-production)
      * 用歌曲或对白音轨加参考图制作 MV、音乐短剧和对白剧集
    * [explainer-video-production](https://github.com/tanjishengwu001/explainer-video-production)
      * 科普短片制作
    * [mac-ai-kit](https://github.com/tanjishengwu001/mac-ai-kit)
      * Mac AI Kit · 本地 AI 创作工坊: 面向 Apple Silicon Mac：安装本地 AI 工具、管理模型、诊断环境，并按需管理服务。
* [2026本地大模型横评：13款开源模型，4000元丐版硬件本地部署实战！Qwen3.6、Gemma 4、Ornith 1.0 全部上场！](https://www.bilibili.com/video/BV1emKb6sE93)
  * 本地部署的最大弱点：速度。单张V100很慢，双卡普通在50 tokens/s
  * 本地部署的原因：隐私(敏感数据，不上传，满足合规要求），安全(断网也能使用，适合不能随便连外网的场景)，成本（一次性投入，后续只花电费）
  * 本地部署最适合场景：内部文档和图文资料的处理
  * 模型量化
    * 模型权重通常会以 16 位格式（2 Bytes）保存
    * 例如 12B 参数的模型，仅仅权重本身占用 22.4GB 显存。12B = 120亿参数，120 亿 x 2 Bytes = 22.4GB（大部分家用硬件无法运行）
    * 所有有量化算法：把模型权重压缩到 8 位， 6 位，4 位，甚至 1 位。让原本跑不动的模型也能塞进显存。
    * 但是压的太低，模型能力会掉的很快。大部分用的是常见的 GGUF 量化格式。使用 Q4 和 Q6 2 个量化级别。低于 4 位不推荐，能力损失太大。与其继续压缩，不如换更小的模型。
    * 上下文窗口对复杂工程非常重要。至少需要256K上下文才能真正把能力发挥出来。
    * MTP(Multi-Token Pridiction): 是一种大模型推理加速机制。先用小模型猜测多个 Tokens，再用大模型验证。踩坑。MTP减少窜行生成次数，但是双 V100 分层加载会增加 GPU 通信。对于35B来说，通信成本超过了 MTP 提速收益。反而降速。
    * 最大上下文和硬件的关系。不使用 KV-Cache 量化，虽然能省下显存，但是也会降低能力。要想不降速不降精度的拉满上下文，只能增加显存（使用大显存的显卡）。
    * 无限循环的原因：量化过低，MoE 容易中招(单次激活只有约 3B），特定长任务配合无限循环的模糊提示词和上下文。解决方法：换掉易循环提示次，硬件升级上更高精度的量化
* [Meta 突然放大招！Muse Glimmer 1.5 深夜发布，30B 参数击败 Qwen4？本地部署实测来了！| 零度解说](https://www.bilibili.com/video/BV131Ufz4EZV)
  * 使用 [Locmodel](https://locmodel.com/)部署工具。可以支持视觉模型分别加载。
  * 叮当爱嫣媛: 部署跑了，实际不如 qwen4 35b fp8
    * 这两方面应该都不如，我是跑了 10 个编程项目的感受
    * AI阿鲁巴: 这个muse模型最被低估。前端不是它的强项，但是其他方面（除了知识库）几乎吊打125b以下模型。底子极其扎实。可以看一下我最近的视频，有和qwen4对比视频，另外早上还会发布一个新的，和法国95bnano，qwen4，qwen3.8flash的直接对比。我总结一下，除非新的qwen4 27b能够一鸣惊人，直接干到astra的level，不然muse这款模型就是本地部署的dense模型新神。
  * Alex青帝: 硬件5090 32g满血，qwen3.8 27B q6，本来是给花钱的api打小工的，但是qwen的的思维反刍太狠了，开thinking两轮对话跑完100k上下文直接撑爆，一个中等任务等输出我最多等了一个小时还在思考！关闭thing思维链后，不思考了开始反复调工具，直接调用了一百多次工具（我受不了关了），而测试问题仅仅是本电脑有没有装Office。后来打开think看里面全是wait also wait hmm but、一直在各种思维反刍，我反复调整了执行sop（系统提示词），调整温度、调整各种参数，根本没用。下载了glimmer1.5 q5 你猜怎么着，他妈的开256K上下文占的显存比qwen100k还小，速度狂奔，我又改回最早的严格审核版执行sop（qwen因为反刍我换了宽松的sop提示词），跑起来飞快，指令正确，和deepV4.1flash 1214的api居然体感差不多！草了，之所以没升级qwen4是因为和ollama有个什么不兼容，而且看各种案例说qwen4思维反刍更严重，反正我是吹爆glimmer了

* [2026年本地AI TOP10评选 (1~5名)](https://www.bilibili.com/video/BV1yXSMzkEQ5)
  * Diffusion 类候选
    * Qwen-image-2.1
    * LTX-2.x
    * Krea2: UP 本人用的最多，后训练配合 LoRA 很好达成一些非常出色的写实的图片
    * Ideogram-4.6: 可以进行深度一致性编辑
    * FLiTo: 苹果出品。只需要几秒可以生成高质量 3D 模型
  * 模型Top 1: Qwen3.8-Flash-Next
    * 相比同时出Qwen3.8-27B, 它智力大大提升，跑的更快
    * 突破性的最佳模型
  * 软件Top 1: Strata
    * VRAM -> 系统内存 -> NVME SSD，三级分层调度。终结”显存装不下=没法玩“
    * 端侧跑 MoE 模型的老大，但是跑稠密模型不一定厉害
  * 年度技术：异构推理（VRAM -> 系统内存 -> NVMD SSD）
    * 端侧的异构推理真正实用化，让研究了 1 年的27B稠密模型的优化适配变了毫无意义。
    * 异构推理的大行其道，不用买 400G 显存，可以买 12G 显存3060 + 256G DDR3，可以跑的动数百B的大模型。三个月前都很难想象。
* [统一内存是本地部署大型MoE模型的版本答案？](https://www.bilibili.com/video/BV1otY26LE8w)
  * Mac Studio M3 Ultra 512G
    * 统一内存大
    * 算力弱。FP32(单精度）: 28TFLOPS = FP16（半精度）: 28TFLOPS。半精度很慢，没有翻倍。
    * Prefill 很慢: 1471tk/s。吐字块，吞字慢。
  * Mac Studio M5 Ultra 256G
    * FP32: 35TFLOPS, FP16 计算速度暴增: 140TFLOPS。和单精度相比翻了4倍。比 DGX-SPARK 强。
    * Prefill 暴涨: 5000tk/s
    * 辅助计算单元(ANE NPU): 80TOPS 
    * MoE 模型和稠密模型不一样，参数量一定会越做越大 DeepSeek V5 Flash 参数量起步可能到600B。尽可能买大的内存。 
    * 未来的趋势是统一内存
  * Prot0s5: 萌新小白，请问搞个macbookpro的48g或者64g版本地部署合适吗？感觉现在趋势是可用模型统一内存占用量越来越小了。64g也许对我处理个人文档、决策，总结记录生活，再在agent跑项目的时候给云端模型打打下手就够用了。再大的设备一方面太贵，另一方面感觉缺少笔记本这种移动属性就不够了。目前考虑就算未来有需要，那就再搞个设备专门留家里跑模型。
    * UP: 如果只是为了AI需求加到48G和64G都不推荐了，没有任何意义。你只有至少加到96G以上，才能通过Qwen3.8-Flash-Next这个级别的模型拉开和独立显卡的差距。否则用48G的Mac，去和高性能独立显卡拼27B，不是很明智
    * 稽术宅: 8行，速度可接受的高质量基准线是 27b q4和next的q4以上。27b速度不可用，next起码要m3 max以上，统一内存128g以上才有可用的可能性（但是剩下的内存可能也不算非常宽裕）。低于这个规格的入门一般甜点档位是64g，可以干很多东西，但是说实话35b-a3b智力不适合生产用途，会很难用。27b在该配置下的速度基本不可用，会非常慢。如果干活的话，可用统一内存128以上（不包含395，395可用显存就只有96g，说实话，同价位的ai max395我觉得不如用苹果的，如果是老于M2 max的，就需要额外考虑格式转换将默认发布的bf16推理格式转换为fp16才能达到满血，和m3max差距15%，不然和m3 max差距会有60%+）。N卡显存32g以上。
    * Prot0s5: 大佬最近出的splash怎么样呢?有点想纠结64G和128G的MacStudio M5Max
    * 稽术宅: 测不了，这个要M3系列以上的。27b等激活参数＞15B的模型不建议在Mac上跑，会很慢，工作不可用的程度，稍微复杂点的任务你要在那里慢慢的挂上等几个小时才能跑一轮，N卡跑下来可能就十几分钟的样子。就算tg快了pp也不会好到哪去(这样子需要读文件，找资料和做检索任务会很慢)。
      * Mac跑稠密模型不如同价位的N卡。但是同等价位下Mac跑MoE模型性价比是很高的。
      * 如果要选的话，你只能选m5 max128g(如果是二手机器，建议选m4max 128g以上，不过有条件尽量M5)，用oMLX跑 Qwen3.8 Flash Next。不要考虑64g，除非你只打算跑35A3b这种级别，或者能接受非常慢的速度，但是这种级别没有太大的实际意义。不如直接上4080s，如果玩视频生成模型的话，优先选n卡，显存最好24g以上。干活的跑27b建议32g以上显存。
      * mac跑视频模型一类的生态会慢很多，而且综合效率可能只有n卡的一半。最大的优点就是跑moe模型真的很好。也就是说要么你选择128g的m5max可能还算能用，但是我不保证哈，你可以做个参考，但是64g是真的不要选了，你要选64g的，真不如组一台n卡4080s 32g显存，内存64g以上。或者4090 48g的电脑。
      * 然后另外mac好处就是omlx生态基本上齐活了，SSD KV缓存还是做的比较好的，如果是多个子agent不同来源的API随便跑，掉KV缓存的情况不会很大，总体能做到比较好的缓存命中率，这一块也算省时间
      * 如果玩绘图/视频模型的话Drawthings可以用但是和n卡比还是慢很多。
  * 亚洲在线观看者: 订了个 M5 Ultra 256G，有必要上到 512 吗？还是 256G 已经够用了？
    * 登哥好: 大统一内存mac studio 还是要等下一代算力再翻倍才够看，这代权重是装下了，但是跑不快也没用
    * 我主要是考虑到更喜欢单独的设备，还有 macOS 配合agent、二手残值和性能，所以觉得 m5u更适合。只是目前生态相对差一些。但我觉得长久来看，优化应该也会慢慢变好的，不至于差 DGX spark太多。
    * 环保卫视: 考虑二手残值你会非常失望，最后只留下最长那块价值就是大内存，MAC的算力太差，精度支持太差，跟优化没有关系，Amd的strix halo都比他强，要是未来允许升级CPU还有戏，否则没人要的，M6不上高端就是例子，M7据说会增强，那时候M7看M5就像现在M5看M2，唯一用处就是拆它的内存LOL,别只看宣传口径，这玩意看最短板不是看最长版，否则买别的早期卡就完事了，算力在特定条件下性价比拉满
    * IlllIIlIlIII: 就是ds 4还是4.1的区别吧。4.1要512内存，推理慢一点，但是可能prefill比4快一点
    * bili_18635813896: 不要给予太大期望，跟买codingplan 、API token完全不具备可比性。除非你有极高的保密需求
    * -冷吟閑酔: 96G统一内存跑8bit: Qwen-3.6-Unsensored(MLX-8bit)勉强，多轮推理就爆内存推理卡死[笑哭]，要是128G就好了
    * SPOTLITE: 96G可以跑QwenFlash Q4一点问题都没有
    * SPOTLITE: 你可以去理解下这个Ngram的回落机制，Q4的QwenFlash常驻显存的部分也就不到70G
  * 通通唱不上去: 求问up，家里有个空闲M4 Max 36G mac studio, 可以用来干点啥和AI相关的事？27B低精度？感谢解答
    * 跑个35B A3B(MoE)的模型吧，放弃27B(稠密），这个对M5之前的机器太苛刻了
  * 铁腕铁腕阿童木: [【深度】M5 Ultra AI性能测试：性能翻四倍，又一台“理财神器”？](https://www.bilibili.com/video/BV1aPhi6NEmT)。这位UP主的实测说明M5U比M3U确实提升巨大，但还是不堪大用，等M7U吧。由于Mac电脑的受众更小，导致苹果的AI生态甚至还不如AMD的。
  * ramlife: 请教下up，如果只用于编程，那么是 moe 更好？还是稠密 27b 更好呢？
    * 看规模，35B A3B肯定打不过27B，但200B A10B则不好说了（同代模型的话）

* [【深度】M5 Ultra AI性能测试：性能翻四倍，又一台“理财神器”？](https://www.bilibili.com/video/BV1aPhi6NEmT)
  * 蓝冰幽火: MTPLX, unwire 香港实测：Qwen 3.8 27B Q8 80.3 tok/s, Qwen 3.8 Flash-Next Q4 114 tok/s, 这种速度非常可玩
  * 张量方糖: 本来还想买，看了qwen3.8-27b 4bit的性能之后，真是没有3 个V100 32GB的速度快啊。差很多。价钱也差很多只能说是
    * TRIPFZ: 主要是它是一个稠密模型。这个稠密模型跑起来太难了。而且没有人用 Mac 对它做过优化。￼M5 Ultra 出了，估计等个十几天应该就有专门为 M5 Ultra 优化的千问 3.8，27B 了。
  * 百合猫咪: 对个人来说花11w多买个8+256的在本地部署一个V41flash之类的非旗舰模型划算吗[思考]还是说更多的为了解决数据隐私的问题或者兼顾理财？ 从省token费用的角度来看貌似很难回本
    * 樱笋和蝉: 靠省token的方式的话极难回本，开并发然后卖api倒是可以加快回本速度，但是256G内存开并发有点难了说实话
    * 刘子瑶641-swylll: 如果你有核动力需求的话，还是值的[笑哭]但实际上很多人一个月花不完50块钱dsv4flash
    * 三息: 可以查下现在 m3ultra 二手价格，对比下首发价就知道了。根本就没折旧，反而在升值。其实可以当成理财产品来买，跑大模型推理算白送的
    * 生物科代表Intern: 最多V4 flash，4.1很大的你想多了
    * 不会扫码: 省token方面肯定回不了本，目前个人看来就两点比较强。1 是为了运行无审查版的本地大模型。2 为了防止隐私泄露。如果没有这两点需求，根本没必要去研究部署本地大模型。

## Harness(Agent)
* [为什么 2026 年真正重要的是 Harness Engineering？](https://mp.weixin.qq.com/s/RwWfknFIFvJPIdsJMgeNiQ)
* [DeepSeek-V4.1-Flash-1017 应该搭配 哪个 Agent？ ？](https://www.zhihu.com/question/2095136056333096242)

#### OpenClaw
* Articles
  * [OpenClaw 凉了吗？我们和它的核心开发者聊了聊](https://baijiahao.baidu.com/s?id=1865492701930414645)
  * [[Bug] Webchat avatar endpoint /avatar/{agentId} returns 404 even with valid IDENTITY.md avatar #38439(看zhuSilence的回答：大小在2M以内才可以显示)](https://github.com/openclaw/openclaw/issues/38439)
  * [Awesome OpenClaw 最佳用例合集（中文版）](https://github.com/AlexAnys/awesome-openclaw-usecases-zh)
* Setup
  * [OpenClaw的安装与配置详细教程（Windows11+WSL2+Deepseek）](https://zhuanlan.zhihu.com/p/2008182925712183676)
  * [OpenClaw WSL 安装指南](https://github.com/spoto-team/openclaw-wsl-guide/tree/main)
    * [OpenClaw 国内 API 配置指南](https://github.com/spoto-team/openclaw-minimax-guide)
    * [Ubuntu 虚拟机安装 OpenClaw 完整流程](https://github.com/spoto-team/openclaw-ubuntu-guide)
  * [OpenClaw保姆级教程：带你免费调用Qwen3.5，小白也能懂！(ollama)](https://www.bilibili.com/video/BV19CZeBPEfa)
  * [OpenClaw 用 npm 全局安装总失败，明明 Git 和 Node 都装好了，到底卡在哪一步？](https://wenku.csdn.net/answer/59vsevto4tyo)
  * [[Bug]: Open claw installation fails on npm: ! npm install failed for openclaw@latest #23861](https://github.com/openclaw/openclaw/issues/23861)
* Models
  * MiniMax
    * * [在 OpenClaw（原 Clawdbot）中配置 MiniMax M2.5 模型](https://platform.minimaxi.com/docs/coding-plan/openclaw)
    * [Openclaw+Minimax使用体验指南](https://blog.csdn.net/weixin_45970022/article/details/158650269)
    * [OpenClaw大模型切换踩坑指南：从Kimi2.5到MiniMax2.1的配置经验分享](https://zhuanlan.zhihu.com/p/2004167342167434258)
    * [Openclaw+Minimax使用体验指南](https://blog.csdn.net/weixin_45970022/article/details/158650269)
    * [配置国产大模型：通义千问 / 智谱 GLM / Moonshot 接入指南](https://clawcn.net/guides/domestic-models)
    * [MiniMax又又来吃龙虾肉了！OpenClaw真·一键部署，还有上万专家智能体等你差遣](https://zhuanlan.zhihu.com/p/2010135021806195410)
    * [超详细教程：打通OpenClaw与Discord，用MiniMax 2.1打造你的超级AI助手](https://cloud.tencent.com/developer/article/2626781)
    * [MiniMax 与 OpenClaw 更搭：为什么这对组合才是国内玩家的最优解](https://zhuanlan.zhihu.com/p/2005947884269499490)
* Channel
  * 飞书
    * [飞书](https://docs.openclaw.ai/zh-CN/channels/feishu)
    * [Clawdbot 对接飞书详细教程 手把手搭建你的专属 AI 助手](https://blog.csdn.net/qq_31470439/article/details/157502232)
    * [一文完全搞懂OpenClaw（Clawdbot）附飞书对接教程！](https://www.feishu.cn/content/article/7602519239445974205)
    * [OpenClaw飞书官方插件使用指南（公开版）](https://bytedance.larkoffice.com/docx/MFK7dDFLFoVlOGxWCv5cTXKmnMh)
    * [OpenClaw 完整安装与配置文档（包含Minimax/deepseek模型接入、飞书机器人接入）](https://zhuanlan.zhihu.com/p/2012898191738156487)
    * [飞书 AI 助手](https://github.com/AlexAnys/awesome-openclaw-usecases-zh/blob/main/usecases/cn-feishu-ai-assistant.md)
    * [飞书官方插件安装指南](https://github.com/AlexAnys/openclaw-feishu/blob/main/docs/feishu-official-plugin.md)
  * [OpenClaw 里 TAVILY_API_KEY 明明写在 ~/.bashrc，为什么还是失效？一次完整排查与修复](https://blog.csdn.net/weixin_41736460/article/details/158769952)
* Security
  * [赶快避坑！新版龙虾变傻了？](https://www.bilibili.com/video/BV1ATPQz5EMT)
  * [局域网访问 OpenClaw 配置指南](https://blog.csdn.net/liuzi511/article/details/158928391)
  * [OpenClaw 完全部署指南：从入门到安全加固](https://zhuanlan.zhihu.com/p/2004187601276540473)
  * [别等被盗了才后悔：AI 项目必做的 API Key 安全配置，10 分钟搞定](https://zhuanlan.zhihu.com/p/2012152136667002644)
  * [Keep your API keys safe in OpenClaw: A guide to secrets](https://lumadock.com/tutorials/openclaw-secrets-management)
  * [API Key Management and Secret Rotation for Openclaw](https://www.openclawsetuppro.com/learn/openclaw-api-key-management)
* Browser
  * [OpenClaw浏览器在Linux中的配置指南](https://juejin.cn/post/7615932190786748470)

#### Codex
* [全网最全！40分钟全面掌握Codex～【附完整文档】](https://www.bilibili.com/video/BV1Nd596vEyU)
  * 评论
    * 灵灵铃: 搭配CCX+CC SWITCH可以接入DEEPSEEK，B站有教程
    * RPMD: 目前ai工具淘汰非常快，普通人没必要额外学第三方的各种工具，认准大模型公司自家的工具就
行，从openai公司推出的codex桌面端就能看出来，它的能力越来越强，也越来越适合小白使用，完全没必要>搞年初时兴起的小龙虾爱马仕。目前最好用的agent和大模型搭配就是claude code+opus或者codex+gpt。你要
是没海外购买的渠道，就用cc switch换成国产模型或者使用中转站。
* [codex增强教程 对话丢失？装不了插件？想接deepseek？一个视频讲清楚](https://www.bilibili.com/video/BV1y17C6GEQX)
* [CCSwitch重大更新！Codex终于支持任意大模型，DeepSeek实测真香！ 保姆级教程](https://www.bilibili.com/video/BV1fSVU6gEXY)
* [不用代充、不买虚拟卡！用自己的国内银行卡订上 ChatGPT Plus｜解锁 codex claude 保姆级教程!!!](https://www.bilibili.com/video/BV1HeCazHEeK/)
* [如何看待2026年12月15日，ChatGPT的聊天模式和codex正式合并？](https://www.zhihu.com/question/2116101745856222039)

#### OpenCode
* [OpenCode 超级详细入门指南，打造你的高效 AI 编程助手](https://zhuanlan.zhihu.com/p/1991988522329085820)
* [Codex + Opencode Go + DeepSeek V4.1 Flash：瞪不完，根本瞪不完（附配置方法和脚本）](https://zhuanlan.zhihu.com/p/2099479735017460949)
  * 知乎用户VWi0R7: 直接给 codex 上 ccswitch 不用正那么多事儿了
  * systemX1: OpenCode go的速度比官方的慢多了

#### WorkBuddy
* [WorkBuddy最值得推荐的15个技能（10月最新版）](https://zhuanlan.zhihu.com/p/2092585426334790716)
* [workbuddy 70元月套餐和opencode go套餐哪个划算？](https://www.zhihu.com/question/2066190043098756713)

## Model
* [13 条咒语挖掘 GPT-4 最大潜力，Github 万星 AI 导师火了，网友：隔行再也不隔山了](https://m.ithome.com/html/699834.htm)

#### DeepSeek
* [告别ChatGPT，本地免费部署DeepSeek？（自测可用）](https://zhuanlan.zhihu.com/p/20999187883)
* [如何在本地部署DeepSeek-R1模型？](https://www.zhihu.com/question/10630134422)
* [如何在本地部署DeepSeek-R1模型？(Teenage的回答，注意看评论)](https://www.zhihu.com/question/10630134422/answer/89392959502)
* [如何在本地部署DeepSeek-R1模型？(qin meng的回答)](https://www.zhihu.com/question/10630134422/answer/89324504716)
* [DeepSeek 大肥鱼省钱秘籍：六大 Harness 平台性价比终极横评！](https://www.bilibili.com/video/BV1rv2TzsE4Q)
* [Deepseek做视频便宜5倍，能打吗？](https://www.bilibili.com/video/BV1aFn46SEvh)
  * 使用模型做 HTML 动画的提示词的案例
    * 做一个15秒的小动画（1080p):一只橘猫想跳上桌子够鱼,两次失败，第三次成功。表情要有变化。
    * 在当前目录写一个自包含的 index.html。
    * 不联网，不实用外部资源。字体使用系统自带字体。
    * 所有画面元素都用代码绘制(HTML/CSS/SVG/Canvas/WebGL均可)
    * 不使用AI生图或者外部图片素材。
    * 动画由Javascript按时间驱动，打开页面即从0秒开始播放，总长15秒。
    * 页面里提供全局函数window.seek(秒),调用后画面立刻呈现该时间点的状态（用于逐帧导出视频，动画状态只能由时间决定，不要用随机数，或者使用固定种子）
  * 3D 场景的提示词案例
    * 用Three.js做1个15秒的3D镜头(1080p):一座中式小院从空地上一点点搭起来，镜头绕一圈，最后天黑亮灯。
    * 交付要求：自包含index.html，全部用代码画，按时间驱动，提供windows.seek(秒)
    * 当前目录已经放好 Three.js r184，用./three.module.js相对路径引入，不要从网上加载

#### GPT
* [全网最完整的GPT-6.3Astra视频高级用法合集！](https://www.bilibili.com/video/BV1ZyStzSEPm)
* [一条视频学会GPT-6.3Astra全部办公用法！](https://www.bilibili.com/video/BV1G72Fz9EgB)
* [同样用GPT-6.3 Astra建模，为什么差距这么大？【附Skill】](https://www.bilibili.com/video/BV1wA2mzzErw)
  * V2 流程
    * 先敲定一个想法，或者有一张想做的场景图片(e.g. 站在站台上，看点车从海上驶来)
    * 使用本地的 Krea2 或者其他模型生成出概念图（先看机位，光线，留白）
    * 将概念图交给 GPT-6.3 进行场景制作(概念图/构图方向 -> blender/实际输出）
  * V2 完成后场比较廉价感
    * 不能让 GPT-6.3 听模糊的描述，自己闷头改。这样花钱不讨好。
    * 目情况是 6.3 不知道画面中缺少什么?是什么导致这种廉价和虚假感
    * 解决：直接给 6.3 一张可以照抄的参考图。把更真实换成一张看得见的目标图。让它自己去对比缺少了什么。
    * 参考图可以用 Qwen Image 2.1 基于原来简陋的图生成一张（V2/输入底图 -> QWen Image 2.1/重绘参考）
    * 6.3 在有了参考图后，blender 重绘就效果好了很多
    * 怎么做出来的呢？问 GPT 你是怎么让画面从 V2 变成 V3 的？是什么部分让这张图相比 V2 看起来更真实?它回答：从中提取了几个关键区别（e.g. 车窗要有厚度和层次）
    * V2 是在制作一个看起来像电车的模型(V2/外形近似）
    * V3 则是按照真实电车的制造方式,材料属性，使用状态和摄影逻辑去制作的场景（V3/按结构制作）
    * V3 的制作中 GPT 查找了日本江之电的真实车厢照片。概念图告诉GPT画面应该多好看，而实拍照片告诉GPT这些东西应该怎么构造。比如车窗包含了很多结构。这就是为什么 V2 即使增加贴图仍然像一个粗糙模型，因为它缺少结构信息。V3 补上中尺度细节。AI很容易犯的错误：直接从大尺度跳到微尺度。
    * 这个流程值得保留：现有渲染 -> 重绘参考 -> 回到三维

#### 千问(Qwen)
* [这个开源模型，拯救了我失去AI的焦虑 | Qwen4-35B-A3B深度使用报告](https://www.bilibili.com/video/BV19pSFzcEkM)

## Sub2API
* [自建 API 中转站：告别模型造假和跑路，Sub2Api 一站搞定](https://1opc.ai/article/731/openclaw-api-sub2api-cloudflare-docker-codex-claud)
* [小白自建中转站，应该选什么项目？一篇讲清 CPA、NewAPI 和 sub2api](https://zhuanlan.zhihu.com/p/2025962117715477263)

## 生成图片
* [【Mac使用Z-Image生图教程】Draw Things配置方法与真实测试效果 Mac 下如何使用 Z-Image-Turbo？从安装到生图的完整教程](https://blog.csdn.net/weixin_41961749/article/details/155818077)
* [千问生图 Qwen image 在 Mac平台 Draw Things软件使用参数分享 | 本地能跑吗？快不快？](https://www.bilibili.com/video/BV1WMvwzEEDC)
* [更优秀的换脸方案，更好的扩图选择！Flux.2 klein draw things实现方法](https://www.bilibili.com/video/BV1iA6iBtE6q)

## Skills
* [建议收藏！OpenClaw一定要装的10个技能！](https://www.bilibili.com/video/BV1NGPWzTEtb)
* [OpenClaw小龙虾技能包大全｜最新整理版：100+必装技能、安装命令与用法（持续更新）](https://blog.axiaoxin.com/post/openclaw-skills/)
* [OpenClaw Skills 去哪找？我常用的 6 个渠道与实用命令](https://silenceper.com/article/2026-03-10-where-to-find-openclaw-skills/)
* [find-skills 深度测评：Claude Code 生态第一的 Skill，让你的工具搜索效率提升10倍](https://zhuanlan.zhihu.com/p/2015169769431639857)
* [OpenClaw Skills 安装指南：四种方法详解](https://blog.csdn.net/qq_39329902/article/details/158805774)
* [openclaw问题解决，Rate limit exceeded Error: Rate limit exceeded](https://blog.51cto.com/u_15304255/14503709)
* [安装登录ClawHub并给OpenClaw接入skills](https://cloud.tencent.com/developer/article/2634137)
* Frontend
  * [一个 Skill 文件，彻底解决 AI 写前端”又丑又土”的问题](https://zhuanlan.zhihu.com/p/2003753772518753567)

## Text to Image(文生图)
#### Articles
* [在 Mac 上训练一个「专属角色」：用本地 FLUX + LoRA 让 AI 每次都画出同一个人](https://blog.mushroom.cv/blog/train-character-lora-local-flux-mac/)
* [出图效率倍增！47个高质量 Stable Diffusion 常用模型推荐](https://zhuanlan.zhihu.com/p/633779052)

#### Draw Things
* [Draw Things 教程：Mac 免费 AI 生图与模型推荐](https://www.heyuan110.com/zh/posts/ai/2026-02-15-draw-things-ultimate-guide/)
