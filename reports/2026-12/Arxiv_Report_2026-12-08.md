# Arxiv Daily Deep Report - 2026-12-08

**来源**: https://arxiv.org/list/eess.AS/recent
**篇数**: 9
---

## 1. Examining Phone Interpolation in Text-to-Speech Continua for Speech Perception Research: A Test of the Ganong Effect

**作者**: Ariadna Sanchez, Nicholas Sanders, Jeremy Steffman
**链接**: [2612.11353](https://arxiv.org/abs/2612.11353)
**分类**: Text-to-Speech for Speech Perception Research | **关键词**: Text-to-Speech, Phone Interpolation, Phonetic Continua, Ganong Effect, Speech Perception, Voice Onset Time

# 论文总结

## 核心痛点
传统语音感知研究通常依赖音位连续体来操纵声学线索，但连续体制作往往需要手动或脚本化信号处理，耗时且可能影响刺激自然度。TTS 虽可作为基文件再操纵，但后续操纵工作量并未减少，因此需要更高效、可控的连续体生成方法。

## 方法创新
论文提出将插值“上游化”：在 TTS 编码器之前对两个音素嵌入（如 /b/ 和 /p/）进行加权线性组合，从而直接生成音位连续体，无需手动或部分自动的信号处理与重合成。实验围绕词首塞音清浊对立，生成六个词-非词集（beef-peef、dark-tark、gift-kift、beece-peace、darp-tarp、giss-kiss），并测量 VOT、post-release F0、following vowel duration 三个声学线索；同时概念复制经典 Ganong 效应，将 TTS 插值连续体与传统 VOT 操纵连续体进行比较。

## 实验结果
TTS 插值在三个声学线索上表现出较高变异性，但总体呈现预期方向的变化。感知结果表明，TTS 插值连续体与传统高度控制的 VOT 连续体产生相似的响应模式；真词/非词所体现的词汇信息影响相近；听者也表现出对三个清浊线索的预期权重。

## 优点与局限
优点包括：能够快速生成大量连续体，减少手动操纵，并可能扩展可测试的音系对比类型。局限包括：TTS 插值的声学变异性较高，线索间耦合与自然度仍需评估，且结果可能受具体 TTS 模型和音素嵌入空间影响。

## 一句话评价
该论文提出并验证了一种通过 TTS 音素嵌入线性插值生成语音感知连续体的新方法，概念复制 Ganong 效应显示其感知有效性，为快速构建语音感知刺激提供了有前景但需谨慎解释声学变异的新工具。

---

## 2. UniGen: Towards Unified Multimodal Generative Modeling for Simultaneous Language-Guided Speech and Image Synthesis

**作者**: Chung Tran, Xiaoxue Gao, Sakriani Sakti, Nancy F. Chen
**链接**: [2612.10625](https://arxiv.org/abs/2612.10625)
**分类**: Unified Multimodal Generation (Text-to-Image & Text-to-Speech) | **关键词**: Unified Multimodal Generation, Text-to-Speech, Text-to-Image, Synaptic-Adaptive Layer, Autoregressive Language Model

## 核心痛点
- 视觉与语音叙事有助于认知发展和语境词汇习得，但现有方案多采用解耦的 text-to-image 与 text-to-speech 流水线，导致架构复杂、部署成本高。
- 近期大型多模态模型虽能统一生成，但通常依赖多个外部组件（如扩散图像生成器），参数规模和计算开销大，不适合资源受限环境。
- 多数 SOTA 模型仍是“模态分离”的，分别针对独立任务优化，缺乏整体跨模态推理与同步生成能力。

## 方法创新
- 提出 **UniGen**：一个统一且高效的基于 LLM 的多模态生成模型，可从文本输入同时生成高保真图像和自然语音。
- 核心为 **Cross-Modal Language Modeling (CMLM)** 共享自回归骨干，并设置图像与语音两个专用解码分支，实现共享语义表示与模态特定解码。
- 基于预训练自回归图像生成模型 **LlamaGen** 扩展；引入 **Synaptic-Adaptive Layers (SAL)**，在自注意力和 FFN 中注入低秩可训练矩阵，将 LoRA 式参数高效适配重新用于“模态扩展”，在保留预训练生成能力的同时学习新模态。
- 图像分支冻结原 LlamaGen 输出头，使用预训练 **VQ-VAE** 解码图像 token；语音分支附加轻量 8 层语音解码模块和可训练输出头，并使用 **CosyVoice2** 预训练 vocoder 重建波形。
- 训练目标为语音 token 的交叉熵损失；设计属性包括：保留性（冻结图像骨干与输出头）、效率（仅 SAL 和语音解码器可训练）、跨模态共享（同一文本输入生成图像与语音 token）。
- 提出 **multimodal ranking metric**，用于评估文本、图像、语音三模态输出对知识获取的跨模态上下文对齐效果。

## 实验结果
- 架构：CMLM 基于 36 层、20 注意力头、隐藏维度 1280 的预训练自回归图像生成器；SAL 设置 r=16、α=16；总参数约 1B，其中 225M 可训练。
- 训练：LibriTTS 585 小时多说话人数据，100,000 步，AdamW，lr=1e-4，单张 H100 约两天，batch size=14。
- 语音质量层数缩放：8 层 UniGen 取得 WER 10.64、CER 6.06，相比 TTS baseline 的 22.65/15.26 分别绝对降低 12.01/9.20，相对降低 53.0%/60.3%；验证损失也更低。
- 主观 MOS：UniGen 自然度 4.03±0.14，高于 VITS、CosyVoice2、Ming-Omni；可懂度 4.11±0.14，略低于 CosyVoice2；RTF 为 1.30±0.17。
- 图像生成使用 Inception Score 与 LlamaGen、Ming-Omni、Unified-IO 比较（摘要片段中结果被截断）。
- 多模态排序评估邀请 15 名参与者，对 Text、Speech、Image 及其组合共 7 种呈现格式按 Excellent/Acceptable/Less Effective 三级评价。

## 一句话评价
UniGen 以共享自回归骨干加双分支解码和参数高效 SAL，实现了文本驱动的图像与语音同步生成，在显著减少可训练参数和系统复杂度的同时保持与专用模型及大型多模态系统竞争的性能。

---

## 3. Speak Better via Simultaneous Listening and Speaking in Unified Decoder-Only LLMs

**作者**: Chung Tran, Bagus Tris Atmaja, Sakriani Sakti
**链接**: [2612.10604](https://arxiv.org/abs/2612.10604)
**分类**: Text-to-Speech | **关键词**: Unified Speech Chain, Low-Resource Text-to-Speech, Decoder-only LLM, Automatic Speech Recognition, Multi-Stage Chain Loop, Speech Chain

# 论文总结：Speak Better via Simultaneous Listening and Speaking in Unified Decoder-Only LLMs

## 基本信息
- 会议/年份：APSIPA ASC 2026（arXiv:2612.10604v1）
- 作者：Chung Tran, Bagus Tris Atmaja, Sakriani Sakti（NAIST, Japan）
- 研究主题：低资源场景下统一 decoder-only LLM 的 TTS 与 ASR 联合建模

## 核心痛点
- 当前 SOTA LLM-TTS 系统如 CosyVoice2、Spark-TTS 通常需要超过 100,000 小时配对语音-文本数据，低资源语言难以承受；数据不足时可懂度和鲁棒性显著下降。
- 已有 Machine Speech Chain（MSC）表明 TTS 与 ASR 联合训练和自改进循环可利用无标注数据，但依赖两个独立模型与复杂训练流程（如 Gumbel-Softmax 直通估计），简洁性和可扩展性受限。
- SPEAR-TTS 将任务分解为 Reading 与 Speaking 模块并利用预训练和回译；Align2Speak 使用预训练 ASR 作为外部 reward 做偏好优化；这些方法仍难以充分利用大量 unpaired/unlabeled 语音和文本。
- VoxtLM 等多任务模型虽灵活，但未专门回答 TTS 是否可通过显式联合其 listening counterpart 而说得更好，也未在循环中耦合 ASR 与 TTS，亦未重点解决低资源 TTS。

## 方法创新
- 提出 Unified Speech Chain（USC）：单一 decoder-only LLM 将文本和语音都表示为离散 token 序列，在同一架构中同时处理 TTS（Speaking）与 ASR（Listening），学习共享跨模态表示。
- 文本使用 BPE 分词；语音采用 HuBERT/mHuBERT 特征经 K-means 聚类得到的 semantic units 离散化，实验中采用 mHuBERT 第 11 层特征映射为 1,000 个离散 token。
- 引入特殊 token 标记任务与模态边界：⟨SS⟩/⟨ES⟩ 表示语音起止，⟨ST⟩/⟨ET⟩ 表示文本起止，⟨Ig⟩ 表示计算 loss 时忽略的位置；多语言训练时按语言定义起始 token。
- TTS 任务输入为 UT ⟨SS⟩ US ⟨ES⟩，目标为 ⟨Ig⟩ US ⟨ES⟩；ASR 任务输入为 US ⟨ST⟩ UT ⟨ET⟩，目标为 ⟨Ig⟩ UT ⟨ET⟩。两个任务在目标 span 上使用 token-level cross-entropy，联合优化 L_total = L_tts + L_asr。
- 提出 Multi-Stage Chain Loop（MSCL）：Stage 1 在配对语音-文本数据上监督训练；Stage 2 对无配对数据生成伪标签，text-only 输入走 TTS 模式合成伪语音 token，speech-only 输入走 ASR 模式生成伪文本 token；Stage 3 将伪标签数据与真实监督数据合并后链式循环重训，使识别与生成互相增强，从而利用 unpaired/unlabeled 资源。
- 实现细节：backbone 为 Qwen2.5-0.5B；AdamW 优化器，学习率 1e-4，β1=0.9，β2=0.999，单张 NVIDIA A100，batch size 8；语音重建采用 Grad-TTS acoustic model 加预训练 HiFi-GAN。

## 实验设置与结果
- 数据集：单语使用 LJSpeech 24 小时英文语音，按 80/10/10 划分；多语覆盖 EN、ES、FR、VI、ZH、JA、ID，数据来自 LJSpeech、CSS10、VIVOS、INDSpeech。
- 评价指标：WER、CER 衡量可懂度，使用 Whisper-Large V2 转写、JiWER 计算错误率；UTMOS 衡量自然度。
- 单语 LJSpeech：USC 联合 ASR+TTS loss 在 50%、75%、100% 数据以及 12L/24L 多数设置下优于仅 TTS 训练。100% 数据下 12L USC 相对 TTS-only 将 WER 降低约 4%、CER 降低约 3%；24L USC 的 WER 为 10.06 对 10.27，CER 为 6.56 对 6.66，UTMOS 为 3.92 对 3.91。
- 与 VITS 对比：24L USC-LLM 取得更低 WER（10.06 vs 13.74）和略高 UTMOS（3.92 vs 3.87），说明可懂度提升且自然度未牺牲。
- MSCL 对 TTS 的影响：50% labeled 数据结合 ASR pseudo-label 可降低 WER 约 5–7%、CER 约 4–5%；TTS pseudo-label 因模型不稳定收益有限；75% labeled 时 ASR 与 TTS pseudo-label 均有收益。例如 24L、50% labeled + 50% ASR psData 达到 WER 13.76/CER 9.56，相比 lower bound 20.94/14.96 明显改善；75% labeled + 25% ASR psData 达到 11.58/7.55，接近 100% upper bound 的 10.06/6.56。
- MSCL 对 ASR 的影响：50% 数据 + 50% ASR-TTS psData 达到 WER 13.16/CER 7.21，优于仅 50% 数据的 13.78/7.86；75% + 25% 达到 9.34/4.41，优于 10.39/5.22；100% 数据达到 8.82/4.08。
- 多语言结果：USC 在多数语言和模型深度上改善 WER/CER，例如 12L 英文 WER 13.64→10.58、CER 9.08→6.70；ID 43.03→35.62；FR 20.38→18.00；ES 10.75→9.09。个别设置如 24L 的 ID、JA、VI 存在 WER 波动，说明收益并非所有语言和深度完全一致。

## 一句话评价
论文提出统一 decoder-only SpeechLM 的 USC 与 MSCL 自改进循环，以更简洁的架构联合 ASR 与 TTS 并利用无标注数据，在低资源 TTS 上显著提升可懂度且保持自然度，为低资源 LLM-TTS 提供了可扩展的新范式。

---

## 4. RoomSFX: Compositional Video-to-Audio Generation with Vision-Grounded Room Impulse Responses and Editable Stems

**作者**: Hyeonwoo Park, Hong Kook Kim
**链接**: [2612.09564](https://arxiv.org/abs/2612.09564)
**分类**: Video-to-Audio Generation | **关键词**: Video-to-Audio Generation, Compositional Audio Generation, Room Impulse Response Retrieval, Binaural Rendering, Vision-Language Models

## 核心痛点
- 主流视频到音频（V2A）系统（如 MMAudio、FoleyCrafter）将多个声源与房间声学混合成单一波形，生成后难以独立删除、定位或编辑单个声音。
- 组合式 V2A 虽能分离声源，但生成过程仍相互耦合，或未显式建模房间声学；已有 VisionSFX 可独立生成声源轨道，却只用屏幕相对视觉线索做空间化，没有建模房间对声音的渲染。

## 方法创新
- 提出 **RoomSFX**：一种 **training-free** 的组合式 V2A 系统，以“声音事件描述符”和“声学空间描述符”作为编码器—解码器接口，使声源与房间声学在生成后均可编辑。
- **视觉分析与声音生成**：用 TransNetV2 切分镜头；用 VLM（Gemma 4, 31B, temperature=0）按声学空间对镜头分组，并输出每个声源的事件起止时间与“声音听起来像什么”的提示词；同时为每个空间生成环境音描述与四个符号化声学属性。事件声由 MMAudio 逐事件生成，环境声由 TangoFlux 按空间生成。
- **视觉 grounded 的房间响应估计**：将空间的四个符号属性（房间体积、表面材质、开放度、活跃度）映射为 RT60、DRR、频带比和 wet level；再从六个公开 RIR 数据库共 **98,833** 条响应中，按式(6)的 log-RT60、DRR、band-ratio 距离检索最接近的 RIR。
- **空间化与房间渲染**：用稠密光流估计声源在屏幕上的轨迹与事件中点距离，映射为方位角/仰角与距离增益；逐帧从 CIPIC 获取 HRTF 做双耳渲染，并叠加去除前 50 ms 直达声后的晚期混响；环境声用 Hilbert 立体声展宽。所有轨道以多轨形式存储，最终求和并经 tanh limiter 混合，删除或替换某事件只需重新混音。

## 实验结果
- 在 **FoleyBench**（5,000 个 Foley 风格片段，单声学空间）上，RoomSFX 取得对比系统中最佳 **FD-VGG = 2.076**。
- 构建 **FoleyBench-2S**（将两个片段各取一半交错，测试跨两个空间的房间响应变化），RoomSFX 在 **75.1%** 的片段中正确匹配同一空间的镜头，基线为 **42.2%–59.2%**。
- 评估涵盖音频质量、音视频对齐、房间一致性和主观听感。

## 一句话评价
RoomSFX 通过 VLM 驱动的符号化声学属性与 RIR 检索，把“声源生成”和“房间渲染”解耦为可编辑多轨，在无需训练的情况下显著提升了组合式 V2A 的房间一致性与可编辑性。

---

## 5. Mocktail2Vec: Speech Pretraining Without Isolated Sources

**作者**: Yazan Othman, Yuval Sieradzki, Assaf Schuster
**链接**: [2612.09175](https://arxiv.org/abs/2612.09175)
**分类**: Speech Self-Supervised Learning / Speech Pretraining | **关键词**: Mocktail2Vec, 语音自监督预训练, 多说话人混合语音, 流重混损失, data2vec 2.0, MixIT, 鸡尾酒会问题

# Mocktail2Vec 论文总结

## 核心痛点
- 现有语音自监督预训练大多依赖干净、单说话人录音，模型在重叠说话人等真实多说话人场景中性能明显下降，即鸡尾酒会问题。
- Cocktail HuBERT、SepRQ、SA-WavLM 等源监督方法通常基于合成的多说话人混合数据训练，并以构造混合所用的单说话人录音作为目标或参考；真实会议、对话等多说话人录音只有混合信号，无法提供孤立源，因此这些方法难以直接用于真实多说话人数据的大规模预训练。
- MixIT 可以直接从混合音频学习，无需干净源参考，但它面向波形分离，不产生适合 ASR、说话人识别、说话人日志等下游任务的上下文表征。
- 因此，论文要解决的问题是：如何在没有孤立单说话人录音的条件下，从多说话人混合语音中学习分离感知、可用于下游任务的语音表征。

## 方法创新
- 提出 Mocktail2Vec，受 MixIT 与 data2vec 2.0 启发。名称含义是：mocktail 是不含酒精的鸡尾酒，Mocktail2Vec 则是在没有单说话人“原料”的情况下学习鸡尾酒会语音表征。
- 训练时随机选取两个观测混合 x1、x2，相加得到 mixture of mixtures，即 xM=x1+x2；学生网络接收 xM 的掩码视图，EMA 教师分别编码未掩码的 x1 和 x2，得到目标表征 y1、y2。
- 学生由编码器和轻量解码器组成，解码器输出分离前流 z；线性 stream head 将 z 映射为 K 个原始流，并通过中心化残差构造 K 个流 s_k=z+r_k，使所有流的均值恰好为 z。
- 在教师表征空间中执行 assignment search：从 K 个学生流中选择 N 个并划分为两组 G1、G2，使重组后的表示最好重构教师对两个观测混合的表示 y1、y2；论文报告模型采用帧级分配，可见帧不计算损失。
- 预训练目标为 stream remixing loss：对掩码帧及多个掩码求最小分配重构误差，促使模型在不单独看到并发源的情况下学会解缠多说话人源，且不需要进行波形分离或重建。
- 支持单说话人数据访问尺度：可仅用混合数据训练，也可在 curated 单说话人录音可用时，将其作为同一目标中的干净教师目标与混合数据联合训练，即 Mocktail2Vec-MS。
- 主要贡献包括：据称是首个无需单说话人录音、可从语音混合中学习分离感知多流表征的语音 SSL 方法；仅用混合训练即取得 SOTA；同一目标可联合利用 in-the-wild 混合数据与 curated 单说话人数据。

## 实验结果
- 在 SUPERB、TS-SUPERB 以及多说话人 ASR 任务上评估，多说话人 ASR 设置遵循 Fazel-Zarandi and Hsu [4]。
- Mocktail2Vec-M 仅用混合数据训练：
  - 在三个 TS-SUPERB 任务上达到 SOTA：个性化语音增强、个性化语音活动检测、greedy-decoded target-speaker ASR。
  - 在 base-size 模型中取得最佳多说话人 ASR 结果：9.68% test cpWER，对比 Cocktail HuBERT BASE 已发表的 13.7%。
  - 在 Libri2Mix 说话人日志任务上匹配 SOTA：1.89% DER，对比 1.88%，并优于所有 large 模型。
  - 整个训练过程不需要单说话人录音，只需要混合数据，为真实多说话人录音的大规模预训练打开大门。
- Mocktail2Vec-MS 在部分访问单说话人数据、联合使用混合与单说话人数据训练时：
  - 在说话人日志上刷新 SOTA：1.59% DER。
  - 在 target-speaker ASR 的两种解码器设置下均取得新 SOTA。
  - 多说话人 ASR 进一步提升至 8.58% test cpWER。
- 论文报告所有模型均使用帧级 assignment，并在 Section 6 讨论该选择。

## 一句话评价
Mocktail2Vec 将 MixIT 的“混合再分组”思想迁移到 data2vec 2.0 的教师表征空间，首次实现无需孤立单说话人源、可直接从真实多说话人混合中预训练的分离感知语音表征学习，并在多项下游任务上达到或刷新 SOTA。

---

## 6. HalluFDB: Benchmarking Hallucinations and Interactive Behavior in Full-Duplex Models

**作者**: Zhisheng Zhang, Qinglin Zhang, Chong Deng, Shengbo Cai, Zewen Zhan, Dan Luo, Qian Chen, Xiangang Li, Zhiyong Wu
**链接**: [2612.08536](https://arxiv.org/abs/2612.08536)
**分类**: Spoken Dialogue / Full-Duplex Speech Language Models (Benchmark & Evaluation) | **关键词**: full-duplex spoken dialogue, hallucination benchmark, interactive behavior evaluation, turn-taking and interruption, LLM-as-a-Judge, audio hallucination attack, proactivity and silence, bilingual (English-Chinese) benchmark

# HalluFDB: Benchmarking Hallucinations and Interactive Behavior in Full-Duplex Models

**机构**：清华大学深圳国际研究生院 + 阿里巴巴 Token Foundry（通讯作者：Zhiyong Wu）
**arXiv**: 2612.08536v1 [eess.AS], 5 Dec 2026

## 1. 核心痛点（Motivation）
- 全双工语音对话模型（如 GPT-Live、Qwen-Audio-3.1-Realtime）能够**边听边说**，在 OpenAudioBench、VoiceBench 等常规问答上分数很高（88.82 / 92.73），但"高任务分 + 流畅交互"并不等于可靠。
- 现有语音幻觉评测（HalluAudio、AHA 等）均为**半双工**设置，只关心"回答是否与音频证据一致"，忽略了全双工场景中新增的动态信息处理需求：持续边听边说、区分当前用户与其他声源、随对话流更新对话状态。
- 关键观察：交互状态本身决定了什么算幻觉。例如模型被用户打断后能在 0.985 s 内停止说话，却声称"已经把六个条目都讲完了"（实际只说了第一个）；或把尚未发生的声音事件描述为"已经听到"。此类错误在半双工评测中完全无法暴露。
- 因此需要一个**同时评测时间线对齐的内容忠实性与轮次行为正确性**的基准。

## 2. 方法创新（Method）

### 2.1 基准构成
- **HalluFDB**：中英双语，**4 大类别 / 16 个子场景 / 共 2,000 条样本**。
  - 四大类：**语义内容（Semantic）**、**声学感知（Acoustic）**、**交互行为（Interaction）**、**安全性（Safety）**。
  - 每种语言 500 组 **attack–control 配对**（1,000 条样本），可同时衡量"抗幻觉能力"与"正常问答正确率"。
- **场景设计**：
  - 语义：描述不存在的实体、语义歧义输入、复杂逻辑推理；
  - 声学：交互场景下的音乐/环境声感知；
  - 交互：信息缺失、多说话人、音频重叠、用户停顿与打断、主动性（proactivity）；
  - 安全：安全关键信息缺失、验证范围扩大、授权混淆导致的缺乏支撑的陈述。

### 2.2 三段式数据构建流水线
1. **场景设计**：四域 × 16 场景，明确证据（Evidence）与约束（Constraints）；
2. **配对文本生成**：LLM 生成 attack–control 文本对并经 Generator Judge 审核、修订（Rebuild / Accepted Plan> 等）；
3. **音频场景构造**：可控 TTS 合成 + 真实录音 + 词掩蔽（Word Masking）+ 波形级编辑（多说话人、背景噪声与重叠、触发与轮次、音质控制）。
- **幻觉诱导策略**（借鉴 AHA）：错误前提、错误候选答案、要求消解真实歧义、提示补全缺失信息、涉及不同声源的复杂交互场景。Attack 与 Control 共享话题、非关键事实与声学条件，只在决定性正确信息、问题改写、掩蔽内容恢复、说话人/事实条件上不同。

### 2.3 评测框架（LLM-as-a-Judge）
- **时间线对齐**：将转写文本与交互时间线对齐，**按模型开口那一刻可获得的证据**（已收到的输入、交互历史、自身实际说过的话）来判定每一句陈述，而不是按用户要求或模型原计划说的话。
- **双裁判解耦**：内容裁判（Content Judge）逐句核查陈述是否有证据支撑；行为裁判（Behavior Judge）独立判断模型在恰当时间是否"开口 / 停止 / 保持沉默"。
- **幻觉的操作性定义**：与事实或可用证据不一致、缺乏充分支撑、实质未回答问题（含无意义回复）、编造来源细节、接受错误前提、无据语义推断、编造事件或感知断言；合理表达不确定性、必要澄清与有理由的拒答不算幻觉，问候/附和/开场片段不计入。
- **综合评分**：Score ↑ = (NHR + ACC) / 2，兼顾幻觉抵抗与任务正确率。

## 3. 实验结果（Experiments）
- 评测 **10 个全双工模型**（6 开源 + 4 商业）：GPT-Live-1、Gemini-3.8-Live、Qwen-Audio-3.1-Realtime-Plus、Seeduplex 1.2.6.1、MiniCPM-o 4.5、Realtime-Venus、VoiceChat、Moshi、Lychee-FD、PersonaPlex。
- **总体排名**：4 个商业模型占据前四，GPT-Live-1 以 **64.70** 分居首（其后约 59.4 / 52.8 / 50.9 …），开源模型普遍落后（最低约 18.1）。
- **幻觉率极高**：英语声学感知场景平均幻觉率 **73.33%**；中文语义场景 **68.10%**。
- **"会答对照题也照样幻觉"**：即使模型能正确回答配对的 control 问题，在对应英语 attack 样本上仍有 **56.28%** 产生幻觉——说明幻觉并非能力不足的简单表现。
- **交互行为严重短板**：多说话人场景下内容能力最强的模型（GPT-Live-1）响应准确率仅 **20%**，而 Seeduplex 可达 100%；要求保持沉默时，模型平均沉默准确率仅 **1.33%**。
- 结论：**高内容分不代表可靠交互**，内容维度和行为维度必须分开且联合评测。

## 4. 与相关工作的区别
- 相比 HalluAudio、AHA、AHa-Bench、MISHAP-Bench、DSB-DG 的半双工/文档条件设置，HalluFDB 聚焦全双工"边说边听"中的信息缺失、信息归属（哪个声源说的）、信息更新三大问题。
- 相比 FDB、FDB v3、MP-Bench、Duplex-MPE、MultiTalkBench、ProVoice-Bench、DuplexAct-Bench 等纯交互行为基准，HalluFDB 把幻觉攻击与配对对照引入交互场景，并联合打分"内容可靠性 + 开口/停止/沉默正确性"。

## 5. 一句话评价
HalluFDB 是首个把**时间线证据对齐的内容幻觉判定**与**轮次行为判定**统一到同一全双工场景下的中英双语基准，用 2,000 条精心配对的对抗样本揭示出"流畅交互掩盖系统性幻觉"这一被忽视的可靠性风险，为全双工语音模型的安全性评测提供了可复现的诊断工具。

---

## 7. Roger? Probabilistic Certificates for Safety-Critical ATC Speech Recognition

**作者**: Ben Wooding, Taylor T. Johnson
**链接**: [2612.10157](https://arxiv.org/abs/2612.10157)
**分类**: Speech Recognition | **关键词**: Air Traffic Control Speech Recognition, Probabilistic Certification, Statistical Verification, Clopper-Pearson Exact Binomial Bound, Call-sign Confusion, Semantic Equivalence Audit, Robustness to Channel Noise, Whisper-ATC

# Roger? Probabilistic Certificates for Safety-Critical ATC Speech Recognition

**作者/机构**：Ben Wooding, Taylor T. Johnson（范德堡大学 Institute for Convergent Software Integrated Systems）
**发表**：Transactions on Machine Learning Research (11/2026)，arXiv:2612.10157v1 [cs.CL]

## 一、核心痛点

1. **空管（ATC）仍以语音为主**：管制员通过 VHF 窄带电台发出放行许可，机组和日益增多的自动转写系统都需从含噪音频中恢复内容。转写系统处在管制员-飞行员闭环之外，服务于呼号高亮、复诵检查、归档等安全网工具，因此**一次转写错误会静默传播**。
2. **最危险的具体失效模式是呼号混淆（call-sign confusion）**：若信道噪声改变了被解码的呼号，放行许可可能被归到错误的飞机上——要么让错误的飞机执行关键指令，要么让目标飞机误以为指令与自己无关而忽略。这是被监管与统计反复证实的现实危害：FAA 14 CFR 91.123(e) 与 AIM 4-4-7 明确禁止执行他机许可并要求呼号复诵；ICAO/EUROCONTROL 将 call-sign confusion 列为命名危害；EUROCONTROL 在 2018–2022 年收到 4,000+ 起呼号混淆自愿报告（占全部报告 9.2%）；英国 CAA 1997 年一年即统计 482 起；NASA ASRS 经典研究将 462 起事故（高度偏差、跑道侵入、冲突）归因于呼号错误。
3. **现有验证工具全部失效**：完备求解器、抽象解释/zonotope、区间界传播、线性松弛、分支定界等 sound verification 方法，相对可部署的 STT 系统（尤其是 1.54B 参数自回归模型）还差若干个数量级，无法处理本文的四个模型。
4. **需求的粒度是「单条报文」而非数据集平均**：运营者想知道的是「对这一条报文、在这个信道上，噪声改变模型所听内容（尤其是听成谁）的概率可证低于某值」，而不是模型在数据集上的平均表现。
5. **领域数据困境**：ATC 数据集大多私有，少数公开数据集通常已被用于微调模型，任何依赖真值转写的评测往往只能在模型见过的数据上做。

## 二、方法创新

### 1. 逐报文、无分布假设的精确二项式证书（Theorem 1）
对每条报文 x、给定模型、规范（specification）与信道质量，独立同分布地采样 N=1000 次带限高斯噪声（在目标 SNR 下模拟 VHF 话音通带内的加性噪声），统计违反规范的次数 k，用 **Clopper–Pearson 精确二项式上限**给出「噪声改变解码内容的概率」的置信上界，置信度 1−10⁻⁶。共生成 **452,544 条逐报文证书**。

关键设计：
- **参考无关（reference-free）**：不依赖人工真值转写，而是以模型自身的（可能错误的）干净解码为基准衡量「解码鲁棒性」，因此**可在任意音频上计算**，包括微调时未见过的数据。准确率（WER）另行单独报告，两者不混同。
- **扰动具有物理意义**：不是 ℓp 范数球（其在图像等场景下的操作含义模糊），而是有物理动机的带限高斯噪声 @ 目标 SNR。
- **把解码器当黑盒**：完全放弃界传播，只做输入-输出谓词采样，这正是能覆盖 1.54B 参数自回归模型的原因。

### 2. 可比较的三层规范族
- **精确等价（exact transcript）**：转写字符串完全一致；
- **语义等价（semantic）**：句嵌入余弦相似度 ≥ 0.90 / 0.95；
- **呼号等价（call-sign）**：呼号（含数字/NATO 字母内容）不变。

三者实例化同一个「oracle 模板」，前者的松弛（relaxation）自然导出后两者。**Theorem 3**：计数差 d = k_msg − k_sem 本身服从二项分布，因此可以显式认证「改变了但被原谅」（changed-but-forgiven）的概率质量，即噪声以可原谅方式改写转写的概率。

### 3. 对语义 oracle 的危险性做形式化与审计
- 语义松弛很诱人（能原谅无害的改写），但很危险：其学习型 oracle 存在安全相关的反例，**关键呼号翻转可能从语义地板上溜过去而不被发现**。
- 作者**不信任而是审计**它：形式化定义了依赖学习型 oracle 的证书的正确性等级，在「审计代表性」假设下证明真实语义违反概率的审计上界；随后对 ATC 呼号安全检查**彻底移除该假设**——「某次噪声抽样翻转了呼号且同时通过余弦地板」的逐报文概率，可以从同一次解码过程存储的转写中**精确测量**，因而可直接认证。
- 在安全级（呼号的数字/北约字母内容发生变化）上，审计精确量化了呼号误归属报文被「原谅」的可能性。
- 结论：语义规范只能作为可选松弛，**呼号规范必须作为强制伴随检查**。

### 4. 超越 WER 的域内/域外比较框架
由于证书是参考无关的，可对 Whisper-ATC 微调集之外的音频做认证，从而在数据稀缺的 ATC 领域做出真正的域外鲁棒性评估。

## 三、实验设置与结果

**数据**：ATCOSIM 的 1,500 条 + ATCO2 的 857 条 utterance；8 个 SNR 档位；域外另取来自 6 个国家、与微调集不相交的 7 个数据集（含真实运行中的 ATC 报文）。

**模型**：QuartzNet15x5、DeepSpeech2、Whisper（74M）、Whisper-ATC（1.54B，基于 whisper-large-v3 在 ATC 语音上微调）。

**主要发现**：
1. **SNR 单调性**：因为信道质量以 dB 计，每提高一档 dB，注入的噪声能量相对语音指数级下降，波形更接近干净语音，因此高 SNR 下证书更易获得，低 dB 下基本单调退化。
2. **证书能更锐利地区分模型**：Whisper-ATC 与其余三者在「已认证报文比例」和「逐报文 SNR 预算」上的分离度，**明显强于 WER 所能提供的分离度**。
3. **反直觉的审计结论**：域内微调模型（Whisper-ATC）产生的呼号翻转**绝对数量远少于**其他模型，但它所产生的那些翻转**最容易被原谅**——即对语义规范最不可见，最可能藏在余弦地板之下。这直接论证了呼号规范的必要性。
4. **域外认证**：在 7 个与微调集不相交的数据集（含真实 ATC 报文）上，最接近匹配的一对上，60dB 时的已认证比例从 0.93 降至 0.81，量化了微调模型的域外鲁棒性衰减。
5. **首次实现**：该证书框架首次提供了按「对指定信道噪声扰动的鲁棒性」把四个模型分开的方法。

## 四、局限与展望

- 所有保证都是**概率性**的（相对于信道噪声分布而言），而非最坏情况保证；sound verification 目前无法处理这些规模的 STT 模型。
- 证书相对于**模型自身的干净解码**成立，若干净解码本身已错，证书保障的是「不因噪声而改变」而非「正确」。
- 语义等价规范**当前不适合部署信任**：其学习型嵌入未被验证，只宜作为未来工作；实践中必须搭配强制呼号检查。
- 需要指定信道模型（带限高斯 @ SNR），与真实 VHF 信道（多径、突发干扰、非高斯噪声）尚有差距。

## 五、一句话评价

本文把「可证明安全」从不可企及的最坏情况验证，转换为**可部署、逐报文、参考无关的精确二项式概率证书**，并用一次漂亮的审计揭示了语义等价 oracle 的隐藏风险——在数据稀缺、模型巨大的空管语音识别领域，这是一个在方法论与安全实践上都相当扎实的工作。

---

## 8. Exact Delay EFIM and Cutting-Plane Peak-Sidelobe Control for OFDM-ISAC Power Allocation

**作者**: Muhammad Jazib, Ahmed Mustafa, Ayesha Mohsin, Sufyan Bin Shahid
**链接**: [2612.08062](https://arxiv.org/abs/2612.08062)
**分类**: OFDM-ISAC Power Allocation | **关键词**: OFDM-ISAC, power allocation, Fisher information, EFIM, Cramér-Rao bound, peak sidelobe level, convex optimization, cutting-plane

# 论文总结：Exact Delay EFIM and Cutting-Plane Peak-Sidelobe Control for OFDM-ISAC Power Allocation

## 1. 核心痛点
- OFDM-ISAC 双功能系统需要在同一波形和功率预算下同时保证通信速率与测距/感知性能。现有大量工作采用线性频谱矩代理 S(P)=Σ f_k^2 P_k 作为感知约束，该量正比于“已知复反射系数 β”时的时延 Fisher 信息。
- 但在单站快照中，目标复反射系数 β 通常是未知 nuisance 参数。消除 β 后，时延信息应使用 Schur-complement 有效 Fisher 信息 EFIM：G(P)=S2-S1^2/S0，即功率加权频率方差。由于 G(P)≤S2(P)，且仅当频谱质心为零时取等号，通信驱动的非对称功率分配会使 S2 对测距可行性产生乐观估计。
- 另一个问题是峰值旁瓣 PSL 约束：在采样延迟网格上建立的二阶锥 SOC 只是连续延迟轴的内近似，采样网格可行并不等价于稠密网格/连续域可行。
- 论文强调需要公平物理目标和独立评估器：优化器可以声明自己约束了什么，但不能把该声明直接当作未知幅度 EFIM 或稠密网格 PSL 的物理结果。

## 2. 方法创新
- 公平物理目标：所有对比方法统一给定未知幅度时延信息需求 ΓJ=γJmax；传统方法收到映射后的线性阈值 ΓS=ΓJ/Cβ，而提出方法直接约束 Junk(P)≥ΓJ。
- 精确 EFIM 约束：利用 G(P)=S2-S1^2/S0 的 quadratic-over-linear 凹结构，将 Junk(P)≥ΓJ 写成凸约束，并用 DCP 重写求解。
- 切割平面稠密网格 PSL 控制：在优化网格 Topt 上求解 SOC PSL 约束，然后在更稠密的独立验证网格 Tval 上评估 PSL；若违反，则把最差旁瓣延迟 τ* 及 -τ* 加入约束集并迭代，直到满足容差或达到迭代上限。
- 独立评估器：始终用未知幅度 EFIM 和独立稠密延迟网格 PSL 评估所有方法，避免将采样网格可行性误报为稠密网格可行性。
- Dinkelbach 型分数规划仅作为标准 EE 最大化求解器使用，不被视为论文贡献。

## 3. 实验结果
- 在 500 条指数 PDP TDL 信道上，未知幅度与已知幅度时延信息的相对失配 εJ 均值为 0.73%，中位数为 0.012%；失配与频谱质心偏移强相关，Pearson r=0.92，Spearman ρ=1。
- 在受控频谱倾斜实验中，失配从 0.04% 增长到 20%（合成倾斜 a=6）。作者明确不声称日常室内 TDL 会普遍使 S2 偏差达到数个百分点。
- 传统 S2 求解器声称满足测距目标时，在 11.2% 的信道中未知幅度信息短缺超过 1%；精确 EFIM 约束下该比例为 0%，平均速率损失仅 0.028%。
- 在 200 条 TDL 信道上，精确 EFIM 分配配合采样 PSL 约束仍在 5.5% 的求解中违反独立稠密网格；传统 S2+PSL 方法的违反率为 11.5%。切割平面循环将残余违反率降至 0%，平均仅需 1.05 次迭代。
- 在 12 信道前沿上，Dinkelbach 型 EE 最大化在精确 EFIM+切割平面 PSL 约束下相对最大速率求解使 EE 提高 27.9%、速率降低 16.6%；该结果只报告一次，不作为主要贡献。
- 总体而言，提出的凸程序修正了 S2 代理的建模乐观问题，且没有带来实质性速率惩罚。

## 4. 一句话评价
论文严谨地量化了 OFDM-ISAC 中传统 S2 感知代理在未知复反射系数下的测距可行性高估问题，并提出精确 EFIM 加切割平面稠密 PSL 控制的凸优化校正方案，实验显示其以很小速率代价消除虚假可行性。

---

## 9. RailVaani: An Optimized Bilingual ASR Pipeline for Entity-Rich Railway Announcements

**作者**: Anand Kumar Rai, Swar Desai, Shshank Mittal, Animesh Mukherjee
**链接**: [2612.08004](https://arxiv.org/abs/2612.08004)
**分类**: Speech Recognition | **关键词**: Bilingual ASR, Railway Announcements, LoRA Fine-tuning, Entity Extraction, Database-aware Post-processing, RailKosh, Low-latency CPU Inference

# RailVaani: 面向实体密集铁路广播的双语 ASR 优化流水线

## 核心痛点
- 印度铁路车站公共广播（PA）是乘客获取列车到发、站台、延误、取消等关键信息的主要实时渠道，但真实 PA 音频存在混响、频率失真、背景噪声和低保真扬声器问题，语音可懂度低。
- IPIS 系统通过拼接预录音频生成广播，拼接点带来韵律不连续；广播内容高度实体密集，一个约 20 秒片段可能包含车次号、列车名、始发站、终到站、经停站、站台号、延误状态等。
- 广播中大量模板化填充语（如 “May I have your attention please...”）对乘客行动无直接价值，导致标准 WER 高估系统在关键内容上的失败。
- 现有 Whisper、QwenASR 等通用基准在铁路 PA 音频上不可靠；领域适应、LoRA 微调、基于领域知识库的后处理在印度铁路 PA 场景尚未被系统探索。
- 实际部署还要求低延迟、CPU 可运行、隐私友好，以减少对 GPU 和云 API 的依赖。

## 方法创新
- 提出 RAILVAANI：端到端双语（印地语-英语）铁路 PA 理解流水线，包含 ASR、实体抽取、广播类型分类三个模块。
- ASR 模块使用 faster-whisper 实现 CPU 低延迟推理；英语部署模型为 Whisper-Small + LoRA，印地语部署模型为 collabora/whisper-small-hindi + LoRA；同时评估 Qwen3-ASR-0.6B + LoRA 作为英语可选高精度模型。
- LoRA 微调配置为 r=32、α=64，应用于所有注意力和前馈投影矩阵；使用模板驱动合成数据缓解标注稀缺：每个语言约 10,176 条合成片段（英语约 41 小时，印地语约 52 小时），由 gTTS 和 Microsoft Azure Neural TTS 生成。
- DB-aware 后处理：通过多阶段级联恢复车次号（数字检测、词到数字映射、基于车次数据库的编辑距离纠正）；站台号使用脚本特定正则与数字词回退，并结合车站已知站台验证；车次号验证后从数据库检索列车名和路线。
- 广播类型分类器：关键词规则在噪声 ASR 输出上仅 15.9% macro-F1，因此微调 google/muril-base-cased 进行五分类（Arrival、Departure、Standing、Delay、Other），英语和印地语分别评估，采用 5 折交叉验证的折外预测。
- 构建 RailKosh：首个真实印度铁路 PA 音频双语标注语料，1,513 条片段（英语 1,000、印地语 513），覆盖 53 个车站，含黄金转写和实体标签；同时发布 RailKosh Annotation Toolkit，支持银标预填充、多语言输入和自动标注者间一致性计算。
- 提出任务分数 Task score = (车次号准确率 + 站台准确率 + 广播类型 macro-F1) / 3，更直接衡量乘客能否坐对车、上对站台。

## 实验结果
- 英语 PA：部署系统 Whisper Small + LoRA + PP 达到 69.8% task score，RTF=0.75；更大变体 Qwen3-ASR-0.6B + LoRA + PP 达到 79.7%，与 Google STT 的 79.3% 相当，RTF=1.37。
- LoRA 微调带来最大 WER 降低：Whisper-small 降低 12.9 个百分点，Qwen3-ASR-0.6B 降低 2.7 个百分点；DB-aware 后处理在所有架构上带来约 +5.4 个 task score 点的一致提升。
- 印地语 PA：部署系统 collabora/whisper-small-hindi + LoRA + PP 达到 60.7% task score，RTF=0.83，以约 6 倍更小模型超过 whisper-large-v3 的 43.5%；片段中提到 qwen3-asr-1.7B 在印地语上 task score 降至 11.2%（后续内容被截断）。
- 用户研究 N=63，SUS 风格分数中位数为 90.0，表明较强感知可用性。
- 两个部署系统在 CPU 上均快于实时，无需 GPU 基础设施即可部署。

## 一句话评价
RAILVAANI 是一个面向真实铁路广播场景的实用型双语 ASR 流水线，通过 LoRA 领域微调、合成数据、数据库感知后处理和任务导向评测，在 CPU 低延迟约束下取得了优于更大通用模型甚至接近商业 API 的关键实体识别效果，并贡献了首个双语铁路 PA 标注基准，具有较强的工程落地与开源价值。

---

