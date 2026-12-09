# Arxiv Daily Deep Report - 2026-12-09

**来源**: https://arxiv.org/list/eess.AS/recent
**篇数**: 6
---

## 1. A Lightweight Voice Activity Detection Model for Scene-Aware Cochlear Implant Processing

**作者**: Kashif Ali, Garima Verma, Géza Németh, Paul Oomen
**链接**: [2612.12977](https://arxiv.org/abs/2612.12977)
**分类**: Voice Activity Detection | **关键词**: Voice Activity Detection, Cochlear Implants, Knowledge Distillation, Lightweight Neural Networks, Scene-Aware Speech Processing

## 核心痛点
- CI 在噪声环境下性能显著下降，需要场景感知处理；商用 ASC（如 SCAN 2、AutoSense OS）以秒级窗口输出稳定场景标签，无法提供 10 ms hop/100 Hz 的逐帧语音/非语音判决。
- CI 外部声音处理器资源极紧：每模块约 1–4 KB 权重内存、远低于 1 MMACs/s，且要求严格因果、约一帧算法延迟；现有紧凑 VAD（WebRTC、Silero、MarbleNet、ResectNet、SG-VAD、AtomicVAD）多面向 MCU 级硬件且依赖 MFCC 等特征前端，不满足 CI DSP 级约束。
- 需要直接复用 CI 处理器已有的 22 通道包络流，避免额外特征提取，并与秒级 ASC 互补。

## 方法创新
- 提出 TinyCIVAD：1,309 参数、全因果 1-D TCN，直接消费 22 通道包络（100 Hz 帧率）。
- 结构：1×1 输入投影 22→12；5 个 depthwise-separable 因果残差块，depthwise conv kernel=3，dilation={1,2,4,8,16}，每块含 BN（eval 模式）、ReLU、1×1 pointwise 与残差；末端 1×1 输出单 logit，经 sigmoid 得语音概率。
- 因果实现：膨胀卷积左填充并丢弃右侧 (K−1)×d 个样本；有效感受野 63 帧≈630 ms，覆盖音素级时序。
- 部署优化：BatchNorm folding 后 1,309 参数；INT8 权重量化；无需运行时辅助特征提取；以 Onsemi Ezairo 8310 为代表性 hearing DSP-class 目标，预算约 1–4 KB 权重与 <1 MMACs/s。
- 训练：以 36,577 参数同特征教师网络进行知识蒸馏，学生约小 27 倍；教师为标准非 depthwise-separable 残差 TCN，输入同为 22 通道包络、100 Hz、全因果。

## 实验结果
- 数据：TIMIT 语音与 DEMAND、NOISEX-92 环境噪声混合，测试 SNR 为 −5、0、+5 dB。
- 基线：同特征 36,577 参数教师网络、WebRTC VAD、Silero VAD。
- 结果：1,309 参数学生恢复教师级准确率；显著优于两个广泛使用的工业基线，且在低 SNR 下差距扩大。
- 部署指标：INT8 权重占用 1.28 KB，计算量 0.12 MMACs/s，满足 DSP-class 处理器单模块预算；并验证流式/离线等价性与 INT8 训练后量化容忍度。

## 一句话评价
TinyCIVAD 通过“复用 CI 包络特征 + 极小因果 TCN + 知识蒸馏 + INT8 量化”的组合，在约 1.3 KB/0.12 MMACs/s 的预算内实现帧级 VAD，为 CI 场景感知流水线补上了毫秒级语音活动判决这一关键环节。

---

## 2. Listen, Look Up, Learn: Towards Recursively Self-Improving Automatic Speech Recognition

**作者**: Donghang Wu, Yizhou Peng, Aulia Adila, Kunat Pipatanakul, Anocha Sutaveephamochanon, Yixian Tan, Jonathan Heng, Eng-Siong Chng
**链接**: [2612.12673](https://arxiv.org/abs/2612.12673)
**分类**: Speech Recognition | **关键词**: Recursive Self-Improvement, Automatic Speech Recognition, Unsupervised Adaptation, Pseudo-Labeling, Self-Correction, Domain Adaptation

## 核心痛点
- 现代 ASR 模型（如 Whisper、Qwen3-ASR）在通用语音上表现强，但在特定领域或特定说话人上仍易出错，尤其是地名、技术术语、航空呼号等域内词汇，以及说话人常用表达。
- 领域适配通常需要转写语音，成本高且需要专业知识；而无标签领域语音往往容易获得。
- 现有自训练方法依赖模型自身伪标签，若模型持续误识别域内词，伪标签会重复错误，训练可能强化错误；置信度过滤只能丢弃不可靠预测，不能恢复正确词。
- 域词典可提供候选纠正，但不能判断哪个候选与语音匹配。因此，模型需要具备“发现自身错误—获得可靠纠正—从纠正中学习—用提升后的能力继续自我纠正”的递归能力。

## 方法创新
论文提出 **RSI-ASR**，一个递归自改进 ASR 框架，不依赖外部模型进行数据过滤或训练监督。每轮包括三个阶段：

1. **Listen：定位潜在识别错误**
   - 对无标签语音进行 greedy decoding，得到初始词序列。
   - 用词级置信度（词内 token 最小概率）和采样不一致率（K=4 个采样假设的词级对齐差异）构造不确定性分数。
   - 对高不确定性词进行标记；额外用词频启发式标记罕见词（Zipf score < 3 且不在词典中，至少 3 个字母）。

2. **Look Up：候选纠正与自验证**
   - 若存在纯文本域词典，对每个被标记词，考虑包含它的 1–3 个连续词片段，检索词典条目。
   - 使用 eSpeak 生成音素序列，计算音素相似度和拼写相似度，取二者最小值作为整体相似度；每个标记词取 top 8，每句最多 15 个候选。
   - 将候选作为上下文，让同一 ASR 模型重新解码同一音频。
   - 自验证：仅当原词片段中至少一半词被标记，且纠正后片段中所有词的不确定性分数均低于阈值时，接受该纠正。

3. **Learn：选择性伪标签训练**
   - 将接受的纠正应用于初始假设，构造伪标签。
   - 对被标记但未纠正的词对应 token 设置 loss mask，避免从不确定预测中学习。
   - 使用掩码交叉熵损失微调一个 epoch，训练时不提供词典上下文，使模型直接从音频学习纠正。

4. **递归与无标签停止准则**
   - 更新后的模型继续在下一轮识别、纠正、构造伪标签并训练，形成递归自改进闭环。
   - 若下一轮中接受编辑的 utterance 比例低于 2%，则早停。

## 实验结果
- 在 **Singapore English** 和 **air traffic control speech** 两个领域、四种 ASR 模型上评估。
- 与使用词典辅助解码的原始模型相比，RSI-ASR 在推理时不使用词典，仍将 WER 降低 **3.61–10.24 个百分点**。
- 进一步实验显示：该方法可用少于两小时的无标签语音进行说话人特定适配，也可在无域词典条件下进行适配。
- 论文还分析了学习到的纠正如何跨 utterance 改善识别。

## 主要贡献
- 提出 RSI-ASR：无需配对转写标签、无需额外监督模型，即可让 ASR 模型识别、纠正并学习自身识别错误。
- 设计自纠正与选择性学习机制：模型驱动错误识别、词典候选检索、自验证、掩码伪标签训练，以及无标签停止准则。
- 在两个领域和四个 ASR 模型上验证稳定提升，优于词典辅助解码，并展示说话人适配与无词典适配的有效性。

## 一句话评价
RSI-ASR 将“听—查—学”闭环引入 ASR 自训练，在不依赖外部监督模型和推理时词典的条件下实现了跨模型、跨领域的递归自改进，是对无标签 ASR 域适配的一次有前景的探索。

---

## 3. Towards Scalable Speech Quality Assessment with Natural Language Reasoning and Descriptions

**作者**: Yijie Li, Xinyu Liang, Pol Grau Jurado, Fredrik Cumlin, Christoffer Ottersten, Victor Ungureanu, Christian Schuldt, Saikat Chatterjee
**链接**: [2612.12166](https://arxiv.org/abs/2612.12166)
**分类**: Speech Quality Assessment | **关键词**: 描述性语音质量评估, 大型音频语言模型, 自动数据构造, 多维伪标签, 自然语言推理, 多语言数据集, 可控语音退化

## 核心痛点
描述性语音质量评估（Descriptive SQA）需要同时给出数值质量评分与自然语言解释，但现有数据集严重依赖昂贵的人工感知标注。人工逐条听音并评估多个感知维度，导致数据集规模通常只有数万条，且单条样本常仅由单个听音人评分，可靠性受限。因此，如何在不逐条人工标注的情况下构建大规模、多语言、多维度的描述性 SQA 监督数据，是本文要解决的关键问题。

## 方法创新
论文提出一个可扩展的描述性 SQA 数据自动构建框架，包含三个阶段：

1. **干净语音筛选**：从 LibriSpeech 和 Multilingual LibriSpeech 中选取英语、德语、法语、西班牙语语音，并使用 DistillMOS 与 DNSMOS 双门控过滤低质量片段。
2. **可控退化模拟**：以 0.20/0.35/0.20/0.25 的概率采样无退化、仅背景噪声、仅失真、噪声加失真四种条件。背景噪声来自 FSD50K、ESC-50、UrbanSound8K，并映射到 AudioSet 本体，形成 208 类噪声池；噪声起始时间随机，SNR 从 U(-5, 15) dB 采样。失真包含音高偏移、混响、闷音、削波、丢包、声码器伪影、单调韵律、机械音色等八类，并控制持续时间与参数。
3. **自动描述性 SQA 标注**：使用预训练专家模型进行多维度伪标注，其中 NISQA 预测整体质量、噪声度、不连续性、染色、响度，NISQA-TTS 预测自然度，STOI 预测可懂度；再结合退化类型与时间位置等结构化元数据，使用 Qwen3.5-9B 通过少样本上下文学习生成自然语言描述。DeepSeek-V4-Pro 先生成候选描述，少量代表性样本经人工审查后作为固定 few-shot 示例。文本 LLM 不接触音频，只接收伪标签与退化元数据，生成文本不显式写出数值分数，但在适用时包含退化时间区间。

基于该框架构建了 **AutoSQA-1k**：1000.9 小时、246,601 条语音片段、四种语言，平均片段时长 14.6 秒，性别比例约 50.4% 男性 / 49.6% 女性，英语占一半，其余为德语、法语、西班牙语；训练/验证/测试按 90/5/5 划分，噪声文件在划分间不重叠。

## 实验结果
论文使用 Qwen2.5-Omni-3B 作为基础大型音频语言模型，在 AutoSQA-1k 与人工标注的 QualiSpeech 上使用相同训练配方分别微调，并从多维度质量预测、退化事件识别、自然语言描述生成三方面比较。重点评估对六个未见人工评分 SQA 数据集的泛化能力。结果显示，与在 QualiSpeech 上训练相比，在 AutoSQA-1k 上训练在六个未见人工评分数据集上取得 **0.055 到 0.312 的绝对 Pearson 相关系数（PCC）提升**。实验还表明，在噪声与失真检测以及退化发生时间区间方面有改进。

## 一句话评价
本文用“可控退化 + 专家模型伪标签 + LLM 文本生成”将描述性 SQA 的数据构建从逐条人工标注中解放出来，在显著降低标注成本的同时，通过跨六个未见人工评分数据集的 PCC 提升验证了自动监督的可迁移性，是推动可扩展描述性语音质量评估的重要尝试；其伪标签偏差与有限人工审查带来的可靠性边界仍值得后续关注。

---

## 4. Ermis Voice: Listening and Turn-Boundary Control for CPU-Based Telephone Voice Agents

**作者**: Lucas Rafael Stefanel Gris, Frederico Santos De Oliveira, Daniel Casanova, Beatriz Almeida Felício, Alef Iury Ferreira, Raul César Reis Mata
**链接**: [2612.12906](https://arxiv.org/abs/2612.12906)
**分类**: Voice Agents / Conversational AI (Telephone Speech Systems) | **关键词**: telephone voice agents, turn-boundary detection, CPU-based speech processing, 8 kHz μ-law telephony, end-of-turn detection, Brazilian Portuguese ASR, three-layer decision hierarchy, full-duplex speech models

# Ermis Voice: 面向CPU的电话语音智能体

## 核心痛点
在真实电话场景中构建语音智能体面临严苛约束：需处理嘈杂的窄带8kHz μ-law信道、区分句中犹豫与话轮结束、应对打断与背景噪声，并在不丢失听写数据的前提下快速响应。现有端到端全双工语音模型（如Moshi、PersonaPlex）虽延迟低，但依赖数据中心GPU、成本高，且主要面向英语/中文（截至2026年11月无原生pt-BR支持），在人类语音的句间停顿处抢占话轮的比例高达58–99%。此外，开放的全双工模型在人类不流畅语音下多步工具调用仍易出错。

## 方法创新
Ermis Voice是一个完全运行在普通服务器CPU（无需GPU）、原生接收8kHz μ-law、针对巴西葡萄牙语调优的电话语音层。其核心架构主张是：由于将99.3%的来电者话轮本地解析（语音层算力成本仅US$0.0002–0.0014/min），任务成功严格受限于**聆听**（退化8kHz信道上的识别鲁棒性）与**话轮边界控制**（不在犹豫时打断用户），因此单纯追求响应延迟反而有害。

关键设计：
- **三层响应层级**：Layer 1（guard，自动处理不清晰/偏题/静默话轮）、Layer 2（Ermis Decide，基于业务意图的预定义答案/状态转移/槽位）、Layer 3（客户自有LLM/后端，文本交互，必要时自动插入等待短语）。
- **音频隔离**：音频直接在运营商与Ermis间以20ms帧传输，客户服务器只收发类型化JSON事件与命令，从不接触原始音频。
- **双向识别路径**：快速低延迟读数 + 高精度读数，由profile/transcription_priority控制组合。
- **智能话轮检测**：smart_turn学习式检测器 vs 纯静默端点检测。

## 实验结果
- **生产负载**：真实LLM（Gemini 2.5 Flash）逐轮应答下，48并发全部完成（48/48），语音结束到回复中位≈1.1s（其中Ermis Voice≈0.45s）；API在16并发下p50 0.36s / p95 0.43s。
- **少用LLM**：三层层级将LLM调用从58%降至0.7%话轮（约80×更低LLM成本，中位延迟降低0.59s），任务成功率无显著差异（65.2% vs 59.8%, p=0.38，92对配对通话）。
- **电话音频聆听**：ListenFlash在500条真实呼叫中心话语上WER 20.2%，优于Whisper large-v3-turbo的24.3%（bootstrap区间不重叠）。
- **单一延迟数字会误导**：人类语音上最低决策延迟配置在45.0%的句中停顿处提前结束话轮，而balanced仅17.8%（各400话轮），尽管模拟通话上两者打平；生产默认采用balanced。
- **失败归因**：240条配对的文本oracle通话中，13%（32/240）仅在音频下失败，完美文本下仅2%（p<0.05）；英文负对照（未调优16kHz识别器配8kHz音频）严格完成率降至39.1%，打断率升至46.5%。
- **容量**：单台16-vCPU AMD EPYC Turin机器支持24并发（Flash语音）或12并发（Pro）。
- **评测规模**：2,039条模拟通话 + 1,492条人类录音样本（pt-BR与英文）。

## 有效性局限
延迟与合成未在同一实验中变化；eot-bench工作点为事后调优（40–50%留出划分超出误切预算）；生产负载测试在云端进行，未经过实时PSTN传输。

## 一句话评价
该报告以扎实的配对实验与oracle失败归因，论证了CPU端电话语音智能体应以“聆听质量+话轮边界控制”而非单纯低延迟为核心优化目标，并给出了可运行、低成本的工程范式。

---

## 5. Does Bias Jump at the Modality Boundary in LLM-based ASR?

**作者**: Bo Su, Ziyao Chen, Ruiyang Xu, Shimeng Dai, Xinyu Qiu, Chuhong Xu, Zhe-chen Guo
**链接**: [2612.12426](https://arxiv.org/abs/2612.12426)
**分类**: Speech Recognition (LLM-based ASR fairness / interpretability) | **关键词**: LLM-based ASR, fairness, modality boundary, linear probing, projector, accented speech, speaker-level analysis, representation analysis

## 论文总结：Does Bias Jump at the Modality Boundary in LLM-based ASR?

### 1. 核心痛点（Problem）
- 基于 LLM 的 ASR 系统（如 SLAM-ASR）通常采用「冻结语音编码器 + 可训练 projector + 冻结语言模型」的架构，**projector 是唯一针对语音任务适配的模块**，因此被认为是研究公平性/群体差异（bias）的最佳观测点。
- 已有的公平性研究存在断层：
  - 语音侧：逐层线性探测（layer-wise probing）显示群体差异在编码器早期层就已出现，且识别越好处差异越强；但这些分析**止步于编码器输出**。
  - 系统侧：把传统解码器换成 LLM 会改变群体差异，但**无法分离 projector 的贡献**。
  - 口语语言模型中对 adapter 输出的 nearest-token 分析常被解读为「含噪文本，由 LLM 去噪」，但该结论是否适用于 projector-only 系统尚不明确。
- 核心研究问题：**在模态边界上做任务特定训练（即训练 projector），是否会放大群体差异（bias）？**

### 2. 方法创新（Method）
- **跨模态边界的逐层公平性探测协议**：将探测从编码器（24 层 WavLM）延伸穿过 downsampler（ds）→ projector（proj）→ 前两层 LLM（LLM1、LLM2），并在编码器、LLM、数据、训练目标全部固定的条件下比较。
- **四项控制实验（确保跨边界可比）**：
  1. 将编码器特征均值池化到 audio-token 网格，统一时间分辨率；
  2. 全程使用线性探针，并用 PCA 将各表示统一降到 256 维（匹配探针容量与特征宽度）；
  3. 用整体错误率归一化差异（relative DV-bias）；
  4. 引入**随机初始化（未训练）的 projector** 作为对照，区分「映射本身」与「训练」的影响。
- **差异度量**：DV-bias = (1/|G|) Σ_g |Err_g − Err|，并报告其相对整体错误率的归一化值；同时用 Kendall τ 比较群体排名是否变化。
- **边界机制分析**：测量每个 audio token 到最近 LLM 输入 embedding 的余弦距离、最近邻中 English wordpiece 的比例，以及折叠重复近邻后的 CER。
- **说话人级分析**：揭示群体层面的插入错误差异实际上由个别说话人驱动。

### 3. 实验设置
- 系统：冻结 WavLM-Large（1024 维，20 ms 帧移，24 层）+ 冻结 Qwen2.5-1.5B-Instruct；projector 为两层 MLP（2048 隐层，ReLU），k=2/5/10 时参数量 7.3M/13.6M/24.1M，对应 40/100/200 ms audio token。
- 训练：LibriSpeech train-clean 460 小时（132,553 条，截断 30 s），3 epoch（另加 k=2、8 epoch 变体），AdamW，lr=1e-4，500 warm-up，cosine decay，梯度裁剪 1.0。
- 评测面板：共享 ARCTIC prompts，28 位说话人、7 个群体（L2-ARCTIC 的阿拉伯语、印地语、韩语、普通话、西班牙语、越南语 + 4 位 CMU ARCTIC 美式母语者），每组 4 人读同样 80 条 prompt，共 2,222 条语句。
- 标签：用 wav2vec2-base 做 CTC 强制对齐得到 20 ms 帧级字符标签（32 符号字符集）；k=2/5/10 分别得到 167,925 / 66,528 / 32,719 个标注窗口。
- 探针：单层仿射层 + 逐维标准化，AdamW（lr=3e-3, wd=1e-4, batch 1024）训练 60 epoch；两组**说话人不相交**的 fold（每折留出 14 人，每组 2 人），保证样本外预测。每配置 31 个测量点。
- 参照系统 S1：CTC 微调的 HuBERT-Large，贪心解码、无语言模型。

### 4. 实验结果
- **识别性能沿编码器提升**：探针帧错误率随层数加深而下降，说明后层字符信息更线性可分；但更好识别并不意味着更大差异。
- **边界处无一致的差异上升**：相对 DV-bias 在整条路径上变化很小，边界之后的值都落在编码器各层所覆盖的范围内；训练过的 projector 与未训练对照组接近，且差异符号在 raw 与 matched 特征间来回变化。k=5 时 group 排名基本与 enc24 一致（21 对中仅 3 对变序，Kendall τ=0.71）。
- **raw 特征在 ds 处的局部上升是探针容量伪影**：拼接使特征宽度/参数数暴增，训练误差接近 0（过拟合）；PCA-256 匹配后该上升消失——这正是探针容量会扭曲逐层比较的证据。
- **跨配置不一致**：表 1 中差异随压缩率与训练时长有时升有时降（k=10 最强压缩在 proj 处重排 8/21 对；k=2、k=5 至多 3 对）。作者谨慎指出：小说话人面板限制了检测细微效应的能力，「无一致趋势」≠「projector 不可能影响公平性」。
- **Nearest-token 不等于可读文本**：k=5 时与最近文本 embedding 的平均余弦距离为 0.89（训练与否相同），群体间差异极小；最近邻中 English wordpiece 比例仅 28%（未训练 projector 反而 52%，低于随机期望）；折叠后序列 CER 高达 1.10，比空转写还差。因此不支持「projector 输出是含噪中间文本」的解读。
- **群体差异由个体驱动**：S2 系统 macro WER 18.7%（S1 仅 2.6%），误差以替换为主（13.6%），插入率在西班牙语/印地语/越南语组偏高；但去掉单个说话人后，所有非母语组均值落入 2.2%–3.4%，接近英语组 2.6%——群体层面的「偏差」并非稳健的群体效应。

### 5. 一句话评价
本文用一个匹配探针容量、归一化差异并设置未训练对照的严谨协议，系统性地否证了「模态边界（projector 训练）会跳升群体偏差」的直觉，并强调匹配探针与说话人级分析是归因偏差前不可或缺的前提。

---

## 6. UpBeat: Learning to Move Without Looking Ahead for Streaming Co-Speech Motion Generation

**作者**: Md Mubtasim Ahasan, Pranjal Kumar Nandi, Aman Chadha, Amin Ahsan Ali, Md Mofijul Islam, A K M Mahbubur Rahman
**链接**: [2612.12298](https://arxiv.org/abs/2612.12298)
**分类**: Co-Speech Motion Generation / Streaming Motion Generation | **关键词**: Streaming co-speech motion generation, Look-ahead audit, On-policy privileged distillation, Causal residual-VQ motion decoder, Uncertainty-adaptive guidance

## 核心痛点
- 共语音运动生成需要真正的在线/流式模型：时刻 t 的动作只能依赖截至 t 的语音，因为后续语音尚不存在。对于由真人语音驱动的虚拟人、远程呈现头像和社交机器人，任何未来语音前瞻都会转化为可见延迟。
- 现有被称为「在线」的方法仍会通过多个环节泄漏未来信息：
  1. 语音表示：HuBERT 等双向编码器在整窗上运行，即使后续施加因果 mask，每帧仍可能访问未来语音；论文审计发现个别 SOTA 因果模型至少依赖 6.9 s 后的语音。
  2. 分块因果生成：每个帧可访问整个 chunk，形成最多一个 chunk 长度的前瞻（如 320 ms）。
  3. 运动解码：对称卷积解码器和双侧时间平滑使当前输出依赖之后生成的运动 token（标准解码器加平滑约 0.47 s）。
- 这些泄漏通常不会体现在常规指标中，可能把「在线」模型变成事实上的离线模型。闭合并发泄漏又会带来性能代价：仅使用流式表示的在线基线与全窗表示相比语音-运动对齐明显变差，并出现约 67 ms 的运动滞后。

## 方法创新
- 提出端到端 look-ahead audit：在切点 τ 后将音频替换为噪声，保持随机种子分别运行原音频和扰动音频，找到首个发生变化的输出帧，从而量化各阶段（语音表示、分块、运动解码、平滑）对未来信息的依赖；该审计只需能运行系统，也可用于已发布系统。
- 提出 UpBeat：零音频前瞻的流式共语音运动模型。它基于因果流式语音表示，以 token-by-token 方式自回归生成 residual-VQ 运动 token，避免分块前瞻，并使用因果运动解码器输出连续运动流。
- 提出 on-policy privileged distillation：离线教师观察学生测试时不可见的未来语音，学生仅观察过去语音；学生在部署温度下结合 classifier-free guidance 采样自身 rollouts，并以 token-level KL 散度匹配教师在学生自身历史上的 guided token 分布。该方法蒸馏的核心是「预期/预备」能力，即动作如何为尚未听到的语音做准备；未来语音约贡献一半蒸馏收益。
- 提出推理阶段 uncertainty-adaptive guidance：逐运动帧调整 guidance scale，在学生不确定的帧提高语音条件依赖，在其他帧保持较低引导以避免运动抖动。
- 构建 E3D-Online 在线对话基准：来自 Embody 3D，包含说话与倾听子集、经审计的 look-ahead 设置以及带符号的 lead/lag 时序指标。

## 实验结果
- 在 E3D-Online 上，UpBeat 将最强先前方法 EMAGE 的语音-运动检索准确率提高约一倍：33.2% vs 16.6%，尽管 EMAGE 可观察 2 s 未来语音。
- UpBeat 消除了无蒸馏在线基线存在的 67 ms 滞后；时序分析显示真实运动约领先 300 ms、离线教师约领先 100 ms、在线基线滞后 67 ms，而 UpBeat 为 0 ms，与语音同步。
- 在 BEAT2 上，UpBeat 在 FGD 上优于零前瞻运行的 StreamTalk，且 beat consistency 比离线 EMAGE 和 LoM 更接近真实运动。
- 论文还报告了与五个先前系统、两个基准的对比，并包含消融、时序分析和用户研究；附录提供审计证明、设计历史和负结果。

## 一句话评价
UpBeat 通过可审计的零前瞻因果架构、特权教师蒸馏和不确定性自适应引导，在真正流式约束下显著恢复共语音运动质量与同步性，并建立了在线泄漏审计和 E3D-Online 基准，推动了「在线」共语音运动生成的可验证化。

---

