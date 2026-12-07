# Arxiv Daily Deep Report - 2026-12-07

**来源**: https://arxiv.org/list/eess.AS/recent
**篇数**: 6
---

## 1. VoXtream3: Efficient Streaming Multilingual TTS

**作者**: Nikita Torgashov, Gustav Eje Henter, Gabriel Skantze
**链接**: [2612.07804](https://arxiv.org/abs/2612.07804)
**分类**: Text-to-Speech (Zero-shot Multilingual Streaming TTS) | **关键词**: Zero-shot TTS, Streaming Speech Synthesis, Multilingual TTS, IPA Phoneme Decomposition, Mixture-of-Gaussians Head, Hybrid Autoregressive Modeling, Mimi Codec, Voice Cloning

## 论文概览

**标题**：VoXtream3: Efficient Streaming Multilingual TTS  
**作者**：Nikita Torgashov, Gustav Eje Henter, Gabriel Skantze（KTH 皇家理工学院，语音、音乐与听觉系）  
**代码/模型**：github.com/herimor/voxtream；huggingface.co/herimor/voxtream3

VoXtream3 是一个**零样本（zero-shot）、全流式（full-stream）的多语言 TTS 模型**：它同时流式接收文本、流式输出音频，支持 80 种语言。模型只有 0.47B 参数，训练数据 103.3k 小时，属于同类系统中体积最小、数据最少的系统，但在多项基准上可与参数规模和数据量远大于它的系统竞争。

---

## 一、核心痛点

1. **交互式场景要求“全流式”**：由 LLM 驱动的对话智能体是逐 token 收到文本的，必须在句子还没说完时就开始发声，因此需要一种“边吃文本边出音频”、首包延迟仅几十毫秒、且能跑在端侧或与 LLM 并置的模型。
2. **现有多语言系统难以同时满足语言数量与流式能力**：
   - CosyVoice3 支持流式，但只覆盖 9 种语言；
   - Audio8-TTS 小且快，但非全流式，且只支持 23 种语言；
   - OmniVoice 覆盖 600+ 语言，但是非自回归模型，必须拿到完整文本才能生成；
   - VoXtream / VoXtream2 虽然是全流式，但只支持英语。
3. **主流多语言 TTS 的做法是“堆规模”**：使用十亿级参数的 LM 骨干、subword 文本 token、0.5M–10M+ 小时训练语音。这带来两个问题：(a) 数据与算力开销巨大；(b) 用 subword 则模型必须从音频里自行学会每种语言的发音，且词表与文字系统绑定，小语种数据稀缺时学不好。
4. **推理效率瓶颈**：VoXtream2 的 Depth Transformer（逐码本预测）占单帧耗时的 62%，而 Mimi 的 31 个声学码本中前 4 个就承载了 89% 的能量——逐码本自回归在“低能量码本”上浪费了大量算力。

---

## 二、方法创新

### 1. 混合自回归 + 混合高斯（Hybrid AR + MoG）头
- 保留 Depth Transformer（DT）对**前三个声学码本**（加上语义 token 共 4 个）的逐步自回归预测，使用交叉熵损失、离散分布与采样（这部分的离散建模最重要）。
- 其余 **28 个码本**不再逐个预测，而是用**混合高斯头一步预测其连续隐变量**：
  - 定义 `z_t = Σ_{k=5}^{32} e_k(A_{t,k}) ∈ R^256`，即量化隐空间中前三个声学码本之外的残余部分；
  - 用 K = 1024 个高斯的混合分布建模 `p(z_t | x_t)`，形式为 `Σ π_k N(z_t; σ U_k m_k + μ, σ²I)`；
  - 输入 `x_t` = DT 最后一步输出 + 可学习 step embedding + h_t 的投影 + 已预测三个码本隐变量的投影；三层残差 MLP 后线性层输出混合权重 π、共享偏移 μ、共享尺度 σ，以及每个分量的 64 维坐标 `m_k`（在学习到的基 `U_k ∈ R^256×64` 下）；
  - 训练沿用 VoiceChat-TTS 的做法：固定 responsibilities `q_k`，损失 = 按 q 加权的分量负对数似然 + `KL(q‖π)`；
  - 推理时直接取最可能分量的均值，**完全确定性、只需一次 MLP 前向**。
- **不量化**：与 ResGen / VoiceChat-TTS 需要多次迭代精化并用 RVQ 量化不同，VoXtream3 一步预测隐变量后直接送入 Mimi 解码器；下一帧 TT 的输入为 `a_t = Σ_{k=1}^{4} E_k(A_{t,k}) + W z_t`。
- **收益**：32 个码本用 4 步（3 步 AR + 1 步 MoG）覆盖，而不是 31 步；省掉 28 张码本嵌入表（28×2050×1024 ≈ 59M 参数），可训练参数从 514M 降到 456M，且**未观察到质量损失**。

### 2. 跨语言共享的“分解式 IPA 音素词表”
- 与主流 subword 路线相反，文本先经 G2P 转成 **国际音标（IPA）音素**，再将每个音素**分解为并联的若干属性流**：
  - **词根（root）**：157 个词根 + 5 个特殊 token = 162；
  - **重音**：主重音、次重音、俄语词重音（4）；
  - **长度**：长音（2）；
  - **声调**：17 种声调曲线（18）；
  - **附加调音标记**：16 种次发音特征，如送气、腭化、鼻化（17）；
  - **标点**：挂在其前词最后一个音素上（5）；
  - **词尾标志**：置于词末音素（2）。
  - 合计 **210 个嵌入向量**（含特殊 token），覆盖训练数据 80 种语言中 >99.9% 的音素 token。音素嵌入 = 各 token 嵌入之和，因此低资源语言中罕见组合（如送气辅音）可由各语言共享的部件组合而成。
- **语言嵌入**：为每种语言（和一个未知语言）学习一个嵌入，加到 PT 输入的每个音素嵌入上；由于标签是逐音素的，同一流内语言可以逐词切换。
- **前端**：72 种语言用 eSpeak NG 做文本规范化 + IPA 转换；8 种 eSpeak NG 不可靠的语言（普通话用 pypinyin + jieba 分词 + 变调、粤语用 ToJyutping 等）使用自建前端，输出同一音素字母表。
- 这种“小规模共享文本词表”正是模型能在**少数据**下学会 80 种语言的关键。

### 3. 沿用 VoXtream2 的全流式骨架
- **Phoneme Transformer（PT）**：带几个音素的 look-ahead，增量编码音素流；
- **Temporal Transformer（TT）**：帧级自回归，每帧读取上一帧音频与该帧对齐音素的嵌入，联合预测**语义 token** 与**时长 token**；时长 token 编码“对齐前进 0/1/2 个音素、该帧容纳 1/2 个音素”，从而保证音素-帧的**单调对齐**，并支持**动态语速控制**，使模型在第一批音素到达时即可开口；
- **音色提示**：几秒音频 prompt 的 Mimi token 作为音频流开头，ReDimNet2 说话人编码器给出音色嵌入；**prompt 文本被 mask**，因此无需 prompt 转写、且 prompt 可与目标文本语言不同（跨语言音色克隆）。

---

## 三、实验结果与效率

**数据与规模**：103.3k 小时语音，其中仅 26k 小时非英语/普通话，30 种语言不足 100 小时；0.47B 参数，是 Table 1 中最小模型，训练数据不到表中任何报告数据量的系统的 1/5。

**质量**：
- **英语**：在 Seed-TTS test-en 上取得对比系统中最低的 WER；
- **MiniMax 24 语言测试集**：平均错误率处于最低之列；
- **CV3-Eval**：多语言子集上并列最低平均错误率，**跨语言错误率不足 CosyVoice3 的一半**；
- **FLEURS 72 语言**：66 种语言 CER ≤ 5%，71 种 < 10%（即 72 种里仅 1 种超过 10%）；
- **长语音**：LibriSpeech-Long 上 WER 1.63%，说话人相似度在 3.5 分钟内几乎不衰减，可懂度与音色均可长时间保持。

**效率**：
- RTX 3090 上 **11× 实时**，全流式模式**首包延迟 20 ms**；
- 8-bit 量化版本在 Apple M4 **单核**上达到 4× 实时（即单 CPU 核可实时运行）。

---

## 四、一句话评价

VoXtream3 用“**前 4 个码本自回归 + 其余 28 个码本一步 MoG 连续隐变量预测**”的混合头，加上“**157 词根分解式 IPA + 逐音素语言嵌入**”的紧凑共享文本表示，在仅 0.47B 参数、103k 小时数据下实现了支持 80 语言的全流式零样本 TTS，并在英语、中文、多语言与跨语言基准上追平甚至超越数据量高一个数量级的巨型系统——是一篇把“**数据效率、推理效率与语言覆盖**”三者同时兼顾的扎实工程型研究。

**局限与展望（基于片段推断）**：论文为预印本技术报告，未给出 MOS 类主观听感评测的细节；对于无公开文本前端、文字系统复杂的语言仍需定制 G2P；MoG 隐变量不量化，模型吞吐与码本重建精度的权衡需进一步分析。

---

## 2. How Much Data Does Uzbek Speech Synthesis Need? Fine-Tuning F5-TTS Versus Training VITS

**作者**: Ilyos Khujayarov, Mannon Ochilov
**链接**: [2612.07608](https://arxiv.org/abs/2612.07608)
**分类**: Text-to-Speech / Low-Resource Speech Synthesis | **关键词**: Uzbek speech synthesis, low-resource TTS, F5-TTS, VITS, flow matching, data efficiency, intelligibility evaluation, listening test

## 论文信息
- 标题：How Much Data Does Uzbek Speech Synthesis Need? Fine-Tuning F5-TTS Versus Training VITS
- 作者：Ilyos Khujayarov、Mannon Ochilov
- 机构：Tashkent University of Information Technologies named after Muhammad al-Khwarizmi
- 研究对象：乌兹别克语单说话人 TTS 的数据需求与建模路线比较。

## 核心痛点
1. 乌兹别克语已有语音语料，但尚不清楚现代 TTS 系统需要多少单说话人数据；录音与转写校验是构建新声音的主要成本。
2. 两条路线存在权衡：从零训练紧凑端到端模型 VITS 推理快、无需外部数据，但只从目标语料学习；微调大规模预训练流匹配模型 F5-TTS 可迁移跨语言知识，但推理更慢，且 F5-TTS 预训练仅含中英文，缺少乌兹别克语特有音素。
3. 乌兹别克语唯一公开合成模型 MMS-TTS 存在宗教录音训练、要求西里尔输入、16 kHz 音频、仅非商业许可等限制。
4. 乌兹别克语缺乏成熟 MOS 评测基础设施，自动 ASR 评测流程中的缺陷可能影响系统优劣判断；2026 年乌兹别克语字母改革也使旧拉丁、新拉丁和西里尔文本并存。

## 方法创新
- 控制变量式数据规模研究：在 FeruzaSpeech 语料的嵌套 1–30 小时子集上，以相同更新预算比较微调 F5-TTS 与从零训练 VITS。
- 使用乌兹别克语语音识别器在 200 条留出句子上测量可懂度，报告 CER 与 WER；1 小时设置还在三个随机子集上重复验证。
- 与公开基线 MMS-TTS 比较；开展 19 名母语者参与的拉丁方听测，比较自然度 MOS。
- 分析乌兹别克语特有字母与专有名词错误；指出常用 TTS 工具包默认静音裁剪会在长停顿处截断句子，导致 CER 从 2.40% 虚高到 28.62%。
- 讨论 2026 年乌兹别克语字母改革：由于系统基于字符操作，可在前端用确定性转换器处理新旧拉丁与西里尔文本，无需重新训练。
- 测量两条路线的 GPU 时间、内存、FLOPs 与合成速度，指出相同更新次数不等于相同计算量。

## 实验结果
- 仅 1 小时语音时，微调 F5-TTS 平均 CER 1.96%、WER 8.24%；30 小时时为 CER 1.44%、WER 7.16%，即 1 小时已接近 30 小时结果约 1 个 WER 点。
- VITS 至少需要 2.5 小时，且在每种数据规模下可懂度都显著更低，WER 差 2.3–7.1 个百分点；但 VITS 合成速度快 19 倍。
- F5-TTS 在所有数据规模下、以及 VITS 在 30 小时设置下，均优于公开 MMS-TTS。
- 听测中三种系统自然度无显著差异，MOS 为 3.62–3.78，均低于真实录音的 4.08；可懂度优势未转化为更高自然度。
- F5-TTS 的一次性预训练成本约相当于 190 次微调运行；默认静音裁剪会造成严重评测偏差。
- 字母级错误分析表明，2026 年字母改革可通过前端确定性转换处理，而不必重新训练模型。

## 一句话评价
该文以扎实的控制实验量化了乌兹别克语 TTS 的数据需求，给出“1 小时微调 F5-TTS 即可接近 30 小时效果、VITS 需更多数据但推理快 19 倍”的实用结论，对低资源语言 TTS 的路线选择与评测陷阱具有较强指导价值。

---

## 3. Neural Microphone-Beamforming Fusion for Array-Agnostic Speech Enhancement with Smart Glasses

**作者**: Yuval Bar Ilan, Vladimir Tourbabin, Boaz Rafaely
**链接**: [2612.07338](https://arxiv.org/abs/2612.07338)
**分类**: Speech Enhancement | **关键词**: array-agnostic speech enhancement, microphone-beamformer fusion, smart glasses, wearable microphone arrays, beamforming, learned fusion, multichannel speech enhancement

## 核心痛点
- 多通道深度学习语音增强模型通常绑定固定麦克风阵列几何，在未见阵列配置上因阵列失配而性能下降。
- 智能眼镜等可穿戴阵列资源受限，且麦克风位置会因设计变化或佩戴扰动而改变，因此需要无需重训练的 array-agnostic 语音增强方法。
- 现有 array-agnostic 方法包括参数共享、跨通道聚合、TAC 模块、多几何训练、beamformer 输入等，但仍缺乏对“麦克风信号 vs. beamformer 输出”在不同条件下孰优孰劣、如何融合、以及是否依赖增强 backbone 的系统分析。
- Beamformer 输出在低频可能因指向性差、在高频可能因混叠而退化，单独使用并不总是最优。

## 方法创新
- 以智能眼镜可穿戴阵列场景为对象，系统研究麦克风原始信号与 beamformer 输出作为神经网络输入的互补性。
- 采用 array-agnostic 训练范式：在多样阵列配置上训练，评估对麦克风位置扰动、未见声学条件和 steering-vector 误差的泛化。
- 使用 max-WNG beamformer，并考虑三种 steering function 模型：自由场模型、刚性球模型、以及基于 Aria 眼镜/人工头测量的 steering vectors（MCAS 数据库）。
- 提出多种 hybrid microphone–beamformer fusion 策略，包括学习式融合阶段，将麦克风域和 beamformer 域表示统一到同一增强框架中。
- 使用两个增强 backbone：FT-JNF 与 SpatialNet-small，分别训练和比较，分析融合收益是否依赖 backbone。
- 提出 acoustically balanced SI-SDR：在计算 SI-SDR improvement 前，用 noisy-SI-SDR 加权，以缓解人头/刚性球等散射体导致的初始 SI-SDR 分布偏差和条件间比较偏差。
- 证明仅用自由场麦克风仿真阵列训练的网络，可有效泛化到刚性球模型或人工头测量传递函数合成的场景。

## 实验结果与主要发现
- 评估指标包括 SI-SDR、PESQ、STOI 和 WER；实验覆盖多种阵列配置、steering function 模型、麦克风位置扰动、未见声学条件及 steering-vector 误差。
- 对 FT-JNF，低频段麦克风域信息通常更有信息量，而高频段 beamformer 域信息更有益，说明二者具有频率互补性。
- 学习式融合 consistently 提升 FT-JNF 性能；对 SpatialNet，融合收益较小且依赖具体评价指标。
- 引入 acoustically balanced SI-SDR 后，可减少因散射对象造成的条件偏差，使不同声学条件下的比较更公平。
- 自由场仿真训练可泛化到刚性球和实测传递函数场景，表明该方法对实际智能眼镜阵列建模误差具有一定鲁棒性。
- 论文还比较了增强性能与计算成本，但受截断内容限制，具体数值结果未在片段中给出。

## 一句话评价
该论文围绕智能眼镜可穿戴阵列的 array-agnostic 语音增强，系统揭示了麦克风信号与 beamformer 输出的频率互补性，并提出可学习的混合融合框架与更公平的 SI-SDR 评估加权方法，为跨阵列几何的鲁棒语音增强提供了有前景的设计思路。

---

## 4. Multiple Instance Learning for Interpretable Frame-Dependent Synthetic Speech Detection

**作者**: Eros Roselló, Iván López-Espejo, Antonio M. Peinado, Angel M. Gomez
**链接**: [2612.07309](https://arxiv.org/abs/2612.07309)
**分类**: Speech Anti-Spoofing / Synthetic Speech Detection | **关键词**: synthetic speech detection, multiple instance learning, interpretability, anti-spoofing, wav2vec 2.0, partial spoofing

## 核心痛点
- 现有合成语音检测器通常将整段语音压缩为单一 utterance-level 分数，帧级证据只能通过 SHAP、Grad-CAM、Transformer relevancy、Integrated Gradients 等事后归因方法推断。
- 事后解释模型并未被设计为局部决策，其表示混合整段语音信息，高亮区域不一定包含真实证据，不同归因方法也常不一致。
- 取证场景不仅需要判断是否伪造，还需要知道哪些区域支撑决策，并识别模型是否依赖虚假线索，例如 ASVspoof 2019 中的静音时长捷径。

## 方法创新
- 提出一种 by construction 可解释的检测器：utterance-level 决策是逐帧概率的固定、无参数组合，帧分数本身就是决策组成部分，而非事后解释。
- 将检测建模为弱监督 Multiple Instance Learning：utterance 是 bag，frame 是 instance；frame 为正表示该帧包含可检测的 spoofing evidence，而非简单继承 utterance 标签。
- 在显式假设下推导统一似然：A1 标准 MIL 假设 Y=max_t A_t；A2 局部性假设 P(A_t=1|S)=P(A_t=1|X_t)；A3 给定语音后各帧 artifact 变量条件独立。
- 由假设得到 noisy-OR 聚合：P(Y=0|S)=∏_t(1-P(A_t=1|X_t))，并据此得到 bonafide、完全 spoofed、部分 spoofed utterance 的统一负对数似然训练目标，无需帧级标注。
- 为增强局部性，提出训练协议：在线构造同一说话人的 bonafide 与 spoofed 拼接语音，惩罚非局部解；架构上采用冻结自监督前端加严格 position-wise 预测头。
- 指出假设的局限性：A2 会丢弃 utterance-level 线索，可能带来性能损失；A3 对相邻强相关帧可能重复计数同一证据；bonafide 中的非合成异常也可能被误学为 spoofing evidence。

## 实验结果
- 在 ASVspoof 2019 上训练，EER 接近使用相同前端的基线。
- 在 ASVspoof 2021 hidden subsets 上优于该基线。
- 当训练中施加局部性约束时，模型在域外自然阈值下无需校准仍保持可靠决策。
- 帧分数具有稀疏性；在训练中未见的 PartialSpoof 验证子集上，90–98% 的 active frames 位于 spoofed 区域，远离 spoofed 区域的 bonafide 帧几乎不被误判。
- 论文还构建了可追溯源录音的 PartialSpoof 子集，用于成对评估 bonafide 帧在部分伪造语音与原录音中的分数，研究 spoofed 上下文向 bonafide 区域的证据泄漏。

## 一句话评价
该工作将合成语音检测转化为可解释的弱监督 MIL 问题，用 noisy-OR 将帧级 spoofing evidence 概率直接聚合为 utterance 决策，在保持竞争力的检测性能同时显著提升帧级定位与跨域可靠性。

---

## 5. Evaluating the Intelligibility-Articulatory Fidelity Trade-Off in Speaker-Dependent Articulatory Copy Synthesis

**作者**: Henry Grafé, Vipul Arora, Hugo Van hamme
**链接**: [2612.07208](https://arxiv.org/abs/2612.07208)
**分类**: Articulatory Speech Synthesis | **关键词**: Articulatory Copy Synthesis, Acoustic-to-Articulatory Inversion, VocalTractLab, Electromagnetic Articulography, Intelligibility-Articulatory Fidelity Trade-Off

## 核心痛点
- 发音复制合成（Articulatory Copy Synthesis, ACS）的目标是通过估计发音合成器的控制参数来复现目标语音。若推断出的控制轨迹用于发音分析，仅实现“可懂的重合成”并不够：声学到发音的反演是一对多问题，推断轨迹可能声学有效但生理上不忠实。
- 现有基于 VocalTractLab（VTL）和 EmJEm 的说话人相关 ACS 系统虽能获得较好的 MCD/STOI 类指标，但在 ASR WER 上可懂度有限；同时，声学输出质量与 EMA 发音轨迹一致性是两个不同评价维度。
- 论文关注：提升合成语音可懂度是否会牺牲推断发音轨迹与实测 EMA 轨迹的一致性，即“可懂度—发音保真度”权衡。

## 方法创新
- 在 Haskins Production Rate Comparison（HPRC）语料上开展说话人相关 VTL-based ACS 实验，使用语音与 EMA 记录。
- 基于 Sun 等人的 EmJEm 迭代式声学到发音反演框架，系统包含：
  - 声学到发音编码器 Eθ：mel 频谱图 → 发音运动参数序列 z 与说话人解剖向量 a；
  - 发音到声学解码器 Dψ： (z,a) → 预测频谱图，作为不可微 VTL 前向合成的可微代理。
- 训练采用采样—合成—训练迭代：编码器推断轨迹与解剖参数，VTL 重合成语音，生成三元组用于训练；保留数据采用滚动累积与丢弃机制。
- 训练分两阶段：第一阶段分别训练编码器与解码器；第二阶段冻结解码器，将其声学损失作为可微正则项加入编码器训练，引导推断轨迹保留可识别语音所需的语言信息。
- 与基线相比，仅在迭代初期加噪；解码器在每个迭代重新训练并在第二阶段冻结。

## 实验结果
- 相对 encoder-only Conformer 基线，在中等解码器声学损失权重下，解码器引导训练：
  - ASR WER 从 74.7% 降至 43.9%；
  - STOI 从 0.719 提升至 0.815；
  - MCD 从 7.024 降至 5.771；
  - 但与实测 EMA 的平均相关性从 0.289 降至 0.260。
- 对解码器声学损失权重进行扫描，结果提示可懂度提升与 EMA 轨迹一致性下降之间存在权衡。
- EMA 记录点分析表明，相关性下降集中在特定跟踪维度上。
- 结论：ACS 应联合评价声学保真度、词汇可懂度与发音一致性；解码器引导不是保证发音改善的机制，而是暴露并量化可懂度/发音保真度权衡的手段。

## 一句话评价
论文系统揭示了说话人相关 VTL ACS 中“合成语音更可懂”可能以“推断发音轨迹更不忠实于实测 EMA”为代价，并主张用声学、ASR 与发音三类指标联合评价 ACS。

---

## 6. Gender identity and mode-switching behavior: Evidence from the human voice

**作者**: Yosh Halberstam
**链接**: [2612.06350](https://arxiv.org/abs/2612.06350)
**分类**: Labor Economics / Voice Analytics | **关键词**: gender identity, code-switching, voice pitch, mode-switching, labor economics, voicemail greetings, speech analytics

### 核心痛点
- 传统人类语音研究通常用平均音高概括说话者，忽略同一说话者在一段语音内部的音高分布。
- 职场沟通隐秘、非语言且微妙，难以大规模观测；现有经济学研究多聚焦易测量的硬技能。
- 在男性主导职场中，女性可能面临向男性化或权威化声音规范靠拢的压力，即 code-switching，但缺乏规模化证据。

### 数据与方法创新
- 收集美国顶级律所律师约 39,962 条语音信箱问候（13,744 名女性、26,218 名男性；690 个办公室、84 家 Vault 100 律所），每条截取前 3 秒。
- 通过抓取电话目录、自动呼叫、录制语音信箱，并与 ALM Legal Compass 人口统计信息按电话和姓名合并。
- 不只看平均基频，而是估计说话者内部完整音高分布：60 ms 分析窗、480 个振幅采样点、局部加权，基频定义为周期波形最低频率；对音高追踪设置做稳健性检验。
- 识别双模女性：在简短问候中于约 200 Hz 主模式和约 100 Hz 次模式之间切换；次模式与男性唯一主模式重合。

### 主要发现与实验结果
- 约三分之一的女性在两种音高模式间切换；男性没有第二模式。
- 女性平均音高仍呈接近 200 Hz 的单峰钟形分布，说明基于平均值的指标会掩盖双模或模式切换行为。
- 模式切换在初级女性中更常见。
- 听众评分认为发生模式切换的女性地位或级别更低。
- 辅助数据在其他职场场景也发现类似模式。
- 结果对测试的音高追踪设置稳健；但论文前段主要是测量与描述性证据，因果机制与成本仍需后续研究。

### 一句话评价
该文用大规模语音音高分布测量揭示了一个被平均值掩盖的职场身份行为：约三分之一女律师在约 200 Hz 与 100 Hz 之间进行声音模式切换，为 code-switching 和职场规范压力提供了可扩展的量化证据。

---

