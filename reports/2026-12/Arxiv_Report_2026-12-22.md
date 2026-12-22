# Arxiv Daily Deep Report - 2026-12-22

**来源**: https://arxiv.org/list/eess.AS/recent
**篇数**: 5
---

## 1. Latency Controllable Speech Enhancement

**作者**: Hiroshi Sato, Takafumi Moriya, Tsubasa Ochiai, Marc Delcroix
**链接**: [2612.30650](https://arxiv.org/abs/2612.30650)
**分类**: Speech Enhancement | **关键词**: Latency-controllable speech enhancement, Lookahead module, Latency Control Adapter, Streaming speech enhancement, Conv-TasNet

# Latency Controllable Speech Enhancement 总结

## 核心痛点
- 流式语音增强（SE）的延迟预算高度依赖应用：助听/透明设备可能仅容忍几毫秒，电话/交互式通信可容忍数百毫秒，广播或离线处理则可更大。
- 延迟与增强质量存在权衡：更多 lookahead 能利用未来上下文区分语音和噪声，但会增加算法延迟。
- 现有神经 SE 模型通常按单一固定 lookahead 训练和部署；若要支持多个延迟预算，往往需要维护多个完整模型并在运行时切换，带来开发、验证、部署复杂度和参数存储开销。

## 方法创新
- 提出 latency-controllable SE 框架：将共享增强主干与轻量级延迟特定模块解耦，使单个模型支持多种延迟预算。
- 设计 Lookahead Module（LAM）：插入因果或半因果 backbone 的 separator，采用 kernel size 3 的 dilated 1-D depthwise-separable convolution blocks，dilation 为 2^0 到 2^(X-1)。每个 block 可配置为 causal 或 non-causal，通过二进制模式 b_i 控制总 lookahead：T_la = Σ b_i 2^(i-1)。该设计以较低计算代价引入长未来上下文。
- 提出 Latency Control Adapter（LCA）：在 separator 中插入一组 LAM 适配器，每个适配器对应一种 lookahead 配置；推理时根据可用延迟预算选择适配器，无需重新加载完整模型。
- 参数共享：对第 i 个 1-D Conv Block，在适配器间分别共享 causal block 参数和 non-causal block 参数；总 adapter 参数为 2M，与延迟模式数 K 无关，提升多延迟模式的可扩展性。
- 训练策略：采用 intra-batch multi-latency training。每个 mini-batch 将同一输入送入全部 K 个 adapter，使用 SNR 目标并对各 adapter 损失取平均，联合优化共享主干和 adapter 参数，促进跨延迟模式的知识共享。

## 实验设置与结果
- 数据：LibriSpeech 干净语音与 DNS4 噪声，采样率 16 kHz；SNR 在 [0, 20] dB 均匀采样；训练/开发/评估分别生成 50,000/3,000/2,000 个混合样本。
- 主干：时域 Conv-TasNet，B=256、R=4、X=8、H=512、P=3。标准延迟配置 encoder kernel/stride=(320,160)、4096 filters，τ_enc=20 ms；超低延迟配置=(80,40)、1024 filters，τ_enc=5 ms。
- 延迟模式：K=7，T_la ∈ {0,1,3,7,15,31,63} frames。标准配置总延迟 τ ∈ {20,30,50,90,170,330,650} ms；超低延迟配置从 {5,7.5,12.5,...} ms 开始（原文片段截断）。
- 计算成本（Table 1）：Causal 基线为 1.31 G/s MACs、13.3M 参数；7 个独立 convolution lookahead 模型为 1.46 G/s、104.1M 参数；LCA 共享 adapter 参数为 1.46 G/s、16.5M 参数；LCA 不共享为 1.46 G/s、24.5M 参数。
- 摘要报告：单个 LCA 模型支持 7 种延迟模式，在增强质量上超过 per-latency 模型，推理 MACs 恒定，并将存储参数相比 7 个独立模型减少 76%。

## 一句话评价
该工作通过轻量可切换 LCA 与批内多延迟训练，将固定 lookahead 的流式 SE 扩展为单模型多延迟预算运行，在保持恒定推理计算的同时显著降低多延迟部署的存储与维护成本，是面向实际延迟约束的务实且可扩展的 SE 方案。

---

## 2. RAESep: Shaping Latent Representations for Language-Queried Target Sound Extraction

**作者**: Hao Ma, Xiao-Lei Zhang, Xuelong Li
**链接**: [2612.30088](https://arxiv.org/abs/2612.30088)
**分类**: Language-Queried Target Sound Extraction / Audio Source Separation | **关键词**: 语言查询目标声音提取, 音频表示学习, 约束表示自编码器, 流匹配分离器, 语义对齐, 音频特征蒸馏

## 论文信息
- 标题：RAESep: Shaping Latent Representations for Language-Queried Target Sound Extraction
- 作者：Hao Ma, Xiao-Lei Zhang, Xuelong Li；单位：西北工业大学海洋科学与技术学院、中国电信人工智能研究院（TeleAI）
- 任务：Language-Queried Target Sound Extraction（语言查询目标声音提取），从音频混合中按自然语言查询恢复目标声音。

## 核心痛点
1. 现有工作主要优化 separator 设计（判别式时频掩码或生成式重合成），对底层音频表示如何影响提取关注不足。
2. 常用重建保真度（如 log-Mel 误差）作为表示评价标准，但论文发现重建误差最低的幅度谱 MagSpec 提取性能最差；三种自监督表示 AudioMAE、BEATs、Dasheng 重建误差更高，却在相同 separator 和语言条件下提取更好。
3. 需要明确哪些表示性质有利于语言查询提取，并显式塑造面向该任务的紧凑 latent。

## 关键诊断发现
- 在相同 flow-matching separator 架构、相同语言条件和各自 decoder 下，对比 MagSpec 与冻结 AudioMAE/BEATs/Dasheng。
- 重建：MagSpec 的 log-Mel 误差最低（0.2041），BEATs 最高（0.3176）；但提取时 BEATs 在 AudioCaps 的目标/查询 CLAP 相似度和 SAJ 总体分最高，Dasheng 在 DCASE 总体分最高。
- D1 局部事件可判别性：线性分类器在 AudioSet Strong 上 mAP，学习表示均超过 MagSpec 两倍以上（MagSpec 19.64，AudioMAE 45.16，BEATs 48.49，Dasheng 51.09）。
- D2 语义读出：从池化音频特征线性映射到 caption embedding，BEATs 在干净/混合 AudioCaps 的 R@10 最高（84.24/32.53），学习表示在混合音频上仍优于 MagSpec 在干净音频上的检索。
- D3 任务亲和性：小型诊断条件 FM separator 的总体 SAJ 排序与下游 separator 一致，学习表示显著优于 MagSpec。
- 结论：语义/事件/语言对齐能力比单纯重建保真度更能解释提取性能；仅音频预训练表示也展现较强语言对齐，提示可加入显式语言监督。

## 方法创新
- 提出 RAESep 两阶段框架：先训练 constrained representation autoencoder（C-RAE），再冻结 C-RAE 并训练 flow-matching separator 在混合 latent 和文本查询条件下生成目标 latent。
- C-RAE 将 32 kHz 音频编码到 12.5 Hz 低帧率 latent，相比 teacher 序列长度减半，同时保留丰富语义线索。
- 在重建损失 R0 基础上联合三个辅助目标：
  - R1 音频特征蒸馏：从冻结 Dasheng 的 25 Hz teacher 帧经均值/线性/L2 归一化得到目标，约束预测帧余弦距离，迁移语义知识。
  - R2 caption alignment：用冻结 CLAP 编码源 caption，约束混合音频 embedding 与构成源描述对齐。
  - R3 auxiliary target extraction：CLAP 条件 FM head 预测带噪目标的 velocity，使用干净源编码的 stop-gradient 目标，鼓励 encoder 保留恢复每个被描述源所需信息。
- 贡献：证明语义 latent 即使重建保真度较低也能促进 extraction；C-RAE 集成音频特征蒸馏与语言监督学习面向语言查询提取的紧凑表示；与基于 MMDiT 的 flow-based 生成 separator 结合，在五个测试集上优于纯声学 AE 基线和多种现有方法。

## 实验结果
- 表示诊断：MagSpec 重建最优但提取最差；BEATs 重建误差最高但 AudioCaps 提取 CLAP/SAJ 最优；Dasheng 在 DCASE 总体 SAJ 最优。
- 下游分离表：AudioCaps 上 BEATs Ovrl 0.8348、A-A 0.7786、A-T 0.3820；DCASE 上 Dasheng Ovrl 3.5893，BEATs 3.4451。
- RAESep 在五个数据集/基准上一致优于纯声学自编码器对应方法和若干现有方法；摘要称 substantially outperforms。
- 消融/训练细节在截取片段中未完整给出；已给出的 C-RAE 训练为重建加三项辅助目标联合训练。

## 一句话评价
RAESep 将表示学习目标从“高保真重建”转向“任务语义对齐与可提取性”，通过蒸馏、caption 对齐和辅助提取目标塑造低帧率 latent，有力证明语义表示质量比重建误差更决定语言查询目标声音提取性能。

---

## 3. PromptDub: Multimodal Director Prompts for Expressive Dubbing Resynthesis

**作者**: Waris Quamer, Fanjie Kong
**链接**: [2612.29967](https://arxiv.org/abs/2612.29967)
**分类**: Expressive Text-to-Speech / Dubbing Resynthesis | **关键词**: Expressive Dubbing Resynthesis, Multimodal Director Prompt, Emotional Text-to-Speech, Emotion Trajectory, DTW

## 核心痛点
- 现有表现力 TTS 多依赖静态情感标签、纯文本提示或句子级风格线索，忽略人类配音演员自然利用的视觉与声学语境。
- 多模态落地不足：缺少对表情、肢体语言、场景动态、原始表演声学证据的联合建模。
- 时序情感支持弱：难以捕捉句内情感变化，现有时间变化方法多以低层连续轨迹表示，不够可解释、可编辑。
- 可解释性与可迁移性有限：表现力控制常编码在隐表示或模型特定条件信号中，难以人工修改或跨 TTS 系统复用。

## 方法创新
- 将表现力配音重合成建模为多模态导演提示生成问题：输入视频、源音频与目标脚本，输出可编辑自然语言导演提示，再驱动 LLM-based TTS。
- 两阶段管线：
  1. 多模态描述提取：VisionLM 使用 Video-Llama3-7B 提取场景、人物关系、面部表情与肢体语言；AudioLM 使用 Qwen2-Audio-7B-Instruct 提取主次情感、情感进展、音高/语速/颤抖/强度等发声线索；融合 LLM 使用 Claude-3.7 Sonnet 压缩为不超过 45 词的结构化导演提示。
  2. 表现力语音合成：CosyVoice 语义 tokenizer（50 Hz VQ）提取语义语音 token；Qwen2.5-0.5B token generator 在导演提示与目标文本条件下自回归预测分组音频 token；CosyVoice flow-matching 模型与 HiFiGAN 声码器生成波形，并由中性目标说话人参考仅控制音色，避免情感泄漏。
- 提出基于 DTW 的情感轨迹度量，用于评估合成语音的帧级时序情感一致性。
- 导演提示作为显式、可检查、可编辑的控制接口，将表现力控制与说话人身份解耦。

## 实验结果
- 在 MELD-ST 基准上，全局情感相似度提升至 0.90（对比 0.87）。
- 情感轨迹 DTW 距离最多降低 54%。
- 在情感与韵律对齐的人类 ABX 判断中，91% 的样本更偏好 PromptDub。
- 在不引入新的声学或声码器骨干的前提下取得上述提升。
- 通过组件消融与跨系统提示迁移实验验证生成导演提示可提升其他提示条件 TTS 系统的表现。

## 一句话评价
PromptDub 将源视频与音频中的表演线索转化为可编辑导演提示，以轻量提示接口显著提升情感轨迹一致性与可解释性，并展现出跨 TTS 系统的可迁移价值。

---

## 4. Towards End-to-End Conversational Multi-Talker Speech-to-Speech Translation

**作者**: Haoyuan Yang, Dongmei Wang, Yang Liu, Xiaohang Sun, Fanjie Kong, Zhu Liu, Rohith Mysore Vijaya Kumar, Yuzong Liu
**链接**: [2612.30247](https://arxiv.org/abs/2612.30247)
**分类**: Speech-to-Speech Translation | **关键词**: Conversational Multi-Talker S2ST, Speech-to-Speech Translation, Speaker-Attributed Translation, BiCodec Discrete Speech Tokens, Speaker Profile Tokens, Speaker Consistency, End-to-End Speech Generation, Overlapping Speech Robustness, Qwen3-Omni, SODA-SoulX Dataset

## 论文基本信息

- **标题**：Towards End-to-End Conversational Multi-Talker Speech-to-Speech Translation
- **模型名**：COMUS（COnversational MUlti-talker S2ST）
- **机构**：The University of Texas at Dallas, Amazon
- **发表**：ICLR 2027（Accepted）
- **arXiv**：2612.30247v1
- **演示页**：https://demopage-1.github.io/s2st-rebuttal-samples/

---

## 一、核心痛点

1. **级联系统的错误累积**：传统方案（A：ASR→MT→TTS 全级联；B：Diarization+分割→Single-Talker S2ST 混合式）必须以说话人日志（diarization）+ 分段为第一阶段，误差在多模块间传播放大。
2. **缺乏跨轮次上下文**：逐段独立翻译割裂了跨轮语言上下文，破坏对话自然过渡（unnatural transitions），难以处理说话人跨轮次复现、语义依赖上下文的真实对话。
3. **音色不一致**：逐段单独估计声学条件会导致同一说话人在不同轮次音色漂移。
4. **鲁棒性不足**：真实会议录音含噪声与重叠语音（overlapping speech），需额外增强/分离模块。
5. **训练数据稀缺**：缺少同时具备「轮级语义对齐 + 源说话人音色一致 + 平行双语」的对话级 S2ST 监督数据，比单语录音难获取得多。

**三大技术挑战**：(1) 说话人归属理解（who spoke what and when）；(2) 说话人归属生成（用对应说话人音色生成每轮译语音并保留上下文）；(3) 获取说话人一致的平行监督。

---

## 二、方法创新

### 1. 整体框架
- 以 **Qwen3-Omni** 为底座，改造其 **Thinker** 为自回归预测**单条Token流**：文本 + 说话人标签 + BiCodec 语音 token，**替换原有的多 token 语音生成模块**。
- 输入为**完整未分段的原始录音**，输出直接是目标语言对话语音；推理时不需要任何说话人标签、轮次边界、转写、翻译或音色参考。
- 统一建模并显式去除外部 diarization / separation 系统。

### 2. 问题形式化
- 源对话隐结构 C_x = {(s_i, z_i, τ_i^start, τ_i^end)}_{i=1..N}，z_i ∈ {1..K}，K 为说话人数；目标是 ŷ = argmax_θ p_θ(y | x)，同时保留语义、说话人归属与轮次结构。

### 3. 说话人归属的对话生成（核心）
- **BiCodec 表示**：全局 speaker token（说话人画像，每个说话人仅预测一次并在所有轮次复用）+ semantic token（每轮内容）。
- **Speaker Binding 机制**：对发现的每个说话人预测一次 profile token 并分配索引；每个译出轮次前插入说话人索引 z_i，通过 r̂_i = D(g_{z_i}, u_i) 由 BiCodec 解码器合成，从而使「源对话中的说话人归属」与「音色条件化目标语音生成」通过共享索引相连。
- **关键声明**：COMUS 是**首个**用语音语言模型预测**离散全局说话人 token**并用于重建说话人归属目标语音的工作（说话人计数与 speaker-wise attractor 预测在 diarization 领域已有先例）。
- **三种解码模式**（共享架构/表示/绑定机制，区别在前置生成的信息）：CoM（含说话人数量、时间戳、说话人标签、转写、翻译，即 CoM）、Direct + SD、Direct；其中时间戳/文本等字段为可选。

### 4. 数据：SODA-SoulX
- 约 **1.17M 全合成说话人一致英–中对话对**，总计约 **26K 小时**（可扩展构建流水线）。
- 另含 **67,734 半真实对话对**（约 **310 小时**真实源语音）用于域适配。

---

## 三、实验结果

- **主结果（真实会议数据 AMI、AliMeeting）**：
  - 英→中 speaker-attributed **ASR-BLEU = 31.9**
  - 中→英 speaker-attributed **ASR-BLEU = 20.4**
  - 均**优于大多数级联基线**。
- **鲁棒性**：在**噪声**与**重叠语音**条件下显示出翻译优势。
- **主观听测**：在**说话人相似度**、**翻译准确度**与**对话自然度**上对多数级联基线有一致优势；感知质量与强**域内适配的 S2TT+TTS** 基线可比（competitive）。
- **进一步分析**：刻画了不同对话长度下相对强 S2TT+TTS 基线的优势与局限；说话人轮次准确度（speaker-turn accuracy）亦有提升。

---

## 四、一句话评价

COMUS 首次把「说话人日志 + 上下文翻译 + 说话人一致语音生成」压缩进基于 Qwen3-Omni 的单一自回归生成过程，用 BiCodec 全局说话人 token 与轮次内说话人标签实现天然的 speaker binding，从而免去外部 diarization/separation，并在真实会议数据上以 31.9/20.4 的 speaker-attributed ASR-BLEU 及更优的噪声/重叠鲁棒性与主观自然度超越多数级联基线，是一条通往真正端到端对话级多说话人 S2ST 的清晰可行路径。

---

## 5. EpiGate: Epistemic Signal Gating via Mutual Cross-Reasoning Graphs for Noisy Embodied Audio-Visual Question Answering

**作者**: Xiangyu Kong, Yajing Zhou
**链接**: [2612.29480](https://arxiv.org/abs/2612.29480)
**分类**: Error | **关键词**: 

总结生成失败: 'utf-8' codec can't encode characters in position 5983-5985: surrogates not allowed

---

